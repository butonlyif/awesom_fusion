# AweSOM 传感器融合系统设计规范

---

**文档信息**

| 属性 | 值 |
|-----|---|
| 文档标题 | AweSOM 传感器融合系统设计规范 |
| 版本 | 1.2.0 |
| 日期 | 2026-05-10 |
| 作者 | AweSOM Team |
| 状态 | Draft |
| 文档编号 | AWESOM-SENSOR-FUSION-001 |

---

## 1. 文档概述

### 1.1 目的

本文档定义基于AweSOM核心板和底板的传感器融合系统设计规范。系统通过千兆以太网接口接收激光雷达或毫米波雷达数据，通过MIPI接口接收摄像头视频数据，融合IMU传感器提供的姿态数据和时间同步信息，并通过激光雷达相位信号触发摄像头同步捕捉，最终通过USB3.2接口将多源融合数据输出给上位机。

### 1.2 适用范围

- AweSOM 传感器融合系统 FPGA 设计
- 激光雷达/毫米波雷达数据采集系统
- 摄像头-雷达外参标定与同步系统
- IMU-GNSS 时间同步系统
- 传感器融合算法硬件加速

### 1.3 参考文档

| 文档名称 | 文档编号 | 说明 |
|----------|----------|------|
| AweSOM 核心板规格 | - | 核心板硬件规格定义 |
| AweSOM 底板规格 | - | 底板硬件规格定义 |
| FPGA 顶层设计规范 | AWESOM-FPGA-TOP-001 | FPGA 顶层架构和接口定义 |
| awesom 视频处理IP开发课题说明书 | - | VIP开发规范和接口标准 |
| BM1088 IMU 数据手册 | - | IMU 传感器规格 |
| YT8531 PHY 数据手册 | - | 以太网PHY规格 |

---

## 2. 系统概述

### 2.1 系统架构

传感器融合系统定位为多源数据采集和预处理平台，实现以下核心功能：

1. **雷达数据采集**：通过千兆以太网接口接收激光雷达或毫米波雷达的点云数据和状态信息
2. **摄像头数据采集**：通过MIPI接口接收摄像头视频数据，支持外部触发同步
3. **IMU数据采集**：采集BM1088 IMU的六轴惯性数据（加速度+角速度）
4. **时间同步**：以IMU时钟为基准，构建全局时间戳，为所有传感器数据提供统一时标
5. **相位触发同步**：利用激光雷达的相位信息触发摄像头图像捕捉，实现传感器间精确同步
6. **数据融合**：将雷达点云数据、摄像头视频数据与IMU姿态数据进行时间和空间对齐
7. **数据输出**：通过USB3.2接口将融合后的数据包传输给上位机

### 2.2 系统数据流

```
┌─────────────┐     以太网      ┌──────────────────┐
│  激光雷达/   │ ──────────▶ │  以太网数据解析模块  │
│  毫米波雷达   │   UDP/TCP   │ (awesom_vip_radar) │
└─────────────┘              └────────┬───────────┘
                                      │
┌─────────────┐                       │
│  激光雷达    │ ─────┐               │
│  相位信号    │      │  相位触发      │
└─────────────┘      ├───────────────▶┘
                     │         同步控制模块
                     │         (awesom_sync_ctrl)
                     │               │
                     ▼               ▼
┌─────────────┐   MIPI RX  ┌──────────────────┐
│   摄像头     │ ◀──────── │ 摄像头采集模块     │
│ (外部触发)   │  触发控制  │(awesom_vip_cam)  │
└─────────────┘              └────────┬───────────┘
                                      │
                                      ▼
┌─────────────┐   SPI/I2C   ┌──────────────────┐
│   BM1088    │ ──────────▶ │   IMU数据采集模块   │
│   IMU      │             │ (awesom_vip_imu) │
└─────────────┘              └────────┬───────────┘
                                      │
                                      ▼
                              ┌──────────────────┐
                              │   时间戳生成模块    │
                              │(awesom_timestamp) │
                              │   全局时钟基准     │
                              └────────┬───────────┘
                                      │
                                      ▼
                              ┌──────────────────┐
                              │   数据融合模块     │
                              │(awesom_fusion_core)│
                              │  点云+视频+姿态    │
                              └────────┬───────────┘
                                      │
                                      ▼
                              ┌──────────────────┐
                              │   USB数据打包模块  │
                              │ (awesom_usb_pkt) │
                              └────────┬───────────┘
                                      │
                                      ▼
                              ┌──────────────────┐
                              │   EZ-USB接口模块  │
                              │ (awesom_fx3_if)  │
                              └────────┬───────────┘
                                      │
                                      ▼
                              ┌──────────────────┐
                              │   USB3.2 Type-C  │
                              │    上位机接收     │
                              └──────────────────┘
```

### 2.3 硬件资源映射

| 硬件资源 | 用途 | 接口类型 |
|----------|------|----------|
| YT8531 千兆以太网PHY | 雷达数据接收 | RGMII (125MHz DDR) |
| BM1088 IMU | 姿态测量和时间同步 | SPI 或 I2C |
| MIPI D-PHY 2.5G | 摄像头视频输入 | MIPI RX (4-lane) |
| EZ-USB FX5/FX10/FX20 | 数据上传至上位机 | GPIF II 并行接口 |
| LPDDR4X 2Gb | 数据缓冲 | AXI4 |
| Si5338A 可编程时钟 | IMU参考时钟输出 | I2C |

---

## 3. 模块架构设计

### 3.1 顶层模块层次

```mermaid
graph TB
    subgraph ROOT["awesom_sensor_fusion_top"]
        A["时钟管理"]
        B["全局寄存器"]
        C["以太网子系统"]
        D["IMU采集子系统"]
        E["时间同步子系统"]
        F["摄像头采集子系统"]
        G["相位触发同步子系统"]
        H["数据融合子系统"]
        I["USB输出子系统"]
        J["DDR存储子系统"]
    end

    A --> A1["awesom_clock_mgr<br/>时钟管理器"]
    A --> A2["awesom_timestamp_gen<br/>时间戳生成器"]

    B --> B1["awesom_reg_space<br/>APB从机 (1 BRAM块)"]

    C --> C1["awesom_eth_mac<br/>以太网MAC"]
    C --> C2["awesom_sensor_radar<br/>雷达数据解析器"]
    C --> C3["awesom_mdio_ctrl<br/>MDIO控制器"]

    D --> D1["awesom_sensor_imu<br/>IMU SPI接口"]
    D --> D2["awesom_sensor_imu_driver<br/>IMU驱动模块"]

    E --> E1["awesom_timestamp_gen<br/>全局时间戳生成"]
    E --> E2["awesom_sync_ctrl<br/>同步控制"]

    F --> F1["awesom_sensor_mipi_rx<br/>MIPI接收模块"]
    F --> F2["awesom_sensor_cam_capture<br/>摄像头采集控制"]
    F --> F3["awesom_sensor_video_buf<br/>视频帧缓冲"]

    G --> G1["awesom_sensor_phase_sync<br/>相位触发同步"]
    G --> G2["awesom_sensor_cam_trigger<br/>摄像头触发控制"]
    G --> G3["awesom_sensor_delay_comp<br/>延时补偿"]

    H --> H1["awesom_sensor_fusion_core<br/>融合核心"]
    H --> H2["awesom_sensor_pkt_builder<br/>数据包构建"]
    H --> H3["awesom_sensor_video_enc<br/>视频编码压缩"]

    I --> I1["awesom_sensor_fx3_if<br/>EZ-USB接口"]
    I --> I2["awesom_sensor_usb_buf<br/>USB缓冲管理"]

    J --> J1["awesom_ddr_arbiter<br/>DDR仲裁器"]
    J --> J2["awesom_ddr_ctrl<br/>DDR控制器"]

    style A fill:#4CAF50,color:#fff
    style B fill:#FFC107,color:#000
    style C fill:#2196F3,color:#fff
    style D fill:#9C27B0,color:#fff
    style E fill:#FF5722,color:#fff
    style F fill:#00BCD4,color:#fff
    style G fill:#795548,color:#fff
    style H fill:#E91E63,color:#fff
    style I fill:#607D8B,color:#fff
    style J fill:#455A64,color:#fff
```

### 3.2 时钟域分布

| 时钟域 | 频率 | 来源 | 用途 |
|--------|------|------|------|
| sys_clk | 125 MHz | PLL (50MHz输入) | 系统主时钟 |
| eth_clk | 125 MHz | sys_clk | 以太网MAC时钟 |
| imu_clk | 20 MHz | 可配置时钟源 | IMU SPI通信 |
| mipi_rx_clk | 27 MHz | clk_27m_i | MIPI接收参考时钟 |
| cam_clk | 74.25 MHz | 可配置 | 摄像头像素时钟 |
| usb_if_clk | 100 MHz | EZ-USB | USB接口参考时钟 |
| ddr_clk | 300 MHz | DDR控制器 | DDR接口时钟 |
| timestamp_clk | 1 MHz | sys_clk分频 | 时间戳基准时钟 |

### 3.3 复位域分布

| 复位域 | 复位源 | 说明 |
|--------|--------|------|
| sys_rst_n | 全局复位 | 系统级复位 |
| eth_rst_n | sys_rst_n | 以太网子系统复位 |
| imu_rst_n | sys_rst_n | IMU采集子系统复位 |
| cam_rst_n | sys_rst_n | 摄像头采集子系统复位 |
| sync_rst_n | sys_rst_n | 同步控制子系统复位 |
| fusion_rst_n | sys_rst_n | 数据融合子系统复位 |
| usb_rst_n | sys_rst_n | USB输出子系统复位 |

---

## 4. 子系统详细设计

### 4.1 以太网雷达数据接收子系统

#### 4.1.1 功能概述

通过RGMII接口接收来自激光雷达或毫米波雷达的以太网数据包，解析并提取点云数据和雷达状态信息，同时提取激光雷达的相位信息用于同步触发。

#### 4.1.2 支持的雷达协议

| 雷达类型 | 协议 | 默认端口 | 数据格式 |
|----------|------|----------|----------|
| 激光雷达 | UDP | 2368 | 原始点云数据 |
| 激光雷达 | UDP | 8308 | 姿态/导航数据 |
| 毫米波雷达 | UDP | 7668 | 检测目标列表 |
| 毫米波雷达 | TCP | 7668 | 配置和控制 |

#### 4.1.3 激光雷达相位信息提取

#### 4.1.3 激光雷达相位信息提取

```verilog
// 激光雷达相位触发信号
typedef struct packed {
    logic [31:0] azimuth;        // 方位角 (0.01° resolution)
    logic [15:0] phase_block;    // 相位块编号 (0-3599 for 360°)
    logic [15:0] rotation_count;  // 旋转圈数计数
    logic        trigger_flag;   // 触发标志 (相位块边界)
    logic [31:0] timestamp;      // 对应时间戳
} lidar_phase_t;

// 相位触发条件
// - 连续相位块边界触发
// - 指定相位角触发 (可配置)
// - 每N圈触发一次 (可配置)
```

#### 4.1.4 模块接口定义

```verilog
module awesom_sensor_radar (
    // 系统接口
    input  wire        aclk,
    input  wire        aresetn,

    // RGMII接口
    input  wire        eth_rx_clk,
    input  wire        eth_rx_ctrl,
    input  wire [3:0]  eth_rx_data,

    // 配置接口
    input  wire [7:0]   cfg_addr,
    input  wire [31:0] cfg_wdata,
    input  wire        cfg_wen,
    input  wire        cfg_ren,
    output wire [31:0]  cfg_rdata,

    // 点云数据输出 (AXI-Stream)
    output wire        m_axis_tvalid,
    input  wire        m_axis_tready,
    output wire [127:0] m_axis_tdata,
    output wire        m_axis_tuser,
    output wire [15:0] m_axis_tid,

    // 相位触发输出
    output wire        m_phase_valid,
    output wire [79:0] m_phase_data,

    // 状态输出
    output wire [31:0]  stat_pkt_cnt,
    output wire [31:0]  stat_byte_cnt,
    output wire        stat_link_up
);
```

### 4.2 IMU数据采集子系统

#### 4.2.1 功能概述

通过SPI接口采集BM1088 IMU的六轴惯性数据（3轴加速度+3轴角速度），并提供全局时钟基准用于系统时间同步。

#### 4.2.2 BM1088 IMU规格

| 参数 | 规格 | 说明 |
|------|------|------|
| 加速度计量程 | ±2/4/8/16g | 可配置 |
| 角速度量程 | ±125/250/500/1000/2000 dps | 可配置 |
| 数据输出率 | 1Hz - 4kHz | 可配置 |
| 接口类型 | SPI (4-wire) | 或 I2C |
| 数据位宽 | 16-bit | 每轴 |

#### 4.2.3 IMU数据格式

```verilog
// IMU数据包格式 (112-bit)
typedef struct packed {
    logic [31:0] timestamp;      // 时间戳 (us)
    logic [15:0] acc_x;         // X轴加速度
    logic [15:0] acc_y;         // Y轴加速度
    logic [15:0] acc_z;         // Z轴加速度
    logic [15:0] gyro_x;        // X轴角速度
    logic [15:0] gyro_y;        // Y轴角速度
    logic [15:0] gyro_z;         // Z轴角速度
    logic [7:0]  temp;          // 温度数据
    logic        data_valid;     // 数据有效标志
    logic [7:0]  status;         // 状态标志
} imu_data_t;
```

### 4.3 时间同步子系统

#### 4.3.1 功能概述

以IMU采样时钟为基准，构建全局时间戳（Global Timestamp），为所有传感器数据提供统一的时间参考基准。

#### 4.3.2 时间戳规格

| 参数 | 规格 | 说明 |
|------|------|------|
| 时间戳精度 | 1 μs | 微秒级分辨率 |
| 时间戳宽度 | 64-bit | 可表示 > 400,000 年 |
| 溢出周期 | > 400,000 年 | 以1MHz计时 |
| 同步精度 | < 10 μs | 系统内各模块 |

#### 4.3.3 时间戳格式

```verilog
// 全局时间戳格式 (64-bit)
typedef struct packed {
    logic [31:0] seconds;       // 秒计数
    logic [31:0] microseconds;  // 微秒计数
} global_timestamp_t;
```

### 4.4 摄像头采集子系统

#### 4.4.1 功能概述

通过MIPI接口接收摄像头视频数据，支持外部触发模式和自由运行模式。摄像头触发同步由相位触发同步子系统控制。

#### 4.4.2 MIPI接口规格

| 参数 | 规格 | 说明 |
|------|------|------|
| 接口类型 | MIPI D-PHY 2.5G | 4-lane接收 |
| 协议 | CSI-2 | 摄像头串行接口 |
| 最大带宽 | 10 Gbps | 4-lane × 2.5Gbps |
| 支持分辨率 | 最高4K | 3840×2160 |
| 像素格式 | RAW8/10/12, RGB888, YUV422 | 可配置 |

#### 4.4.3 摄像头工作模式

| 模式 | 说明 | 触发源 |
|------|------|--------|
| 自由运行 | 摄像头按内部时钟连续输出 | 内部时钟 |
| 外部触发 | FPGA控制曝光开始时刻 | 相位触发同步模块 |
| 同步触发 | 与激光雷达相位同步 | 相位触发同步模块 |

#### 4.4.4 模块接口定义

```verilog
module awesom_sensor_mipi_rx (
    // 系统接口
    input  wire        aclk,
    input  wire        aresetn,

    // MIPI D-PHY接口
    input  wire        mipi_rx_clk_p/n,
    input  wire [3:0]  mipi_rx_data_p/n,

    // 配置接口
    input  wire [7:0]   cfg_addr,
    input  wire [31:0] cfg_wdata,
    input  wire        cfg_wen,
    input  wire        cfg_ren,
    output wire [31:0]  cfg_rdata,

    // 触发控制输入
    input  wire        cam_trigger_i,    // 触发信号
    input  wire [63:0] trigger_timestamp_i, // 触发时间戳

    // 视频数据输出 (AXI-Stream)
    output wire        m_axis_tvalid,
    input  wire        m_axis_tready,
    output wire [127:0] m_axis_tdata,
    output wire        m_axis_tuser,      // 帧起始
    output wire        m_axis_tlast,       // 帧结束

    // 状态输出
    output wire [31:0]  stat_frame_cnt,
    output wire [31:0]  stat_line_cnt,
    output wire        stat_mipi_phy_ready
);
```

### 4.5 相位触发同步子系统 ⭐

#### 4.5.1 功能概述

利用激光雷达的相位信息触发摄像头图像捕捉，实现传感器间的精确时间同步。这是本系统的核心同步机制。

#### 4.5.2 同步原理

```
激光雷达扫描原理：
- 激光雷达内部旋转镜以固定速度扫描 (如10Hz = 100ms/圈)
- 每个扫描周期产生360个相位块 (每个相位块1°)
- 相位块边界产生相位脉冲信号
- 相位脉冲携带精确的时间戳信息

同步机制：
1. 激光雷达发送UDP数据包 (包含时间戳和相位信息)
2. FPGA解析数据包，提取相位块边界
3. 在指定相位角产生摄像头触发信号
4. 摄像头在触发信号后开始曝光
5. 考虑触发延时和曝光延时进行补偿

典型延时分析：
- 激光雷达相位检测延时: ~50ns
- FPGA处理延时: ~100ns
- 触发信号输出延时: ~20ns
- 摄像头触发响应延时: ~100ns (取决于摄像头型号)
- 摄像头曝光开始延时: ~1-5μs (滚动快门) / ~50ns (全局快门)
- MIPI数据输出延时: ~1-10ms (取决于分辨率)
```

#### 4.5.3 同步模式

| 模式 | 说明 | 适用场景 |
|------|------|----------|
| 相位固定角触发 | 在指定相位角触发 (如0°, 90°, 180°, 270°) | 4路摄像头同步 |
| 相位连续触发 | 每个相位块边界都触发 | 高频率图像采集 |
| 相位间隔触发 | 每隔N个相位块触发一次 | 降低图像采集频率 |
| 混合触发 | 不同摄像头不同相位角 | 多摄像头错位采集 |

#### 4.5.4 模块接口定义

```verilog
module awesom_sensor_phase_sync (
    // 系统接口
    input  wire        aclk,
    input  wire        aresetn,

    // 激光雷达相位输入
    input  wire        s_phase_valid,
    input  wire [79:0] s_phase_data,

    // 全局时间戳
    input  wire [63:0] global_timestamp_i,

    // 配置接口
    input  wire [7:0]   cfg_addr,
    input  wire [31:0] cfg_wdata,
    input  wire        cfg_wen,
    input  wire        cfg_ren,
    output wire [31:0]  cfg_rdata,

    // 摄像头触发输出
    output wire        cam0_trigger_o,
    output wire [63:0] cam0_trigger_ts_o,
    output wire        cam1_trigger_o,
    output wire [63:0] cam1_trigger_ts_o,
    output wire        cam2_trigger_o,
    output wire [63:0] cam2_trigger_ts_o,
    output wire        cam3_trigger_o,
    output wire [63:0] cam3_trigger_ts_o,

    // 状态输出
    output wire [31:0]  stat_trigger_cnt,
    output wire [31:0]  stat_phase_cnt,
    output wire [15:0]  stat_current_phase,
    output wire        stat_sync_locked
);
```

### 4.6 延时补偿子系统 ⭐

#### 4.6.1 功能概述

计算和管理各模块的延时，实现精确的传感器时间同步。

#### 4.6.2 延时分类

| 延时类型 | 说明 | 典型值 | 补偿方式 |
|----------|------|--------|----------|
| 雷达相位检测延时 | 雷达内部相位检测延时 | 50ns | 标定值 |
| FPGA处理延时 | 数据解析和触发生成 | 100ns | 实测 |
| 触发信号传输延时 | 触发信号到摄像头延时 | 20ns | 标定值 |
| 摄像头响应延时 | 触发到曝光开始 | 100ns-5μs | 标定值 |
| 摄像头曝光延时 | 曝光开始到数据输出 | 1-10ms | 帧头时间戳 |
| MIPI接收延时 | 数据串行传输延时 | <1μs | 帧头时间戳 |
| DDR写入延时 | 数据写入DDR延时 | <1μs | DDR响应时间戳 |

#### 4.6.3 延时补偿模型

```verilog
// 延时补偿计算
// 图像真实曝光时间 = 触发时间戳 + 触发延时补偿
// 图像时间戳 = MIPI帧头时间戳 - MIPI传输延时

// 触发延时组成
trigger_delay = fpga_proc_delay    // FPGA处理延时 (配置)
             + signal_tranceive_delay  // 信号传输延时 (配置)
             + camera_response_delay;  // 摄像头响应延时 (配置)

// 图像时间戳修正
image_timestamp_corrected = image_timestamp_raw
                          - mipi_tx_delay
                          - camera_exposure_delay;

// 融合时间窗口
// 有效点云: 图像曝光时间 ± 同步窗口
fusion_window_start = image_exposure_time - sync_window;
fusion_window_end = image_exposure_time + sync_window;
```

#### 4.6.4 延时补偿寄存器

| 地址 | 名称 | 访问 | 说明 |
|------|------|------|------|
| 0x100 | DELAY_FPGA_PROC | RW | FPGA处理延时 (ns) |
| 0x101 | DELAY_SIGNAL_TRANCEIVE | RW | 信号传输延时 (ns) |
| 0x102 | DELAY_CAM_RESPONSE | RW | 摄像头响应延时 (ns) |
| 0x103 | DELAY_MIPI_TX | RW | MIPI传输延时 (ns) |
| 0x104 | DELAY_CAM_EXPOSURE | RW | 摄像头曝光延时 (ns) |
| 0x105 | DELAY_SYNC_WINDOW | RW | 同步窗口大小 (ns) |
| 0x106 | DELAY_CAL_STATUS | RO | 校准状态 |
| 0x107 | DELAY_CAL_TRIGGER | WO | 触发校准测量 |

### 4.7 数据融合子系统

#### 4.7.1 功能概述

将雷达点云数据、摄像头视频数据与IMU姿态数据进行时间和空间对齐，生成融合数据包。

#### 4.7.2 融合算法概述

```
融合流程：
1. 时间戳对齐
   - 雷达数据时间戳 → 全局时间戳
   - 图像数据时间戳 → 全局时间戳 (含延时补偿)
   - IMU姿态插值/外推

2. 空间坐标变换
   - 雷达坐标系 → IMU坐标系 (外参)
   - 摄像头坐标系 → IMU坐标系 (外参标定)
   - IMU坐标系 → 载体坐标系
   - 载体坐标系 → 全局坐标系 (可选)

3. 同步窗口融合
   - 在图像曝光时间窗口内选择点云数据
   - 点云到图像投影 (可选)

4. 数据打包
   - 融合点云 + 图像元数据 + 姿态四元数 + 时间戳
   - 添加数据质量标志
```

#### 4.7.3 坐标系定义

| 坐标系 | 说明 | 变换关系 |
|--------|------|----------|
| 雷达坐标系 | 激光雷达/毫米波雷达本地坐标系 | 原始数据 |
| 摄像头坐标系 | 摄像头传感器平面坐标系 | 原始数据 |
| IMU坐标系 | BM1088传感器坐标系 | 安装偏移 |
| 载体坐标系 | 车辆/机器人本体坐标系 | 外参标定 |
| 全局坐标系 | 地球坐标系 (NED/ENU) | 需要GNSS融合 |

#### 4.7.4 外参标定参数

```verilog
// 外参标定参数 (存储在寄存器或BRAM)
typedef struct packed {
    // 雷达到IMU外参
    logic [31:0] lidar_to_imu_offset_x;  // X方向偏移 (mm, Q16.16)
    logic [31:0] lidar_to_imu_offset_y;  // Y方向偏移 (mm)
    logic [31:0] lidar_to_imu_offset_z;  // Z方向偏移 (mm)
    logic [31:0] lidar_to_imu_quat_w;    // 四元数W
    logic [31:0] lidar_to_imu_quat_x;    // 四元数X
    logic [31:0] lidar_to_imu_quat_y;    // 四元数Y
    logic [31:0] lidar_to_imu_quat_z;    // 四元数Z

    // 摄像头到IMU外参 (每个摄像头独立)
    logic [31:0] cam0_to_imu_offset_x;
    logic [31:0] cam0_to_imu_offset_y;
    logic [31:0] cam0_to_imu_offset_z;
    logic [31:0] cam0_to_imu_quat_w;
    logic [31:0] cam0_to_imu_quat_x;
    logic [31:0] cam0_to_imu_quat_y;
    logic [31:0] cam0_to_imu_quat_z;

    logic [31:0] cam0_intrinsic_fx;  // 焦距X
    logic [31:0] cam0_intrinsic_fy;  // 焦距Y
    logic [31:0] cam0_intrinsic_cx;  // 主点X
    logic [31:0] cam0_intrinsic_cy;  // 主点Y
    logic [15:0] cam0_resolution_w;  // 图像宽度
    logic [15:0] cam0_resolution_h;  // 图像高度
} extrinsic_calib_t;
```

#### 4.7.5 融合数据格式

```verilog
// 融合数据包格式
typedef struct packed {
    // 包头 (48 bytes)
    logic [7:0]   pkt_header;      // 0xA5 包头标识
    logic [7:0]   pkt_version;     // 协议版本
    logic [15:0]  pkt_type;        // 包类型
    logic [15:0]  pkt_length;      // 包长度
    logic [31:0]  pkt_seq;         // 包序列号
    logic [63:0]  global_timestamp; // 全局时间戳

    // 图像信息 (24 bytes)
    logic [15:0]  image_width;     // 图像宽度
    logic [15:0]  image_height;    // 图像高度
    logic [15:0]  image_cam_id;    // 摄像头ID
    logic [15:0]  image_format;    // 图像格式
    logic [63:0]  image_timestamp; // 图像时间戳 (修正后)
    logic [31:0]  image_seq;       // 图像帧号

    // 姿态信息 (20 bytes)
    logic [31:0]  quat_w;         // 四元数 W (Q24.7)
    logic [31:0]  quat_x;         // 四元数 X
    logic [31:0]  quat_y;         // 四元数 Y
    logic [31:0]  quat_z;         // 四元数 Z
    logic [31:0]  euler_roll;     // 横滚角 (deg × 1e6)
    logic [31:0]  euler_pitch;    // 俯仰角
    logic [31:0]  euler_yaw;      // 航向角

    // 同步信息 (16 bytes)
    logic [31:0]  sync_window;     // 同步窗口大小
    logic [31:0]  point_count;     // 融合点数量
    logic [31:0]  lidar_phase;    // 触发相位角
    logic [31:0]  trigger_delay;   // 实际触发延时

    // 状态信息 (8 bytes)
    logic [15:0]  fusion_status;   // 融合状态
    logic [15:0]  radar_status;    // 雷达状态
    logic [15:0]  cam_status;      // 摄像头状态
    logic [15:0]  imu_status;      // IMU状态
    logic [15:0]  crc16;          // CRC校验

    // 点云数据 (可变长度, N × 16 bytes)
    // lidar_point_t points[];
} fusion_pkt_t;
```

#### 4.7.6 模块接口定义

```verilog
module awesom_sensor_fusion_core (
    // 系统接口
    input  wire        aclk,
    input  wire        aresetn,

    // 时间戳输入
    input  wire [63:0] global_timestamp_i,
    input  wire        timestamp_valid_i,

    // 雷达数据输入 (AXI-Stream)
    input  wire        s_radar_tvalid,
    output wire        s_radar_tready,
    input  wire [127:0] s_radar_tdata,
    input  wire        s_radar_tuser,

    // 摄像头数据输入 (AXI-Stream)
    input  wire        s_cam_tvalid,
    output wire        s_cam_tready,
    input  wire [127:0] s_cam_tdata,
    input  wire        s_cam_tuser,
    input  wire        s_cam_tlast,

    // IMU数据输入
    input  wire        s_imu_tvalid,
    input  wire [111:0] s_imu_tdata,

    // 触发同步信息
    input  wire        s_trigger_valid,
    input  wire [63:0] s_trigger_ts,

    // 配置接口
    input  wire [7:0]   cfg_addr,
    input  wire [31:0] cfg_wdata,
    input  wire        cfg_wen,
    input  wire        cfg_ren,
    output wire [31:0]  cfg_rdata,

    // 融合数据输出 (AXI-Stream)
    output wire        m_fusion_tvalid,
    input  wire        m_fusion_tready,
    output wire [255:0] m_fusion_tdata,
    output wire        m_fusion_tuser,
    output wire        m_fusion_tlast,

    // 状态输出
    output wire [31:0]  stat_fusion_cnt,
    output wire [31:0]  stat_drop_cnt,
    output wire [31:0]  stat_sync_window
);
```

### 4.8 USB输出子系统

#### 4.8.1 功能概述

将通过EZ-USB控制器将融合数据包传输给上位机。

#### 4.8.2 USB接口规格

| 参数 | 规格 | 说明 |
|------|------|------|
| USB标准 | USB 3.2 Gen1×1/Gen2×1/Gen2×2 | 取决于核心板版本 |
| 传输模式 | BULK OUT/IN | 批量传输 |
| 端点配置 | 端点2 IN (融合数据) | 可配置 |
| 最大包大小 | 1KB / 4KB | 取决于FX控制器 |
| 缓冲区 | 16KB × 4 | 乒乓缓冲 |

---

## 5. 全局寄存器空间设计

### 5.1 寄存器空间架构

基于 **1 个 BRAM 块** (10bit × 8K = 80Kbit，总容量)
使用 **8Kb** (8,192 × 8bit 寄存器)

### 5.2 寄存器地址映射

| 地址范围 | 用途 | 大小 | 说明 |
|----------|------|------|------|
| 0x0000-0x003F | 全局控制寄存器组 | 64 字节 | 系统级控制 |
| 0x0040-0x005F | 时间同步模块 | 32 字节 | 时间戳管理 |
| 0x0060-0x007F | 以太网模块 | 32 字节 | 雷达数据接收 |
| 0x0080-0x009F | IMU模块 | 32 字节 | IMU配置和数据 |
| 0x00A0-0x00AF | 摄像头模块0 | 16 字节 | 摄像头0配置 |
| 0x00B0-0x00BF | 摄像头模块1 | 16 字节 | 摄像头1配置 |
| 0x00C0-0x00CF | 摄像头模块2 | 16 字节 | 摄像头2配置 |
| 0x00D0-0x00DF | 摄像头模块3 | 16 字节 | 摄像头3配置 |
| 0x00E0-0x00FF | 相位触发同步模块 | 32 字节 | 同步控制 |
| 0x0100-0x011F | 延时补偿模块 | 32 字节 | 延时校准 |
| 0x0120-0x013F | 融合模块 | 32 字节 | 数据融合配置 |
| 0x0140-0x015F | USB模块 | 32 字节 | USB输出配置 |
| 0x0160-0x017F | DDR模块 | 32 字节 | 存储管理 |
| 0x0200-0x027F | 外参标定参数 | 128 字节 | 外参存储 |
| 0x0300-0x03FF | 状态寄存器 | 256 字节 | 系统状态监控 |
| ... | ... | ... | ... |

### 5.3 全局控制寄存器定义

| 地址 | 名称 | 访问 | 说明 |
|------|------|------|------|
| 0x00 | REG_VERSION | RO | 寄存器空间版本号 |
| 0x01 | REG_BUILD_DATE | RO | 构建日期 |
| 0x02 | REG_FPGA_TYPE | RO | FPGA 器件型号 |
| 0x03 | REG_DESIGN_ID | RO | 设计标识符 (0x53464C53 = "SFLS") |
| 0x10 | SYS_CTRL | RW | 系统控制 |
| 0x11 | SYS_STATUS | RO | 系统状态 |
| 0x12 | SYS_IRQ_EN | RW | 中断使能 |
| 0x13 | SYS_IRQ_STAT | RW1C | 中断状态 |
| 0x14 | SYS_CLK_FREQ | RO | 系统时钟频率 |
| 0x15 | SYS_TEMP | RO | FPGA温度 |
| 0x20 | MOD_ENABLE_0 | RW | 模块 0-7 使能 |
| 0x21 | MOD_ENABLE_1 | RW | 模块 8-15 使能 |

### 5.4 模块使能寄存器定义

| Bit | 模块 | 说明 |
|-----|------|------|
| 0 | ETH_RX | 以太网雷达接收 |
| 1 | IMU | IMU采集 |
| 2 | CAM0 | 摄像头0 |
| 3 | CAM1 | 摄像头1 |
| 4 | CAM2 | 摄像头2 |
| 5 | CAM3 | 摄像头3 |
| 6 | PHASE_SYNC | 相位触发同步 |
| 7 | FUSION | 数据融合 |
| 8 | USB | USB输出 |

### 5.5 相位触发同步寄存器定义

| 地址 | 名称 | 访问 | 说明 |
|------|------|------|------|
| 0xE0 | SYNC_CTRL | RW | 同步控制 |
| 0xE1 | SYNC_MODE | RW | 同步模式 |
| 0xE2 | SYNC_TRIGGER_PHASE | RW | 触发相位角 |
| 0xE3 | SYNC_TRIGGER_INTERVAL | RW | 触发间隔 |
| 0xE4 | SYNC_CAM0_PHASE | RW | 摄像头0触发相位 |
| 0xE5 | SYNC_CAM1_PHASE | RW | 摄像头1触发相位 |
| 0xE6 | SYNC_CAM2_PHASE | RW | 摄像头2触发相位 |
| 0xE7 | SYNC_CAM3_PHASE | RW | 摄像头3触发相位 |
| 0xE8 | SYNC_STATUS | RO | 同步状态 |
| 0xE9 | SYNC_PHASE_CNT | RO | 相位计数 |
| 0xEA | SYNC_TRIGGER_CNT | RO | 触发计数 |
| 0xEB | SYNC_LAST_TRIGGER | RO | 最近触发时间戳 |

### 5.6 延时补偿寄存器定义

| 地址 | 名称 | 访问 | 说明 |
|------|------|------|------|
| 0x100 | DELAY_FPGA_PROC | RW | FPGA处理延时 (ns) |
| 0x101 | DELAY_SIGNAL_TRANCEIVE | RW | 信号传输延时 (ns) |
| 0x102 | DELAY_CAM_RESPONSE | RW | 摄像头响应延时 (ns) |
| 0x103 | DELAY_MIPI_TX | RW | MIPI传输延时 (ns) |
| 0x104 | DELAY_CAM_EXPOSURE | RW | 摄像头曝光延时 (ns) |
| 0x105 | DELAY_SYNC_WINDOW | RW | 同步窗口大小 (ns) |
| 0x106 | DELAY_CAL_STATUS | RO | 校准状态 |
| 0x107 | DELAY_CAL_TRIGGER | WO | 触发校准测量 |

### 5.7 摄像头配置寄存器定义

| 地址 | 名称 | 访问 | 说明 |
|------|------|------|------|
| 0xA0/0xB0/0xC0/0xD0 | CAM_CTRL | RW | 摄像头控制 |
| 0xA1/0xB1/0xC1/0xD1 | CAM_FORMAT | RW | 像素格式 |
| 0xA2/0xB2/0xC2/0xD2 | CAM_WIDTH | RW | 图像宽度 |
| 0xA3/0xB3/0xC3/0xD3 | CAM_HEIGHT | RW | 图像高度 |
| 0xA4/0xB4/0xC4/0xD4 | CAM_TRIGGER_MODE | RW | 触发模式 |
| 0xA5/0xB5/0xC5/0xD5 | CAM_STATUS | RO | 摄像头状态 |
| 0xA6/0xB6/0xC6/0xD6 | CAM_FRAME_CNT | RO | 帧计数 |

---

## 6. 时钟和时间同步设计

### 6.1 时钟架构

```mermaid
flowchart TB
    CLK50["50MHz<br/>clk_50m_i"] --> PLL["PLL (Efinix)"]
    CLK33["33.33MHz<br/>clk_33m_i"] -->|DDR参考| PLL
    CLK27["27MHz<br/>clk_27m_i"] -->|MIPI参考| PLL
    PLL -->|125MHz| SYS_CLK["sys_clk<br/>系统主时钟"]

    SYS_CLK -->|div125| TS_CLK["timestamp_clk<br/>1MHz 时间基准"]

    SYS_CLK --> ETH_MGR["以太网时钟管理器"]
    ETH_MGR -->|125MHz| ETH_CLK["eth_clk<br/>以太网MAC时钟"]

    SYS_CLK --> IMU_CLKMGR["IMU时钟管理器"]
    IMU_CLKMGR -->|20MHz| IMU_CLK["imu_clk<br/>IMU SPI时钟"]

    SYS_CLK --> CAM_CLKMGR["摄像头时钟管理器"]
    CAM_CLKMGR -->|74.25MHz| CAM_CLK["cam_clk<br/>摄像头像素时钟"]

    PLL -->|300MHz| DDR_CLK["ddr_clk<br/>DDR接口时钟"]

    style PLL fill:#4CAF50,color:#fff
    style SYS_CLK fill:#2196F3,color:#fff
    style TS_CLK fill:#FF5722,color:#fff
    style ETH_CLK fill:#9C27B0,color:#fff
    style IMU_CLK fill:#00BCD4,color:#fff
    style CAM_CLK fill:#795548,color:#fff
    style DDR_CLK fill:#607D8B,color:#fff
```

### 6.2 时间同步架构

```mermaid
flowchart TB
    subgraph TIME_BASE["时间基准源"]
        IMU_SAMPLE["IMU采样时钟<br/>1kHz - 4kHz"]
        RADAR_PHASE["激光雷达相位脉冲<br/>10-20Hz"]
        GNSS["GNSS时间基准<br/>PPS信号 (可选)"]
        NTP["NTP网络时间<br/>(可选)"]
    end

    subgraph TIMESTAMP_GEN["时间戳生成"]
        TS_COUNTER["64-bit计数器"]
        SYNC_FSM["同步状态机"]
        PHASE_DET["相位检测器"]
    end

    subgraph SYNC_CTRL["同步控制"]
        PHASE_TRIGGER["相位触发逻辑"]
        DELAY_COMP["延时补偿计算"]
        CAM_TRIGGER["摄像头触发输出"]
    end

    IMU_SAMPLE --> TS_COUNTER
    RADAR_PHASE --> PHASE_DET
    PHASE_DET -->|相位事件| PHASE_TRIGGER
    GNSS -->|PPS| SYNC_FSM
    NTP -->|NTP| SYNC_FSM
    SYNC_FSM -->|校正| TS_COUNTER

    TS_COUNTER --> GLOBAL_TS["全局时间戳<br/>timestamp"]
    GLOBAL_TS --> PHASE_TRIGGER
    PHASE_TRIGGER --> DELAY_COMP
    DELAY_COMP --> CAM_TRIGGER

    GLOBAL_TS --> RADAR["雷达数据"]
    GLOBAL_TS --> CAM["摄像头数据"]
    GLOBAL_TS --> IMU["IMU数据"]
    GLOBAL_TS --> FUSION["融合数据"]
    CAM_TRIGGER --> CAM["摄像头触发"]

    style TIME_BASE fill:#E3F2FD,stroke:#1565C0
    style TIMESTAMP_GEN fill:#FFF3E0,stroke:#E65100
    style SYNC_CTRL fill:#E8F5E9,stroke:#2E7D32
    style GLOBAL_TS fill:#FFEBEE,stroke:#C62828
```

### 6.3 同步时序图

```
同步时序示意图：

激光雷达:
  相位块:   |----|----|----|----|----|----|----|----|
  相位脉冲:    ▲    ▲    ▲    ▲    ▲    ▲    ▲    ▲
              (每1°产生一个脉冲，360个脉冲/圈)

FPGA处理:
  相位检测:    └─┐   └─┐   └─┐   └─┐   └─┐
               ◄─►    ◄─►    ◄─►    ◄─►
               ~100ns 处理延时

延时补偿:
  触发时间:       │ ←── FPGA处理延时 ──→ │
                 │ ←─ 信号传输延时 ──→ │
                 │ ←─ 摄像头响应延时 ──→ │

摄像头触发:
  触发信号:                         ┌──┐
                                    │  │
                                    └──┘
                                    ▲
                              触发时间点

摄像头曝光:
  曝光窗口:                              ╔══════════╗
                                          ║ 曝光中... ║
                                        ╔══════════╝
                                        ▲
                                  曝光开始时间

MIPI输出:
  数据输出:                                        ───▶ [图像数据] ───▶
                                                    ▲
                                              MIPI传输延时

时间戳修正:
  实际曝光时间 = 触发时间 + 触发延时总和
  图像时间戳 = MIPI帧头时间 - MIPI传输延时
```

---

## 7. 数据格式规范

### 7.1 雷达数据包格式

#### 7.1.1 激光雷达原始数据

```verilog
// 激光雷达 UDP 包格式
typedef struct packed {
    logic [15:0]  header;        // 0xAADD 包头
    logic [15:0]  version;        // 协议版本
    logic [15:0]  port;           // 源端口
    logic [15:0]  data_len;       // 数据长度
    logic [31:0]  timestamp;      // 时间戳 (us)
    logic [31:0]  sequence;       // 包序列号
    logic [7:0]   point_data[];   // 点云数据 (可变长度)
} radar_udp_pkt_t;

// 单点数据结构 (16 bytes)
typedef struct packed {
    logic [15:0] x;           // X坐标 (mm)
    logic [15:0] y;           // Y坐标 (mm)
    logic [15:0] z;           // Z坐标 (mm)
    logic [15:0] intensity;  // 反射强度
    logic [15:0] ring;        // 通道编号
    logic [15:0] timestamp;   // 相对时间戳
} lidar_point_t;
```

#### 7.1.2 毫米波雷达数据

```verilog
// 毫米波雷达检测目标格式
typedef struct packed {
    logic [15:0]  track_id;      // 目标ID
    logic [31:0]  pos_x;         // X坐标 (mm)
    logic [31:0]  pos_y;         // Y坐标 (mm)
    logic [31:0]  pos_z;         // Z坐标 (mm)
    logic [15:0]  vel_x;         // X方向速度 (mm/s)
    logic [15:0]  vel_y;         // Y方向速度 (mm/s)
    logic [15:0]  vel_z;         // Z方向速度 (mm/s)
    logic [15:0]  acc_x;         // X方向加速度
    logic [15:0]  acc_y;         // Y方向加速度
    logic [15:0]  acc_z;         // Z方向加速度
    logic [7:0]   snr;           // 信噪比
    logic [7:0]   confidence;   // 置信度
} radar_target_t;
```

### 7.2 摄像头数据格式

```verilog
// 摄像头帧数据格式 (MIPI CSI-2)
typedef struct packed {
    logic [15:0]  frame_width;    // 帧宽度
    logic [15:0]  frame_height;   // 帧高度
    logic [7:0]   pixel_format;   // 像素格式
    logic [7:0]   cam_id;         // 摄像头ID
    logic [63:0]  frame_timestamp; // 帧时间戳
    logic [31:0]  frame_number;    // 帧编号
    logic [15:0]  trigger_source; // 触发源
    logic [15:0]  exposure_time;  // 曝光时间 (us)
} cam_frame_header_t;

// 像素格式定义
typedef enum {
    CAM_FMT_RAW8 = 8'h01,
    CAM_FMT_RAW10 = 8'h02,
    CAM_FMT_RAW12 = 8'h03,
    CAM_FMT_RGB888 = 8'h04,
    CAM_FMT_YUV422 = 8'h05
} cam_pixel_format_t;
```

### 7.3 融合数据包格式

```verilog
// 融合数据包完整格式
typedef struct packed {
    // 包头 (48 bytes)
    logic [7:0]   sync;          // 0xA5 同步字
    logic [7:0]   version;       // 协议版本
    logic [15:0]  pkt_type;      // 包类型
    logic [15:0]  pkt_length;    // 包长度
    logic [31:0]  pkt_seq;       // 包序列号
    logic [63:0]  timestamp;     // 全局时间戳

    // 图像信息 (24 bytes)
    logic [15:0]  image_width;   // 图像宽度
    logic [15:0]  image_height;  // 图像高度
    logic [15:0]  image_cam_id;  // 摄像头ID
    logic [15:0]  image_format;  // 图像格式
    logic [63:0]  image_timestamp; // 图像时间戳
    logic [31:0]  image_seq;      // 图像帧号

    // 姿态信息 (20 bytes)
    logic [31:0]  quat_w;        // 四元数 W (Q24.7)
    logic [31:0]  quat_x;        // 四元数 X
    logic [31:0]  quat_y;        // 四元数 Y
    logic [31:0]  quat_z;        // 四元数 Z
    logic [31:0]  euler_roll;   // 横滚角 (deg × 1e6)
    logic [31:0]  euler_pitch;  // 俯仰角
    logic [31:0]  euler_yaw;    // 航向角

    // 同步信息 (16 bytes)
    logic [31:0]  sync_window;   // 同步窗口大小
    logic [31:0]  point_count;   // 融合点数量
    logic [31:0]  lidar_phase;   // 触发相位角
    logic [31:0]  trigger_delay; // 实际触发延时

    // IMU原始数据 (16 bytes)
    logic [15:0]  acc_x;
    logic [15:0]  acc_y;
    logic [15:0]  acc_z;
    logic [15:0]  gyro_x;
    logic [15:0]  gyro_y;
    logic [15:0]  gyro_z;
    logic [15:0]  imu_temp;

    // 状态信息 (8 bytes)
    logic [15:0]  fusion_status; // 融合状态
    logic [15:0]  radar_status;   // 雷达状态
    logic [15:0]  cam_status;     // 摄像头状态
    logic [15:0]  imu_status;     // IMU状态
    logic [15:0]  crc16;          // CRC校验

    // 点云数据 (可变长度, N × 16 bytes)
    lidar_point_t points[];
} fusion_pkt_t;

// USB传输包类型
typedef enum {
    USB_PKT_FUSION = 8'h01,      // 融合数据包
    USB_PKT_RAW_RADAR = 8'h02,   // 原始雷达数据
    USB_PKT_RAW_IMU = 8'h03,     // 原始IMU数据
    USB_PKT_RAW_CAM = 8'h04,     // 原始摄像头数据
    USB_PKT_VIDEO_STREAM = 8'h05, // 视频流数据
    USB_PKT_STATUS = 8'h06,      // 系统状态包
    USB_PKT_DEBUG = 8'h07        // 调试数据包
} usb_pkt_type_t;
```

### 7.4 图像数据传输格式 ⭐

#### 7.4.1 设计考量

由于图像数据通常较大（单帧4K图像可达约30Mb），需要通过USB传输时需要考虑：
- **USB包大小限制**：EZ-USB FX5/FX10/FX20最大包大小为4KB
- **带宽限制**：USB 3.2 Gen1×1理论带宽5Gbps，实际可用约3Gbps
- **传输策略**：分包传输，包含帧头和分片信息

#### 7.4.2 图像传输分包策略

```verilog
// 图像帧传输结构
// 单帧图像分为多个USB包传输，每个包包含：
// 1. 帧头信息（32 bytes）
// 2. 图像分片数据（可变长度，最大~4KB）
// 3. 帧尾校验

// 图像帧头 (32 bytes)
typedef struct packed {
    logic [7:0]   frame_sync;      // 帧同步字 0xFF
    logic [7:0]   pkt_type;        // 包类型 = 0x04
    logic [15:0]  frame_id;        // 帧ID
    logic [15:0]  total_packets;   // 总包数
    logic [15:0]  packet_index;    // 当前包序号 (0-based)
    logic [15:0]  payload_len;     // 当前包负载长度
    logic [63:0]  frame_timestamp; // 帧时间戳
    logic [15:0]  image_width;     // 图像宽度
    logic [15:0]  image_height;    // 图像高度
    logic [7:0]   pixel_format;    // 像素格式
    logic [7:0]   cam_id;           // 摄像头ID
    logic [15:0]  reserved;        // 保留
    logic [15:0]  crc16;           // 帧头CRC
} image_frame_header_t;

// 图像分片格式
// 每个USB包的实际负载格式
typedef struct packed {
    logic [31:0]  header;         // 帧头 (32 bytes)
    logic [7:0]   payload[];      // 图像数据负载 (最大~4064 bytes)
    logic [15:0]  payload_crc;    // 负载CRC
} image_packet_t;

// 传输示例
/*
帧传输流程:

帧头包 (packet_index = 0):
  header: {frame_sync=0xFF, total_packets=7500, frame_id=1234, ...}
  payload: 前4064字节图像数据
  payload_crc: CRC16

分片包1 (packet_index = 1):
  header: {frame_sync=0xFF, packet_index=1, ...}
  payload: 接下来4064字节
  payload_crc: CRC16

...

最后一个分片包:
  header: {frame_sync=0xFF, packet_index=7499, payload_len=实际长度, ...}
  payload: 最后<4064字节
  payload_crc: CRC16
*/
```

#### 7.4.3 融合数据包图像字段

```verilog
// 融合数据包中的图像引用信息
// 融合数据包本身不包含完整图像数据
// 仅包含图像的引用信息，用于与图像帧关联

typedef struct packed {
    // 包头 (48 bytes)
    logic [7:0]   sync;          // 0xA5 同步字
    logic [7:0]   version;       // 协议版本
    logic [15:0]  pkt_type;      // 包类型
    logic [15:0]  pkt_length;    // 包长度
    logic [31:0]  pkt_seq;       // 包序列号
    logic [63:0]  timestamp;     // 全局时间戳

    // 图像信息 (32 bytes)
    logic [15:0]  image_width;   // 图像宽度
    logic [15:0]  image_height;  // 图像高度
    logic [15:0]  image_cam_id;  // 摄像头ID
    logic [15:0]  image_format;  // 像素格式
    logic [63:0]  image_timestamp; // 图像时间戳 (修正后)
    logic [31:0]  image_seq;     // 图像帧号
    logic [31:0]  image_frame_id; // 对应图像帧ID (用于关联)
    logic [15:0]  image_packets;  // 图像帧总包数
    logic [15:0]  image_offset;   // 图像在帧中的偏移 (可选)

    // 姿态信息 (20 bytes)
    logic [31:0]  quat_w;        // 四元数 W (Q24.7)
    logic [31:0]  quat_x;        // 四元数 X
    logic [31:0]  quat_y;        // 四元数 Y
    logic [31:0]  quat_z;        // 四元数 Z
    logic [31:0]  euler_roll;    // 横滚角 (deg × 1e6)
    logic [31:0]  euler_pitch;   // 俯仰角
    logic [31:0]  euler_yaw;     // 航向角

    // 同步信息 (16 bytes)
    logic [31:0]  sync_window;    // 同步窗口大小
    logic [31:0]  point_count;   // 融合点数量
    logic [31:0]  lidar_phase;   // 触发相位角
    logic [31:0]  trigger_delay;  // 实际触发延时

    // IMU原始数据 (16 bytes)
    logic [15:0]  acc_x;
    logic [15:0]  acc_y;
    logic [15:0]  acc_z;
    logic [15:0]  gyro_x;
    logic [15:0]  gyro_y;
    logic [15:0]  gyro_z;
    logic [15:0]  imu_temp;

    // 状态信息 (8 bytes)
    logic [15:0]  fusion_status; // 融合状态
    logic [15:0]  radar_status;  // 雷达状态
    logic [15:0]  cam_status;     // 摄像头状态
    logic [15:0]  imu_status;     // IMU状态
    logic [15:0]  crc16;         // CRC校验

    // 点云数据 (可变长度, N × 16 bytes)
    lidar_point_t points[];
} fusion_pkt_t_with_image_ref;
```

#### 7.4.4 传输带宽估算

| 分辨率 | 像素格式 | 每帧大小 | USB包数 (4KB/包) | 传输时间 (5Gbps) |
|--------|----------|----------|-------------------|------------------|
| 1920×1080 | RAW8 | 2.07 MB | 512 | ~3.3 ms |
| 1920×1080 | RAW12 | 3.11 MB | 768 | ~5.0 ms |
| 3840×2160 | RAW8 | 8.29 MB | 2048 | ~13.3 ms |
| 3840×2160 | RAW12 | 12.44 MB | 3072 | ~19.9 ms |

#### 7.4.5 模块接口定义

```verilog
module awesom_sensor_pkt_builder (
    // 系统接口
    input  wire        aclk,
    input  wire        aresetn,

    // 图像数据输入 (AXI-Stream)
    input  wire        s_cam_tvalid,
    output wire        s_cam_tready,
    input  wire [127:0] s_cam_tdata,
    input  wire        s_cam_tuser,      // 帧起始
    input  wire        s_cam_tlast,       // 帧结束

    // 融合数据输入
    input  wire        s_fusion_tvalid,
    input  wire [255:0] s_fusion_tdata,

    // 全局时间戳
    input  wire [63:0] global_timestamp_i,

    // 配置接口
    input  wire [7:0]   cfg_addr,
    input  wire [31:0] cfg_wdata,
    input  wire        cfg_wen,
    input  wire        cfg_ren,
    output wire [31:0]  cfg_rdata,

    // USB数据包输出 (AXI-Stream)
    output wire        m_usb_tvalid,
    input  wire        m_usb_tready,
    output wire [31:0] m_usb_tdata,   // 32-bit USB数据总线
    output wire        m_usb_tuser,    // 包起始
    output wire        m_usb_tlast,     // 包结束

    // 状态输出
    output wire [31:0]  stat_frame_cnt,
    output wire [31:0]  stat_packet_cnt,
    output wire [31:0]  stat_drop_cnt,
    output wire        stat_usb_ready
);
```

---

## 8. VIP接口标准

### 8.1 模块命名规范

> **说明**：以下模块为传感器相关模块（雷达、IMU、摄像头、融合等），遵循统一的VIP接口标准设计。

| 模块类型 | 命名规则 | 示例 |
|----------|----------|------|
| 传感器模块 | awesom_sensor_\<功能\> | awesom_sensor_radar |
| 传感器模块 | awesom_sensor_\<功能\> | awesom_sensor_imu |
| 传感器模块 | awesom_sensor_\<功能\> | awesom_sensor_mipi_rx |
| 传感器模块 | awesom_sensor_\<功能\> | awesom_sensor_phase_sync |
| 传感器模块 | awesom_sensor_\<功能\> | awesom_sensor_fusion_core |

### 8.2 传感器模块接口标准

所有传感器模块遵循统一的VIP接口标准：

```verilog
module awesom_sensor_template #(
    parameter C_DATA_WIDTH = 128,
    parameter C_ADDR_WIDTH = 8,
    parameter C_BUF_DEPTH = 256
) (
    input  wire        aclk,
    input  wire        aresetn,

    input  wire [C_ADDR_WIDTH-1:0]  cfg_addr,
    input  wire [31:0]              cfg_wdata,
    input  wire                      cfg_wen,
    input  wire                      cfg_ren,
    output wire [31:0]              cfg_rdata,

    input  wire                      s_axis_tvalid,
    output wire                      s_axis_tready,
    input  wire [C_DATA_WIDTH-1:0]  s_axis_tdata,
    input  wire                      s_axis_tuser,
    input  wire                      s_axis_tlast,

    output wire                      m_axis_tvalid,
    input  wire                      m_axis_tready,
    output wire [C_DATA_WIDTH-1:0]  m_axis_tdata,
    output wire                      m_axis_tuser,
    output wire                      m_axis_tlast,

    output wire [31:0]              stat_valid_cnt,
    output wire [31:0]              stat_drop_cnt
);
```

---

## 9. 工程目录结构

### 9.1 目录组织

```
fpga/
├── rtl/
│   ├── top/                         # 顶层模块
│   │   └── awesom_sensor_fusion_top.v
│   ├── common/                      # 公共模块
│   │   ├── awesom_clock_mgr.v
│   │   ├── awesom_reg_space.v
│   │   └── awesom_timestamp_gen.v
│   ├── sensor/                        # 传感器模块 (使用VIP接口标准)
│   │   ├── radar/
│   │   │   ├── awesom_sensor_eth_rx.v
│   │   │   ├── awesom_sensor_radar.v
│   │   │   └── awesom_sensor_radar_buf.v
│   │   ├── imu/
│   │   │   ├── awesom_sensor_imu.v
│   │   │   └── awesom_sensor_imu_driver.v
│   │   ├── camera/
│   │   │   ├── awesom_sensor_mipi_rx.v
│   │   │   ├── awesom_sensor_cam_capture.v
│   │   │   └── awesom_sensor_video_buf.v
│   │   ├── sync/
│   │   │   ├── awesom_sensor_phase_sync.v
│   │   │   ├── awesom_sensor_cam_trigger.v
│   │   │   └── awesom_sensor_delay_comp.v
│   │   ├── fusion/
│   │   │   ├── awesom_sensor_fusion_core.v
│   │   │   ├── awesom_sensor_coord_xform.v
│   │   │   ├── awesom_sensor_video_enc.v
│   │   │   └── awesom_sensor_pkt_builder.v
│   │   └── usb/
│   │       ├── awesom_sensor_fx3_if.v
│   │       └── awesom_sensor_usb_buf.v
│   ├── peripheral/                  # 外设接口
│   │   └── awesom_eth_mac.v
│   └── ip/                          # IP核
│       └── mipi/
│
├── sim/                             # 仿真
│   ├── tb_top.v
│   ├── tb_radar_rx.v
│   ├── tb_imu_spi.v
│   ├── tb_mipi_rx.v
│   ├── tb_phase_sync.v
│   ├── tb_fusion.v
│   └── wave.do
│
├── constraints/                     # 约束文件
│   ├── awesom_sensor_fusion.sdc
│   ├── awesom_sensor_fusion.pdc
│   └── timing.xdc
│
└── doc/                            # 设计文档
    ├── SPEC.md
    └── Sensor-Fusion-Design-Spec.md
```

---

## 10. 设计约束

### 10.1 时序约束

| 时钟域 | 频率 | 周期 | 说明 |
|--------|------|------|------|
| sys_clk | 125 MHz | 8 ns | 系统主时钟 |
| eth_clk | 125 MHz | 8 ns | 以太网MAC时钟 |
| imu_clk | 20 MHz | 50 ns | IMU SPI时钟 |
| mipi_rx_clk | 27 MHz | 37 ns | MIPI接收时钟 |
| cam_clk | 74.25 MHz | 13.5 ns | 摄像头像素时钟 |
| usb_if_clk | 100 MHz | 10 ns | USB接口时钟 |
| ddr_clk | 300 MHz | 3.33 ns | DDR接口时钟 |
| timestamp_clk | 1 MHz | 1000 ns | 时间戳基准时钟 |

### 10.2 同步精度约束

| 参数 | 要求 | 说明 |
|------|------|------|
| 触发延时精度 | < 10 ns | 触发信号延时稳定性 |
| 时间戳精度 | < 1 μs | 全局时间戳精度 |
| 同步窗口精度 | < 100 μs | 点云-图像同步窗口 |
| 图像时间戳精度 | < 10 μs | 含延时补偿后精度 |

### 10.3 BRAM使用约束

| 资源类型 | 可用量 | 分配 | 说明 |
|----------|--------|------|------|
| BRAM总数 | 1280块 | - | TJ180总资源 |
| 全局寄存器 | 1块 | 固定 | 系统寄存器 |
| 雷达缓冲 | 8块 | 16KB×4 | 环形缓冲 |
| 摄像头缓冲 | 32块 | 帧缓冲 | DDR+BRAM混合 |
| USB缓冲 | 8块 | 16KB×4 | 乒乓缓冲 |
| DDR乒乓 | 16块 | - | 预留 |

---

## 11. 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| 1.0.0 | 2026-05-10 | AweSOM Team | 初始版本 |
| 1.1.0 | 2026-05-10 | AweSOM Team | 新增摄像头采集子系统、相位触发同步机制、延时补偿模块 |
| 1.2.0 | 2026-05-10 | AweSOM Team | 新增图像数据传输格式，USB分包策略及带宽估算 |

---

## 附录 A. 术语表

| 术语 | 说明 |
|------|------|
| LiDAR | Light Detection and Ranging，激光雷达 |
| Radar | Radio Detection and Ranging，毫米波雷达 |
| IMU | Inertial Measurement Unit，惯性测量单元 |
| GNSS | Global Navigation Satellite System，全球卫星导航系统 |
| PPS | Pulse Per Second，秒脉冲 |
| CSI-2 | Camera Serial Interface 2，摄像头串行接口2 |
| MIPI | Mobile Industry Processor Interface，移动产业处理器接口 |
| RGMII | Reduced Gigabit Media Independent Interface，千兆媒体独立接口 |
| GPIF II | General Programmable Interface II，赛普拉斯USB芯片并行接口 |
| BRAM | Block RAM，FPGA内嵌块RAM |
| AXI | Advanced eXtensible Interface，ARM片上总线协议 |
| FIFO | First In First Out，先进先出缓冲 |
| CRC | Cyclic Redundancy Check，循环冗余校验 |
| 外参 | Extrinsic Parameters，相机/雷达与IMU之间的空间变换关系 |

## 附录 B. 延时补偿计算公式

```
1. 总触发延时:
   T_total = T_fpga + T_signal + T_cam_response

2. 图像真实曝光时间:
   T_exposure = T_trigger + T_total

3. 图像修正时间戳:
   TS_image_corrected = TS_mipi_frame - T_mipi_tx - T_cam_exposure

4. 融合有效窗口:
   T_window_start = T_exposure - T_sync_window
   T_window_end = T_exposure + T_sync_window

5. 点云有效判断:
   if (TS_point >= T_window_start && TS_point <= T_window_end)
       then point is valid for this frame
```

---

**文档结束**
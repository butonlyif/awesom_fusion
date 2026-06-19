# AweSOM Core Board FPGA Top-Level Design Specification

---

**文档信息**

| 属性 | 值 |
|-----|---|
| 文档标题 | AweSOM Core Board FPGA 顶层设计规范 |
| 版本 | 3.0.0 |
| 日期 | 2026-04-26 |
| 作者 | AweSOM Team |
| 状态 | Draft |
| 文档编号 | AWESOM-FPGA-TOP-001 |

---

## 1. 文档概述

### 1.1 目的

本文档定义 AweSOM 核心板 FPGA 顶层设计规范，包括顶层模块架构、接口定义、时钟管理、寄存器空间设计等内容。文档旨在为 FPGA 开发团队提供统一的设计参考，确保模块化设计和后期维护的一致性。

### 1.2 适用范围

- AweSOM Core Board FPGA 顶层设计
- FPGA 开发团队参考文档
- 第三方 IP 集成指南

### 1.3 参考文档

| 文档名称 | 文档编号 | 说明 |
|----------|----------|------|
| AweSOM 核心板规格 | - | 核心板硬件规格定义 |
| 全局寄存器空间设计规范 | AWESOM-REG-DS-001 | 寄存器空间定义 |
| 易灵思 Ti180 数据手册 | Efinix | FPGA 器件规格 |

---

## 2. FPGA 器件规格

### 2.1 器件选型

| 参数 | 规格 |
|------|------|
| **器件型号** | TJ180A484S (Efinix Titanium™ Ti180) |
| **封装** | 484-FBGA, SiP |
| **工艺** | 16nm FinFET |
| **逻辑单元** | 176,256 LEs |
| **DSP 块** | 640 个 |
| **BRAM** | 1,280 块 × 10Kb = 12.8Mb |
| **内嵌 DRAM** | 2Gb LPDDR4X (16位@3000MT/s) |
| **MIPI D-PHY** | 2.5 Gbps (硬核 IP) |

### 2.2 IO 资源

| 类型 | 数量 | 说明 |
|------|------|------|
| HVIO | 73 个 | 用户 IO 管脚 |
| HSIO | 62 对 | 高速 IO 对 |
| MIPI D-PHY | 4 组 | 每组 4-lane |

---

## 3. 顶层模块架构

### 3.1 模块层次

```mermaid
graph TB
    subgraph ROOT["awesom_top"]
        A["时钟管理"]
        B["全局寄存器"]
        C["以太网子系统"]
        D["DDR存储子系统"]
        E["用户逻辑"]
        F["外部接口"]
    end

    A --> A1["awesom_clock_mgr<br/>时钟管理器"]

    B --> B1["awesom_reg_space<br/>APB从机 (1 BRAM块)"]

    C --> C1["awesom_eth_mac<br/>以太网MAC"]
    C --> C2["awesom_reg_server<br/>寄存器服务器"]
    C --> C3["awesom_mdio_ctrl<br/>MDIO控制器"]

    D --> D1["awesom_ddr_arbiter<br/>多端口仲裁器"]
    D --> D2["awesom_ddr_ctrl<br/>DDR控制器封装"]
    D --> D3["awesom_ping_pong_buf<br/>乒乓缓存"]
    D --> D4["EFX_DDR_PHY (Efinity生成)"]

    E --> E1["用户视频处理"]
    E --> E2["数据采集"]
    E --> E3["自定义IP"]

    F --> F1["MIPI D-PHY (Efinity生成)"]
    F --> F2["EZ-USB接口"]
    F --> F3["RGMII接口"]

    style A fill:#4CAF50,color:#fff
    style B fill:#FFC107,color:#000
    style C fill:#2196F3,color:#fff
    style D fill:#9C27B0,color:#fff
    style E fill:#FF5722,color:#fff
    style F fill:#607D8B,color:#fff
```

### 3.2 时钟域分布

| 时钟域 | 频率 | 来源 | 用途 |
|--------|------|------|------|
| sys_clk | 125 MHz | PLL (50MHz输入) | 系统主时钟 |
| video_clk | 125 MHz | sys_clk | 视频处理时钟 |
| eth_clk | 125 MHz | sys_clk | 以太网MAC时钟 |
| usb_if_clk | 100 MHz | EZ-USB FX20 | USB接口参考时钟 |
| ddr_clk | 300 MHz | DDR 控制器 | DDR 接口时钟 |

### 3.3 复位域分布

| 复位域 | 复位源 | 说明 |
|--------|--------|------|
| sys_rst_n | 全局复位 | 系统级复位 |
| video_rst_n | sys_rst_n | 视频处理复位 |
| user_rst_n | sys_rst_n + 模块使能 | 用户逻辑复位 |

### 3.4 USB接口架构 ⭐

**重要说明**：核心板上的USB接口是通过外部的 **EZ-USB™ FX5/FX10/FX20** 控制器芯片实现的。FPGA内部不需要实现USB协议栈，而是通过并行接口（GPIF II）与EZ-USB控制器进行数据交换。

```mermaid
flowchart TB
    subgraph FPGA["FPGA (TJ180)"]
        USB_CTRL["USB控制器逻辑"]
        FX_IF["EZ-USB接口模块<br/>(并行总线 + 控制信号)"]
        USB_CTRL <-->|GPIF II| FX_IF
    end

    subgraph EZUSB["EZ-USB™ FX20"]
        GPIF["GPIF II接口"]
        I2C["I2C配置接口"]
        JTAG_P5["JTAG烧录口 (P5)"]
        USB3["USB 3.2控制器"]
    end

    FX_IF <-->|GPIF II并行接口| GPIF
    FX_IF -->|I2C| I2C
    USB3 -->|USB 3.0/3.2| HOST["USB主机"]

    style FPGA fill:#E3F2FD,stroke:#1565C0
    style EZUSB fill:#FFF3E0,stroke:#E65100
    style HOST fill:#E8F5E9,stroke:#2E7D32
```

**EZ-USB 控制器选型**：

| 版本 | 控制器型号 | USB标准 | 带宽 | 说明 |
|------|------------|---------|------|------|
| MA-00-00 | 无 | - | - | 无USB接口 |
| MA-00-05 | EZ-USB™ FX5 | USB 3.2 Gen1×1 | 5 Gbps | 低成本方案 |
| MA-00-10 | EZ-USB™ FX10 | USB 3.2 Gen2×1 | 10 Gbps | 标准方案 |
| MA-00-20 | EZ-USB™ FX20 | USB 3.2 Gen2×2 | 20 Gbps | 最大带宽 |

### 3.5 千兆以太网接口架构 ⭐

**功能**：通过网络远程访问FPGA全局寄存器空间

**控制器**：YT8531 千兆以太网PHY (RGMII接口)

```mermaid
flowchart TB
    subgraph FPGA["FPGA (TJ180)"]
        ETH_MAC["awesom_eth_mac<br/>千兆以太网MAC"]
        REG_SRV["awesom_reg_server<br/>寄存器访问服务器"]
        REG["全局寄存器空间 (BRAM)"]
        ETH_MAC <--> REG_SRV
        REG_SRV <--> REG
    end

    subgraph PHY_BOARD["YT8531 千兆以太网PHY"]
        RGMII_IF["RGMII接口"]
        RJ45["RJ45网口"]
        RGMII_IF --> RJ45
    end

    ETH_MAC <-->|RGMII 125MHz DDR| RGMII_IF
    RJ45 -->|Ethernet Cat5e/Cat6| HOST["远端主机"]

    style FPGA fill:#E3F2FD,stroke:#1565C0
    style PHY_BOARD fill:#FFF3E0,stroke:#E65100
    style HOST fill:#E8F5E9,stroke:#2E7D32
```

**寄存器访问协议**：

| 项目 | 值 | 说明 |
|------|-----|------|
| 协议 | TCP/UDP | 可选 |
| 默认端口 | 8080 | 可配置 |
| 地址格式 | 4字节 | 13位有效地址 |
| 数据格式 | 1字节 | 读写数据 |

### 3.6 LPDDR4X 存储子系统架构 ⭐

**概述**：LPDDR4X 控制器硬核访问内部封装的 2Gb LPDDR4X DRAM，通过仲裁器实现多客户端共享访问。

**存储规格**：

| 参数 | 规格 |
|------|------|
| 类型 | LPDDR4X (封装内) |
| 容量 | 2 Gbit |
| 数据总线 | 16-bit |
| 最大传输速率 | 3000 MT/s |
| 理论带宽 | 6 GB/s |
| 地址空间 | 256 MB (0x0000_0000 - 0x0FFF_FFFF) |

**子系统架构**：

```mermaid
flowchart TB
    subgraph CLIENTS["DDR客户端 8个"]
        C0["Client 0<br/>MIPI RX<br/>优先级P0"]
        C1["Client 1<br/>USB输出<br/>优先级P1"]
        C2["Client 2<br/>ETH输出<br/>优先级P3"]
        C3["Client 3<br/>视频处理<br/>优先级P2"]
        C4["Client 4-7<br/>预留"]
    end

    subgraph ARBITER["awesom_ddr_arbiter DDR仲裁器"]
        PE["优先级编码器<br/>P0 > P1 > P2 > P3"]
        RR["轮询仲裁器"]
        GRANT["授权信号"]
        PE --> GRANT
        RR --> GRANT
    end

    subgraph DDR_CTRL["awesom_ddr_ctrl DDR控制器封装"]
        AXI_AD["AXI4适配器"]
        EFX_PHY["EFX_DDR_PHY (Efinity)"]
        AXI_AD --> EFX_PHY
    end

    DRAM["LPDDR4X DRAM<br/>2Gb / 16-bit<br/>封装内"]

    C0 -->|写/读请求| PE
    C1 -->|写/读请求| PE
    C2 -->|写/读请求| PE
    C3 -->|写/读请求| PE
    C4 -->|请求| PE
    GRANT -->|AXI4 Master| AXI_AD
    EFX_PHY --> DRAM

    style CLIENTS fill:#E8F5E9,stroke:#2E7D32
    style ARBITER fill:#E3F2FD,stroke:#1565C0
    style DDR_CTRL fill:#FFF3E0,stroke:#E65100
    style DRAM fill:#FCE4EC,stroke:#C62828
```

**仲裁器特性**：

| 参数 | 规格 |
|------|------|
| 客户端数 | 8个 |
| 优先级级数 | 4级 (P0-P3) |
| 调度策略 | 严格优先级 + 轮询 |
| 接口标准 | AXI4 |
| 数据宽度 | 128-bit |

**优先级分配**：

| 优先级 | 客户端 | 带宽保证 | 说明 |
|--------|--------|----------|------|
| P0 (最高) | MIPI RX / 帧同步 | 30% | 实时捕获 |
| P1 | USB/ETH 输出 | 25% | 实时显示 |
| P2 | 视频处理 | 25% | 复杂处理 |
| P3 (最低) | 编码/背景 | 20% | 可容忍延迟 |

**乒乓缓存**：

| Buffer | 地址范围 | 大小 | 说明 |
|--------|----------|------|------|
| Ping (A) | 0x0000_0000 - 0x07FF_FFFF | 128MB | 视频帧缓冲 |
| Pong (B) | 0x0800_0000 - 0x0FFF_FFFF | 128MB | 视频帧缓冲 |

---

## 4. 顶层端口定义

### 4.1 时钟和用户复位接口

> **说明**：JTAG调试接口、Flash配置接口、配置完成信号(CDONE)由Efinity工具统一管理，不出现在用户逻辑端口中。

| 端口名 | 方向 | 位宽 | 说明 |
|--------|------|------|------|
| clk_50m_i | Input | 1 | 50MHz 主时钟 (T18) |
| clk_33m_i | Input | 1 | 33.33MHz DDR参考 (Y14) |
| clk_27m_i | Input | 1 | 27MHz MIPI参考 (AA10/AA15) |
| rst_n_i | Input | 1 | 用户复位按钮 (SW2, active low) |

### 4.2 MIPI D-PHY 2.5G 接口

| 端口名 | 方向 | 位宽 | 说明 |
|--------|------|------|------|
| mipi_rx0_clk_p/n_i | Input | 4 | MIPI RX Group 0 时钟 |
| mipi_rx0_data_p/n_i | Input | 4×4 | MIPI RX Group 0 数据 |
| mipi_rx1_clk_p/n_i | Input | 4 | MIPI RX Group 1 时钟 |
| mipi_rx1_data_p/n_i | Input | 4×4 | MIPI RX Group 1 数据 |
| mipi_tx0_clk_p/n_o | Output | 4 | MIPI TX Group 0 时钟 |
| mipi_tx0_data_p/n_o | Output | 4×4 | MIPI TX Group 0 数据 |
| mipi_tx1_clk_p/n_o | Output | 4 | MIPI TX Group 1 时钟 |
| mipi_tx1_data_p/n_o | Output | 4×4 | MIPI TX Group 1 数据 |

### 4.3 EZ-USB 接口 ⭐

**重要**：核心板上USB信号不直接连接到FPGA。FPGA通过 GPIF II 并行接口与 EZ-USB™ FX5/FX10/FX20 控制器通信。

| 端口名 | 方向 | 位宽 | 说明 |
|--------|------|------|------|
| fx3_pclk_i | Input | 1 | EZ-USB 接口时钟 (来自FX3) |
| fx3_data_i | Input | 32 | EZ-USB 数据总线 (来自FX3) |
| fx3_data_o | Output | 32 | EZ-USB 数据总线 (到FX3) |
| fx3_data_t_o | Output | 1 | EZ-USB 数据方向控制 |
| fx3_addr_o | Output | 2 | EZ-USB 地址信号 |
| fx3_nrd_o | Output | 1 | EZ-USB 读选通 (active low) |
| fx3_ncs_o | Output | 1 | EZ-USB 片选 (active low) |
| fx3_nwr_o | Output | 1 | EZ-USB 写选通 (active low) |
| fx3_nhalt_o | Output | 1 | EZ-USB 暂停信号 |
| fx3_nslcs_o | Output | 1 | EZ-USB SLAVE片选 (active low) |
| fx3_nslwr_o | Output | 1 | EZ-USB SLAVE写选通 (active low) |
| fx3_nsloe_o | Output | 1 | EZ-USB SLAVE输出使能 (active low) |
| fx3_flag_a_i | Input | 1 | EZ-USB FLAG A (DMA状态) |
| fx3_flag_b_i | Input | 1 | EZ-USB FLAG B (DMA状态) |
| fx3_flag_c_i | Input | 1 | EZ-USB FLAG C (DMA状态) |
| fx3_flag_d_i | Input | 1 | EZ-USB FLAG D (DMA状态) |
| fx3_int_i | Input | 1 | EZ-USB 中断信号 |
| fx3_rst_o | Output | 1 | EZ-USB 复位信号 |

### 4.4 EZ-USB I2C 配置接口

| 端口名 | 方向 | 位宽 | 说明 |
|--------|------|------|------|
| fx3_scl_o | Output | 1 | EZ-USB I2C 时钟 |
| fx3_sda_o | Output | 1 | EZ-USB I2C 数据输出 |
| fx3_sda_i | Input | 1 | EZ-USB I2C 数据输入 |

### 4.5 千兆以太网接口 (RGMII, YT8531 PHY) ⭐

**功能**：通过网络远程访问FPGA全局寄存器空间

| 端口名 | 方向 | 位宽 | 说明 |
|--------|------|------|------|
| eth_tx_clk_o | Output | 1 | RGMII TX时钟 (125MHz) |
| eth_tx_ctrl_o | Output | 1 | TX enable + TX error |
| eth_tx_data_o | Output | 4 | TX数据 (DDR, 4-bit) |
| eth_rx_clk_i | Input | 1 | RGMII RX时钟 |
| eth_rx_ctrl_i | Input | 1 | RX DV + RX error |
| eth_rx_data_i | Input | 4 | RX数据 (DDR, 4-bit) |
| eth_mdio_o | Output | 1 | MDIO数据输出 |
| eth_mdc_o | Output | 1 | MDIO时钟 |
| eth_mdio_t_o | Output | 1 | MDIO方向控制 |
| eth_mdint_i | Input | 1 | PHY中断 |

### 4.6 指示灯和控制

| 端口名 | 方向 | 位宽 | 说明 |
|--------|------|------|------|
| led_usb_o | Output | 1 | USB指示灯 (D2) |
| led_done_o | Output | 1 | 配置完成指示灯 (D3) |
| led_user_o | Output | 1 | 以太网链路状态指示 (D4) |
| btn_fx_rst_n_i | Input | 1 | EZ-USB复位按钮 (SW1) |
| btn_fpga_rst_n_i | Input | 1 | FPGA复位按钮 (SW2) |

> **说明**：未使用的User IO (HVIO/HSIO) 不在顶层设计中暴露

---

## 5. 时钟和复位管理

### 5.1 时钟架构

```mermaid
flowchart TB
    CLK50["50MHz<br/>clk_50m_i"] --> PLL["PLL (Efinix)"]
    CLK33["33.33MHz<br/>clk_33m_i"] -->|DDR参考| PLL
    CLK27["27MHz<br/>clk_27m_i"] -->|MIPI参考| PLL
    PLL -->|125MHz| SYS_CLK["sys_clk<br/>系统主时钟"]
    SYS_CLK -->|div2| VIDEO_CLK["video_clk<br/>62.5MHz"]
    SYS_CLK --> USB_MGR["USB Clock Manager"]
    USB_MGR -->|100MHz| USB_CLK["usb_clk<br/>USB接口时钟"]
    PLL -->|300MHz| DDR_CLK["ddr_clk<br/>DDR接口时钟"]

    style PLL fill:#4CAF50,color:#fff
    style SYS_CLK fill:#2196F3,color:#fff
    style VIDEO_CLK fill:#9C27B0,color:#fff
    style USB_CLK fill:#FF9800,color:#fff
    style DDR_CLK fill:#F44336,color:#fff
```

### 5.2 复位序列

> **说明**：FPGA配置加载由Efinity工具自动完成，配置完成信号(CDONE)不作为用户逻辑的输入。

1. **用户复位释放** (rst_n_i = 1)
2. **PLL 锁定** (pll_locked = 1)
3. **初始化等待** (256 clock cycles)
4. **系统复位释放** (sys_rst_n = 1)

### 5.3 时钟管理模块端口

```verilog
module awesom_clock_mgr (
    input  wire        clk_50m_i,       // 50MHz main input clock
    input  wire        clk_33m_i,       // 33.33MHz DDR reference
    input  wire        clk_27m_i,       // 27MHz MIPI reference
    input  wire        rst_n_i,         // External reset
    input  wire        init_done_i,     // Configuration done
    
    output wire        sys_clk_o,       // System clock
    output wire        sys_rst_n_o,     // System reset
    output wire        pll_locked_o     // PLL lock status
);
```

---

## 6. 全局寄存器空间设计

### 6.1 寄存器空间架构

基于 **1 个 BRAM 块** (10bit × 8K = 80Kbit，总容量)
使用 **8Kb** (8,192 × 8bit 寄存器)

### 6.2 寄存器地址映射

| 地址范围 | 用途 | 大小 | 说明 |
|----------|------|------|------|
| 0x0000-0x003F | 全局控制寄存器组 | 64 字节 | 系统级控制 |
| 0x0040-0x005F | 模块 0 寄存器 | 32 字节 | MIPI RX |
| 0x0060-0x007F | 模块 1 寄存器 | 32 字节 | MIPI TX |
| 0x0080-0x009F | 模块 2 寄存器 | 32 字节 | USB |
| 0x00A0-0x00BF | 模块 3 寄存器 | 32 字节 | 视频处理 |
| ... | ... | ... | ... |
| 0x07A0-0x07BF | 模块 61 寄存器 | 32 字节 | 扩展 |

### 6.3 全局控制寄存器定义

| 地址 | 名称 | 访问 | 说明 |
|------|------|------|------|
| 0x00 | REG_VERSION | RO | 寄存器空间版本号 |
| 0x01 | REG_BUILD_DATE | RO | 构建日期 |
| 0x02 | REG_FPGA_TYPE | RO | FPGA 器件型号 |
| 0x03 | REG_DESIGN_ID | RO | 设计标识符 |
| 0x10 | SYS_CTRL | RW | 系统控制 |
| 0x11 | SYS_STATUS | RO | 系统状态 |
| 0x12 | SYS_IRQ_EN | RW | 中断使能 |
| 0x13 | SYS_IRQ_STAT | RW1C | 中断状态 |
| 0x20 | MOD_ENABLE_0 | RW | 模块 0-7 使能 |
| 0x21 | MOD_ENABLE_1 | RW | 模块 8-15 使能 |

### 6.4 APB 从机接口

```verilog
module awesom_reg_space (
    input  wire        clk_i,
    input  wire        rst_n_i,
    
    input  wire [12:0]  paddr_i,       // Address
    input  wire [7:0]   pwdata_i,      // Write data
    output wire [7:0]   prdata_o,      // Read data
    input  wire         pwrite_i,      // Write enable
    input  wire         pread_i,       // Read enable
    input  wire         penable_i,     // Enable
    output wire         pready_o,      // Ready
    output wire         pslverr_o      // Error
);
```

---

## 7. 工程目录结构

### 7.1 目录组织

```
fpga/
├── rtl/
│   ├── top/                 # 顶层模块
│   │   └── awesom_top.v
│   ├── common/              # 公共模块
│   │   ├── awesom_clock_mgr.v
│   │   └── awesom_reg_space.v
│   ├── ip/                  # IP 核
│   │   ├── mipi/
│   │   └── usb/
│   └── peripheral/          # 外设接口
│
├── sim/                    # 仿真
│   ├── tb_awesom_top.v
│   └── wave.do
│
├── constraints/             # 约束文件
│   ├── awesom_top.sdc
│   └── awesom_top.pdc
│
└── doc/                    # 设计文档
    └── FPGA-Top-Level-Design-Specification.md
```

### 7.2 文件说明

| 文件 | 说明 |
|------|------|
| awesom_top.v | FPGA 顶层模块 |
| awesom_clock_mgr.v | 时钟和复位管理 |
| awesom_reg_space.v | 全局寄存器空间 |

---

## 8. 设计约束

### 8.1 时序约束

| 时钟域 | 频率 | 周期 | 说明 |
|--------|------|------|------|
| sys_clk | 125 MHz | 8 ns | 系统主时钟 |
| video_clk | 62.5 MHz | 16 ns | 视频处理时钟 |
| usb_clk | 100 MHz | 10 ns | USB 接口时钟 |
| ddr_clk | 300 MHz | 3.33 ns | DDR 接口时钟 |

### 8.2 IO 约束

| 接口 | 标准 | 说明 |
|------|------|------|
| MIPI | D-PHY 2.5G | 差分信号 |
| USB | USB 3.0 | 差分信号 |
| HSIO | 1.5 Gbps max | 差分信号 |
| HVIO | LVCMOS 3.3V | 单端信号 |

### 8.3 BRAM 使用约束

| 约束 | 值 | 说明 |
|------|------|------|
| 全局寄存器 BRAM | 1 块 | 10bit × 8K |
| 寄存器位宽 | 8 位 | 固定 |
| 地址宽度 | 13 位 | 0x0000-0x1FFF |

---

## 9. 版本历史

| 版本 | 日期 | 作者 | 变更说明 |
|------|------|------|----------|
| 1.0.0 | 2026-04-26 | AweSOM Team | 初始版本 |
| 1.1.0 | 2026-04-26 | AweSOM Team | 修正USB接口架构：FPGA通过GPIF II接口与EZ-USB控制器通信 |
| 1.2.0 | 2026-04-26 | AweSOM Team | 移除JTAG/Flash/CDONE等配置相关端口，由Efinity工具统一管理 |
| 2.0.0 | 2026-04-26 | AweSOM Team | 新增千兆以太网控制器模块(RGMII接口, YT8531 PHY)，支持网络远程访问寄存器空间；移除User IO端口 |
| 3.0.0 | 2026-04-26 | AweSOM Team | 新增LPDDR4X存储子系统：DDR控制器封装、多端口仲裁器(8客户端4优先级)、乒乓缓存控制器，支持多接口共享访问 |

# EdgeMonitor-RT

**基于 STM32F407 与 FreeRTOS 的工业边缘数据采集与监控终端**

![STM32](https://img.shields.io/badge/MCU-STM32F407-03234B?style=flat-square)
![FreeRTOS](https://img.shields.io/badge/RTOS-FreeRTOS-009688?style=flat-square)
![C](https://img.shields.io/badge/Language-C-00599C?style=flat-square)
![Python](https://img.shields.io/badge/Tools-Python-3776AB?style=flat-square)
![ARM](https://img.shields.io/badge/ARM-Cortex--M4-555555?style=flat-square)
![IAP](https://img.shields.io/badge/Firmware-UART%20IAP-orange?style=flat-square)

## 项目简介

EdgeMonitor-RT 是面向工业设备状态监测与边缘数据采集场景的嵌入式系统，采用 STM32F407ZGT6 微控制器与 FreeRTOS 实时操作系统，集成数据采集、串口通信、配置持久化、任务健康监控及固件升级等功能。

系统采用分层模块化设计及 Bootloader + Application 双工程架构，通过 DMA 数据采集、中断驱动通信、任务心跳检测和看门狗机制，实现设备状态监测与异常恢复，并支持基于 UART IAP 的固件升级。

## 核心特性

| 功能模块 | 技术实现 |
| --- | --- |
| 实时任务调度 | FreeRTOS、CMSIS-RTOS2、Message Queue |
| 数据采集 | ADC、DMA Circular、32 点均值处理 |
| 串口通信 | USART、接收中断、RingBuffer |
| 通信协议 | 有限状态机、CRC16-Modbus、二进制协议 |
| 外部存储 | SPI、W25Q128 NOR Flash |
| 配置管理 | CRC32 校验、持久化存储、异常配置恢复 |
| 系统监控 | Task Heartbeat、ErrorManager、IWDG |
| 固件升级 | Bootloader、UART IAP、Flash 分区管理 |
| 上位机工具 | Python、pySerial、ACK/NACK、超时重传 |

## 系统架构

```mermaid
flowchart TB
    PC["PC / Python Uploader"]

    subgraph MCU["STM32F407ZGT6"]
        subgraph APP["Application - FreeRTOS"]
            ST["SensorTask"]
            CT["CommTask"]
            MT["MonitorTask"]

            SM["SensorManager"]
            RB["RingBuffer / Protocol"]
            HM["Heartbeat / ErrorManager"]
            CM["ConfigManager"]

            SM --> ST
            ST -->|Message Queue| CT
            RB <--> CT
            ST -.-> HM
            CT -.-> HM
            MT --> HM
        end

        subgraph BSP["BSP / HAL"]
            ADC["ADC + DMA"]
            UART["USART1"]
            SPI["SPI1"]
            IWDG["Watchdog"]
        end

        ADC --> SM
        UART <--> RB
        CM <--> SPI
        HM --> IWDG

        BL["Bootloader / UART IAP"]
        BL -->|Application Jump| APP
    end

    PC <--> UART
    PC <-->|Firmware Update| BL
    SPI <--> FLASH["W25Q128"]
    TEMP["Temperature Sensor"] --> ADC
```

## 核心模块

### 1. FreeRTOS 多任务调度

采用 FreeRTOS 构建实时任务调度框架，将数据采集、通信处理与系统监控划分为独立任务，通过消息队列实现任务间数据交互。

| 任务 | 循环延时 | 主要职责 |
| --- | --- | --- |
| SensorTask | 1000 ms | 传感器数据采集与队列提交 |
| CommTask | 5 ms | 串口数据接收、协议解析与指令处理 |
| MonitorTask | 500 ms | 任务健康检测、异常处理与看门狗刷新 |

- 采用 CMSIS-RTOS2 接口管理任务与消息队列。
- 创建容量为 8 的传感器数据消息队列。
- 将数据采集、通信处理和系统监控进行模块化解耦。

### 2. ADC + DMA 数据采集

使用 ADC1 与 DMA Circular 模式持续采集 MCU 内部温度传感器数据，减少 CPU 直接参与数据搬运的开销。

```mermaid
flowchart LR
    A["Temperature Sensor"]
    B["ADC1"]
    C["DMA Buffer"]
    D["32-point Average"]
    E["SensorManager"]
    F["SensorTask"]

    A --> B --> C --> D --> E --> F
```

采集模块实现 ADC 原始值读取、采样均值计算、电压转换、温度估算及时间戳记录。

### 3. UART 通信与协议解析

采用 USART 接收中断与 RingBuffer 实现串口数据接收，将底层字节接收与上层协议解析分离。

```mermaid
flowchart LR
    A["USART RX IRQ"]
    B["RingBuffer"]
    C["CommTask"]
    D["Protocol FSM"]
    E{"CRC16"}
    F["Command Handler"]
    G["Parser Reset"]

    A --> B --> C --> D --> E
    E -->|Valid| F
    E -->|Invalid| G
```

- 1024 B 环形缓冲区。
- 中断接收与任务消费分离。
- 基于有限状态机的逐字节协议解析。
- CRC16-Modbus 数据完整性校验。
- 串口异常处理、缓冲区溢出统计与接收恢复。
- 支持二进制协议与文本 CLI 指令。

**Application 通信帧格式：**

```text
+--------+--------+-----+-----+---------+-------+
|  0xAA  |  0x55  | LEN | CMD | PAYLOAD | CRC16 |
+--------+--------+-----+-----+---------+-------+
```

| CMD | Command | Description |
| --- | --- | --- |
| 0x01 | GET_STATUS | 查询设备状态 |
| 0x02 | GET_SENSOR | 查询传感器数据 |
| 0x03 | GET_VERSION | 查询固件版本 |
| 0x04 | REBOOT | 执行设备软件复位 |

最大 Payload 长度为 64 B，CRC16 覆盖 LEN、CMD 和 PAYLOAD。

### 4. SPI Flash 与配置持久化

基于 SPI1 实现 W25Q128 NOR Flash 驱动，并通过 ConfigManager 管理设备配置。

- JEDEC ID 识别。
- Flash 数据读取、页编程与扇区擦除。
- BUSY 状态轮询及超时处理。
- 配置参数合法性检查。
- CRC32 数据完整性校验。
- 写入后回读验证及默认配置恢复。

配置记录结构：

```text
+-------+---------+--------+-------------+-------+
| Magic | Version | Length | Config Data | CRC32 |
+-------+---------+--------+-------------+-------+
```

### 5. 系统健康监控与故障恢复

基于 Task Heartbeat 与独立看门狗 IWDG 构建任务级健康监控机制，避免关键任务失效后系统仍持续喂狗。

```mermaid
flowchart TD
    A["SensorTask / CommTask / MonitorTask"]
    B["Update Heartbeat"]
    C["SystemMonitor"]
    D{"All Tasks Healthy?"}
    E["Refresh IWDG"]
    F["ErrorManager"]
    G["Stop Refresh"]
    H["Hardware Reset"]

    A --> B --> C --> D
    D -->|Yes| E
    D -->|No| F --> G --> H
```

- 独立任务心跳记录与超时检测。
- 任务超时状态锁存。
- 系统异常记录与错误分类。
- 全部关键任务健康时才刷新 IWDG。
- 支持心跳故障注入及复位原因识别。

### 6. Bootloader 与 UART IAP

采用独立 Bootloader 与 Application 双工程设计，实现串口固件升级及应用程序启动管理。

#### Flash Memory Map

| 分区 | 起始地址 | 结束地址 | 容量 |
| --- | --- | --- | --- |
| Bootloader | 0x08000000 | 0x0800FFFF | 64 KiB |
| Application | 0x08010000 | 0x080FFFFF | 960 KiB |

```text
0x08100000
+--------------------------+
|                          |
|       Application        |
|         960 KiB          |
|                          |
+--------------------------+ 0x08010000
|        Bootloader        |
|          64 KiB          |
+--------------------------+ 0x08000000
```

Bootloader 实现以下功能：

- Application 启动地址与向量表有效性检查。
- SysTick、NVIC 与相关外设状态清理。
- VTOR 中断向量表重定位。
- MSP 主堆栈指针切换。
- Flash 擦除与固件分包写入。
- CRC32 固件完整性校验。
- ACK/NACK 响应与重复请求识别。

#### 固件升级流程

```mermaid
sequenceDiagram
    participant PC as Python Uploader
    participant BL as Bootloader
    participant APP as Application

    PC->>BL: Handshake
    BL-->>PC: ACK
    PC->>BL: HELLO
    BL-->>PC: ACK
    PC->>BL: BEGIN_UPDATE
    BL-->>PC: ACK
    PC->>BL: ERASE_APP
    BL-->>PC: ACK

    loop Firmware Packet
        PC->>BL: WRITE_DATA
        BL-->>PC: ACK / NACK
    end

    PC->>BL: VERIFY
    BL-->>PC: ACK
    PC->>BL: RUN_APP
    BL-->>PC: ACK
    BL->>APP: Jump to Application
```

每包固件数据最大为 256 B，支持 CRC32 校验、序列号校验、超时重传及 Application 区域写入保护。

## 工程结构

```text
EdgeMonitor-RT/
├── APP/
│   ├── Inc/
│   └── Src/
│       ├── sensor_manager.c
│       ├── config_manager.c
│       ├── system_monitor.c
│       ├── error_manager.c
│       └── cli.c
├── BSP/
│   ├── Inc/
│   └── Src/
│       ├── bsp_uart.c
│       └── bsp_w25q128.c
├── COMMON/
│   ├── Inc/
│   └── Src/
│       ├── ring_buffer.c
│       ├── protocol.c
│       └── crc32.c
├── Core/                 # MCU 初始化与 RTOS 任务
├── Bootloader/           # 独立启动与固件升级工程
├── Drivers/              # STM32 HAL / CMSIS
├── Middlewares/          # FreeRTOS
├── MDK-ARM/              # Keil Application 工程
├── Tools/
│   └── firmware_uploader.py
└── README.md
```

## 开发环境

| 项目 | 配置 |
| --- | --- |
| MCU | STM32F407ZGT6 |
| CPU | ARM Cortex-M4 |
| 主频 | 168 MHz |
| RTOS | FreeRTOS |
| 底层框架 | STM32 HAL / CMSIS |
| 开发工具 | Keil MDK-ARM、STM32CubeMX |
| 编译器 | ARM Compiler 6 |
| 调试工具 | ST-Link V2 |
| 串口参数 | 115200、8N1 |
| 编程语言 | C、Python |

## 快速开始

### 获取源码

```bash
git clone https://github.com/Zhanghaorenen/EdgeMonitor-RT.git
cd EdgeMonitor-RT
```

### 编译与烧录

使用 Keil µVision 分别打开以下工程：

- [Bootloader](Bootloader/MDK-ARM/Bootloader.uvprojx)
- [Application](MDK-ARM/F407_IndustrialMonitor.uvprojx)

完成编译后，使用 ST-Link 通过 SWD 接口烧录至对应 Flash 分区，注意避免全片擦除覆盖另一分区。

### 串口固件升级

安装 Python 依赖：

```bash
pip install pyserial
```

执行固件升级：

```bash
python Tools/firmware_uploader.py \
    --port COM5 \
    --file application.bin \
    --verbose
```

按照工具提示手动复位设备，进入 Bootloader 升级模式。

## Roadmap

- [x] FreeRTOS 多任务调度
- [x] ADC + DMA 数据采集
- [x] UART 通信与协议解析
- [x] SPI Flash 驱动
- [x] 配置持久化管理
- [x] 任务心跳与看门狗机制
- [x] Bootloader 与 UART IAP
- [x] Python 固件升级工具
- [ ] UART CLI 接收稳定性优化
- [ ] Modbus RTU 工业通信协议
- [ ] 固件升级异常恢复
- [ ] 自动化测试与性能评估
- [ ] 外部传感器扩展

## Acknowledgements

[F407_IndustrialMonitor](https://github.com/woaiwang/F407_IndustrialMonitor)、
STM32 HAL、CMSIS、FreeRTOS。

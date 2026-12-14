# EdgeMonitor-RT

![STM32F407](https://img.shields.io/badge/MCU-STM32F407-03234B)
![FreeRTOS](https://img.shields.io/badge/RTOS-FreeRTOS-147D64)
![C](https://img.shields.io/badge/Firmware-C-4169A1)
![Python](https://img.shields.io/badge/Host-Python-3776AB)
![ARM Cortex-M4](https://img.shields.io/badge/ARM-Cortex--M4-00839A)
![UART IAP](https://img.shields.io/badge/Update-UART%20IAP-B45309)

**基于 STM32F407 与 FreeRTOS 的工业边缘数据采集与设备监控终端**

应用固件持续采集 MCU 内部温度，通过 USART1 提供数据查询与调试命令，将设备配置保存在外部 NOR Flash。三个关键任务上报心跳，由监控任务决定是否刷新独立看门狗。独立 Bootloader 复用 USART1，配合 Python 工具完成固件更新。

## 核心技术栈

| 层次       | 技术与职责                                              |
| ---------- | ------------------------------------------------------- |
| 硬件平台   | STM32F407ZGT6 · Cortex-M4 · 168 MHz · 1 MiB 内部 Flash  |
| 实时调度   | C · STM32 HAL · FreeRTOS · CMSIS-RTOS2 消息队列         |
| 采集与通信 | ADC1 循环 DMA · USART1 中断 · RingBuffer · CRC16-Modbus |
| 存储与恢复 | SPI1 · W25Q128 · CRC32 · 任务心跳 · IWDG                |
| 启动与升级 | 自定义 UART IAP · VTOR / MSP 切换 · Python 3 / pyserial |

## 系统架构

```mermaid
flowchart TB
    PC["主机 / Python 上传工具"] <-->|USART1| Port["115200 8N1"]
    Port <-->|启动阶段| BL["Bootloader / IAP"]
    BL -->|写入与校验| Flash["内部 Flash 应用分区"]
    BL -->|有效向量表| Entry["Application 入口"]
    subgraph App["Application / FreeRTOS"]
        Entry --> Config["ConfigManager"]
        Config <-->|SPI1| NOR["W25Q128"]
        ADC["ADC1 / DMA"] --> SM["SensorManager"]
        SM --> Sensor["SensorTask"]
        Sensor --> Q["sensorQueue × 8"]
        Q -->|取出并清空| Comm["CommTask"]
        SM -->|按需读取| Comm
        RX["RX 中断 / RingBuffer"] --> Comm
        Sensor -.-> Health["SystemMonitor"]
        Comm -.-> Health
        Monitor["MonitorTask"] -->|心跳与检查| Health
        Health -->|超时| Error["ErrorManager"]
        Health -->|健康| Dog["IWDG"]
    end
    Port -->|运行阶段| RX
    Comm -->|响应| Port
```

## 任务调度与温度采集

[任务与队列](Core/Src/freertos.c) · [FreeRTOS 配置](Core/Inc/FreeRTOSConfig.h) · [ADC 初始化](Core/Src/adc.c) · [SensorManager](APP/Src/sensor_manager.c)

三个关键任务均为 `osPriorityNormal`。系统节拍为 1 kHz，表中延时为循环末尾的 `osDelay`，实际周期还包含执行与调度时间。CubeMX 生成的 `defaultTask` 另行运行，不参与心跳判定。

| 任务        | 栈大小 | 循环延时 | 心跳超时 | 职责与心跳条件                     |
| ----------- | -----: | -------: | -------: | ---------------------------------- |
| SensorTask  |  512 B |  1000 ms |  3000 ms | 翻转红灯、读取温度，入队成功后上报 |
| CommTask    | 1536 B |     5 ms |  2000 ms | 清空传感器队列、处理串口字节后上报 |
| MonitorTask |  512 B |   500 ms |  2000 ms | 先更新自身心跳，再检查全部关键任务 |

`sensorQueue` 按值保存 **8 个 SensorData_t**。收发均采用零等待，队列满时本次投递失败，SensorTask 跳过该次心跳。当前 CommTask 取出后不缓存队列数据，`GET_SENSOR` 直接调用 `SensorManager_GetData()`。

ADC1 连续转换内部温度通道，DMA Circular 循环覆盖 32 个采样值。读取时用 32 位累加器求和，整数除以 32 得到 `adcRaw`，并记录系统 Tick。

```text
V_sense = adcRaw × 3.3 / 4095
T_C     = (V_sense - 0.76) / 0.0025 + 25
```

计算使用固定供电电压和典型传感器参数。读数反映芯片内部温度，尚无环境温度标定或测量精度数据。

## Application 通信

[USART1 驱动](BSP/Src/bsp_uart.c) · [环形缓冲区](COMMON/Src/ring_buffer.c) · [协议定义](COMMON/Inc/protocol.h) · [解析器](COMMON/Src/protocol.c) · [命令分发](Core/Src/freertos.c) · [CLI](APP/Src/cli.c)

```mermaid
flowchart TD
    IRQ["USART1 单字节接收完成"] --> Put{"RingBuffer 有空位？"}
    Put -->|是| Save["写入字节"]
    Put -->|否| Drop["丢弃新字节并累计溢出"]
    Save --> Arm["重新挂接 HAL_UART_Receive_IT"]
    Drop --> Arm
    Save -.-> Read["CommTask 逐字节取出"]
    Read --> Mode{"正在收帧或字节为 0xAA？"}
    Mode -->|是| Parse["状态机检查 AA 55、长度、命令、载荷和 CRC"]
    Parse --> Result{"解析结果"}
    Result -->|完整有效| Dispatch["分发命令并阻塞发送响应"]
    Result -->|未完成| Wait["等待下一字节"]
    Result -->|错误| Reset["重新同步帧头"]
    Mode -->|否| Text{"可打印 ASCII 或 CR / LF？"}
    Text -->|是| CLI["CLI 行命令处理"]
    Text -->|否| Ignore["忽略"]
```

接收使用 `HAL_UART_Receive_IT(..., 1)`。1024 B 环形数组保留一个空槽区分满和空，可存 **1023 B**。中断负责收字节和重新挂接，协议解析和命令响应都在任务上下文完成。

### 二进制帧与命令

请求和响应共用下表格式。两个协议的多字节整数及校验字段均按小端传输，偏移从 0 开始，N 仅表示载荷字节数。

| 偏移  | 字段    | 字节数 | 取值                          |
| ----- | ------- | -----: | ----------------------------- |
| 0     | SOF     |      2 | `AA 55`                       |
| 2     | LEN     |      1 | N = 0–64                      |
| 3     | CMD     |      1 | 响应沿用请求命令              |
| 4     | PAYLOAD |      N | 请求可为空，响应为 ASCII 文本 |
| 4 + N | CRC16   |      2 | 覆盖 LEN、CMD、PAYLOAD        |

总长 **6–70 B**。CRC16-Modbus 初值 `0xFFFF`，反射多项式 `0xA001`，低字节先发。四条命令均可用空载荷请求，处理函数不使用请求载荷。未知命令无响应。

| CMD    | 命令        | 响应与行为                                        |
| ------ | ----------- | ------------------------------------------------- |
| `0x01` | GET_STATUS  | 固定返回 `STATUS:OK`，未汇总心跳状态              |
| `0x02` | GET_SENSOR  | `Raw=%u Voltage=%.3fV Temp=%.1fC Tick=%lu`        |
| `0x03` | GET_VERSION | `F407_IndustrialMonitor V0.1.1`，沿用固件内字符串 |
| `0x04` | REBOOT      | 成功发送 `REBOOTING` 后延时 20 ms，触发软件复位   |

文本 CLI 支持 `help`、`status`、`sensor`、`version`、`reboot`。**已知问题**为多次独立发送 CLI 命令时接收不稳定。排查时可对照 `rxArmCount`、`rxCallbackCount`、`rxErrorCount` 和 `g_uartRingOverflowCount`，定位接收停在哪一步。根因尚未确认。

## 外部 Flash 与配置持久化

[W25Q128 参数](BSP/Inc/bsp_w25q128.h) · [SPI Flash 驱动](BSP/Src/bsp_w25q128.c) · [ConfigManager](APP/Src/config_manager.c) · [配置定义](APP/Inc/config_manager.h) · [CRC32](COMMON/Src/crc32.c)

- **驱动层**通过 SPI1 访问 16 MiB W25Q128。页大小 256 B，跨页写入按页边界拆分。页编程和 4 KiB 扇区擦除前先写使能，再轮询状态寄存器 1 的 BUSY 位。页编程和扇区擦除的等待上限分别为 100 ms 和 3000 ms。
- **记录格式**为 `magic | version | length | DeviceConfig_t | crc32`，位于外部地址 `0x00FFE000`。Magic 为 `0x43464731`，版本为 1，CRC32 覆盖结构体起始至 crc32 字段之前的字节。
- **保存**时检查温度上下限、100–60000 ms 采样周期和使能值。擦除、写入后回读整条记录，逐字节比较并校验 CRC32。
- **启动恢复**在 W25Q128 初始化成功后执行。加载失败时尝试持久化默认值（−20 °C 至 80 °C、1000 ms、启用采集），写回失败仍保留 RAM 默认值。当前 SensorTask 使用固定延时，配置中的采样周期和使能位尚未控制任务循环。

## Heartbeat 与 IWDG 故障恢复

[监控参数](APP/Inc/system_monitor.h) · [心跳判定](APP/Src/system_monitor.c) · [ErrorManager](APP/Src/error_manager.c) · [看门狗配置](Core/Src/iwdg.c) · [启动顺序](Core/Src/main.c)

```mermaid
flowchart TD
    Init["启动后读取 RCC 复位标志并清除"] --> Cycle["MonitorTask 上报心跳并执行检查"]
    Cycle --> Grace{"启动未满 3000 ms？"}
    Grace -->|是| Good["标记全部健康"]
    Grace -->|否| Check{"全部有心跳且未超时、未锁存？"}
    Check -->|是| Good
    Good --> Feed["IWDG 已初始化时刷新"]
    Feed -->|延时 500 ms| Cycle
    Check -->|否| Latch["锁存故障并按任务首次上报错误"]
    Latch --> Stop["停止刷新 IWDG"]
    Hang["MonitorTask 自身停滞"] --> Stop
    Stop --> Reset["IWDG 到期复位"]
    Reset -->|Bootloader 启动有效应用| Init
```

- 宽限期结束后，零心跳、距上次心跳超过阈值或已置位 `deadlineMissed` 均判为异常。上报心跳时也检查前后两次的时间差，避免迟到的心跳覆盖超时证据。
- `timeoutReported` 避免每轮重复计数。ErrorManager 在 RAM 中记录最近错误、发生 Tick、总次数和分类次数。超时锁存后，后续心跳不能直接恢复喂狗。
- IWDG 分频为 64，重装值 2499。超时时间为 `2500 × 64 / f_LSI` 秒，按 32 kHz 估算约 5 秒。启动时记录 IWDG、软件、上电或欠压、引脚复位标志。
- **故障注入**宏 `SYSTEM_MONITOR_FAULT_INJECTION_ENABLE` 默认为 0。启用后 SensorTask 继续采样和入队，但跳过心跳。预期可在调试器观察超时、喂狗计数停止及重启后的 `wasIwdgReset`，此项仍需上板复测。

## Flash Memory Map 与启动交接

[分区常量](Bootloader/App/Inc/boot_config.h) · [启动入口](Bootloader/Core/Src/main.c) · [向量检查与跳转](Bootloader/App/Src/boot_application.c) · [应用 SystemInit](Core/Src/system_stm32f4xx.c)

| 内部 Flash  | 扇区 | 起始地址     | 末地址（含） |    容量 |
| ----------- | ---- | ------------ | ------------ | ------: |
| Bootloader  | 0–3  | `0x08000000` | `0x0800FFFF` |  64 KiB |
| Application | 4–11 | `0x08010000` | `0x080FFFFF` | 960 KiB |

1. 复位后 Bootloader 以 1000 ms 超时等待 USART1 首字节。收到 `0x7F` 则进入升级模式，否则检查应用向量表。应用无效时留在 Bootloader 等待握手。
2. 初始 MSP 必须位于 `0x20000100` 至 `0x20020000`（含两端），且按 8 字节对齐。复位向量最低位必须为 1（Thumb），清除该位后的入口必须位于应用分区。
3. 在特权线程模式下关闭中断、停止 SysTick、反初始化 UART 和 HAL，禁用并清除 NVIC 中断。设置 `SCB->VTOR = 0x08010000`，切换到应用 MSP，转入 Reset_Handler。
4. 应用 Keil 工程定义 `USER_VECT_TAB_ADDRESS` 和 `VECT_TAB_OFFSET=0x00010000U`，确保 SystemInit 使用相同的向量表地址。

常规冷启动只检查向量合法性。整包 CRC32 校验发生在 IAP 的 VERIFY 阶段。当前为单应用分区，升级中断后没有备用镜像自动回滚。

## Bootloader UART IAP

[帧定义](Bootloader/App/Inc/boot_protocol.h) · [会话状态机](Bootloader/App/Src/boot_protocol.c) · [内部 Flash](Bootloader/App/Src/boot_flash.c) · [CRC32](Bootloader/App/Src/boot_crc32.c) · [Python 上传工具](Tools/firmware_uploader.py)

```mermaid
sequenceDiagram
    participant PC as Python 上传工具
    participant BL as Bootloader
    participant F as 内部 Flash
    participant App as Application
    PC->>BL: 手动复位期间发送 0x7F
    BL-->>PC: 单字节 0x79
    PC->>BL: HELLO
    BL-->>PC: ACK
    PC->>BL: BEGIN_UPDATE(size, crc32)
    BL-->>PC: ACK
    PC->>BL: ERASE_APP
    BL->>F: 擦除镜像覆盖的扇区
    BL-->>PC: ACK
    loop 每包 1 至 256 B
        PC->>BL: WRITE_DATA(offset, data)
        alt 当前期望偏移且数据有效
            BL->>F: 按字缓冲编程
            BL-->>PC: ACK
        else 重复上一条已确认请求
            BL-->>PC: 重发 ACK
        else 偏移不匹配
            BL-->>PC: NACK 0x05
        end
    end
    PC->>BL: VERIFY
    BL->>F: 核对镜像 CRC32 和应用向量
    alt 验证通过
        BL-->>PC: ACK
        PC->>BL: RUN_APP
        BL-->>PC: ACK
        BL->>App: 切换向量表与栈后跳转
    else 验证失败
        BL-->>PC: NACK
    end
```

### 升级帧与命令

握手使用裸字节 `7F → 79`。随后所有请求、ACK 和 NACK 均使用下表格式。

| 偏移  | 字段    | 字节数 | 取值                        |
| ----- | ------- | -----: | --------------------------- |
| 0     | SOF     |      2 | `A5 5A`                     |
| 2     | CMD     |      1 | 命令或响应码                |
| 3     | SEQ     |      1 | 响应回显请求序号            |
| 4     | LEN     |      2 | N = 0–260                   |
| 6     | PAYLOAD |      N | 按命令解释                  |
| 6 + N | CRC32   |      4 | 覆盖 CMD、SEQ、LEN、PAYLOAD |

总长 **10–270 B**。帧、镜像和配置记录的 CRC32 均使用反射多项式 `0xEDB88320`，初值与最终异或值均为 `0xFFFFFFFF`。镜像校验范围是 BIN 文件的实际字节，不含帧头、偏移字段或字对齐填充。

| CMD    | 命令         | 载荷                      | 行为                                                 |
| ------ | ------------ | ------------------------- | ---------------------------------------------------- |
| `0x01` | HELLO        | 空                        | 确认已进入帧协议                                     |
| `0x02` | BEGIN_UPDATE | size:u32 + crc32:u32      | 声明镜像大小与校验值，大小为 1–983040 B              |
| `0x03` | ERASE_APP    | 空                        | 准备完成后，从扇区 4 擦至镜像末端所在扇区            |
| `0x04` | WRITE_DATA   | offset:u32 + data[1..256] | 擦除后顺序写入，偏移相对应用基址，须等于已接收字节数 |
| `0x05` | VERIFY       | 空                        | 检查接收长度、Flash 镜像 CRC32 和向量合法性          |
| `0x06` | RUN_APP      | 空                        | 已验证且向量有效时应答并跳转                         |
| `0x79` | ACK          | 空                        | 确认本次请求                                         |
| `0x1F` | NACK         | reason:u8                 | 返回失败原因                                         |

| 原因码 | 含义         | 原因码 | 含义           |
| ------ | ------------ | ------ | -------------- |
| `0x01` | 帧 CRC 错误  | `0x05` | 写入偏移错误   |
| `0x02` | 未知命令     | `0x06` | Flash 操作失败 |
| `0x03` | 载荷无效     | `0x07` | 镜像验证失败   |
| `0x04` | 会话状态错误 | `0x08` | 应用向量无效   |

上传工具每条请求最多尝试 3 次，收到匹配的 ACK 后才递增 8 位 SEQ。Bootloader 比较上一条已确认请求的 CMD、SEQ 和帧 CRC32。三者一致时重发 ACK，避免应答丢失导致重复擦写。该机制只保留最近一次确认，无法跨复位续传。

## 工程目录

```text
EdgeMonitor-RT/
├── APP/                    采集、CLI、配置、错误与健康监控
├── BSP/                    USART1、W25Q128 板级驱动
├── COMMON/                 环形缓冲区、应用协议、CRC32
├── Core/                   应用启动、外设初始化、中断与任务
├── Bootloader/
│   ├── App/                IAP 协议、Flash、CRC32、应用跳转
│   ├── Core/               启动与串口握手
│   └── MDK-ARM/            Bootloader 工程
├── MDK-ARM/                Application 工程
├── Drivers/                CMSIS、STM32F4 HAL
├── Middlewares/            FreeRTOS 等第三方组件
├── Tools/                  Python 固件上传工具
└── F407_IndustrialMonitor.ioc
```

## 构建、烧录与升级

开发环境为正点原子 STM32F407 Explorer、Keil MDK-ARM / µVision、ARM Compiler 6、STM32F4 设备支持包、ST-Link V2 和 Python 3。[STM32CubeMX 配置](F407_IndustrialMonitor.ioc)用于查看外设与时钟设置。工程文件名沿用上游命名。

### 1. Keil 编译

1. 分别打开 [Bootloader 工程](Bootloader/MDK-ARM/Bootloader.uvprojx) 和 [Application 工程](MDK-ARM/F407_IndustrialMonitor.uvprojx)，确认已安装对应器件包及 ARM Compiler 6。
2. 在 Options for Target → Target 核对 IROM1。Bootloader 起址和大小为 `0x08000000 / 0x10000`，Application 为 `0x08010000 / 0xF0000`。
3. 分别按 F7 构建，检查 Build Output 的错误、警告与镜像大小。需要 IAP 时，在可调用 AC6 的 `fromelf` 的终端中，从仓库根目录导出应用 BIN。

```powershell
fromelf --bin --output=application.bin MDK-ARM/F407_IndustrialMonitor/F407_IndustrialMonitor.axf
```

### 2. 首次通过 SWD 烧录

1. 连接 ST-Link V2 与开发板的 SWDIO、SWCLK、GND 和目标电压参考，确认开发板供电正常、BOOT0 为低。
2. 在两个工程的 Debug 设置中选择 ST-Link Debugger 和 SW 模式。在 Flash Download 中选择匹配的内部 Flash 算法，启用 **Erase Sectors** 和 **Verify**，避免第二次下载整片擦除。
3. 先在 Bootloader 工程执行 Download，再下载 Application。复位后等待握手窗口结束，通过 USART1（PA9 TX、PA10 RX，115200 8N1）查看启动输出。

### 3. Python 串口升级

关闭占用串口的终端，将 COM5 替换为实际端口。仅上传链接到应用分区的 BIN。

```powershell
python -m pip install pyserial
python Tools/firmware_uploader.py --port COM5 --baud 115200 --file application.bin --verbose
```

工具保持 DTR/RTS 为低，以减少板载 CH340 对 RESET 和 BOOT0 的影响。看到 `Reset the target now` 后手动按板上 Reset。升级完成后可通过 GET_VERSION 核对应用版本。

## 验证状态与已知限制

| 证据范围                                                     | 结论                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| 源码核对                                                     | 可追溯采集、任务通信、配置读写、心跳监控、Bootloader 跳转与串口升级实现。本文档整理未重新编译或烧录。 |
| [上游实机记录](https://github.com/woaiwang/F407_IndustrialMonitor/tree/b34cbc33f878221e610d88682c3ab6f9dbc2c484) | 原项目记录了 Bootloader 启动 V0.1.0，以及通过 ERASE_APP、分包 WRITE_DATA、VERIFY、RUN_APP 从 V0.1.0 升级到 V0.1.1。 |
| 已知问题                                                     | Application CLI 多次独立发送时接收不稳定。Bootloader 使用独立轮询接收，原项目记录的升级流程已跑通。 |
| 待验证                                                       | 两套工程重新构建与冷启动、CLI 连续收发、队列满载、心跳故障注入、配置损坏恢复、丢 ACK 重传及升级中断后的重新刷写。 |

## 来源与许可

本仓库基于 [woaiwang/F407_IndustrialMonitor](https://github.com/woaiwang/F407_IndustrialMonitor) 整理，保留上游工程命名和源码版权声明。上述实机结果归属原项目，未提供独立复测或工业现场部署数据。

上游基线 `b34cbc3` 根目录未见项目级 LICENSE，[GitHub 仓库元数据](https://api.github.com/repos/woaiwang/F407_IndustrialMonitor) 的 license 字段为 null。项目代码的再分发授权尚未确认，使用或再分发前请向原作者核实。第三方组件按各自声明与随附许可使用，不能据此推定整个仓库采用同一许可。

| 组件                                                         | 版权主体与随附条款                                           |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [CMSIS](Drivers/CMSIS/LICENSE.txt)                           | Arm 及相关贡献者，Apache-2.0，子组件另有声明时按其声明       |
| [STM32F4 CMSIS Device](Drivers/CMSIS/Device/ST/STM32F4xx/LICENSE.txt) | STMicroelectronics，优先适用软件包许可，缺少适用条款时按 Apache-2.0 |
| [STM32F4 HAL](Drivers/STM32F4xx_HAL_Driver/LICENSE.txt)      | STMicroelectronics，优先适用软件包许可，缺少适用条款时按 BSD-3-Clause |
| [FreeRTOS](Middlewares/Third_Party/FreeRTOS/Source/LICENSE)  | Copyright (C) 2020 Amazon.com, Inc. or its affiliates. All Rights Reserved. MIT 许可 |

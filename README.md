# CAN-LVGL-Dashboard

基于 **STM32F103 + CAN 总线 + LVGL** 的车载中控仪表盘通信与显示系统。项目模拟车辆控制单元通过 CAN 总线发送车辆状态数据，显示端完成 CAN 数据接收、协议解析和 LVGL 仪表盘刷新，同时提供 Bootloader/IAP 固件升级链路，覆盖嵌入式 GUI、车载通信、串口调试和固件更新等典型场景。


## 项目亮点

- 基于 STM32F103ZET6 搭建车载仪表显示端，使用 LVGL 实现速度表、指示灯、时间、报警状态等 UI 显示。
- 基于 STM32F103C8T6 搭建车辆控制单元模拟端，周期性发送车速、报警、背光、转向灯、时间等 CAN 数据。
- 设计 8 字节 CAN 应用层数据帧，完成帧头校验、字段解析和 UI 状态映射。
- 实现 Bootloader + APP 分区烧录方案，支持通过串口/Ymodem 与 CAN 协同完成 IAP/OTA 升级流程。
- 提供独立 USB Bridge/升级工具工程，便于调试日志输出、升级命令下发和固件传输。
- 工程包含 APP1/APP2 两套仪表 UI，可用于不同主题界面或升级切换演示。

## 技术栈

| 分类 | 技术/模块 |
| --- | --- |
| 主控芯片 | STM32F103ZET6、STM32F103C8T6 |
| 开发框架 | STM32 HAL、Keil MDK-ARM、STM32CubeMX |
| 图形显示 | LVGL、SPI LCD |
| 通信接口 | CAN、USART |
| 升级方案 | Bootloader、IAP、Ymodem、Flash 分区 |
| 调试工具 | ST-Link Utility、串口助手、Xshell |

## 系统架构

系统由 **中控显示端、CAN 数据模拟端、USB Bridge 升级端、PC Host** 组成。显示端通过 CAN 接收车辆状态帧并刷新 LVGL 界面；升级端通过串口接收 PC 侧命令与固件文件，并通过固件传输链路完成目标设备升级。

![系统架构图](./整个系统流程图.png)

## 显示效果

### APP1 仪表盘界面

![APP1 Dashboard](./APP1.png)

### APP2 仪表盘界面

![APP2 Dashboard](./APP2.png)

## CAN 数据协议

本项目使用 8 字节应用层 CAN 数据帧描述仪表盘状态。数据帧以 `0xAF` 作为帧头，后续字段用于描述车速、报警状态、背光控制、转向灯、时间以及帧计数信息。

![CAN 数据协议](./CAN数据协议.png)

| Byte | 字段 | 说明 | 取值范围 |
| --- | --- | --- | --- |
| Byte0 | Start Byte | 帧头标识 | 固定 `0xAF` |
| Byte1 | Instrument Speed | 仪表速度百分比 | `0-100` |
| Byte2 | Water Temperature Alarm | 水温报警状态 | `0` 关闭，`1` 报警 |
| Byte3 | Seat Belt Alarm | 安全带报警状态 | `0` 关闭，`1` 报警 |
| Byte4 | Backlight Control | 背光颜色/状态控制 | `0` 关闭，`1` 黄色，`2` 红色 |
| Byte5 | Turn Signal Indicator | 转向灯状态 | `0` 关闭，`1` 开启 |
| Byte6 | Time/Date Field | 年份高位或小时字段 | 根据帧计数复用 |
| Byte7 | Frame Counter ID | 帧计数/时间字段复用 ID | `0-12` |

未使用或保留字段默认填充 `0xAA`，便于调试时区分有效字段与保留字段。

## 项目结构

```text
CAN-Lvgl-Dashboard
├── C8T5_Usb_tool/              # USB Bridge / 固件升级传输程序，STM32F103C8
├── C8T6_Send_Faker/            # 车辆 CAN 数据模拟发送端，STM32F103C8
├── Car_APP1/                   # 车载仪表 APP1 工程，STM32F103ZET6 + LVGL
├── Car_APP2/                   # 车载仪表 APP2 工程，STM32F103ZET6 + LVGL
├── ZET6_Recv_DashboardAPP1/    # CAN 接收仪表盘 APP1，STM32F103ZET6 + LVGL
├── ZET6_Recv_DashboardAPP2/    # CAN 接收仪表盘 APP2，STM32F103ZET6 + LVGL
├── APP1.png                    # APP1 界面效果图
├── APP2.png                    # APP2 界面效果图
├── 整个系统流程图.png           # 系统通信架构图
├── CAN数据协议.png              # CAN 应用层协议说明图
├── APP_Car1.bin                # APP1 bin 固件
├── APP_Car2.bin                # APP2 bin 固件
├── Bootloader.bin              # Bootloader 固件
├── info.bin                    # 启动/分区信息文件
├── all1.hex                    # 打包后的 APP1 程序
├── all2.hex                    # 打包后的 APP2 程序
└── README.md
```

## 子工程说明

| 工程目录 | 芯片 | 作用 |
| --- | --- | --- |
| `C8T5_Usb_tool` | STM32F103C8 | 作为 USB Bridge/升级传输端，负责升级命令、Ymodem 固件传输和 CAN 协同通信 |
| `C8T6_Send_Faker` | STM32F103C8 | 作为车辆控制单元模拟器，发送车速、报警和控制类 CAN 数据 |
| `Car_APP1` | STM32F103ZET6 | APP1 仪表盘应用，包含 LVGL UI 和 CAN 数据处理逻辑 |
| `Car_APP2` | STM32F103ZET6 | APP2 仪表盘应用，包含另一套 LVGL UI 主题 |
| `ZET6_Recv_DashboardAPP1` | STM32F103ZET6 | 显示端 APP1 接收工程，用于 CAN 数据接收与仪表刷新 |
| `ZET6_Recv_DashboardAPP2` | STM32F103ZET6 | 显示端 APP2 接收工程，用于 CAN 数据接收与仪表刷新 |

每个源码工程目录中均包含 Keil MDK-ARM 工程文件和 STM32CubeMX `.ioc` 配置文件，可打开对应 `MDK-ARM/*.uvprojx` 进行编译和调试。

## 核心实现

### 1. LVGL 仪表盘显示

显示端完成 LVGL 初始化、LCD 刷新、UI 资源加载和车辆状态映射。CAN 数据解析后会驱动速度表指针、报警图标、背光颜色、转向灯、时间等界面元素刷新。

主要代码位置：

```text
Car_APP*/Core/Src/main.c
Car_APP*/midware/ui/
Car_APP*/midware/lvgl/
ZET6_Recv_DashboardAPP*/Core/Src/main.c
ZET6_Recv_DashboardAPP*/midware/ui/
```

### 2. CAN 通信与协议解析

CAN 接收端通过过滤器接收车辆状态帧，并根据自定义 8 字节协议解析车速、报警状态和控制字段。发送端 `C8T6_Send_Faker` 用于模拟车辆控制单元，便于脱离真实汽车环境进行显示端联调。

主要代码位置：

```text
Core/Src/can.c
Core/Inc/can.h
canif
can_handle
```

### 3. Bootloader/IAP 升级

项目采用 Bootloader + APP 的 Flash 分区方式。PC 端通过串口发送升级命令，USB Bridge 侧接收固件文件并与目标设备通信，目标端进入 IAP 模式后完成 APP 固件更新。

升级链路包含：

- 串口命令触发 IAP 模式
- Ymodem 传输固件文件
- Flash 分区写入
- CAN 应答确认
- APP1/APP2 固件切换验证

## 固件与烧录

### 固件文件

| 文件 | 说明 |
| --- | --- |
| `Bootloader.bin` | Bootloader 固件 |
| `info.bin` | 启动/分区信息 |
| `APP_Car1.bin` | APP1 应用固件 |
| `APP_Car2.bin` | APP2 应用固件 |
| `all1.hex` | 打包后的 APP1 程序 |
| `all2.hex` | 打包后的 APP2 程序 |

### Flash 地址

使用 ST-Link Utility 烧写：

| 固件 | Flash 地址 |
| --- | --- |
| `Bootloader.bin` | `0x08000000` |
| `info.bin` | `0x08006000` |
| `APP_Car1.bin` / APP 固件 | `0x08008000` |

原始说明中的 APP 固件名为 `app1.bin`，当前目录中的实际文件名为 `APP_Car1.bin` 和 `APP_Car2.bin`。

## OTA/IAP 升级流程

1. 目标设备进入 IAP 升级模式。
2. 使用串口助手发送十六进制升级命令：

```text
AF0001FA
```

3. 查看串口 2 是否收到设备回复。
4. 使用 Xshell 连接串口。
5. 选择需要升级的 APP bin 文件，例如 `APP_Car2.bin`。
6. 通过 Ymodem 将固件传输到单片机。
7. 传输完成后重启设备，验证新 APP 是否正常运行。

## 硬件连接

### CAN 模块连接

| CAN 模块 | 单片机 |
| --- | --- |
| `VCC` | `5V` |
| `GND` | `GND` |
| `TX` | `PA12` |
| `RX` | `PA11` |

### USB 转 TTL 状态监视

#### C8T6 串口 1

| USB 转 TTL | 单片机 |
| --- | --- |
| `GND` | `GND` |
| `TX` | `PA10` |
| `RX` | `PA9` |

#### C8T6 串口 2

| USB 转 TTL | 单片机 |
| --- | --- |
| `GND` | `GND` |
| `TX` | `PA3` |
| `RX` | `PA2` |

#### ZET6 串口

| USB 转 TTL | 单片机 |
| --- | --- |
| `GND` | `GND` |
| `TX` | `PA3` |
| `RX` | `PA2` |


该项目覆盖嵌入式开发中从底层通信到上层 UI 的完整链路：

- STM32 GPIO、SPI、USART、CAN、RTC、TIM 等外设初始化与调试
- CAN 应用层协议设计、数据帧构造与解析
- LVGL 在资源受限 MCU 上的移植与界面开发
- Bootloader、Flash 分区、IAP/OTA 升级流程设计
- 多工程协同调试、串口日志定位和固件打包验证


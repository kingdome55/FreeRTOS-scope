# FreeRTOS 多功能示波器

[![MCU](https://img.shields.io/badge/MCU-STM32F103RCTx-blue?style=flat-square)](https://www.st.com/en/microcontrollers-microprocessors/stm32f103rc.html)
[![RTOS](https://img.shields.io/badge/RTOS-FreeRTOS%20V11.1.0-orange?style=flat-square)](https://www.freertos.org/)
[![IDE](https://img.shields.io/badge/IDE-STM32CubeIDE-green?style=flat-square)](https://www.st.com/en/development-tools/stm32cubeide.html)
[![License](https://img.shields.io/badge/License-See%20LICENSE-lightgrey?style=flat-square)](LICENSE)

基于 STM32F103RCTx + FreeRTOS 的便携式多功能测量工具。在一块板上集成**数字示波器、数字万用表、信号发生器**三个功能，通过 SPI 屏幕本地显示波形与读数，全部由板载资源完成，不依赖上位机。

> 源码中的作者注释为 `liuyu`（2025-11 ~ 2026-05）。本项目在原工程基础上做开源仓库标准化，保留原始实现。

---

## 目录

- [功能特性](#功能特性)
- [硬件概览](#硬件概览)
- [目录结构](#目录结构)
- [快速开始](#快速开始)
- [操作说明](#操作说明)
- [文档](#文档)
- [已知限制](#已知限制)
- [许可证与第三方组件](#许可证与第三方组件)

## 功能特性

| 功能 | 实现 | 依据 |
|------|------|------|
| 波形采集 | ADC1 常规序列，TIM3_TRGO 硬件触发 + DMA，1024 点缓存 | `App/waveform_capture.c` |
| 触发方式 | PA3 上升沿 EXTI 触发；10 ms Hold-off 防重复触发；100 ms 强制触发兜底 | `App/waveform_capture.c` |
| 波形显示 | SPI1 → LCD，320×240，支持 X/Y 缩放、双游标、触发电平显示 | `App/Drivers/lcd.h`、`App/GUI/` |
| 数字万用表 | 电压 2V/10V/50V，电阻 1k/10k/100k/1MΩ，由 GPIO 拨码选挡 | `App/dmm.c`、`App/dmm.h` |
| 信号发生器 | DAC1 OUT1 + TIM5_TRGO + DMA 循环输出；OFF/正弦/三角/方波；50 Hz ~ 50 kHz 九挡 | `App/waveform_generator.c`、`App/GUI/generator_panel.c` |
| 多任务调度 | FreeRTOS 抢占式调度，4 个应用任务 + 2 个软件定时器 | `Core/Src/main.c`、`Core/Inc/FreeRTOSConfig.h` |

## 硬件概览

| 项目 | 规格 |
|------|------|
| 主控 | STM32F103RCTx，LQFP64，72 MHz（HSE + PLL ×9） |
| 显示 | LCD 320×240，SPI1（PB3=SCK、PB5=MOSI，AFIO 重映射），CS=PD2、RS=PC12、RST=PB4、BL=PB6 |
| 波形输入 | ADC1_IN1（PA1），外部触发 PA3（EXTI3 上升沿） |
| 万用表输入 | ADC1_IN9（PB1），挡位选择 PB12/PB13/PB14/PB15/PC6/PC7 |
| 信号输出 | DAC1_OUT1（PA4），采样触发 TIM5_TRGO |
| 调试串口 | USART1，PA9=TX / PA10=RX，115200-8-N-1（仅初始化，应用层未使用） |

完整引脚表与外设配置见 [`docs/HARDWARE.md`](docs/HARDWARE.md)。

## 目录结构

```
FreeRTOS-scope/
├── App/                      # 应用层
│   ├── dmm.c/.h              # 数字万用表：挡位、换算、注入序列回调
│   ├── waveform_capture.c    # 示波器：EXTI 触发、ADC DMA、采样率
│   ├── waveform_generator.c  # 信号发生器：波形表、DAC DMA、采样率
│   ├── Drivers/              # LCD 驱动（头文件 + 预编译库 + 生成工具 + 字库参数）
│   ├── GUI/                  # 波形/缩放/游标/面板等界面部件
│   └── Tasks/                # Key / LCD / LED / Buzzer 任务与按键状态机
├── Core/                     # CubeMX 生成：main、中断、MSP、FreeRTOSConfig
├── Drivers/                  # ST HAL 驱动、CMSIS 器件头文件
├── FreeRTOS/                 # FreeRTOS 内核源码与移植层
├── docs/                     # 硬件、架构、构建文档
├── demo.ioc                  # STM32CubeMX 配置源文件
├── STM32F103RCTX_FLASH.ld    # 链接脚本
├── demo.launch               # CubeIDE 调试配置
└── .cproject / .project      # STM32CubeIDE 工程描述
```

## 快速开始

1. 安装 **STM32CubeIDE**（含 `arm-none-eabi-gcc` 工具链）。
2. 克隆仓库（需包含 `App/Drivers/` 下的 `lcd.a` 与 `lcd_tool.exe`，二者为构建必需）：

   ```bash
   git clone https://github.com/kingdome55/FreeRTOS-scope.git
   ```

3. 在 CubeIDE 中选择 `File → Open Projects from File System...`，指向仓库根目录，勾选工程后导入。
4. 工程配置中已设置预构建步骤调用 `App/Drivers/lcd_tool.exe`（Windows 可执行文件）；非 Windows 环境需先提供等价工具，详见 [`docs/BUILD.md`](docs/BUILD.md)。
5. `Project → Build Project`（F7）编译，生成 `Debug/demo.elf`。
6. 用 ST-Link 连接目标板，`Run → Debug`（F11）下载运行。

生成代码的配置源为 `demo.ioc`；在 CubeMX 中修改外设后重新生成会覆盖 `Core/` 下的用户代码，请先备份。

## 操作说明

| 输入 | 行为 |
|------|------|
| KEY1 / KEY2 / KEY3 / KEY4 | 面板选中与返回（详见 `App/Tasks/Keys/` 与 `App/GUI/` 各面板的 `Select` / `Deselect`） |
| KEY_UP / KEY_DOWN | 调整当前选中面板的参数；信号发生器可选波形形状与频率 |
| 信号发生器面板 | 波形：OFF → Sin → Triangle → Square；频率挡位：50/100/200/500/1k/2k/5k/10k/50k Hz |

万用表挡位由 PB12/PB13/PB14/PB15/PC6/PC7 六个 GPIO 电平决定，不使用屏幕菜单（`App/dmm.c`）。

## 文档

- [`docs/HARDWARE.md`](docs/HARDWARE.md) — 引脚分配、外设配置、信号链路
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — 任务划分、任务间通信、中断与 DMA 协作
- [`docs/BUILD.md`](docs/BUILD.md) — 工具链、编译、烧录、常见问题
- [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) — 第三方与闭源组件说明
- [`CHANGELOG.md`](CHANGELOG.md) — 变更记录

## 已知限制

- **串口未用于数据上传**：USART1 仅完成初始化，应用代码中无发送/接收调用；远端旧描述中的"串口上传、上位机绘波形"与当前源码不符。波形在板载 LCD 本地显示。
- **LCD 驱动为预编译库**：`App/Drivers/lcd.a` 无配套源码，屏幕驱动芯片型号未记录；`lcd_tool.exe` 为 Windows 可执行文件，是构建预构建步骤的一部分。
- **电源与原理图未记录**：本仓库未包含原理图、PCB 文件或供电电压说明。
- **演示视频未记录**：仓库内无演示视频链接。

## 许可证与第三方组件

本项目自有源码的许可见 [`LICENSE`](LICENSE)。仓库内含 FreeRTOS（MIT）、ST HAL 驱动、CMSIS 器件头文件及课程配套的预编译 LCD 库，各自的来源与许可状态见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。使用闭源组件时请遵守其原始授权条款。

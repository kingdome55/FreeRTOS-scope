# 硬件与引脚

本文只记录源码与 CubeMX 配置中可核对的内容。未在原工程中出现的信息标注为"未记录"。

## 主控与时钟

| 项目 | 值 | 来源 |
|------|----|----|
| MCU | STM32F103RCTx，LQFP64 | `demo.ioc:82-83`、`STM32F103RCTX_FLASH.ld` |
| 系统时钟 | 72 MHz，HSE + PLL ×9 | `Core/Src/main.c:166-185` |
| ADC 时钟 | PCLK2 / 6 | `Core/Src/main.c:191-193` |
| 设备宏 | `USE_HAL_DRIVER`、`STM32F103xE` | `.cproject` |

## 引脚分配

### 显示（SPI1）

| 信号 | 引脚 | 配置 | 来源 |
|------|------|------|------|
| SPI1_SCK | PB3 | AFIO 重映射，复用推挽 | `Core/Src/stm32f1xx_hal_msp.c:288-297` |
| SPI1_MOSI | PB5 | AFIO 重映射，复用推挽 | 同上 |
| LCD_NSS | PD2 | 软件控制，推挽输出 | `Core/Inc/main.h:93-94`、`Core/Src/main.c:583-584` |
| LCD_RS | PC12 | 推挽输出 | `Core/Inc/main.h:91-92` |
| LCD_RST | PB4 | 推挽输出 | `Core/Inc/main.h:95-96` |
| LCD_BL | PB6 | 推挽输出 | `Core/Inc/main.h:97-98` |

SPI1 参数：主机模式、双线全双工、8 位、CPOL=Low、CPHA=1Edge、软件 NSS、预分频 4、MSB 先发、CRC 关闭（`Core/Src/main.c:348-360`）。发送使用 DMA1_Channel3（`Core/Src/stm32f1xx_hal_msp.c:301-302`）。

LCD 逻辑分辨率：X 0~319、Y 0~239（`App/Drivers/lcd.h:53-55`）。

### 波形采集（ADC1 常规序列）

| 信号 | 引脚 | 配置 | 来源 |
|------|------|------|------|
| ADC1_IN1 | PA1 | 模拟输入，常规序列 Rank1 | `Core/Src/stm32f1xx_hal_msp.c:110-118`、`Core/Src/main.c:234-237` |
| 触发输入 | PA3 | EXTI 上升沿，中断优先级 5 | `Core/Inc/main.h:70-72`、`Core/Src/main.c:603-607,642-643` |

- 常规转换由 TIM3_TRGO 触发，采样时间 1.5 周期，非连续扫描（`Core/Src/main.c:220-227`）。
- DMA1_Channel1，外设到内存，半字对齐，Normal 模式，长度 1024（`Core/Src/stm32f1xx_hal_msp.c:126-134`、`App/waveform_capture.c:15-16,86`）。
- 采样率 = 72 MHz / (TIM3_PSC+1) / (TIM3_ARR+1)，初始值 PSC=0、ARR=561（`Core/Src/main.c:433-436`、`App/waveform_capture.c:70-71`）。
- 原始码换算：`waveform[i] = raw / 4095 × 3.3 × 2 − 2.5`（`App/waveform_capture.c:106`）。

### 万用表与辅助采集（ADC1 注入序列）

| Rank | 通道 | 引脚 | 用途 | 来源 |
|------|------|------|------|------|
| 1 | ADC1_IN9 | PB1 | 万用表运放输出 | `Core/Src/main.c:244-246`、`App/dmm.c:60` |
| 2 | VREFINT | 内部 | 反推 VDDA | `Core/Src/main.c:259-261`、`App/dmm.c:58` |
| 3 | ADC1_IN8 | PB0 | 稳压电源输出电压（×13） | `Core/Src/main.c:269-271`、`App/dmm.c:63` |
| 4 | ADC1_IN0 | PA0 | 触发电平 | `Core/Src/main.c:279-281`、`App/dmm.c:69` |

注入转换由 TIM2_TRGO 触发；TIM2 PSC=7199、ARR=999（`Core/Src/main.c:248,388-391`）。

### 万用表挡位选择（GPIO 输入，下拉）

| 挡位 | 引脚 | 来源 |
|------|------|------|
| 50V | PB12 | `Core/Inc/main.h:73-74`、`App/dmm.c:100-103` |
| 10V | PB13 | `Core/Inc/main.h:75-76`、`App/dmm.c:104-107` |
| 2V | PB14 | `Core/Inc/main.h:77-78`、`App/dmm.c:108-111` |
| 10kΩ | PB15 | `Core/Inc/main.h:79-80`、`App/dmm.c:112-115` |
| 100kΩ | PC6 | `Core/Inc/main.h:81-82`、`App/dmm.c:116-119` |
| 1MΩ | PC7 | `Core/Inc/main.h:83-84`、`App/dmm.c:120-123` |
| 1kΩ（默认） | 以上均为低 | `App/dmm.c:124-127` |

### 信号发生器（DAC1）

| 信号 | 引脚 | 配置 | 来源 |
|------|------|------|------|
| DAC_OUT1 | PA4 | 模拟输出，输出缓冲关闭 | `Core/Src/stm32f1xx_hal_msp.c:208-213`、`Core/Src/main.c:312-325` |

- 触发源：TIM5_TRGO；DMA2_Channel3，内存到外设，半字对齐，Circular 模式（`Core/Src/main.c:320-322`、`Core/Src/stm32f1xx_hal_msp.c:217-224`）。
- 目标采样率 = 1000 × 频率，上限 500 kHz；TIM5 PSC 固定为 0，ARR = 72 MHz / 采样率（`App/waveform_generator.c:47-70`）。
- 波形幅值：OFF 输出码 1241；方波高 2482 / 低 1241；正弦与三角按 `1 + sin` / `1 + t` 计算后转 12 位码（`App/waveform_generator.c:74-117`）。

### 按键、指示与串口

| 功能 | 引脚 | 配置 | 来源 |
|------|------|------|------|
| KEY_UP | PC13 | 输入，上拉 | `Core/Inc/main.h:60-61`、`Core/Src/main.c:590-594` |
| KEY_DOWN | PC14 | 输入，上拉 | `Core/Inc/main.h:62-63` |
| KEY3 | PC15 | 输入，上拉 | `Core/Inc/main.h:64-65` |
| KEY4 | PC0 | 输入，上拉 | `Core/Inc/main.h:66-67` |
| KEY1 | PC9 | 输入，上拉 | `Core/Inc/main.h:87-88` |
| KEY2 | PA8 | 输入，上拉 | `Core/Inc/main.h:89-90`、`Core/Src/main.c:621-625` |
| LED1 | PC3 | 推挽输出 | `Core/Inc/main.h:68-69` |
| Buzzer | PC8 | 推挽输出 | `Core/Inc/main.h:85-86` |
| USART1_TX | PA9 | 115200-8-N-1 | `Core/Src/main.c:520-528`、`Core/Src/stm32f1xx_hal_msp.c:461-463` |
| USART1_RX | PA10 | 同上 | 同上 |

## 未记录项

- 供电方式、输入电压范围、电池/稳压器型号：未记录
- 原理图、PCB、BOM：未记录
- LCD 驱动芯片具体型号：未记录（`App/Drivers/lcd.a` 为预编译库）
- 模拟前端运放/比较器型号：未记录

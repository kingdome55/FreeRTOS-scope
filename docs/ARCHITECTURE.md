# 软件架构

本文只记录源码中可核对的实现，含对应文件与行号。

## 启动流程

`Core/Src/main.c:94-151`：

1. `HAL_Init()` → `SystemClock_Config()`（72 MHz）
2. 外设初始化：`MX_GPIO_Init`、`MX_DMA_Init`、`MX_USART1_UART_Init`、`MX_SPI1_Init`、`MX_ADC1_Init`、`MX_TIM2/3_Init`、`MX_DAC_Init`、`MX_TIM5_Init`
3. 应用初始化：`Buzzer_Init()`、`vLCDTaskInit()`、`vDMMInit()`、`WaveformCapture_Init()`、`WaveformGenerator_Init()`
4. 创建任务并启动调度器：`vTaskStartScheduler()`

## FreeRTOS 任务

配置见 `Core/Inc/FreeRTOSConfig.h`；任务创建见 `Core/Src/main.c:134-137`。

| 任务 | 函数 | 栈（字） | 优先级 | 职责 |
|------|------|---------|--------|------|
| Key | `vKeyTask` | 128 | 3 | 每 10 ms 扫描 6 个按键（`App/Tasks/key_task.c`） |
| Buzzer | `vBuzzerTask` | 128 | 1 | 等待计数信号量后执行蜂鸣动作；当前动作代码被注释（`App/Tasks/buzzer_task.c:21-31`） |
| LCD | `vLCDTask` | 256 | 1 | 等待事件组比特位并按需重绘各面板（`App/Tasks/lcd_task.c`） |
| LED | `vLEDTask` | 128 | 0 | PC3 以 100 ms 间隔闪烁（`App/Tasks/led_task.c`） |

内核配置要点（`Core/Inc/FreeRTOSConfig.h`）：

- `configCPU_CLOCK_HZ = 72000000`，`configTICK_RATE_HZ = 100`
- `configUSE_PREEMPTION = 1`，`configMAX_PRIORITIES = 5`
- `configSUPPORT_DYNAMIC_ALLOCATION = 1`，`configSUPPORT_STATIC_ALLOCATION = 0`
- `configTOTAL_HEAP_SIZE = 8192`
- `configUSE_TIMERS = 1`，`configTIMER_TASK_PRIORITY = configMAX_PRIORITIES - 1`
- `configUSE_EVENT_GROUPS = 1`，`configUSE_MUTEXES = 1`，`configUSE_COUNTING_SEMAPHORES = 1`
- `configMAX_SYSCALL_INTERRUPT_PRIORITY = 5<<4`，`configKERNEL_INTERRUPT_PRIORITY = 15<<4`
- `configCHECK_FOR_STACK_OVERFLOW = 0`，`configGENERATE_RUN_TIME_STATS = 0`

## 任务间通信

| 机制 | 对象 | 用途 | 来源 |
|------|------|------|------|
| 事件组 | `xEventGroupForLCD` | 面板重绘请求，各比特位对应一个部件 | `App/Tasks/lcd_task.c:19,45-88`、`App/GUI/*.c` |
| 二值信号量 | `xSemaphoreForDMA` | LCD 任务内 DMA 发送同步 | `App/Tasks/lcd_task.c:18,41` |
| 计数信号量 | `xBinarySempahoreForBuzzer` | 蜂鸣请求，容量 5，初值 0 | `App/Tasks/buzzer_task.c:13-19,34-37` |
| 队列（邮箱） | `xMailbox` | 长度 1 的 `DMMData_t`，存放万用表测量结果 | `App/dmm.c:13,22-25,38-46` |

## 波形采集链路

`App/waveform_capture.c`：

1. `WaveformCapture_Init()` 启动 TIM3，创建 10 ms 一次性 Hold-off 定时器与 100 ms 周期强制触发定时器。
2. PA3 上升沿 → `HAL_GPIO_EXTI_Callback()`：关中断、`HAL_ADC_Start_DMA` 采集 1024 点，启动 Hold-off 并复位强制触发定时器。
3. `HAL_ADC_ConvCpltCallback()`：按 `raw/4095×3.3×2−2.5` 转换为电压，置位 `WAVEFORM_PANEL_REPAINT_BIT`。
4. Hold-off 回调清 EXTI3 标志并重新开中断；强制触发回调用 `__HAL_GPIO_EXTI_GENERATE_SWIT(GPIO_PIN_3)` 软件触发。

采样率由 TIM3 的 PSC/ARR 决定（72 MHz / (PSC+1) / (ARR+1)），通过 `WaveformCapture_SetSampleRate()` 修改（`App/waveform_capture.c:50-72`）。

## 万用表链路

`App/dmm.c`：

1. `vDMMInit()` 创建邮箱、启动 TIM2、校准 ADC1、启动注入序列中断。
2. `HAL_ADCEx_InjectedConvCpltCallback()` 读取 4 个注入通道：VREFINT 反推 VDDA、万用表电压、稳压电源 ×13、触发电平；按当前 GPIO 挡位换算测量值，覆盖写入邮箱，置位 PWR/DMM 重绘位。
3. 电压挡换算系数：2V×1、10V×5、50V×25；电阻挡按 `Rx = fVin/(2.5−fVin)×R0` 与 `R1=2e6` 并联修正（`App/dmm.c:135-180`）。

## 信号发生链路

`App/waveform_generator.c`：

1. `AutoSampleRate()` 按 1000×频率计算目标采样率，上限 500 kHz，据此设置 TIM5 的 PSC/ARR。
2. `PrepareWaveformData()` 生成 1000 点（或降采样后）的 12 位波形码：OFF=1241、正弦、三角、方波（高 2482 / 低 1241）。
3. `RestartDAC()` 停止 TIM5 与 DAC DMA → 重算波形 → `HAL_DAC_Start_DMA(DAC_CHANNEL_1, ..., DAC_ALIGN_12B_R)` → 启动 TIM5。
4. 形状与频率由 `App/GUI/generator_panel.c` 的按键回调设置：形状 4 挡循环；频率为 50/100/200/500/1k/2k/5k/10k/50k Hz 九挡循环。

## 显示链路

`App/Tasks/lcd_task.c` + `App/Drivers/lcd.h`：

- `LCD_InitTypeDef` 提供复位、发命令、发数据三个回调，由任务层注入，LCD 驱动本身不直接依赖 HAL（`App/Drivers/lcd.h:17-23`）。
- 任务等待 `ALL_REPAINT_BITS` 中任意位，按位置调用 `PwrLabel_Repaint`、`DMMLabel_Repaint`、各面板与游标重绘函数（`App/Tasks/lcd_task.c:45-88`）。
- GUI 部件只依赖 `lcd.h` 抽象接口，位于 `App/GUI/`。

## 中断资源

| 中断 | 用途 | 优先级 | 来源 |
|------|------|--------|------|
| EXTI3 | 波形触发输入 | 抢占 5 | `Core/Src/main.c:642-643` |
| DMA1_Channel1 | ADC1 常规序列传输完成 | 6 | `Core/Src/main.c:549-551` |
| DMA1_Channel3 | SPI1 TX | 6 | `Core/Src/main.c:552-554` |
| DMA2_Channel3 | DAC CH1 | 0 | `Core/Src/main.c:555-557` |
| TIM6 | HAL 时基（`HAL_IncTick`） | — | `Core/Src/main.c:662-670`、`Core/Src/stm32f1xx_hal_timebase_tim.c` |

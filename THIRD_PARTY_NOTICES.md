# 第三方组件声明

本仓库包含以下第三方或预编译组件。下表只记录可从源码/文件中核对的事实；未记录项如实标注。

| 组件 | 路径 | 版本/标识 | 许可 | 依据 |
|------|------|-----------|------|------|
| FreeRTOS Kernel | `FreeRTOS/` | V11.1.0（头文件注释） | MIT | `Core/Inc/FreeRTOSConfig.h:1-27` 内含 MIT 全文与 SPDX |
| STM32F1xx HAL Driver | `Drivers/STM32F1xx_HAL_Driver/` | 未记录 | 未记录（ST 固件包随 CubeMX 分发） | 文件头为 STMicroelectronics 版权声明 |
| CMSIS 器件头文件 | `Drivers/CMSIS/` | 未记录 | 未记录 | `stm32f103xe.h` 为 ST 提供 |
| LCD 驱动库 | `App/Drivers/lcd.a` | 未记录 | 未记录 | 预编译 archive，仓库内无源码与许可文件 |
| LCD 配置字库参数 | `App/Drivers/fp.h` | 未记录 | 未记录 | 仅含一个字符串宏 `FP` |
| LCD 生成工具 | `App/Drivers/lcd_tool.exe` | 未记录 | 未记录 | Windows 可执行文件，被 `.cproject` 预构建步骤调用 |

## 说明

- 本项目应用层源码（`App/` 下 `.c` / `.h`，`Core/Src/main.c` 等由作者编写部分）与文档按 `LICENSE` 中的 MIT 许可发布。
- FreeRTOS 内核的 MIT 许可文本保留在 `Core/Inc/FreeRTOSConfig.h` 与 `FreeRTOS/` 源码头中，随源码一起分发。
- ST HAL 与 CMSIS 文件来自 STM32CubeMX 生成，其许可以 STMicroelectronics 官方条款为准；本仓库未附加额外限制。
- `lcd.a`、`lcd_tool.exe`、`fp.h` 为课程配套预编译资源，**原始授权条款未记录**。若用于商业用途，请自行向原始提供方确认授权；如无法确认，应从工程中移除相关文件并替换为你自有的 LCD 驱动。
- 本声明不替代上述组件各自的许可文件；如有冲突，以原组件许可为准。

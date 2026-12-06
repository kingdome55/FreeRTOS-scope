# 构建与烧录

## 环境要求

| 项目 | 要求 | 说明 |
|------|------|------|
| IDE | STM32CubeIDE | 工程由 CubeIDE 生成，含 `.cproject` / `.project` / `demo.launch` |
| 编译器 | `arm-none-eabi-gcc` | 随 CubeIDE 安装 |
| 器件包 | STM32F1xx | `STM32F103RCTx`，LQFP64 |
| 调试器 | ST-Link | `demo.launch` 为 CubeIDE 调试配置 |
| 构建前工具 | `App/Drivers/lcd_tool.exe` | Windows 可执行文件，由 `.cproject` 的 prebuildStep 调用 |

生成代码的配置源为 `demo.ioc`。若在 STM32CubeMX 中修改外设后重新生成，会覆盖 `Core/` 下的用户代码，需提前备份。

## 构建步骤

1. 克隆仓库，确认以下文件存在（均为构建必需）：

   ```
   App/Drivers/lcd.a
   App/Drivers/lcd_tool.exe
   App/Drivers/fp.h
   STM32F103RCTX_FLASH.ld
   ```

2. 在 CubeIDE 中 `File → Open Projects from File System...`，选择仓库根目录，导入工程。
3. 选择工程，执行 `Project → Build Project`（F7），输出位于 `Debug/demo.elf`。
4. 链接脚本 `STM32F103RCTX_FLASH.ld` 已随仓库提供，无需额外配置。

### 预构建步骤说明

`.cproject:17` 的 `prebuildStep` 指向 `${workspace_loc:/${ProjName}/App/Drivers/lcd_tool.exe}`。该文件是 Windows 可执行程序；在非 Windows 环境下，需要自行提供等价工具或移除该步骤（移除后需确认 `lcd.a` 已存在且满足需求）。

## 烧录与调试

1. 用 ST-Link 连接目标板的 SWD 接口。
2. 在 CubeIDE 中选择 `demo.launch` 配置，执行 `Run → Debug`（F11）下载并进入调试。
3. 若使用其它工具，可直接使用 `Debug/demo.elf`（或转换后的 `.hex` / `.bin`）作为烧录镜像。

SWD 引脚定义未在仓库中记录，请按所用开发板/目标板的实际接线连接。

## 验证状态

| 项目 | 状态 | 说明 |
|------|------|------|
| 源码与配置完整性 | 已核对 | 188 个受版本控制文件，`Debug/` 编译产物已排除 |
| 本地编译 | 未执行 | 当前环境未安装 `arm-none-eabi-gcc` 与 STM32CubeIDE，无法实测编译 |
| 真机运行 | 未执行 | 无硬件连接 |

> 本仓库的编译验证需在装有 STM32CubeIDE 的环境中完成；上表如实标注未执行项，不将静态检查等同为编译通过。

## 常见问题

**Q：编译时报找不到 `lcd.a`？**
A：确认 `App/Drivers/lcd.a` 存在，且 `.cproject:73` 中的 `:lcd.a` 库引用未被删除。

**Q：CubeIDE 提示项目名相关的构建路径错误？**
A：本仓库已将 `.cproject` 中的 `${workspace_loc:/freertos_hal_template}` 修正为 `${workspace_loc:/${ProjName}}`。若你自己重新生成工程，请检查 `project id` 与 `buildPath`。

**Q：串口没有波形数据输出？**
A：USART1 在源码中仅完成初始化（`Core/Src/main.c:510-531`），应用代码无发送调用。波形通过 SPI 屏幕本地显示，不是串口上传架构。

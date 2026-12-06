# 变更记录

本文件记录本仓库的变更。格式参考 Keep a Changelog。

## [Unreleased]

### Added

- 仓库标准化：新增 `README.md`、`docs/HARDWARE.md`、`docs/ARCHITECTURE.md`、`docs/BUILD.md`
- 新增 `LICENSE`（MIT，适用于本项目自有源码与文档）
- 新增 `THIRD_PARTY_NOTICES.md`，记录 FreeRTOS、ST HAL、CMSIS 与预编译 LCD 资源的许可状态
- 新增 `.gitignore`，排除 `Debug/` 等编译产物
- 新增 `CHANGELOG.md`

### Changed

- 修正 `.cproject` 中残留的旧项目名 `${workspace_loc:/freertos_hal_template}`：
  - 两处 `buildPath` → `${workspace_loc:/${ProjName}}`
  - `project id` → `FreeRTOS-scope`
- 更正仓库描述：原描述"采集任务调度、栈、队列，串口上传，上位机实时绘波形"与源码不符；实际为板载 LCD 本地显示的示波器/万用表/信号发生器，USART1 未用于数据上传

### Notes

- 源码逻辑未改动；编译与真机运行未在本环境执行（无 ARM 工具链与硬件），详见 `docs/BUILD.md`
- Git 基线：`baseline-pre-standardization` 标签指向标准化前的原始快照

# Voice Input System 3.1.0 — Windows 源码发布版

修改日期：2026-12-14。

## 来源与许可证

本工程源自 [pofice/voice-input-method](https://github.com/pofice/voice-input-method)，保留其提交历史、原有声明与 `LICENSE`，沿用 **GPL-3.0-or-later**。本版以本机已运行的 Windows 功能分支 `4fb87ab` 为基线，而非上游所有后续更新。Windows 热键与剪贴板改动见原贡献提交 `8f979c4`，BAT 与 Windows 配置见 `4fb87ab`；相关 [PR #5](https://github.com/pofice/voice-input-method/pull/5) 已由上游合并。

## 本次发行调整

- 安装包 distribution 名称改为 `voice-input-system`，Windows 窗口及启动文字为 **Voice Input System**。
- 保留内部 `voice_input_method` 包、`voice-input` / `voice-input-cli` 命令和现有启动参数。
- 声明默认模型首次下载需要的 `modelscope` 依赖，补充 Windows 安装与手机 USB 收音说明。
- 加入日志及本地敏感配置忽略规则；本地日志、录音、虚拟环境、模型和第三方安装程序不随源码发布。
- 音频、识别、热键、文字处理、平台粘贴等 Python 业务源文件保持基线原样，不顺带修改识别或手机接入逻辑。

## 安装与第三方组件

本次是源码及 Python 包发布，不是包含模型和驱动的一键 EXE 安装器。推荐下载完整源码 ZIP 后按 README 创建独立 `.venv`。wheel 是附加 Python 包，单独安装 wheel 不包含根目录 BAT / YAML 的完整启动体验。

新旧 distribution 共用模块和命令，**不要在同一个虚拟环境并装 `voice-input-method` 与 `voice-input-system`**。本版版本号保留 3.1.0 以匹配未改变的运行时版本；发布标签使用独立名称 `voice-input-system-v3.1.0`，不挪动上游标签。

WO Mic 的手机 App、Windows 客户端及驱动是独立第三方软件，不在本项目 GPL 许可证下重新分发。识别模型也从原模型来源单独下载，使用者需遵守其条款。保留上游测试音频和演示资源，仅用于原项目相同用途，不添加对第三方资源权利的保证。

## 行为及验证边界

- Windows 配置仍为 CapsLock 按住录音、F7 长录音；短按仍沿用原实现（会触发一次短录音再补发 CapsLock），并未改为延迟触发方案。
- 设备选择仍通过现有 GUI 菜单或 `--device` 参数；没有固定 WO Mic 设备编号、没有自动重连/设备持久化新功能。
- 本版保留基线已知限制；上游后续剪贴板失败清理修正不在此基线内。不能将重新包装理解为所有问题均已修复。
- 不保证所有输入框接受模拟粘贴；不得将文件转写耗时当作真实录音到落字延迟。
- 安装依赖和获取模型通常需要互联网；本地推理与 USB 音频传输的联网边界见 README。

GPL 开源发布不代替其他可能必要的权利许可。本项目不附专利材料，不宣称发布者拥有第三方专利或商标。源码按许可证原有条款提供，不附新增限制性许可条件。

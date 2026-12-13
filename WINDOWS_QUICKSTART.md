# Voice Input System：Windows 安装与手机 USB 使用说明

## 1. 下载

- 仓库：https://github.com/mint-Lin/Voice-Input-System
- 发行包：https://github.com/mint-Lin/Voice-Input-System/releases

推荐下载 Release 的 `Voice-Input-System-3.1.0-source.zip`，解压到可写目录。不要在 ZIP 内直接双击 BAT；不要复制别人电脑的 `.venv`。

也可安装 Git 后在 PowerShell 中运行：

```powershell
git clone https://github.com/mint-Lin/Voice-Input-System.git
cd Voice-Input-System
```

## 2. 安装 Python 和依赖

需要 Python 3.10+，推荐 3.12。本项目没有捆绑 Python 或麦克风驱动。已有可用 Python 时可用 uv 准备环境：

```powershell
python -m pip install --user uv
python -m uv python install 3.12
python -m uv venv --python 3.12 .venv
python -m uv pip install -e ".[gui,windows]" --python .venv\Scripts\python.exe
```

这些命令在解压后的项目根目录执行。`modelscope` 已作为默认下载依赖声明。新建独立环境，不与旧 `voice-input-method` 包并装；此发行不发布到 PyPI，不要假设 `pip install voice-input-system` 会安装本仓库版本。

## 3. 自检与首次模型准备

```powershell
.\.venv\Scripts\voice-input-cli.exe doctor
.\.venv\Scripts\voice-input-cli.exe devices
```

首次准备默认 SeacoParaformer ONNX 模型通常需要联网及数百 MB 空间。`doctor` 验证依赖、音频文件读写和识别，不代表已验证实际麦克风、热键或目标应用输入。

## 4. 启动

双击 `start_voice_input.bat`，等待 `Models ready`。它使用项目目录的虚拟环境并显式载入 `config.windows.yaml`。BAT 是启动器而不是自动安装器；如果出错，请保留错误窗口查看信息。

不要直接在项目根目录不带配置运行 `voice-input`：仓库保留的 `config.yaml` 是上游的跨后端配置示例，含 Linux 示例路径和 Wayland 参数；Windows 请使用 BAT 或：

```powershell
.\.venv\Scripts\python.exe -u -m voice_input_method --config config.windows.yaml
```

- 按住 **CapsLock** 说话，松开后转写并向当前可编辑窗口发送粘贴。
- 短按沿用现有实现：触发短录音后补发 CapsLock；并非短按完全不录音。
- **F7** 开始/停止长录音；也可使用 GUI 按钮，建议一次录音不混用两种控制。
- 右键窗口 → **切换麦克风** → 选择当前设备。
- 长录音通常存到用户目录的 `voice-recordings`；注意音频及文字隐私。剪贴板会被识别结果覆盖。

## 5. 使用 Android 手机作为 USB 麦克风（保持现有方式）

手机 USB 功能是已有的第三方 WO Mic 接入方式，本仓库不提供自研手机 App、虚拟音频驱动或自动连接服务。

1. 从 [WO Mic 官方下载页](https://wolicheng.com/womic/download.html) 安装 Android 应用，以及 Windows 客户端和配套虚拟麦克风驱动。已有安装无需重复安装；以官方当前版本为准。
2. 使用支持数据传输的 USB 数据线连接手机和电脑。按官方 USB 说明启用 USB 调试，并仅对可信电脑确认授权。如客户端无法识别设备，检查手机 USB 驱动；必要时安装 [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) 并运行 `adb devices`，状态应为 `device`，而非 `unauthorized`。
3. 手机 WO Mic 选择 **USB** 并开始；电脑 WO Mic Client 选择 **连接 → 连接… → USB → 连接**。手机“等待连接”不是已连通。
4. 在 Windows 声音输入设置中确认 `WO Mic Device`（或官方实际提供的设备名），说话时输入电平应变化。
5. 在 Voice Input System 右键菜单选择该麦克风，定位目标文本框，再用 CapsLock 输入。

也可先运行 `devices` 获取当前编号，然后传入 `--device`。例如编号实际为 1 时：

```powershell
.\.venv\Scripts\python.exe -u -m voice_input_method --config config.windows.yaml --device 1
```

**编号不是固定的，重连/重启后要重新核对。** GUI 选择不持久保存，BAT 未固定任何设备，原有行为保持不变。不要把 WO Mic 仅有驱动而未实际连接误认为手机已经传声。

## 6. 本地识别、USB 与离线边界

- 完整模型可在电脑本地计算，默认识别不调用云端语音 API；首次安装和模型下载通常联网。
- USB 音频链路不要求同一 Wi-Fi，也不以互联网作为传声媒介；WO Mic 的广告/更新等仍可能联网。
- 默认空 `model_dir` 使用模型 ID，可能进行缓存解析或联网检查。严格离线时，先完成模型下载，再把 `config.windows.yaml` 中 `model_dir` 改为你机器上真实的完整模型目录。目录须包括 `model_quant.onnx`、`model_eb_quant.onnx`、配置、词表等，不能只复制两个权重。
- 不提供某台机器的绝对缓存路径作为通用配置。断网冷启动、USB 和最终文字输入需在自己的设备上验收，不保证所有第三方组件完全无网络访问。

## 7. 许可证与兼容性

工程源自 [pofice/voice-input-method](https://github.com/pofice/voice-input-method)，保留 GPL-3.0-or-later 和原有历史。见 `LICENSE`、`RELEASE_NOTES.md`。本版仅改发行/展示名及安装文档/默认下载依赖，不修改现有识别、热键或手机接入逻辑。其他系统源码保留，但本版不提供已验证的 macOS/Linux 二进制安装包。

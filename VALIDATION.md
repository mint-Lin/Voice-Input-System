# 发布验证记录

日期：2026-12-14。基线：本机运行版本 `4fb87ab`；发布环境为独立新建 Python 3.12 虚拟环境，未修改原安装目录。

- 29 个 `voice_input_method/**/*.py` 业务源码文件与基线内容一致（比较时只规范化 CRLF/LF），音频、模型、热键和Windows粘贴逻辑未修改。
- `LICENSE` 与基线一致。
- 干净环境安装 `.[gui,windows,dev]` 成功，`uv pip check` 无依赖冲突。
- 新 distribution 元数据为 `voice-input-system`；兼容 CLI `voice-input-cli info` 可运行并报告 3.1.0。
- `test_hotkey.py`、`test_hotkey_evdev.py`、`test_hotkey_windows.py`：31 passed。
- 完整非集成测试在 Windows 需排除 `test_platform_wayland.py`（其导入调用 Linux 专用 `os.getuid`）。使用 `PYTHONUTF8=1` 并排除该文件后：263 passed、1 failed、11 skipped、14 deselected。剩余失败为音频测试硬编码 `/tmp/test_out.wav`，本机该目录不存在；未为让测试通过修改源码或创建系统目录。
- 在新环境以完整本地模型目录、量化模型对 `tests/fixtures/chinese_speech_16k.wav` 运行真实转写，并经过原有 `clean_spaces`：输出“今天天气真不错我们一起去公园散步吧”。测试不录音、不模拟粘贴。
- 本次未重新采集手机麦克风、重连手机或关闭已有应用，不将历史USB连接记录当作本轮完整实机验收。
- Python运行依赖可能随新安装更新；依赖范围沿用上游，仅补充 `modelscope` 作为默认模型下载所需依赖。本次新安装的 `funasr-onnx` 为0.4.12，本机旧运行环境为0.4.11；二者并非逐包冻结复制。

## 产物验收

源码ZIP从最终Git提交归档，不含 `.git`、`.venv`、日志或个人录音。sdist显式包含Windows配置/BAT及测试夹具；wheel包含Python包资源与许可证，但不作为独立Windows启动安装器。使用者首选完整源码ZIP。

没有运行结果就不承诺：全部平台可用、全部测试通过、真实手机连接成功、所有目标应用粘贴可靠或完全断网启动。严格离线与USB安装边界见 `WINDOWS_QUICKSTART.md`。

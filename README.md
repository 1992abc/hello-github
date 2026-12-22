# 桌面圣诞老人 · 手势 + 语音互动

对着摄像头比手势，圣诞老人切换立绘并播报台词；点麦克风说话可按关键词回应；唱歌手势播放内置中文圣诞歌。全部画面在本地处理，不上传照片。

## 下载（Release v1.0）

> 因 GitHub 附件名不支持中文，压缩包使用英文文件名；下载后可自行重命名。

| 版本 | 附件 | 适用环境 | 说明 |
|---|---|---|---|
| 免安装 exe 版 | `santa-exe.zip`（解压后双击 `SantaApp.exe`） | Windows 64 位 | 无需安装 Python 或依赖，摄像头手势互动、离线语音与音乐 |
| 网页版 | `santa-web.zip`（解压后双击 `run.bat`） | Windows / macOS / Linux | 需本机 Python 3 起本地服务，浏览器打开，手势识别在浏览器内完成 |

直接下载地址：

- 免安装版：`https://github.com/1992abc/hello-github/releases/download/v1.0/santa-exe.zip`
- 网页版：`https://github.com/1992abc/hello-github/releases/download/v1.0/santa-web.zip`

## 手势一览

- **手掌**：挥手打招呼
- **拳头**：握拳思考
- **剪刀手**：比耶开心
- **伸食指**：指点礼物
- **点赞**：加油鼓劲
- **食指 + 小指**：唱圣诞歌

## 自定义

- 手势、台词、关键词：编辑 `config.json`（exe 版在 `_internal/config.json`，网页版在 `app/config.json`），保存后重启生效。
- 立绘：替换 `assets` 下对应 PNG（透明底、全身、同比例）。
- 歌曲：把新音频转成 WAV，覆盖 `assets/christmas_jingle.wav`。

## 常见问题

- 网页版不要直接双击 `index.html`（模块与 wasm 会被浏览器拦截），请用 `run.bat` 起本地服务后访问 `127.0.0.1`。
- exe 版首次被杀毒软件拦截：属 PyInstaller 打包程序常见误报，添加信任后放行即可。
- 没有语音：检查系统是否安装简体中文语音包；麦克风用于“语音对话”，播报为系统本地语音。
- 画面黑屏：摄像头被其他程序占用，或摄像头编号不对，可在 `config.json` 调整 `camera_index`。

## 版本说明

免安装版已取消冷却与防抖限制：手势一出现即识别，无需等待间隔；同时保留“手离开画面即停止播报”“唱歌手势只放歌曲、不叠语音旁白”。

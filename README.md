# Python 桌面小工具合集（六合一工具中心）

用 Tkinter 写的一套 Windows 桌面小工具：**一个启动器 + 6 个独立小工具**，点按钮就弹出对应的窗口，全部是纯标准库 GUI（只有截图和倒计时用了两个第三方库）。

## 直接下载使用

到 [Releases](../../releases) 下载 `liuheyi-tools-v1.0.0.exe`（约 10 MB，PyInstaller 打包的单文件程序），双击即可运行，**不需要装 Python**。

> 文件名用了拼音是因为 GitHub 不支持中文的 Release 资产名，功能与原 `六合一工具集成.exe` 完全一致，重不重命名都能跑。
> exe 不进版本库，只作为 Release 附件提供——避免每次 clone 都拖一个 10 MB 的二进制。

## 从源码运行

```bash
pip install -r requirements.txt
python 六合一工具集成.py
```

⚠️ 所有 `.py` 必须放在**同一个目录**下。启动器是按文件名去同级目录找脚本的，改名或挪位置都会弹「未找到 xxx 文件」。

## 六个工具

| 按钮 | 脚本 | 功能 |
| --- | --- | --- |
| 多功能计算器 | `高颜值桌面计算器.py` | 390×600 的计算器界面，基于 `math` 支持科学计算 |
| 全屏选区截图 | `简易截图工具.py` | 拖拽选区截图，按时间戳命名保存 |
| 置顶桌面便签 | `便签文件.py` | 窗口置顶，后台自动保存，退出保存，可设为开机自启 |
| 倒计时小工具 | `倒计时小工具.py` | 线程计时 + `pygame` 播放提示音 |
| 学习作息计时器 | `学习作息计时器.py` | 学习/休息交替计时，番茄钟思路 |
| 悬浮时钟 | `桌面悬浮时钟.py` | 260×90 的置顶小窗，实时显示时间 |

## 两个实现要点

**1. 启动工具不弹黑框**

直接 `subprocess.Popen("python xxx.py")` 会闪一个命令行窗口。启动器里改成用 `pythonw` 并通过 `STARTUPINFO` 隐藏窗口：

```python
startupinfo = subprocess.STARTUPINFO()
startupinfo.dwFlags |= subprocess.STARTF_USESHOWWINDOW
startupinfo.wShowWindow = subprocess.SW_HIDE
subprocess.Popen(["pythonw", file_name], startupinfo=startupinfo)
```

**2. 便签不会丢内容**

`便签文件.py` 用 `auto_save_loop` 后台线程定时落盘，启动时 `load_auto_text` 读回上次内容，`quit_save` 保证关窗口前再存一次；`set_startup` 负责开机自启。

## legacy/ 历史版本

这里是演进过程，功能不全，仅作留存：

| 文件 | 说明 |
| --- | --- |
| `六合一工具中心.py` | 启动器初版：浅蓝配色、`RIDGE` 边框、调 `python`（会弹黑框）、没有错误提示 |
| `桌面便签备忘录.py` | 便签第一代：只有文本框，关掉就没了 |
| `桌面便签更新.py` | 便签第二代：加了保存到文件、清空 |

现行版本是 `六合一工具集成.py` 和 `便签文件.py`。

## 依赖

| 库 | 用途 |
| --- | --- |
| `pyautogui` + `Pillow` | 截图工具 |
| `pygame` | 倒计时提示音 |

其余全部是 Python 标准库（`tkinter`、`threading`、`math`、`subprocess` 等）。

## 说明

代码仅供学习交流。Windows 专属实现（`STARTUPINFO`、`winreg` 开机自启）在 macOS / Linux 上跑不了。

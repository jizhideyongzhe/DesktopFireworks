# 桌面花火

在 Windows 桌面上放一场烟花。按住 Ctrl，点一下让烟花在鼠标处绽放，拖出一条烟花轨迹，或写下「节日快乐」，让几块屏幕一起亮起来。

**支持 Windows 10 / 11 64 位（x64），免安装，解压即用。** 绝大多数电脑无需额外安装运行环境。

**[下载桌面花火 1.5.1 · Windows x64 ZIP](https://github.com/jizhideyongzhe/DesktopFireworks/releases/download/v1.5.1/Fireworks-Windows-x64.zip)**　·　[全部版本](https://github.com/jizhideyongzhe/DesktopFireworks/releases)

![红金色的「节日快乐」烟花在 Windows 桌面上绽放](holiday.jpg)

## 第一次使用

1. 下载上方 ZIP，解压后双击 **桌面花火.exe**。首次启动会自动燃放，每次启动默认静音。
2. 再次双击程序打开面板。选一个花型，点「试放一发」。想自己控制节奏，就关掉「自动燃放」。
3. 想送一句祝福？在文字框里输入最多 8 个字，按回车。选择「全部屏幕」后，祝福会在各屏同步出现。

**暂停或恢复**　单按主键盘数字 1 左边的键（· / 反引号），或单击托盘里的烟花图标。暂停会清空屏幕上的烟花。

**退出程序**　右键单击托盘图标，选择「退出花火」。关闭面板后烟花仍会继续运行。

## 用鼠标放烟花

在桌面空白处按住 **Ctrl**，看到金色光圈后就可以点放。

| 鼠标动作 | 效果 |
| --- | --- |
| 单击左键 | 放一发当前花型 |
| 按住左键，移动鼠标 | 沿途连续燃放 |
| 右键 | 随机花型 |
| 中键 | 三发错开绽放，横屏左右展开，竖屏上下展开 |

想在其他窗口上方放烟花，快速轻按两次 **Ctrl** 进入沉浸模式，松开后直接点击。此时左、中、右键由花火接管，滚轮仍可使用。按 **Esc** 或再轻按两次 Ctrl 退出，30 秒没有燃放也会自动退出。

![桌面花火面板，可选择花型、大小、间隔、音效和显示屏](panel.jpg)

## 按自己的习惯调整

- 在面板中调整大小、每轮发数和间隔，或设置定时退出。画质有省电、均衡、高清三档。
- 如果需要输入反引号、用 Ctrl 在桌面框选文件，或其他软件也用双击 Ctrl，可在面板下方分别关闭对应快捷操作。
- 鼠标快捷操作使用 Windows 键鼠钩子识别按键和点击，不保存按键内容。程序会在 `%LOCALAPPDATA%\FireworksDesktop` 保存设置、运行资源和浏览器缓存。

## 使用提示

独占全屏应用可能遮挡烟花，可切换到窗口模式查看。

<details>
<summary>打不开程序，提示缺少运行组件？</summary>

按提示补装缺少的组件即可。若提示缺少 WebView2，请从微软下载 [WebView2 Evergreen 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)。若提示缺少 .NET Framework，请安装 [.NET Framework 4.8 运行时](https://dotnet.microsoft.com/zh-cn/download/dotnet-framework/net48)。安装后重新打开桌面花火。

</details>

本仓库提供 Windows 桌面版成品及使用说明。程序未做代码签名，请核对下载来源。ZIP 内含「桌面花火.exe」和「使用说明.txt」。

<details>
<summary>1.5.1 下载包 SHA-256</summary>

```text
C9F60A3845633DC85C78CD7EE66114E0582F88101DE5B10947725429CD668495
```
</details>

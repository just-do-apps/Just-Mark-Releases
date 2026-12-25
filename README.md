# <img src="icon.png" alt="" width="42" align="absmiddle"> Just Mark

直接在 Mac 屏幕上圈出重点。按住 **⌃⌥D** 变成激光笔，拖动就能画，松开继续操作。需要留下箭头或文字时，轻按同一组键打开工具栏。

**[下载 Just Mark 最新版（DMG）](https://github.com/just-do-apps/Just-Mark-Releases/releases/latest/download/JustMark.dmg)** · [版本与校验值](https://github.com/just-do-apps/Just-Mark-Releases/releases/latest) · [功能预览](https://hanzhenfang.github.io/?lang=zh#mark)

macOS 14 及以上 · Apple 芯片和 Intel Mac · 中文界面

![Just Mark 标注工具栏](toolbar.png)

### 安装与试画

打开 `JustMark.dmg`，把 Just Mark 拖入「应用程序」，从那里启动。在菜单栏点击笔尖图标，选择「试画检查」。在左边画个圈，看看「Just Mark · 演示画面」里出现了什么。试画和直接标注无需屏幕录制权限。

0.1.0 使用临时签名，未经 Apple Developer ID 签名或公证，macOS 可能拦截首次启动。请核对下载来源，并将以下命令的输出与[发布页](https://github.com/just-do-apps/Just-Mark-Releases/releases/latest)的 SHA-256 对照。

```sh
shasum -a 256 ~/Downloads/JustMark.dmg
```

### 会议里共享哪个窗口

1. 在 Just Mark 菜单中选择「创建演示窗口」，选中要讲解的窗口。首次使用需要授予屏幕录制权限，按系统提示重新打开应用。
2. 在会议软件中只共享 **Just Mark · 演示画面**。先在准备页试画，点「开始」，再回到原窗口操作。请另一端确认窗口内容在更新、刚画的笔迹能看到、工具栏没有出现在共享画面里。
3. 按 **⌃⌥F** 可暂停演示输出。切换敏感内容前先暂停，结束后记得在会议软件里停止共享。

演示窗口在本机合成所选窗口和标注，Just Mark 的工具栏与未提交的文字不进入这张画面。所选窗口内部的标签页、消息和弹窗仍可能被看到。共享整个桌面时，工具栏、其他窗口和通知都可能被看到。会议软件的实际效果请在会前用另一台设备确认。

### 左手按键，右手画

| 按键 | 操作 |
| --- | --- |
| 按住 ⌃⌥D | 激光指示，拖动临时圈画，松手约 3 秒后淡出 |
| 轻按 ⌃⌥D | 打开或退出持续标注 |
| D、1、W、2、4 | 画笔、矩形、椭圆、箭头、文字，文字按回车提交 |
| F、E、V | 聚光、橡皮、移动与编辑，滚轮调整光圈大小 |
| Z、⇧Z、X | 撤销、重做、删除选中 |
| Esc、⌃⌥X | 退出当前操作、清屏并回到鼠标 |

### 一起用 Just Do

会前用 [Just Todo](https://github.com/just-do-apps/Just-Todo-Releases) 记下要讲的事，用 [Just Shot](https://github.com/just-do-apps/Just-Shot-Releases) 截图或录下操作。讲到关键一步时，用 Just Mark 直接圈出来。

[Just Do](https://github.com/just-do-apps) · 本仓库提供使用说明和安装包。应用源码未公开。请下载 Releases 中的 DMG，GitHub 自动生成的 ZIP 和 TAR.GZ 只包含说明和展示素材。

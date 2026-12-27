# <img src="icon.png" alt="" width="42" align="absmiddle"> Just Mark

开会讲到图表的峰值，按 **S** 框住它，再按 **T** 写出原因。按 **Esc** 就能接着操作网页，标注和工具栏都留在原处。

**[下载 Just Mark 1.0.0（DMG）](https://github.com/just-do-apps/Just-Mark-Releases/releases/latest/download/JustMark.dmg)** · [更新记录与校验值](https://github.com/just-do-apps/Just-Mark-Releases/releases/tag/v1.0.0) · [在线试画](https://hanzhenfang.github.io/?lang=zh#mark)

macOS 14 及以上 · Apple 芯片和 Intel Mac · 中文界面 · 0.77 MB

![Just Mark 的五种标注工具与快捷键](toolbar.png)

### 第一次使用

打开 `JustMark.dmg`，把 Just Mark 拖入「应用程序」，从那里启动。点击菜单栏的笔尖图标，选择「开始标注」，或轻按 **⌃⌥D**。直接在桌面标注无需屏幕录制权限。

1. 试试 **A** 铅笔、**S** 矩形、**D** 荧光笔、**F** 聚光灯和 **T** 文字。再次按 D 可选 8、16、24、36 四档笔宽。按住 ⇧ 拖动可画直线或正方形。
2. 文字按回车提交，⇧ 回车换行。按 **Esc** 收起文字并保留本地草稿，点草稿继续写。编辑已有文字时，演示画面中保留上一次提交的版本。
3. 按 **Esc** 回到鼠标，滚动页面或点击链接。选项展开或正在画线时，Esc 先收起选项或取消当前笔迹。标注停在屏幕原处，切页前可先清屏。
4. 点工具栏中的 **×** 结束本次标注。若还有草稿，应用会请你确认是否丢弃。会议共享可以继续。

### 左手按键，右手画

| 默认按键 | 操作 |
| --- | --- |
| 轻按 ⌃⌥D | 开始标注，在鼠标和上次的工具之间切换 |
| 按住 ⌃⌥D 拖动 | 临时圈画，松手约 3 秒后淡出 |
| X / ⌃⌥X | 标注中单键清屏 / 全局清屏。保留工具和草稿 |
| Z / ⇧Z | 撤销 / 重做。误清也可以撤销 |
| ⌃⌥F | 暂停共享输出，恢复时需要确认 |

在菜单栏选择「设置…」。点按键修改，点「＋」添加第二组按键，点按键旁的「×」移除。可以单独恢复一项，也可以恢复全部默认值。全局快捷键支持 F1–F20，部分键盘需配合 Fn。单字母快捷键只在标注时生效，输入文字时停用。

<details>
<summary>查看快捷键设置</summary>

![Just Mark 全局与标注快捷键设置](shortcuts.png)

</details>

### 会议里共享哪个窗口

| 讲解者看到的桌面 | 共享给参会者的演示窗口 |
| --- | --- |
| ![本机有工具栏和“核对发布记录”草稿](mark-presenter.webp) | ![演示窗口只显示图表、框选、荧光笔和已提交的文字](mark-audience.webp) |

1. 在菜单栏选择「会议共享…」，选中要讲解的原窗口。首次使用需允许屏幕录制，按系统提示重新打开应用。
2. 在飞书等会议软件中只共享 **Just Mark · 演示画面**。回到原窗口操作，请参会者确认内容实时更新、笔迹可见、工具栏不可见。
3. 展示敏感内容前先暂停。菜单栏可恢复共享或停止输出。结束时记得在会议软件里停止共享。

Just Mark 在本机合成所选窗口和标注，工具栏、未提交的文字和窗口外的私聊不进入演示画面。所选窗口内的消息、标签页和自动填充内容仍可能被看到。直接共享原窗口时可能看不到标注。共享整个桌面时，工具栏、私聊和通知都可能被看到。

### 安装包校验

1.0.0 采用本地临时签名，未经 Apple Developer ID 签名或公证，macOS 可能拦截首次启动。请确认下载来源，将以下命令的结果与[发布页](https://github.com/just-do-apps/Just-Mark-Releases/releases/tag/v1.0.0)的 SHA-256 对照。

```sh
shasum -a 256 ~/Downloads/JustMark.dmg
```

### 一起用 Just Do

会前用 [Just Todo](https://github.com/just-do-apps/Just-Todo-Releases) 记下要讲的事，用 [Just Shot](https://github.com/just-do-apps/Just-Shot-Releases) 截图或录下操作。讲到关键一步时，用 Just Mark 直接圈出来。

[Just Do](https://github.com/just-do-apps) · 本仓库提供使用说明和安装包。应用源码未公开。请下载 Releases 中的 DMG，GitHub 自动生成的 ZIP 和 TAR.GZ 只包含说明和展示素材。

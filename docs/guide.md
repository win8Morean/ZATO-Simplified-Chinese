# 安装、升级与常见问题

[返回项目首页](../README.md)　·　[下载 v1.0.0](https://github.com/win8Morean/ZATO-Simplified-Chinese/releases/tag/v1.0.0)　·　[升级与卸载](#upgrade)　·　[存档与兼容性](#saves)

## 首次安装

1. 准备好 [Steam 英文原版](https://store.steampowered.com/app/4122860/)。退出游戏，备份已有存档。
2. 在发布页的 **Assets** 下下载 `ZATO-Simplified-Chinese-v1.0.0.zip`。如果解压后只有 README、截图和文档，请回到发布页选择带版本号的补丁 ZIP。
3. 在 Steam 库中右键游戏 → **管理 → 浏览本地文件**。打开的目录里应同时看到 `ZATO.exe` 和 `game`。
4. 把压缩包内的 `game` 拖到这个目录，允许合并同名文件夹。保留原有游戏文件。
5. 照常启动游戏。首次安装默认使用简体中文。若先前选过英文，在 **SETTINGS → LANGUAGE** 中选择「简体中文」。

安装完成后，目录结构应如下。这里只列出与定位补丁有关的文件。

```text
游戏根目录/
├── ZATO.exe
└── game/
    └── tl/
        └── zato_schinese/
            ├── SourceHanSerifSC-Regular.otf
            ├── zato_p5_glossary_data.json
            ├── zz_zato_language.rpy
            ├── zz_zato_p5_glossary.rpy
            └── zz_zato_story.rpy
```

如果看到 `game/game/tl/`，说明多套了一层目录。把内层 `game` 里的 `tl` 合并到外层 `game` 下即可。字体随包加载，无需装进系统。

<a id="upgrade"></a>

## 从旧版升级或卸载

开始前请退出游戏并备份存档。下列步骤适用于使用相同目录的本项目旧版。

- **升级**　移走整个 `game/tl/zato_schinese/`，包括其中的旧 `.rpyc` 缓存，再按首次安装步骤放入新版。
- **卸载**　将 `game/tl/zato_schinese/` 移到游戏目录之外，再启动游戏。保留 `game`、`tl`、其他语言包和所有 `.rpa` 文件。
- **只想看英文**　在设置中切换 English 即可。需要中文时可以随时切回。

<a id="saves"></a>

## 存档与兼容性

Windows 测试使用 Steam 英文原版随附的 Ren’Py 8.0.3，在隔离副本上完成。

| 场景 | 测试结果 |
| :--- | :--- |
| 原版英文存档 | 可读入。安装前已有的英文历史记录保留原文。 |
| 早期测试版升级 | 序章样本的对话历史和已解锁图鉴均保留。 |
| 卸载后读取中文存档 | 序章、第二章第五天各一份普通对白存档均能读回并以英文继续。 |
| 显示与操作 | 1280×720 测试了键鼠交互、自动播放、快进及存读档。1600×900 和 1920×1080 检查了菜单、设置、图鉴与诗歌排版。 |

特殊演出、终章存档和未来游戏版本可能有差异。读档异常时，请先保留原存档，恢复存档时使用的补丁版本，再尝试较早的存档槽。macOS、Linux 和实体手柄尚未实测。

## 常见问题

**找不到语言选项怎么办？**

请核对上面的目录结构，尤其是 `zz_zato_language.rpy` 的位置。确认启动的是刚才安装补丁的那份游戏，并检查是否混装了其他汉化版本。

**读档后图鉴条目为什么减少了？**

图鉴跟随当前存档。换回较早的存档时，之后才会出现的内容会隐藏。英文模式下推进剧情不会解锁新的中文词条。

**怎样关掉注释？**

按 C 或 Esc 可关闭注释卡。要隐藏之后的提示，在「设置 → 术语注记」关闭提示即可，图鉴仍可从这里打开。

**存档界面的 NO SIGNAL 和 SAVE 为什么仍是英文？**

这些文字嵌在原作图片中，本版保留了原图。

**怎样检查 ZIP 是否完整？**

在下载目录打开 PowerShell，运行下面的命令。将输出的哈希与同一发布页 `SHA256SUMS.txt` 第一行核对，字母大小写不影响结果。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\ZATO-Simplified-Chinese-v1.0.0.zip
```

仍有问题时，欢迎[提交反馈](https://github.com/win8Morean/ZATO-Simplified-Chinese/issues/new/choose)。附上章节、补丁版本和相关截图会更容易定位。

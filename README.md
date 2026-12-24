# Glyphica 音乐包制作器

把本地音乐做成 **[Glyphica（指尖疾速）](https://store.steampowered.com/)** 的自定义 BGM 模组包。

纯图形界面，双击即用：不用装 Python、不用命令行、不用碰资源包格式。

## 下载

到 **[Releases](../../releases)** 下载 `Glyphica音乐包制作器_v4.zip`，解压即可使用。

包内包含：

| 文件 | 作用 |
| --- | --- |
| `Glyphica音乐包制作器.exe` | 主程序，选歌、配场景、生成音乐包 |
| `Glyphica模组上传器.exe` | 把做好的包传到 GitHub Releases 分享 |
| `使用说明.txt` | 完整图文步骤（先看这个） |
| `源码\*.cs` | 两个程序的完整单文件源码 |

## 它做什么

选几首喜欢的歌，程序会按游戏里的不同状态生成对应的一套音乐：

| 场景 | 处理 |
| --- | --- |
| 主菜单 | 慢速 + 削低频 + 混响 |
| 实战 | 原速基准 |
| 冻结 | 更慢 + 空间混响 |
| 双倍速 | 提速 + 收紧低频 |
| Boss 战 | 压高低两端，压迫感 |
| 升级 / 结算 | 提亮 + 轻快 |

每个场景可以：

- 独立选曲（不同场景用不同的歌）
- 独立截取片段（波形上拖两条滑块，精确到 0.1 秒，可试听原段与变奏）
- 独立调处理强度和变奏幅度

一套包统一到 −14 LUFS 响度，变速控制在 ±6% 以内 —— 这样游戏自带的 1 秒场景交叉淡化不会听出突兀。

## 运行要求

- Windows 10 / 11（.NET Framework 4.8 系统自带）
- **ffmpeg**：变奏、截片段、响度统一都靠它。
  到 https://www.gyan.dev/ffmpeg/builds/ 下载 essentials build，把 `ffmpeg` 文件夹放到
  `%LOCALAPPDATA%\GlyphicaMusicPack\ffmpeg`

没有 ffmpeg 时程序照常启动，只是变奏功能不可用。

## 生成的包放哪

直接写入游戏的模组目录：

```
%APPDATA%\neoSphere\Sphere Saves\aliasblack.glyphica\mods\
```

进游戏 → 本地模组 → 启用 → 重启游戏 → 设置里选音频主题。

## 实现说明

- 模组结构基于游戏 `scripts/core/modAudio.js` 和 `bgm.js` 的实际规则：`metadata.json` + `content/*.audio` + `content/music/` 下的音频文件。
- 游戏侧没有脚本或插件能力，所以这里是「预生成静态音频」，不是运行时处理。
- 变奏是真实的音频处理：变速（atempo）+ 分频增益 + 混响（aecho）。所谓「减弱鼓点」是削低频 + 压瞬态，没有做音源分离。
- 片段在生成时用 ffmpeg 截断并对接缝做交叉淡化；游戏没有 loop 点能力，所以只能靠提前截好。

## 编译

需要 Windows 自带的 csc（.NET Framework 4 编译器），无需安装 Visual Studio：

```bat
csc /target:winexe /platform:anycpu /optimize+ /codepage:65001 ^
    /out:Glyphica音乐包制作器.exe ^
    /r:System.dll /r:System.Core.dll /r:System.Drawing.dll /r:System.Windows.Forms.dll ^
    Glyphica音乐包GUI.cs
```

上传器额外引用：`System.Security.dll`、`System.IO.Compression.dll`、`System.IO.Compression.FileSystem.dll`（后两个在 `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\` 下）。

## 闲聊

- 用的音乐版权归原作者。自己玩游戏没问题，别拿去卖。
- 模组是纯静态音频文件，不修改游戏本体、不注入进程。

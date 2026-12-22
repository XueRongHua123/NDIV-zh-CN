# Never Die in Vain ·《誓不徒死》简体中文汉化

**[下载最新版语言包](https://github.com/XueRongHua123/NDIV-zh-CN/releases/latest)** · [历史版本](https://github.com/XueRongHua123/NDIV-zh-CN/releases) · [反馈翻译问题](https://github.com/XueRongHua123/NDIV-zh-CN/issues)

当前版本 **v0.29.3**，适配游戏 **0.7.10**（`0.7.10-alpha build 32de0df+`）。使用游戏官方支持的 PO 语言包，翻译界面、字幕、基地电脑档案、勋章与礼服展示及 0.7.10 新增内容。语音不变，无需安装器或额外字体。

本版本全面精校了 0.7.10 新增文案中的中英混排与逐词误译，完整恢复了先前在 0.7.10 适配中遗漏的 577 条历史运行时补译（退出确认“是 / 否”、试玩模式巢穴海滩标题、机库双持状态、固定小队人数、教学与简报分行、勋章对白及礼服战绩等），修复了 2 条因格式串判定而被引擎拒载的提示（实机 0 拒载），并随包附带加群反馈提示文件 `欢迎加群讨论和反应问题516224668.txt`。

## 安装与更新

1. 退出游戏。在[发布页](https://github.com/XueRongHua123/NDIV-zh-CN/releases/latest)的 **Assets** 中下载以 `NDIV_CN_` 开头的 ZIP，解压后找到 `zh_CN.po`。
2. 打开 `NDIV.exe` 所在目录，把 `zh_CN.po` 放入 `user-dropbox` 文件夹。更新时替换旧文件即可，自己改过译文的玩家请先备份。
3. 启动游戏，进入 **SETTINGS → GAMEPLAY → LANGUAGE**，选择中文（`zh_CN`）。

```text
游戏目录/
├── NDIV.exe
└── user-dropbox/
    └── zh_CN.po
```

要恢复英文，在语言设置里切回 **English**。退出游戏后可移走 `zh_CN.po`。

## 汉化范围

包含 14,752 条官方模板词条与 577 条已核对的运行时补译。主菜单、试玩模式、自定义任务入口、设置、机库配装及勋章三处（授勋卡片、授勋对白、礼服详情）均已通过 0.7.10 隔离实机复核；其余动态场景（如自定义任务编辑器子页、轨道空降 HUD、研究树、PvP 等）欢迎游玩后反馈。

个人呼号优先保留英文，剧情代号、队名和固定战术呼号使用中文。`LASER-CLASS` 使用“光线级”，`HEAVY LASER` 使用“重光线级”，`DESTROYER-CLASS` 使用“突击级”，`GRAPPLER-CLASS` 使用“要击级”。

反馈时请附上游戏版本、语言包版本、出现位置和截图，方便定位文本。

## 许可

本项目的原创简体中文译文和文档采用 [MITNC-1.0（MIT + NO CLAUDE）](LICENSE)，授权以汉化作者享有的权利为限。游戏本体、官方模板、`zh_CN.po` 中的英文原文（`msgid`）、第三方素材、商标及 Muv-Luv 相关权利均归各自权利人所有，不在授权范围内。

转发或改编这些译文和文档时，请附上 `LICENSE`，保留署名并遵守第 2 条对 Anthropic 等主体的限制。

## English

Version **v0.29.3** for **Never Die in Vain 0.7.10** (`0.7.10-alpha build 32de0df+`).

This release thoroughly polishes the 0.7.10 additions (fixing mixed-language and literal word-by-word translations), restores all 577 verified supplemental display lines that were missed during the initial 0.7.10 migration (including exit confirmation `NO`, Hive Beach playtest titles, hangar two-handed indicators, fixed wing counters, briefing line splits, award citations and uniform details), fixes 2 strings that were previously rejected by the runtime format check (0 texts kept in English on load), and includes the community feedback group notice file `欢迎加群讨论和反应问题516224668.txt`.

The PO contains 14,752 official template entries and 577 supplemental display lines. Main menu, playtest menu, custom missions entry, settings, hangar loadout, and all three awards views (ceremony card, ceremony citation, uniform close-up) have been verified in isolated 0.7.10 runs.

Personal callsigns stay in English where appropriate. Fixed formation callsigns and story identifiers use Chinese. `LASER-CLASS` is translated as “光线级”, `HEAVY LASER` as “重光线级”, `DESTROYER-CLASS` as “突击级” and `GRAPPLER-CLASS` as “要击级”.

Download the **NDIV_CN** ZIP from the [latest release](https://github.com/XueRongHua123/NDIV-zh-CN/releases/latest), extract `zh_CN.po` into `user-dropbox` next to `NDIV.exe`, then select Chinese in **Settings → Gameplay → Language**. Voice audio is unchanged.

### License

[MITNC-1.0 (MIT + NO CLAUDE)](LICENSE) applies only to the original Simplified Chinese translations and documentation that the translator has the right to license. The game, official templates, English source strings (`msgid` in `zh_CN.po`), third-party assets, trademarks and all Muv-Luv rights remain with their respective owners and are outside this license.

## 署名

汉化：百度贴吧 Muv 吧 八 E 永琳 · Bilibili 小圆家的馒头卡

免费非官方汉化，与 Muv-Luv 版权方无关。请勿付费购买。

# Never Die in Vain ·《誓不徒死》简体中文汉化

**[下载最新版语言包](https://github.com/XueRongHua123/NDIV-zh-CN/releases/latest)** · [历史版本](https://github.com/XueRongHua123/NDIV-zh-CN/releases) · [反馈翻译问题](https://github.com/XueRongHua123/NDIV-zh-CN/issues)

当前版本 **v0.30.1**，适配游戏 **0.7.11**（`0.7.11-alpha build f83df4f+`；0.7.10 玩家请使用 [v0.29.4](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.29.4)）。使用游戏官方支持的 PO 语言包，翻译界面、字幕、自定义任务编辑器、机载系统设置与帮助、基地电脑档案、军需小卖部、勋章与礼服展示及 0.7.11 新增内容。语音不变，无需安装器或额外字体。

本版本完整适配 0.7.11 新增的 631 条官方词条（累计 15,321 条官方词条），并包含 626 条已核对的运行时补译（含自定义任务示例标题与摘要、规则页“开局”分组、测试页提示与观战说明、未保存改动标题、礼服晋升经验、补给箱打开提示、逃生舱设置悬停说明，以及退出确认“是 / 否”、设置开关与悬停说明、军需小卖部标签与手枪介绍、试玩模式巢穴海滩、机库双持状态、固定小队人数、勋章对白及礼服战绩等），实机加载 0 拒载，并随包附带加群反馈提示文件 `欢迎加群讨论和反应问题516224668.txt`。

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

包含 15,321 条官方模板词条与 626 条已核对的运行时补译。主菜单、试玩模式、自定义任务示例与编辑器主要界面、设置与玩法页（含逃生舱悬停说明）及勋章三处（授勋卡片、授勋对白、礼服详情含晋升经验）均已通过 0.7.11 隔离实机复核；自定义任务编辑器底部时间轴及地图画布少量战术标注由游戏脚本直接绘制，不经过官方翻译层，仍显示英文。机载系统（Tactical OS）终端命令请按原样输入英文（如 `HELP`）。

个人呼号优先保留英文，剧情代号、队名和固定战术呼号使用中文，无线电航点字母按地图显示为 A 至 Z。`LASER-CLASS` 使用“光线级”，`HEAVY LASER` 使用“重光线级”，`DESTROYER-CLASS` 使用“突击级”，`GRAPPLER-CLASS` 使用“要击级”。

反馈时请附上游戏版本、语言包版本、出现位置和截图，方便定位文本。

## 许可

本项目的原创简体中文译文和文档采用 [MITNC-1.0（MIT + NO CLAUDE）](LICENSE)，授权以汉化作者享有的权利为限。游戏本体、官方模板、`zh_CN.po` 中的英文原文（`msgid`）、第三方素材、商标及 Muv-Luv 相关权利均归各自权利人所有，不在授权范围内。

转发或改编这些译文和文档时，请附上 `LICENSE`，保留署名并遵守第 2 条对 Anthropic 等主体的限制。

## English

Version **v0.30.1** for **Never Die in Vain 0.7.11** (`0.7.11-alpha build f83df4f+`). Players on 0.7.10 should continue using [v0.29.4](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.29.4).

This release adapts all 631 new official strings in 0.7.11 (15,321 official entries total) and includes 626 verified supplemental display lines (covering 0.7.11 custom mission example titles/summaries, mission builder headers & watch hint, dress uniform rank progress, resupply prompts, pod sidearm hover hint, plus all historical fixes such as exit confirmation `NO`, settings switch `ON`, gameplay/appearance settings descriptions, TSF-NET Commissary tabs & sidearms, Hive Beach playtest titles, hangar two-handed indicators, fixed wing counters, briefing line splits, award citations and uniform details), with 0 texts kept in English on load, and includes `欢迎加群讨论和反应问题516224668.txt`.

Main menu, playtest menu, custom missions & builder tabs, settings & gameplay options (including pod hover hint), and all three awards views (ceremony card, ceremony citation, uniform close-up with rank progress) have been verified on 0.7.11. Known upstream limitation: the mission builder bottom timeline (`builder_strip.gd`) and select map canvas overlays are drawn directly via `draw_string()` bypassing the translation layer and remain in English. Tactical OS terminal commands (such as `HELP`) must be entered in English.

Personal callsigns stay in English where appropriate, while fixed formation callsigns and story identifiers use Chinese and radio grid letters display as A–Z. `LASER-CLASS` is translated as “光线级”, `HEAVY LASER` as “重光线级”, `DESTROYER-CLASS` as “突击级” and `GRAPPLER-CLASS` as “要击级”.

Download the **NDIV_CN** ZIP from the [latest release](https://github.com/XueRongHua123/NDIV-zh-CN/releases/latest), extract `zh_CN.po` into `user-dropbox` next to `NDIV.exe`, then select Chinese in **Settings → Gameplay → Language**. Voice audio is unchanged.

### License

[MITNC-1.0 (MIT + NO CLAUDE)](LICENSE) applies only to the original Simplified Chinese translations and documentation that the translator has the right to license. The game, official templates, English source strings (`msgid` in `zh_CN.po`), third-party assets, trademarks and all Muv-Luv rights remain with their respective owners and are outside this license.

## 署名

汉化：百度贴吧 Muv 吧 八 E 永琳 · Bilibili 小圆家的馒头卡

免费非官方汉化，与 Muv-Luv 版权方无关。请勿付费购买。

# Never Die in Vain ·《誓不徒死》简体中文汉化

**[下载最新正式版](https://github.com/XueRongHua123/NDIV-zh-CN/releases/latest)** · **[0.7.12 测试版下载](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.31.1)** · [历史版本](https://github.com/XueRongHua123/NDIV-zh-CN/releases) · [反馈翻译问题](https://github.com/XueRongHua123/NDIV-zh-CN/issues)

本项目使用游戏官方支持的 PO 语言包，语音不变，无需安装器或额外字体。请按游戏版本选择下载，压缩包内附 `欢迎加群讨论和反应问题516224668.txt`。

| 游戏版本 / Game | 汉化包 / Language pack |
| --- | --- |
| 0.7.12-alpha · e88dd6f+ | [v0.31.1 预发布 / Pre-release](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.31.1) |
| 0.7.11 · f83df4f+ | [v0.30.1 正式版 / Stable](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.30.1) |
| 0.7.10 | [v0.29.4 历史版 / Previous](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.29.4) |

## v0.31.1 预发布

仅适用于 **0.7.12-alpha 测试版**（`e88dd6f+`）。仍在玩 0.7.11 的玩家请使用 [v0.30.1 正式版](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.30.1)。

- 新增“黑髓”作战简报、巢穴内僚机通话和上位存在战斗提示。“黑髓”仍是游戏中的测试原型。
- 补全任务编辑器的多目标、事件、车队、自定义无线电和人数调整说明，修正“执行动作”和补给空投摘要。
- 更新联机观战、模组匹配、自动画质、僚机涂装、卫士通信画面、VR 操作和照明灯提示。涂装笔刷的“单面”与人物的“面部”已分开翻译。

覆盖 16,308 条官方词条（其中 1,084 条新增或改写），另有 631 条运行时补译。已在隔离环境复核任务编辑器、机库、授勋卡片、授勋对白和礼服详情，加载时未发现译文被拒。VR 头显、真实多人联机及“黑髓”深层对白尚未完整实测。地图、时间轴、性能图、部分战术编号和事件时间前缀（如 `At 5:00`）仍可能显示英文。

## 安装与更新

1. 退出游戏。打开上表对应的发布页，从 **Assets** 下载以 `NDIV_CN_` 开头的 ZIP，解压后找到 `zh_CN.po`。
2. 打开 `NDIV.exe` 所在目录，把 `zh_CN.po` 放入 `user-dropbox` 文件夹。更新时替换旧文件即可，自己改过译文的玩家请先备份。
3. 启动游戏，进入 **SETTINGS → GAMEPLAY → LANGUAGE**，选择中文（`zh_CN`）。

```text
游戏目录/
├── NDIV.exe
└── user-dropbox/
    └── zh_CN.po
```

要恢复英文，在语言设置里切回 **English**。退出游戏后可移走 `zh_CN.po`。

## 术语与反馈

机载系统（Tactical OS）终端命令请按原样输入英文（如 `HELP`）。

个人呼号优先保留英文，剧情代号、队名和固定战术呼号使用中文，无线电航点字母按地图显示为 A 至 Z。`LASER-CLASS` 使用“光线级”，`HEAVY LASER` 使用“重光线级”，`DESTROYER-CLASS` 使用“突击级”，`GRAPPLER-CLASS` 使用“要击级”。

反馈时请附上游戏版本、语言包版本、出现位置和截图，方便定位文本。

## 许可

本项目的原创简体中文译文和文档采用 [MITNC-1.0（MIT + NO CLAUDE）](LICENSE)，授权以汉化作者享有的权利为限。游戏本体、官方模板、`zh_CN.po` 中的英文原文（`msgid`）、第三方素材、商标及 Muv-Luv 相关权利均归各自权利人所有，不在授权范围内。

转发或改编这些译文和文档时，请附上 `LICENSE`，保留署名并遵守第 2 条对 Anthropic 等主体的限制。

## English

Use the table above to match your game build. [Latest stable](https://github.com/XueRongHua123/NDIV-zh-CN/releases/latest) is for 0.7.11. [Download v0.31.1 pre-release](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.31.1) for the 0.7.12 test branch.

Exit the game and download the matching language pack ZIP under **Assets**. Extract `zh_CN.po` into `user-dropbox` next to `NDIV.exe`, then select Chinese (`zh_CN`) in **Settings → Gameplay → Language**. Voice audio is unchanged.

### v0.31.1 pre-release

For **0.7.12-alpha test build** `e88dd6f+` only. For 0.7.11, use [stable v0.30.1](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.30.1).

- Added the Black Marrow briefing, wingmate radio chatter inside the Hive and combat prompts for the Superior. Black Marrow is still a prototype.
- Translated mission builder options for multiple objectives, events, convoys, custom radio lines and player count scaling. Fixed the action heading and supply drop summary.
- Updated spectator instructions, mod matching, automatic graphics settings, wingmate liveries, pilot comms, VR controls and flashlight hints. The paint brush and character editor now use distinct translations for `FACE`.

The pack covers 16,308 official entries (1,084 new or revised) plus 631 supplemental translations. In isolated game tests we checked the mission builder, hangar, award card, ceremony dialogue and dress uniform details. No translations were rejected on load. VR hardware, live multiplayer and later Black Marrow dialogue have yet to be fully tested. Some map labels, timeline and performance chart text, tactical IDs and event time prefixes such as `At 5:00` may still appear in English.

Enter Tactical OS commands such as `HELP` in English. Personal callsigns stay in English where appropriate, while fixed formation callsigns and story identifiers use Chinese and radio grid letters display as A–Z. `LASER-CLASS` is translated as “光线级”, `HEAVY LASER` as “重光线级”, `DESTROYER-CLASS` as “突击级” and `GRAPPLER-CLASS` as “要击级”.

### License

[MITNC-1.0 (MIT + NO CLAUDE)](LICENSE) applies only to the original Simplified Chinese translations and documentation that the translator has the right to license. The game, official templates, English source strings (`msgid` in `zh_CN.po`), third-party assets, trademarks and all Muv-Luv rights remain with their respective owners and are outside this license.

## 署名

汉化：百度贴吧 Muv 吧 八 E 永琳 · Bilibili 小圆家的馒头卡

免费非官方汉化，与 Muv-Luv 版权方无关。请勿付费购买。

# Never Die in Vain ·《誓不徒死》简体中文汉化

**[下载最新汉化包（适配 0.7.12 测试版）](https://github.com/XueRongHua123/NDIV-zh-CN/releases/latest)** · [历史版本](https://github.com/XueRongHua123/NDIV-zh-CN/releases) · [反馈翻译问题](https://github.com/XueRongHua123/NDIV-zh-CN/issues)

本项目使用游戏官方支持的 PO 语言包，语音不变，无需安装器或额外字体。请按游戏版本选择下载。

**0.7.12 测试版推荐下载 [v0.31.2 声明整理版](https://github.com/XueRongHua123/NDIV-zh-CN/releases/download/v0.31.2/NDIV_CN_v0.31.2_0.7.12_notice.zip)**。译文与原包一致，已安装者无需重装。安装说明和反馈群号见 `00_安装说明.txt`，另附脚本改造补丁声明。安装汉化只需复制 `zh_CN.po`，无需运行脚本或改写 `NDIV.pck`。

| 游戏版本 / Game | 汉化包 / Language pack |
| --- | --- |
| 0.7.12-alpha · e88dd6f+ | [v0.31.2 最新版 / Latest](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.31.2) |
| 0.7.11 · f83df4f+ | [v0.30.1 历史版 / Previous](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.30.1) |
| 0.7.10 | [v0.29.4 历史版 / Previous](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.29.4) |

## v0.31.2 适配 0.7.12 测试版

仅适用于 **0.7.12-alpha 测试版**（`e88dd6f+`）。仍在玩 0.7.11 的玩家请使用 [v0.30.1](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.30.1)。

- **修正同名词跨界面串台**：任务编辑器我方坦克（1 至 12 辆）与步战车改按车辆计数并补齐单位概览；同步新增座舱突破整行补译，确保机体倒地时胸部装甲、舱门与逃生舱的 BETA 计数仍显示“只战车级 / 只兵士级”，与编辑器友军互不干扰。
- **修正人类肖像与舰艇通报**：无线电男兵肖像与体型图共用“兵士”，友军单位与敌方波次共用“战车”，专用 `-class` 仍保留种级全称；护航舰中弹起火、下沉及重光线级锁定蓄能的整句通报显示“驱逐舰”，机载火控与目标识别保留“突击级”。另修正开场无线电中的斗士级误译。
- 完整包含 `v0.31.1` 的 0.7.12 适配内容（“黑髓”作战简报与巢穴僚机通话、任务编辑器多目标/事件/车队/自定义无线电、联机观战、模组匹配、僚机涂装、VR 操作与照明灯提示等）。

覆盖 **16,308 条官方词条**与 **687 条运行时补译**。已在隔离环境无标记复核任务编辑器、座舱突破、舰队通报、资料室体型图、目标识别、机库/机载系统及授勋三处（授勋卡片、授勋对白、礼服详情），加载时 0 拒载。VR 头显、真实多人联机及“黑髓”深层对白尚未完整实测；地图画布标注、底部时间轴、性能图、部分战术编号和事件时间前缀（如 `At 5:00`）由脚本直接绘制，仍可能显示英文。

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

**Recommended for the 0.7.12 test build · [v0.31.2 with notices](https://github.com/XueRongHua123/NDIV-zh-CN/releases/download/v0.31.2/NDIV_CN_v0.31.2_0.7.12_notice.zip)**. The translation is unchanged. Existing users do not need to reinstall. This ZIP includes a Chinese installation guide and a statement on third-party script patches. Copy only `zh_CN.po`. No scripts or changes to `NDIV.pck` are required.

[Download the latest language pack](https://github.com/XueRongHua123/NDIV-zh-CN/releases/latest) for the 0.7.12 test branch. For older builds, use the table above.

Exit the game and download the matching language pack ZIP under **Assets**. Extract `zh_CN.po` into `user-dropbox` next to `NDIV.exe`, then select Chinese (`zh_CN`) in **Settings → Gameplay → Language**. Voice audio is unchanged.

### v0.31.2 for the 0.7.12 test branch

For **0.7.12-alpha test build** `e88dd6f+` only. For 0.7.11, use [v0.30.1](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.30.1).

- **Fixed shared-label collisions**: Friendly tank groups (1–12) and IFVs in the mission builder now display vehicle counts and overview totals cleanly, paired with 36 full-line breached-cockpit/hatch/pod patterns so downed HUD bars remain on BETA class labels (`只战车级` / `只兵士级`) without cross-talk.
- **Fixed human portraits & fleet alerts**: Shared short labels `SOLDIER` (`兵士`) and `TANKS` (`战车`) resolve human male soldier portraits and wave/unit sharing while keeping explicit `-class` names intact. Destroyer fleet alerts (`burning`, `going down`, `heavy laser charging`) now display naval `驱逐舰` while TSF OS fire control and BETA target ID remain `突击级`. Also fixes an intro radio Warrior-class mistranslation.
- Includes all `v0.31.1` additions for 0.7.12 (Black Marrow briefing/chatter, multi-objective/event/custom-radio mission builder, spectator/mod-matching, wingmate liveries, VR controls and flashlight hints).

The pack covers **16,308** official entries plus **687** verified supplemental translations (0 texts kept in English on load). Isolated unmarked tests verified the mission builder, breached cockpit, fleet alerts, lore chart, target ID, hangar/TSF OS, award card, ceremony dialogue and dress uniform details. VR hardware, live multiplayer and later Black Marrow dialogue have yet to be fully tested. Some script-drawn map labels, timeline and performance chart text, tactical IDs and event time prefixes such as `At 5:00` may still appear in English.

Enter Tactical OS commands such as `HELP` in English. Personal callsigns stay in English where appropriate, while fixed formation callsigns and story identifiers use Chinese and radio grid letters display as A–Z. `LASER-CLASS` is translated as “光线级”, `HEAVY LASER` as “重光线级”, `DESTROYER-CLASS` as “突击级” and `GRAPPLER-CLASS` as “要击级”.

### License

[MITNC-1.0 (MIT + NO CLAUDE)](LICENSE) applies only to the original Simplified Chinese translations and documentation that the translator has the right to license. The game, official templates, English source strings (`msgid` in `zh_CN.po`), third-party assets, trademarks and all Muv-Luv rights remain with their respective owners and are outside this license.

## 署名

汉化：百度贴吧 Muv 吧 八 E 永琳 · Bilibili 小圆家的馒头卡

免费非官方汉化，与 Muv-Luv 版权方无关。请勿付费购买。

# Never Die in Vain ·《誓不徒死》简体中文汉化

**[下载最新汉化包（适配 0.8.0）](https://github.com/XueRongHua123/NDIV-zh-CN/releases/latest)** · [历史版本](https://github.com/XueRongHua123/NDIV-zh-CN/releases) · [反馈翻译问题](https://github.com/XueRongHua123/NDIV-zh-CN/issues)

本项目使用游戏官方支持的 PO 语言包，语音不变，无需安装器或额外字体。安装汉化只需复制 `zh_CN.po`，无需运行脚本或改写 `NDIV.pck` / `NDIV_patch.pck`。请按游戏版本选择下载。

| 游戏版本 / Game | 汉化包 / Language pack |
| --- | --- |
| 0.8.0-alpha · 36f8df1+ | [v0.32.0 最新版 / Latest](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.32.0) |
| 0.7.12-alpha · e88dd6f+ | [v0.31.2 历史版 / Previous](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.31.2) |
| 0.7.11 · f83df4f+ | [v0.30.1 历史版 / Previous](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.30.1) |
| 0.7.10 | [v0.29.4 历史版 / Previous](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.29.4) |

## v0.32.0 适配 0.8.0

适用于 **0.8.0-alpha**（`36f8df1+`）。仍在玩 0.7.12 测试版的玩家请使用 [v0.31.2](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.31.2)。

- **接入官方 `msgctxt "beta"` 上下文拆分**：护航舰 `DESTROYER` 独立译为“驱逐舰”，机载火控与种级继续使用“突击级”；友军车辆 `TANK` / `TANKS` / `%d TANK` 与座舱 BETA 战车级、人类士兵 `SOLDIER` 与兵士级彻底解耦，并补齐步战车、自行火炮、榴弹炮、火箭炮、卡车与吉普车复数词条；不再与键位卡共用的 `CLASS` 修订为“等级”。原 0.7.12 针对同名词冲突的 53 条临时补译正式退役，25 条旧补译由官方模板收录。
- **完整汉化 0.8.0 新增内容与内置 Xinba 科技树（4.1.7）**：翻译 1,189 条新增文本，涵盖 F8 战术机研究树、机体、武器、挂架导弹、战术指令、光照与研究指南，87 条指挥所通用无线电台词、10 条 AI 卫士台词、任务键（`MISSION KEY 1–4`）、模组设置、更新提示、译文检查、旋斩视角与潮见防潮堤新结局文案。
- **细节精校与新呼号**：优化弹射离舱徒步状态 `ON FOOT  生身` → “徒步状态  无装甲”；新增个人呼号 `XINBA` 与 `TUNG-TUNG` 保留英文规则。

覆盖 **17,486 条官方词条**与 **611 条运行时补译**（加载时 0 拒载）。已在隔离环境实测主菜单、设置（含模组设置）、自定义任务、机库配装与性能雷达图、高阶机动同屏字幕/数据链、清剿作战战斗 HUD 及授勋三处（授勋卡片、授勋对白、礼服详情）。F8 研发树实屏、VR 头显、真实多人联机、好感度与“黑髓”深层对白尚未完整实测；好感度心形界面的 `CLOSE` 因上游尚未拆分上下文暂维持“关闭”。

## 安装与更新

1. 退出游戏。打开上表对应的发布页，从 **Assets** 下载以 `NDIV_CN_` 开头的 ZIP，解压后找到 `zh_CN.po`（安装说明与反馈群号见 `00_安装说明.txt`，另附独立声明）。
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

个人呼号优先保留英文（含 0.8.0 新增的 `XINBA`、`TUNG-TUNG`），剧情代号、队名和固定战术呼号使用中文，无线电航点字母按地图显示为 A 至 Z。`LASER-CLASS` 使用“光线级”，`HEAVY LASER` 使用“重光线级”，`DESTROYER-CLASS` / `⟦beta⟧DESTROYER` 使用“突击级”，护航舰 `DESTROYER` 使用“驱逐舰”，`GRAPPLER-CLASS` 使用“要击级”。

反馈时请附上游戏版本、语言包版本、出现位置和截图，方便定位文本。

## 许可

本项目的原创简体中文译文和文档采用 [MITNC-1.0（MIT + NO CLAUDE）](LICENSE)，授权以汉化作者享有的权利为限。游戏本体、官方模板、`zh_CN.po` 中的英文原文（`msgid`）、第三方素材、商标及 Muv-Luv 相关权利均归各自权利人所有，不在授权范围内。

转发或改编这些译文和文档时，请附上 `LICENSE`，保留署名并遵守第 2 条对 Anthropic 等主体的限制。

## English

[Download the latest language pack](https://github.com/XueRongHua123/NDIV-zh-CN/releases/latest) for **NDIV 0.8.0-alpha** (`36f8df1+`). For older builds (0.7.12, 0.7.11, 0.7.10), use the table above. Copy only `zh_CN.po` into `user-dropbox` next to `NDIV.exe`; no scripts or edits to `NDIV.pck` / `NDIV_patch.pck` are required.

Exit the game and download the matching language pack ZIP under **Assets**. Extract `zh_CN.po` into `user-dropbox` next to `NDIV.exe`, then select Chinese (`zh_CN`) in **Settings → Gameplay → Language**. Voice audio is unchanged.

### v0.32.0 for NDIV 0.8.0-alpha

For **0.8.0-alpha** (`36f8df1+`). Players on 0.7.12 should continue using [v0.31.2](https://github.com/XueRongHua123/NDIV-zh-CN/releases/tag/v0.31.2).

- **Adopts 0.8.0 `msgctxt "beta"` disambiguation**: Naval `DESTROYER` now translates as `驱逐舰` while BETA `⟦beta⟧DESTROYER` / `DESTROYER-CLASS` remains `突击级`; friendly `TANK` / `TANKS` / `%d TANK` and human `SOLDIER` are cleanly separated from BETA `战车级` and `兵士级`, alongside all new friendly vehicle plurals (`%d IFV`, `%d SP GUN`, `%d HOWITZER`, `%d ROCKET LAUNCHER`, `%d TRUCK`, `%d JEEP`). Updates `CLASS` to `等级` now that the controls card no longer splits `LASER-CLASS`. Retires 53 temporary 0.7.12 conflict workarounds and adopts 25 newly-upstreamed keys.
- **Full 0.8.0 & built-in Xinba Tech Tree (4.1.7) coverage**: Translates all 1,189 new strings, including the F8 TSF research board, aircraft, weapons, missile racks, tactical orders, lighting settings and guide, 87 new CP radio lines, 10 AI pilot lines, Mission Keys 1–4, Mod Settings, Update Check, Translation Check, Sword Spin View and updated Seawall victory text.
- **Refinements & callsigns**: Improves ejected on-foot HUD wording (`ON FOOT  生身` → `徒步状态  无装甲`); preserves new personal callsigns `XINBA` and `TUNG-TUNG` in English.

The pack covers **17,486** official entries plus **611** verified supplemental display lines (0 texts kept in English on load). Isolated tests verified the main menu, settings (including Mod Settings), custom missions, hangar loadout and performance radar chart, training radio/datalink, Line Cull HUD, award card, ceremony dialogue and dress uniform details. Live F8 research screen checks, VR hardware, live multiplayer and deeper Black Marrow scenes have yet to be fully tested. The romance standing label `CLOSE` still shares an uncontexted key with menu close buttons and remains `关闭` pending an upstream `msgctxt`.

Enter Tactical OS commands such as `HELP` in English. Personal callsigns stay in English where appropriate, while fixed formation callsigns and story identifiers use Chinese and radio grid letters display as A–Z. `LASER-CLASS` is translated as “光线级”, `HEAVY LASER` as “重光线级”, `DESTROYER-CLASS` as “突击级” and `GRAPPLER-CLASS` as “要击级”.

### License

[MITNC-1.0 (MIT + NO CLAUDE)](LICENSE) applies only to the original Simplified Chinese translations and documentation that the translator has the right to license. The game, official templates, English source strings (`msgid` in `zh_CN.po`), third-party assets, trademarks and all Muv-Luv rights remain with their respective owners and are outside this license.

## 署名

汉化：百度贴吧 Muv 吧 八 E 永琳 · Bilibili 小圆家的馒头卡

免费非官方汉化，与 Muv-Luv 版权方无关。请勿付费购买。

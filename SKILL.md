---
name: vault-cleanup-game-spec
description: 《金库大扫除》H5 3D 小游戏项目的完整开发规范与流程手册（原名《碎钞金库》，仿 Steam SHRED A BILLION 的第一人称 3D 增量解压游戏，three.js r160 单文件 HTML，TapTap 小游戏 + PC 同步上线）。只要要改这个项目（dev4/）的代码、数值、钞票堆、美术、手机 UI、广告、测试脚本或 TapTap 上架素材，先读本技能——它钉死了经济口径 1 亿张、体积守恒钞票堆 v2、手机触屏/面板规则、Edge 无头测试约定、激励广告档位与 TapTap 上架-提审流程。
---

# 金库大扫除 · 游戏规范（vault-cleanup-game-spec）

## 项目基线

- 项目根：`C:\Users\lenovo\Doubao\chats\2026-12-29\new-chat-1\`，源码 `dev4\`，页面入口产物 `..\金库大扫除.html` 与 `dev4\dist_taptap\index.html`（同一份内容）。
- 形态：**横版、全中文、第一人称 3D 自由漫游**的增量解压游戏。走进金库 → 抓金库券 → 背包满了上坡道去高台碎钞机投料 → 挣钱买升级 → 清空 1 亿张 → 拿黄金钥匙开南墙黄金大门 → 第二幕黄金金库（同样 1 亿张，单张价值 ×10）。
- 技术：three.js r160 UMD（`dev4\vendor\three.min.js`，全局 `THREE`）、原生 ES5 风格 JS、Canvas2D 程序化贴图（`src\art.js`）——**单文件 HTML，运行时零网络请求**。
- 线上：网页版 `https://4mn9vu28uztsa.doubao.link/app/app_17mya5q3d70`（doubao app `app_17mya5q3d70`）；TapTap app `1236880`「金库大扫除」（厂商 `591747` NoctisGame，miniapp `tapmcm5huao24etuhy`）。
- 游戏内货币叫「**金库券**」，票面脚注「虚拟游戏币 · 纯娱乐」。

## 红线（任何改动都不得违反）

1. **真 3D**：世界里的东西必须是 three.js 建模（券、机器、宝箱、门…），不许用 2D 贴片/Emoji 占位；Emoji 只允许做 HUD 图标。
2. **看得见 = 捡得到**：券堆的可见模型数量、表面高度、逻辑余额必须由同一套数据推导（体积守恒，见 `references/money-pile.md`）。任何「看起来有、其实没有」的方案直接驳回。
3. **经济口径冻结**：`VAULT_TOTAL = 100000000` 不改；升级 id（`S.up[id]`）、TABS 顺序、`PROF_NODES` 顺序、存档字段结构只增不改；单次购买倍率 ≤1.6×，最长无购买窗口 ≤10 分钟。
4. **手机优先**：横版、触屏可玩、按钮 ≥44px；所有滚动列表在真机必须能单指滑动（`references/art-ui.md` 的 touch-action 规则）。改完 UI 必须用 `mobile=True` 的 harness 实测（看 rect + 真滑），不能只看代码推断。
5. **CPU 与进程卫生**：游戏内低端机自动降档（`quality.js` tier 0/1/2）；测试只能用 Edge（无头 SwiftShader），脚本必须 `atexit` 清理本次临时 profile，**绝不按进程名杀用户自己的 msedge**；跑完确认无残留 headless 进程。
6. **激励机制合理**：广告只能玩家主动点；完整看完（`isEnded === true`）才发奖；单次 ≈ 2 分钟当前收入、每日最多 10 次、间隔 60 秒、开局 120 秒内不出现入口；普通浏览器不开放广告奖励（仅 `?adsim=1` 自动化验收）。
7. **TapTap 边界**：除最后的「提交审核 / 发布上线」外全部由 AI 代跑；**最终 `submit-review` 必须留给用户本人一键执行，未获明确确认不得代点**。每个写操作先 `--dry-run` 再 `--yes`，写完读回。
8. **素材真实且合规**：商店图/录屏/宣传片必须出自当前构建的真实画面；不得出现真实货币符号（¥ $ €）、真实钞票版式、真实人物、第三方游戏名/IP/平台 Logo；宣传图上除游戏名外不加别的文字。
9. **改动闭环**：源码改完 → `node --check` → `node dev4\build.js` → harness 复测 + 看图 → 再谈发布；网页版与 TapTap 包必须同源同版本。
10. **沟通**：全中文、口语、直给；每完成一步主动同步进度一两句；给用户可直接用的结果，不抛选择题。

## 先读哪一份 reference

| 任务 | 读这份 |
| --- | --- |
| 源码结构 / build / 补丁写法 / 存档 / 调试 API / 文案口径 | `references/engineering.md` |
| 玩法循环、工具、背包投料、奖品池、升级内容、里程碑、广告档位与 ads.js | `references/gameplay-economy.md` |
| 钞票堆、被抓空、下沉、露钢板、宝箱埋藏、审计（v2 体积守恒） | `references/money-pile.md` |
| 美术风格、调色板、art.js 贴图键、票面规范、HUD/面板、手机适配与触屏 | `references/art-ui.md` |
| Edge 无头 harness、测试脚本模式、截图验收、性能与进程卫生 | `references/testing.md` |
| TapTap 草稿/换绑/预检/提审、素材清单、资质、常见报错 | `references/taptap-release.md` |
| 30 秒实机录屏、Remotion+three.js 宣传片、上传 videoId | `references/trailer.md` |

## 标准改动流程

```powershell
# 0) 改之前先备份，用 patch 脚本（不要手改大段）
#    dev4\patch_*.py：io.open(..., encoding='utf-8', newline='\n') + assert s.count(old)==1
$py = "C:\Users\lenovo\AppData\Local\Doubao\User Data\sandbox_runtime\bases\443d029cf52a32ab98529bf54f395ce1\python\python.exe"
& $py dev4\patch_xxx.py

# 1) 语法检查 + 构建
node --check dev4\src\world.js
node dev4\build.js          # 产出 ..\金库大扫除.html 和 dev4\dist_taptap\index.html

# 2) 测试（先复现，后验证；脚本放 dev4\t8x_*.py）
& $py dev4\t82_v2_final.py  # 输出 audit / out / collider / sink / float / steep
# 看图：Read dev4\shots\<name>.png
```

发布时两条路都要走：网页版 `lark-cli html +publish --file-path ./金库大扫除.html --app-id app_17mya5q3d70`（在项目根下，PowerShell 用 `Set-Location -LiteralPath`）；TapTap 走 `references/taptap-release.md` 的「上传新包 → 新草稿 → 换绑 → 预检 → 交给用户提审」。

## 用户工作方式（写 skill / 写文档时的口径）

- 要「能直接用」：可运行源码、可发布成品、可交审的素材；不要半成品和推测性说明。
- 先整体框架，再细化玩法/美术/数值；迭代快，速度优先。
- 会连续多轮给负向约束（「不要 X」「不能像 Y」）——每一轮都要真改到，并在下一版本里不回退旧功能。
- 数值、经济、上架流程这类事实，先查文档/跑脚本再下结论；不确定就说不确定。
- 测试只用 Edge；不残留无头进程；不擅自动用户文件。

## 踩坑速查

- `html, body { touch-action: manipulation }`，**绝不要**在祖先上写 `touch-action:none`——会把面板里的手指滚动一起禁掉；只给画布/遮罩写 none，滚动区显式 `pan-y` + `overscroll-behavior: contain`。
- 手机横屏（高 ≤ ~500px）面板里：`.udetail` 隐藏、卡片 ≥700px 宽时 3 列否则 2 列、`grid-auto-rows: max-content`、列表固定高 + `overflow-y:auto`；「自动购买」和「隐藏已满级」复选框要出现在可见的 `.m-tools` 里（手机上桌面的 `.ubar` 是隐藏的）。
- 券堆：模型数与逻辑余额必须同源；抓空一格不能把该格旁边的券「吸附」过去（会越抓越高、中间露洞）；清空的格子要露出钢板并保持为空。
- 测试等加载：`window.__SHRED__` 出现且 `__SHRED__.depList().length > 0` 后再点 `#btnStart`（SwiftShader 下建堆可能要几十秒）；不要只等 `#loadingMask` 消失。
- 算术/日期用 `calculator` 工具；PowerShell 里 `--data '@.\x.json'` 必须加引号；文件参数必须在当前工作目录内（不能 `..\`）。
- `taptap-cli app get-version` 的参数名是 `version`（不是 `version_id`）。
- 任何改动后都要重新 `node dev4\build.js`，否则网页版/TapTap 包还是旧的。
# 工程规范（源码结构 · 构建 · 补丁 · 存档 · 调试 API）

## 1. 目录

```
C:\Users\lenovo\Doubao\chats\2026-12-29\new-chat-1\
├─ 金库大扫除.html              ← build 产物（网页版，单文件）
└─ dev4\
   ├─ build.js                  ← node dev4/build.js
   ├─ vendor\three.min.js       ← three.js r160 UMD（唯一第三方库）
   ├─ src\
   │   ├─ template.html         ← 页面骨架：HUD / 开始界面 / 面板 / 弹窗 / 遮罩，含 /*__CSS__*/ /*__JS__*/
   │   ├─ style.css             ← 全部 UI 样式（调色板在 :root）
   │   ├─ config.js             ← 数值表：升级、专精、特权、工具、档位、常量（≈51KB）
   │   ├─ quality.js            ← 画质档 Q（tier 0/1/2）、法线贴图、后期、软渲染降级（≈19KB）
   │   ├─ audio.js              ← WebAudio 程序化音效（无外部音频文件）
   │   ├─ art.js                ← 正式美术贴图模块 ART.build(ctx) → THREE.Texture 字典（≈85KB）
   │   ├─ world.js              ← 场景/金库、券堆 v2、碰撞、交互点、宝箱、碎钞机、第二幕（≈156KB）
   │   ├─ ads.js                ← TapTap 激励视频封装 globalThis.ADS
   │   ├─ game.js               ← 主循环、状态机、HUD、面板、存档、经济运行、调试 API（≈126KB）
   │   └─ *.bak_*               ← 历史备份（world.js.bak_pile_v1 等，勿删）
   ├─ dist_taptap\index.html    ← TapTap H5 包（与网页版同一份内容，根级入口）
   ├─ harness4.py               ← Edge 无头测试底座（见 testing.md）
   ├─ t1_*.py … t84_*.py        ← 各轮回归测试脚本
   ├─ patch_*.py / _splice.py   ← 补丁脚本（每轮一份，带断言）
   ├─ shots\                    ← 测试截图输出（Read 工具直接看图）
   ├─ econ\  art\  promo\  taptap\  ref\  patch\
   └─ 文档: ART_BRIEF.md / ECON_BRIEF.md / econ\ECON_REPORT_v2.md / art\ART_REPORT.md / taptap\STORE_ART_BRIEF.md / promo\PROMO_BRIEF.md / promo\RENDER_NOTES.md
```

## 2. build.js（必须理解）

- 读取 `src\template.html`（含 `/*__CSS__*/` 和 `/*__JS__*/` 两个占位符，缺一抛错）。
- `three.min.js` 文件开头的 `console.warn(` 被替换成 `void(`，静默警告且不破坏语法。
- 按固定顺序拼接：`three` → `config.js` → `quality.js` → `audio.js` → （存在则 `art.js`）→ `world.js` → `ads.js` → `game.js`，用 `\n;\n` 连接进**同一个顶层 `<script>`**（因此各文件的顶层 `const/let/function` 互相可见，**不要加 import/export，不要包 IIFE 隐藏跨文件符号**；`ads.js` 用 `globalThis.ADS = ADS` 暴露）。
- 把 `</script` 转义成 `<\/script`（避免被内联脚本提前闭合）。
- 输出两份：`..\金库大扫除.html` 和 `.\dist_taptap\index.html`（内容完全相同，约 1.1–1.2 MB）。
- 新增 src 文件要记得改 build.js 的 `files` 数组顺序。

## 3. 全局符号与调试 API

- 全局：`THREE`、`Q`（画质）、`ART`（贴图）、`W`（world 内建，game.js 里用 `W.xxx`）、`ADS`。
- `window.__SHRED__`（game.js 尾部）是自动化测试唯一入口，常用：

| 成员 | 作用 |
| --- | --- |
| `W` | 世界 API：`pileSurfaceAt, pileGroundAt, pileStats, billNear, depositAt, cellAt, pileFloorY, pileSurfY, setCamera, updateFinds, billAudit, lodStats, refreshDeposit, enterAct2…` |
| `S() / D()` | 当前存档对象 / 派生数值（`recalc()` 后的快照） |
| `depList` | 沉积堆（券堆）列表 |
| `teleport(x, z, yaw, pitch)` | 瞬移并重置 `smoothG/yOff/vy` |
| `tick(n, dt)` | 同步推进 n 帧游戏逻辑并渲染（测试跑逻辑不用等真时间） |
| `openPanel(id) / closePanel()`、`selectTool(id)`、`tryBuyUpgrade(...)` | 直接驱动面板与升级 |
| `grantAll()` | 全部升满 + 30 专精点 + 12 级（截图/后期测试用） |
| `clearAllFast()` | 一键清空当前金库所有堆（测第二幕/通关） |
| `enterAct2()` | 切到第二幕黄金金库 |
| `billAudit() / pileStats() / lodStats()` | 券堆审计与统计 |
| `findTarget(id) / toolParams(id)` | 当前准星可交互目标 / 工具参数 |
| `perf`（getter）、`setPerfScale`、`perfRaw` | 性能状态、渲染分辨率缩放 |
| `ad.*` | `state / check / grant / run / cfg / cash / baseRate / setRate / setLastAt / boostUntil / busy` |
| `setFlag(k, v)`、`setUsing(v)`、`setFreeze(v)`、`forceShredTick()` | 测试钩子 |

> 新增测试钩子时加在 `__SHRED__` 上，别往 `window` 乱挂。

## 4. 补丁约定（每轮修改都这么做）

- 补丁脚本命名 `dev4\patch_<主题>.py`，**先备份再改**（`shutil.copyfile(src, src + '.bak_<主题>')`），改之前 `assert s.count(old) == 1` 或断言起止行存在。
- 大段替换用「行区间替换」脚本模板（参考 `_splice.py` / `patch_pile_v2.py`）：按起始/结束锚点行定位、把新代码写成三引号块、写回时 `io.open(path, 'w', encoding='utf-8', newline='\n')`。
- 补丁脚本里写自检断言：旧函数名必须消失、新函数名必须存在、`count` 必须等于预期。
- 补丁执行完立刻 `node --check dev4\src\<file>.js`，再 `node dev4\build.js`。
- 语言：注释写清楚「为什么」（中文）；不要悄悄改常量名；不要用 emoji 当代码。

## 5. 存档（兼容红线）

- `localStorage` 键：`SAVE_KEY = 'shred_a_billion_h5_v1'`（config.js）；画质偏好 `shred_q`（`'0'|'1'|'2'|缺省=auto`）。
- 存档字段：`S.money, S.totalEarned, S.goldBills, S.lvl, S.xp, S.profPoints, S.up[id], S.tools[id], S.prof[branch], S.goldPerks[id], S.playRate, S.ads{...}, S.flags{vaultCleared,keyGot,act…}, S.notes, S.prize, S.ach…`。
- 升级 id、TABS 顺序、`PROF_NODES` 顺序只增不改；新字段必须在读档时给默认值（`saveGame`/`loadGame` 里逐字段补默认，参考 `adState()` 把缺省字段补齐的写法）。

## 6. 运行环境命令（本机）

- 只有 PowerShell（Bash 工具不可用）。`&&`/`||` 在 pwsh 7 可用。
- Python：`C:\Users\lenovo\AppData\Local\Doubao\User Data\sandbox_runtime\bases\443d029cf52a32ab98529bf54f395ce1\python\python.exe`
- Node：直接 `node`；截图/自动化只用 Edge。
- 网页发布：项目根下 `lark-cli html +publish --file-path ./金库大扫除.html --app-id app_17mya5q3d70`（不要用 `--token`；不要重定向 stderr；`Set-Location -LiteralPath` 进目录再执行）。

## 7. 文案与数值一致性

- 「券」= 金库券；数字用 `fmtMoney / fmtCompact` 之类的格式化函数，不要手写单位。
- 宣传/商店文案与游戏内数值口径一致（如「一亿张金库券」「大奖池 35%」），不写真实货币。
# 玩法与经济规范（《金库大扫除》）

## 1. 核心循环

```
第一人称自由漫游 → 准星对准券堆「采集」（背包有张数上限）→ 背包满/接近满 → 走坡道上 1.4m 高台
→ 碎钞机投料（一包一包喂，逐张「吃进去」出钱 + 经验）→ 用钱买升级 / 专精点 / 黄金特权
→ 清空金库 1 亿张 → 掉出「黄金钥匙」→ 南墙黄金大门 → 第二幕黄金金库（同 1 亿张，单张价值 ×10）
```

- 世界：`42m × 42m` 钢蓝色铆接金库大厅，`20 × 20 = 400` 个逻辑格（`BILL_CELL = 2.0`，格心 `-19,-17,…,19`），每格铺一张地毯作为逻辑沉积堆 `deposit`（`id` 即格索引）。
- 每格 `amount`（剩余张数）/ `initial`（初始张数，由权重表 `PILE_WEIGHTS` 分配到 `VAULT_TOTAL`），全部格子的 `amount` 之和 = `1e8` —— **这是经济唯一口径，永远不改**（`config.js: VAULT_TOTAL = 100000000`）。
- 券堆「逐张 3D 建模」只发生在玩家附近（`shellFar` = 20/40/48 张，随画质 tier），远处用贴地地毯贴图 + 法线表示；逻辑余额永远是 1 亿。

### 工具（`config.js: toolBaseParams`）

| 工具 | interval | 每次张数 | reach | 解锁 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 徒手 hands | 0.24s | 1 | 1.25m（总加成 ≤ +0.5m，每项 ≤ +0.1m/级） | 初始 | 下限：徒手 interval ≥ 0.08s |
| 铁桶 bucket | 0.52s | 25 | 1.45m | 粘性袖套 → 可靠铁桶（450） | 桶/铲 interval ≥ 0.2s |
| 大铲 shovel | 0.62s | 100 | 1.65m | 大铲系列 | — |
| 吸钞机 vacuum | 连续 | `rate` 220 张/s | 2.1m | 吸钞机系列 | 速率 ≥ 60/s |

- 抓取只认「准星落点 / 脚边的券」：`findTarget` 需要 `billNear(x,z,r)` 为真（券堆表面有券），**不能隔着已经抓空的格子抓到空气**。
- 背包容量 `D.cap` 来自 `capAdd / capMult`；放不下时 `count` 截断。

### 投料与经验

- `startFeed` / `doInteract`：在碎钞机前 `E`/行动键触发，投料时间 `feedInterval = clamp(0.055/(1+shredSpeed), 0.012, 0.12)`，一批约 18 袋。
- 每袋 `pay = basePart × payMult × (crit? critMult:1)`；`critChance` 暴击 ×4 收入。
- 经验：投料 `feedXp = 12 + floor(log10(max(10,pay)) × 8)`；花钱也有 0.35× 经验；升级所需 `xpNeed = round(80 × 1.27^(lv-1))`；每升 1 级给 1 点专精（6 分支 × 8 = 48 点）。

## 2. 奖品（大奖池 v2，固定占比 35%）

- 规则：**每喂掉一整背包** → 大奖进度 +1（`prizeAdd` 可一次加多）；每笔投料收入 × `prizeRate = 0.35` 累计进「大奖池」；进度攒满 `prizeNeed = 30` → 一次性发放池子（保底 60 券）；回执清零重新攒。
- 结果：奖品总额 ≈ 投料收入的 35%（≈ 总收入的 25%），与玩家速度无关，不会前期暴富、后期鸡肋。
- HUD 上的 `#prizeChip`「下一大奖 n/30」按背包张数推进（`dbg.prizeBagK` 显示当前背包已喂进度）；这属于合理的显示近似，不是 bug。
- 相关 config 导出：`ECON.prizeNeed() / prizeRate / prizeAdd / prizeBagK`。

## 3. 内容与数值表（config.js）

- `TOOLS` 4 个（hands/bucket/shovel/vacuum）。
- `TABS` 10 个升级页签：徒手、铁桶、大铲、吸钞机、碎券机、移动、无人机、黄金、经济、增益（**顺序冻结**）。
- `UPGRADES`：259 级升级，每条含 `id / tab / name / icon / desc / max / cost / growth / mods / req?`；`mods` 键见 config.js 注释（grabSpeed、reach、capAdd、bucketPower、shredSpeed、prizeBoost、prizeAdd、allMult、costReduce、droneCount、goldChance、boostChance…）。
- `PROF_BRANCHES` / `PROF_NODES`：6 分支（徒手 / 铁桶 / 大铲 / 吸钞机 / 碎券机 / 自动化），每分支 8 级，顺序冻结。专精点每升 1 级得 1 点，总 48 点。
- `GOLD_PERKS`：8 个黄金特权（花黄金钞票永久点亮）：镀金手指（全收入 +30%）、奖品磁铁（每袋 +1 大奖进度）、沉重口袋（背包 +50%）、疾风靴（移速 +20%）、吸力之王（吸钞机 +40%）、碎券大师（投料速度 +40%）、迈达斯之触（每张黄金券价值 +2）、幸运护符（暴击 +8%）。
- `RELICS` 遗物 / `BUFF_TYPES` 3 种增益（贪婪：收入 ×2；极速：采集速度 +60%；大口袋：背包容量 ×2，均 20s，由券堆里的增益券与 `spawnBoostBill` 产出）/ 黄金钞票（券堆里定时刷出的金色券，`spawnGoldNote`/`notes.goldTimer`，捡了去终端 `bankGold` 换成黄金，买 `GOLD_PERKS`）+ 终点 bank / 宝箱（埋在券堆里，挖出来开）/ 黄金大门两幕。
- 折扣：`costReduce` 累加后 `clamp(0, 0.55)`；`upgradePrice(u, nextLv, costReduce) = ceil(cost × growth^lv × (1-disc))`。
- 任何数值改动后必须跑 `dev4\econ\sim.js` / `sim_prize.js` 看目标曲线，不要靠感觉调。

## 4. 目标曲线与实测（econ/run_final.txt）

| 里程碑 | 目标 | 实测 |
| --- | --- | --- |
| 首次购买 | 20–40s | 20s |
| 铁桶 | 4–6min | 5m32s |
| 大铲 | 20–30min | 20m02s |
| 吸钞机 | 60–80min | 1h09m23s |
| 第一幕清空 | 4–6h | 5h08m23s |
| 第二幕清空 | 1.5–2.5h | 2h04m01s |
| 最长无购买空白 | ≤ 10min | 9m38s |
| 终局速度 | 1.5–3 万张/秒 | — |

约束：单次购买倍率 ≤ 1.6×；第一幕总收入 ≈ 4.5b，投料 ≈ 3.17b、奖品 1.11b、宝箱 134.9m。

模拟器：`dev4\econ\sim.js`（v1，旧奖品模型）、`sim_prize.js`（v2 固定奖品池，`SAVE_ETA = 150`）、`rebake_costs.py` 从 `src\config.js.bak_econ2` 幂等重建成本、`run_final.txt` 最终结果。**改数值前先读 `ECON_BRIEF.md` 第 5 节 `ECON.derive(S, gameTime)` 的返回字段。**

## 5. 激励广告（福利）——档位就是这么定的

`game.js` 顶部 `AD_CFG`（**改档位先改这里，并跑 sim_ads 复核**）：

| 项 | 值 | 含义 |
| --- | --- | --- |
| `gate` | 120 秒 | 开局 2 分钟内不出现任何广告入口（平台规范：首启 60s 内不展示） |
| `cooldown` | 60 秒 | 两次广告至少间隔 |
| `dailyMax` | 10 | 每日合计上限 |
| `cashSec / cashMax / cashFloor` | 120s 收入 / 5 次 / 下限 50 | 「金库津贴」= 当前 2 分钟收入 |
| `boostSec / boostMax` | 120s / 3 次 | 「收益翻倍」= 120s 内投料与无人机收入 ×2，可与增益券叠加 |
| `prizeMax` | 2 | 「大奖翻倍」= 下一次大奖发放 ×2 |

- 口径：单次 ≈ 2 分钟当前收入；活跃玩家每天靠广告多拿 **15–25%** 收入——既不破坏数值（不会靠看广告越过升级曲线），也不鸡肋。三项福利每天 5/3/2 次，合计 ≤ 10 次。
- 入口：HUD 左上「福利」按钮（手机 `#btnBonusM` / 桌面 `B`），只在 `adAnyReady()` 为真时显示；每个按钮写清「今日已领完 / 冷却 xx s / 今日还可看 n/10」。`openAdConfirm` 二次确认 → `runAd(id)`。
- 发奖条件：`ADS.show()` 返回 `'rewarded'` 才 `adGrant(id)`；`'cancelled'`（中途关闭）不发并提示；`'failed'` 不扣次数、不弹错误、不阻塞游戏。
- 存档字段：`S.ads = { day, total, cash, boost, prize, lastAt, boostRem, prizeDouble, watched, earned }`，跨天自动清零日计数；`boostRem` 支持存档续期（读档时 `adBoostUntil = gameTime + boostRem`）。

### ads.js 契约（**别破坏**）

- 只在 `globalThis.tap.createRewardedVideoAd({ orientation: 'landscape' })` 存在时可用（TapTap H5 小游戏无需 `adUnitId`，`orientation` 用来匹配横/竖广告位）。
- `onClose(res)`：只有 `res && res.isEnded === true` 才 resolve `'rewarded'`，否则 `'cancelled'`。
- `onError(err)`：错误码统一 `Number(err.errCode ?? err.errno)`（兼容 iOS 字符串错误码）；加载阶段错误交给 `show()/load()` 的 Promise 链，只有「正在播放」时出错才判 failed。
- `show()` 的兜底：`WATCH_TIMEOUT_MS = 180000`（3 分钟无回调就复位）；`ad.show()` 失败 → 自动 `ad.load()` 再 `show()` 一次 → 再失败才 `'failed'`；并发保护（`_pending` 存在时直接 `'failed'`）。
- **容器内绝不模拟发奖**；普通浏览器只有 `?adsim=1` 或 `globalThis.__AD_SIM__`（`'cancel'` / `'fail'` 模式）才走 1.2s 演示广告，仅供自动化验收。
- 启动时 `ADS.init()` 一次（容器内建单例 + 注册监听）。
- 测试钩子：`__SHRED__.ad.{state, check, grant, run, cfg, cash, baseRate, setRate, setLastAt, boostUntil, refresh, anyReady}`。

### 广告位（TapTap 后台）

- 横屏 `1065044`（**已选这个**，与游戏横版一致）；竖屏 `1065042`；`miniapp_ad_enabled = true`。
- 平台规则（《小游戏广告审核规范》）：只有玩家主动点击才展示；不在开局 60 秒内、不在加载/过场中弹广告；看完才发奖；失败不惩罚玩家；福利入口文案不得夸大、诱导（「约等于当前 2 分钟收入」这种实话实说）。
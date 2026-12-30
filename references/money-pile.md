# 金库券堆 v2 规范（体积守恒 · 看得见 = 捡得到）

> 参考对象：Steam《SHRED A BILLION》（ImSoTiredStudio）——「每张钞票都是能捡起来的实体，不是数字」「整整十亿张，一直数到最后一张」「山会一直塌下去」「半埋的宝箱要一路挖到底」。我们的实现是这套手感在 H5/three.js 里的等价物。
>
> 本节是 `dev4\src\world.js` 券堆部分的唯一权威说明。**任何券堆相关改动都按这里的模型来，不许退回 v1 的「贴图面 + 别处搬券」方案。**

## 1. 要解决的问题（用户原话的症状）

1. **镂空**：抓几张之后原位置没有模型，但表面看上去还有券 → 「看着有、其实没有」。
2. **越抓越高**：从旁边「补位」把券搬过来叠在上面，堆面往上长。
3. **逻辑清空但视觉还在 / 视觉空了但逻辑还有**。
4. 宝箱被券盖住后永远挖不出来（或一直浮在堆面上）。

根因（v1）：券堆只有一张起伏贴图面，模型只是贴在面上一层的「装饰」——模型数和 `d.amount` 没有关系；抓取后用一个 `refillNear` 把别处模型搬过来填洞；挖到很低用 `supportFor` 硬托着；没有体积守恒，所以「挖」只是改贴图，模型永远在。

## 2. 数据模型（一切由它推）

```
carpet = { pos, hh, depth0, rem, capH, frac, cellIdx, cellW, hardIdx, N=105, ... }
  pos   顶点 xyz（y 由 hh 同步），网格 105×105，CARPET_STEP=0.4m，CARPET_X0=Z0=-20.8m
  depth0 初始厚度（缓丘 + 细碎起伏，surf0 − PILE_FLOOR_Y + bump）
  rem    已挖走的厚度（体积守恒累加）
  hh     权威堆面高度（世界 y）；玩家脚下 / 券落座 / 拾取落点 / 音效全读它
  frac   每格余量比例：cleared 或 amount<=0 → 0，否则 clamp(amount / initial, 0, 1)
```

- 顶点高度 `hh = PILE_FLOOR_Y + (depth0 − rem)`，且 `hh ≤ capH`（封顶，防穿到平台/墙里）。
- `pileSurfaceAt(x,z)`：对 `hh` 双线性插值；`pileGroundAt = pileSurfaceAt + WADE(0.04)`（玩家踩在券上）。
- 每 0.1 秒 `syncCarpetMesh()` 把 `hh` 写回 `pos[i*3+1]` 并 `computeVertexNormals()`（网格只是显示，`hh` 才是权威）。
- 读档 / 换幕：`recomputeHeights(true)` —— 每顶点 `rem = depth0 × (1 − F)`，`F` 是四角格 `frac` 的加权平均；若该顶点所属格子 `frac<=0`（清空）→ 整格 `F=0`（沉到钢板下，露出真地板）。然后 `relaxBox(全图)`。

## 3. 常量（改之前想清楚）

| 常量 | 值 | 含义 |
| --- | --- | --- |
| `PILE_FLOOR_Y` | `-0.40` | 真地板（防滑钢板）顶面；堆面最低到这里，清空的格子沉到 `−0.46` 露出钢板 |
| `PILE_SURF_Y` | `0.55` | 初始堆面（名义地面 y=0 之上 0.55m） |
| `PILE_DEPTH` | `0.95` | 堆体总厚（0.55 → −0.40） |
| `CARPET_STEP / N / X0` | `0.4 / 105 / −20.8` | 高度场网格；一个顶点代表 0.16㎡ |
| `TALUS` | `0.48` | 相邻顶点（0.4m）最大允许高差 → 坑壁陡不过约 50°（休止角） |
| `WADE` | `0.04` | 玩家脚底比堆面高一点 |
| `SHELL_FAR / SHELL_MID` | `48 / 84` | 远景每格画多少真模型 / 过渡带系数；`shellFarCount()` 按 tier 给 20 / 40 / 48 |
| `AIM_R` | `0.62` | 准星落点周围多大半径内的模型算「够得着」 |
| `STACK_TOL / STACK_TOL_GOLD` | `0.34 / 0.56` | 表面活层最大叠高（金库券堆得松一点） |
| `CHEST_BURY / CHEST_LID / CHEST_TOP` | `0.06 / 0.69 / 0.74` | 宝箱箱箍顶面埋多深 / 箱盖面、箱箍顶面相对地板高度 |
| `CHEST_HX / CHEST_HZ` | `0.475 / 0.325` | 箱盖占地半宽/半深 |
| `DIG_R` | `hands .9 / bucket 1.0 / shovel 1.15 / vacuum 1.35 / drone .9` | 这一把在多大半径内把堆体挖下去 |
| `BILL_LIMIT` | `19.95` | 券最远铺到墙边哪 |

- `volPerBill` = `PILE_DEPTH × BILL_CELL² / (Σinitial / cells)` ≈ `1.44e-5 m³/张` —— **单张体积由总张数反算，永远是守恒的**。
- 逻辑格：`BILL_CELL = 2.0`，`BILL_GRID_N = 20`，格心 `-19,-17,…,19`；`cellAt(gi,gj)`、`depositAt(x,z)`、`cellIndexAt()`。

## 4. 五个核心操作（照这个顺序理解）

### 4.1 抓取：`depleteDeposit(d, take, toolId, point)`（world.js ≈1851）

1. 在落点 `(px,pz)` 周围 `AIM_R` 内、`alive` 的模型里，取**叠得最高**的 `k` 张（`k`：徒手 1；铁桶 `clamp(round(take/6),2,6)`；大铲 `clamp(round(take/14),3,8)`；吸钞机 `clamp(round(take/6),1,4)`；无人机 2）。
2. 真正 `killSlot(s)`（`alive=0` + `hideBill`），返回它们的真实坐标（飞向手部的动画用）。
3. 体积守恒下陷：`digAt(cx, cz, take × volPerBill, DIG_R[toolId])`（无人机不走这步，走 `refreshDeposit` 的差值路径）。
4. `reseatAround(cx, cz, R + 0.45)`：附近显示中的模型按新堆面重新落座（`composeBill`）。
5. 命中的每一格 `refillCell`（原位补位）→ `applyCell(force)` → `updateChests()`。

### 4.2 下陷：`digAt(x, z, vol, R)`

- 只影响 `rem`：半径 `R` 内每个顶点按锥形权重 `w = 1 − dist/R` 分摊 `vol`；`rem[i] += vol / (Σw × 0.16) × w`。
- 随后 `relaxBox(ix0,ix1,iz0,iz1)`（3 遍，把邻接高差钳到 `TALUS`，形成自然的坑壁），`carpetDirty = true`。
- **不直接动任何模型**——模型的 y 是 `composeBill` 按 `pileSurfaceAt` 实时算的。

### 4.3 原位补位：`refillCell(c)`（≈1821）

- `target = occTarget(c) = min(_bn, ceil(amount))`（`amount > 0.5` 时；否则 0）。
- 从最高槽位往下，把「空槽」一个一个填回 `alive=1`，**不搬别处的券、不加高、不动位置**；新券重新随机翘角（券 ±0.24 rad，金券 ±0.03），重新算 `lift = hz|sin rx| + hx|sin rz|`。
- 意义：抓走的是最高最显眼的那张，原位补上「下一张」，于是堆面看起来永远还有券，直到 `amount` 真的见底 `ceil(amount)` 变小 → 这格变稀 → 见底变空。
- 用独立随机数 `refillRng = mulberry32(20261130)`，不污染场景种子。

### 4.4 显示哪些模型：`applyCell(d, force)`（≈1664）

- `occTarget(d) = cleared || amount<=0.5 ? 0 : min(_bn, ceil(amount))`。
- 画面上限 `cap` 按 LOD 带：band 2（近景，距玩家 12.5m 内，`LOD_NEAR`）= `_bn`（该格全部预生成槽位）；band 1（过渡）= `round(shellFar × 1.75)`；band 0（远景）= `shellFar`（tier 0/1/2 → 20/40/48）。
- `want = min(occTarget, cap)`；槽位按叠放高度升序，从最高处往下数 `want` 张 `shown=1` 并 `composeBill`，其余 `hideBill`（缩到 0.0001 并挪到 y=−999）。
- 结论：**画面上的券数 ≤ `ceil(amount)`，永远不超过逻辑余额**。

### 4.5 落座：`composeBill(s, tilt)`

```
flat = clamp((surf − PILE_FLOOR_Y) / STACK_TOL, 0.12, 1)   // 堆越薄，叠层越扁平
y = surf + off[s] × flat + lift[s]                          // off 是建堆时相对初始表面的偏移
if (chestOf[s] >= 0) y = max(y, PILE_FLOOR_Y + _chestSeat + hy + 0.004)  // 压在箱盖上的券坐在盖面上
tilt（近景）：按堆面梯度 k=0.55 微倾，最多抬 0.04m —— 坑沿上的券不会被翻成竖的
```

- 宝箱「压着」的券：建堆时对落在箱盖投影（`CHEST_HX+0.08 / CHEST_HZ+0.06`）内的槽位打 `chestOf[s] = d._ci`，物理上就坐在箱盖高度上（v1 的 `rej.chest` 拒绝已删除）。
- `billAudit()` 用同一公式反算 `gap`，验收 `out / collider / sink / float / steep` 全 0。

## 5. 清空一格 / 宝箱 / 读档

- **清空**：`clearCellBed(d)`（≈1688）—— `d._bedCleared` 只执行一次；把 `hardIdx[i] === d._ci` 的顶点 `rem = depth0`（整格压到钢板下 0.06m），`relaxBox`、`reseatAround(d.x,d.z, BILL_CELL×0.75+1.0)`、`updateChests`。网格上看到的就是一块露钢板的方坑。
- **宝箱露出**：`buildChest(d, isGold)`（≈1470）—— 钢基座把宝箱垫到初始堆面下 `CHEST_BURY`；`d._chestTop = CHEST_TOP + 0.015 + lift`、`d._chestSeat = CHEST_LID + 0.015 + lift`。`updateChests()`：`!chestOpened && pileSurfaceAt(d.x,d.z) < PILE_FLOOR_Y + _chestTop − 0.10` 才 `visible=true`（箱箍高出周围堆面 10cm 才算露出来）。
- **开箱后**：`releaseChestBills(d)` 把 `chestOf === d._ci` 的槽位释放回堆面，重新落座。
- **读档 / 换幕**：`recomputeHeights(true)` 由 `frac` 还原整张 `hh`；`d._dug`（已挖张数）与 `d.amount` 对账，`refreshDeposit` 里 `delta = gone − _dug`。
- **无人机 / 代码直接扣 `amount`**：走 `refreshDeposit(d)` —— `delta>0.5` 时 `digAt(d._digX, d._digZ, delta × volPerBill, d._digR)`，`d.cleared` 时 `clearCellBed`，再 `applyCell`。

## 6. 已经删掉的 v1 遗留（看到它们回潮就是 bug）

`PILE_POW`、`DIG_STEP`、`DENT_*`、`dentAt`、`refillNear`、`supportFor`、`_bedFrac`、`_aliveN`、`_dead`、`_sel`、`rej.chest`。

## 7. 验收清单（每次动券堆必跑）

| 检查 | 通过标准 | 脚本 |
| --- | --- | --- |
| 审计 `__SHRED__.W.billAudit()` | `out=0 collider=0 sink=0 float=0 steep=0` | `t82_v2_final.py` |
| 连抓 160 次（徒手，同一格） | `picked=160 refilled=160`，`digMax ≈ 0.002m`（几乎不陷） | 同上 |
| 吸钞机清空一格 | 该格顶点 `hMin ≈ −0.46`，`bareVerts>0` 露出钢板；表面高度 = −0.46 | `t81_v2_check.py` |
| 宝箱 | 大铲连铲约 11 次（每次 2000 张）露出；`_chestShown=true` 后不再穿模 | 同上 |
| 第二幕黄金金库 | 同样审计通过、金券堆 `STACK_TOL_GOLD=0.56` 也 `float=0` | `t84_act2.py` |
| 手机面板 | 见 `testing.md` / `art-ui.md` | `t83_panel.py` |
| 复现 | 改之前先跑 `t80_repro.py` 记下症状数字 | — |

## 8. 改动须知

- `world.js` 是一个大 IIFE 闭包，`cellAt / inst / carpet` 都是闭包内变量；新函数要加在 `W` 导出里才能被 `__SHRED__` 用。
- 改任何常量（`PILE_DEPTH`、`STACK_TOL`、`DIG_R`、`TALUS`…）后先跑 `billAudit`，再跑一遍「抓 → 空 → 露钢板 → 宝箱」，不要只看起始帧。
- 画面上的模型数与 `ceil(amount)` 挂钩，**不要为了「更好看」把 `occTarget` 调大**——那会立刻回到「看着有其实没有」。
- 每张券是 `InstancedMesh` 的一个实例（不是独立 Mesh）；`inst.mesh` 每改一批 `setMatrixAt` 后要 `instanceMatrix.needsUpdate = true`。
- 黄金金库（第二幕）与金库券共用同一套逻辑，只是 `isGold` 不同（叠高上限 `STACK_TOL_GOLD`）；`getWorldApi` 里导出：`pileSurfaceAt, pileGroundAt, pileStats, billNear, depositAt, cellAt, pileFloorY, pileSurfY, billAudit, lodStats, refreshDeposit, enterAct2, setCamera, updateFinds`。
# 测试与性能规范（Edge 无头 · 截图验收 · 进程卫生）

## 1. 铁律

- **只用 Microsoft Edge**（`harness4.py` 里写死 `msedge.exe`，找不到就抛错；不用 Chrome、不用 Playwright 自带浏览器）。
- **任何测试脚本都必须 `try/finally: b.close()`**；`harness4.py` 另有 `atexit` 兜底清理所有活着的实例。
- 清理只按**本次临时 user-data-dir 前缀**（`tempfile.mkdtemp(prefix='shred4_edge_')`）匹配命令行去杀子进程；**绝不按 `msedge.exe` 进程名杀**——用户自己开着 Edge。
- 跑完必须确认无残留：`Get-CimInstance Win32_Process -Filter "Name='msedge.exe'" | Where-Object { $_.CommandLine -like '*shred4_edge_*' -or $_.CommandLine -like '*headless*' }` 应为空。执行 `Get-CimInstance` 的清理命令要加短超时。
- 测试文件放 `dev4\t<N>_<主题>.py`；产品代码路径 `dev4\src\*`，测试不能往产品里塞测试开关（只能往 `window.__SHRED__` 挂钩子）。
- 测试先**复现**再修（`t80_repro.py` 这种），修完写**验收**（`t81/t82/t83/t84`），把关键数字打印出来 + 截图看一眼。

## 2. harness4.py 用法

```python
# -*- coding: utf-8 -*-
import sys, time, io, json
sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding='utf-8', errors='replace')
from harness4 import Browser, HTML
import shot as _shot

def wait_ready(b):
    for _ in range(900):                        # 最多等 ~225s（SwiftShader 构建券堆慢）
        if b.eval('!!window.__SHRED__ && __SHRED__.depList().length > 0'): break
        time.sleep(0.25)
    b.click('#btnStart'); time.sleep(1.5)

b = Browser(844, 390, mobile=True)              # 手机横屏；桌面默认 1440x900
try:
    b.navigate(_shot.to_url(HTML) + '?q=2')     # 本地文件→http URL；?q=0/1/2 强制画质档
    wait_ready(b)
    print(b.eval('__SHRED__.W.billAudit()'))
    b.shot('900_check.png')                     # → dev4/shots/900_check.png
finally:
    b.close()
```

- `Browser(w=1440, h=900, mobile=False, init_js=None, gpu=False)`：`mobile=True` 设置手机 UA（触发 tier 1 / 触屏布局）；`gpu=True` 用真 GPU（默认 SwiftShader 软渲染）。
- 方法：`navigate(url)`、`eval(js)`（返回 JSON 值）、`click(sel)`、`click_xy`、`click_el`、`mouse/drag`、`key/press`、`touch(type, pts)`（`'touchStart'/'touchMove'/'touchEnd'`，`pts=[(x,y,id)]`）、`tap`、`reload`、`shot(name)`、`close()`、`errors`（控制台错误列表，最后一定打印）。
- **等加载**：`__SHRED__` 出现且 `depList().length > 0` 才算建好（SwiftShader 下建堆要几十秒）；点了 `#btnStart` 再等 1.5s。
- **截图复核**：`b.shot()` 后直接用 `Read` 工具读 `dev4\shots\<name>.png` 看图——不要只信数字。
- `ART.idle()` 是贴图分帧细化跑完的 Promise；截最终画质前等它（`await` 或 `setTimeout` 轮询 `__SHRED__` 的 `ART.stats`）。

## 3. 常用页面内脚本（eval 片段）

```js
// 手动推进逻辑（不等真实时间）
__SHRED__.tick(600, 0.033);

// 瞬移 + 视角（yaw/pitch 弧度）
__SHRED__.teleport(x, z, Math.PI / 2, -0.55);

// 券堆审计（out/collider/sink/float/steep/stack/modelsVisible…）
__SHRED__.W.billAudit(); __SHRED__.W.pileStats(); __SHRED__.lodStats();

// 抓一把（模拟 depleteDeposit + 逻辑扣减）
const W = __SHRED__.W, d = __SHRED__.depList().find(x => x.amount > 0);
const pt = W.V3(d.x, 0, d.z);
d.amount = Math.max(0, d.amount - 1); W.depleteDeposit(d, 1, 'hands', pt); W.refreshDeposit(d);

// 范围查询 rect（判断可见/不重叠）
const q = s => { const e = document.querySelector(s); if (!e) return null; const r = e.getBoundingClientRect();
  return { l: Math.round(r.left), t: Math.round(r.top), r: Math.round(r.right), b: Math.round(r.bottom), h: Math.round(r.height) }; };

// 真手指滑动（CDP touch 事件）
const r = document.querySelector('.ucards').getBoundingClientRect();
const cx = (r.left + r.right) / 2; let y0 = r.bottom - 30;
b.touch('touchStart', [(cx, y0, 1)])
for i in 1..8: b.touch('touchMove', [(cx, y0 - i*12, 1)]); sleep(0.02)
b.touch('touchEnd', [])
```

## 4. 现有测试脚本索引（dev4\）

| 脚本 | 管什么 |
| --- | --- |
| `t80_repro.py` | 复现：手机 844×390 面板 rect/touchAction、2 次真滑 scrollTop、连抓 160 次、逻辑清空后堆面/模型 |
| `t81_v2_check.py` | v2 券堆：连抓下沉、吸钞机清空露钢板、宝箱露出 |
| `t82_v2_final.py` | v2 收尾：面板顶栏不越界、宝箱露出截图、tier1/tier2 回归、`billAudit` 全 0 |
| `t83_panel.py` | 手机面板 `.m-tools` 与 `.board-close` 不重叠、截图 |
| `t84_act2.py` | 第二幕黄金金库：审计、清空、宝箱 |
| `t60_ads.py` | 激励广告端到端验收（Edge headless + mock `window.tap`）：方向参数、120s 门禁、每日额度、60s 冷却、看完才发/提前关不发、失败不卡死、load+show 重试、翻倍到点失效、大奖翻倍、跨日清零、存档持久化、普通网页无广告入口、文案合规、手机横屏布局 |
| `t70_capture.py` + `botff.py` | 30s 实机录屏（见 `trailer.md`） |
| `t5x_*.py` → `t7x_*.py` | 之前各轮（表现手感、性能、截图、质量档、美术检查等） |

## 5. 每一轮改动的验收清单

1. `node --check` 每个改过的 `src\*.js`；`node dev4\build.js` 成功且大小合理（≈1.1–1.2MB）。
2. 桌面 tier2（1440×900）：`b.errors` 为空；`billAudit` 的 `out/collider/sink/float/steep` 全 0；关键画面截图看图。
3. 手机 tier1（`Browser(844, 390, mobile=True)` + `?q=1`）：能开始、能移动/采集、打开每个面板并**真滑**一次、关闭按钮可点、无重叠。
4. 券堆相关：抓 → 空 → 露钢板 → 宝箱 → 第二幕（`enterAct2()` 或 `clearAllFast()`）。
5. 数值相关：跑 `econ\sim.js` / `sim_prize.js` 看是否破坏曲线。
6. 广告相关：`?adsim=1`，分别测 `__AD_SIM__='cancel'` / `'fail'` / 正常；确认 `gate` 内不显示、`dailyMax` 封顶、`cooldown` 生效、取消不发奖、失败不扣次数。
7. 性能：`__SHRED__.perf` 里 `ema / scale / tier / lowEnd / softGL / renderScale`；**无头软渲染的 rAF 帧率不作为真实性能依据**（合成限速），看 JS 渲染耗时 `ema` 与渲染分辨率缩放是否自动降档回升。
8. 进程：跑完查残留 headless 进程，必须为 0。

## 6. 性能与 CPU（用户特别敏感）

- 游戏侧（`quality.js` / `game.js`）：软渲染（`WEBGL_debug_renderer_info` 含 SwiftShader 等 → `lowEnd`）关抗锯齿、渲染像素比约 0.55、关闭动态点光源；桌面像素比上限 1.5；按帧耗时 EMA 自动降/升渲染分辨率；开始界面/面板等空闲视图 30fps；窗口失焦每 400ms 一帧；页面隐藏或竖屏遮罩时不渲染。
- `shellFarCount()` 按 tier：0/1/2 → 20/40/48；`LOD_NEAR = 12.5m` 内才逐张全画。
- 测试侧：一次只开一个 `Browser`；跑完立刻 `close()`；不要把 `gpu=True` 当默认；清理子进程时加超时（约 8 秒）并用命令行过滤，**不能 `taskkill /im msedge.exe`**。
- 教训：曾有测试脚本中途抛错没 `close()`，残留 32 个 SwiftShader 进程把 CPU 吃满——现在 `atexit` + `try/finally` 双保险，不要绕过。
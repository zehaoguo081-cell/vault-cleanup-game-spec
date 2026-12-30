# 录屏与宣传片规范（30s 实机录屏 · Remotion + three.js 宣传片）

## 1. 30 秒实机录屏（TapTap 商店「实机演示」）

- 脚本：`dev4\t70_capture.py` + `dev4\botff.py`（虚拟时钟 `VCLOCK` + 自动操作 `BOT` + `FRAME_MS`）。
- 做法：`Browser(1920, 1080, init_js=VCLOCK, gpu=True)` → 注入虚拟时钟接管 `setTimeout/setInterval/requestAnimationFrame/Date.now`，游戏主循环按 1/30 秒逐帧推进；每推一帧 CDP 截一张 1920×1080，直接管道给 ffmpeg 编码 H.264 MP4。**画面全部来自真实游戏渲染与真实键鼠输入**，不加配音、字幕、贴片。
- 环境变量：`T70_SECS`（默认 30）、`T70_BOT_MIN`（快进到的游戏分钟数，默认 3）、`T70_SUFFIX`（输出后缀）。
- 输出：`dev4\taptap\gameplay_demo_1080p.mp4`（1920×1080 / 30fps / 30s），逐帧图在 `dev4\taptap\shots\`。
- 关键约束：用 `gpu=True`（真 GPU）跑，画面才是 tier 2 的最终画质；ffmpeg 用 Remotion 自带的那份（`promo\node_modules\@remotion\compositor-win32-x64-msvc\ffmpeg.exe`）；脚本结束必须 `close()` 并确认无残留 headless 进程。
- 抽帧复核：`dev4\taptap\check_v3_sheet.jpg`（按时间点拼图）。上传后 videoId `6401909`。

## 2. 宣传片（Remotion + three.js）

规格（`TapTap 5.3 宣传片` 规则 + `dev4\promo\PROMO_BRIEF.md`）：

| 项 | 值 |
| --- | --- |
| 成片 | `dev4\promo\out\vault_cleanup_trailer_1080p.mp4`（TapTap 侧副本 `dev4\taptap\trailer_1080p.mp4`） |
| 分辨率 / 帧率 | 1920×1080（16:9 唯一允许比例）/ 30 fps / 1080 帧 |
| 时长 | **36.000 秒**（平台要求 ≥15s，运营建议 30–40s；前 3 秒必须是实机画面，不能是黑屏/纯 logo） |
| 编码 / 大小 | H.264 High，yuv420p，bt709，**无音轨**；106,422,212 字节（≈23.6 Mbps，<200MB 目标） |
| 渲染 | `npx remotion render src/index.ts Trailer out\vault_cleanup_trailer_1080p.mp4 --concurrency=2 --browser-executable="C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --gl=swangle --codec=h264 --crf=17 --jpeg-quality=95 --color-space=bt709`（脚本 `scripts\render_1080p.ps1`），耗时 ≈17 分钟 |
| 上传 | videoId `6401987`，`promotion_material_type=TRAILER`（不能与实机演示共用同一 videoId） |

工程结构（`dev4\promo\`）：

```
promo\
├─ package.json / tsconfig.json / PROMO_BRIEF.md / RENDER_NOTES.md
├─ src\
│  ├─ index.ts / Root.tsx           ← registerRoot + Composition（1920×1080, 30fps, 1080 帧）
│  ├─ Trailer.tsx                   ← 分镜时间轴与字幕/标题
│  ├─ VaultCanvas.tsx               ← 用 three.js 重建金库场景（与游戏同贴图、同配色）
│  ├─ shots.ts                      ← 镜头表
│  ├─ vault\…                       ← 场景组件
│  └─ generated\artSource.ts        ← 由 sync-art 生成（只读，不要手改）
├─ scripts\sync-art.mjs             ← 只读 dev4\src\art.js 生成 artSource.ts（不改 dev4\src）
├─ scripts\render_1080p.ps1
├─ out\                             ← mp4 + render log
└─ frames\                          ← 8 张 1920×1080 PNG 抽帧（0.5 / 3 / 7 / 12 / 16.5 / 22 / 27 / 34 秒）
```

- 分镜（36s）：开场（0.5s/3s）→ 抓钞（7s）→ 坡道上高台（12s）→ 喂碎钞机（16.5s）→ 清库（22s）→ 第二幕黄金金库（27s）→ 片尾标题（34s）。
- 贴图/Wall/Sign 全部来自 `dev4\src\art.js`（当前版本），通过 `node scripts\sync-art.mjs` 同步；**宣传片任务只读 `dev4\src`，不改游戏源码**。
- 渲染只用 Edge（`--browser-executable` 指 msedge），并发 ≤2；渲染/抽帧完必须确认 `headless / remotion / chrome-headless` 残留进程为 0（不碰用户自己的 msedge）。
- 抽帧检查：`npx remotion ffmpeg -ss <秒> -i <mp4> -frames:v 1 -y <png>`；逐张用 Read 看图。

内容红线（与商店素材一致）：

- 全片简体中文；**不得出现 ¥ $ € 等真实货币符号、真实钞票图案、真实货币单位**；不出现「SHRED A BILLION」或任何第三方游戏名/IP/平台 LOGO（含 TapTap LOGO），不写「同人/致敬」；不出现「充值/折扣/提现/赚钱」等诱导文案。
- 画面主体必须是游戏本身的金库场景与玩法，不要做成纯标题动画；不得用圣光/暗幕/云团/表情包/马赛克遮画面。
- 同一套规则也用于商店图（详见 `taptap-release.md`）：宣传图上除游戏名外不加其他文字；封面/宣传图里不得出现游戏图标。

## 3. 改画面之后怎么办

- 任何影响可见画面的改动（券堆、后处理、UI 大字、贴图）落地后，旧的截图/录屏/宣传片就与当前构建不一致了：**必须先告诉用户**，并问是否重录/重渲染（重渲染约 17 分钟 + 重新上传）；不要假装旧素材还是最新的。
- 重录顺序：`node dev4\build.js` → 重跑 `t70_capture.py`（换新 `T70_SUFFIX` 产出新 mp4）→ 传 TapTap → 更新 `save-changes` 的视频字段 → 读回确认。
- 重做宣传片：改 `promo\src` 前先 `node scripts\sync-art.mjs` 同步当前贴图，按第 2 节命令渲染，抽帧看图，再上传并更新 `promotion_material_type=TRAILER` 的视频字段。
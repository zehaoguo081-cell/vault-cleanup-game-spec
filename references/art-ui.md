# 美术与 UI 规范（美术风格 · 贴图 · HUD · 手机适配）

## 1. 美术方向（ART_BRIEF.md 的口径）

- **风格化写实、干净硬朗、不要纯色块 / 塑料感**：钢蓝色铆接金库墙、防滑花纹钢地板、饱和中绿色「金库券」钞票海、高台上的碎钞机、南墙黄金大门、终端机；低多边形 3D + 程序化贴图。
- 构图三件事：① 满地厚铺的金库券（主角）；② 远处高台上的碎钞机（目标）；③ 南墙的黄金大门（第二幕的钩子）。第二幕整体换成黄金金库配色（金券 `0xffd23f` 系）。
- 全部贴图由 `src\art.js` 用 **Canvas2D 程序化生成**，无外部图片文件、无网络请求。

## 2. 调色板与字体（`style.css :root`，全项目统一）

```css
--yellow: #ffc72c;  --yellow-d: #d99c1a;  --yellow-l: #ffe066;   /* 主按钮 / 强调 / 描边 */
--ink: #141a35;                                                /* 深色字 / 阴影 */
--blue: #243a9c; --blue-d: #17286f; --blue-l: #3d5bd6; --blue-line: #5b7bf0;  /* 面板 */
--green: #3ed26f; --green-d: #1e8c44;                          /* 金币 / 成功 */
--red: #e8483a;                                                /* 关闭 / 危险 */
--font: "Trebuchet MS","Arial Rounded MT Bold","Microsoft YaHei","PingFang SC",Arial,sans-serif;
--font-h: "Arial Black","Arial Rounded MT Bold","Microsoft YaHei",Arial,sans-serif;
```

- UI 风格：**圆润卡通描边**——黄色大按钮带深色立体底边（`box-shadow: 0 3px 0 …`）、蓝色渐变面板（`linear-gradient(160deg,#2c42aa,#1c2d82,#172670)`）+ 黄色粗描边 + 圆角 20–24px；关闭按钮 44×44px 红底。
- 页面底色 `#0d1024`，`#vignette` 径向暗角；全中文界面；标题用 `--font-h`。
- 图标：HUD 图标允许用 Emoji（🎫 ⚙️ 🎁 …），**世界里的物体不许用 Emoji/贴片**。

## 3. art.js 贴图契约（ART_BRIEF.md）

- 入口：`ART.build(ctx)` → 返回 `{ 键: THREE.Texture }`；`world.js` 启动时若 `typeof ART !== 'undefined' && ART.build` 就 `Object.assign(tex, ART.build(ctx))`，否则回退到旧的程序化贴图。
- 导出：`ART.version`、`ART.build(ctx)`、`ART.reg({name, draw})`、`ART.util`（`rng(seed)` 必须用 mulberry32，不许 `Math.random`；`rr`、`wrap9`、`noiseTile`、`grain`、`vgrad`）、`ART.stats`（`ms, parts, keys, canvases, missing`）、`ART.idle()`（全部 defer 细化跑完的 Promise，测试截图前要 await）、`ART.parts`。
- 必填键（`REQUIRED`）：`bill, carpet, wall, floor, concrete, ceil, hazard, signShred, warn, plaque, glow, shadow, scuff`。带 `normal` 的键自动生成 `<键>N` 法线贴图（`carpetN / wallN / floorN / concreteN / ceilN`），`repeat:true` 的键必须无缝。
- 性能预算：最高档 `ART.build` ≤ 700ms；`canvases` 数量 ≤ 20；内嵌图片（如有）≤ 1.5MB；`defer` 细化在空闲时跑，用完 `stats.idleMs`。
- 可用键（含可选）：`bill`（1024×544，1.88:1）、`carpet`、`carpetN`、`wall/N`、`floor/N`、`concrete/N`、`ceil/N`、`hazard`、`signShred`、`warn`、`plaque`、`glow`、`shadow`、`scuff`、`goldBar`、`goldBarN`、`decalShredder`、`poster`。
- 法线贴图由 `quality.js: normalMapFromCanvas(cv, strength, blurR)` 从颜色贴图亮度生成（先盒式模糊去噪）；`Q.cfg.normalMaps` 为 false（tier 0）时不生成。

### 金库券票面设计（红线）

- 虚构货币「**金库券**」，**1.88:1**（1024×544 或 512×272）；纸色 `#d9e2c4`，主油墨 `#1e4d2b`。
- 元素：扭索纹边框（guilloche）、团花/花饰、线刻主景（金库门 / 碎钞机齿轮）、两组序列号、面额数字、标题「金库券」、脚注「**虚拟游戏币 · 纯娱乐**」、自带 2–3% 白边。
- **禁止**：真实货币符号（¥ $ € £）、真实纸币版式、真实人物头像、真实国家/银行名称、任何第三方游戏名。黄金金库的券用金色调（材质 `color 0xffd23f, metalness 0.75, roughness 0.25, emissive 0x8a5a00`），复用同一张贴图。
- 牌匾/标牌：`signShred`「碎 钞 金 库」、`warn` 警示牌、`plaque` 铭牌、`hazard` 黄黑 45° 警示条（`#ffc72c` / `#16181f`）——中文粗黑体 + 金属板质感。
- `carpet`（垫层）：暗色、亮度压到钞票贴图的 25–40%、要无缝，带成叠券边的层次；它是「远处不建模的池底」，不能比真模型更亮更抢眼。

## 4. 画面质量链（quality.js）

- 三档：`tier = softGL ? 0 : (mobileUA ? 1 : 2)`（`?q=0/1/2` 可强制；玩家设置存 `shred_q`）。
- tier 2（桌面）：PMREM 环境光、阴影 2048、HDR 后期（辉光 → ACES → 暗角/调色 → sRGB）、MSAA 4、尘埃 + 光柱、bevel 倒角盒、点光、法线贴图、texRes 2、carpetRes 4。
- tier 1（手机）：保留 env/阴影 1024/HDR 后期/MSAA 2、去掉尘埃光柱、carpetRes 2、texRes 2。
- tier 0（软渲染 / SwiftShader 兜底）：全关，画布像素比约 0.55，`shellFarCount()` = 20。
- 曝光 1.06–1.32，材质参数参考：wall metalness 0.8/roughness 0.18、floor 1.0/0.42、concrete 0.88/0.05、ceil 0.72/0.4、券 0.7/0.02。
- **改画面后两档都要看**：桌面 tier2 截图 + 手机 tier1 截图（`mobile=True`）。

## 5. HUD 结构（template.html，改 DOM 前先读）

`#gl` 画布 → `#vignette` → `#floatLayer` → `#hud`（`#vaultPill` 顶部中央剩余金库券、`#prizeChip` 下一大奖进度、`#moneyCard` 左上金额/等级、左上 `#btnUpgradesM/#btnProfM/#btnBonusM` 手机按钮、右上 `#btnPauseM/#btnSettingsM`、`#crosshair` 准星、`#buffRow`、`#prompt` 交互提示、`#hotbar` 工具条、`#flowChip` 心流、`#bagPill` 背包、右下 `.hud-bottom-right` 桌面快捷键、`#joyZone` 虚拟摇杆、`.m-actions` 手机「跳/拾取」）→ `#startScreen` 开始界面 → `#panelOverlay` 面板 → `#modalMask` 弹窗 → `#flashMask/#fadeMask/#loadingMask/#toastLayer`。

- 开始界面：标题「金库大扫除」、副标「虚拟金库 · 增量解压」、开始 / 继续按钮、桌面键位提示与触屏提示两套（`.start-controls-touch` 只在 coarse pointer 显示）、底部一句「虚拟游戏币，纯娱乐 · 原创玩法与美术」。
- 面板：`openPanel('upgrades'|'prof'|'bonus'|'stats')`；移动端面板顶部是 `.panel-nav`（页签），面板本体 `.board` 内有 `.board-plaque` 标题、`.board-close` 关闭按钮、`.board-top`（标题 + 钱袋 + `.m-tools`）、`.board-body`。
- 弹窗：`openModal(html, handlers)`，按钮用 `data-mact` 分发。

## 6. 手机适配（踩过的坑，必须守住）

### 6.1 触屏手势（style.css 第 20–29 行）

```css
html, body { touch-action: manipulation; }        /* 绝不能写 none！ */
#gl, #hud, #startScreen, #floatLayer, #vignette, #flashMask, #fadeMask,
#loadingMask, #toastLayer, .rotate-hint, .ad-sim { touch-action: none; }   /* 只给游戏层 */
.panel-overlay, .modal-mask { touch-action: pan-y; }
.ucards, .prof-col, .board-body.stats-body, .bonus-body, .modal-card {
  touch-action: pan-y; -webkit-overflow-scrolling: touch; overscroll-behavior: contain; }
.utabs, .prof-tabs { touch-action: pan-x; -webkit-overflow-scrolling: touch; overscroll-behavior: contain; }
```

- **教训**：之前把 `html, body` 设成 `touch-action: none`，结果所有嵌套滚动区（升级列表、专精树、弹窗）在手机上手指滑不动。任何新加的滚动容器都要在 `pan-y` 规则里列上，并在 `@media` 里确认 `overflow-y: auto` 生效。
- 横屏锁：`<meta name="screen-orientation" content="landscape">` + `x5-orientation` + `#rotateHint` 竖屏遮罩（`orientationBlocked` 在 `__SHRED__` 上可查）。
- 安全区：面板用 `env(safe-area-inset-top/left/right)` 内边距。

### 6.2 手机升级面板（`@media (max-width: 960px), (pointer: coarse)`）

- 收起详情卡：`.udetail { display:none }`（卡片自身带名称/效果/等级/价格/购买按钮）。
- 顶栏工具条：`.m-tools`（`button.btn-auto.mini[data-act="autobuy"]`「自动购买：开/关」 + `input#hideMaxedM`「隐藏已满级」复选框，事件与桌面 `.ubar` 里的 `autobuy` / `#hideMaxed` 同一套 dispatch），`margin-left:auto; margin-right:56px` 给右上 44px 关闭按钮让位。桌面的 `.ubar` 在手机上隐藏，所以这些控制必须出现在 `.m-tools` 里。
- 列表：`.ucards { grid-template-columns: repeat(2, minmax(0,1fr)); }`；`@media (min-width:700px) and (max-width:960px) and (max-height:500px)` → 3 列（手机横屏通常落在这里）；`grid-auto-rows: max-content; align-content: start; overflow-y:auto; flex:1; min-height:0`（**grid 默认 row 拉伸会把卡片压扁/撑爆，必须写 `max-content`**）。
- 高度：`.board { height: calc(100dvh - 82px) }`、`.board-body { flex-direction: column }`、`.upanel-right { flex:1; min-height:0 }`（`min-height:0` 是让 flex 子项能收缩出滚动条的关键）。
- 按钮最小 44px（`.btn-m`、关闭按钮），小屏 `@media (max-height:480px)` 再压一档字号。
- 手机 HUD：左上 `#btnUpgradesM/#btnProfM/#btnBonusM` 三个椭圆按钮；右下「跳 / 拾取」；`#lockHint` 只在桌面显示；`@media (pointer: coarse)` 显示触屏文案、隐藏键盘提示。

### 6.3 适配验收（必须实测，不能推理）

- `t83_panel.py`：`Browser(844, 390, mobile=True)` → `openPanel('upgrades')` → 读 `#panelHost .ucards` 的 `getBoundingClientRect()`（必须 `height>100` 且在视口内、`scrollHeight > clientHeight` 才叫可滚）→ CDP `touch` 从卡片中部向上滑（`touchStart → touchMove×4 → touchEnd`）→ `scrollTop` 必须增加；`.m-tools`、`#hideMaxedM`、`#btnAutoM`、`.board-close` 的 rect 必须可见且不重叠；关掉面板后 `#btnBonusM`、`#btnProfM` 也测一遍。
- 真机/无头手机档都要看：`mobile=True` 走 tier 1；`?q=0` 是软渲染兜底。

### 6.4 安全区与手机 HUD 布局（真机反馈「上方空白太多 + 按钮挤在一起」后重排）

- **根因**：真机 webview 的 `env(safe-area-inset-top)`≈45px（状态栏）会把所有 `top` 锚定的 HUD 整体推下去 45px，而 `bottom` 锚定的不动 → 左上按钮列（3×44px 竖排≈150px）与「下一大奖」徽章、快捷栏（曾是 `bottom:176px`）在 360css 高的横屏上互相碾压；面板 `height: calc(100dvh - 82px)` 没扣安全区，底边溢出约 23px 被裁；顶部空白 = 状态栏 45 + padding 6 + nav 40 + 空隙。
- **规则 1：安全区变量化**。`style.css` 的 `:root` 定义 `--sat / --sab / --sal / --sar: env(safe-area-inset-*, 0px)`，全文只用 `var(--sat)` 等（替换掉散落各处的 `env()`，无头测试也能直接注入模拟安全区）。
- **规则 2：手机 HUD 分带，三带互不进入**（`@media (pointer: coarse), (max-width: 860px)`）：
  - 顶带（`top: calc(6px + var(--sat))` 起）：`.hud-top-left` 改 `flex-direction: row` 横排一行（覆盖桌面的竖排；`.hud-oval` 高 36、font 13），`.prize-chip` 移到按钮行正下方 `top: calc(48px + var(--sat))`；`.hud-top-right-m` 圆钮 40px、`.money-card` `top: calc(52px + var(--sat))`；中央 `.vault-pill` 收窄到 ≈168px（font 16），不能压到画面中央的机器牌；`.buff-row` `top: calc(42px + var(--sat))`，`.toast-layer` `top: calc(104px + var(--sat))`。
  - 下带：`.joy-zone` 122px `left:14 / bottom:12`（+ 安全区），`.hotbar` 抬到摇杆正上方 `bottom: calc(136px + var(--sab))`、slot 44px；右下 `.m-actions` 跳 56 / 拾取 86；`.bag-pill` bottom 10、`.prompt-pill` bottom 78。**所有 bottom/top 锚定都要带 `var(--sab)` / `var(--sat)`**。
  - 中带留给画面，不放常驻 HUD。
- **规则 3：手机面板贴顶**：`.panel-overlay { padding: var(--sat) var(--sar) var(--sab) var(--sal); justify-content: flex-start }`；`.panel-nav` 改成胶囊页签条并 `margin-bottom: -15px` 压住 `.board` 上沿（选中页签黄底深字），手机上 `.board-plaque { display:none }`（否则黄色标题牌被压/裁）；`.board-close` 42px `top: -13`，`.utab` 48×38；`.panel-host { flex:1; min-height:0; align-items:stretch; padding:0 6px 2px }`，`.board { height:auto; min-height:0; max-height:none; padding:22px 9px 8px }` 被 flex 拉伸一路铺到屏幕底。`.board.bonus-board { align-self:flex-start; max-height:100% }`（福利内容短时不拉伸）。**注意后文还有一条旧的 `@media` 里写着 `max-height: calc(100dvh - 82px)`，要一起改掉，否则后者覆盖前者。**
- **规则 4：专精面板**：`.prof-top { height:0 }`、`.prof-tip` 隐藏、`.points-pill` 绝对定位钉右上（top 12 / right 56，给关闭钮让位）、`.prof-tabs { margin-top:0 }`、`.prof-info { min-height:28px }`。
- **实测（808×360，sat=45）**：HUD 全元素两两无重叠且在安全区内；页签条中心正好压在 board 上沿（Δ=0）；board y=62 / h=296（原约 113 起还被裁 23px），升级卡片区 179px、专精节点树 184px。740×320、844×390（刘海左右 47 / 底部 21）、915×412、桌面 1440×900 全过。
- **验收脚本**：`t85_mobile_layout.py`（多机型 + 注入安全区：HUD 两两重叠审计、面板越界、页签贴合 Δ、触摸滑动）、`t86_mobile_touch.py`（真实触摸：点开始 → 按钮开面板 → 页签切专精 → 点节点学习 → 点卡升级 → 点 X 关闭 → 摇杆移动 → 按住拾取 → 暂停）。
- **测试坑**：headless 下 CSS 动画（boardIn 等）不出帧不推进，量 rect 前必须 `document.getAnimations().forEach(a => a.finish())`，否则会量到「board 高 360 / y 37」这种起始缩放伪影；触摸动作按钮（拾取）按住时置的是 `touchUsing`，不是 `usingMouse`。

## 7. 商店素材的画面口径（与 `taptap-release.md` 配套）

- 商店图/宣传片必须反映**真实画面**（tier 2 实机截图或 Remotion 里用同一套 art.js 贴图 + 同一套场景），不得过度美化、不得出现其他宣传文字（除游戏名）、不得出现游戏图标、不得出现实物手机、不得出现真人。
- 禁止出现「SHRED A BILLION」或任何第三方 IP/平台 Logo、不写「同人/致敬」。
- 全中文简体；不出现真实货币符号与单位。
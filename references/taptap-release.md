# TapTap 上架与提审规范（《金库大扫除》）

> 先读技能：`C:\Users\lenovo\.agents\skills\taptap-cli\SKILL.md`、`taptap-app-edit\SKILL.md`（+ `references\app-edit-fields-and-packages.md`、`app-edit-audit-and-history.md`）、`taptap-package-management\references\h5-directory-upload.md`、`taptap-materials\SKILL.md`、`taptap-qualification\SKILL.md`。**每次调用 CLI 前都要重读，不要凭本文件复刻参数。**

## 1. 身份与现状（2026-12-30）

| 项 | 值 |
| --- | --- |
| 厂商 dev_id | `591747`（NoctisGame） |
| 应用 app_id | `1236880`「金库大扫除」 |
| miniapp_id | `tapmcm5huao24etuhy` |
| 平台 | `app_platforms = ["MOBILE","PC_OFFICIAL"]`；region_flag：Android=4 / iOS=0 / PC=4 |
| 线上版本 | `V-20261230`（version_id 1642992，已发布，主包 = 旧 H5 `1061166`） |
| 待提审草稿 | `V-20261230-1`（version_id 1648501）主包已换绑到新 H5 **`1068583`**（h5PackageId 425620 / artifactId 481530，322,680 字节） |
| 广告位 | 横屏 `1065044`（**已选**）/ 竖屏 `1065042`；`miniapp_ad_enabled = true` |
| 预检状态 | `prepare-review-snapshot` ok（changes=[]）；`precheck-review` `preaudit_status=passed`、blockers=[]、warnings=[] |
| 提审参数 | `dev4\taptap\review-release.json` = `{"release_schedule":{"kind":"immediate"}}`；提审 dry-run 已用幂等键 `submit-fix-20261230` 验证过 |

**最终提审留给用户本人**（记忆偏好 `mem://preference/p1_AQC9z5MMTlQ`）：我们只准备到「预检通过 + 给出可复制的提审命令」。

```powershell
# 用户本人执行（在 dev4\taptap 目录下；PowerShell 里 --data 参数要加引号）
taptap-cli app submit-review --app-id 1236880 --dev-id 591747 --data '@.\review-release.json' --idempotency-key submit-fix-20261230 --yes
```

## 2. 素材清单（均已上传，文件在 `dev4\taptap\assets\`）

| 素材 | 文件 | 规格 / 状态 |
| --- | --- | --- |
| 游戏图标 | `icon_1024.png` | 1024×1024，直角方图，不透明底；不得白底/黑底/透明底/默认图标 |
| 16:9 宣传图 | `promo_16x9_1920x1080.png` | 1920×1080，≤4MB，必须有清晰游戏名，**除游戏名外不加任何文字**；4:3 裁切上下各约 108px 不要放标题；不得出现游戏图标/实物手机/真人 |
| PC LOGO | `logo_1280.png` | 宽 1280（或高 720 亦可），透明底，png，≤4MB |
| PC 横封面 | `pc_cover_h_460x215.png` | 460×215，≤3MB；只放 LOGO + 游戏名，**无其他宣传文字、无游戏图标**（机审曾因「出现游戏图标」不过） |
| PC 竖封面 | `pc_cover_v_600x900.png` | 600×900，≤3MB；同上，机审通过（`preaudit_status=passed`）改为纯字标版 |
| 实机截图 7 张 | `01_start.png` `02_hall.png` `03_grab.png` `04_feed.png` `05_upgrades.png` `06_overview.png` `07_gold_vault.png` | 1920×1080，tier 2 实机画面 |
| 30 秒实机录屏 | `dev4\taptap\gameplay_demo_1080p.mp4` | 1920×1080，30s（videoId 6401909） |
| 36 秒宣传片 | `dev4\promo\out\vault_cleanup_trailer_1080p.mp4` | 1920×1080 / 30fps / H.264 无音轨（videoId 6401987，`promotion_material_type=TRAILER`） |
| 缩小预览 | `gen_icon.png` / `gen_promo.png` / `gen_vert.png` / `contact_sheet.png` | 生成中间稿，不要误传 |

- 规则来源：`dev4\taptap\STORE_ART_BRIEF.md`（官方物料要求摘录 + 红线）。核心红线：简体中文；不得出现 ¥ $ € 等真实货币符号、真实钞票、第三方游戏名/IP/平台 Logo；不得有「同人/致敬」、充值/提现/赚钱等诱导文案；不得出现游戏图标（在宣传图/封面里）。
- 素材上传经验：先 `upload` 拿 `img-tc.tapimg.com/...` URL，再走 `save-changes` 把 URL 写进字段（**上传成功 ≠ 字段写入成功**，写完读回确认）。脚本 `dev4\taptap\upload_assets.ps1`、`build_store_changes.ps1`、`final_readback.ps1` 可参考。
- 商店文案字段：short_desc / description / developer words / recommendation 等，全中文，口径与游戏一致（一亿张金库券、大奖池 35%）。
- 视频：传完要等转码；`check_trailer_sheet.jpg` / `check_v3_sheet.jpg` 是抽帧拼图，用来复核视频封面与内容。

## 3. 资质（已完成 / 未办）

- 已完成：隐私「不处理个人信息」`approved`（audit_id 54923）；AI 声明「未接入」`approved`；适龄提示 12+ `approved`。
- 未办但均为 optional（不阻塞）：版号、ICP（`filing=missing`，可选）、防沉迷、软著、授权书、安全评估；`release_intent` 未保存（提审时一起处理）。敏感资质（版号/软著等）提交入口只在开发者后台，需要用户本人操作。
- 流程见 `taptap-qualification\SKILL.md` 的 references（qualification-analysis / qualification-draft / qualification-materials / qualification-lifecycle / material-handoff-resume）。

## 4. 一次「更新线上 H5 包」的标准链路（每步先 dry-run 再 --yes）

```powershell
Set-Location -LiteralPath 'C:\Users\lenovo\Doubao\chats\2026-12-29\new-chat-1\dev4'   # 上传目录必须在 cwd 内

# 1) 上传新 H5 包（目录为 dist_taptap，必须有根级 index.html；横版必须显式 --screen-orientation 0）
taptap-cli upload-h5-package dist_taptap --dev-id 591747 --app-id 1236880 --screen-orientation 0 --idempotency-key h5-fix-<日期> --dry-run
taptap-cli upload-h5-package dist_taptap --dev-id 591747 --app-id 1236880 --screen-orientation 0 --idempotency-key h5-fix-<日期> --yes
#    → 记下返回的 h5VersionId 和 nextCommand

# 2) 读包体槽位（expected 的权威来源；不要信缓存/旧文件）
taptap-cli app list-packages --app-id 1236880 --dev-id 591747 --data '{"package_types":["h5"]}'

# 3) 没有草稿才建草稿（有草稿直接复用，不要重复 create-draft）
taptap-cli app create-draft --app-id 1236880 --dev-id 591747 --data '{}' --idempotency-key draft-<日期> --dry-run   # 见 taptap-app-edit 最新参数
taptap-cli app create-draft ... --yes     # 建完再跑一次 list-packages，因为 expected 变了

# 4) 换绑主包位（package-selection.json，expected 必须原样取自上面同一次 list-packages）
#    {"expected":{"kind":"h5","h5_version_id":"<线上旧包id>"},"package":{"id":"<新h5VersionId>","type":"h5"}, ...}
taptap-cli app select-package --app-id 1236880 --dev-id 591747 --data @package-selection-fix.json --idempotency-key select-fix-<日期> --dry-run
taptap-cli app select-package ... --yes
#    写后读回：list-packages 看 package_slots.main 是否已指向新包

# 5) 就绪检查 → 预检
taptap-cli app +readiness --app-id 1236880 --dev-id 591747 --json
taptap-cli app prepare-review-snapshot --app-id 1236880 --dev-id 591747
taptap-cli app precheck-review --app-id 1236880 --dev-id 591747 --data @.\taptap\review-release.json

# 6) 把 precheck 结果（blockers/warnings/preaudit_status）告诉用户，并给出第 1 节的 submit-review 命令——由用户自己点。
```

- 草稿里已经通过 `save-changes` 保存的字段（图标、宣传图、截图、视频、广告位、平台开关）在新建草稿时**要核对是否继承**；本次经验：换绑只动包体槽位，商店素材等字段沿用草稿即可，预检通过即代表齐全。
- 对同一个 app：`save-changes` 每批 ≤10 个 change；每个 change 的 `expected` 用 `+readiness` / 读回拿到的当前值。
- `prepare-review-snapshot` 之后不要乱动草稿，否则要重跑 snapshot + precheck。
- 上传新包后网页版也要同步：`lark-cli html +publish --file-path ./金库大扫除.html --app-id app_17mya5q3d70`（在项目根目录执行）。

## 5. 常见坑

- `taptap-cli app get-version` 的参数是 `version` 不是 `version_id`：`--data '{"app_id":"1236880","version":"V-20261230-1"}'`（以 taptap-cli skill 文档为准）。
- PowerShell 里 `--data '@.\x.json'` 必须用单引号包住 `@`；`--data` 的文件路径必须在当前工作目录内（不能 `..\`）。
- `upload-h5-package` 的目录参数是相对路径 `dist_taptap`（cwd = `dev4`），不是 `dev4\dist_taptap`。
- 每次写操作换新的幂等键（`<动作>-<日期>`），同一意图重试沿用同一个键；`select-package` 失败后要先重新 `list-packages` 拿最新 `expected` 再试（不要用过期的 expected 硬重试）。
- `list-packages` 才是槽位的权威；`package-selection` 文件的 `expected` 必须来自同一次 `list-packages`。
- 平台字段变更（如广告位选择、`miniapp_ad_enabled`、平台开关、地区 flag）走 `save-changes`，改完读回；本次广告位选择结果在 `changes-ad-on.json`、平台在 `changes-ios-open.json`、封面在 `changes-covers-v2.json`、视频在 `changes-trailer.json`。
- 最终提审前确认：H5 包与网页版同源（同一次 build 产物）；素材（截图/录屏/宣传片）出自或对应当前画面；旧构建的素材若与新画面有差，要明说并问用户是否重录。
- 不要重复上传同一个包：先 `list-packages` 看有没有已经传好的新包 id。
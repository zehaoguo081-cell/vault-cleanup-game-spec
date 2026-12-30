# vault-cleanup-game-spec · 《金库大扫除》游戏规范 Skill

把《金库大扫除》（H5 3D 第一人称增量解压小游戏）从立项到上架的全过程，沉淀成一份可被 AI Agent（豆包 / Claude 等支持 Skills 的环境）直接复用的项目规范手册。

- **什么时候用**：只要要改这个项目的代码、数值、钞票堆、美术、手机 UI、广告、测试脚本或 TapTap 上架素材，先读 [`SKILL.md`](./SKILL.md)，按里面的路由表进入对应分册。
- **主文件**：`SKILL.md` —— 10 条不可违反的红线、分册路由表、标准改动流程、踩坑速查。
- **配套项目仓库**：[vault-cleanup](https://github.com/zehaoguo081-cell/vault-cleanup)（游戏源码 + 可玩单文件）

## 目录

| 文件 | 内容 |
| --- | --- |
| `SKILL.md` | 主入口：项目基线、红线、路由表、标准改动流程、用户工作方式、踩坑速查 |
| `references/engineering.md` | 源码结构、`build.js` 拼接规则、补丁脚本约定、存档字段、`__SHRED__` 调试 API |
| `references/gameplay-economy.md` | 核心循环、四种工具参数、背包投料、大奖池（固定 35%）、升级/专精内容、里程碑实测、激励广告档位与 `ads.js` 契约 |
| `references/money-pile.md` | 体积守恒钞票堆 v2：高度场 / 单张体积 / 原位补位 / 清空露钢板 / 宝箱埋藏与露出 / 审计验收 |
| `references/art-ui.md` | 美术方向、调色板、`art.js` 贴图键、金库券票面红线、HUD 结构、手机面板与 `touch-action` 规则 |
| `references/testing.md` | Edge 无头 harness、页面内 eval 片段、测试脚本索引、每轮验收清单、性能与进程卫生 |
| `references/taptap-release.md` | TapTap 草稿 / 换绑 / 预检 / 提审链路、素材规格清单、资质状态、常见报错 |
| `references/trailer.md` | 30s 实机录屏做法、Remotion + three.js 宣传片规格与渲染命令 |

## 安装

把整个目录放进任意 Skills 根目录，例如工作区的 `.user_skills/`：

```powershell
Copy-Item -Recurse vault-cleanup-game-spec "<workspace>\.user_skills\vault-cleanup-game-spec"
```

之后支持 Skills 的 Agent 在涉及本项目的任务里会自动加载 `SKILL.md`。

## 说明

- 文档里出现的 app id、厂商 id、包体版本号等为发布流程的上下文记录，接口调用参数以各平台当前文档为准。
- 本仓库未附带开源许可证（默认保留所有权利），欢迎参考交流，转载请注明出处。
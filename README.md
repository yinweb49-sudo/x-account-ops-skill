# X Account Ops Skill（X 账号增长运营副驾驶）

一套遵循 [Agent Skills 开放标准（agentskills.io）](https://agentskills.io) 封装的 X（原 Twitter）账号从 0 到 1 起号与长期增长实操 Skill，可一键安装到 **Antigravity、Claude Code、Codex、Cursor、Windsurf、GitHub Copilot、Gemini CLI** 等主流 AI Agent 中直接调用。

> **定位原则**：本 Skill 不是“全自动发帖/刷评机器人”，而是**带质检门禁的运营副驾驶**。AI 负责定位引导、主页装修、冷启动策划、赛道拓词、素材双维打分、短推/长文/自引用起草、周复盘诊断与 8 条封号红线拦截；真实实证数据、最终观点拍板、干净环境发布与真人评论互动始终由账号本人把控。

---

## 核心能力（7 大工作流 + 5 项发布前强制质检）

1. **起号基建与主页装修**：定位三问定“树干”主线、160 字四要素 Bio（含 Emoji 分行与 Location 展位复用）、Banner 核心大字、蓝 V（Premium）网页端省钱与防重审避坑、3～5 天养号与 0～5000 粉防跑偏拦截。
2. **0→1 冷启动双路线策划**：
   * 路线一：「王炸自我介绍帖」高密度打磨与借势转发 SOP；
   * 路线二：零人脉「交付式冷启动」三枪→四弹精确时间轴与无代码硬通货替代库。
3. **日常短推与长文（X Articles）写作系统**：短推“三连单行击打 + 短段空行（≤3 行）+ 4 大爆款句式”、长文 6 类高收藏选题 + 5 件套包装（外层导语/标题/封面大字/前 100 字前言/结尾真问题收口）+ 去 AI 味清扫词库。
4. **「母体长文 + 自引用泵血」流量飞轮**：围绕核心长文轮换 4 种高价值泵血打法（新案例验证 / 读者交作业 / 趣味反差 / 痛点答疑），按总发帖量 15%～20% 量化排期。
5. **选题流水线与双维打分**：AI 赛道拓词、小红书图文识图提炼、双私密 List 搭建、按“素材实用价值 + 赛道对口度”双维打分（≥8 分优先）与 4 状态流转。
6. **发布节奏、高质量互动与每周 15 分钟复盘**：Author Diversity 防连发（间隔 ≥2～3h）、满 2～4 周后以 `Active times` 热力图动态覆盖通用时段、每日 5～10 条增量评论切入角度、4 指标周复盘与 `<2000` 浏览扑街帖砍偏诊断。
7. **变现规划、8 条封号红线体检与 30 天行动清单**：覆盖原创奖励门槛、商单 3 条铁律、Affiliate 联盟返佣、自有业务承接，以及发布前强制 5 项硬质检门禁。

---

## 一键安装到各大 AI

### 方式一：通用一行命令（推荐，自动适配 Claude Code / Codex / Cursor / Antigravity 等 70+ AI）

```bash
npx skills add yinweb49-sudo/x-account-ops-skill
```

如需全局安装（所有项目可用）或指定某个 AI：

```bash
# 全局安装
npx skills add yinweb49-sudo/x-account-ops-skill -g

# 仅安装到指定 Agent（示例：cursor / claude-code / codex）
npx skills add yinweb49-sudo/x-account-ops-skill -a cursor -g
```

### 方式二：Claude Code 插件市场安装

在 Claude Code 会话中依次执行：

```text
/plugin marketplace add yinweb49-sudo/x-account-ops-skill
/plugin install x-account-ops@x-account-ops-marketplace
```

### 方式三：手动复制到本机全局目录（Antigravity / Codex / Claude Code / Cursor）

克隆仓库后，将 `skills/x-account-ops` 整个文件夹复制到对应工具的全局 Skills 目录即可：

* **Antigravity / Codex / 通用标准**：`~/.agents/skills/x-account-ops/`
* **Claude Code**：`~/.claude/skills/x-account-ops/`
* **Cursor**：`~/.cursor/skills/x-account-ops/`

---

## 目录结构

```text
x-account-ops-skill/
├── README.md                                  # 项目说明与全平台安装指南
├── LICENSE                                    # 开源协议
├── plugin.json                                # Antigravity 插件清单
├── .claude-plugin/
│   └── marketplace.json                       # Claude Code 插件市场清单
├── skills/
│   └── x-account-ops/                         # ★ 核心通用 Skill（agentskills.io 标准）
│       ├── SKILL.md                           # 主控总纲：触发路由、人机红线与 5 项质检门禁
│       ├── references/                        # 6 份按需加载的分场景参考手册
│       │   ├── 01-account-foundation.md       # 底层认知、主页装修、蓝 V、养号与定主线
│       │   ├── 02-cold-start-playbooks.md     # 0→1 冷启动双路线与三枪法
│       │   ├── 03-content-writing-system.md   # 短推、长文与自引用泵血飞轮
│       │   ├── 04-sourcing-rhythm-review.md   # 选题流水线、排期互动与周复盘
│       │   ├── 05-monetization-redlines.md    # 4 条变现路径与 8 条封号红线
│       │   └── 06-30day-roadmap.md            # 30 天从 0 起号分周行动清单
│       └── assets/                            # 3 份可直接复制使用的个人运营空白表模板
│           ├── account-profile.template.md    # 个人账号档案模板
│           ├── topic-bank.template.md         # 分系列选题素材库与双维打分表模板
│           └── weekly-review.template.md      # 每周 15 分钟复盘记录表模板
└── docs/
    └── 2026-12-04-X运营焚诀全量提炼手册.md      # 面向人类阅读的完整提炼参考手册
```

---

## 快速开场指令示例

安装完成后，在任意 AI 对话中直接发送：

1. **建档与主页装修**：「用 `x-account-ops` 技能，按定位三问一步步访谈我，帮我生成《账号档案》和四要素 Bio / Banner 方案。」
2. **冷启动策划**：「读一下我的《账号档案》，帮我判断更适合走王炸自介帖还是交付式冷启动，给出第一周排期和初稿。」
3. **写日常短推**：「这是我今天实测的真实案例和数据（粘贴素材），请用 `x-account-ops` 按短推排版和爆款句式写 2 个版本，并走完 5 项质检。」
4. **每周 15 分钟复盘**：「这是我本周发帖的曝光、点赞、收藏、主页访问和涨粉数据，请按 4 指标帮我诊断，标出下周要加码和砍掉的方向。」

---

## 来源说明与致谢

本 Skill 的核心方法论、数据框架与实操规范系统整理自 **夏木GROW（`@Tanghulu188`）** 于 2026 年 12 月 3 日发布的公开实战长文《0 粉丝起号，30 天 510 万曝光、涨粉 1.1 万：这是一份直接能抄的 X 运营焚诀》（[原帖链接](https://x.com/Tanghulu188/status/2128449689263673346)），以及原文中引用的鱼总（`@AI_Jasonyu`）、动物园园长（`@weiyux2021`）、木马人等创作者验证过的运营经验。

特此向原作者及圈内分享者致谢。本仓库仅供学习与个人账号合规运营提效使用，请严格遵守原创与平台合规底线，切勿用于搬运洗稿或自动化刷评脚本。

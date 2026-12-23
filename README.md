# Plan & Verify · 规划拆包与验收

一个面向 **Antigravity** 的纯架构师侧插件：用极少高阶模型额度完成**需求澄清、精细拆包、不可改验收裁判编写、熔断救场与独立终验**，把占 80%–90% 消耗的代码实现、反复跑测与留档工作委派给任意低成本、高速的外部执行器（完全执行器无关，外部执行器无需安装任何插件）。

## 为什么做这个插件

- **节约高阶额度**：只在最吃推理深度的两头（前头定契约与裁判 + 后头终验审计）使用高阶模型；
- **放大低成本执行器战力**：高速低成本模型非常吃提示词与契约精度——本插件强制输出零歧义规格书 `TASK.md` 与可运行、不可修改的验收脚本，显著降低跑偏和返工率；
- **全链路可倒查（无日期分组编号）**：以**任务组（`Group ID`）+ 任务编号（`Task ID`）+ `Base Commit`** 贯穿规格、补丁、交付报告与 `.tasks/INDEX.md` 全局索引；同一天做多套需求就是多个独立任务组，每组锚定一个 `Base Commit`，随时按 `G001`、`G001-T02` 或提交哈希秒级倒查；
- **零常驻上下文消耗**：插件内仅包含 3 个按需加载的 Skill（不含常驻 `rules/AGENTS.md`），平时几乎零 Token 开销。

## 内置 3 个 Skill

| Skill | 触发阶段 | 核心职责 |
|---|---|---|
| `plan-split` | **1. 立项与拆包** | 实查仓库现状与当前 `Base Commit` → 对齐歧义 → 分配递进 `Group ID` / `Task ID` → 拆出 1~N 个 `TASK.md` 与不可改验收脚本 `verify_*` → 登记 `.tasks/INDEX.md` → 输出可复制给执行器的极简派发话术 |
| `rescue-patch` | **2. 熔断救场** *(按需)* | 按 `Task ID` 从 `.tasks/INDEX.md` 定点定位 → 吃进执行器的交接卡或报错日志 → 最小额度定位根因 → 产出定向修正包 `PATCH.md` 与 1 句续跑提示词并更新索引 |
| `verify-audit` | **3. 独立终验与倒查** | 按 `Task ID` / `Group ID` / `Base Commit` 定位任务 → 核对 `Base Commit` 与不可改护栏零 diff → 独立复跑验收裁判与既有测试 → 抽审核心 `git diff` 与交付报告 → 给出 PASS / REWORK 裁决并回写 `.tasks/INDEX.md` |

## 任务组与 Task ID 规范（不用日期）

- **`Group ID`**：仓库内单调递增的 3 位分组编号，如 `G001`、`G002`、`G003`（不带日期；一天规划五套需求即五组，互不干扰）；
- **`Base Commit`**：每个任务组锚定一个 Git 基线短哈希（`git rev-parse --short HEAD`），确保每组改动都有清晰起点；
- **`Task ID`**：`<Group ID>-T<NN>`，如 `G001-T01`、`G001-T02`（单任务组同样使用 `G001-T01`，格式完全统一）；
- **全局倒查入口**：`.tasks/INDEX.md` 记录全部任务组与任务明细（含 `Group ID`、`Task ID`、`Base Commit`、路径、状态、终验结论与落库提交）。外部执行器可在自己的任务账本和 `delivery_report.md` 中直接沿用同一套 `Group ID` 与 `Task ID`，实现跨工具 1:1 倒查。

## 标准交接目录约定

在任意目标项目仓库内统一使用 `.tasks/` 作为单向交接区（建议在目标项目 `.gitignore` 中忽略 `.tasks/`，按需也可入库）：

```text
<目标项目>/
└── .tasks/
    ├── INDEX.md                              # 全局任务组与任务总索引（倒查入口，只增改状态不删历史）
    └── <GroupID>-<group-slug>/               # 如 G001-ledger-v2/（一组对应一个 Base Commit）
        ├── MANIFEST.md                       # 多任务组时生成：串/并行顺序、依赖拓扑与 Base Commit
        └── <TaskID>-<task-slug>/             # 如 G001-T01-migrations/
            ├── TASK.md                       # Antigravity 产出：含 Group/Task ID 元数据、契约、护栏与验收命令（执行器只读）
            ├── verify_<slug>.*               # Antigravity 产出（推荐）：不可改验收裁判（执行器只读）
            ├── PATCH.md                      # 仅熔断救场时产出：根因与定向修正指令
            └── delivery_report.md            # 执行器产出：须携带 Group ID / Task ID / Base Commit、实测结果与回滚方式
```

## 安装与启用（本机）

克隆本仓库后，软链（或复制）到 Antigravity 全局插件目录即可自动加载（无需重启，下一轮生效）：

```bash
git clone git@github.com:744855705/plan-and-verify.git ~/plan-and-verify
ln -s ~/plan-and-verify ~/.gemini/config/plugins/plan-and-verify
```

随后可在 Antigravity 的 **Customizations** 面板中查看卡片并随时一键启停。

## 常用口令

- **立项拆包**：`帮我拆解这个需求，按新任务组产出高精度 TASK.md、不可改验收脚本和可复制派发提示词。`
- **熔断救场**：`外部执行器在 G001-T02 触发熔断，这是它的交接卡/报错：... 帮我定位根因并出 PATCH.md。`
- **独立终验**：`外部执行器已完成 G001-T02（或整组 G001），帮我独立复跑验收、核对护栏与核心 diff。`
- **任务倒查**：`倒查一下 G001 或 G001-T02 的任务记录、Base Commit 和验收状态。`

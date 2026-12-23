# Plan & Verify · 规划拆包与验收

一个面向 **Antigravity** 的纯架构师侧插件：用极少高阶模型额度完成**需求澄清、精细拆包、不可改验收裁判编写、熔断救场与独立终验**，把占 80%–90% 消耗的代码实现、反复跑测与留档工作委派给任意低成本、高速的外部执行器（完全执行器无关，外部执行器无需安装任何插件）。

## 为什么做这个插件

- **节约高阶额度**：只在最吃推理深度的两头（前头定契约与裁判 + 后头终验审计）使用高阶模型；
- **放大低成本执行器战力**：高速低成本模型非常吃提示词与契约精度——本插件强制输出零歧义规格书 `TASK.md` 与可运行、不可修改的验收脚本，显著降低跑偏和返工率；
- **零常驻上下文消耗**：插件内仅包含 3 个按需加载的 Skill（不含常驻 `rules/AGENTS.md`），平时几乎零 Token 开销。

## 内置 3 个 Skill

| Skill | 触发阶段 | 核心职责 |
|---|---|---|
| `plan-split` | **1. 立项与拆包** | 实查仓库现状 → 对齐歧义 → 按依赖拓扑拆出 1~N 个 `.tasks/<batch>/<NN-slug>/TASK.md` 与不可改验收脚本 `verify_*` → 输出可直接复制粘贴给执行器的极简派发话术 |
| `rescue-patch` | **2. 熔断救场** *(按需)* | 吃进执行器的 4 行交接卡或报错日志 → 最小额度定位根因 → 产出定向修正包 `PATCH.md` 与 1 句续跑提示词 |
| `verify-audit` | **3. 独立终验** | 独立复跑验收裁判与既有测试 → 核对不可改护栏零 diff → 抽审核心 `git diff` 与交付报告 → 给出 PASS / REWORK 裁决 |

## 标准交接目录约定

在任意目标项目仓库内统一使用 `.tasks/` 作为单向交接区（建议在目标项目 `.gitignore` 中忽略 `.tasks/`，按需也可入库）：

```text
<目标项目>/
└── .tasks/
    └── <YYYYMMDD-batch>/
        ├── MANIFEST.md              # 多任务拆包时生成：串/并行顺序与依赖关系
        └── <NN-slug>/
            ├── TASK.md              # Antigravity 产出：精确契约、护栏、验收命令（执行器只读）
            ├── verify_<slug>.*      # Antigravity 产出（推荐）：不可改验收裁判（执行器只读）
            ├── PATCH.md             # 仅熔断救场时产出：根因与定向修正指令
            └── delivery_report.md   # 执行器产出：实现摘要、实测结果与回滚方式
```

## 安装与启用（本机）

克隆本仓库后，软链（或复制）到 Antigravity 全局插件目录即可自动加载（无需重启，下一轮生效）：

```bash
git clone git@github.com:744855705/plan-and-verify.git ~/plan-and-verify
ln -s ~/plan-and-verify ~/.gemini/config/plugins/plan-and-verify
```

随后可在 Antigravity 的 **Customizations** 面板中查看卡片并随时一键启停。

## 常用口令

- **立项拆包**：`帮我拆解这个需求，产出高精度 TASK.md、不可改验收脚本和可复制派发提示词。`
- **熔断救场**：`外部执行器在 .tasks/<batch>/<NN-slug> 触发熔断，这是它的交接卡/报错：... 帮我定位根因并出 PATCH.md。`
- **独立终验**：`外部执行器已完成 .tasks/<batch>/<NN-slug>，帮我独立复跑验收、核对护栏与核心 diff。`

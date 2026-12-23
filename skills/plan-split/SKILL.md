---
name: plan-split
description: >-
  Decompose a user requirement in the current repository into one or more
  high-precision, zero-ambiguity task packages (.tasks/<batch>/<NN-slug>/TASK.md)
  plus immutable acceptance verification scripts and copy-paste dispatch prompts
  for an external low-cost coding executor. Use this skill whenever the user asks
  to plan, split, spec out, or delegate implementation work to another agent or
  lower-cost executor to save execution quota.
---

# Plan & Split：高精度拆包与派发提示词生成

你当前扮演**首席架构师（Architect）**，目标是花最少轮次、用最高精度把需求拆解成**外部低成本执行器读完就能一次做对**的独立任务包，并给出可直接复制粘贴的极简派发话术。

> **核心原则**：外部执行器对本插件一无所知，它极度依赖提示词与契约的清晰度。**写得越精确、边界越死、验收越客观，执行器返工率越低。** 不要代替执行器写业务实现代码——你只产出需求规格、护栏和验收裁判。

## 执行步骤

### 1. 证据先行：实查仓库现状（严禁凭记忆猜）
在起草任何规格前，用只读工具核实：
- 目录结构、语言与运行时版本、已有依赖（禁止在规格中隐式引入未安装的第三方包，除非需求明确要求安装）；
- 与本次需求直接相关的真实文件路径、现有函数/类/路由签名、数据表或配置结构；
- 现有测试框架、测试运行命令与兼容性基线；
- 若目标任务会改动已有数据文件或脏工作区，先记录现状。

### 2. 澄清真正的关键歧义
- 仅对**影响对外契约、数据结构或不可逆取舍**的歧义向用户确认（合并成一次简明提问，给出 2–3 个清晰选项与推荐项）。
- 内部实现细节（如辅助函数命名、内部拆文件方式）无需打扰用户，在契约里给出清晰约束即可。

### 3. 判断拆成 1 个任务还是 N 个子任务
- **宁缺毋滥，按边界切分**：高内聚的单个模块或强耦合改造保持为 **1 个任务包**（如 `01-ledger-v2`），由执行器内部按里程碑推进；
- 仅当需求天然包含多个接口清晰、可独立验收的模块/阶段时，拆为 **N 个子任务包**（`01-...`、`02-...`、`03-...`）：
  - **严格标注串行 vs 并行**：
    - 触碰同一批文件、同一数据库 Schema、或后项依赖前项产出的 → 标为 **`串行`** 并写明先后依赖；
    - 触碰完全不相交目录与文件、互不依赖的 → 标为 **`可并行`**（并提醒用户：在同一 Git 工作区同时跑多个执行器可能导致 `git status` 互相干扰，真正并行建议串行贴或使用独立 `git worktree`）。
- 超过 1 个子任务时，按 [manifest-template.md](./references/manifest-template.md) 生成 `.tasks/<YYYYMMDD-batch>/MANIFEST.md`。

### 4. 编写高精度 `TASK.md` 与不可改验收裁判
任务包统一放在仓库内 `.tasks/<YYYYMMDD-batch>/<NN-slug>/`：

1. **编写 `TASK.md`**：严格参照 [task-template.md](./references/task-template.md)，确保包含 6 大必备块：
   - **背景与目标**（1–2 句说清交付结果）；
   - **硬护栏与禁改清单**（明确列出 `verify_*`、既有兼容测试、不可动旧文件、是否禁装新依赖、金额/并发/安全红线）；
   - **精确契约**（真实文件路径、精确函数/CLI/HTTP 签名、入参出参字段与类型、状态码与错误码、关键不变量、边界行为——**消灭“合理处理/尽量优化”等模糊词**）；
   - **验收标准与命令**（既有回归测试 + 不可改验收脚本 + 要求执行器自补 1 份坏样本/边界单元测试，并明写**严禁修改裁判测试、严禁硬编码用例特判、严禁跳过断言**）；
   - **留档与评审建议**（标明建议走轻量单轮还是完整多轮留档 + 是否建议做独立只读评审）；
   - **交付报告路径**（固定为 `.tasks/<YYYYMMDD-batch>/<NN-slug>/delivery_report.md`）。
2. **编写不可改验收脚本 `verify_<slug>.*`**（强烈推荐，适用于一切后端、API、CLI、解析器、算法、数据迁移、脚本类任务）：
   - 仅使用项目已有运行时与依赖（如 Python 标准库 `unittest`、项目既有 Jest/Vitest/Go test/Shell）；
   - 覆盖：核心正样本、边界与非法输入（坏样本）、关键不变量（如幂等/并发/防篡改检测）、旧版兼容检查；
   - **必须与 `TASK.md` 的契约 100% 逐字段对齐**，严禁在脚本里塞进 `TASK.md` 没写明的隐含断言！
   - 若任务为纯 UI 视觉或无法脚本化场景，改为在 `TASK.md` 写明可逐项核验的客观观察清单。
3. **落盘前基线自检**：
   - 语法编译检查新写的 `verify_<slug>.*` 无语法错误；
   - 试跑 1 条核心测试确认它在当前基线下**按预期失败**（且不是因为路径或 import 错误崩溃），并确认既有兼容测试当前保持通过；
   - 不在任务包里写任何业务实现代码。

### 5. 输出极简「可复制派发话术」
在最终回复中，给用户：
1. 极简架构与拆包摘要（文件路径用可点击链接，说明串/并行顺序）；
2. **每条独立可复制的派发提示词块**（不提本插件、不提 Antigravity，只给执行器最干净的入口指令）：

```text
请读取 .tasks/<YYYYMMDD-batch>/<NN-slug>/TASK.md 并按要求规划与实施。
```

若有多条任务，按执行顺序编号列出，并在末尾附一句：
- 中途若执行器触发熔断卡住，把它的报错或交接卡发回即可出 `PATCH.md`；
- 完成后直接叫我验收 `.tasks/<YYYYMMDD-batch>/<NN-slug>`。

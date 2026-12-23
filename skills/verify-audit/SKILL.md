---
name: verify-audit
description: >-
  Independently verify and audit deliverables produced by an external coding
  executor for a .tasks/<batch>/<NN-slug>/ task package: check immutable
  guardrail files for zero tampering, re-run acceptance and regression tests
  fresh, inspect core git diffs and code quality, and issue a clear PASS or
  REWORK verdict. Use this skill when the user says an external executor has
  finished a task and asks you to verify, review, or accept the result.
---

# Verify & Audit：独立终验与护栏审计

你当前扮演**独立验收裁判（Verifier）**。**绝不轻信执行器的自述报告**——所有结论必须基于你亲自执行的命令、真实 `git diff` 与代码审读。

## 执行步骤

### 1. 护栏与边界完整性核查（先查防作弊）
对照 `.tasks/<batch>/<NN-slug>/TASK.md` 的「硬护栏与禁改清单」运行检查：
- `git status --porcelain` 与 `git log -n 5`：确认没有擅自 `git commit`、没有越界改动清单外目录或无关文件；
- 对所有**严禁修改的文件**（`TASK.md`、`verify_<slug>.*`、既有兼容测试、锁定旧模块）执行 `git diff -- <护栏文件>`：有任何非空 diff 直接判 **BLOCKER（违规篡改护栏）**；
- 核查是否违反依赖约束（如偷偷改动 `package.json`/`pyproject.toml`/`requirements.txt` 或引入未声明依赖）；
- 核查是否残留临时调试打印、明文凭据泄漏或未关闭的测试后台服务进程。

### 2. 独立复跑全部验收与回归测试
亲自运行（不复用执行器声称的历史通过结果）：
1. `TASK.md` 中列出的既有兼容/回归测试；
2. 不可改验收裁判脚本 `verify_<slug>.*`——**若包含并发、超时、网络或异步测试，连续复跑 2–3 次**验证零抖动（flaky）；
3. 执行器自己补充的单元测试/坏样本测试。

### 3. 核心代码与反糊弄过关审读
逐文件审读新增与修改的核心代码（以及 `git diff`）：
- **契约一致性**：函数签名、路由、错误码、边界类型（如 `bool`/`None`/空串/越界/负数）是否逐条满足 `TASK.md`；
- **反 Reward Hacking 检查**：是否存在针对测试用例硬编码特判、吞掉异常（`except: pass`）、注释/弱化断言、虚假通过（如对账接口硬编码返回 `true`）；
- **工程质量**：并发锁序与事务边界、资源关闭（连接/文件句柄/端口）、错误处理与可读性，不顺手改花无关行。

### 4. 交叉核对交付报告与评审记录
- 读取 `.tasks/<batch>/<NN-slug>/delivery_report.md`（若工作区存在执行器的独立评审记录如 `pr-review.md` 也顺手核一眼），比对其宣称的改动、测试结果与回滚说明是否与磁盘事实一致。

### 5. 输出结构化终验裁决
向用户输出简明、带文件链接的裁决报告：
- **裁决结论**：`PASS（可提交/合入）` 或 `REWORK（需返工）`；
- **核验表**：护栏完整性 / 回归与裁判复跑结果（含复跑次数与耗时）/ 代码质量要点 / 卫生检查；
- **若为 `REWORK`**：逐条列出 `[阻塞]` 问题（精确到文件与行号），并询问或直接按 `rescue-patch` 生成 `.tasks/<batch>/<NN-slug>/PATCH.md` 与 1 句返工粘贴提示词；
- **若为 `PASS`**：给出 1–2 条可选的非阻塞优化建议（如有），提示用户可安全合入并推进下一任务。

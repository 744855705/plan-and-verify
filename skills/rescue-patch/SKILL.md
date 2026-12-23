---
name: rescue-patch
description: >-
  Diagnose a blocked or failing external coding executor using minimal tokens
  from its handoff card, failure log, or current git diff, then write a concise
  targeted PATCH.md inside .tasks/<batch>/<NN-slug>/ plus a 1-line copy-paste
  resume prompt. Use this skill when an external executor hits a circuit breaker,
  fails tests repeatedly, reports a spec conflict, or gets stuck mid-task.
---

# Rescue & Patch：极低额度熔断救场

当外部执行器触发熔断、反复踩坑或发现契约盲区时，你用**最少上下文与最少轮次**完成精准排障，把定向修正指令写成 `PATCH.md` 交回给执行器继续施工——**不要在这里替执行器重写整个项目**。

## 执行步骤

### 1. 定点读取，严禁全仓乱扫
只读与故障直接相关的最小文件集：
1. 对应的 `.tasks/<batch>/<NN-slug>/TASK.md`（以及 `verify_<slug>.*` 中报错的那条测试用例）；
2. 执行器交接卡里点出的关键文件与行号范围；
3. 必要时跑 1 次交接卡里给的**最小复现命令**与 `git diff --stat` 确认现场真实状态。

### 2. 判定根因类型（3 选 1）
- **A. 实现缺陷**（执行器思路卡壳、并发/锁/边界/环境坑）→ 保持 `TASK.md` 与裁判测试不变，在 `PATCH.md` 给出精准根因与具体改法；
- **B. 规格歧义或裁判脚本本身有误**（极少数情况，原 `TASK.md` 漏写了某边界或 `verify_*` 与 `TASK.md` 冲突）→ 明确向用户说明，修正 `TASK.md` / `verify_*` 并在 `PATCH.md` 记清变更点；
- **C. 需用户拍板的业务冲突** → 给出 2–3 个清晰选项与推荐项，等用户定夺后再落 `PATCH.md`。

### 3. 写入精简 `PATCH.md`
在 `.tasks/<batch>/<NN-slug>/PATCH.md`（若已有则追加 `## Patch #2`）中写出 4 个短块：
1. **根因结论**：1–3 句讲透为什么失败（附精确文件路径与行号）；
2. **定向修改指令**：只列出必须修改的文件与精确改法（明确声明其他已通过模块保持不动，**不要回滚无关成果**）；
3. **禁止事项**：明确禁止绕过/弱化测试、禁止扩散修改清单外文件；
4. **复验命令**：最小复现命令 + 全量裁判验收命令。

### 4. 输出 1 句可直接粘贴的续跑话术
给用户简短说明根因（≤5 行），并给出可直接发回给执行器原会话的 1 句话：

```text
请读取 .tasks/<batch>/<NN-slug>/PATCH.md，按其中的定向修正方案修复当前阻塞并重新运行验收测试（保留已完成且无问题的改动，不要擅自回滚）。
```

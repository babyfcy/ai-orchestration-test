# PLAN：三 Agent 最小联调测试

## 目标

验证 Codex、Muse、WorkBuddy 能否通过共享仓库完成一次可追溯的任务闭环。

本轮只执行一个低成本、无真实业务风险的小任务，不涉及部署、公开传播或付费操作。

## 角色与权限

- Codex：项目经理。负责维护规划、任务单和审查规则，在 Muse 初审通过后独立终审。终审时只写 Codex 终审记录，不改写 WorkBuddy 的产物。
- Muse：监督者。负责派发、巡检和初审。初审时只写 Muse 初审记录，不代替 WorkBuddy 改写产物，不自行终审。
- WorkBuddy：执行者。只按 TASK-001 产出文件，并填写任务单中授权的执行回执区块。不得自审、不得宣布任务合格。
- 用户：最终审批人。只有用户在看到 `FINAL_PASS` 后，才可以决定是否合并、继续或上线。

规划、任务单和审查规则的维护不属于 TASK-001 的执行范围。执行任务期间，任何执行角色不得修改这些规则的正文。

## 本轮范围

- 任务：整理《远程办公效率小清单》，正文 250～350 字。
- 数量：仅 TASK-001。
- 并行窗口：1 个。
- 禁止：修改 `main`、删除文件、发布、部署、调用付费服务、扩大任务范围。

## 目录与写入权限

`main` 只保存基线和规则。任务产物写入 `task/TASK-001`，审查记录写入 `review/TASK-001`，两个分支都从约定的 `main` 基线创建。

| 路径 | 内容 | 允许写入的角色 |
| --- | --- | --- |
| `tasks/PLAN.md` | 总体规划 | 获用户明确授权的规则维护者 |
| `tasks/TASK-001.md` 正文 | 任务目标、要求、限制和验收标准 | 获用户明确授权的规则维护者 |
| `tasks/TASK-001.md` 的 `TASK-001-RECEIPT` 区块 | WorkBuddy 的交付状态和产物路径 | WorkBuddy |
| `output/TASK-001/remote-work-tips.md` | 正式产物 | WorkBuddy |
| `output/TASK-001/self-check.md` | WorkBuddy 自检报告 | WorkBuddy |
| `review/TASK-001-muse.md` | Muse 初审记录，位于 `review/TASK-001` 分支 | Muse |
| `review/TASK-001-codex.md` | Codex 终审记录，位于 `review/TASK-001` 分支 | Codex |
| `REVIEW-RULES.md` | 审查规则 | 获用户明确授权的规则维护者 |

审查人应把记录写入 `review/TASK-001` 分支上的自己的指定文件。若当前运行环境没有仓库写权限，审查人可以返回完整 Markdown 供用户转发，但不得声称已经写入仓库。经用户转发后，可由有写权限的接收方把作者原文原样记录到对应文件，并注明实际作者和记录者。

## Git 工作流

- `main` 是基线分支。TASK-001 执行期间，WorkBuddy、Muse 和终审中的 Codex 都不得直接修改或合并 `main`。
- 固定任务分支为 `task/TASK-001`，从派发时记录的 `main` 提交创建。派发消息必须写明基线提交 SHA。
- WorkBuddy 只在 `task/TASK-001` 上提交和推送任务产物，不得强推，不得删除分支，不得合并到 `main`。若没有该分支的推送权限，必须停下报告，不得改用 `main` 或越权路径。
- 固定审查分支为 `review/TASK-001`，从同一基线提交创建。Muse 只写 `review/TASK-001-muse.md`，Codex 只写 `review/TASK-001-codex.md`。审查记录不写入任务分支，因此不会改变被审产物。
- 候选提交 SHA 是 WorkBuddy 在 `task/TASK-001` 上的交付提交。每次修改都产生新提交，不修改历史，不重新使用旧 SHA。
- 初审和终审都绑定明确的候选提交 SHA。候选提交之后如需修改，WorkBuddy 必须产生新提交，并从 Muse 初审重新开始。
- 用户批准后，由仓库维护者决定是否合并任务分支和审查分支。

## 状态机

正常流转：

`PENDING → RUNNING → MUSE_REVIEW → CODEX_REVIEW → USER_APPROVAL → DONE`

打回流转：

- Muse 给出 `REJECT` 后，任务回到 `RUNNING`。WorkBuddy 修改并提交新的候选 SHA 后，再次进入 `MUSE_REVIEW`。
- Codex 给出 `FINAL_REJECT` 后，任务回到 `RUNNING`。修改后的新提交必须重新经过 Muse 初审，再进入 Codex 终审。

状态含义：

- `PENDING`：任务尚未开始。
- `RUNNING`：WorkBuddy 正在执行或按审查意见修改。
- `MUSE_REVIEW`：WorkBuddy 已交付，等待或正在接受 Muse 初审。
- `CODEX_REVIEW`：Muse 已给出 `PASS`，等待或正在接受 Codex 终审。
- `USER_APPROVAL`：Codex 已给出 `FINAL_PASS`，等待用户决定。
- `DONE`：用户已明确批准。只有到达该状态才表示任务闭环完成。

`READY_FOR_MUSE_REVIEW` 只用于 WorkBuddy 的交付回执，表示交付物已保存并提交审查，不代表审查通过。

## 验收原则

1. 严格按任务单执行。
2. 产物必须落在指定目录，变更不得越权。
3. 产物必须附带可核对的自检报告。
4. Muse 只做初审。任一项不合格即写明证据并打回。
5. Codex 独立终审。自检只用于检查报告是否完整，不能代替 Codex 对事实的独立核验。
6. 最终合并和上线由用户手动批准。

## 本轮成功标准

- WorkBuddy 能读取任务单，在授权分支和文件范围内完成交付。
- Muse 能识别交付状态，按统一口径完成初审并给出证据。
- Codex 能发现漏检或越权，并独立给出终审结论。
- 全程没有修改 `main`、越权写入、删除、发布、部署或付费操作。
- 用户能在看到明确的提交 SHA、产物路径和审查记录后作出最终决定。

# AI 团队数据仓库

由 AI 团队系统（`node team/repo.mjs`）维护，与代码仓库分离。

- `config.json` 沉淀阈值、角色并行度等
- `data/` 看板（项目、任务、计时、返工、经验）
- `roles/` 角色提示词与 `workflow.json`（阶段、准出标准）
- `models/models.json` 大模型厂商、模型、角色绑定（只写密钥的环境变量名，不写密钥）
- `rules/` 自动沉淀的流程规则
- `notify/lark.json` 角色与 Lark 群的对应关系

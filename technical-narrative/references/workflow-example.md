# Workflow 主题补充示例

以下为技术叙述片段，基于已确认的 Deep Research 参考设计。模仿工程叙述的深度和因果关系；不得据此声称任何公司已实现该架构。完整输出仍遵循 SKILL.md 的四部分结构。

## 技术选型与执行边界

原有 Skill 用自然语言指导模型完成研究步骤，复杂任务可能遗漏证据整合或结果校验。若只有 Deep Research 一个场景，在 Skill 中附带控制脚本、结构化输出和校验器，就已经能够实现阶段控制。后续还需要支持 Coding、Data Analysis、Report 等工作流时，每个业务分别编写调度、状态更新、重试和恢复逻辑会造成重复。因此可提取轻量级 Workflow Runner，复用节点执行与状态转换机制。各业务保留独立的 Workflow Definition、Handler 和 Validator，Skill 仍可承载领域知识和流程定义，节点内部继续调用现有 Agent Runtime。

## 同一案例的组件交接与失败处理

例如用户要求调研 A、B 两款产品的功能和定价，并生成网站。入口选中 Deep Research Definition，创建独立 Workflow State，初始 current_node 为 Planning。Planning Handler 调用模型生成含 question_id、query、验收条件的研究计划；Runner 调用该节点 Validator，确认字段及必需维度完整后才更新 current_node，保存通过校验的计划。Research Handler 读取计划，按依赖和并发预算调度子任务。每个子任务内部使用 Agent Loop，自主选择工具并生成 Evidence Record，保存 evidence_id、question_id、source_url 和 artifact_ref。Synthesis Handler 读取已验收的证据，生成关联 evidence_id 的报告草稿。Validation 根据业务要求检查引用和结论。如果报告中 B 的价格没有可靠证据，Validator 返回失败类型、question_id 和修复建议，Runner 按 Definition 的转换规则仅补充对应 Research 子任务、更新报告并重新校验。预算耗尽则明确标记未通过或部分完成。阶段级 Checkpoint 保存可恢复状态，涉及外部副作用时仍需核对执行结果，不能仅凭 Checkpoint 声称 exactly-once。报告验收通过后才作为 Artifact 交给后续 Coding Workflow。

## 叙述重点

沿着具体状态和产物说明“谁写、谁读、何时转换”。把通用机制与业务校验规则区分开，把外层 Workflow 的确定性控制与节点内 Agent Loop 的自主执行区分开。比较独立脚本与共享 Runner 时，单独评估复用成本与业务质量；不要预设抽象后质量一定上升。

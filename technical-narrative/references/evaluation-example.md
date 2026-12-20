# Evaluation 主题补充示例

以下是第四章重写所采用的工程叙述片段，属于教学参考，尚未经用户逐字确认。以用户认可的 Tool Search 完整示例为首要标准。不可把下面的参考架构或模拟案例当作生产实现。

## 让一个 Bad Case 串联整条链路

固定 Eval Case c04 要求比较虚构产品 A、B 的月度价格，并关联可靠证据。测试资料分别给出 20、30 美元。独立 Gold Standard 保存正确事实、必要维度和验收条件，只供评测器使用；Agent 仍需从授权测试资料获得答案。Evaluation Runner 加载指定 Experiment Config，为每个案例及每次执行创建独立 run_id 和 Run Context，通过正常业务入口调用 Agent Runtime，避免跨案例状态污染。Trace Collector 在模型调用、工具执行、上下文处理及节点转换入口接收结构化事件，按 run_id、question_id、evidence_id 等字段关联，较长资料保存 Artifact 引用。

任务结束后，Runner 封装 Run Result（输出、Trace、Artifact、Token Usage、耗时），按案例验收配置调用 Coverage、Citation、Evidence Support 等评测器。价格及引用 ID 等明确字段优先规则判定，开放语义结论可以将 Claim、实际引用的证据和 Rubric 交给 Judge Model，返回 Supported、Contradicted 或 Insufficient Evidence 并附依据。聚合器按必需条件执行 Hard Gate；重要研究要求遗漏、错误引用不能被其他高分抵消。模型评审有误判可能，固定评审配置、匿名输出和人工抽检用于控制偏差。评测器故障应标记评测无效或待重试，不能混同 Agent 失败。

c04 中 Planning 已包含 B.pricing，Research 已收集 ev-b，随后 Context Manager 移除证据且没有恢复，报告缺失 B.pricing。评测先判 missing_finding，再通过 evidence_collected、context_evicted 等事件定位 Context Loss。在确定性故障注入中这是已知原因；真实系统中应核对是否存在其他输入路径与因果证据，必要时仅修改 Context Policy 复现实验，无法确定就保留 Unknown。修复方式是由 Synthesis 根据 question_id 和 evidence_id 恢复必要证据。Candidate 在同样资料与验收标准下再次执行 c04，独立验收通过即 Fixed；同一 case_id 的 Baseline/Candidate 比较同时检查 Regressed、Still Pass、Still Fail。将修复案例加入回归集并维护独立留出集，以免仅对已见评测样本优化。

## 指标与边界

Task Success Rate = 通过必要验收的有效案例数 / 有效案例总数；同时报告无效评测和超时，预先明确它们的处理规则。证据支持率 = 有充分证据支持的待评事实性结论数 / 全部待评事实性结论数，分母为零时记 N/A，联合研究要求完成率防止少输出事实造成虚高。用户允许合理未知时，应按该案例验收规则计入完成，不能把未知当作已验证事实。明确固定数据快照用于可重复离线评测，真实工具与模型运行用于端到端质量验证。一次只替换一个独立策略可分析单项贡献；多项一起改动只支持组合效果。对于真实模型考虑重复运行、版本与预算控制，统计质量和真实 Token/延迟。

教学脚本 chapter4_eval_demo.py 的确定性故障注入：7 个案例、14 次执行、通过数 1→6、Fixed 5、Regressed 0、Still Pass 1、Still Fail 1。模拟没有调用真实模型，也没有实现完整的 Judge Model 或线上 Trace 基础设施。仅在与当前任务相关且实际核验材料后使用这些数字。未核实的 22 个案例及 13→2 的数量不能作为已验证实测。

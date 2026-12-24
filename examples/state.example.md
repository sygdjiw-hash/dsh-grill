# milestone-grill state

goal: 给 CLI 工具加上 `--json` 输出并发布 v2.0.0
done_when: `--json` 端到端可用、全部测试通过、README 更新、用户验收通过

milestones:
- [x] M1 摸底与方案确认 | weight: 15 | evidence: 现有输出格式和调用点列清，方案获用户确认
- [x] M2 实现 `--json` 输出 | weight: 35 | evidence: 新增测试 `json_output` 通过
- [ ] M3 错误路径与回归测试 | weight: 25 | evidence: 全部测试通过，包括旧行为
- [ ] M4 README 与发布检查 | weight: 25 | evidence: 干净目录按 README 能跑，CHANGELOG 写好

checkpoints:
- 2026-01-01 10:20 | ~15% | 摸底完成，方案确认 | 证据: 输出点列表 6 处 | 拷问: 有没有遗漏的调用方？推荐答案：启动脚本里还有一处 | 用户回复: 已确认
- 2026-01-01 11:05 | ~50% | `--json` 基本输出跑通 | 证据: `json_output` 测试通过，输出截图为证 | 拷问: 空结果和错误码路径是否也走 JSON？推荐答案：还没覆盖 | 用户回复: pending

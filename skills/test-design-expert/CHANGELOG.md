# test-design-expert CHANGELOG

## v2.3 (2026-05-17)

**Phase 5.3 处置策略从"一律回滚"改为分级补救**

**根因**: 「立刻停下，回到上一个绿色 commit」对 30 分钟以上的工作心理门槛过高，真实程序员会忽略整段规则。改为按 5 种反模式分别给原地补救动作，只保留 1 种真需要回滚的例外场景。让规则可执行而非可忽略。

## v2.2 (2026-05-17)

**v2.1 自指审查修订**

- 配比决策表去精确百分比，改"重点层 + 其他层最低需求"定性描述（修 v2.1 "一边反对固定 60/30/10 一边给固定数字"的自我矛盾）
- 示例 1 重做：补 Phase 0 四象限审查段；Phase 2 选层理由对齐 v2.2 决策表
- Phase 5.1 加冲突裁定（4 条排序原则冲突时哪个优先）
- 质量门禁段联动 Phase 2 选定的"重点层"，不再硬编码 Unit ≥90% / IT ≥80%

## v2.1 (2026-05-17)

**新增 Phase 5 "TDD 执行节奏 + 失败模式禁区"**

**根因**: Phase 0-4 输出的是静态测试方案，但 TDD 是节奏型纪律。

变更：
- 新增 Phase 5.1 实施顺序排序
- 新增 Phase 5.2 单 feature point 闭环动作（Write → Red → Green → Refactor → Commit）
- 新增 Phase 5.3 失败模式禁区（5 条 TDD 反模式自查）
- 新增 Phase 5.4 何时跳过 Phase 5
- 示例 1 末尾加 TDD 实施顺序示范
- 技术栈适配补 Python（pytest + testcontainers-python）
- 移除"相关文档"中 LH 项目硬编码路径

## v2.0 (2026-04-16)

**新增 Phase 0 "Story 验收标准四象限审查"**

**根因**: Story 只描述"做什么"不描述"拒绝什么" → TDD 只写正向测试 → 否定/安全/边界测试缺失。

参考: EPIC-MOB-010 固件上传审计事件。

---

## 文件结构重组 (2026-05-17, v2.3 后)

SKILL.md 从单文件 737 行 / 32KB 拆为多文件结构：

| 文件 | 用途 | 加载时机 |
|---|---|---|
| `SKILL.md` | Phase 0-5 核心规则（高频） | invoke 时自动注入 |
| `templates/deliverable-template.md` | Phase 4 最终交付物 schema | Phase 4 时按需 Read |
| `examples/01-fingerprint-upload.md` | 完整指纹上传示范（含 Phase 0-6） | 需要参考时按需 Read |
| `CHANGELOG.md` | 版本演化（本文件） | 维护者查看，不进 inject |

**收益**: SKILL.md 缩到 ~10KB / ~250 行，token 节省 ~60%，可读性大幅提升。

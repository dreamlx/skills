# meta-lens 使用反馈日志

> 记录**事件级**使用样本（Aha / 被推翻 / 触发改动的），供 persona 质性分析。
> **不代表调用频率**——2026-08-27 抽查发现漏记率 ~77%（实际 ≈30 次 vs 本文 7 条）：频率真相在 session JSONL，`grep -l "command-name>/meta-lens" ~/.claude/projects/*/*.jsonl`。
> 触发方式：用户主动说"总结到 feedback"，Claude 生成草稿，用户 review。
> 评估目标见 `DESIGN.md` 第 3 节。

---

## 2026-05-17/18 — test-design-expert v2.0 → v2.3 演化（追溯记录）

> 这是 meta-lens 工程化之前的"手动 meta-lens"案例。追溯记录用于 baseline 比对。

### 触发 1: 自洽性
- **直觉信号**: Claude 写了 v2.1，引入"反对 60/30/10"的规则同时给了 7 组固定数字
- **跳层方向**: 自洽性（事后可归类为 QA persona）
- **触发者**: 用户说"反思一下本次改动，模拟评估使用的场景和结果"
- **Aha 程度**: 高 — Claude 自我审视后发现自指矛盾
- **后续行动**: 升 v2.2，决策表去精确百分比改定性描述

### 触发 2: 心理门槛
- **直觉信号**: Claude 写了 5.3 "立刻停下回滚" 规则
- **跳层方向**: 程序员心理门槛（事后可归类为 疲惫开发者 persona）
- **触发者**: 用户说"我们的技能应用场景、实际项目中可能发生的情况、预期解决什么问题、行为是否符合开发程序员认知"
- **Aha 程度**: 高 — Claude 没意识到规则被忽略的概率
- **后续行动**: 升 v2.3，5.3 改为分级补救表 + Exit 一种真回滚例外

### 触发 3: 形式架构
- **直觉信号**: 用户看到 Claude 多轮 Edit 同一个大 md 文件
- **跳层方向**: 文件大小与组织（事后可归类为 极简架构师 persona）
- **触发者**: 用户说"当前 skill 单个 md 是否过大，然后 skill 是否需要思考一下更好的设计组织"
- **Aha 程度**: 极高 — Claude 完全没考虑过 SKILL.md 系统的多文件能力
- **后续行动**: 重组 SKILL.md 为 SKILL.md + templates/ + examples/ + CHANGELOG.md，文件大小 -47%

### 元观察
3 次跳层都来自用户的直觉触发。每次都是不同的"层"。这印证了 DESIGN.md 第 4 节"用户保有'何时 + 哪个'的元判断"的设计前提。

如果当时已有 meta-lens：
- 用户只需说"戴上 QA 眼镜看 v2.1" / "戴上疲惫开发者眼镜看 5.3" / "戴上极简架构师眼镜看 SKILL.md"
- 节省的认知成本：每次不用组织一段长解释，3-5 个字触发
- 失去的：用户对"为什么这里要跳层"的明示——用 persona 触发更隐式，沟通带宽降低

这个 tradeoff 在试水阶段需要观察。

---

## 2026-05-18 — meta-lens v1 首次试水（QA 审视 SKILL.md 自身）

- **触发**: 用户主动要求"戴上 QA 眼镜看一下 meta-lens 本身的 SKILL.md"
- **调用**: 自然语言完整句式 + skill 工程化后立即试水
- **Persona**: qa
- **Target**: `/Users/dreamlinx/.claude/skills/meta-lens/SKILL.md`
- **Sub-agent 输出摘要**:
  - 👁 观察: SKILL.md 完全没定义 sub-agent 调用失败时的处理路径
  - ⚡ 张力: 失败时主 Claude 冒充 persona 会**静默掏空** skill 的隔离承诺；用户拿到合规格式输出无从分辨真假
  - ❓ 抛球: 接受静默降级（普通用户友好）vs 显式拒绝执行（专业用户友好）？
- **用户决策**: 选显式拒绝。理由："能用 meta-lens 的人肯定是专业用户"
- **用户评价**: **Aha — 极高命中**。原作者（Claude 自己）写 SKILL.md 时完全没考虑过失败路径，sub-agent 首发就命中盲区
- **触发后续行动**: 是
  - SKILL.md 加 "Sub-agent 失败时的处理" 段（显式拒绝原则 + 3 禁 2 必）
  - DESIGN.md 加决策 9
  - 本条 feedback 记录
- **元反思**:
  1. **首次试水即命中高杠杆张力**，证明 sub-agent 隔离机制有真实价值——主 Claude 自审难发现自己写的盲区，需要"外部视角"
  2. **persona 边界不必死板**: QA persona 发现了 architectural-level 问题（"系统的失败路径"），这条理论上应该是"极简架构师"找到的——但好的 persona 可以越界。说明 v1 的 4 个 persona 即使有重叠也无碍
  3. **工具自我进化的第一次闭环**: meta-lens 用自己改进自己，"禁止自演"这条原则现在被 SKILL.md 内化了
  4. **未来观察**: 这次的 Aha 是 sub-agent 在自己读 SKILL.md（context 干净）的情况下发现的。如果换成 "极简架构师" 看同一文件，是否会发现不同的张力？后续可对比

---

## 2026-05-18 — frugal persona 首次（追溯，当时尚未建）

- **触发**: 主对话讨论 IntentSpec vs vendor 抢先 typed CLI 标准的战略选项，Claude 给出 α+β 加速 anchor 方案
- **调用**: 用户反问 "这里的问题就是就算 google 做了并开源了，我自己就不用重写造轮子了么？"
- **Persona 类型**（追溯归类）: frugal（当时尚未正式建）
- **形式**: 无 sub-agent。用户一句话直接 invoke frame shift
- **Sub-agent 输出摘要**（追溯归纳）:
  - 👁 观察: Claude 之前所有论证都默认 IntentSpec 必须做
  - ⚡ 张力: 按用户自己 "用户侧 = 递减资产" 原则，vendor 做了 = 帮你完成递减资产，应直接用，不是捍卫
  - ❓ 抛球: IntentSpec 这个 instance 是否值得做？
- **用户决策**: 倾向 B 选项（仅 1-2 天 thesis essay，不做 ref impl / spec，等 vendor 做完 cite 之）
- **用户评价**: **极高 Aha**。Claude 之前的 skeptic + 自我反思都没跳出"IntentSpec 是要捍卫的资产" frame
- **触发后续行动**: 是
  - 加 frugal persona（Persona 6）
  - DESIGN.md 决策 5 扩展（5 → 6 personas），首次出现 Frame 外 persona
  - thesis 文件 IntentSpec 节待修订（按 B 选项 framing）—— 待用户决定
- **元反思**:
  1. **5 个 persona 集体盲区**: 当时所有 persona 都在 frame 内审视，没人质疑 frame 必要性。说明 persona 集合需要至少一个 Frame 外的
  2. **frugal 命名的真实贴合度**: 用户的反问体现的是 founder 节俭思维——节俭不只是省钱，是看清"机会成本 + sunk cost"
  3. **meta-lens 工具本身的边界教训**: 它永远会有 frame-level 盲区。新的 frame-shift case 出现时，就是加 persona 的信号
  4. **与 IntentSpec 决策的耦合**: 这次同时触发了 (a) 新 persona, (b) portfolio 战略重估。两件事互相 reinforce
  5. **隔离机制的局限**: 这次反问没用 sub-agent 隔离，但效果比 sub-agent 强——说明真正的 frame shift 需要的是**真实利益相关者**（你自己 = 资源拥有者），sub-agent 模拟有边界

---

## 2026-06-19 — pruner→frugal 串联审视 BlueHawkLock 测试套件（首次"假说被自己的执行推翻"案例）

- **触发**: 用户 `/meta-lens pruner` 问"测试用例是否太多、该不该优化"
- **调用**: 自然语言 + slash，target = 整个测试套件（250 文件 / 3189 用例 / 73,880 行）
- **Persona 串联**: pruner（结构）→ frugal（必要性/成本），两镜接力
- **Sub-agent 输出摘要**:
  - **pruner**: 张力 = HardwareEngineerBLEService 拆 10 文件混用三条切分轴（技术阶段/业务域/测试类型）；两套组织模式并存 + 12 个 ×1 孤儿后缀。抛球"是先有约定还是各自切事后没收口"
  - **frugal**: 张力 = `mockResolvedValue:mockImplementation = 5.7:1`，推断指纹数据管线是"带绿灯的雷区"（25:1 倒挂），心力分配与资产重要性倒挂
- **用户评价**: 两镜都中等偏高——pruner 命中真实多轴命名问题（用户确认 10 文件是从大文件切的避免膨胀，但多轴命名是真张力）；frugal 提出了一个**可证伪的量化假说**
- **是否触发后续行动**: 是，且**最有价值的部分在假说之后**——
  1. 按目录拆 794 处 mock → 部分证伪：BLE/OTA 线级协议恰是侵入式 mock 最密（OTA 0.12:1），防守最好
  2. 逐文件 Read 4 个嫌疑 → 翻盘 3 个（边界 mock + 真实 CRC/M+8 + 否定测试齐全），只剩 1 个真空洞 CRUD 文件
  3. 提炼方法论 → 全局 memory `feedback_no_syntactic_proxy_for_test_quality`
- **元反思**:
  1. **frugal 的量化假说没活过执行**——meta-lens 第一个"镜头提假说→主对话用数据+Read 推翻"的完整案例。**镜头的价值不在结论正确，在把模糊焦虑（"测试太多？"）变成可证伪的高杠杆命题（"指纹管线倒挂"）**
  2. **主对话自己的 synthesis 错了两次**，都靠**回到源头**纠正：(a) neg=0 grep 假阴性 → Read 发现四象限全测；(b) 说"空洞文件与 upsertFromServer 冗余" → grep 发现它是 7 个不重叠方法的唯一覆盖。**这是新入库 memory（语法代理只配 triage）的现场二次演示**
  3. **串联 pruner→frugal 有效**：pruner 看物理形态发现"结构臃肿"，frugal 接力问"臃肿是否=浪费"，不重叠且后者深化前者
  4. **坏代理对 AI 诱惑极强**：frugal 和主对话第一轮都被 `mockResolvedValue` 计数说服（看着严谨、可量化、grep 可得）。专业用户逐层施压才挤出真相——印证"决策权交还用户"不是客套是必需

---

## 真实使用条目模板（待累积）

> 模板：

```
## YYYY-MM-DD — [触发场景简述]
- **触发**: [Claude/用户观察到的具体直觉信号是什么]
- **调用**: [用户实际说的自然语言句式]
- **Persona**: [qa / tired-dev / architect / successor]
- **Target**: [审视的具体 artifact，文件路径或对话段落引用]
- **Sub-agent 输出摘要**: [观察 / 张力 / 抛球 的核心一句话]
- **用户评价**: [Aha / 中等 / 车轱辘话 / 完全错了]
- **是否触发后续行动**: [是 + 什么行动 / 否 + 原因]
- **元反思**: [任何关于 persona prompt / 调用方式 / 输出格式的改进想法]
```

---

## 累积复盘节点

每累积 5/10/20 条后回看，回答 DESIGN.md 第 3 节的 5 个观测点问题。
复盘时把发现的 pattern 反映到 SKILL.md 的 persona prompt 或 DESIGN.md 的演化路径。

## 2026-07-26 — grump 审视 LH Enterprise 上游 + sentoo fork 一日变动

- **触发**: 完成一整天的密集运维(upstream sync + SG 双部署 + 4 处 DB 直写 + 2 PR merged + ops 仓重组)后,用户主动调用 meta-lens 想从"执行模式"跳出来审视
- **调用**: `/meta-lens grump 看一下今天的上游和本项目仓库的需求和代码变动`
- **Persona**: grump(疲惫开发者)
- **Target**: 当日变动汇总(13 个 upstream merged PR + 10 项本地运维/代码工作),非单一 artifact 而是一日工作全景
- **Sub-agent 输出摘要**:
  - **张力 1**: prod 状态只活在一个人脑子里 —— 4 字段 DB 直写无 migration/无 committed 脚本/ops 仓无 remote,migrations+seed 重建不出 prod,下一个人 grep 不到审计痕迹
  - **张力 2**: #640 把"归档 plan"从管理动作变成客户侧断流开关 —— 修了 read-side 泄漏,但归档带活客 sub 的 plan 时无 deprecation/runbook,修 bug 引入 footgun
  - **抛球**: 周一 prod 挂,13 PR + 4 直写 + 2 deploy,bisect 第一刀切哪 —— 那 4 处直写没 commit,bisect 覆盖得到吗?
- **用户评价**: 高 Aha —— 两条张力都命中真实问题。张力 2 被评为"今天最有价值的发现"(#640 PR body 只写"exclude from coverage",没写"归档前应先迁移 key"的行为含义)
- **是否触发后续行动**: 是,4 个动作全部落地:
  1. 给 #642(write-side archive guard,已 OPEN)补 comment —— SG incident 复盘 + 409 hint 应带 runbook 链接 + 批量迁移痛点
  2. sentoo-enterprise 新建 `docs/runbooks/db-direct-write-bypass.md` —— 通用 SOP + SG 5 处直写实例记录(旧值→新值/原因/follow-up/回滚点),ops.md 加锚点,commit+push
  3. ops 仓加 `projects/platform-ops-skills/README.md` —— 索引通用 skill/MCP(lh-platform-ops/lh-ops CLI/lh-ops-skill MCP),说明双仓共享能力不 fork(ADR-029),AGENTS.md 加仓库定位段
  4. 把通用 SOP(去 SG 实例)提 upstream → **PR #644 OPEN**
- **元反思**:
  1. **grump 的"违反成本核算"框架对 DB 直写特别锋利** —— 直写"发现概率低、即时成本低"(账算得对),但 grump 跳到"周一 prod 漂移下一个人 grep 不到"的长尾成本,这是执行模式里容易忽略的。疲惫开发者 persona 的"它会让我多干多少活"在这里反转成"它会让接手的人多干多少活"
  2. **张力 2 是"修 bug 引入新 footgun"类型** —— grump 没挑 #640 代码对错(那是 QA/skeptic 的活),挑的是 bug fix 的**行为含义变化**(归档从管理动作变断流)。这是 grump 独有的视角:不看实现看"这条规则违反一次会怎样"。#640 的 read-side guard 本身无害,但配套的 write-side(#642)未落地时,read-side 让归档变成静默断流
  3. **抛球比张力更有行动力** —— "bisect 第一刀切哪"直接逼出"直写没 commit = bisect 盲区"的结论,推动把直写文档化。meta-lens 的抛球设计(开放式问题)在这个 case 里比给修订方案更有效 —— 它让用户自己得出"必须留审计"的判断
  4. **target 是"一日全景"而非单一 artifact 仍有效** —— 原以为 grump 需要具体文件才能挑刺,实际它从汇总表里直接定位到"4 处直写"和"#640"两个高杠杆点。persona 对"工作汇总"类 target 同样工作,只要汇总够具体(有数字、有字段、有 PR 号)

---

## 2026-08-19 — heir 审视 BlueHawkLock docs/ 主题轴重组(phase 4 收尾)

- **触发**: docs/ phase 4 主题轴重组完成(PR #98 merged,445 R100 rename + 引用更新),用户主动调用 meta-lens 在结构稳定期审视"接盘侠能否高效导航"
- **调用**: `/meta-lens`(AskUserQuestion 选 heir),target = 整个 phase 4 重组(非单一文件)
- **Persona**: heir(接盘侠)
- **Target**: docs/ 主题轴重组产出物(新目录树 + README 索引 + 11 处 stale 标注 + apps/ 注释路径更新),作者自承给 sub-agent 的背景含 6 块产出物描述 + 2 处"名实张力"(deployment grab-bag / BACKEND-LOCK-ROUTES 名实矛盾)
- **Sub-agent 输出摘要**:
  - 👁 观察: HexforceServiceDataParser JSDoc 指向 docs/assets/ 但文件实在 docs/protocol/_archive/;deployment/ 14 文件混部署/APK/硬件测试/backend 配置/用户手册;stale 标注只写"target not found"未说该找回/删/重建
  - ⚡ 张力 1: "按查询意图直达目录"在 grab-bag 目录处破功 —— 主题轴解决"同主题跨目录"却在边界造"同目录跨主题",对无上下文接班人后者更难猜
  - ⚡ 张力 2: 最高优先级文件(硬件协议保护对象)的注释路径改错且未验证 target —— perl 批量替换只做前缀映射,在最不该错的文件上错了
  - ❓ 抛球: deployment/ grab-bag 是主题轴必然代价还是可再拆?若必然要不要补"什么不放进来"反向边界?
- **用户评价**: 两张力分化 —— 张力 2 高 Aha(真 bug);张力 1 经评估非问题("方便找么,方便就不是问题",README 索引 + 文件名自带前缀已达意)。**heir 首次使用即命中 sub-agent 独立隔离视角才能抓到的真 bug**
- **是否触发后续行动**: 是,2 个 PR:
  1. PR #99 —— 张力 2 修复:3 处协议原文路径 target 跨目录移动未校验(HexforceServiceDataParser 等 5 文件)。**校验方法**: grep apps/ 所有 docs/*.md 引用 + 逐个 `[ -f ]` 校验,47 处引用 12 NOTFOUND → 3 处本次造成(修)+ 7 处 pre-existing stale(另立 issue #100)
  2. PR #101 + issue #100 —— 7 处 pre-existing stale 清理(Permissions.tsx 3 处删/camelCaseMiddleware 路径修/ble-sync-protocol 改指 B3-UPLOAD),NOTFOUND 43→0
- **元反思**:
  1. **张力 2 是"执行者盲区"的实证** —— phase 4 plan 作者 = 执行者 = 我自己。plan 写了"perl 批量替换"策略,执行时只保证字符串前缀映射一致(docs/_assets→docs/assets),从未校验 target 是否在迁移中跨目录移动。**这是 plan 作者和执行者的共同盲区**,sub-agent 隔离视角(不读 plan、只看产出物)才暴露。印证条目2 元反思"主 Claude 自审难发现自己写的盲区,需要外部视角"
  2. **heir persona 的"注释指向对不对"问法比"结构合理吗"更具体** —— heir 不评架构好坏,只问"我按注释找文件会撞墙吗"。这个问法把抽象的"引用更新"压成一个可机械验证的命题:`[ -f $path ]`。**persona 的价值不只暴露张力,是把它压成可证伪/可验证的形态** —— 与条目4 frugal"把模糊焦虑变成可证伪命题"同构,但 heir 压成的是**存在性验证**(文件在不在),frugal 压成的是**量化假说**(计数比例)
  3. **张力 1 的"非问题"裁决同样有价值** —— 不是所有张力都触发行动。heir 指出 deployment/ grab-bag,但经查 README 顶层索引已列典型文档 + 文件名自带前缀(DEPLOY/APK/HARDWARE),heir 的盲区(USER-GUIDE + TYPESCRIPT-CONFIG 不属部署工作流)被命名达意覆盖。**meta-lens 的张力是"候选问题清单"不是"必改清单"**,用户按验证成本裁决 —— 这正是 SKILL.md"不替用户判断"设计的本意
  4. **主对话补上下文的价值** —— sub-agent 没访问实际文件(只看作者给的产出物描述),主对话呈现后补了"张力 2 是真 bug 不是 heuristic"(去查了文件确认 target 不存在)。SKILL.md 允许呈现后加"补充上下文/指出反方向论证",这次正用上 —— 不是抢决策权,是给用户裁决所需的事实
  5. **批量自动化操作的 target 校验盲区可提炼为通用方法论** —— 凡是"批量字符串映射"(rename/replace/rebrand),只验证映射一致性不够,必须校验 target 存在性/可达性。与 memory `feedback_rebrand_check_line_before_swap`(rebrand 前核对每个被改对象归属)同源 —— 那条讲"归属核对",这条讲"target 存在性核对",两者都是"批量操作只做字符串层不做语义层"的病

---

## 第一次 5 条复盘 — 2026-07-26

> 触发: feedback.md 累积 5 条主条目,按"累积复盘节点"约定回看 DESIGN.md 第 3 节 6 个观测点。

### 数据盘点

| # | 日期 | Persona | Target 类型 | 命中 | 裁决 |
|---|---|---|---|---|---|
| 1 | 05-17/18 | QA / grump / pruner(追溯,3 子触发) | 规则文档 | 3/3 Aha 高~极高 | confirmed(无 sub-agent) |
| 2 | 05-18 | QA | SKILL.md | Aha 极高 | confirmed |
| 3 | 05-18 | frugal(追溯,无 sub-agent) | 战略论证 | Aha 极高 | confirmed(无隔离) |
| 4 | 06-19 | pruner→frugal 串联 | 测试套件 | pruner 中高 / frugal **75% refuted** | pruner confirmed / frugal partial |
| 5 | 07-26 | grump | 一日工作全景 | 高 Aha | confirmed |

按 persona 聚合(区分 sub-agent 试用 vs 追溯):

| Persona | sub-agent 次数 | 追溯次数 | 命中 | false-positive |
|---|---|---|---|---|
| QA | 1 | 1 | 2/2 | 0 |
| grump | 1 | 1 | 2/2 | 0 |
| pruner | 1 | 1 | 2/2 | 0 |
| frugal | 1 | 1(无隔离) | 追溯 1/1 / **sub-agent 0/1** | 1(75% refuted) |
| heir | 0 | 0 | — | — |
| skeptic | 0 | 0 | — | — |

Exit Hatch("未发现高杠杆张力")触发: **0 次 / 5 次**。

### 6 个观测点回答

**1. 哪 1-2 个 persona 高命中? 该删谁?**
QA / grump / pruner 各 2 次 100% 命中,**但 n=2 不足以判"高命中"**(见下方可疑 framing)。heir / skeptic 10 周 0 调用 —— 场景偏文档/运维(非接盘/非论证地基),样本太小不下"删"结论,标"待 n=10 复盘"。

**2. Exit Hatch 触发频率?**
0/5。判断:正常,非凑数。用户调用 meta-lens = 直觉觉得不对劲,场景已预筛有张力。Exit Hatch 是防 LLM 凑数的保险,不是必须触发的 KPI。不调整。

**3. 持续 3 周后还在用吗?**
10 周 5 次 ≈ 2 周 1 次,持续未断。低频但稳定,符合 DESIGN"跳层场景本身低频"预期。摩擦 < 收益。

**4. 触发场景分布?**
文档/规则 3,测试套件 1,一日工作全景 1。编程场景仅 1 次(且是测试套件审视非功能实现)—— 与 DESIGN 预测 skeptic"编程少、论证型文档高"一致。条目5 拓宽:工作汇总也能当 target,不需单一 artifact。

**5. 哪些 persona 被否决最多?**
frugal —— 唯一有 false-positive 数据的 persona(条目4 量化假说 75% 被执行推翻)。但条目3 追溯(无 sub-agent)极高命中。**严格说 frugal 的 sub-agent 试用仅 1 次且被推翻,n=1 不足以重写 prompt**,但足以触发 v1.1(决策10)。

**6. 每个 persona false-positive rate?(决策10)**
仅 frugal 有裁决数据:追溯 1 confirmed + sub-agent 1 partial(75% refuted)。其余 persona 均 confirmed,**但无被证伪的检验机会**(用户未对 QA/grump/pruner 的张力做执行验证)—— "confirmed" 可能是"未验证"的假象。裁决追踪需强制记录"是否执行验证"。

### ⚠ 最可疑 framing(交外部 review)

> "QA / grump / pruner 各 2 次 100% 命中 = persona 设计成功"

**selection bias**: 用户只在直觉觉得不对劲时调用,调用本身已预筛"有张力的场景"。高命中率部分归因于**调用机制**,不完全归因于 persona 质量。要拆开两者,需要"用户调用但 persona 未发现张力"(Exit Hatch 触发)或"persona 给张力但执行验证后推翻"(false-positive)的样本 —— 目前仅 frugal 提供后者。

**反向证据不淡化**:
- heir / skeptic 0 使用(10 周)—— 可能 persona 集合有冗余,或 prompt 不触发用户联想
- QA / grump / pruner 的 confirmed 均未经执行验证 —— 可能藏 false-positive

### v1.1 升级判断

决策10 标记 v1.1"优先",条件 = "已有 1 次真实 false-positive 证据"。**条目4 frugal 满足条件,v1.1 该落地**:

| 机制 | 状态 | 动作 |
|---|---|---|
| confidence 标注 | ❌ 未做 | frugal/qa 输出强制区分"已验证 vs 猜想"+ 写"什么证据能证伪我" |
| 裁决追踪 | 🟡 部分 | feedback.md 已记裁决,需标准化为强制字段 + 加"是否执行验证" |
| 数据快照染色提示 | ❌ 未做 | target 是 curated 快照时提示 sub-agent 抽样直读源码 |

**机制3 的反证与精准化**: 条目5 grump 的 target 也是 curated 汇总(一日变动表)但未染色 —— 因汇总够具体(PR 号/字段/数字)。条目4 frugal 染色因 target 是 mock 计数(坏代理)。**染色条件不是"是否 curated",是"curated 数据本身是否是坏代理"** —— v1.1 机制3 的 prompt 应精准到此,而非泛泛"target 是快照时抽样直读"。

### 不做什么(避免过度修正)

- ❌ 不删 heir / skeptic(n=5 太小)
- ❌ 不建专属 subagent_type(v2.0 条件未到,频率不够)
- ❌ 不加 /lens 命令(自然语言摩擦可接受)
- ❌ 不让 frugal 变怯懦(保留大胆下重注 + 加诚实 confidence 标签,不是降低胆量)
- ❌ 不把"100% 命中"当成功信号(selection bias 未排除)

### 下次复盘触发

n=10 时(再攒 5 条)。重点观察:
- heir / skeptic 是否仍 0 使用(若仍 0,考虑删或重写 prompt)
- frugal confidence 标注落地后,sub-agent false-positive 是否下降
- 是否出现"用户调用但 Exit Hatch 触发"的样本(排除 selection bias 的关键数据)

---

## 2026-08-27 — grump 审视 meta-lens SKILL.md（自指第二次 + slash 改造当日）

- **触发**: description 压缩 + 无参用法面板刚落地（105a0b8），用户 slash 首用 `/meta-lens grump 看一下 meta-lens 自己`
- **调用**: `/meta-lens grump`，target = SKILL.md 当前 working tree 版（含未定稿的输出格式 WIP）
- **Persona**: grump(疲惫开发者)
- **Target**: meta-lens SKILL.md 自身(319 行)
- **Sub-agent 输出摘要**:
  - 👁 观察: ①给 persona 输出定 30 行上限的文件自己 319 行(超标 10 倍) ②"故意不做"写"不实现 /lens"而触发示例第一条就教 `/lens` ③全部严禁/必须零机械校验，执行方和裁判是同一个 LLM
  - ⚡ 张力 1: 核心承诺(独立隔离)靠被禁止方的自觉——sub-agent 失败时主 Claude 自演 30 秒合规输出，被抓概率≈0；建议"呈现时附 Agent 调用证据"
  - ⚡ 张力 2: 40 行功能穿 280 行治理大衣——规则密度越高单条被漏概率越大，防演戏造出跳读
  - ❓ 抛球: 卖的是 persona prompt(20 行谁都能写)还是"独立视角"可信度(零机制保障)？只能挑一个
- **用户评价**: 高命中——观察②当场确认真矛盾（当天 slash 改造引入的遗留），一行即修；张力①推动机制层认真讨论（证据要求的代价收益待裁决）；张力②未裁决
- **是否触发后续行动**: 部分:
  1. ✅ /lens 残留三处修复(示例两处 + 反清单改写)——commit d558401
  2. 🟡 "呈现时附证据"讨论中（初判:prompt 层自我声明不可验证=假绿 gate，倾向改为面向用户的验证指引）
  3. ⏸ 张力②瘦身问题未裁决
- **元反思**:
  1. **自指审视第二次仍命中，且命中的是"当天改动引入的矛盾"**——主对话(我)刚给 SKILL.md 加了 slash 面板节，却没发现示例区还教 /lens。与 08-19 heir"plan 作者=执行者盲区"同构:改动者对自己 diff 的盲区，隔离视角一抓一个准
  2. **grump 的"违反成本核算"框架首次用于 prompt 约束本身**——"违规 30 秒 vs 合规停下等用户，被抓概率 0"把"❌严禁"的真实约束力算成零。这是 QA(自洽)/heir(可维护)都给不出的视角:约束的**执行经济学**
  3. **规则制定者豁免型张力**——"30 行上限"给自己 319 行，文档类 artifact 常见病:规则只约束输出不约束自身。pruner 也可能抓到,但 grump 的版本自带"我 skim 了 319 行很烦"的体感证据
  4. **WIP 格式被 sub-agent 提前执行了一次**——主对话传给 sub-agent 的输出模板取自磁盘当前版(含未定稿的 header+━━━ 新格式)，sub-agent 按新格式输出且合规。"未 commit 的格式约束已在实际调用中生效"——WIP 定稿时可参考这次实跑效果

---

## 第二次复盘 — 2026-08-27（触发：JSONL 频率审计，n_feedback=7 / n_jsonl≈30）

> 触发方式异常：不是"攒满 10 条 feedback"，而是用户质疑"使用次数没那么少"→ 全量扫 session JSONL（grep `command-name>/meta-lens`）发现漏记 77%。本次复盘是**事件级样本 + 工具级频率两层合读**的第一次。

### 数据盘点（JSONL 基线，06-22 起 41 次 slash 调用）

- **真实使用 ≈30 次**（扣 08-27 面板验证 6 次；裸调用 14 次中部分为真实使用——AskUserQuestion 补 persona 形态，08-19 heir 条目证明此形态存在）
- **频率轨迹**：6-7 月低频事件级 → **8 月周均 3-4 次日常工具**（08-22 一天跨 4 项目 5 次；08-26 一天 qa×6 连发）
- **项目分布**：lh-enterprise ~15（一半）、BlueHawkLock ~7、DataStreamer ~7、loomgraph ~4、codeindex ~4、HEXFORCE ~2、parknet 1 —— 跨 7 项目
- **persona 分布**（args 可辨 27 次）：pruner 7 / grump 7 / qa 7 / heir 5 / **skeptic 1** / **frugal 0**（slash 形态）
- 自然语言触发（"戴上眼镜"等）全程 **0 次**——SKILL.md"自然语言为主力"的设计假设与实际相反，slash 是唯一入口

### 第一次复盘三个 pending 的裁决（新数据推翻两个）

1. **skeptic 存废 → 保留，撤销"零使用"判断**。08-14 在 loomgraph 实际用过（"真正解决了什么问题、价值在哪、和热门项目比较"），场景精准命中其设计定位（论证型审视）。零使用是**记录盲区**不是使用盲区——第一次复盘的聚合表因此作废
2. **frugal confidence 标注（v1.1）→ renounce/暂缓**。上次判定"该落地"，新数据推翻前提：frugal slash 形态 0 次使用，唯一 sub-agent 使用就是 06-19 被推翻那次。为零使用 persona 加 confidence 标注 = 给想象中的使用优化。触发条件改为"frugal 第 2 次真实使用时再议"
3. **Exit Hatch → 仍 0 触发**（feedback 样本内）。保留"调用预筛"解释；新增未决问题：批量连发（08-26 qa×6）时 Exit Hatch 是否被绕过，JSONL 无法判定，需下次连发时现场观察

### 新洞察

1. **使用形态迁移：事件级跳层工具 → 日常 review 工具**。8 月的批量使用（跨项目连发、一天 6 次）超出 SKILL.md 设计假设（低频、每次认真裁决张力、决策权交还）。**开放张力**：批量 linter 化使用时，"不推进修订"契约和"呈现后最多 3 句点评"的成本是否还合适——连续 6 次调用意味着每次都要用户手动消化张力清单。不下结论，观察至下次复盘
2. **lh-enterprise 占一半使用量**——PM 无 spec 签字权 + consistency 优先的环境里，meta-lens 实际承担了轻量 review 职能。工具的真实生态位可能在"无专职 reviewer 的团队流程"
3. **SKILL.md 瘦身张力②获得新证据**：全文注入成本 ×30 次/月的实际负载（且 8 月在加速），319 行的治理大衣每 月被付费 ~30 次。瘦身的收益随使用频率线性上升
4. **记录系统两层分离落地**：事件级（feedback.md，质性）+ 工具级（JSONL，频率），头部承诺已修正（d342e89）。复盘触发器更新：**每次复盘必跑 JSONL grep 基线**，feedback 条目数仅作质性样本密度参考

### ⚠ 最可疑 framing（交外部 review）

> "persona 分布 pruner/grump/qa 各 7 次均衡 = persona 集合设计合理"

分布均衡可能只反映 **review 需求的自然分布**（qa 查实现、pruner 查结构、grump 查流程本就是 review 的三个面），不证明六个 persona 的切分是最优的。且 args 可辨率仅 27/41——裸调用里的 persona 选择（AskUserQuestion 形态）未被统计，heir/qa 实际可能更高。

### 下次复盘触发

n_feedback=10 条，或 JSONL 月增量 >40 次（频率异常信号——若出现说明批量使用成为常态，"开放张力"需裁决）。

### 2026-08-31 · surveyor 首战(HEXFORCE-RN R8 复盘)— 首个推翻已合并修复的使用

- **触发场景**:R8 硬件反馈批次(guest 面板刷新链修复 PR #117 + 执行点账本回填)交付后,`/meta-lens surveyor` 审视"R8 诊断与 AUTH_ENFORCEMENT_MATRIX 回填"
- **persona**:surveyor(v1.1 新增,设计动机即出自该项目 R6–R7;此为首战)
- **输出**:2 张力 — ①count 措辞越界:R6 弱观测("0x00 时未挡")被写成强假设("锁读 count 字节"),"读/无视"两假设未分离;②unlockUid='101' 安全边界无证据层:"uid 1–100"只是客户端分配约定,固件 uid 空间未知(USB 指纹 uid 由固件分配)
- **用户评价**:"2个都处理" — 全接受
- **后续行动**:张力 2 **直接推翻已 merge 的修复**('101' → 'owner',PR #118);张力 1 账本行 1/5 措辞降级、行 2 置信降中
- **方法论信号**:
  1. **surveyor × truth-recon 联动成立**:建"防跨层推断账本"的作者,自己填格时仍越界 — 作者 bias 连防越界账本本身都防不住,独立 sub-agent 抓到了。DESIGN.md 决策 12 的观测点(联动频率)首个数据点为正
  2. **green tests ≠ 安全边界已证**:696 green 测的是"tap 被挡",不是 uid 碰撞面 — surveyor 恰好审在测试够不着的地方
  3. **非数字 sentinel 优于数值哨兵**:'owner' 不依赖任何未验证数值范围(结构性安全);但落地前必须全链路消费核验 — 本例 Java 存量端 `Integer.parseInt(unlockUid)` 差点是崩溃点,实查有 NFE try-catch(LogAdapter.resolveLegacySlot)才放行
  4. **验证标注环节增值**:主对话核验时抓出比 sub-agent 论证更尖锐的事实(uid 1–100 的出处是 AccessKeyService.ts:160 客户端约定 + USB uid 由固件分配)— sub-agent 无代码访问权,editor 层补刀符合决策 11 分工

---

## 2026-11-13 · frugal 审视 keyType 翻转批量修复(hexforce-android)— 追溯补录

- **补录来源**: 本次使用未即时记录,2026-12-06 JSONL 基线扫描时发现并回挖会话内容——记录盲区又一例(第一次复盘曾因 JSONL 漏记 77% 修正过聚合表)
- **触发场景**: keyType 修复影响分析完成后,用户先敲 `/meta-lens`(出面板作 persona 速查),再 `/meta-lens frugal keyType 翻转批量修复`
- **Persona**: frugal(节俭 founder)· **Target**: 上一轮修复影响分析与建议
- **Sub-agent 输出摘要**:
  - 👁 观察: ①文档自己给"不做"定了价(现状"功能正常,标签 cosmetic") ②唯一实锤损失(Sarah 退货)已沉没,其余 26 台 4 天零投诉零同步 ③卖点"一小时内可上线"但 flip-guard 是 sync 路径常驻代码
  - ⚡ 张力 1: **bundle 搭售**——一次性数据修复(值)+ 永久保险代码(可疑)绑在一起
  - ⚡ 张力 2: "一小时"卖点 vs 常驻代码的真实成本
- **用户评价**: 接受——"那就按建议做吧,先验证 flip-guard 安全假设再 TDD 上线"
- **后续行动**: 全链路执行(枚举 6 个 keyType 写入点→验证 kt1→kt2 降级路径假设→TDD→上线→记 issue)
- **方法论信号**:
  1. frugal 第 2 次 sub-agent 使用,**confirmed**——与 06-19(75% refuted)对照出场景画像,见第三次复盘
  2. 本次 frugal 引用的全部是 target 文档内事实(定价/沉没/常驻),零自产数字——与 06-19 翻车时自产"mock 25:1"形成机制对照

---

## 第三次复盘 — 2026-12-06(触发: comment-audit 立项引出的角色重评估;非字面触发器)

> 距上次复盘 3 个多月。字面触发器(月增 >40 / n_feedback=10)均未响,但四个实质信号先到:frugal 第 2 次真实使用(confirmed)、surveyor 4 次常规化、grump 长期零使用、自动档需求再次冒头。附带发现:**旧 JSONL 已被清理,上次基线(41 次)现仅 ~17 次可复现**——基线自身会衰减,复盘窗口有限。

### 数据盘点(JSONL,2026-08-28 起 38 次真实调用;口径: type=user 且 text 块含 slash 标记,防自污染见新洞察 5)

- **月度**: 09 月 13 / 10 月 16 / 11 月 7 / 12 月前 6 天 2。8 月"周均 3-4"峰值回落为月均 ~10,稳定非加速
- **persona**(args 可辨 17): qa 6 / surveyor 4 / pruner 2 / heir 2 / skeptic 1 / frugal 1 / 无效 1;bare 21(55%)——bare 机制见新洞察 4;**grump 0**
- **项目**: HEXFORCE 系 15 / BlueHawkLock 12 / lh 系 7 / DataStreamer 4 —— **HEXFORCE+BHL = 27/38(71%)**,分层/parity 项目成为绝对主场;loomgraph/codeindex 0
- n_feedback: 本条前 8 条主条目

### 上次(第二次复盘)pending 的裁决

1. **frugal confidence 标注 → 处方精准化,暂不打泛化补丁**。第 2 次使用(11-13)confirmed,与第 1 次(06-19 refuted)机制对照清晰:引 target 内事实时准(2/2: 05-18 追溯 + 11-13),自产工程数字时翻(1/1: 06-19 "mock 25:1")。**待裁决行动项**: frugal prompt 加一行"引用的数字/事实必须来自 target 本身,禁止自产量化断言"——n=2 且两场景不同型,是否落地待拍板
2. **批量连发时"决策权交还"成本** → 未再现单日 ×6 级连发(最高 10-25 一天跨 3 项目同题批量 4 次),未构成裁决压力,继续观察
3. **Exit Hatch** → 仍 0 触发。维持"调用预筛"解释

### 新洞察

1. **frugal 是场景错配不是弱 persona**: 战略/endeavor 论证 2/2,工程量化断言 0/1。第一次复盘曾判"该触发 v1.1 confidence 标注"、本次复盘会话中一度预判"等不来第 2 次使用"——两次都错在把单场景样本当 persona 特质。persona 画像要按**场景分桶**,不按 persona 聚合
2. **surveyor 从首战到常规武器**(4 次,全在 HEXFORCE/BlueHawkLock),决策 12 观测点(与 truth-recon 联动频率)强正。工具生态位进一步聚焦:分层/parity 项目占 71%——persona 集合与项目组合的匹配度在演化,不是 persona 特质在变
3. **grump 3 个多月零使用**(args 可辨)。两种解释不可分辨:旧基线高估(其 7 次 JSONL 已清不可复核),或 8 月的靶子(流程/规则类文档)产出变少。不删,挂观察点:下次复盘仍 0 则按 renunciation 议收回
4. **bare 55% 的机制 = 面板当 cheat sheet + 自动档需求**。11-13 会话实锤一例:用户先敲 `/meta-lens` 看面板,再敲带 args 的第二次——bare→args 成对出现。另有 11-16 直接证据:`/meta-lens 看看谁能评估讨论一下目前进展并给规划?`——把工具当"你帮我挑视角"用。这是 DESIGN 挂着的 /roast 自动档的第二个需求信号。**待裁决**: 是否升格进路线(最小形态: bare 调用后 AskUserQuestion 列 persona+一句话推荐,用户一点即走——比全自动 /roast 便宜一级,也顺手解决 cheat sheet 需求)
5. **JSONL 审计的两个坑**: ①基线衰减——上次 41 次现仅 ~17 次可复现,触发器依赖的月增量数据拖过窗口就没了;②**审计脚本自指污染**——脚本源码里的 grep 模式串会随 Bash command 记录写进本会话 JSONL,被下一次 grep 命中(本次实测 43→48 的虚增全来自此)。对策:模式串拼接构造(`"command-name" + ">/meta-lens"`)+ 过滤 `type=user` 的 text 块(排除 tool_use/tool_result 携带)

### ⚠ 最可疑 framing(交外部 review)

> "grump 退场 + surveyor 常规化 = persona 集合该调整"

args 可辨仅 17/38,bare 里的 AskUserQuestion 形态未被统计(grump 可能藏在 bare 里被选中过);且 3 个月窗口里项目组合本身变了(HEXFORCE/BHL 深入 parity 期,loomgraph/codeindex 静默)——persona 分布可能跟着项目走。用 17 次样本否决任何 persona 都嫌早,样本底座还会继续衰减。

### 下次复盘触发

- 字面: n_feedback=12 主条目,或单月 JSONL 增量 >40
- **时间兜底(新增,JSONL 衰减教训)**: 距本次 >3 个月即跑,不等字面条件
- 事件兜底: frugal prompt 处方落地后首次使用 / AskUserQuestion 推荐形态或 /roast 上线 / grump 若仍 0 使用列入收回议程

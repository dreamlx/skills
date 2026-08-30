# claude-toolkit

个人 Claude Code skill 分发 marketplace。每个 skill 是独立 repo，此处只做注册——装哪个取哪个。

## 安装

```bash
claude plugin marketplace add dreamlx/claude-toolkit
claude plugin install meta-lens@claude-toolkit
```

（或在 Claude Code 内：`/plugin marketplace add dreamlx/claude-toolkit` → `/plugin install <name>@claude-toolkit`）

## Skills

| Plugin | 一句话 | 适用 |
|---|---|---|
| `meta-lens` | 多视角审视——戴 persona 镜（qa/grump/pruner/heir/skeptic/frugal/surveyor）暴露 artifact 张力，不给修订方案 | 任何产出物的 review |
| `whatsup` | 回来一眼接上现场：停在哪、下一步、什么事还开着、什么已定 | 长任务中断恢复 |
| `test-design-expert` | TDD 测试用例设计：四象限验收 + 测试金字塔 + Red-Green-Refactor 节奏 | 开发任务 |
| `truth-recon` | 遗留重构"重建真相"程序——证据普查→执行点账本→判别实验（绕开自家客户端问底层）→fixture 沉淀，防客户端补偿掩盖底层真相 | 参考实现不可信 + 执行分层 + 底层独立演进的重构/移植 |

## Code 工具链（loomgraph / codeindex 协作者）

`codeindex-claude` 有自己的 marketplace，不在此注册：

```bash
claude plugin marketplace add dreamlx/codeindex-claude
claude plugin install codeindex@codeindex-claude
```

要求 `ai-codeindex` CLI 在 PATH 上：`pipx install ai-codeindex`。

## 推荐 MCP 配置（各自添加，部分需自己的 key）

| Server | 添加 | 说明 |
|---|---|---|
| serena | `claude mcp add serena -- serena-mcp-server`(按其 README) | 符号级代码导航，与 codeindex 互补 |
| context7 | `claude mcp add context7 -- npx -y @upstash/context7-mcp` | 库官方文档查询 |
| tavily / anysearch / morph | 需各自的 API key | 个人 key 不随 toolkit 分发 |
| playwright | 不装 MCP | 用 playwright skill（CLI 版）：`npx skills add` 安装 |

安装完 serena 后在其项目目录执行 onboarding，见 serena 项目文档。

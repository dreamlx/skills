---
name: tidy
description: 整理 repo — 连续工作后的收尾清理,inventory 先行、删除需确认、判据固化,per-repo manifest 驱动。用户说"整理分支/工作区/项目/清理一下"时触发。
---

# /tidy — 连续工作后的 repo 收尾

**三层结构**:流程(通用)+ git 残留(通用)+ 项目残留(manifest 驱动)。
每段先 inventory、展示、再动手;删除类操作列全量清单后等确认(一次确认可覆盖一段)。

## Step 0:读该 repo 的 manifest

先读该 repo 的 CLAUDE.md,找 `## 整理 manifest` 段(见文末模板)。
- 有 → 把 manifest 列的残留类型加进本次 inventory;manifest 里的坑 = 本次判据的一部分
- 没有 → 只跑通用两层,收尾时走沉淀步骤(见文末)补第一版

## 收尾:沉淀(整理越来越顺的机制)

整理轨迹分三层,**不建独立轨迹文件**(会复述 git log,rot):

1. **事件层 = git commit**:收尾 commit 带 `(YYYY-MM-DD /tidy)` 标记 + 删了什么/为什么 → `git log --grep="/tidy"` 即整理史
2. **判据层 = repo 的 manifest**:本次发现的**新判据/新坑**提成 manifest diff,用户确认后随收尾提交。闸门:每条先问"这条会让下次整理的行为不同吗?"——不会的(纯事件)留 git log,不进 manifest。manifest 里旧的、已被固化进工具/全局 skill 的条目顺手删
3. **全局层 = 本 skill**:少数可跨项目泛化的教训(如"未合并≠未落地")经用户确认后写回本文件,保持克制

CLAUDE.md 可为 untracked(codeindex 模式)——私有判据放 untracked CLAUDE.md,共享判据放 committed,两者都行,manifest 不强制入库。

## 通用两层(任何 repo)

### A. git 层
- `git branch --merged master` 本地已合并 → 候选删(保留 master/main)
- 远端:已合并 origin/* + stale tracking(`git remote prune origin --dry-run`)。**远端清点不依赖本地 refs**:`git branch -r` 看不到无本地 tracking ref 的远端分支(GitHub 端存在但本地从未 fetch 过,2026-08-31 lh-enterprise /tidy 实证漏掉 2 个),清点用 `git ls-remote --heads origin`,再按落地判据逐个查
- 未合并分支:**先查内容是否已通过其他路径进 master**(关键文件在不在 + `git diff --stat master <branch>` 方向:删多增少 = master 领先 = 已落地)——squash/多路径合流 repo 里 `--merged` 不够。确已落地 → 建议删;真未落地 → 列 log + 最后 commit 日期,标"待用户决定"
- worktree:`git worktree list`,孤儿/过期列出
- stash:`git stash list` 超 5 条且最老 >30 天 → 列出待清。**`git stash list` 的条数 ≠ 有用 stash 数**:`git stash` 对"无变化"也建空 stash(工作树与 HEAD 一致时 stash,产出的 stash diff 为空)。inventory 时逐条 `git diff stash@{n}^ stash@{n} --stat` 验非空,diff 空的空 stash 直接列入删除候选(不查内容落不落地)
- stash 落地判定:**看"改的文件现在还在不在 working tree"**,比查 stash 基线 commit 的 ancestry 更准。squash-merge repo 里 stash 的基线 commit 可能早已不在 master(被 rebase 掉),但只要 stash 改的文件已被删/重构取代,内容就是被后续重构覆盖 → 判 stale。具体:`git diff --name-only stash@{n}^ stash@{n}` 列出文件,逐个 `[ -e file ]`;多数已不存在 = 已落地/已重构

### B. 工作区层
- `git status` untracked + modified 逐文件归类:构建产物 / 一次性脚本 / 真未提交的工作
- `git clean -nd` 预览;`*.bak-*` 类一次性残留直接清
- **gitignored 缓存(`__pycache__`/`node_modules`/`.pytest_cache`/dist 类)跳过**——会再生,不要为它们跑 find
- 测试临时产物(fixtures/snapshots/生成的数据文件)按 manifest 判

## Cross-stack 速查(manifest 缺失时的兜底,每类一行,不扩展成附录)

- **Python**:.venv 与 lockfile 是否一致(`uv sync --check` 有则跑);打包产物 dist/*.egg-info
- **JS/TS**:build/coverage 产物;lockfile 与 package.json 漂移
- **运维类(最值钱)**:**template vs 生产漂移** —— repo 里的 crontab/unit/config 模板 vs 生产实际(本 session/cron 途中的手改没回写模板 = 漂移,双向都查);部署 stamp vs git HEAD
- **开源跟踪**:本地 patch 与 upstream 的分叉清单;upstream remote 是否 stale
- **老项目改造**:半迁移产物(新旧两套并存的中途态文件)

## 硬规则

- 删除前列全量清单,确认后一次执行;如实报告(删了几项/跳过几项/为什么)
- **范围外发现记 issue/TODO 不顺手做**
- 不可逆且影响远端(push --force / delete remote branch / 删未合并工作)单独确认
- 完毕输出每段一句话汇总(动了什么/刻意没动什么/遗留什么)
- 中文散文 + 英文术语

## manifest 模板(建议放进各 repo CLAUDE.md)

```markdown
## 整理 manifest
<!-- 本项目连续工作后会留下的特有残留;/tidy 会把这些加进 inventory -->
- <残留类型>: <判据/位置> — <处置>
```

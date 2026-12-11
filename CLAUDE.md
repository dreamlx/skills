# skills repo

个人 agent 方法论 skill 集。定位/安装/结构约定见 `README.md`,不在此复述。

## 整理 manifest
<!-- 本项目连续工作后会留下的特有残留;/tidy 会把这些加进 inventory -->
- 半注册 skill: skills/<name>/ 存在但 .claude-plugin/marketplace.json 无条目 / README 索引缺行 / .claude-plugin/plugin.json 缺失 三者之一 — 补齐三件套
- 未生效 skill: ~/.claude/skills/<name> symlink 缺失 — ln -s 补建(新 skill 建后忘记 symlink 则新会话不识别)

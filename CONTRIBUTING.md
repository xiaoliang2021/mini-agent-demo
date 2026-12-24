# 贡献指南

面向人类贡献者。agent 进场的规则在 `AGENTS.md`，这里是把同一套规矩写成给人看的版本。

## 开工前

1. 读 `CONTEXT.md`，它记录"这是什么、现在到哪了、怎么跑、还差什么"。
2. 跑 `git log --oneline -10`，看清上一位做到哪一步，避免重复劳动或覆盖别人的改动。
3. 按 `CONTEXT.md` 第 3 块把项目跑一遍。跑不通就先补"怎么跑"，再写新代码。

## 分支命名

不要直接在 `main` 上开发，从最新 `main` 拉分支：

| 前缀 | 用途 | 示例 |
|---|---|---|
| `feat/` | 新功能 | `feat/agent-config-loader` |
| `fix/` | 修 bug | `fix/windows-path-sep` |
| `docs/` | 只改文档 | `docs/contributing` |
| `chore/` | 依赖、脚本、配置 | `chore/add-ci` |
| `refactor/` | 不改行为的结构调整 | `refactor/split-cli` |

分支名用英文小写 + 连字符，能看出做什么，不要用 `test`、`tmp`、`dev1` 这种。

## 提交信息

- **用中文人话写，写"做了什么 + 为什么"**。`新增 .gitattributes：统一换行符，避免跨平台整文件 diff` 是合格的一条；`update`、`fix`、`改一下` 不合格。
- 一条提交只做一件事，能独立验证。别把"加功能 + 改格式 + 升级依赖"塞进同一个提交。
- 每完成一个可验证的小步就提交，不要攒到最后一次性提交。
- 提交信息第一行控制在 50 字以内，细节可以空一行后再写正文。

## 改完怎么验证

提交前至少确认：

1. **能跑**：项目启动命令 / 测试命令跑通，结果符合预期（命令记在 `CONTEXT.md` 第 3 块）。
2. **没夹带**：`git status` 里没有你不想提交的文件；`git diff` 自己过一遍，没有调试残留、`console.log`、临时路径。
3. **工作区干净**：`git status` 显示 `nothing to commit, working tree clean`。
4. **有实际输出**：如果是改行为，贴一条实际运行结果或截图到 PR 描述里，不要只说"应该可以"。

## 不提交什么

- 密钥、令牌、证书：`.env`、`*.key`、`*.pem`、`credentials.json` 一律不进仓库，已在 `.gitignore` 里。
- 依赖目录与构建产物：`node_modules/`、`.venv/`、`dist/`、`build/`、`coverage/`、`.pytest_cache/`。
- 大文件：压缩包、视频、PDF、模型权重。确需共享的放外部存储，在文档里给链接。
- 本地编辑器/代理工具产物：`.vscode/` 只放行 `settings.json` 和 `extensions.json`，其他忽略；`.trae/` 整个忽略。

出现新的文件类型时，先补 `.gitignore` 再提交。

## 提 PR 流程

1. `git push -u origin <你的分支>`。
2. 在 GitHub 上对 `main` 提 Pull Request，描述按 `.github/pull_request_template.md` 填写：做了什么、为什么、怎么验证的、影响面。
3. 请至少一位协作者 review，按意见在**同一分支**继续提交（不要 force push 覆盖 review 记录）。
4. 合并前确认：CI 通过、无冲突、提交信息干净。
5. 合并后删除远端分支，并更新 `CONTEXT.md`（现在到哪了、还差什么、最后更新人和日期）。

## 收工 / 交接

- 每次收工前更新 `CONTEXT.md` 的四块内容，让接手的人第一眼就知道进度。
- 确认 `git status` 干净、改动已推送，不留只存在本地的提交。

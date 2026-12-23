# AGENTS.md

任何 agent 进入本项目，先读本文件，再读 `CONTEXT.md`。

## 项目定位

`mini-agent-demo`：新建项目骨架，具体内容待填充。

## 文件职责

| 文件 | 作用 | 谁维护 |
|---|---|---|
| `AGENTS.md` | 常驻规则，所有 agent 进场先读 | 很少改 |
| `CONTEXT.md` | 当前状态快照（四块信息） | 每个 agent 边干边更新 |
| `.gitignore` | 不进仓库的文件清单 | 需要时补 |
| git 提交历史 | 改动流水账，commit message 写清"做了什么" | 每完成一小步 |

## 协作规则

1. 开工：读 `CONTEXT.md`，跑 `git log --oneline -10` 了解上一位 agent 做到哪。
2. 复现：按 `CONTEXT.md` 第 3 块把项目跑一遍，跑不通先补"怎么跑"。
3. 每完成一个可验证的小步：`git add . && git commit -m "中文说明：做了什么"`。
4. 每次收工或交接前：更新 `CONTEXT.md` 的四块内容，确认 `git status` 干净。
5. 不提交密钥、大文件、依赖目录；新类型文件先补 `.gitignore`。
6. commit message 用中文人话，写"做了什么 + 为什么"，不要写 "update" / "fix"。

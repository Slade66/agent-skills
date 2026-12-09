---
name: gpt-exec
description: 在 Antigravity 中将已确认的实施计划交给本机 Codex CLI（codex exec），由 Codex 修改代码并运行测试，再由 Gemini 核对改动和测试结果。用户明确要求用 Codex 执行当前计划时使用。
---

# 用 Codex 执行实施计划

## 确认计划和工作目录

先认准要做的是哪件事。用户对当前计划说“用 Codex 执行”，或输入 `/gpt-exec`，就按这份计划办。手头若有几份计划，一时分不清用户指的是哪一份，先请用户指出。

找到 Antigravity 当前会话对应的 Git 项目。如果会话开在 Git worktree 里，就用那一份工作目录。把确认后的完整计划存为该目录根部的 `PLAN.md`。文件里已经是这次的计划，就直接用它。如果里面写的是另一项任务，先确认新计划该存在哪里。

## 用 Codex 执行计划

在 Codex 动手前，运行 `git status --short`（列出有改动的文件，也包括 Git 还没跟踪的新文件）和 `git diff HEAD`（对照最近一次提交，查看已跟踪文件具体改了哪些行，包含暂存和未暂存的改动），记下项目里已有的改动。这样等它做完，才分得清哪些改动是这次做的。

在同一个目录运行下面的命令，让 Codex 按计划改代码并运行相关测试。本技能默认使用 `gpt-6.2-sol`，推理强度设为 `high`。如果终端找不到 `codex`，用 `command -v codex` 检查 CLI 是否在当前终端的搜索路径里。

```bash
codex exec --sandbox workspace-write \
  -m gpt-6.2-sol \
  -c 'model_reasoning_effort="high"' \
  '阅读项目根目录的 PLAN.md，按计划修改代码并运行相关测试。汇报改动、运行的测试命令、结果和未完成事项。'
```

### 常用选项

- `-s workspace-write` 或 `--sandbox workspace-write`（允许 Codex 修改项目文件）。只读分析时用 `-s read-only`。
- `-C "项目的绝对路径"`（指定在哪个目录执行）。终端已在目标目录时可以省略。
- `-m <模型名>`（指定本次任务使用的模型）。用户指定其他模型时，替换默认命令里的模型名。
- `-c 'model_reasoning_effort="high"'`（指定本次任务的推理强度）。用户指定其他档位时，使用所选模型支持的档位。
- `-o <文件路径>`（把 Codex 最后一条回复写到文件）。需要让 Gemini 读取本次总结时可用。
- `--json`（把运行过程输出为一行一条 JSON 事件）。需要用脚本读取运行过程时可用。
- `--worktree`（在新的 Git 工作目录里执行）。使用时确认 Codex 在新目录能读到 `PLAN.md`，结束后也在新目录检查改动。

## 核对代码改动和测试结果

等 Codex 退出后，对照 `PLAN.md` 验收。用 `git diff HEAD` 和 `git status --short` 与执行前的记录对比，确认这次改了哪些文件，新增文件直接打开查看。再看实际的测试输出，确认哪些测试通过、失败或尚未运行。

向用户汇报本次改动、测试结果和未完成的事项。如果 Codex 启动失败或中途退出，说明停在哪一步、终端报了什么错，以及退出前已经写入了哪些改动。

# 项目 AI Harness 模板

一套让 Agent（或几周后的你自己）能在陌生会话里安全接手项目的文件骨架。
核心不是文档，是**流程**：任务从哪来、能改哪里、怎么验、怎么留痕。

本目录是模板，不含任何项目实际内容。接新项目时整套复制到该项目根，按 `README.md` 的步骤填实。

## 先读谁

| 你要做什么 | 打开 |
|---|---|
| 理解这套东西怎么运转 | `HARNESS.md` |
| 接入一个新项目 | 本文件「三步接入」 |
| 填项目元信息、模块表、验证命令 | `manifest.yaml` |
| 看模块边界与依赖 | `context-index/module-map.json` |
| 建任务、写回执 | `backlog/README.md`、`audit/README.md` |
| 写执行计划 | `session/README.md` |

## 三步接入

```powershell
# ① 整套复制到目标项目根，重命名为 .ai
Copy-Item -Recurse "E:\harrness工程" "<新项目根>\.ai"

# ② 填 manifest.yaml：project / stack / permissions / verify / modules 五块全部填实
#    填不出 modules 说明还没想清业务域边界，先想清楚再动代码

# ③ 按实际模块复制五件套骨架
Copy-Item -Recurse "<新项目根>\.ai\spec\modules\_template" "<新项目根>\.ai\spec\modules\<模块id>"
Copy-Item -Recurse "<新项目根>\.ai\backlog\modules\_template" "<新项目根>\.ai\backlog\modules\<模块id>"
```

然后在仓库根建 `AGENTS.md`，内容与 manifest 对齐（人类可读版），再在 `decision-log/` 写第一条：为什么引入这套骨架。

## 结构

```
manifest.yaml                    总纲：元信息、权限边界、验证门禁、模块注册表
HARNESS.md                       入口契约：五成员、七步流水线、硬规矩、失败模式
README.md                        本文件
changelog.md                     工程级变更日志
spec/
  project-spec.md                架构与约束的唯一事实来源
  coding-rules.md                编码规范
  verify-rules.md                验证命令与门禁细则
  project-highlights.md          亮点专述（对外讲解、答辩、简历用）
  modules/_template/             模块五件套骨架
backlog/
  README.md                      命名、优先级、任务模板、流转规矩
  global/{active,finished}/      全局与跨模块任务
  modules/_template/{active,finished}/
context-index/
  module-map.json                模块文件范围、依赖、风险等级
  decision-log/_template.md      决策记录骨架
  snippet-registry/README.md     跨模块可复用片段登记
session/README.md                执行计划（三行）
audit/
  README.md                      回执与快照规矩
  receipts/_template.md
  diff-snap/  preview/  screenshots/
```

## 三条不可破

1. **没有回执不算完成**，回执必须有验证证据，不许写"应该没问题"。
2. **跨模块先立项**，碰共享代码必须先建 global 任务。
3. **契约先行**，改接口先改 `api-contract.yaml` 再改代码。

## 模板里哪些要删、哪些要留

删：所有 `<尖括号>` 占位、示例模块条目、示例任务文件。
# Vibecoding-Harrness
如何让新的编程工具快速识别自己的项目内容，完成自己新的需求，并非阅读整个项目文件，而是像人一样只读自己需要的部分

留：目录结构、五个 README、四份全局 spec 的章节骨架、五件套骨架、`module-map.json` 的 schema。

别删：`audit/receipts/_template.md` 与 `backlog` 里的任务模板，这是流程能跑起来的最小抓手。

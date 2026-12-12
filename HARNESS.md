# HARNESS.md：项目实现的 AI 协作骨架（入口契约）

> 任何 Agent（或几周后的你自己）接手这个仓库，先读这份文件，再读 `manifest.yaml`，然后只看目标模块的 `module-readme.md`。
> 这不是文档目录，是一套**强制流程**：任务从哪来、能改哪里、怎么验、怎么留痕，全部有文件承载。

---

## 1. 这套东西解决什么

不是提高"AI 写得快"，是防三件事：

1. **上下文丢失**：换一个会话、换一个 Agent，之前定过的决策和踩过的坑就没了，只能重新读一遍代码。
2. **边界失控**：Agent 顺手改了别人的模块、动了共享代码，改完看着能跑，实际埋了连带故障。
3. **验证口头化**："记得跑一下 build"没有强制力，最后交付了没编译过的代码。

对应三个机制：知识进文件（`spec` + `context-index`）、边界写死（`manifest.permissions` + `backlog` 立项）、验证成门禁（`manifest.verify` + `audit.receipts`）。

## 2. 五个成员，各管一件事

| 成员 | 回答什么问题 | 什么时候读 | 什么时候写 |
|---|---|---|---|
| `manifest.yaml` | 项目是什么、能改哪、怎么验、有哪些模块 | 每次开工第一份 | 模块增删、验证命令变化、权限调整 |
| `spec/` | 应该怎么做（架构、编码、验证、每模块五件套） | 动手前读目标模块 | 规则变化、接口契约变化 |
| `backlog/` | 有什么事要做、做到哪一步 | 开工取任务 | 新任务、任务流转 |
| `context-index/` | 之前定过什么、有什么能复用 | 不确定时查 | 做决策、发现可复用片段 |
| `session/` + `audit/` | 这次怎么干、干完怎么证明 | 全程 | 开工写计划、收工写回执 |

## 3. 七步流水线（不可跳步）

| 步骤 | 动作 | 产出 | 门禁 |
|---|---|---|---|
| ① 取任务 | 从 `backlog/*/active/` 挑，按 P0>P1>P2 | 任务 ID | 没任务不许开工，临时想法先落成任务文件 |
| ② 读上下文 | manifest → 目标模块 module-readme → 相关模块 api-contract | 无 | 读不出边界说明文档缺失，先补文档 |
| ③ 写计划 | `session/<任务ID>.md`，只写改动清单/验证命令/风险点 | 三行计划 | 写不出风险点说明没读懂影响面 |
| ④ 改代码 | 只在 `write_allowed` 内动；跨模块先立 global 任务 | diff | 越界即停 |
| ⑤ 跑验证 | `manifest.verify` 里 `must_pass=true` 的全部命令 | 命令输出 | 有一条失败就不得交付 |
| ⑥ 写回执 | `audit/receipts/<任务ID>.md` + `audit/diff-snap/<任务ID>.diff` | 回执与快照 | 没回执 = 任务未完成 |
| ⑦ 收尾 | 任务文件移入 `finished/`，module-readme 追加变更记录 | 归档 | 忘了这步，下次接手会重复评估同一个问题 |

## 4. 硬规矩（破了就不算完成）

1. **没回执不算完成**：回执要写清改了什么、怎么验的、验证结果、遗留。验证失败必须如实写，禁止"应该没问题"。
2. **跨模块先立项**：改动落在两个及以上模块，或碰 `shared_areas` 里的共享代码，先在 `global/active/` 建任务，再拆子任务。
3. **契约先行**：改接口先改 `api-contract.yaml`，再改代码，最后改前端调用。顺序反了必然对不上。
4. **决策留档**：任何"为什么这么定"的选择（选型、放弃某方案、改口径），写进 `decision-log/`，文件名带日期与序号。
5. **finished 永不删**：任务文件、回执、diff 都是资产，只增不删。
6. **不碰禁止区**：`write_denied` 里的路径（构建产物、依赖、上传目录、日志）一律不改，构建产物只由构建命令生成。
7. **中文统一**：文档、注释、提交说明用中文；代码标识符按语言惯例。

## 5. 怎么接入一个新项目

```
① 复制整个工程到 <新项目根>/.ai/
② 改 manifest.yaml：project / stack / permissions / verify / modules 全部填实
③ 删掉 modules/_template 之外的空模块，按实际业务域复制出模块目录
④ 建 AGENTS.md 放仓库根，内容与 manifest 对齐（人类可读版）
⑤ 在 decision-log/ 写第一条：为什么引入这套骨架
⑥ 把现有待办全部落成 backlog 任务，一个不留
```

`README.md` 里有可直接复制的命令。

## 6. 目录结构

```
<项目根>/
├── AGENTS.md                    # 人类可读入口（与 manifest 同步）
└── .ai/
    ├── manifest.yaml            # 总纲：元信息、权限、验证、模块注册表
    ├── spec/
    │   ├── project-spec.md      # 架构与约束的唯一事实来源
    │   ├── coding-rules.md      # 编码规范
    │   ├── verify-rules.md      # 验证命令与门禁
    │   ├── project-highlights.md# 亮点专述（对外讲解用）
    │   └── modules/<id>/        # 每模块五件套
    │       ├── module-readme.md
    │       ├── api-contract.yaml
    │       ├── data-model.yaml
    │       ├── module-rules.md
    │       └── test-plan.md
    ├── backlog/
    │   ├── README.md            # 命名、优先级、任务模板、流转
    │   ├── global/{active,finished}/
    │   └── modules/<id>/{active,finished}/
    ├── context-index/
    │   ├── module-map.json      # 模块文件范围与依赖（manifest 的索引版）
    │   ├── decision-log/        # YYYYMMDD-NNNN-短标题.md
    │   └── snippet-registry/    # 跨模块可复用片段
    ├── session/                 # 临时计划，任务结束可清理
    └── audit/
        ├── receipts/            # 回执，一任务一份
        ├── diff-snap/           # git diff 快照
        ├── preview/             # 界面截图（可选）
        └── screenshots/         # 多分辨率验收截图（可选）
```

## 7. 常见失败模式（都是真踩过的）

1. **文档写完就不管**：manifest 里的模块路径早就改了，Agent 按旧路径读空文件，然后自己猜。规矩：改目录结构必须同步 manifest 与 module-map。
2. **session 写成小作文**：三行计划变成三段分析，结果没人看。session 只写改动、验证、风险，结论沉到 spec 或 decision-log。
3. **回执写成流水账**：只记"改了 A、B、C"，不写验证证据。回执的价值在证据，不在清单。
4. **diff 存成二进制**：快照只存文本；图片、构建产物用 `git diff --stat` 代替。
5. **跨模块偷偷改**：最贵的错误。一次顺手改共享 service，能带出三个模块的连带故障，且很难回溯。
6. **验证命令与项目脱节**：`verify` 里写的命令在 CI 上根本不存在，或 `cwd` 写错。接项目第一件事就是把 verify 跑一遍，全绿再开始接活。
7. **回执与任务状态不同步**：任务移进 finished 但回执没写，等于没有凭证。
8. **decision-log 只记结论不记背景**：半年后看到"改为动态可配"，不知道当时否掉了什么方案，等于白记。三段式：背景、决策、影响。

## 8. 交付前自查

- [ ] 任务在 `active/` 时有对应 `session/<ID>.md`
- [ ] 改动全部落在 `write_allowed` 内；跨模块的有 global 任务
- [ ] `manifest.verify` 里 `must_pass=true` 的命令全部实际跑过
- [ ] `audit/receipts/<ID>.md` 写了改动、验证证据、遗留
- [ ] `audit/diff-snap/<ID>.diff` 已存
- [ ] 任务文件移入 `finished/`，末尾追加执行记录
- [ ] 契约变化同步到 `api-contract.yaml`，决策变化同步到 `decision-log/`
- [ ] `module-readme.md` 变更记录追加一行

## 9. 和"写文档"的区别

普通文档追求"讲清楚"，这套骨架追求"能被执行"。判断标准很简单：

- 一条规则如果 Agent 违反了不会被发现，它就不该写进这里。
- 一个文件如果没人需要读第二遍，它就不该存在。
- 一处边界如果只能靠人记，那就必须落到 `permissions` 或 `backlog`。

## 10. 变更记录

- v1.0（2026-12-09）：模板化首版。五成员 + 七步流水线 + 七条硬规矩 + 八条失败模式，从一套已跑过 40 余个真实任务的 `.ai/` 骨架抽出通用结构。
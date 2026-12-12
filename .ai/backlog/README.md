# 任务池（backlog）

任务不是待办清单，是**改动授权凭证**：没有任务就不许动代码，跨模块改造必须先在 `global/` 立项。

## 目录约定

```
backlog/
├── global/
│   ├── active/     未完成：架构调整、跨模块改动、CI/部署、共享代码
│   └── finished/   已完成（保留，永不删）
└── modules/
    └── <module-id>/
        ├── active/
        └── finished/
```

## 命名

`<前缀>-<四位序号>-<短标题>.md`

- 全局：`G-0001-<短标题>.md`
- 模块：按模块分配二位前缀，例如 `AU-`（auth）、`AS-`（assessment）、`CM-`（community）、`AD-`（admin）。前缀表写进 `context-index/module-map.json` 的 `prefix` 字段，避免撞号。

## 优先级

| 级别 | 判定 | 处理时机 |
|---|---|---|
| P0 | 线上不可用、数据错误、安全问题 | 当天 |
| P1 | 核心链路体验受损 | 本迭代 |
| P2 | 优化、文案、性能 | 有空 |

## 任务模板

```markdown
# <任务ID> <标题>

- 优先级：P0/P1/P2
- 模块：<module-id> 或 global
- 创建：YYYY-MM-DD
- 负责人：<agent 名或 unassigned>
- 关联：<decision-log 文件名 / 其它任务 ID>

## 背景
（为什么要做，写现象或需求，不写"为了优化体验"这种空话）

## 验收标准
- [ ] 可验证的条件 1（能判定通过或不通过）
- [ ] 可验证的条件 2

## 影响面
（涉及文件 / 接口 / 表；是否跨模块；是否需要数据迁移）

## 执行记录
- YYYY-MM-DD：（做了什么，验证结果，回执路径）
```

## 流转

1. 新建 → 放 `active/`。
2. 开工 → `session/<任务ID>.md` 写三行计划。
3. 完成 → `audit/receipts/<任务ID>.md` 写回执 + `audit/diff-snap/<任务ID>.diff` 存 diff。
4. 移入 `finished/`，任务文件末尾追加执行记录。
5. 跨模块任务先在 `global/active/` 建任务，再拆子任务到各模块，禁止直接改。

## 当前队列

> 保持这张表与实际文件一致。每次建任务、归档任务都来改这里，否则它会迅速过期变成噪音。

- `<global/active/xxx.md>`：<一句话状态>
- 其余模块 `active/` 为空。

## 已关单

- `<global/finished/xxx.md>`（<一句话结果>，见 `audit/receipts/<ID>.md`）
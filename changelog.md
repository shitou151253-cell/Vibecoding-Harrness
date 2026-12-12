# 全局变更日志

记录工程级变化：结构新增、规范升版、字段口径调整。单个任务的改动写在该任务的 `audit/receipts/` 里，不写这里。

## 2026-12-09

- 建立模板 v1.0：从一套已跑过 40 余个真实任务的 `.ai/` 骨架抽出通用结构。
  - 五成员：`manifest.yaml` / `spec` / `backlog` / `context-index` / `session`+`audit`。
  - 七步流水线、七条硬规矩、八条失败模式，见 `HARNESS.md`。
  - 四份全局 spec 与模块五件套均给出章节骨架与填写指引。
  - `module-map.json` 提供 schema 与风险等级口径。
  - 空目录用 `.gitkeep` 占位，保证结构可随仓库传播。
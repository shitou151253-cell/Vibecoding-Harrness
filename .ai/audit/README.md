# 审计（audit）

这套骨架里唯一能证明"事情真的做完了"的地方。规则只有一条：**没有回执 = 任务未完成**，不得移入 `finished/`。

## receipts/ — 执行回执

每完成一个任务一份：`<任务ID>.md`。模板见 `receipts/_template.md`。

要点：

- 改动写清单，一行一个文件，说明新增还是修改。
- 验证必须写**实际执行的命令和实际结果**，不是"应该没问题"。
- 未覆盖与遗留如实写。藏起来的遗留会在下一个任务变成事故。

## diff-snap/ — 变更快照

任务完成时保存 diff，便于回溯与复盘：

```powershell
git -C <仓库根> diff > <仓库根>\.ai\audit\diff-snap\<任务ID>.diff
# 未提交的改动都在暂存区时
git -C <仓库根> diff --cached > <仓库根>\.ai\audit\diff-snap\<任务ID>.diff
```

规则：

- 只存文本，不存二进制。
- 大文件改动用 `git diff --stat` 代替全文。
- 快照不必美好，但必须是当时真实的 diff，不许事后补写。

## preview/ 与 screenshots/ — 视觉证据（可选）

- `preview/`：界面改动前后对比图，文件名 `admin-model-list.png` 这种能自解释的。
- `screenshots/`：多分辨率验收截图，例如 `screen_1440x900.png`。

有 UI 改动的任务，最好留一张。文字描述"样式调整完成"没人能判断对不对。

## 每次收工的自查

- [ ] 回执里的每条验证命令都真跑过
- [ ] diff 快照已生成
- [ ] 任务文件已移入 `finished/` 并追加执行记录
- [ ] `backlog/README.md` 的「当前队列」已更新
- [ ] 接口或表变化已同步到对应 `api-contract.yaml` / `data-model.yaml`
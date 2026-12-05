# 总指挥模式（dsh-chief-mode）

> Tiered leadership agent presets for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness):
> a decision-only **chief** agent delegates all execution to **low-effort executor** subagents, with a rare high-effort escape hatch.

一个给 DSH 用的 Agent 预设包：主 Agent「总指挥」只负责想、决策、派工、验收、记账；实际动手全部交给低思考强度的「执行者」子代理。适合**时间跨度长、跨多个方面、容易把上下文撑爆**的复杂任务。

## 两个预设

| 预设 | 角色 | 思考强度 | 能做什么 |
|---|---|---|---|
| `chief`（总指挥） | 你要选的会话模式 | 跟随全局默认（建议 max） | 只有 read/glob/grep、`.lead/` 档案写入、todo、问用户、web_search、skill、subagent / subagent_hard、send_message / interrupt |
| `executor`（执行者） | 总指挥自动拉起 | 固定 `low` | 完整执行工具：bash/pwsh、读写文件、搜索、后台任务、web、skill、压缩 |

例外通道 `subagent_hard`：固定 `high`，用于极少数“必须深度推理、拆不开、失败代价高”的子问题；**能不用就不用**。

## 它解决什么

- 单会话长任务，上下文压缩后忘记资产、把看过的当新发现；
- 模型一直停在底层执行，不做决策；
- 思考强度开高上下文炸、开低质量差；
- 子代理闷头跑几十步、全英文、额度狂掉；
- UI 状态、实机操作模型看不懂。

做法：主 Agent 不读大段代码/日志，只装结论与计划；子代理低强度干活、报告落盘；`.lead/` 四件套档案抗压缩失忆；人类只做 UI、实机操作和价值判断。

## 安装

**要求**：DSH `0.2.2-rc.5` 或更高（依赖 Agent preset / subagent 能力）。

 具体见INSTALL.md
 
  (暂时没有上传到npm，不能在DSH中直接输入包名安装)

## 档案

工作区根目录 `.lead/`：

| 文件 | 内容 |
|---|---|
| `STATE.md` | 目标、阶段、已完成、进行中、卡点、下一步 |
| `ASSETS.md` | 安装包、脚本、工具、账号、端口、路径、版本、已知坑 |
| `DECISIONS.md` | 日期 / 决定 / 理由 / 被否方案（只追加） |
| `TASKS.md` | 待办 / 进行中 / 待验收 / 已完成 |
| `REPORTS/` | 执行者的详细报告；总指挥只读摘要 |

新会话接单会先读 `STATE.md`；如果 `.lead/` 属于另一个项目，会先归档到 `.lead/archive/<日期>/` 或询问，不直接覆盖。

## 已知边界

- 总指挥的强度来自全局默认模型设置；执行者默认固定 `low`，例外通道固定 `high`。
- 总指挥没有 shell，不能自己跑命令验证；验收靠执行者证据 + 抽查文件。
- `write` 是无条件的；“写前先读、禁止覆盖、旧项目先归档”目前由 persona 约束，不是工具层强制。
- `subagent_hard` 成本高，规则是“三条件 + 一次最多一个 + 必须记档”。
- 预设提示词是中文、面向中文工作流；执行者汇报强制中文。
- 这套模式适合可拆解、契约先行的开发/移植/测试任务；探索性逆向、UI 手感、强串行人机协作收益会打折。

## License

MIT

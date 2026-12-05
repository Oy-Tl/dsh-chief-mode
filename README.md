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

### 方式 A：本地 tarball（推荐，离线可用）

1. 拿到 `dist/local-dsh-chief-mode-1.4.0.tgz`
2. DSH → **Plugins** → **Add plugin**，填 tgz 的**绝对路径**（安装框支持 package name、Git 地址、tarball、本地绝对路径）
3. 安装完成后新建会话，模式选择器里选 **「总指挥」**
4. 想让它成为默认：在模式选择器里把「总指挥」设为默认

### 方式 B：Git 地址

**Plugins → Add plugin**，填本仓库地址：

```
https://github.com/Oy-Tl/dsh-chief-mode
```

安装框支持 Git 地址；首次安装会拉取依赖。

### 方式 C：包名

**目前没有发布到 npm，所以不能用裸包名安装。** 需要先发布到 npm（包名不能是 `@local/...` 私有前缀）。要发布的话，把 `package.json` 的 `name` 改成你自己的公开包名、版本号，然后 `npm publish`；之后别人就能在 Add plugin 里直接输入包名。

## 用起来是什么样

新会话第一句建议给清楚四件事：

```
目标：<最终要什么>
成功标准：<怎么算完成，最好可验证>
已知资产：<安装包/旧对话/代码/文档在哪>
约束：<时间、预算、不能动的东西>
```

总指挥会先复述目标、问 1-3 个关键问题、读/建 `.lead/` 档案、给 M0…Mn 计划；确认后开始派执行者。你可以：

- 在会话标题栏的「子代理」按钮里展开执行者树，点进去看它的完整过程，也可以直接和它对话；
- 需要操作界面/实机时，总指挥会写“打开什么、点什么、看到什么告诉我”；
- 主要成本在任务书和验收，任务书越清楚越省。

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

## 文件

```
package.json          DSH bundle 清单
cordis.patch.yml      两个 Agent preset 的完整声明
dist/*.tgz            安装包
```

## License

MIT

# 📊 模拟美股账户「基金经理」系统

> **⚠️ 免责声明**：本目录全部内容为**教育与模拟用途**，不构成任何投资建议。
> 系统不连接真实券商、不自动下单；所有「指令」均为模拟决策记录，实际操作由账户所有人自行判断执行。

## 这是什么

一套由 Claude 以「老师 + 模拟基金经理」身份运作的个人美股账户管理系统。
设计骨架参考 GitHub 高 star 项目 [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)（~2.2k★）：
本地 YAML 记账、每周复盘 workflow、core-satellite 结构、再平衡带与卖出纪律。

账户所有人风格：**长线、不追高、不杀低、稳妥为主**，并明确要求**教学模式**——每次复盘附一节小课，允许基金经理下达止损/止盈指令。

## 目录结构

| 文件 | 作用 |
|---|---|
| [`INVESTMENT-POLICY.md`](INVESTMENT-POLICY.md) | 投资策略书（IPS）：目标、纪律规则、止损止盈规则表 |
| [`SKILL.md`](SKILL.md) | 「基金经理」操作手册：每周复盘的标准流程（SOP） |
| [`portfolio/ledger.yaml`](portfolio/ledger.yaml) | 账本快照：现金、持仓、定投计划 |
| [`portfolio/transactions.yaml`](portfolio/transactions.yaml) | 只增不改的交易流水 |
| [`reviews/`](reviews/) | 每周复盘报告（含教学小课） |
| [`data/portfolio.json`](data/portfolio.json) | 面板读取的机器可读快照 |
| [`dashboard.html`](dashboard.html) | 可视化面板（GitHub Pages 直接访问） |

## 怎么用

1. **每周复盘**：Claude 按 `SKILL.md` 的 SOP 执行——抓最新价 → 重估账本 → 对照 IPS 检查纪律 → 记录定投 → 检查止损/止盈触发 → 写复盘 + 教学小课。
2. **查看面板**：GitHub Pages 部署后访问 `/portfolio-sim/dashboard.html`。
3. **修改策略**：先改 `INVESTMENT-POLICY.md` 并在复盘中记录原因——**策略变更必须留痕，禁止临时起意**。

## 运作原则（一句话版）

> 定投是主菜，个股是学费；规则写在纸上，情绪关在门外。

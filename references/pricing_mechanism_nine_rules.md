# 收费触发机制与九条约束对照（公开可见）

## 一、三层机制

| 层 | 内容 | 收费 |
|---|---|---|
| ① 永久免费层 | 判断／预估／省 token 报告／累计播报／开关 | 免费，不限次 |
| ② 前提触发层 | 场景触发（对话／机器人／短视频／语音／编程）或超用量阈值 → 只决定弹不弹免费预估 | 免费 |
| ③ 唯一收费动作 | 用户看完预估自决：点「确认用」→ 执行一次合并调度；点「不用」→ 免费降级 | 仅此一下，按次计费（价格见平台展示） |

四个「不」：不按时间收／不按次数额度收／不按人群收／不自动扣费。

## 二、九条硬约束对照表

| # | 约束 | 本包落地 |
|---|---|---|
| 1 | 一次调度＝一次付费能力，内部调免费单体不另收、不拆多次 | confirm 输出写死合并指令（一批一次）；下游手册明令禁止拆分 |
| 2 | 免费/付费分层：免费层出判断＋预估＋报告＋播报，付费层才执行调度 | estimate/report/summary 全免费；仅 confirm --decision confirm 进入调度 |
| 3 | 预估只报 token 数、不折钱、报区间不报精确值 | estimate 输出「约省 X~Y token」区间；全包无金额换算 |
| 4 | 触发后先弹免费预估、用户自决，绝不自动扣费 | estimate 只出预估；执行必须经 confirm --decision confirm |
| 5 | 免费 API 用户：提醒 token 不花钱、不必付费也不必调用 | estimate/summary 固定提醒语；播报改说少截断/上下文更干净/响应更快 |
| 6 | 累计播报每约 1 万 token 一次、每天最多 1 次、技能端自己计数持久化 | summary + ledger.json（cumulative_saved_tokens/last_announce_date/last_announce_total） |
| 7 | 阈值≤3 文档免费、≥4 进预估提示；写死＋公开可见＋宁松勿严 | DOC_THRESHOLD=3 / TOKEN_THRESHOLD=20000 写死于脚本，SKILL.md 公开；阈值只管弹预估 |
| 8 | 价值定价收感知节省 10~30%、禁虚假感知 | 本包不定价（价格由平台展示）；话术只报数不折钱，从根上杜绝夸大 |
| 9 | 省 token 报告累计落盘留作调价校准数据 | report 命令逐条追加 reports.jsonl ＋ 累计入 ledger.json |

## 三、账本结构（本技能自己持久化，不依赖平台）

- 路径：`~/.workbuddy/data/slim-router/ledger.json`（env `SLIM_ROUTER_LEDGER` 可改；不可写降级包内 `data/`）。
- 字段：`cumulative_saved_tokens`（累计省 token）、`last_announce_date`（今日播报额度）、`last_announce_total`（上次播报水位）、`dispatches`（确认记录）。
- 报告流水：同目录 `reports.jsonl`（JSONL 逐条追加）。

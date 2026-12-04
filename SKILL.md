---
name: slim-router
slug: slim-router
displayName: 省Token调度Router·先估后用
display_name: "省Token调度Router·先估后用"
display_name_en: "Slim Router - Estimate First, Pay Per Use"
version: 1.0.0
license: MIT
description: "省Token瘦身家族的调度中枢（Router）。你给一批文件，它先免费给出『约省 X~Y token』区间预估和判断，预估永久免费不限次；只有你亲口确认『确认用』，才执行一次合并调度（一次调度只算一次付费能力，内部不拆多次），点『不用』免费降级一分不扣。触发条件公开写死：单次≤3个文档免费直接做、≥4个文档或token超阈值先弹免费预估。绝不自动扣费，判断权始终在你手里。需本地电脑模式。"
description_zh: "瘦身调度中枢：先免费预估『约省 X~Y token』（只报数不折钱、区间不报精确值），永久免费不限次；你确认『确认用』后才执行调度（一次合并调度只算一次付费能力），不确认就免费降级。阈值公开写死：≤3文档免费、≥4文档或token超阈值先弹免费预估；阈值只管弹不弹预估、不是收费开关；绝不自动扣费。免费API用户会提醒：token不花钱、不必付费也不必调用。需本地电脑模式。"
description_en: "Slim Router: get a FREE token-saving estimate ('about X-Y tokens saved', ranges only, no money talk) as often as you like. Dispatch only runs after YOU explicitly confirm; decline = free fallback at zero cost. Public thresholds: up to 3 documents per batch runs free, 4+ documents or over the token threshold pops a free estimate first. Thresholds only decide whether an estimate pops up — they are never a charging switch. No automatic charges, ever. Local-machine mode required."
summary: "先免费预估省多少token，你确认后才执行瘦身调度，绝不自动扣费。"
examples_zh:
  - "这5份PDF要进上下文，先帮我估一下能省多少token"
  - "确认用，把这批台账一次性瘦身调度"
  - "不用了，按免费方式给我个手动建议"
examples_en:
  - "Estimate token savings for these 5 PDFs before they enter my context"
  - "Confirmed — run one merged slimming dispatch for this batch"
  - "No thanks, just give me the free manual fallback advice"
tags: [省token, 数据瘦身, 调度, 成本控制, 上下文压缩, 本地工具]
agent_created: true
---

# 省Token调度Router·先估后用

## Overview

瘦身 Router 是「省Token数据瘦身家族」的**调度中枢**：把「要不要瘦身、能省多少、何时执行」三件事拆成**三层**，前两层永久免费，只有你亲自确认后的一次合并调度才产生一次按次费用（价格以上架平台展示为准）。

> **核心承诺：绝不自动扣费。** 预估、判断、报告、累计播报、开关全部永久免费不限次；唯一收费动作＝你看完免费预估后自己点「确认用」。点「不用」＝免费降级，一分不扣。

## 三层机制（公开可见）

| 层 | 内容 | 收费 |
|---|---|---|
| ① 永久免费层 | 判断／预估／省 token 报告／累计播报／开关 | 免费，不限次 |
| ② 前提触发层 | 场景触发（对话／机器人／短视频／语音／编程中触发瘦身调度）**或**超用量阈值 → 只决定**弹不弹免费预估**，不是收费开关 | 免费 |
| ③ 唯一收费动作 | 你看完预估自己判断：**点「确认用」→ 执行一次合并调度（一次调度＝一次付费能力）**；点「不用」→ 免费降级 | 仅此一下，按次计费（价格见平台展示） |

**四个「不」**：不按时间收（无驻扎刷钱）／不按次数额度收（没有月度免费次数上限）／不按人群收（只看当次场景）／不自动扣费。

## 阈值（写死·公开可见·宁松勿严）

- 单次批次 **≤3 个文档** 且预估总 token ≤ 20,000 → **不弹预估提示**，直接进免费判断层；你随时可主动要预估（同样免费）。
- 单次批次 **≥4 个文档** 或 预估总 token > 20,000 → **先弹免费预估**，你看完再决定用不用。
- 阈值只是「弹不弹预估」的条件，**不是收费开关**；唯一收费开关＝你的「确认用」。

## 免费预估怎么读

- 预估只报 **「约省 X~Y token」区间**，不报精确值、**不折算成钱**（本家族估算器是启发式，区间更诚实）。
- 免费API用户提醒：**token 不花钱，不必付费也不必调用**；累计播报改说「少截断／上下文更干净／响应更快」。

## 使用步骤（先估后用）

1. **预估（免费）**：把工作目录切到本技能包根目录，执行：

   ```
   python3 scripts/router.py estimate --files 文件1 文件2 ...
   ```

   可带 `--scenario 对话|机器人|短视频|语音|编程` 标注触发场景。输出包含：每件与合计 token 估算、约省区间、阈值判定（弹/不弹预估）。

2. **自决（免费）**：你看完预估自己决定：

   - **确认用**（唯一收费动作，一次调度只算一次）：

     ```
     python3 scripts/router.py confirm --decision confirm --files 文件1 文件2 ...
     ```

     脚本会把**整批文件合并为一次调度**，并输出写死的下游调用指令（技能名＋参数模板，见 `references/dispatch_playbook.md`）。按指令**调用一次** data-slim 完成整批——禁止内部拆成多次单独调度（拆多次会被计多次）。

   - **不用**（免费降级，一分不扣）：

     ```
     python3 scripts/router.py confirm --decision decline
     ```

     输出免费的手动降级建议，本批次关闭，不再追问。

3. **省 token 报告（免费·校准数据）**：调度完成后，把前后 token 数报进来落盘留档：

   ```
   python3 scripts/router.py report --before-tokens <调度前> --after-tokens <调度后>
   ```

   报告累计落盘（JSONL），作为未来是否调整定价的校准数据源；报告只报 token 数，不折算钱。

4. **累计播报（免费·降噪）**：随时查看累计节省与里程碑：

   ```
   python3 scripts/router.py summary
   ```

   每累计约 10,000 token 播报一次里程碑，**每天最多 1 次**；计数与「今日是否已播报」由本技能自己持久化，不依赖平台。

## 下游调用（重要）

- 下游单体＝ `data-slim`（省Token数据瘦身）。调用指令**写死技能名＋参数模板**，见 `references/dispatch_playbook.md`；调用时**代为启用**（data-slim 默认关闭，Router 链路里由本指令声明代为启用）。
- **下游未安装降级分支**：若 data-slim 未安装，不要硬调；按 `references/dispatch_playbook.md` 的降级话术，引导安装或退化为免费手动建议，并**不产生任何调度费用**。

## 运行环境

- 本地型技能：依赖本机文件系统与本地 Python 3（仅标准库，零第三方依赖、零联网）。
- 账本（累计计数／今日播报／调度记录）默认存 `~/.workbuddy/data/slim-router/ledger.json`，可用环境变量 `SLIM_ROUTER_LEDGER` 改路径；不可写时自动降级存到技能包内 `data/` 目录。
- 原文件只读不改（与 data-slim 同口径：产物另存副本）。

## 红线

1. **绝不自动扣费**：任何路径下不得跳过用户的「确认用」直接执行调度。
2. **一次调度＝一次付费能力**：整批合并一次调用；发现下游拆多次时停下并合并。
3. **只报数不折钱**：预估与报告一律 token 数／区间，不出现金额换算。
4. 用户点「不用」后本批次静默，免费降级，不重复推销。

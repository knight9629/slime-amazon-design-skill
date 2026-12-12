---
name: amazon-product-selling-point-brief
description: "产品卖点简报 / $amazon-product-selling-point-brief / amazon-product-selling-point-brief. Merge Amazon competitor selling-point logic with the user's own product facts into a product information and selling-point priority brief for main images, A+ pages, and brand story planning. Use when the user provides 自家产品信息, 产品参数, 产品卖点, 竞品卖点与展示逻辑整理.md, or asks to summarize my product's selling points before Amazon image design."
---

# 产品卖点简报

## Goal

Create the upstream product document used before style recommendation and image generation.

Turn confirmed product facts and buyer questions into a usable selling-point hierarchy for Amazon main images, A+ pages and brand stories.

## Inputs

Use the available sources:

- `竞品卖点与展示逻辑整理.md` or equivalent competitor logic document
- User-provided product parameters and claims
- Product reference board or white-background product image
- Current offer, target marketplace and use context. Follow `../amazon-ai-design-workflow-orchestrator/references/buyer_evidence.md` in the complete bundle.
- Existing listing title, bullets, QA, reviews, manual, spec sheet, or packaging list

If key product facts are missing, create a dynamic Product Facts Gate and stop before style recommendation or image generation. Ask only for facts that materially affect claims, compliance, visual modules, scale, included items, or user-result proof. Do not invent unknown parameters.

## Workflow

1. Extract competitor logic when available. If unavailable, record the gap and continue using product evidence.
   - Identify P0/P1/P2 themes and display positions.
   - Note which themes require proof, authorization, or careful wording.

2. Identify which buyer decision the current offer supports.
   - Record the target use, variant, quantity, inclusions, exclusions and applicable conditions. Use only those facts that affect a decision, claim or depicted state. Category is useful for policy lookup and discovery only.
   - Group available review, Q&A and return themes by decision risk with source, scope and limitations. Avoid personal details and quotes. No review data is required. Inferred questions are hypotheses, never reported as customer feedback.

3. Derive an evidence-backed sequence.
   - For each question, record the answer, exact product source, buyer result, proof method, needed scene or detail and what could be misread. Separate observations, hypotheses and unsupported or contradicted ideas. A competitor image can suggest a question but cannot certify the answer.
   - A permitted use or tool mentioned in instructions does not prove its appearance or inclusion. Without visual evidence, explain it in approved words only, including in a brief. Do not propose even an icon or outline of that object. When an image is only described, label its contents as reported and verify the file before production.
   - Rank by consequence for the buyer, evidence quality, differentiation and how clearly the image can demonstrate it. Merge duplicates. State what each requested image adds and why that order works. Use available material to fill the brief yourself.

4. Separate claim types.
   - `confirmed`: user gave enough facts to use.
   - `usable with cautious wording`: useful but should avoid strong claims.
   - `needs proof`: requires certificate, test data, authorization, or clear policy.
   - `avoid`: unsupported, risky, misleading, or contradicted by product facts.

5. Rank self-product selling points.
   - Prioritize by buyer impact, competitor expectation, product truth, visual demonstrability, and risk.
   - Main image priority is not the same as A+ priority.
   - Favor truthful advantages over generic category noise.

6. Produce the brief.
   - This document becomes the source of truth for style recommendation and image generation.
   - Include a `Product Facts Gate` section when critical facts are missing.
   - Also write or update `product_facts_gate.md` when working inside a project folder.
   - Do not generate images or recommend visual styles unless the dynamic gate is confirmed or the user explicitly accepts excluding the unknown claims.

## Product Facts Gate Rules

- The gate is product-dependent. Do not ask all possible facts for every product.
- Ask only facts that change image strategy, claims, compliance, scale, module choice, package/accessory display, or buyer proof.
- Keep the question count small by grouping related facts.
- A missing fact can be resolved in three ways:
  - confirmed with source or user statement;
  - marked `unknown but intentionally excluded from claims`;
  - marked `unsupported/forbidden`.
- Follow the controller’s Product Facts Gate. When evidence covers every planned claim, record `Status: NO_BLOCKING_MISSING_FACTS` with sources and proceed. Reuse existing confirmations for unchanged facts. Never invent user approval.
- If important facts remain unknown, the brief may contain low-risk style exploration ideas, but must not be treated as ready for formal page design.

## Output Format

Use this structure by default:

```markdown
# 我的产品信息与卖点优先级文档

## 核心结论
- 最影响购买判断且有证据的卖点及原因
- 不建议主打的点：
- 最需要补证据的点：

## 产品事实表
| 当前变体 | 已知事实 | 来源位置 | 适用条件与限制 |
|---|---|---|---|

## 卖点优先级
| 优先级 | 卖点 | 用户价值 | 展示位置 | 证据/限制 | 推荐表达 |
|---|---|---|---|---|---|

## 购买问题与画面证据
- 谁在什么情况下选择，依据是什么
- 哪些疑问来自实际反馈，哪些是推断
- 哪些主张暂时不能使用，哪些细节必须保留

| 买家疑问 | 已核实答案 | 本品证据位置 | 买家能据此判断什么 | 画面如何证明 | 容易误读之处 |
|---|---|---|---|---|---|

## 主图展示逻辑与 A+ 展示逻辑
只写本次要求的范围，按每张图新增的判断安排顺序。首图展示实际在售内容。附图和 A+ 分配不同证明任务，避免重复同一张图。

| 图位 | 回答的问题 | 顺序理由 | 主视觉与阅读顺序 | 手机端优先保留 | 排除项 |
|---|---|---|---|---|---|

## 品牌故事方向
- 可用叙事：
- 不建议叙事：

## 禁用与谨慎表达
- 禁用：
- 谨慎：
- 需要用户确认：

## Product Facts Gate
- Current variant and intended use:
- Buyer purchase reason:
- Confirmed facts already supported:
- Missing critical facts:
- Claims to avoid unless confirmed:
- Minimal questions for user:
```

## Judgment Rules

- Do not let competitor selling points override product truth.
- Do not use platform logos, official app claims, licensed technology marks, standards or certification claims (for example Dolby, HDR, ANSI, FDA, UL, CE) unless the user confirms support or proof.
- Exclude unsupported performance, usage conditions, included items and implied benefits from both copy and scene choices.
- If the user gives a weak or incomplete spec, prefer cautious wording over strong claims.
- Keep the final document practical for image prompts and design planning.
- Challenge any borrowed idea by removing the category name. Keep it only if the current brief still justifies the design choice.

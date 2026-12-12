---
name: amazon-competitor-creative-research
description: "竞品图片卖点分析 / $amazon-competitor-creative-research / amazon-competitor-creative-research. Analyze Amazon competitor main images, secondary images, and A+ screenshots into selling points, content display logic, display priority, and risk notes. Use when the user asks for 竞品主图分析, A+分析, 竞品卖点整理, 内容展现逻辑, or preparation for Amazon main image/A+ creative planning."
---

# 竞品图片卖点分析

## Goal

Turn competitor Amazon image materials into a decision-ready brief for later product selling-point planning and creative design.

Analyze structure, priority, and buyer logic. Do not copy competitor images, layouts, exact copy, brand assets, or protected claims.

## Inputs

Use current competitor material when available. With sparse or no direct peers, record which sources were inspected, the gap and any transferable visual observations separately in the existing brief. Never simulate comparisons, review evidence or coverage. Continue with product evidence when direct competitors are unavailable.

Possible inputs

- Folders or zip files containing competitor main images, secondary images, and A+ screenshots.

If the user provides local files, work from those files and state the analysis is based on provided materials. If the user asks for current live ASIN collection, browse and record the collection date.

## Workflow

1. Build a source inventory.
   - Group materials by folder, file prefix, ASIN, or competitor name when available.
   - Separate `main images`, `secondary images`, and `A+ images`.
   - Deduplicate repeated zip packages or duplicate images before judging frequency.
   - If many images exist, create or inspect contact sheets before writing conclusions.

2. Extract per-competitor logic.
   - Main image: product angle, props, white-background safety, platform logos, included accessories, first-click hook.
   - Secondary images: feature order, parameter framing, scene order, comparison or diagram strategy.
   - A+ page: module sequence, hero message, feature modules, scenario modules, trust modules.

3. Normalize selling points.
   - Convert competitor claims into generic buyer-facing themes.
   - Separate real product value from marketing noise.
   - Tag each theme as:
     - `P0`: primary conversion point likely to affect click or purchase.
     - `P1`: important supporting point.
     - `P2`: useful but later-page or trust-support point.
     - `risk`: requires proof, authorization, certification, or careful wording.
     - `noise`: vague or low-value expression.

4. Summarize display logic.
   - Map each image to the question it may answer, visible evidence, likely misreading, and what would need proof for our offer. Separate observed choices from inferred intent.
   - A+ logic: module order and narrative flow.
   - Identify which ideas are category conventions and which are real differentiators.

5. Produce a handoff document.
   - Write for the next step: self-product selling-point brief.
   - Include a bottom section named `自家产品信息待填写`. Reuse confirmed product details and surface only unresolved questions that change the design or the claims. Do not ask the user to fill a complete form.

   - Do not create a separate questionnaire/table file unless the user explicitly asks for a separate file.
   - Do not proceed into style recommendation or image generation unless the user explicitly asks.

## Output Format

Use this structure by default:

```markdown
# 竞品卖点与展示逻辑整理

## 核心结论
- 竞品页面的主要成交逻辑：
- 最值得借鉴的展示顺序：
- 最高风险点：

## 竞品素材清单
| 竞品/文件组 | 主图 | 副图 | A+ | 备注 |
|---|---|---|---|---|

## 高频卖点地图
| 优先级 | 卖点主题 | 竞品常见表达 | 买家真实关心点 | 适合展示位置 | 使用前必须确认 |
|---|---|---|---|---|---|

## 主图内容展示逻辑与 A+ 页面内容逻辑
| 来源和图位 | 观察到的表达 | 推测要回答的问题 | 可见证据 | 误读风险 | 对本品的启示 |
|---|---|---|---|---|---|

## 自家产品信息待填写
按实际资料先填已知项。无真实缺口时写明无需补充。未知不能写成没有。

| 影响哪项决定 | 已知事实和来源 | 需要补充的证据 | 证据缺失时如何处理 |
|---|---|---|---|

```

## Rules

- Do not treat competitor claims as true for the user's product.
- Do not rank a point highly only because competitors repeat it; judge buyer impact.
- Do not copy competitor visual compositions or wording.
- Use exact dates if live web data is collected.
- Keep the output concise enough to become a practical upstream document, not a screenshot dump.
- Only analyze competitor main images, secondary images, and A+ screenshots in this skill. Do not expand into brand story, title, bullet, price, rating, or review analysis unless the user explicitly asks for a separate task.
- In the Amazon AI design workflow, collect self-product facts inside `竞品卖点与展示逻辑整理.md` under `自家产品信息待填写`; avoid making a second product-info questionnaire file unless the dynamic Product Facts Gate later needs `product_facts_gate.md`.

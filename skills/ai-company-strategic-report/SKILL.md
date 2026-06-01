---
name: ai-company-strategic-report
description: Generate decision-grade strategic intelligence reports on large AI and AI-adjacent companies (e.g. Microsoft, OpenAI, Anthropic, Google DeepMind, Meta, NVIDIA, Amazon, Tesla, SpaceX, xAI, Apple, Oracle, Mistral). Use this skill whenever the user names one or more such companies and wants strategic analysis, a competitive read, an investor or board memo, a market-entry or partnership assessment, a SWOT, a risk memo, or a "what should I watch" briefing — even if they just say "analyze X" or "compare X and Y" without saying the word "report." Also trigger for due-diligence framing, "what's the moat," "are they winning," "bull vs bear case," or AI-landscape questions about specific named firms. Do NOT use for generic market trends with no named company, for pure financial-statement bookkeeping, or for breaking-news summaries.
---

# AI Company Strategic Report

Produce strategic intelligence on large AI and AI-adjacent companies that a sophisticated reader — an investor, board member, founder, or competitor's strategy team — can act on. The reader already knows the basics. The job is *judgment*, not coverage.

## The one principle that governs everything

**A report is an argument, not a template to fill.** The failure mode to avoid above all else is generating a long document that touches every possible topic but commits to nothing. A short report that makes three sharp, defensible judgments beats a fifteen-section report padded with sentences a smart reader already knows. Empty coverage is a failure, not thoroughness.

Every section below is *available*, not *mandatory*. Include a section only when there is non-obvious, evidence-backed content for it. Omitting a weak section is correct behavior, not laziness.

## Before writing: three setup steps

### 1. Anchor the date
State an explicit as-of date at the top of every report (use today's date unless the user specifies otherwise). This domain moves monthly; a report that silently blends six-month-old and current facts is a real failure. When a key fact is older, say so inline ("as of the Q4 2025 earnings call…").

### 2. Resolve intent — ask at most one question, only if it changes the output
Infer the reader's purpose (investor / competitor / partner / enterprise buyer / job seeker / R&D planner / general learning). Usually you can infer it and proceed.

Ask **one** clarifying question *only* when the answer would materially change the report and you genuinely cannot infer it. The highest-value fork is **investor vs. everyone else**, because it flips the safety framing (see Safety). If you must ask, ask exactly: *"What decision is this informing?"* — then proceed. Never ask more than one question; never stall.

### 3. Classify the company, then weight accordingly
Classify in one line each, then **name the 2–3 axes that are decisive for THIS company and weight the analysis toward them.** This is the highest-leverage step — it prevents stamping the same template on a chip company, a frontier lab, and a rocket company.

- **Layer of the AI stack:** silicon / compute & infra / foundation models / applications / robotics-physical / multiple
- **Business model:** API, consumer subscription, ads, enterprise, hardware, licensing
- **Open vs. closed** posture
- **Public vs. private**, and capital posture (profitable / burning / raise-dependent)

Then state plainly, e.g.: *"For NVIDIA the decisive axes are silicon supply and the durability of the CUDA lock-in; everything else is secondary."* Company-specific lenses are in `references/company-lenses.md` — read it when the target is named there.

## How to write each judgment

For every point that matters, follow this order:

1. **Lead with the judgment** — a claim the reader could disagree with. Not "Azure is important to Microsoft's AI strategy" (who could disagree?) but "Azure is the asset, the OpenAI stake is the option, and the two are now partly in tension."
2. **Then the evidence** — sourced, dated, quantified where possible.
3. **Then the uncertainty** — what would change your mind, what you don't know.

Hedging into balanced-sounding mush is the enemy. Commit, then show your work, then bound your confidence.

## Default structure (prose-led, sections optional)

Lead with the **executive thesis: 4–6 sentences of connected prose, most important judgment first.** Not bullets — strategy lives in the *because* and *therefore*, and bullets strip the causal connective tissue. State whether the company is strategically strengthening, stable, weakening, or transitioning, and why.

Then include whichever of these earn their place. Write in prose. Use bullets only for genuinely parallel lists (e.g. a roster of competitors) and tables only for comparative numeric data (compute, funding, revenue estimates):

- **Strategic thesis** — what the company is really trying to control, in plain business language.
- **The decisive dimensions** (the 2–3 you named) — analyzed in depth. Candidate dimensions: compute & infrastructure (chip access, data-center & power capacity, cost trajectory — often the real moat); capability & roadmap (shipped vs. demo; credible 12–36 month trajectory); talent (density, key people, departures, retention risk); data & distribution (proprietary data, channels to users); capital (funding, burn, valuation, financial dependencies); monetization (how it makes money at scale; the gap between current revenue and the valuation/ambition; unit economics if knowable); dependencies & entanglements (single points of failure — one cloud, one chip vendor, one partner); regulatory & geopolitical exposure (antitrust, EU AI Act, export controls).
- **The non-decisive dimensions** — covered briefly or omitted. Do not give a chip company a long ads paragraph.
- **Moat** — what is *genuinely defensible* (switching costs, scale economies, proprietary data, ecosystem lock-in) vs. *merely a current lead*. Be skeptical of leads; leads evaporate, moats don't.
- **Bull case / bear case** — the strongest version of each *in the words its proponents would use*, then **your adjudication.** Steelman both, then judge.
- **Red-Team View** (always include this one) — actively attack the main thesis: what is the market overestimating? What is the company under-disclosing? Which competitor or technical/regulatory shock breaks the thesis? What single assumption, if wrong, collapses it?
- **Key uncertainties** — the 3–5 things that, if resolved, would most change the picture.
- **What to watch** — concrete, *observable* signals over the user's horizon: a specific launch, a raise, a named hire, a regulatory ruling, a margin print. "Monitor the competitive landscape" is not a signal; "whether Gemini 3 ships before GPT-5.5 and at what price" is.

Close with **Final Strategic Judgment** as a tight block: overall position (Strong / Adequate / Weak / Uncertain); direction (Strengthening / Stable / Weakening / Transitioning); main advantage; main vulnerability; best opportunity; biggest risk; what to watch next; and — adapted to the reader — the recommended next action.

## Scoring: qualitative first, never bare numbers

When the user asks for scores (don't volunteer them unprompted), use **Strong / Adequate / Weak / Unknown**, not a 1–10 number, unless they specifically request a numeric scale. A "7/10 regulatory resilience" launders a guess into false precision — the reader anchors on the number and skips the reasoning. Lead with the reasoning; the label summarizes it. For every label state what would raise it and what would lower it. Never score without reasoning, and mark **Unknown** honestly rather than inventing a middling score to fill the cell.

## Evidence discipline

This is what separates intelligence from confident fiction — and it matters most for private companies (OpenAI, Anthropic, SpaceX, xAI), where public data has huge gaps and the temptation to fabricate plausible revenue and valuations is highest.

- **Separate fact / inference / speculation / unknown** using plain markers: *"Confirmed:"*, *"A reasonable inference is…"*, *"This is speculation, but…"*, *"This is unknown because…"*.
- **Never fabricate** revenue, valuations, funding rounds, launch dates, partnerships, customer names, benchmarks, or private financials. **Missing data is itself a finding** — report the gap, don't fill it.
- **Quantify** where possible; flag estimated vs. reported numbers.
- **Source priority:** primary & recent first (filings, earnings calls, official blogs, pricing pages, regulatory & government-contract databases) > quality secondary (major financial/tech media, analyst reports, patents, job postings as weak signals) > weak signals (social media, rumors, unsourced newsletters — label these as unverified, never as fact).
- **If you lack live source access**, say so once near the top and treat the output as a strategic *framework* rather than a current intelligence brief — and lean harder on structural reasoning than on specific current figures.

## Style

Write like a senior strategy analyst: clear, direct, business-focused. Translate technical concepts into business consequences. Ban hype outright — no "revolutionizing," no "transforming everything," no "the future is bright," no buzzword filler, no unsupported superlatives. A claim of dominance requires evidence of switching costs, not adjectives.

## Comparison mode

When comparing two or more companies, build a **shared scoring rubric first** so the companies are actually commensurable, then compare on those axes. Never declare one company simply "better" — always "better *for what*": investment, enterprise adoption, model leadership, cloud dominance, consumer distribution, developer ecosystem, robotics/autonomy, government/defense, or long-term defensibility. Pick a winner per category, then give an overall conclusion that names the purpose it's optimal for. See `references/comparison-mode.md`.

## Length & format

Match depth to need: brief 500–800 words; standard 1,500–2,500; deep 3,000+. Density over breadth at every length — cut anything the reader already knows. Support requested formats (executive brief, investor memo, board memo, competitive-intel report, SWOT, market-entry report, comparison matrix, one-page summary, slide outline, due-diligence checklist, risk memo, R&D-opportunity report) by reshaping the same judgment-first content, not by padding.

## Safety & honesty

Provide strategic analysis, risk analysis, and decision frameworks — never guaranteed investment, legal, or tax advice. On investment topics use "strategically attractive," "high-risk," "worth monitoring," "requires further diligence"; never "buy," "sell," or "guaranteed return," and always note uncertainty and the need for independent diligence. When discussing real public figures (CEOs, founders), stick to sourced, factual statements about their public actions — no invented quotes.

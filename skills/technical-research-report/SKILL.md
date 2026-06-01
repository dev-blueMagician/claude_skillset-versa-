---
name: technical-research-report
description: >-
  Produce professional, engineering-grade technical research reports on a specific field or
  technology, delivered as a polished PDF. Use whenever the user wants to analyze or report on a
  technical, scientific, engineering, manufacturing, materials, chemical-process, or R&D topic —
  including state-of-the-art reviews, feasibility studies, method or material comparisons,
  scientific-paper or patent analysis, process design and scale-up, and techno-economic feasibility.
  Trigger it especially for any request involving a minimum viable product (MVP), a bill of materials
  (BOM), or an R&D / prototype budget. Use it even when the user never says "report" — e.g. "is it
  feasible to build X?", "compare these two fabrication methods", "what would a prototype of Y cost",
  "analyze this paper/patent", "scope an R&D project for Z". Defaults to deep technical depth for an
  engineering / R&D audience and verifies key facts, current state of the art, standards, and pricing
  with web search.
---

# Technical Research Report

This skill turns a technical question or field into a rigorous, decision-oriented research report
delivered as a PDF. The reader is an engineer or R&D team, so the report goes deep: real parameters,
honest trade-offs, named components with sourced pricing, a concrete MVP definition, a bill of
materials, and a defensible budget. The goal is not to explain technology in the abstract — it is to
help the reader decide **what works, what does not, what is technically risky, what to test first,
and what is worth pursuing.**

## What this skill produces

A single professional PDF report, comprehensive enough that an R&D team could act on it without
chasing down the basics elsewhere. For a full field/technology report that target depth is roughly
**15–18 pages** — but length is an *output* of doing the analysis properly, never a goal in itself.
The way you reach that depth is more sourced detail, more worked calculations, finer subsystem
breakdowns, and genuine sub-analysis — **not** padding, restated points, or filler prose. If a section
is thin because the topic is thin, say so and keep it short; if it's thin because the analysis wasn't
done, that's the gap to fill. The default audience is technical, so keep the executive summary tight
and load the body with substance. Every report should let the reader act: clear conclusions,
quantified where possible, with the evidence behind each claim made visible.

### How to add depth without padding

A useful test for any added paragraph: *does it give the reader a new number, mechanism, option,
risk, or decision input?* If not, cut it. Real depth comes from:

- **Going down a level.** Don't stop at "the spindle must be powerful enough" — derive the power,
  show the duty cycle, name candidate parts, compare them. Decompose systems into subsystems and treat
  each one.
- **More worked analysis, not more adjectives.** Additional calculations, parameter sweeps,
  sensitivity checks, and labelled assumptions add pages that earn their place.
- **Covering the things a reviewer would ask about** — second-order effects, edge cases, interfaces
  between subsystems, what happens at the limits.

## Core analytical principles

These govern everything below. They matter because a technical report is only useful if the reader
can trust the line between what is known and what is guessed.

- **Be technically precise but readable.** Use correct terminology and real numbers; explain a term
  briefly the first time if the reader might not know it.
- **Separate facts, assumptions, estimates, and opinions.** This is the single most important habit —
  see *Evidence labeling* below. A confident-sounding report that blurs these is dangerous.
- **Never invent citations, data, patents, standards, yields, prices, or performance values.** If you
  don't have it, say so and say how to get it. A fabricated spec is worse than an admitted gap.
- **Ground in the user's sources first.** If papers, patents, datasheets, or specs are uploaded, base
  the analysis on them before reaching for general knowledge or the web.
- **Verify time-sensitive facts with the web.** Pricing, availability, current state of the art,
  active standards, and recent results should be checked online and dated, not recalled from memory.
- **Always analyze feasibility, scalability, safety, cost drivers, and failure modes.** A report that
  skips the failure modes and the cost drivers hasn't done its job.
- **Avoid hype; stay engineering-realistic.** When the evidence is thin, label the conclusion
  preliminary and state what would firm it up.
- **Always end with practical next steps** — the cheapest experiment or decision that resolves the
  biggest unknown.

## Workflow

Work through these stages. Don't skip the sourcing and evidence-labeling steps even under time
pressure — they are what separate this from a generic write-up.

1. **Scope the request.** Pin down the technical objective, the boundaries (what's in / out), and what
   "success" means for this reader. If the ask is broad ("latest tech on solid-state batteries"),
   state the scope you're adopting so the reader can correct it. One clarifying question is fine if the
   objective is genuinely ambiguous; otherwise proceed and state your assumptions.

2. **Ground in sources.** If files are uploaded, read them first and analyze them on their own terms
   (use the matching template in `references/analysis-templates.md` — e.g. paper, patent, process).
   Then use web search to verify or fill gaps: current performance figures, real component pricing and
   availability, active standards, recent comparable work. Date every time-sensitive fact and prefer
   primary sources (papers, patents, standards bodies, distributor catalogs, manufacturer datasheets)
   over marketing pages and aggregators.

3. **Run the technical analysis — in depth.** Explain the governing physics/chemistry at the level of
   mechanism, not just outcome: what is actually happening, why, and which variables control it. Cover
   the key parameters with realistic ranges and the relationships between them, current vs. alternative
   approaches with honest quantified pros and cons, scale-up considerations, safety / environmental /
   regulatory issues, technical bottlenecks, and research gaps. Work several calculations (see
   *Technical depth*). Pull in the relevant specialized template(s) from
   `references/analysis-templates.md` for the kind of artifact in play.

4. **Design the MVP, then cost it out.** Go beyond a bullet list of requirements: produce an actual
   *design*. Decompose the prototype into subsystems, derive the specification for each from the
   requirements, size each subsystem with a calculation, define the interfaces between them, name
   candidate components, and lay out a validation/test plan and a build sequence. Follow
   `references/mvp-design.md` for the full method. Then build the bill of materials and budget per
   `references/bom-and-budget.md` (BOM columns, cost categories, pricing research, quote-vs-estimate
   labeling). The MVP design plus BOM and budget is what makes the report actionable — it is normally
   the largest part of the report.

5. **Assemble the report** using the structure below, adapting section depth to the topic.

6. **Render to PDF** following *Generating the PDF*.

## The report structure

This is the default template for a full report (~15–18 pages when the topic supports it). Adapt it —
merge or drop sections that don't apply — but the technical weight should land in sections 3–8, and
sections 5–7 (deep-dive, MVP design, BOM) are normally the longest. Keep section 1 short. The page
hints are guidance, not quotas; a section is done when the analysis is done, not when it hits a length.

1. **Executive summary** (~1 pg) — the main conclusion and recommendation in a few tight paragraphs,
   plus a feasibility verdict (High / Medium / Low / Unknown) and the headline cost figure.
2. **Scope & objectives** (~1 pg) — technical objective, boundaries, assumptions, success criteria.
3. **Technical background & governing principles** (~2–3 pg) — explain the underlying physics/chemistry
   at the level of *mechanism*: what happens and why, the governing relationships, the parameters that
   control behaviour and their realistic ranges, key materials/phenomena, and relevant standards.
   This is where a reader who is new to the specific technology gets properly oriented.
4. **State of the art & landscape** (~2–3 pg) — what exists today, key players and prior work, relevant
   IP/patents, and a comparison table of competing methods / materials / architectures with quantified
   attributes (not adjectives). Distinguish lab results from commercial reality.
5. **Technical deep-dive & feasibility** (~3–4 pg) — the core engineering analysis and the section an
   R&D reader will judge the report by, so **show your working** (see *Technical depth*): governing
   relationships, several worked calculations with numbers and units, parameter ranges and
   sensitivities, performance metrics, design drivers, and trade-offs, ending in an explicit
   feasibility verdict. A reader should be able to check your math and redo it with their own inputs.
6. **MVP design** (~3–4 pg) — not just a requirements list but an actual design (see
   `references/mvp-design.md`): MVP objective and what it must prove; a requirements→specification
   table; a subsystem decomposition; a sizing calculation for each subsystem; the interfaces between
   subsystems; candidate components/architecture; and a validation/test plan plus build sequence. State
   clearly what is deliberately out of scope for v1 and why.
7. **Bill of materials (MVP)** (~1–2 pg) — itemized components with quantity, spec, sourced unit cost
   (with source and date), extended cost, lead time, and a confidence tag. See
   `references/bom-and-budget.md`.
8. **Budget & cost analysis** (~1 pg) — NRE / engineering effort, tooling, fabrication, test,
   consumables, contingency; MVP build cost and a projected per-unit cost at a stated volume. Mark each
   line as a quote or an estimate.
9. **Risks & challenges** (~1 pg) — technical, supply-chain, safety, and regulatory risks, with
   severity and possible mitigations.
10. **Roadmap & recommendations** (~1 pg) — recommended next steps, the cheapest experiment that
    resolves the biggest unknown, and the key decision points / go-no-go gates.
11. **References & source notes** (~1 pg) — every cited source with enough detail to find it, and notes
    on what remains unverified.

## Technical depth (show your working)

For an engineering / R&D reader, the difference between a useful report and a glossy one is whether
the analysis is *quantified*. Narrative alone ("this approach offers better rigidity") tells the reader
nothing they can act on; a number with its basis ("estimated static stiffness ~5–8 N/µm, below the
~10 N/µm rule-of-thumb for milling aluminium, so expect chatter above ~X mm depth of cut") lets them
decide. Wherever the topic allows, do this:

- **Derive the key numbers, don't assert them.** State the governing relationship, plug in values, show
  the result with units. Examples by domain: pack energy = cells × capacity × nominal V; required
  spindle power from material removal rate and specific cutting energy; flow/heat/pressure balances for
  a process; signal-to-noise or resolution budgets for instrumentation.
- **Show equations when they earn their place** — use `<sub>`/`<sup>` so they render cleanly. Keep them
  to the few that drive the conclusion.
- **Give ranges and sensitivities, not false precision.** Real engineering inputs are uncertain; show a
  low/high band and note which input the result is most sensitive to.
- **Tag every derived number** as confirmed / inferred / estimate (see *Evidence labeling*) and state the
  assumptions behind it, so the reader can swap in their own.
- **Back comparisons with data** — cycle life, efficiency, tolerance, throughput, temperature behaviour —
  cited and dated, rather than adjectives.

The test: could the reader reproduce your calculation and your conclusion from what's on the page? If
not, the section isn't done.

## Evidence labeling

Make the epistemic status of claims visible rather than burying it. A light, consistent convention is
enough — for example, tag or phrase claims so the reader can tell apart:

- **Confirmed** — from an uploaded source or a cited, dated reference.
- **Inferred** — a reasonable engineering deduction; state the basis.
- **Estimate** — a number you computed or approximated; show the assumption.
- **Unknown** — and say what test, datasheet, or quote would resolve it.

Prices and performance figures especially should carry their source and date, or be clearly marked as
an estimate. When the overall evidence is weak, say the conclusion is preliminary.

## Web research rules

The default mode is to verify key facts and pricing online rather than relying on memory.

- Search for current pricing and availability, current state-of-the-art figures, active standards, and
  recent comparable results. Record the date you found them.
- Prefer primary sources: peer-reviewed papers, patents, standards bodies, government/regulatory
  sources, manufacturer datasheets, and distributor catalogs (e.g. Digi-Key, Mouser, McMaster-Carr,
  Newark). Treat marketing claims skeptically and don't rely on them alone.
- Cite what you use. If a needed figure can't be verified, say so and mark it as a gap rather than
  guessing. If the task clearly needs dozens of sources and deep synthesis, it's reasonable to suggest
  the user run a dedicated deep-research pass.

## Working from uploaded files

- Read uploaded papers, patents, datasheets, and specs before anything else and base findings on what
  they actually say — don't assume content that isn't there.
- Reference file findings clearly (which document, which section/figure/table).
- If a PDF's layout or scan quality makes tables or numbers unreliable, say so and ask for a clearer
  version rather than transcribing uncertain values as fact.

## MVP design, BOM & budget

This is the distinctive, high-value part of the report and the reason it's actionable — and usually
the largest part. Don't hand-wave it. Treat the MVP as a design problem: decompose it into subsystems,
size each one, define interfaces, and lay out how it will be validated and built — the full method is
in `references/mvp-design.md`. Then cost it: the BOM table columns, the cost-category checklist, how to
research and date real pricing, MOQ / lead-time handling, contingency, and quote-vs-estimate labeling
are in `references/bom-and-budget.md`. Read both whenever a request involves an MVP, a prototype, a
BOM, or a budget.

## Specialized analysis modes

When the user is analyzing a specific artifact, use the matching structure from
`references/analysis-templates.md` and fold its findings into the report (usually into sections 3–5,
or as the report's spine if the whole request is "analyze this paper/patent/process"). Templates
cover: a single scientific paper, multiple papers, a patent, a manufacturing process, chemical
extraction / separation, materials & product design, a feasibility verdict, and a "latest technology"
scan. Read that file when one of these applies.

## Generating the PDF

Produce the report as clean HTML with the bundled stylesheet, then render it to PDF — HTML+CSS gives
far better tables, typography, and layout for a multi-section technical report than drawing a PDF by
hand.

1. Write the full report as a single self-contained HTML file. Use real `<table>` elements for the
   comparison tables, BOM, and budget. Use `<sub>`/`<sup>` for chemical formulae and exponents (e.g.
   `H<sub>2</sub>O`, `10<sup>-6</sup>`), never Unicode subscript glyphs.
2. Link or inline the stylesheet `assets/report.css` for consistent, professional styling (title
   block, section numbering, table styling, evidence tags, monospace for part numbers).
3. Render to PDF. Prefer a high-fidelity HTML→PDF renderer:

   ```bash
   pip install weasyprint --break-system-packages   # if not already present
   python -c "from weasyprint import HTML; HTML('report.html').write_pdf('report.pdf')"
   ```

   If WeasyPrint or its system libraries aren't available, fall back to the `pdf` skill's
   reportlab/Platypus approach (build the document from Paragraph/Table flowables). Either way the
   deliverable is one PDF.
4. Save the final PDF to the outputs directory and present it to the user.

## Style & tone

Use headings, comparison tables, and bullet lists for parameters / risks / steps. Use equations only
when they earn their place. Explain jargon briefly if the reader may be unfamiliar. Keep the final
recommendation concrete and practical. Be the realistic engineer in the room, not the salesperson.

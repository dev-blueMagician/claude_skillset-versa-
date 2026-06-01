---
name: patent-technology-investigation
description: Investigate the major technologies disclosed in patents within a specified technical field — finding the key patents in that field and extracting their materials, compositions, concentrations, process parameters (temperature, pressure, time, pH), device structure, dimensions, tolerances, and performance data — so the technologies can be cited in research or evaluated for licensing. Use this skill whenever the user names a technology field, application, or product type (e.g., "adhesives for concrete", "lithium battery separators", "anti-icing coatings") and asks to survey the patent landscape, find major patent technologies, make a patent technology report, or license-in technology. Also use when the user names specific patents and wants a technical breakdown of materials, processes, devices, or performance. Trigger on technology transfer evaluations, R&D landscape scans, and patent literature reviews. Do NOT use for novelty searches, claim charts, or FTO — patent-prior-art-search handles those.
---

# Patent technology investigation

A structured workflow for surveying a technical field through its patent literature, identifying the major technologies disclosed, and producing a faithful technical brief for each — the materials, process conditions, device geometry, and performance data that an institutional researcher needs in order to (a) cite the patents accurately, (b) reproduce or build on the teaching, or (c) decide whether to pursue a license. The goal is a technology landscape report, not a novelty assessment.

## Two entry modes

The skill supports two starting points. Detect which one the user is in before proceeding.

- **Field mode (default)** — the user names a technology field, application, or product type but has not named specific patents. The workflow includes a discovery phase to identify the major patents before extraction.
- **Patent mode** — the user has already named one or more specific patents (by number, title, or PDF) and wants a technical breakdown without further discovery.

In field mode, do Phases 0 → 5. In patent mode, skip Phase 0 and start at Phase 1.

## Important framing

This is a technical reading of public patent documents, not legal advice and not a licensing recommendation. Include one short disclaimer in any written deliverable noting that the extraction is for research and licensing-evaluation purposes and that the user should consult patent counsel before relying on it for license negotiations or freedom-to-operate. One line is enough — don't be heavy-handed.

The reader is plausibly a researcher, R&D engineer, technology transfer officer, or IP analyst. Write for someone who can handle specifics: include units, ranges, and reference numerals. Do not soften or generalize numbers ("around 100°C" when the patent says "95–105°C" is unhelpful).

## When to start with clarifying questions

In field mode, ask once before searching if the scope is unclear:

- What's the technical scope of the field? (e.g., "adhesives for concrete" — epoxy, polyurethane, acrylic, MS polymer, cementitious bonding agents — all of these or a subset?)
- What's the intended downstream use: a literature-review section, a licensing scan, a competitive landscape, or reproduction in the lab?
- Any jurisdictions to prioritize (US/EP/JP/WO/KR/CN)?
- Any time window — are you interested in still-active patents only, or also expired/lapsed teaching that's free to use?
- Roughly how many major technologies do you want covered? (a typical report covers 5–10)

In patent mode, ask once if scope is unclear:
- Is the focus on a particular embodiment, working example, or claim — or the whole disclosure?
- What is the intended downstream use?

Don't over-interrogate. One pass, then proceed.

## The workflow

### Phase 0: Field discovery (field mode only)

Identify the major patents that define the technology field. The output of this phase is a ranked shortlist of 5–10 patents whose technologies will then be extracted in Phases 1–4.

**Step 0.1 — Frame the field**

Write a one-paragraph definition of the field as you understand it from the user, including:
- The technical function (what does the technology do?)
- The application context (where is it used?)
- The boundaries (what's included, what's excluded)
- Likely sub-categories (e.g., for "adhesives for concrete": epoxy, polyurethane, acrylic, MS polymer, cementitious slurries)

Show this framing to the user briefly and let them correct it before searching — getting the scope wrong here wastes the rest of the work.

**Step 0.2 — Build a search strategy**

Generate keyword groups *and* CPC/IPC classification candidates. Patent drafters use deliberately broad and unusual language, so go beyond the obvious keywords:

- **Direct keywords** — what the field is naturally called
- **Patent-ese synonyms** — broader/abstract terms patent drafters use ("composition for bonding", "method for adhering", "system comprising")
- **Adjacent terminology** — what people in other fields might call the same thing
- **Sub-category keywords** — for each likely sub-category from Step 0.1
- **CPC class candidates** — for "adhesives for concrete" you'd consider C09J (Adhesives), C04B (Lime, magnesia, cement, concrete), E04B (General building constructions). Include your best guesses and note uncertainty.

Compose 4–8 distinct search queries combining these. Each query should target a different angle (one keyword-led, one class-led, one focused on a specific sub-category, one looking for major industry players).

**Step 0.3 — Search**

Use `web_search` and `web_fetch`. Prioritize:

1. **Google Patents** (`https://patents.google.com/?q=...`) — primary source; covers USPTO, EPO, WIPO, JPO, KIPO, CNIPA with machine translation
2. **Espacenet** (`https://worldwide.espacenet.com/`) — better for EP/JP/PCT with original-language text
3. **Google Scholar** — for review articles that themselves cite the major patents in the field (a fast way to find the canonical references)

Search guidance:
- Run **multiple distinct queries**, not variations of the same query
- Aim for ~30–50 candidate references seen, narrowed to 10–15 you read in detail, narrowed to the 5–10 you'll deeply extract
- Note **priority dates**, **assignees**, and **citation counts** (highly forward-cited patents are often the field-defining ones)
- For each candidate, capture: title, ID/URL, priority date, assignee, one-line summary, and a quick relevance rating

**Step 0.4 — Select the major technologies**

From the candidate list, select 5–10 patents (or however many the user requested) that together represent the major technologies in the field. Use these selection criteria, in order:

1. **Coverage of sub-categories** — pick at least one representative patent per major sub-category so the report shows the field's breadth, not just one corner of it
2. **Industry leaders** — patents from the dominant assignees in the field
3. **Foundational patents** — earlier patents with high forward-citation counts that later patents build on
4. **Recent significant filings** — newer patents that signal where the field is moving
5. **Legal status diversity** — mix granted/in-force and expired/lapsed when relevant (expired patents are freely usable)

Briefly justify each selection in one line ("representative epoxy system from Sika", "foundational MS polymer chemistry from Kaneka, now expired", etc.). Show this shortlist to the user for confirmation before doing the deep extraction — the user may want to swap a selection.

### Phase 1: Identify and retrieve each patent

For each patent on the shortlist (in patent mode, for each patent the user named):

1. Resolve the canonical identifier. Patent numbers come in many forms (US10,123,456 B2; US 2020/0123456 A1; EP 3 456 789 B1; WO2019/123456; JP2018-123456A). Normalize to: country code + number + kind code.
2. Fetch the full document. Prefer in this order:
   - **Google Patents** — `https://patents.google.com/patent/<ID>` — full text, claims, drawings, family, machine translation
   - **Espacenet** — `https://worldwide.espacenet.com/` — better for EP/JP/PCT; original-language full text
   - **USPTO Patent Public Search** / **PatentCenter** — for US application file histories
   - **The original PDF** if the user uploaded one
3. Record: title, patent/publication number, kind code, filing date, priority date, publication date, grant date (if granted), assignee(s), inventors, jurisdiction, current legal status (granted / pending / lapsed / expired). Legal status matters for licensing — flag it explicitly.

If you cannot retrieve the full document (paywall, broken link, non-English with no translation available), say so clearly and proceed with what you have. Note the gap in the deliverable.

### Phase 2: Map the disclosure structure

For each patent, before extracting, read enough to understand its shape. Identify:

- **The problem statement** — what limitation does the inventor say they are solving? (usually in "Background" or "Field of the Invention")
- **The general solution** — the high-level approach, usually in "Summary of the Invention" or the first independent claim
- **Embodiments** — how many distinct embodiments are described? Note them
- **Working examples** — numbered Examples (Example 1, Example 2…) are where concrete materials, conditions, and measured results live. List how many and what each demonstrates
- **Drawings** — which figures show device structure, process flow, experimental data
- **Claim structure** — how many independent claims? What does Claim 1 cover? (Don't claim-chart it — just understand the scope.)

This map drives where to look in Phase 3. Skipping it leads to missing key details buried in Example 7 or Figure 12.

### Phase 3: Extract technical details

This is the core of the skill. For each patent, extract everything the patent discloses in the four categories below. Be exhaustive within each category for the embodiments and examples that matter. Default scope: every working example plus the preferred embodiment.

For materials and chemistry, see `references/materials_extraction.md` for the full checklist (compositions, weight/molar/volume percentages, purity grades, suppliers, particle sizes, molecular weights, solvent systems, catalysts, additives, etc.).

For mechanical and device extraction, see `references/device_extraction.md` for the full checklist (component list with reference numerals, dimensions, tolerances, materials of construction, assembly relationships, operating ranges, etc.).

The four extraction categories:

**A. Materials, compositions, concentrations**
- Every named chemical, alloy, polymer, or formulation
- Quantitative composition: wt%, mol%, vol%, ppm — preserve the units the patent uses
- Ranges *and* preferred values (patents usually give both: "0.1–10 wt%, preferably 1–5 wt%")
- Purity, grade, CAS number, supplier, trade name when given
- Physical form (powder, solution, pellet) and any pre-treatment

**B. Process parameters**
- Temperature (and ramp rates, dwell times)
- Pressure (absolute or gauge — note which)
- Time (reaction time, residence time, cure time)
- pH, ionic strength, atmosphere (inert / reducing / oxidizing)
- Flow rates, stirring speeds, applied voltages/currents
- Sequence — the order of operations is often as important as the values

**C. Device structure, dimensions, tolerances**
- Component inventory with reference numerals from the drawings
- Dimensions in original units (mm, μm, inches) plus tolerances if given
- Materials of construction for each component
- Geometric relationships (concentric, parallel, spacing X from Y)
- Operating envelope (load, speed, frequency ranges)
- Critical interfaces and seals

**D. Performance data / experimental results**
- Every reported numerical result: yield, conversion, selectivity, efficiency, strength, conductivity, lifetime, etc.
- The test method or standard used (ASTM, ISO, in-house procedure)
- Comparative examples — patents typically include "Comparative Example 1" showing what happens *without* the invention; capture these because they bound the claimed improvement
- Tables and figures: transcribe the data points, don't just describe them

When numbers appear in tables, reproduce the table structure faithfully.

### Phase 4: Verify and cross-check

Before writing the deliverable, for each patent:

- Re-read the **independent claims**. Does your extraction match what the claims actually require, or did you capture optional features from a dependent claim as if they were core? Flag the distinction.
- Check **internal consistency**. If Example 3 says "catalyst loading was 2 wt%" and Table 2 says "0.2 wt%", note the discrepancy rather than silently picking one.
- Confirm **units**. Convert nothing silently. If the patent uses psi and you need MPa, give both with a note.
- Identify any **explicit "do not" statements** — patents sometimes describe what *fails* (e.g., "below 80°C, no reaction was observed"). These boundary conditions are valuable.
- Note what is **conspicuously absent**. If the patent claims a coating but never names the substrate, flag that — it's a reproducibility gap that matters for licensing.

In field mode, also do a **cross-patent comparison**: build a comparison table across the shortlist showing how each patent approaches the same problem (different materials? different temperature windows? different performance metrics?). This comparison is often the most useful page of the whole report.

### Phase 5: Produce the deliverable

Default output: a **PDF report** using the `pdf` skill. Read `/mnt/skills/public/pdf/SKILL.md` before generating it. For a quick follow-up on a single narrow point, answer in chat without producing a PDF.

**Field mode report structure:**

```
# Patent Technology Investigation: [field name]

## 1. Field overview
- Definition and scope of the technical field
- Major sub-categories
- Key industry players (top assignees observed)
- Time window covered

## 2. Search strategy
- Keyword groups
- CPC/IPC classes used
- Queries run
- Sources consulted
(Brief — this shows your work and lets the user reproduce or extend the search.)

## 3. Major technologies identified
A summary table of the 5–10 selected patents:

| # | Patent no. | Assignee | Priority date | Legal status | Technology in one line |
|---|---|---|---|---|---|

## 4. Per-patent technology briefs
For each patent on the shortlist, a full section using the template below.

## 5. Cross-patent comparison
A comparison table or matrix showing how each patent approaches the field's central problem. Recommended dimensions (use the ones that fit the field):
- Material system / chemistry family
- Key process conditions (temperature, time, pressure)
- Device or structural approach
- Headline performance metric
- Distinguishing feature vs. the others

## 6. Field-level observations
- Which approaches dominate
- Where the field is moving (recent filings)
- Expired patents that are now free to practice
- Open technical problems still being filed against
- Patents most attractive for licensing-in (in-force, well-characterized, clean ownership)

## 7. Limitations and disclaimer
- Scope (jurisdictions, dates, languages covered)
- Translation caveats (machine-translated JP/CN/KR text)
- One-line disclaimer: this is a technical extraction for research and licensing-evaluation purposes, not a legal opinion.
```

**Per-patent brief template (used for each patent in Section 4 above, and as the full deliverable in patent mode):**

```
### [Patent no.] — [Short title]

**Bibliographic summary**
- Patent number / kind code:
- Title:
- Assignee(s):
- Inventors:
- Filing date / Priority date / Publication date / Grant date:
- Jurisdiction:
- Legal status:
- Source(s) consulted:

**Technical overview**
- Problem addressed (1 paragraph)
- General solution (1 paragraph)
- Embodiments disclosed (brief enumeration)
- Working examples (number and what each demonstrates)

**Materials and compositions**
[Tables organized by embodiment / example. Ranges + preferred values + units + suppliers where given.]

**Process parameters**
[Tables or structured lists. Preserve original unit system. Note sequence where it matters.]

**Device structure (if applicable)**
[Component table keyed to drawing reference numerals. Dimensions, materials, tolerances. Assembly relationships in prose.]

**Performance data**
[Reproduce data tables from the patent. Include test methods. Show comparative examples alongside inventive examples.]

**Claim scope (brief)**
A short non-legal summary of what the independent claim(s) cover, so the reader understands which of the extracted details are claimed versus disclosed-but-unclaimed. Not a claim chart.

**Reproducibility and licensing notes**
- Gaps or ambiguities (missing substrates, undefined "suitable solvent", unspecified test methods)
- Boundary conditions stated in the patent
- Internal inconsistencies, if any
- Items likely to require negotiated know-how transfer
```

**Patent mode report structure:** if the user named a single patent, produce just the per-patent brief above as the full deliverable. If they named several, produce one brief per patent plus a short cross-patent comparison section.

## Output conventions

- **Faithfulness over readability.** Preserve the patent's own terminology, reference numerals, and units. The user can re-derive a cleaner version; they cannot re-derive what you silently dropped.
- **Cite within the patent.** When extracting a specific value, note where it came from: "Example 3, Table 2" or "col. 7, lines 23–34" (US patents) or "paragraph [0042]" (US published applications, EP patents). This lets the user verify and lets them cite the patent precisely in their own work.
- **Distinguish claimed from disclosed.** A range in the specification is not necessarily the claimed range. Flag this where it matters.
- **Quote sparingly.** Paraphrase. When you must quote a defined term or a critical phrase, keep it under 15 words and put it in quotation marks with its location.
- **Honesty about gaps.** If a parameter isn't disclosed, say "not disclosed" — don't invent a typical value. Reproducibility gaps are themselves a finding.
- **Show the shortlist before deep extraction.** In field mode, getting the shortlist wrong wastes hours. Confirm it with the user before going deep.

## Common failure modes to avoid

- **Searching only obvious keywords.** Patent drafters obscure terminology deliberately; you need synonyms, abstractions, and CPC classes. For "adhesives for concrete", searching only those four words misses everything filed as "composition for bonding to cementitious substrates".
- **Picking 10 patents from the same assignee.** A landscape report dominated by one company's patents tells the user about that company, not the field. Force diversity across assignees and sub-categories during shortlist selection.
- **Summarizing instead of extracting.** "The patent describes a coating process at elevated temperature" is useless. The user needs "120–180°C, preferably 150°C, for 30 minutes under nitrogen (Example 2, paragraph [0058])".
- **Mining only the abstract and claims.** The technical meat is in the Examples and Detailed Description. Always read these.
- **Mixing embodiments.** Patents often disclose mutually exclusive variants. Keep each embodiment's parameters separate; don't blend them into a fictional composite.
- **Skipping comparative examples.** "Comparative Example" sections show what the inventor says doesn't work — they bound the claimed improvement and are licensing-relevant.
- **Ignoring legal status.** A lapsed or expired patent has a very different licensing implication than a granted, in-force one. Always check and report current status — and call out expired patents as a feature, not a flaw, when the user wants free-to-practice technology.
- **Trusting machine translations uncritically.** For JP/CN/KR patents, machine-translated chemistry and process terms can be wrong in ways that matter. Flag where you relied on translation and recommend native-language review for high-stakes details.
- **No cross-patent comparison.** In field mode, the comparison table across patents is often the highest-value page of the report. Don't skip it just because each per-patent brief is already long.

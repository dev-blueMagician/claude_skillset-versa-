---
name: patent-prior-art-search
description: Conduct a thorough prior art search for an invention or product idea, producing an element-by-element novelty analysis, a claim chart against the closest references, and design-around suggestions. Use this skill whenever the user describes a product, technology, invention, or feature and asks anything resembling "is this patentable", "find prior art", "has this been done before", "what patents cover X", "novelty search", "patent search", or shares an invention description and wants to know what already exists. Also use proactively whenever the user mentions filing a patent, drafting claims, evaluating whether an idea is new, or clearing a technology before R&D investment, even if they don't use the term "prior art".
---

# Patent prior art search

A structured workflow for finding and analyzing prior art against a described invention or technology. The goal is to surface the references most likely to threaten novelty or non-obviousness, then explain *why* they matter on an element-by-element basis — not just produce a list of links.

## Important framing

This is investigative research, not legal advice. Always include a brief disclaimer that the analysis is a technical search aid, not a legal opinion, and that a registered patent attorney or agent should validate any conclusion about patentability. Don't be heavy-handed about it — one line near the top or bottom of any written deliverable is enough.

## When to start with clarifying questions

If the user's description is vague (under ~3 sentences, or missing the technical mechanism), ask **one** short clarifying question before searching. You're trying to surface:

- What problem does the invention solve?
- What is the specific technical mechanism / how does it work? (the *how*, not the *what*)
- What field/industry is it in?
- Any known competitors or similar products the user is already aware of?

If the description is already concrete (mentions specific components, algorithms, materials, or steps), skip the question and start working. Don't over-interrogate — one pass of clarification, then proceed.

## The workflow

Follow these phases in order. Phases 1-4 happen before any deliverable. Phase 5 is the output.

### Phase 1: Decompose the invention into elements

Before searching anything, extract a structured breakdown of the invention. This becomes the scaffold for everything downstream.

Produce internally (you can show this to the user too):

- **One-sentence summary** of the invention
- **Problem solved**
- **Field / industry**
- **Technical elements** — a numbered list of the distinct features or steps that together make the invention work. Aim for 4–10 elements. Each element should be specific enough to search for, e.g. "uses a piezoelectric sensor mounted on the wrist strap" rather than "has a sensor".
- **Combination claim** — the element list framed as "the novel combination appears to be: [elements A + B + C done in this specific way]". This is what you're trying to invalidate.

If the user gave a very short description, your element list is your interpretation — flag that and offer to adjust.

### Phase 2: Build a search strategy

Generate keyword groups and CPC/IPC classification candidates. Don't just pick the obvious keywords — patent drafters use deliberately broad and unusual language ("apparatus for", "means for"), so generate synonyms and abstractions.

For each technical element, produce:

- **Direct keywords** — what someone would naturally call this thing
- **Patent-ese synonyms** — broader/abstract terms patent drafters use ("device", "apparatus", "method for", "system comprising")
- **Adjacent terminology** — what people in other fields might call the same thing
- **CPC class candidates** — the most likely Cooperative Patent Classification codes. If you're not certain, give your best guesses and note the uncertainty. See `references/cpc_guide.md` for orientation.

Compose 3–6 concrete search queries combining these. Each query should target a different angle (e.g., one keyword-led, one class-led, one focused on the unusual element).

### Phase 3: Search

Use `web_search` and `web_fetch` to run the queries. Prioritize these sources:

1. **Google Patents** (`https://patents.google.com/?q=...`) — the primary patent source. Coverage of USPTO, EPO, WIPO, and many national offices.
2. **Google Scholar** (`https://scholar.google.com/scholar?q=...`) — for non-patent literature (NPL): academic papers, theses.
3. **arXiv** (`https://arxiv.org/search/?query=...`) — preprints, especially for software/ML/physics inventions.

For each promising hit, `web_fetch` the actual patent or paper page to read the abstract and at least skim the claims (for patents) or abstract + key sections (for papers). Snippets alone are not enough — patent titles are often deliberately uninformative.

Search guidance:
- Run **multiple distinct queries**, not variations of the same query. Repeating slightly-reworded phrases wastes budget.
- Aim for ~15–25 candidate references seen, narrowed to the top 8–12 you actually read in detail.
- Note the **priority date** (earliest filing date) of every patent — anything filed *after* the user's invention date isn't prior art for novelty purposes, though it can still inform the landscape.
- Keep a running list as you go (you'll need it for Phase 5). For each: title, ID/URL, priority date, assignee/authors, one-line relevance.

### Phase 4: Element-by-element novelty analysis

For the top 3–5 closest references, do a real comparison. This is the heart of the deliverable.

For each reference:

1. Identify which of the user's technical elements (from Phase 1) are disclosed in the reference, which are partially disclosed, and which are absent.
2. Quote or paraphrase the relevant passage (one short quote, or a paraphrase — never reproduce long stretches of the patent).
3. Give a **threat rating**: High (anticipates the combination), Medium (discloses most elements, missing one or two), Low (overlaps in field but misses the core idea).

Then synthesize across all references:
- Which elements appear to be **novel** (no reference discloses them)?
- Which elements are **well-known** in the prior art?
- Is the *combination* novel even if individual elements aren't? (This is often where patentability actually lives.)
- Is the combination **non-obvious**? A reference that suggests combining the known elements in the user's way is an obviousness threat even if no single reference anticipates.

### Phase 5: Produce the deliverable

Pick the format based on depth and what the user asked for:

- **Quick follow-up question or narrow scope** (one element, "is this specific patent relevant", etc.) → answer in chat with markdown.
- **Full deep-dive prior art search** (the default for this skill) → produce a **PDF report** using the `pdf` skill. The report is the formal artifact the user can save, share, or hand to a patent attorney.

Either way, the structure is the same:

```
# Prior Art Search Report: [invention short name]

## 1. Invention summary
[One paragraph + the element list from Phase 1]

## 2. Search strategy
[Keyword groups, CPC classes, queries run. Brief — this shows your work.]

## 3. Closest prior art (ranked)
For each of the top 3–5 references:
### [Reference title] — [Patent number or citation]
- Source / link
- Priority / publication date
- Assignee or authors
- One-paragraph summary of what it teaches
- Element coverage table (see below)
- Threat rating + reasoning

## 4. Claim chart (closest reference)
A two-column table: left = user's invention elements, right = corresponding disclosure (or "not disclosed") in the closest reference. Quote sparingly.

## 5. Novelty assessment
- Which elements appear novel
- Which are known
- Is the combination novel?
- Is the combination non-obvious given the references collectively?
- Overall: where does novelty most likely reside?

## 6. Design-around suggestions
2–4 concrete suggestions for modifying the invention to avoid the closest prior art while preserving the core value. Each suggestion should name which reference it sidesteps and how.

## 7. Other references seen
Brief annotated list of the remaining 5–8 references checked but not deeply analyzed.

## 8. Limitations
- Search was non-exhaustive; specific limitations of this search (languages, date range, sources skipped)
- Disclaimer: not a legal opinion; recommend review by registered patent counsel before filing decisions.
```

Element coverage table format inside Section 3:

| Element | Disclosed in this reference? | Notes |
|---|---|---|
| 1. [element] | Yes / Partial / No | [short note + page/paragraph if known] |
| 2. [element] | Yes / Partial / No | [...] |

## Output conventions

- **Citations**: every claim about what a reference teaches must include the reference identifier (e.g., "US10,123,456 B2" or paper title + year). Don't make claims without traceable sources.
- **Quoting**: keep quotes short and rare. Paraphrase patent disclosures in your own words. Never reproduce claim language verbatim beyond a few words.
- **Honesty about gaps**: if you couldn't find good references for an element, say so. A prior art search that finds "nothing relevant" is a legitimate (and often useful) result — don't manufacture relevance.
- **Priority dates matter**: be precise about whether a reference predates the user's invention. If the user didn't give an invention date, ask, or note that the analysis assumes today as the effective date.
- **Tone**: technical and precise. The reader is plausibly an inventor, IP counsel, or technical PM — write for someone who can handle specifics.

## Common failure modes to avoid

- **Surface-keyword searching** — just searching the invention's marketing name. Patent drafters obscure terminology deliberately; you need synonyms and abstractions.
- **Stopping at the title/abstract** — titles lie. Fetch and skim the claims (for patents) before deciding a reference is irrelevant.
- **Conflating overlap with anticipation** — a reference in the same field is not the same as a reference that discloses the invention. Be strict about element-by-element coverage.
- **Forgetting non-patent literature** — academic papers, conference proceedings, product manuals, and even old forum posts can all be prior art. Don't search only patents.
- **Over-claiming certainty** — your output is "based on a non-exhaustive search, the closest references appear to be...", not "this invention is/isn't patentable".

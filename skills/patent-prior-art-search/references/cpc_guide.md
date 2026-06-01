# CPC classification quick guide

The Cooperative Patent Classification (CPC) system is a hierarchical code used by USPTO and EPO to categorize patents. Searching by CPC code is more reliable than keywords alone because it survives terminology drift.

## Top-level sections

Skim these to find the right section, then drill down via Google Patents class browser (`https://patents.google.com/?cpc=...`).

- **A** — Human necessities (agriculture, food, personal items, medical, sports)
- **B** — Performing operations; transporting (manufacturing, separation, packaging, transport)
- **C** — Chemistry; metallurgy (materials, polymers, biotech compounds)
- **D** — Textiles; paper
- **E** — Fixed constructions (building, mining, drilling)
- **F** — Mechanical engineering; lighting; heating; weapons; blasting (engines, pumps, HVAC)
- **G** — Physics (optics, measuring, computing — most software lives here, esp. G06)
- **H** — Electricity (electronic circuits, telecom, power generation/distribution)
- **Y** — General tagging of new tech (e.g., Y02 for climate change mitigation)

## High-value subclasses by domain

These are the ones you'll reach for most often. Always confirm by browsing actual patents — codes get reorganized.

**Software / ML / AI**
- G06N — Computer systems based on specific computational models (neural networks: G06N 3/02–3/10)
- G06F — Electric digital data processing
- G06Q — Data processing systems for administrative/commercial purposes
- G06V — Image or video recognition

**Hardware / electronics**
- H01L — Semiconductor devices
- H04L — Transmission of digital information
- H04W — Wireless communication networks
- H05K — Printed circuits

**Medical devices**
- A61B — Diagnosis, surgery, identification
- A61F — Filters, prostheses
- A61M — Devices for introducing media into the body
- A61N — Electrotherapy

**Mechanical**
- F16 — Engineering elements / units; general measures for ensuring functioning of machines
- B25J — Manipulators (robots)
- B60 — Vehicles in general

**Materials / chemistry**
- C08 — Organic macromolecular compounds (polymers)
- C12 — Biochemistry; beer; microbiology
- C22 — Metallurgy

**Energy / climate**
- Y02E — Reduction of greenhouse gas emissions in energy generation
- H02J — Circuit arrangements for AC/DC supply or distribution
- H01M — Processes/means for direct conversion of chemical energy into electrical energy (batteries, fuel cells)

## How to use this

1. From the invention's domain, pick 1–3 top-level subclasses likely to apply.
2. Use Google Patents to browse the actual subclass tree (`https://patents.google.com/?cpc=G06N3/02`) and look at a few representative patents to confirm you've found the right neighborhood.
3. Combine CPC filter with keyword query for high-precision searches:
   `https://patents.google.com/?q=KEYWORDS&cpc=G06N3/02`
4. If unsure between subclasses, search both and merge results — overlap is fine.

## When the invention spans multiple subclasses

This is common (e.g., a wearable medical device = A61B + H04W + G06F). Search each subclass separately rather than trying to find one code that covers everything. Each search will surface different references.

## Caveat

CPC codes are assigned by examiners and can be inconsistent. A novel-area invention may sit in an unexpected subclass because the examiner had to pick from existing options. If a keyword search keeps turning up patents in a subclass you didn't expect, follow that thread — the examiners may have already mapped the territory.

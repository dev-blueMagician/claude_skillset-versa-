# MVP, bill of materials & budget

This is the part of the report that turns analysis into a decision. It has to be honest: real parts,
real prices with dates, and a clear line between a quote you found and a number you estimated. A BOM
that looks precise but is built on guessed prices is worse than one that openly flags its
assumptions.

## 1. Define the MVP first

Before costing anything, write down the minimum viable prototype — the smallest build that proves the
core technical risk, not the finished product.

- List **must-have** requirements only. Everything else is explicitly deferred to a later version.
- State the target specs the MVP must hit (the few that matter), and what it deliberately does *not*
  do yet.
- Name the single biggest unknown the MVP exists to resolve. The BOM and budget should serve that.

## 2. Build the bill of materials

One row per component. Use a real table with these columns:

| Column | What goes in it |
|---|---|
| Item / part | What it is, plus a real part number where one exists |
| Function | Why it's in the build (one phrase) |
| Spec | The parameter that matters (value, voltage, tolerance, grade, etc.) |
| Qty | Quantity for one MVP unit |
| Unit cost | Sourced price — **include the source and the date** |
| Ext. cost | Qty × unit cost |
| Lead time | Stock / weeks; flag long-lead or sole-source items |
| Supplier | Distributor or manufacturer |
| Confidence | Quote / catalog price / estimate |

Guidance:
- **Get real prices.** Search distributor catalogs (Digi-Key, Mouser, Newark, McMaster-Carr, RS) and
  manufacturer pages. Record the price *and the date you found it* — prices move.
- **Respect MOQ and lead time.** Note minimum order quantities and anything with a long or single-
  source lead time; these are project risks, not footnotes.
- **Don't invent prices.** If a part can't be priced, leave the cost as an explicit estimate with the
  basis stated, or mark it "to be quoted." Never fabricate a number to make the table look complete.
- **Subtotal the BOM** and carry that figure into the budget as the per-unit hardware cost.

## 3. Build the budget

The BOM is only the hardware. A prototype budget also has to cover the work and the one-time costs.
Walk this checklist and include the lines that apply:

- **Prototype hardware** — the BOM subtotal × the number of MVP units you plan to build.
- **NRE / engineering effort** — design, simulation, firmware/software, integration. Estimate in
  hours × a stated rate; show the assumption.
- **Tooling & fixtures** — jigs, molds, test rigs, custom PCBs (NRE + per-board).
- **Fabrication / machining / assembly** — outsourced or in-house, including setup charges.
- **Test & measurement** — instruments, characterization, environmental or compliance pre-testing.
- **Software / licenses** — CAD, simulation, EDA, any per-seat or per-run costs.
- **Certification / compliance** — only if relevant; flag it as often-underestimated.
- **Consumables** — materials, reagents, spares burned during bring-up.
- **Contingency** — a stated percentage (commonly 15–25% for an early prototype). Say why.

Then present two headline numbers:
- **MVP build cost** — the all-in cost to get the first working prototype(s).
- **Projected per-unit cost at volume** — at a stated quantity, hardware only, clearly labeled as an
  estimate. Don't imply volume pricing you haven't sourced.

## 4. Label everything

Every cost line is either a **quote** (a real price you found, dated) or an **estimate** (something you
computed or assumed). Make that visible in the table or with a simple key. A reader scanning the budget
should instantly see how much of it is solid and how much is engineering judgment — that's what lets
them trust it enough to act on it.

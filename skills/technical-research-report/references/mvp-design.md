# MVP design

A requirements list is not a design. For an R&D reader to act, the MVP section has to show *how the
prototype is actually put together and why* — enough that someone could start building and testing from
it. This is normally the longest part of the report (~3–4 pages). Work through the steps below; adapt
the depth to the topic, but don't skip the sizing calculations or the validation plan — those are what
separate a design from a wish list.

## 1. MVP objective — what it must prove

State the single most important thing the prototype exists to resolve (the biggest unknown), and the
few measurable criteria that constitute success. The MVP is the cheapest build that answers that
question — not a shrunken version of the final product. Everything below should serve that objective.

## 2. Requirements → specifications

Turn each must-have requirement into a concrete, testable specification with a target value and a
basis. A table works well:

| Requirement | Specification (target) | Basis / source |
|---|---|---|
| e.g. "runs on a standard 48 V system" | 13S, 39–54.6 V window | matches existing motor/controller |
| e.g. "proves the core effect" | measure X to ±Y% | needed to beat control by a useful margin |

Keep v1 specs to the few that matter. List explicitly what is **deferred to v2** (and why) so the
reader sees the scope line.

## 3. Subsystem decomposition

Break the MVP into its functional subsystems (typically 4–8) and describe what each does and how they
connect. For a hardware build that might be structure/frame, motion or actuation, power, sensing/control,
and safety/containment; for a process rig it might be feed, reaction/treatment, separation,
instrumentation, and control. A simple block description of the architecture and the flow between
subsystems orients the reader before the detail.

## 4. Size each subsystem (the engineering core)

For every subsystem, do the calculation that sets its key spec — this is where MVP design earns its
pages. Show the governing relationship, plug in numbers, give the result with units, and tag the
assumptions (see *Evidence labeling* in SKILL.md). Examples of the kind of sizing to show: power/torque
or force budgets; flow rate and residence time; energy or heat balance; stiffness/deflection;
resolution or signal-to-noise; capacity and throughput. State the margin you're carrying and why.

## 5. Interfaces and integration

The subsystems have to work together, and interfaces are where prototypes fail. Define the important
ones: mechanical mounting and alignment, electrical connections and voltage/current limits, data/control
signals, fluid/thermal connections, and the human/operational interface. Note tolerances and anything
that must be matched across a boundary (e.g. a BMS voltage window vs. the cell, a pump's pressure vs.
the flow cell).

## 6. Candidate components / architecture choice

Name real, sourceable options for the major subsystems and say why the chosen one fits (this feeds the
BOM directly). Where there's a genuine choice (e.g. budget vs. premium, two architectures), give a short
comparison and pick one, stating the trade-off. Don't invent part numbers or prices — leave a gap or a
quote-only marker if you can't source it.

## 7. Validation & test plan

How will you know the MVP worked? Lay out the tests that check the success criteria from step 1:
what is measured, with what instrument/method, against what control or baseline, and what result
counts as pass/fail. Include the safety checks. This turns the prototype into an experiment with a
clear go/no-go.

## 8. Build sequence

A short ordered plan: what gets built/procured first, the natural integration order, and the early
de-risking step (often a single-subsystem or single-string test before full assembly). This makes the
budget's effort estimate credible and gives the reader a path to start.

---

**The test for this section:** could a competent engineer take it and begin building and testing the
MVP, knowing what to buy, how big each part should be, how the parts connect, and how they'll know it
worked? If not, it's still a requirements list, not a design.

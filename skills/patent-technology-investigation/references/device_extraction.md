# Device and mechanical extraction checklist

Use this checklist when extracting structure, dimensions, and operating parameters from a patent disclosing a device, apparatus, machine, or assembly. Cover every item the patent discloses; mark items "not disclosed" when the patent is silent.

## Component inventory

Patents number every part in the drawings. Build a complete inventory table:

| Ref. no. | Component name | First figure | Material | Function |
|---|---|---|---|---|
| 10 | housing | Fig. 1 | aluminum 6061-T6 | encloses sensor assembly |
| 12 | spring | Fig. 2 | stainless steel 304 | biases plunger upward |
| ... | | | | |

Pull the reference numerals directly from the patent. Include sub-components (10a, 10b). Note when the same part is shown across multiple figures.

## Dimensions

For every dimension the patent gives:

- Disclosed range AND preferred value (same pattern as materials: patents commonly say "1–10 mm, preferably 2–5 mm")
- Original unit (mm, μm, inches, mil) — preserve it; if conversion is needed, give both
- Tolerance if specified (±0.05 mm, H7/g6 fit)
- Which dimension on which feature, with reference numeral (e.g., "outer diameter of housing 10: 25.0 ± 0.1 mm")

If dimensions are shown only in figures without numerical values in the text, note this — figures are not to scale and dimensions read off a drawing are unreliable. Flag as a reproducibility gap.

## Geometric relationships

Capture relative positioning, not just absolute dimensions:

- Concentric / coaxial / parallel / perpendicular relationships
- Spacing between components (gap between 10 and 12: 0.5 mm)
- Angles (sensor 14 mounted at 30° to axis)
- Number and arrangement of repeating features (8 vanes equally spaced around hub 16)
- Stacking sequence in laminates or layered structures (substrate → primer → active layer → topcoat, with thicknesses)

## Materials of construction

For each component:
- Material specification (alloy designation, polymer grade, ceramic composition)
- Heat treatment or temper if relevant (e.g., "6061-T6", "annealed")
- Coatings or surface treatments (anodized, plated, polished to Ra ≤ 0.4 μm)
- Why the material was chosen, if the patent explains it

## Assembly and manufacturing

- Joining method (weld, braze, adhesive, threaded, press-fit, snap-fit)
- Seal type and seal material (O-ring, gasket, metal-to-metal)
- Fasteners (size, grade, torque if specified)
- Order of assembly when the patent describes it
- Any specified manufacturing process for individual parts (machining, casting, injection molding, additive manufacturing)

## Operating envelope

The conditions under which the device is intended to work — often the difference between a research prototype and a licensable product:

- Load range (force, pressure, torque) — both nominal and maximum
- Speed range (rpm, m/s, Hz)
- Temperature range (operating and storage)
- Environment (vacuum, inert atmosphere, immersed, IP rating)
- Power input (voltage, current, frequency)
- Duty cycle
- Service life or cycle count if claimed

## Performance specifications

Distinct from operating envelope — these are the *outputs*:

- Accuracy, precision, resolution
- Output range
- Response time, settling time, bandwidth
- Efficiency, power consumption
- Noise, vibration, EMI characteristics
- Anything measured in the test or experimental sections

Reproduce the data tables. Capture the test method or standard (ISO, ASTM, MIL-STD, manufacturer's internal procedure).

## Variants and alternative embodiments

Patents typically present a preferred embodiment plus alternatives. Each alternative may swap a component, change a dimension, or rearrange the structure. Keep these separate:

- Embodiment 1 (Figs. 1–3): preferred, fully dimensioned
- Embodiment 2 (Figs. 4–5): rotor 16 replaced with belt drive 116
- Embodiment 3 (Fig. 6): integrated sensor variant

Do not blend embodiments. A licensee needs to know which embodiment they are licensing.

## What to flag as a reproducibility gap

- A critical dimension shown only in the drawing, never quantified in the text
- A material described only functionally ("a suitable elastomer")
- A clearance or fit not specified
- A surface finish or tolerance left to "the skilled artisan"
- An electrical or control parameter mentioned but not bounded
- A feature shown in Fig. 5 but never described in the specification text

A licensing evaluator needs to know whether the device can actually be built from the patent alone, or whether negotiated know-how transfer will be required. Be explicit about what's missing.

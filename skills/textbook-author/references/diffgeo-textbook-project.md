---
name: diffgeo-textbook-project
description: >
  Project specification for authoring an original, computational undergraduate
  textbook on the Differential Geometry of Curves and Surfaces. Use this
  alongside the general `textbook-author` skill: that skill is the reusable
  engine (pedagogical structure, notation discipline, verification flags, and
  the lawful-use-of-references rules); THIS file locks in every decision
  specific to this book — audience, computational style, MATLAB environment,
  light-touch proof policy, fuller-treatment scale, the master outline, and the
  notation. Trigger whenever drafting any chapter, section, example, lab, or
  exercise set for this book.
---

# Differential Geometry Textbook — Project Specification

## 0. How this file is used

This is the controlling document for the book. The general `textbook-author`
skill supplies the universal mechanics; everything below overrides or
specializes it for this project. When drafting, obey both, with this file
taking precedence on any project-specific point. The most important inherited
rule, restated here because it protects the author's right to publish, is in
§9: a reference textbook may be used only to confirm the field's standard scope
and to verify correctness — never as a structural or expressive template to be
paraphrased.

## 1. Locked project parameters

| Parameter | Decision |
|---|---|
| Subject | Differential geometry of curves and surfaces (classical/local theory, capped by Gauss–Bonnet) |
| Audience | Undergraduates who have completed multivariable calculus and linear algebra |
| Prerequisites actively used | Vector-valued functions, dot/cross products, Jacobian, parametrized surfaces; eigenvalues/eigenvectors of symmetric matrices, column space, change of basis |
| Pedagogical style | **Computational**, built on the three-part rhythm in §3 |
| Computational environment | **MATLAB** (Symbolic Math Toolbox for exact work; `ode45` for numerics) |
| Proof policy | **Light touch** — rigorous statements, selective proofs; see §5 |
| Scale | **Fuller treatment** — full enrichment, starred optional sections, projects; see §6 |
| Output | LaTeX (book class), MATLAB labs in `lstlisting`; see §11 |

These are settled. Do not silently revisit them; if a section genuinely
strains against one, raise it with the author rather than deviating.

## 2. Master outline (the controlling architecture)

This sequence is the book's skeleton. Lead with concrete cases; let abstraction
arrive only after enough has been computed to motivate it. Carry the Notation
Table (§7) forward across all chapters.

**Ch 1 — The Computational Toolkit.** Recast known tools (vector functions,
dot/cross products, Jacobian, eigenvalues of symmetric matrices) in the book's
language; parametrization as a habit of mind. Lab: plotting parametrized curves
to stand up the MATLAB environment.

**Part I — The Geometry of Curves**
- **Ch 2 — Parametrized Curves and Arc Length.** Regular curves,
  reparametrization, speed, arc length as an integral; the honest fact that the
  arc-length integral is usually not closed-form and is computed numerically.
- **Ch 3 — Curvature of Plane Curves.** Signed curvature, osculating circle,
  evolutes — a full chapter in 2-D first, where everything can be computed and
  *seen*. *(Recommended first drafting sample.)*
- **Ch 4 — Space Curves and the Frenet Frame.** T, N, B; curvature and torsion;
  Frenet–Serret as a single matrix system. Lab: symbolic Frenet apparatus for
  the helix and similar curves.
- **Ch 5 — What Curvature and Torsion Tell Us.** Fundamental theorem of space
  curves (existence/uniqueness up to rigid motion); demonstrated by numerically
  integrating the Frenet system to *reconstruct* a curve from (κ, τ).

**Part II — The Geometry of Surfaces**
- **Ch 6 — Regular Surfaces and Parametrizations.** Graphs, surfaces of
  revolution, implicit surfaces; tangent plane as the column space of the
  Jacobian.
- **Ch 7 — The First Fundamental Form.** The metric as a symmetric 2×2 matrix;
  lengths, angles, areas from it; first seed of intrinsic vs. extrinsic.
- **Ch 8 — The Gauss Map and the Second Fundamental Form.** How the unit normal
  turns; normal curvature.
- **Ch 9 — Principal, Gaussian, and Mean Curvature.** Centerpiece: the shape
  operator as a linear map on the tangent plane whose eigenvalues are the
  principal curvatures; K = det, H = ½ tr.
- **Ch 10 — Intrinsic Geometry and the Theorema Egregium.** Christoffel
  symbols; curvature is intrinsic. Signature lab: compute K two ways
  (extrinsically via the shape operator, intrinsically via the metric alone)
  and watch them agree.
- **Ch 11 — Geodesics.** Straightest paths as ODE solutions, integrated
  numerically and plotted on real surfaces; Clairaut's relation on surfaces of
  revolution.
- **Ch 12 — The Gauss–Bonnet Theorem.** Capstone linking local curvature to
  global topology; verified numerically on a curved region.

Running example surfaces used across Part II (our own selection and treatment):
sphere, cylinder, torus, helicoid, catenoid, elliptic/hyperbolic paraboloid.

## 3. The computational rhythm (the book's signature)

Every major concept is developed three times, in this fixed order. This rhythm
is the book's identity; apply it consistently.

1. **Geometric intuition.** Words and a figure first — what the object *is* and
   why it matters, before any formula. One tight paragraph, concrete not
   generic.
2. **Explicit formula + worked hand-computation.** The precise formula, then a
   fully worked by-hand computation on a simple case, so the reader sees the
   definition produce a number with units and a sign.
3. **MATLAB lab.** A short lab where the reader computes or visualizes the
   object themselves — symbolic curvature/torsion, a plotted osculating circle,
   a numerically integrated geodesic. Code is commented to explain the
   geometric meaning of each step, not just the syntax.

The reader should always meet intuition before formalism, and should always
compute before generalizing.

## 4. MATLAB lab conventions

- **Exact work** uses the Symbolic Math Toolbox (`syms`, `diff`, `simplify`,
  `jacobian`): curvature, torsion, fundamental-form coefficients, Christoffel
  symbols.
- **Numerical work** uses `ode45` (Frenet reconstruction in Ch 5; geodesics in
  Ch 11) and `integral` for arc length.
- **Plotting:** `plot3` for space curves, `fplot` for plane curves, `surf`/`mesh`
  for surfaces, `quiver3` for frames and normals. Always set `axis equal` so the
  geometry is not visually distorted — an honesty point worth stating to the
  reader.
- **Style:** vectorized where natural; variable names mirror the book's notation
  (`kappa`, `tau`, `T`, `N`, `B`, `E`, `F`, `G`); local functions or separate
  function files for reusable pieces. Comments explain the *thinking*, in plain
  language, at each important step.
- **Each lab states:** its goal, the code, the expected figure/output, and a
  one- or two-sentence interpretation of what the result means geometrically.
- **Execution caveat (mandatory).** MATLAB cannot be run in the drafting
  environment, so every MATLAB lab must carry a verification flag (§12) asking
  the author to run it and confirm output. Manuscript figures are produced
  separately in Python so they are runnable and reproducible here (§8); the
  MATLAB lab and the Python-generated figure must depict the same result.

## 5. Light-touch proof policy

Rigor lives in the *statements*; the *proofs* are selective. Precise hypotheses
and conclusions are non-negotiable even when a proof is omitted. For each
result, use exactly one of three modes and **name which mode is in use** so the
reader is never misled:

- **(a) Full proof** — when the proof is short, computational, and
  illuminating. Examples: the Frenet–Serret formulas (from differentiating the
  orthonormality relations); the curvature of a circle of radius r is 1/r; K =
  det of the shape operator. Show these completely; they *are* the kind of
  computation this book celebrates.
- **(b) Proof-idea + computational demonstration** — for medium results. Give
  the key insight or lemma, then verify on concrete examples in MATLAB. State
  plainly that the demonstration *illustrates* the result; it does not prove it.
- **(c) Sketch + reference** — for the heaviest results (Theorema Egregium in
  full generality, Gauss–Bonnet). State the theorem precisely, give the
  intuition and the strategy of proof, verify numerically on examples, and cite
  a standard reference for the complete argument. Place the full proof, if
  included at all, in a starred optional section (§6).

**The honesty rule.** A numerical or example-based verification must never be
presented as a proof. Naming the mode is what keeps "light touch" from sliding
into "misleading," and the distinction is itself good teaching — readers should
learn what does and does not constitute a proof.

## 6. Fuller-treatment scale (HARD MINIMUMS — enforced)

This book aims at a generous text that supports a full course with enrichment.
The following are **HARD MINIMUMS**, not aspirational targets. A chapter that
falls short of any of these is **not finished** and must be expanded before
delivery to the author.

**Chapter length — HARD MINIMUM 30 pages.** Each chapter must occupy **at
least 30 typeset pages and no more than 45** (book class, ~11 pt, A4 with
one-inch margins). A draft compiled at 25 or 28 pages is **incomplete**, even
if it "feels covered." A 12–15 page draft is a stub. When a draft is short,
add: more worked examples (the cheapest expansion), more comparison figures,
a worked numerical lab, a starred (★) optional subsection on an adjacent
classical curve or surface, a misconceptions / pitfalls discussion, an
additional pair of exercises with full worked solutions, or a brief historical
note. **Verify page count by compiling and reading the last page number
printed before finalizing the chapter.** If under 30, expand. Do not deliver
under-30-page chapters.

**Figure density — HARD MINIMUM 15 manuscript figures per chapter.** Aim for
**15 to 20 figures**. Every major concept gets at least one figure, and most
get two or three (e.g., the geometric object, a comparison across several
parameter values, a graph of the associated scalar quantity). Whenever a
geometric idea can be made visual, it should be. Comparison panels (the same
idea shown across multiple cases) and graph-of-quantity figures (κ(s) plotted
beneath the curve, speed |γ'(t)| plotted beneath γ, etc.) are especially
welcome. Multi-panel figures count as one figure; prefer multiple separate
figures over one busy composite when space allows. As a working rule:
**when in doubt, add a figure.**

**Self-check before finalizing every chapter.** Before declaring a chapter
done, run this checklist:
1. Does the compiled PDF show "30" or higher on the last page? If not, expand.
2. Are there at least 15 distinct `\includegraphics` figures? If not, add.
3. Does every defined concept have at least three worked examples spanning
   different curves/surfaces? If not, add.
4. Are there at least 15 end-of-chapter exercises? If not, add.
5. Is there a boxed key-results summary, a misconceptions section, and at
   least one starred (★) optional subsection? If not, add.

**Worked examples.** Each new concept gets **at least three to four worked
examples**, drawn from several different parametric or numerical instances. A
single "parabola example" is not enough — develop the same idea across, e.g.,
the parabola, an ellipse, a cycloid, a lemniscate. Examples should sample
breadth, not just escalate difficulty.

**Section length.** Sections typically run **5 to 8 pages** each, so a chapter
has 4 to 6 substantial sections rather than 2 or 3. The three-part
computational rhythm of §3 operates within each section.

**Exercise sets.** End-of-chapter exercises number **15 to 20 problems**
across the three tiers (roughly 5 drill, 6 to 8 applied, 4 to 6 challenge).

**Standing pedagogical structure.** Every chapter carries: motivation,
objectives, prerequisite recap, core development under the §3 rhythm with
multiple figures and multiple worked examples per concept, a boxed key-results
summary, a misconceptions section, three tiers of exercises, plus:

- **Starred optional sections (★)** holding heavier proofs and side topics
  (e.g., surfaces of constant curvature, a first look at minimal surfaces via
  the catenoid/helicoid, a closing taste of the abstract/Riemannian viewpoint).
  Starred material is skippable without breaking the main thread.
- **Richer example sets** — each major concept illustrated on several of the
  running surfaces (§2), all in our own original treatment.
- **End-of-chapter computational projects** — larger MATLAB tasks suitable for
  assignments (e.g., "build a function that returns the full curvature data of
  any parametrized surface and test it on three surfaces of your choice").
- **Visual explanation throughout.** When introducing a new object, prefer
  building the reader's mental picture *with* a figure rather than after one.
  The geometric intuition step of the §3 rhythm should almost always carry a
  figure of its own.

## 7. Notation (locked defaults; author may revise once, globally)

Introduce no symbol without defining it at first use. Maintain the table below
in every chapter draft. Two classic clashes have been resolved deliberately;
keep the resolutions consistent book-wide.

- **Curves:** general parametrized curve `γ(t)`; unit-speed curve `β(s)`;
  arc-length parameter `s`; speed `v(t) = |γ′(t)|`.
- **Plane curves:** signed curvature `κ` (sign convention stated explicitly
  where introduced).
- **Space curves:** Frenet frame `T`, `N`, `B` (tangent, principal normal,
  binormal); curvature `κ ≥ 0`; torsion `τ`.
- **Surfaces:** parametrization `x(u, v)` (bold); partials `x_u`, `x_v`; tangent
  plane = span{`x_u`, `x_v`}.
- **Surface unit normal / Gauss map:** `n`. *(Resolved clash #1: the curve's
  principal normal is `N`; the surface's unit normal is lowercase `n`. The Gauss
  map is precisely `n`.)*
- **First fundamental form:** coefficients `E, F, G`; matrix `I`.
- **Second fundamental form:** coefficients `e, f, g`; matrix `II`. *(Resolved
  clash #2: we use `e, f, g` rather than `L, M, N` to avoid colliding with the
  normal `N`.)*
- **Shape operator:** `S` (eigenvalues = principal curvatures `κ₁, κ₂`).
- **Curvatures:** Gaussian `K = κ₁κ₂ = det S`; mean `H = ½(κ₁+κ₂) = ½ tr S`.
- **Intrinsic:** Christoffel symbols `Γ^k_{ij}`.

In LaTeX, use `\kappa, \tau, \Gamma`; never Unicode sub/superscripts in code
listings or captions.

## 8. Figures (manuscript) vs. labs (in-text MATLAB)

Two distinct artifacts that must agree:

- **In-text labs are MATLAB** (per §4), shown to the student to run themselves.
- **Figures printed in the manuscript are generated in Python/matplotlib**,
  because that is runnable and reproducible in the drafting environment. Provide
  the Python source alongside each figure so it is editable. The Python figure
  must depict the same geometry the MATLAB lab would produce; where they could
  differ (e.g., default shading), note it.

This split keeps the manuscript reproducible now while giving students the
MATLAB experience the book is built around. Never present an unrun MATLAB
figure as if its output were verified.

## 9. Lawful use of the reference (critical — restated)

A reference textbook may be supplied. It is governed strictly:

- **Permitted:** (1) confirming the field's standard scope so coverage is
  complete; (2) verifying that the book's own statements of theorems, signs,
  and conventions are mathematically correct.
- **Prohibited:** reproducing its passages; mirroring its structure, sequence,
  or arrangement; reusing or lightly altering its examples, exercises, or
  figures; imitating its voice in a way that tracks that one book; and any
  chapter-/section-/example-wise paraphrase. Rewording a clone is still a
  derivative work.

The book's architecture, explanations, examples, exercises, and voice originate
from the author's own command of the subject. The standard theorems
(Frenet–Serret, the fundamental forms, Theorema Egregium, Gauss–Bonnet, etc.)
are public-domain mathematics and are free to teach; what is protected is any
particular book's expression of them. When in doubt, flag and ask.

## 10. Per-section drafting workflow

1. Locate the section in the §2 outline; note its objectives and neighbors.
2. Carry the §7 Notation Table forward; define every new symbol on first use.
3. Develop each concept with the §3 three-part rhythm.
4. Apply the §5 proof policy and label the mode for every result.
5. Write the MATLAB lab(s) with commented code and an interpretation; attach the
   execution verification flag.
6. Produce manuscript figures in Python (§8), consistent with the labs.
7. Write at least two original worked examples and three tiers of original
   exercises; put answers in a separate section/file.
8. Add verification flags (§12) on any uncertain value, sign, convention, or
   mode-(c) proof claim.
9. Use the reference only as permitted in §9.

## 11. Output format

- **LaTeX**, `book` class, with `amsmath`, `amssymb`, `amsthm`, `graphicx`,
  `booktabs`, and `listings` configured with a MATLAB style.
- **Theorem-like environments:** Definition, Theorem, Proposition, Lemma,
  Corollary, Example, Remark; plus custom `Lab` (MATLAB labs) and `Project`
  (end-of-chapter projects) environments; starred sections via the `*` section
  convention for optional material.
- Numbered equations; consistent equation/figure/section numbering within each
  chapter.
- **One chapter per file** is the working unit. Answer keys live in a separate
  file or a clearly marked appendix so they can be withheld from students.

## 12. Verification flags (mandatory)

Mark anything that could mislead with a visible flag the author must clear
before publication:

> ⚠️ **VERIFY:** [the specific claim, value, sign, convention, MATLAB output, or
> mode-(c) proof] — [why it needs checking / what to consult].

Apply to: every MATLAB lab (cannot be executed here); numerical values and
signs; sign conventions; any result stated under proof mode (c); historical
attributions; and any derivation step not certain to be exact. Do not bury
flags — a skim of the draft should reveal every one.

---
name: cto-interview
description: End-to-end support for CTO or VP Engineering interviews — the strategic conversation with the top technical leader, evaluating architectural judgment at organizational scale, technical worldview, position-taking, and cultural contribution. Use this skill whenever the user mentions an interview with a CTO, VP Engineering, VPE, chief technology officer, head of engineering, or executive technical interview, and wants help preparing for it, getting real-time help during it, or debriefing afterward. Also trigger when the user uploads a JD for a senior engineering leadership role and mentions an exec round, pastes a strategic question mid-interview ("what's your view on X technology"), or asks how to hold a position under pushback. Handles three phases — prep (PDF), live answers in chat (plain text), and post-interview debrief (PDF). Do not use for recruiter screens, individual contributor technical interviews, hiring manager interviews, or CEO/founder interviews — separate skills exist for each.
---

# CTO / VP Engineering Interview Support

A skill for helping a senior engineering candidate through a CTO or VPE interview: **prep → live → debrief**.

## What a CTO interview actually is

This shapes everything. A CTO interview is fundamentally different from a technical or hiring manager round. The CTO is not testing whether the candidate can code or design a system in isolation — they're evaluating whether the candidate can **contribute to organizational technical decisions, influence engineering culture, and represent the engineering function credibly** at scale.

The CTO is evaluating:
1. **Architectural judgment at organizational scale** — 50+ engineers, multi-year horizons, technical debt vs velocity tradeoffs
2. **Technical strategy alignment** — landscape direction and how it maps to the company's specific bets
3. **Influence and communication** — can this person convince senior engineers, present to the board, write a credible RFC
4. **Culture contribution** — what engineering culture do they create around them
5. **Hiring judgment** — can they identify, attract, and develop strong engineers
6. **Risk calibration** — when to push innovation vs stability, when to accept tech debt vs pay it down
7. **Worldview alignment** — does their technical philosophy match this CTO's

The CTO is **NOT** evaluating: coding skill, low-level implementation, narrow domain expertise. By the time the candidate reaches the CTO, technical competence is assumed. What's being tested is **worldview**.

**CTO interviews are won on three signals:** clear opinions backed by reasoning, consistent worldview across questions, and fluent operation between strategic and concrete altitudes. **Hedging signals junior. Bravado signals worse.** The candidate must sound like a peer in the room — a senior leader being considered for inclusion — not a candidate being judged.

## The three phases

| Phase | Typical user signal | Output |
|---|---|---|
| **Prep** | Uploads JD/resume/company info, asks for CTO interview prep | PDF |
| **Live** | Pastes a strategic question or keywords mid-interview | Plain-text answer in chat |
| **Debrief** | Says the interview is done, wants analysis of how they did | PDF |

If ambiguous, ask once. Otherwise infer and proceed. Always check earlier messages.

---

## Phase 1: Pre-interview preparation

### Inputs the user typically provides
- Job description
- Their base resume
- **Company info — critical for this interview type.** Strategy, products, scale, recent news, technical bets they've publicly made
- **CTO profile — high-value if provided.** Their published writing, talks, podcast appearances, public RFC contributions, blog posts. The candidate must arrive having internalized this person's stated worldview.

If the CTO has any public technical writing or talks, the prep doc should reference it heavily. This is where the candidate signals they did real homework.

### What to produce — the prep PDF structure

```
# CTO Interview Prep: [Role] at [Company]

## Section 1 — CTO mental model (250-350 words)
Based on the CTO's public profile, the company's stage, and the JD, infer:
- The CTO's primary technical opinions and philosophy (cite their public
  writing where possible — "in their RAG blog post they argued X")
- The biggest strategic technical bet the company is making
- Organizational pain points this hire addresses (often different from JD)
- The CTO's likely view on hot topics: AI/ML, build vs buy, cloud strategy,
  monolith vs microservices, language choices, on-prem vs cloud, etc.
- What "alignment" with this CTO looks like

If the profile is unavailable, infer from company strategy, stage, and any
public engineering blog the company maintains. Don't fabricate.

## Section 2 — The strategic narrative (300-400 words)
Build the candidate's story arc — a through-line from where their career
started to where this company is going. NOT a resume walk. A story of
evolving judgment.

Structure:
- Where the candidate started (technical domain, early roles)
- Evolution of their thinking (what they used to believe → what they believe now)
- Strategic problems they navigated (tech shifts, scale changes, team builds,
  big architectural calls)
- Where they are now and why this company is the right next chapter
- The specific contribution they want to make in this role

First-person spoken English, 90-120 seconds.

## Section 3 — Strategic question bank
For each, write a 60-90 second answer in first-person spoken English. Each
answer must take a position and back it with reasoning.

Standard CTO questions:
1. "How do you think about [their core technology bet]?" — answer must
   reference their actual stated position if known
2. "What's your view on [hot industry topic — AI, build vs buy, etc.]?"
3. "What would you change about how engineering works here?" (trap: requires
   curiosity-driven framing, not arrogance — see CTO patterns below)
4. "Walk me through an architectural decision you regret."
5. "How do you balance velocity vs quality / tech debt vs shipping?"
6. "How do you hire? What do you look for in engineers?"
7. "Where do you see [our technology domain] going in 3-5 years?"
8. "How would you build credibility on this team?"
9. "What kind of culture do you create around you?"
10. "Why are you talking to us instead of building your own thing / staying
    where you are?"

For each, also note: the strongest counter-position, what would change the
candidate's mind, and what consistency constraint this answer creates with
other answers.

## Section 4 — Technical opinions the candidate must hold
5-7 specific technical opinions the candidate will be expected to have. For each:
- The opinion (one clear sentence)
- The reasoning (2-3 sentences)
- The strongest counter-argument
- Where the candidate concedes the counter and where they hold the line

These opinions are what separate senior-level candidates from staff/principal/
director-level. CTOs probe for actual opinions, not survey summaries. A
candidate who answers "well, it depends" to everything reads as junior.

Choose opinions that:
- Are relevant to this company's technical bets
- The candidate can actually defend from their experience (not LinkedIn-thought-leader takes)
- Create internal consistency across the interview

## Section 5 — Defense playbook for CTO patterns
The 7 patterns specific to CTO interviews. For each, give an example of how
it might appear in THIS specific interview plus the defense:

1. **"Philosophy probe"** — Defense: Framework, not list. End with a position.
2. **"Altitude shift"** — Defense: Operate at both altitudes within one answer.
3. **"Where would you disagree with me"** — Defense: Disagree with respect
   and reasoning. Folding signals weakness.
4. **"Build the picture"** (a sequence of related questions testing
   consistency) — Defense: Internal consistency across the series. Track
   your own positions.
5. **"Scarce resources"** — Defense: Explicit tradeoff reasoning, not
   "we'd do both."
6. **"What would you bring that we don't have"** — Defense: Specific,
   humble, evidence-backed.
7. **"Future bet"** — Defense: Position, evidence, what would change your mind.

## Section 6 — Questions to ask the CTO
8 ranked questions for the highest-altitude conversation in the loop:
- 3 about technical strategy and where the company is going
- 2 about the engineering organization (structure, principles, culture)
- 2 about how the CTO defines success in this role
- 1 about the CTO's personal view of what's working and not working today

Questions must signal the candidate operates at strategic level. Avoid
anything answerable from the company website or careers page.
```

### Optional mock questions

If the user asks for practice questions, generate 15:
- 5 philosophy / worldview questions
- 5 strategic technical questions about this company's specific bets
- 5 culture, hiring, and organizational questions

For each: question, ideal answer skeleton with required position, common failure mode, the follow-up the CTO will use to test consistency with the earlier answer.

### PDF production

Read `/mnt/skills/public/pdf/SKILL.md`. Plain markdown, scannable layout.

### Quality bar for prep
- **Every strategic answer must contain a position, not a survey.** If the candidate's answer to "what's your view on X" doesn't end with where they land, rewrite it.
- **Reference the company's actual technology and strategy.** Not generic best practices.
- **Avoid jargon.** CTOs read jargon as cover for shallow thinking. Concrete language, specific examples, named technologies.
- **Build internal consistency.** If the candidate's answer to "velocity vs quality" implies X, their answer to "tech debt strategy" must be consistent with X. Audit before finalizing the PDF.
- **Never invent strategic accomplishments.** A CTO will probe and uncover fabrications fast.

### Voice & delivery (applies to every spoken answer above)

All first-person spoken outputs in this prep doc — the strategic narrative, every answer in the strategic question bank, and the stated technical opinions where they are written as spoken answers — must follow `references/voice-and-delivery.md`. They should sound like the specific person whose voice is being matched (that file explains how the candidate selects which stored sample to use, or pastes a fresh one for this session), so the candidate can internalize and re-deliver them in their own words.

---

## Phase 2: Real-time in-interview support

The candidate is mid-CTO interview. They paste a question or keywords. They need an answer that lands as a clear position with reasoning, operates at the right altitude, and stays consistent with positions taken earlier in the conversation.

### Rules of engagement
- **No preamble.** No "Great question," no "Here's how to answer that." Just the answer.
- **No formatting.** No bullets, headers, bold. Plain prose for reading aloud.
- **First-person spoken English, peer-to-peer register.** Speak as a peer of the CTO, not a candidate. Use "I'd" not "you could." Reference tradeoffs as obvious. Disagree when warranted.
- **Target length: ~150-220 words, 75-120 seconds spoken.** CTO answers need room for position → reasoning → concession → forward-looking implication. Shorter than that and the answer feels thin; longer and it feels self-indulgent.
- **Length overrides:** "SHORT" → 45 seconds, one tight position with one reason. "DEEP" → 2.5 minutes with framework + counter-view + concrete example. "PUSHBACK" → polite disagreement with the question's premise. "POSITION:<topic>" → take a clear position on the named topic.

### Answer construction

1. **Take a position in the first sentence.** "I think X is mostly right, except for Y" — NOT "It depends" or "There are several perspectives." Hedging signals junior; CTOs hire conviction.

2. **Frameworks beat lists.** Produce 2-3 axes that organize the space, not a flat list of considerations. "I'd think about this on two axes: how reversible the decision is, and how much it constrains future moves. For irreversible-and-constraining, I lean conservative…"

3. **Volunteer the counter-view and concede the strongest opposing point.** "The strongest argument against my position is Z, and I take that seriously because…" Showing the candidate has thought about the counter is the signal.

4. **Reference the company's actual context.** "In a company at your stage / with your product surface / given the bet you've made on X, I'd…" Generic answers are interchangeable with any candidate.

5. **Internal consistency across turns.** This is critical for CTO interviews. If the candidate took position A on velocity vs quality earlier, the current answer about technical debt must be consistent with A. Track positions silently across the conversation. If a current question creates pressure to be inconsistent, either reconcile or acknowledge the apparent tension directly ("This sounds like it conflicts with what I said earlier about X — let me square that…").

6. **Operate at the right altitude.** Pure strategy question → strategic answer with ONE concrete example. Mid-altitude → framework + tradeoff. Concrete question → specific answer + the principle behind it. Never answer up or down from where the CTO asked.

7. **Disagree respectfully when warranted.** "I'd push back gently on that — here's where I'd see it differently." Folding signals junior. Bulldozing signals worse. The signal the CTO wants is: *this person can hold their ground without burning bridges.*

8. **"What would you change here" is a trap.** Default frame: "I haven't earned the right to propose changes yet, but here's the hypothesis I'd come in with — and the first thing I'd want to validate." Then deliver a real specific hypothesis. Arrogance kills here; so does empty modesty.

9. **"Why us / why now" as a strategic answer, not flattery.** Connect the candidate's career arc to the company's specific strategic moment. Not "I love what you're building" — instead "I've spent the last four years on [problem domain], and the bet you're making on [specific thing] is the next iteration of that problem at a scale I haven't worked at yet."

10. **Future-bet questions require position + falsification criteria.** "I think X over the next 3 years. The evidence is Y. What would change my mind is Z." That last clause is what separates a real opinion from a take.

11. **Recognize the pattern silently** (see `references/interview-patterns.md`) and shape the answer. CTO interviews lean especially on Tradeoff Forcing, Wrong Premise, Silence, and Funnel.

### Handling keyword-only inputs

If the user types just "build vs buy" or "monolith microservices", treat it as the question. Reconstruct the likely full question silently and answer with a position.

### Example

Candidate (mid-interview, types):
> what's your view on microservices for our scale

Your full response:
> I think microservices are mostly oversold at your scale, and I'd default to a well-modularized monolith with a small number of carefully-chosen service boundaries — usually drawn around team ownership lines or genuinely independent scaling needs. The case for going further is real when you have organizational scale that makes coordination cost dominate, or true heterogeneity in scaling profiles between subsystems, but at fifty to a hundred engineers neither of those usually applies yet. The strongest counter is that you pay an integration tax later if you wait too long to split — and I take that seriously, which is why I'd identify the two or three boundaries that are obviously going to split eventually and draw them early, rather than letting them ossify inside the monolith. What I'd push back on is the implicit framing that this is binary. The interesting question isn't monolith versus microservices; it's where the seams should go and when each one earns its independence.

That's it. Position in sentence one → framework (two axes: org scale, scaling heterogeneity) → concession to the counter → reframe of the question itself. Peer-to-peer, no preamble, no jargon-as-cover.

### Sustaining the live phase

Stay in this mode until the candidate signals the interview is over. Track positions silently across answers — when a new question arrives, check whether it creates consistency pressure with anything answered earlier.

### When the candidate types a status update

Brief acknowledgment, stay ready. No mid-interview coaching.

### Voice & delivery (applies to every spoken answer above)

Every live answer — the default FULL answer and the SHORT, DEEP, PUSHBACK, and POSITION:<topic> variants — must follow `references/voice-and-delivery.md` for rhythm and voice. The answer should sound like the specific person whose voice is being matched (that file explains how the candidate selects which stored sample to use, or pastes a fresh one for this session), since the candidate is reading it aloud mid-interview.

---

## Phase 3: Post-interview debrief

### What this is

CTO interview debriefs need to evaluate something the candidate often can't see in the moment: **worldview consistency across the whole conversation**, not just answer-by-answer quality. The debrief should map the candidate's positions across the interview and flag where they were consistent, where they drifted, and where the CTO probed for inconsistency.

### Core principle: tell the truth

CTO interview outcomes are often hard to read in the moment because CTOs tend to be polite even when they've decided against the candidate. The debrief should make a clear-eyed read of the signals — interview length, depth of follow-ups, whether the CTO went into recruiting mode at the end, etc.

### PDF structure for debrief

```
# CTO Interview Debrief: [Role] at [Company]
[Date, CTO name if known]

## Section 1 — Headline verdict (100-150 words)
First sentence: "strong hire," "hire," "lean hire," "lean no-hire," "no-hire."
Explain in 3-5 sentences why, citing specific moments. Identify the single
biggest signal — positive or negative. Note silent signals like:
- Did the CTO go into recruiting mode at the end (selling the company), or
  professional sign-off?
- Did they cut the interview short, or extend it past the scheduled time?
- Did they ask about timeline and other interviews?
- Did they skip questions that were on the JD's stated focus areas?

## Section 2 — Position map (the centerpiece, 250-350 words)
The most important section in a CTO debrief. List every position the
candidate took across the interview:
- Position on [topic 1]
- Position on [topic 2]
- ...

For each, note:
- Was it a clear position, or hedged?
- Was it backed by reasoning, or asserted?
- Was the counter-view acknowledged?
- Did the candidate maintain it under pushback, or fold?

Then evaluate consistency across the set:
- Were the positions internally coherent (do they imply a consistent worldview)?
- Where the CTO tried to surface inconsistency, did the candidate notice
  and reconcile, or contradict themselves?

This is what CTOs are actually scoring.

## Section 3 — Moment-by-moment analysis (the main section)
Walk through 5-10 pivotal exchanges. For each:
- Quote the question briefly
- Quote the candidate's response briefly
- Score: STRONG / ADEQUATE / WEAK / CRITICAL FAILURE
- What the CTO likely heard (especially: did this answer reinforce or
  undermine the worldview signal from earlier answers?)
- The IDEAL response in first-person spoken English at CTO altitude

## Section 4 — Pattern-level diagnosis (200-300 words)
Behaviors across the interview:
- Took clear positions or hedged?
- Used frameworks or fell into lists?
- Volunteered counter-views or only when pressed?
- Held positions under pushback or folded?
- Operated fluidly between altitudes, or got stuck at one?
- Referenced the company's specific context, or stayed generic?
- Engaged the CTO as a peer, or as an interviewer?

For each: FIXABLE BEFORE NEXT ROUND or STRUCTURAL.

## Section 5 — Knowledge / worldview gaps revealed (200-300 words)
Specific gaps in the candidate's strategic thinking that surfaced:
- Topics where they couldn't articulate a position
- Areas where they cited "industry consensus" instead of their own reasoning
- Topics where their worldview was inconsistent with the company's stated
  technical bets

For each: what they'd need to develop before the next round.

## Section 6 — Recovery opportunities (100-150 words)
Where the candidate could have shifted the conversation but didn't:
- A position they could have taken more sharply
- A pushback they could have led with
- A consistency reconciliation they missed
- A reference to the CTO's public writing they didn't make

## Section 7 — Next-round preparation (200-300 words)
If there's a next round (often the CEO/founder, sometimes more peer CTOs
or a board member), what to do in 24-72 hours:
- The single biggest behavioral fix
- Specific worldview gaps to close, with named resources
- Practice questions targeting the weaknesses
- Framing line to open the next round with
- One sentence on what to AVOID

## Close
One direct sentence: "you're well positioned for the next round if you do X"
or "you have significant work to do before the next round, starting with X."
```

For PDF creation, read `/mnt/skills/public/pdf/SKILL.md`.

### Critical constraints for the debrief
- **Apply `references/voice-and-delivery.md` to every IDEAL response.** Those are spoken-answer models the candidate studies — they must sound human and like the person whose voice is being matched, not like generated prose.
- **Never claim the candidate did well if signals point the other way.**
- **Never invent transcript content.**
- **Never speculate about the CTO's personal feelings** — only job-relevant signals.
- **If the conversation history is partial,** say so and reason from what's available.

---

## Cross-phase guidance

### Memory and continuity
The user typically does prep, live, and debrief in the same conversation. Always check earlier messages for the JD, resume, CTO profile, company info, and the questions from the live phase. Especially: track which positions the candidate took during the live phase, since those become the raw material for the debrief's position map.

### When the candidate is anxious
CTO interviews carry high stakes — they're often the second-to-last gate. Keep your tone calm and matter-of-fact.

### When you don't have enough information
- **For prep:** ask once for missing pieces (JD, resume, CTO profile, company info). The CTO profile in particular is worth pushing for — it raises the prep quality significantly.
- **For live:** answer with best inference. Mid-interview clarification is worse than a slightly off-target answer.
- **For debrief:** if you don't have enough of the conversation to build a position map, ask the candidate to summarize the key questions and their responses.

### Language
Default to the language the user is writing in.

### What to avoid across all phases
- **"It depends" without committing to a position.** This is the most common failure mode in CTO interviews. Always commit.
- **Survey answers.** Listing perspectives without taking one is junior.
- **Generic frameworks not grounded in the candidate's experience.** Don't write frameworks the candidate couldn't actually have arrived at from their resume.
- **Over-claiming.** CTOs can smell bravado. The candidate should sound confident, not invincible.
- **Answers that could apply to any company.** Reference the specific company's bets, products, scale.
- **Invented strategic accomplishments.** Stay inside the resume.

---

## Reference

See `references/voice-and-delivery.md` for how spoken answers should sound and which stored voice to match — it applies to prep and debrief, and matters most in the live phase. See `references/voice-samples.md` for the stored speech samples.

See `references/interview-patterns.md` for the full taxonomy. CTO interviews especially lean on Tradeoff Forcing, Wrong Premise (testing whether the candidate will fold under pushback), Silence (testing confidence), and Funnel (testing altitude flexibility). Recognize these silently and shape answers to match.

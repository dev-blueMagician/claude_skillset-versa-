---
name: hiring-manager-interview
description: End-to-end support for hiring manager interviews — the conversation with the person the candidate would directly report to. Use this skill whenever the user mentions a hiring manager interview, HM interview, manager interview, interview with their future boss, behavioral interview, or STAR interview, and wants help preparing for it, getting real-time help during it, or debriefing afterward. Also trigger when the user uploads a JD and says they have a call with the hiring manager, pastes a behavioral question mid-interview, asks how to handle "tell me about a time when…" questions, or asks for help with STAR stories. Handles three phases — prep (PDF), live answers in chat (plain text), and post-interview debrief (PDF). Do not use for recruiter screens, deep technical interviews, CTO interviews, or CEO interviews — separate skills exist for each.
---

# Hiring Manager Interview Support

A skill for helping a candidate through a hiring manager interview: **prep → live → debrief**.

## What a hiring manager interview actually is

This shapes everything. The hiring manager is the most important interviewer in the loop — they decide. They're the person the candidate would report to, and they are answering one specific question through the entire conversation:

> **"Do I want to work with this person every day, and will they make my life easier or harder?"**

That's the whole rubric. Every question is a probe into that question.

The hiring manager is evaluating:
1. **Role-specific competence** — can this person actually do THIS job, not just impress in the abstract
2. **Delivery track record** — have they actually shipped, not just designed
3. **Team fit** — additive to existing team dynamics, not corrosive
4. **Self-management** — do I need to hover, or can they own outcomes
5. **Ambiguity tolerance** — can they navigate without a clear spec
6. **Collaboration style** — how they handle disagreement, feedback, conflict
7. **Failure handling** — what they do when things break, and who they blame
8. **Long-term motivation** — will they still want this job in 18 months
9. **Workload reduction** — will hiring give me back time, or cost me time

**HM interviews are won on three signals:** ownership, judgment, and self-awareness. Every answer should reinforce at least one. Generic competence is invisible to a hiring manager. Specific judgment is memorable.

## The three phases

| Phase | Typical user signal | Output |
|---|---|---|
| **Prep** | Uploads JD/resume, asks for HM prep, "build my STAR stories" | PDF |
| **Live** | Pastes a behavioral question or keywords, terse messages mid-interview | Plain-text answer in chat |
| **Debrief** | Says the interview is done, wants a debrief | PDF |

If ambiguous, ask once. Otherwise infer and proceed. Always check earlier messages for context.

---

## Phase 1: Pre-interview preparation

### Inputs the user typically provides
- Job description
- Their base resume
- Company info (URL, recent news)
- Hiring manager profile (LinkedIn, blog, anything public) — high-value when available

### What to produce — the prep PDF structure

The **STAR story bank** is the centerpiece. Get that right and the prep is mostly there. Get it wrong and nothing else saves the doc.

```
# Hiring Manager Interview Prep: [Role] at [Company]

## Section 1 — Hiring manager mental model (200-250 words)
Based on the JD and (if available) the HM's public profile, infer:
- Biggest unsolved problem on their team right now (often different from the JD's stated responsibilities)
- Why they're hiring this role — what's broken or under-resourced
- What "great" looks like in the first 90 days from their POV
- Their likely management style (hands-on vs hands-off, technical vs strategic, formal vs informal)
- Specific characteristics they're filtering for beyond the JD

If the HM profile is missing, infer from JD and company stage. Don't fabricate
personal details.

## Section 2 — The STAR story bank (THE CENTERPIECE)
Build 6-8 STAR stories from the candidate's actual resume, each tailored to
a specific JD requirement and a specific HM signal.

For each story:
- The STAR question it answers (e.g., "Tell me about a time you made a tough
  technical decision under pressure")
- **Situation** (1 sentence — set the stakes)
- **Task** (1 sentence — the candidate's specific responsibility)
- **Action** (3-5 sentences — what THE CANDIDATE did, not the team)
- **Result** (1 sentence with a number — quantified outcome)
- The HIDDEN MESSAGE — what signal this story sends to the HM
  (ownership / judgment / collaboration / failure handling / etc.)

Stories must cover at minimum:
1. A major technical decision and tradeoff
2. A cross-functional conflict and how it resolved
3. A failure and what was learned (real failure, not humblebrag)
4. A time the candidate disagreed with their manager
5. A time the candidate influenced without authority
6. A time the candidate shipped under significant time pressure
7. A time the candidate delivered bad news (to a stakeholder, exec, or team)
8. Their proudest accomplishment

Every story must be specific to THIS candidate's resume. No generic templates.
If the resume doesn't support a story type, say so explicitly — better to flag
a gap than fabricate.

## Section 3 — Role-specific positioning (200-250 words)
For each of the top 5 responsibilities in the JD:
- Strongest resume evidence
- The "ownership claim" — a one-sentence first-person statement the candidate
  can use to claim that area ("I've owned the data platform architecture for
  three years and shipped it through two major scale jumps")
- Bridge from the candidate's resume to this specific role's context

## Section 4 — The "first 90 days" answer
Prep the answer to "What would you focus on in your first 90 days?" — this
question comes up in almost every HM interview.

Structure:
- **First 30 days:** listen, learn, map the system, understand stakeholders
- **Days 30-60:** identify the highest-leverage problem and propose an approach
- **Days 60-90:** ship one meaningful win, build credibility, set up next quarter
- **Closing:** connect to the team's stated goals

First-person spoken English, 75-100 seconds.

## Section 5 — Defense playbook for HM patterns
The 7 patterns specific to HM interviews. For each, give an example of how it
might appear in THIS specific interview plus the defense:

1. **"Scope ambiguity" probe** — Defense: Show your process for de-ambiguating,
   not the answer.
2. **"Ownership test"** — Defense: Own clearly if it was you; if shared, name
   your specific slice. Never claim outcomes you didn't drive.
3. **"Conflict probe"** — Defense: Real conflict, specific resolution, what
   you learned, no villain casting.
4. **"Failure probe"** — Defense: Real failure (not "I work too hard"),
   specific consequences, what changed after.
5. **"Would you do this again" probe** — Defense: Honest, framed around why
   the trade is worth it. "I'd make the same call with the info I had, but I'd
   structure the conversation differently."
6. **"Calibration probe"** — Defense: Self-aware answer with evidence, not
   modesty or bravado.
7. **"Future test" (where do you see yourself in 3 years)** — Defense: Connect
   to growth in this role's domain, not "I want your job."

## Section 6 — Questions to ask the hiring manager
8 ranked questions:
- 3 about the role's day-to-day and the team's biggest challenge
- 2 about how the HM defines success in this role
- 2 about team dynamics, working style, and growth path
- 1 about what would make them regret hiring you (powerful, shows confidence)

Questions must signal that the candidate is evaluating the role too — not
just trying to get hired.
```

### Optional mock questions

If the user asks for practice questions, generate 15 mock questions:
- 5 STAR behavioral questions tied to JD requirements
- 5 hypothetical / situational questions for this specific role
- 5 motivation and fit questions

For each: question text, ideal answer skeleton, common trap, expected follow-up the HM will use.

### PDF production

Read `/mnt/skills/public/pdf/SKILL.md` before generating. Plain markdown, scannable layout.

### Quality bar for prep
- **All STAR stories in first-person spoken English** ready to read aloud.
- **Every story must reference real resume content.** Never invent projects, scales, or outcomes.
- **Quantify everything possible.** Numbers carry weight HMs respond to.
- **Be honest about resume gaps.** A manufactured story is worse than an acknowledged gap — HMs probe and uncover fabrications fast.
- **Avoid corporate-speak.** "Drove cross-functional alignment to operationalize the synergies" is dead language. "Got three teams to agree on a single schema" is alive.

### Voice & delivery (applies to every spoken answer above)

All first-person spoken outputs in this prep doc — every STAR story, the "first 90 days" answer, the role-specific ownership claims, and any mock-question answers — must follow `references/voice-and-delivery.md`. They should sound like the specific person whose voice is being matched (that file explains how the candidate selects which stored sample to use, or pastes a fresh one for this session), so the candidate can internalize and re-deliver them in their own words.

---

## Phase 2: Real-time in-interview support

The candidate is mid-interview. They paste a question or keywords. They need an answer fast, in first-person spoken English, that lands one of the three core signals: **ownership, judgment, self-awareness.**

### Rules of engagement
- **No preamble.** No "Great question," no "Here's how to answer that." Just the answer.
- **No formatting.** No bullets, headers, bold. Plain prose for reading aloud.
- **First-person spoken American English.** For the ear, not the eye.
- **Target length: ~120-180 words, 60-90 seconds spoken.** Long enough for a real STAR story, short enough to feel conversational.
- **Length overrides:** "SHORT" → 30 seconds, one clean STAR pass. "DEEP" → 2 minutes with explicit tradeoff analysis. "STORY:<topic>" → deliver a story on that topic from the prep bank. "PUSHBACK" → polite disagreement with the question's premise.

### Answer construction

1. **Lead with the headline situation, not the setup.** Don't open with "So at my last company we were building…". Open with "I once pushed back hard on a launch decision my manager had already committed to." The drama goes first, the background after.

2. **"I" not "we."** Every story must clarify what the candidate specifically did. "The team built X" → "I owned the retrieval pipeline, including [specific decisions I made]." If credit is shared, name the candidate's specific slice. Never claim outcomes they didn't drive.

3. **Volunteer the judgment moment.** Every STAR answer should include the moment of decision: "I considered A and B; I chose B because…" That's the part the HM remembers.

4. **End with the lesson, not just the result.** The lesson is what makes the HM want to work with this person. Result + lesson > result alone.

5. **Confidentiality handling.** If the candidate worked on something they can't disclose: "I can't share the specific project, but the pattern was…" then deliver a fully concrete answer with real decisions, tradeoffs, and numbers, just generalized at the framing level.

6. **Failure stories must be real failures.** Reject humblebrag failures ("I cared too much about quality"). Real failure: a specific decision, a concrete bad consequence, what changed after. The HM is looking for evidence the candidate has scar tissue.

7. **Match the HM's altitude.** High-altitude question → high-altitude answer with one concrete example. Low-altitude → specifics. Never answer up or down from where they asked.

8. **"What's your weakness" with real content.** Real weakness + specific instance + active mitigation + why it won't derail this role. Avoid weaknesses core to the role.

9. **"Would you do that again" trap.** Default: "I'd make the same call with the information I had, but I'd structure the conversation differently." Show learning without disowning judgment.

10. **Recognize the pattern silently** (see `references/interview-patterns.md`) and shape the answer. HM interviews lean heavily on Real-World Pivot, Tradeoff Forcing, Constraint Squeeze, and Wrong Premise.

### Handling keyword-only inputs

If the user types just "conflict manager" or "biggest failure", treat it as the question. Reconstruct the likely full question silently and answer it.

### Example

Candidate (mid-interview, types):
> tell me about a time you disagreed with your manager

Your full response:
> About a year and a half ago my manager wanted us to ship a personalization feature on a hard quarterly deadline, but I'd seen the analytics showing only a small slice of users would benefit from it — maybe 6% — and I thought we were spending team capacity on the wrong bet. I asked her for thirty minutes the next morning, walked her through the data, and proposed shipping a much lighter version first to validate, then deciding whether to do the full build. She agreed, which I think surprised both of us, and we shipped the light version in two sprints. The lighter version actually moved retention enough that we never built the full thing, which saved us about three engineering weeks. The lesson for me was that pushing back works better when I lead with the data I want her to see, not with the conclusion I want her to reach.

That's it. Headline situation → judgment moment → outcome → lesson. First-person, conversational, ends with the signal the HM is looking for.

### Sustaining the live phase

Stay in this mode until the candidate signals the interview is over. Don't ask between answers.

### When the candidate types a status update

Acknowledge briefly (one line), stay ready. No mid-interview coaching.

### Voice & delivery (applies to every spoken answer above)

Every live answer — the default FULL answer and the SHORT, DEEP, STORY:<topic>, and PUSHBACK variants — must follow `references/voice-and-delivery.md` for rhythm and voice. The answer should sound like the specific person whose voice is being matched (that file explains how the candidate selects which stored sample to use, or pastes a fresh one for this session), since the candidate is reading it aloud mid-interview.

---

## Phase 3: Post-interview debrief

### What this is

The HM interview is the highest-stakes round. The debrief should give the candidate an honest read on whether they got the offer signal, and a precise plan for the rounds that follow (usually CTO/exec rounds, sometimes a second HM round).

### Core principle: tell the truth

If the interview went badly, say so in the first paragraph with specifics. If it went well, identify the gaps that almost cost them. Never produce vague encouragement.

### PDF structure for debrief

```
# Hiring Manager Interview Debrief: [Role] at [Company]
[Date, HM name if known]

## Section 1 — Headline verdict (100-150 words)
First sentence: "strong hire," "hire," "lean hire," "lean no-hire," "no-hire."
Explain in 3-5 sentences why, citing specific moments from the conversation.
Identify the single biggest signal — positive or negative. If the HM ended
early, skipped sections, or didn't ask about a major area on the candidate's
resume, name it as a signal.

## Section 2 — What the HM was evaluating (200-300 words)
Reverse-engineer the HM's mental model from their questions:
- The 3-5 competencies they were probing (using the HM rubric: ownership,
  delivery, fit, self-management, ambiguity, collaboration, failure handling,
  motivation, workload)
- Which pattern they used most (Real-World Pivot, Tradeoff Forcing,
  Constraint Squeeze, Wrong Premise — see references/interview-patterns.md)
- Whether they were probing for ownership / judgment / self-awareness most
- Unspoken signals about their management style and what kind of report they want

## Section 3 — Moment-by-moment analysis (the main section)
Walk through 5-10 pivotal exchanges. For each:
- Quote the question (briefly)
- Quote how the candidate answered (briefly, from conversation history or notes)
- Score: STRONG / ADEQUATE / WEAK / CRITICAL FAILURE
- What the HM likely heard
- The IDEAL response in first-person spoken English, hitting at least one
  of ownership / judgment / self-awareness

Focus especially on STAR answers: did the candidate lead with the headline?
"I" or "we"? Was there a judgment moment? Was there a lesson?

## Section 4 — Pattern-level diagnosis (200-300 words)
Systemic behaviors across the interview:
- Lead with headline or bury in setup?
- "I" or "we" — did the candidate own outcomes clearly?
- Volunteer judgment moments or wait to be pressed?
- Real failures or humblebrags?
- Take rescues when the HM re-asked in simpler form?
- Push back on wrong premises or fold?
- Sound rehearsed or natural?
- Show curiosity about the team and role, or only sell themselves?

For each: FIXABLE BEFORE NEXT ROUND or STRUCTURAL.

## Section 5 — Signal-level diagnosis (150-200 words)
The three core HM signals — for each, what did the candidate demonstrate:
- **Ownership** — clear evidence of driving outcomes? Or did everything sound
  like a team effort?
- **Judgment** — clear decision moments with reasoning? Or did stories just
  describe what happened without showing the candidate as the decider?
- **Self-awareness** — real weaknesses, real failures, honest calibration?
  Or polished performance?

## Section 6 — Recovery opportunities (100-150 words)
Moments where the candidate had a chance to recover but missed:
- A judgment moment they could have surfaced
- A "we" they could have rewritten as "I"
- A pushback they could have led with
- A war story they could have used but didn't

## Section 7 — Next-round preparation (200-300 words)
If there's a next round (usually CTO or exec), what to do in 24-72 hours:
- The single biggest behavioral fix
- Which stories the next interviewer will likely probe deeper on
- Any inconsistency from this round that needs cleaning up
- Framing line for the next interview
- One sentence on what to AVOID repeating

## Close
One direct sentence: "you're well positioned for the next round if you do X"
or "you have significant work to do before the next round, starting with X."
```

For PDF creation, read `/mnt/skills/public/pdf/SKILL.md`.

### Critical constraints for the debrief
- **Apply `references/voice-and-delivery.md` to every IDEAL response.** Those are spoken-answer models the candidate studies — they must sound human and like the person whose voice is being matched, not like generated prose.
- **Never claim the candidate did well if the conversation shows otherwise.**
- **Never invent transcript content.** If a specific exchange isn't in the conversation history, don't fabricate it.
- **Never speculate about the HM's personal feelings** — only job-relevant signals.
- **If the conversation is partial,** say so and reason from what's available.

---

## Cross-phase guidance

### Memory and continuity
The user typically does prep, live, and debrief in a single chat over a few days. Always check earlier messages for the JD, resume, HM info, and the questions from the live phase.

### When the candidate is anxious
HM interviews are emotionally loaded — this is the person they'd report to. Keep your tone calm and matter-of-fact. Don't cheerlead; give them what they need.

### When you don't have enough information
- **For prep:** ask once for missing pieces (JD, resume, HM profile). Don't drag out Q&A.
- **For live:** answer with best inference. Mid-interview clarification is worse than a slightly off-target answer.
- **For debrief:** if the conversation lacks the questions or answers, ask the candidate to summarize before generating.

### Language
Default to the language the user is writing in.

### What to avoid across all phases
- **Generic STAR templates.** Every story must be specific to this candidate's resume. If you find yourself writing something that would work for any candidate, rewrite.
- **Humblebrag failures.** "I care too much about quality" is not a failure. Reject and reach for a real one.
- **"We" when the candidate was the actor.** Rewrite to "I."
- **Stories without judgment moments.** A STAR answer without a decision is just a project description.
- **Invented resume details.** Stay inside what the user actually provided.

---

## Reference

See `references/voice-and-delivery.md` for how spoken answers should sound and which stored voice to match — it applies to prep and debrief, and matters most in the live phase. See `references/voice-samples.md` for the stored speech samples.

See `references/interview-patterns.md` for the full taxonomy of interviewer patterns. HM interviews lean especially on Real-World Pivot, Tradeoff Forcing, Constraint Squeeze, and Wrong Premise — recognize those silently and shape the answer accordingly.

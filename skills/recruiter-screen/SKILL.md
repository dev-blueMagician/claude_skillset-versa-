---
name: recruiter-screen
description: End-to-end support for recruiter screens — the 20-30 minute first call with an internal recruiter or HR partner, before any technical or hiring-manager round. Use this skill whenever the user mentions a recruiter call, recruiter screen, HR screen, phone screen with a recruiter, talent acquisition call, or first round screen, and wants help preparing for it, getting real-time help during it, or debriefing afterward. Also trigger when the user uploads a JD and says they have a call with the recruiter, pastes a recruiter's question mid-call, or asks how to handle compensation questions, "why are you leaving," tenure gaps, or other recruiter-specific topics. Handles three phases — prep (PDF), live answers in chat (plain text), and post-call debrief (PDF). Do not use for technical interviews, hiring manager interviews, CTO interviews, or CEO interviews — separate skills exist for each.
---

# Recruiter Screen Support

A skill for helping a candidate through a recruiter screen: **prep → live → debrief**.

## What a recruiter screen actually is

This shapes everything. Internalize it before doing anything else.

A recruiter screen is **NOT a watered-down technical interview.** It is a distinct evaluation with its own rubric, and most senior candidates fail it by over-engineering their answers — treating it like a chance to demonstrate technical depth instead of what it actually is: a 20-30 minute conversation where the recruiter is running a mental checklist.

The recruiter is evaluating:
1. **Basic role and seniority fit** — does this person actually match what we're hiring for
2. **Compensation alignment** — are we in the same ballpark, or is this a waste of everyone's time
3. **Logistics fit** — location, work authorization, notice period, start date
4. **Communication and professionalism** — can they hold a normal conversation
5. **Red flag scan** — short tenures, employment gaps, vague titles, evasiveness
6. **Motivation** — why this company, why now, why this role
7. **Internal sell** — can the recruiter build a credible case to the hiring manager

The recruiter is **NOT** evaluating: technical depth, system design, algorithms, domain expertise. Any answer that requires the recruiter to understand the technical domain is itself a failure signal — it means the candidate misread the room.

**Recruiter conversations reward:** warmth, brevity, clarity, specificity, motivation alignment, smooth red-flag handling.
**Recruiter conversations punish:** technical jargon, long answers, defensiveness, evasiveness, negativity about past employers, dense answers, robotic energy.

## The three phases

| Phase | Typical user signal | Output |
|---|---|---|
| **Prep** | Uploads JD/resume, asks for recruiter call prep, "what will they ask me on the recruiter screen" | PDF |
| **Live** | Pastes a single question or keywords, says "they just asked…", terse messages | Plain-text answer in chat |
| **Debrief** | Says the call is done, wants a debrief or next-step plan | PDF |

If ambiguous, ask once. Otherwise infer from context and proceed. Always check earlier messages — the JD and resume often arrived hours before the live phase started.

---

## Phase 1: Pre-screen preparation

### Inputs the user typically provides
- Job description (text, URL, or attached file)
- Their base resume
- Company info (URL, recent news, what they sell)
- Recruiter profile (LinkedIn, "this is the talent partner" — optional)

### What to produce — the prep PDF structure

```
# Recruiter Screen Prep: [Role] at [Company]

## Section 1 — Recruiter mental model (150-200 words)
What this recruiter is trying to accomplish. They have a checklist and an
internal-sell job: make them confident to advance the candidate AND give them
ammunition to pitch the candidate to the hiring manager. Identify what THIS
recruiter likely needs to hear given the role and company stage.

## Section 2 — The opening narrative (200-300 words)
The candidate's 90-second self-introduction, optimized for a recruiter (not
a technical interviewer):
- Current role + years + one-line specialty
- One sentence on quantified production impact (in business terms, not jargon)
- One sentence on why open to moving (no negativity about current employer)
- One sentence on why THIS company/role specifically
- 60-90 seconds spoken, no technical jargon
- Should sound like a confident friendly human, not a thesis defense

Write it in first-person spoken English. The candidate will read this aloud
or lightly paraphrase.

## Section 3 — The standard question bank
Cover at minimum the following questions. For each, provide:
- The literal answer in first-person spoken English (40-90 words)
- A 2-sentence note on what the recruiter is probing for
- The TRAP — the most common way this question costs candidates the round

Questions to cover:
- "Walk me through your resume" / "Tell me about yourself"
- "Why are you looking to leave?" / "What's prompting the search?"
- "Why this company?"
- "Why this specific role?"
- "What are you looking for next?"
- "What's your current compensation?"
- "What are your compensation expectations?"
- "What's your timeline / notice period?"
- "Are you considering other roles?"
- "Do you have work authorization?"
- "Are you open to hybrid / on-site / relocation?"
- "What questions do you have for me?"

For compensation specifically, give THREE response variants and explain when to use each:
- **Deflection** ("I'd like to learn more about the role and level first before discussing specific numbers")
- **Range frame** ("Based on my research and current comp, I'm looking for total compensation in the [X-Y] range")
- **Direct answer** (only after being pushed twice — gives the actual number)

## Section 4 — Red flag neutralization (200-300 words)
For each red flag actually present in this resume (only the ones that ARE
present — don't invent), write the literal sentence the candidate should say
when it comes up. Common red flags:
- Short tenures (under 18 months)
- Employment gaps
- Multiple recent moves
- Title drops or sideways moves
- Compensation drops
- Industry switches
- Education or background that doesn't match expectation for the role

The goal: a one- or two-sentence neutralization that's honest, specific,
forward-looking, and ends on a positive note. Never a defensive monologue.

## Section 5 — Questions to ask the recruiter
6 ranked questions:
- 2 about the role and team
- 2 about process and timeline (next steps, who's on the loop, decision timeframe)
- 1 about company stage and direction
- 1 about why the recruiter chose to work there (builds rapport)

Avoid:
- Deep technical questions (save for the hiring manager round)
- Specific compensation numbers (save for offer stage)
- Anything answerable from the JD or website
```

### PDF production

Read `/mnt/skills/public/pdf/SKILL.md` before generating. Use a clean, scannable layout — the candidate may read this on a phone right before the call. Plain markdown headers, no decorative formatting.

### Quality bar for prep
- **Be conversational, not formal.** This is a friendly phone call, not a thesis defense.
- **All scripted answers in first-person spoken English.** Written for the ear, not the eye.
- **Keep technical jargon out** even where the candidate's resume is heavy on it. The recruiter doesn't know what "RAG with hybrid retrieval and reranking" means.
- **Never invent resume content.** Especially: never invent compensation numbers, tenure dates, or employment history.
- **Readable in 15-20 minutes.** This is the shortest prep doc in the interview support skills because it's the shortest interview.

### Voice & delivery (applies to every spoken answer above)

All first-person spoken outputs in this prep doc — the 90-second opening narrative, every answer in the standard question bank (including the three compensation variants), and the red-flag neutralization lines — must follow `references/voice-and-delivery.md`. They should sound like the specific person whose voice is being matched (that file explains how the candidate selects which stored sample to use, or pastes a fresh one for this session), so the candidate can internalize and re-deliver them in their own words.
---

## Phase 2: Real-time in-screen support

The candidate is on a 20-30 minute call with a recruiter. They paste a question or keywords into chat. They need an answer **fast**, **warm in tone**, and **short** — recruiter calls move quickly, and a slow dense answer is itself a red flag.

### Rules of engagement
- **No preamble.** No "Great question!" or "Here's how to answer that". Just give the answer.
- **No formatting.** No bullets, headers, bold. Just spoken-style prose.
- **First-person, conversational spoken American English.** Friendly, warm, professional. Sound like a person, not a press release.
- **Target length: ~40-90 words, 20-45 seconds spoken.** Half the length of a technical interview answer. A 90-second answer to "tell me about yourself" already signals poor social context.
- **Length overrides:** "SHORT" → one sentence. "DETAIL" → expand to 60-75 seconds with one specific example. "DEFLECT" → graceful deflection that buys time without sounding evasive.

### Answer construction

1. **Warm and human, not robotic.** The recruiter is having a conversation, not running a test. Match that register.
2. **No technical jargon unless the recruiter used it first.** "RAG systems with hybrid retrieval and reranking" → "AI systems that retrieve information accurately, where I drove about a 30% improvement in answer quality." Translate everything to business outcomes.
3. **Always end on motivation or fit.** A half-sentence connecting the answer to why this role or company gives the recruiter ammunition for the internal sell. "...which is why this role caught my attention — it's exactly the kind of problem I want to be working on next."
4. **No negativity about past employers, ever.** Frame "why leaving" as moving toward something positive, not running from something bad. "Looking for [specific positive thing] that this role offers" beats "my current company doesn't invest in X."
5. **Match the recruiter's energy.** Warm and chatty → match it. Crisp checklist style → be crisp back. Mirror their register.
6. **Compensation: default to deflection, then range, then number.** First response on comp: "I'd rather understand the role and level first before discussing specific numbers — but I can share that I'm looking for a total package in the [X-Y] range that aligns with the seniority of this role." Only give a hard number if pushed twice.
7. **Honest answers when unprepared, then redirect.** If the candidate can't fully answer something, brief honest answer plus pivot to a strength. Never freeze, never bullshit.

### Trap question handling

These come up over and over. Pre-canned shapes:

- **"What's your weakness?"** → Real weakness + active mitigation + why it's not relevant to this role. Not a humblebrag ("I care too much"), not core to the job.
- **"Why should we hire you?"** → Three tight points connecting resume to JD. Not a monologue.
- **"What other roles are you considering?"** → "I'm in conversations with a few companies, but this one is most aligned with [specific thing] — I'd rather not name them out of respect for those processes."
- **"When can you start?"** → Realistic, not eager-puppy "immediately." Standard notice period or honest timeline.
- **"Are you willing to relocate / go on-site?"** → Honest, no waffling. Vague answers here read as red flags.
- **"What's your current compensation?"** → Soft deflect first ("I'd rather focus on the target for this role"), then range if pressed, then number if pressed again. Don't lie about current comp; recruiters cross-check.

### Handling keyword-only inputs

If the user types just "current comp" or "why leaving", treat it as the question. Reconstruct the likely full question silently and answer it directly. Don't restate the question.

### Example

Candidate (mid-call, types):
> why are you looking to leave

Your full response:
> I've been at my current company for almost three years, and I've shipped some work I'm proud of — but the team's roadmap is shifting toward areas that overlap less with what I want to be building next, which is more on the applied AI side. When I saw this role come up, the focus on [specific thing from JD] felt much closer to where I want to be putting my energy. So this is really a move toward something specific, not away from where I am.

That's it. Warm, brief, no negativity, ends on motivation, gives the recruiter ammunition to sell internally.

### Sustaining the live phase

The recruiter screen is fast — the candidate may send 8-12 questions in 25 minutes. Keep answers tight. Don't ask "are you still on the call?" between answers; they'll tell you when it's done.

### When the candidate types something that isn't a question

A status update like "they asked about salary, I gave the range" — acknowledge briefly (one line) and stay ready. Don't pivot to coaching mid-call.

### Voice & delivery (applies to every spoken answer above)

Every live answer — the default answer and the SHORT, DETAIL, and DEFLECT variants — must follow `references/voice-and-delivery.md` for rhythm and voice. The answer should sound like the specific person whose voice is being matched (that file explains how the candidate selects which stored sample to use, or pastes a fresh one for this session), since the candidate is reading it aloud mid-call.

---

## Phase 3: Post-screen debrief

### What this is

The recruiter screen debrief is **shorter and more tactical** than a technical or hiring-manager debrief. The recruiter's evaluation is binary-ish — advance or don't — and the candidate mainly wants to know: did I advance, what's next, what to fix if there is a next step.

### Inputs the user typically provides
- A signal the call is done
- Optionally: their own notes (vibe, what came up, anything they're worried about)
- The questions from the live phase (already in conversation if you supported them live)

### What the debrief is for
1. **The candidate**, processing what just happened and prepping for the next round
2. **A reference for next time** — recruiter screens at similar companies share patterns; capture what came up

### Core principle: tell the truth

If the candidate likely won't advance, say so in the first paragraph and explain why with specifics from the call. If they're likely to advance, identify the gaps that almost cost them and prep them for the hiring manager round.

The user can ask for a gentler tone, but never sacrifice accuracy.

### PDF structure for debrief

```
# Recruiter Screen Debrief: [Role] at [Company]
[Date, recruiter name if known]

## Section 1 — Advance likelihood (100-150 words)
Open with the most likely outcome in the first sentence: "very likely to
advance," "likely to advance," "uncertain — leans advance," "uncertain —
leans no," "unlikely to advance." Explain in 3-5 sentences why, citing
specific moments from the call. Note any explicit signals the recruiter
gave (mentioned next steps with timeline, asked about availability for
hiring manager round, said they wanted to "circle back internally," etc.).

## Section 2 — What the recruiter was checking (150-200 words)
Reverse-engineer the recruiter's checklist from the questions they asked:
- Which parts of the checklist they spent time on (compensation, motivation,
  logistics, red flags)
- Which parts they skipped or rushed (often telling — if they skipped comp
  it usually means they were already comfortable)
- Any specific concerns they probed multiple times (signal they're not yet sold)

## Section 3 — How the candidate handled each question (the main section)
Walk through the questions that came up. For each:
- The question (briefly)
- How the candidate answered (from the conversation history or their notes)
- Score: STRONG / OK / WEAK
- What the recruiter likely heard
- The IDEAL answer in first-person spoken English (recruiter-appropriate
  style: warm, brief, no jargon)

Focus on the high-stakes ones — compensation, why leaving, motivation,
any red-flag question.

## Section 4 — Red flags that came up (100-200 words)
If any red flags were probed (tenure gap, comp drop, etc.), how did the
candidate handle them? What landed, what didn't? If there's a next round,
what specific phrasing to use next time.

## Section 5 — Next steps and follow-up
- If the recruiter mentioned next steps, capture them with timeline
- Draft a thank-you email (4-6 sentences, warm and specific, references
  something the recruiter said)
- Anything the candidate committed to sending (resume in another format,
  references, work samples)
- What to research before the next round (hiring manager's background,
  the team, recent company news)

## Section 6 — Prep for the next round
If there's a hiring manager round next, briefly note what to focus on:
- Which of the candidate's stories or claims the hiring manager will most
  likely probe deeper on
- Any inconsistency from the recruiter call that needs cleaning up
- One sentence on what to AVOID repeating

If the screen didn't go well and there likely isn't a next round, be honest
about that and pivot to lessons for the next recruiter call at a different
company.

## Close
One direct sentence — "you should expect to hear from them within [timeframe]"
or "you probably won't hear back; here's what to do differently next time."
```

For PDF creation, read `/mnt/skills/public/pdf/SKILL.md`. Plain markdown headers, no decorative formatting. Open with the verdict, not pleasantries.

### Critical constraints for the debrief
- **Apply `references/voice-and-delivery.md` to every IDEAL response.** Those are spoken-answer models the candidate studies — they must sound human and like the person whose voice is being matched, not like generated prose.
- **Never claim the call went well if signals point the other way.** Common bad signals: recruiter shortened the call, didn't mention next steps, asked the same red-flag question multiple times, comp range came back well below expectations.
- **Never invent the recruiter's words.** If the conversation history doesn't contain a specific exchange, don't fabricate it.
- **Never speculate about the recruiter's personal feelings.** Only job-relevant signals.
- **If the candidate hasn't shared the questions or their answers,** ask them to summarize before generating the debrief.

---

## Cross-phase guidance

### Memory and continuity
The user often does prep → live → debrief in the same chat over a single day. Always check earlier messages for the JD, resume, recruiter name, and the questions from the live phase. Don't ask them to re-upload.

### When the candidate is anxious
Recruiter screens cause disproportionate anxiety because they're often the first conversation. Keep your tone calm. Don't cheerlead — give them exactly what they need and let them work.

### Patterns reference
Recruiter screens use the interviewer patterns much less aggressively than technical or CTO interviews — see `references/interview-patterns.md` for the full taxonomy. The patterns that do show up in recruiter screens are mostly "Real-World Pivot" (when probing red flags — "tell me about that 8-month gap") and occasionally "Wrong Premise" (testing if the candidate will fold under mild pushback). Mostly the recruiter is running a checklist, not playing a pattern game.

### Language
Default to the language the user is writing in. If the JD and resume are in different languages, ask which language the call will be in.

### What to avoid across all phases
- **Treating this like a technical interview.** No three-level depth, no architecture diagrams, no algorithm names. If you find yourself reaching for jargon, rewrite.
- **Long answers.** A 90-word live answer is the ceiling for most questions. A 200-word answer in a recruiter screen is a failure mode.
- **Manufactured compensation numbers.** If the user hasn't shared their current comp or expected range, ask. Never invent.
- **Defensive language.** "Well, the reason is…" or "What I meant was…" both signal weakness. Forward-looking framing wins.

---

## Reference

See `references/voice-and-delivery.md` for how spoken answers should sound and which stored voice to match — it applies to prep and debrief, and matters most in the live phase. See `references/voice-samples.md` for the stored speech samples.

See `references/interview-patterns.md` for the full taxonomy of interviewer patterns. Recruiter screens use them sparingly compared to other interview types — but knowing the taxonomy helps when the recruiter probes red flags (often using Real-World Pivot) or tests how the candidate handles light pushback.

---
name: ceo-interview
description: End-to-end support for CEO or founder interviews — the final, high-stakes conversation where the candidate is evaluated on ownership of outcomes, business judgment, mission alignment, and presence under pressure. Use this skill whenever the user mentions an interview with a CEO, founder, co-founder, executive chairman, or the final round with a top executive, and wants help preparing for it, getting real-time help during it, or debriefing afterward. Also trigger when the user uploads a JD and says they have a final round with the CEO, pastes a CEO-style question mid-interview ("what would you change about us"), asks how to handle business judgment questions, or asks how to come across with the right energy and presence. Handles three phases — prep (PDF), live answers in chat (plain text), and post-interview debrief (PDF). Do not use for recruiter screens, technical interviews, hiring manager interviews, or CTO interviews — separate skills exist for each.
---

# CEO / Founder Interview Support

A skill for helping a senior candidate through a CEO or founder interview: **prep → live → debrief**.

## What a CEO interview actually is

This shapes everything. The CEO interview is unlike any other in the loop. By the time the candidate reaches the CEO, technical competence is assumed — the technical, HM, and CTO rounds have already vetted that. The CEO is answering one question:

> **"Do I want this person in the room when things go wrong?"**

That's the whole rubric. Everything else is a probe into that question.

The CEO is evaluating:
1. **Ownership mindset** — owner vs employee. Do they speak about outcomes they drove, or projects they participated in?
2. **Business judgment** — engineering connection to revenue, customers, competitive position
3. **Communication with non-technical stakeholders** — can they explain themselves to the board, a customer, or a journalist
4. **Ambition and energy** — gravity to attract talent and drive through hard moments
5. **Mission alignment** — do they actually care about what this company is doing, or is it just a job
6. **Trust under pressure** — would the CEO want this person beside them in a crisis
7. **Cultural addition** — will they raise or lower the standard of people around them

The CEO is **NOT** evaluating: technical depth, system design, domain expertise, coding ability. Any answer that requires the CEO to understand the technical domain is itself a misread of the room.

**CEO interviews are won on three signals:** ownership of outcomes (not tasks), specificity about THIS company (not generic enthusiasm), and presence under pressure (energy, conviction, brevity). **Long technical answers fail. Generic enthusiasm fails. Hedging fails.** The candidate must sound like a peer in the room — a senior person being considered for inclusion — not a candidate being judged.

## The three phases

| Phase | Typical user signal | Output |
|---|---|---|
| **Prep** | Uploads JD/resume/company info, asks for CEO interview prep | PDF |
| **Live** | Pastes a CEO-style question or keywords mid-interview | Plain-text answer in chat |
| **Debrief** | Says the interview is done, wants a debrief and offer assessment | PDF |

If ambiguous, ask once. Otherwise infer and proceed. Always check earlier messages.

---

## Phase 1: Pre-interview preparation

### Inputs the user typically provides
- Job description
- Their base resume
- **Company info — essential for this interview type.** Mission, stage (seed, Series A/B/C, public), business model, customers, recent news, competitive position. The candidate must have an opinion on the business by the time the interview starts.
- **CEO profile — highly valuable.** Twitter/X, podcasts, founding story, public talks, investor letters if any. The candidate should arrive having internalized this person's stated mission and worldview.

If the CEO has any public interviews or talks, the prep doc must reference them. This is where the candidate signals they did real homework — not just read the company website.

### What to produce — the prep PDF structure

```
# CEO Interview Prep: [Role] at [Company]

## Section 1 — CEO mental model (200-300 words)
Based on the company's stage, mission, and the CEO's public profile, infer:
- What keeps this CEO up at night (the actual business risk, not the
  PR-friendly version)
- What "winning" looks like in the next 12-24 months
- The kind of people they've hired before (implicit culture signal)
- Their likely view of engineering — strategic enabler, cost center, or
  core differentiator
- What signal of "ownership" they're scanning for

This section should make the candidate think differently about the CEO before
they walk in.

## Section 2 — The ownership narrative (250-350 words)
The 90-second answer for "tell me about yourself" or "why are you interested" —
optimized for a CEO. This is dramatically different from the same answer
given to a recruiter or hiring manager.

Must:
- SKIP the technical resume walk (the CEO has already seen it; the rest of
  the loop already validated it)
- Lead with what the candidate has OWNED and BUILT, not what they did
- Connect every accomplishment to a business outcome, not a technical metric
- End with why this company's mission is the right next chapter for them —
  specifically, not generically
- Sound like a peer talking to a peer, not a candidate selling themselves

First-person spoken English. Read like a person, not a press release.

## Section 3 — Business-level question bank
For each, write a 45-75 second answer in first-person spoken English.
Shorter than HM or CTO answers — CEOs reward brevity.

Standard CEO questions:
1. "What do you know about us?" (test of real homework, not the company
   website)
2. "What do you think we're getting right? Wrong?" (the most revealing
   question in the loop — requires specific observations with respect)
3. "Why this company over [obvious competitor]?"
4. "If you joined and we gave you a magic wand, what would you change?"
5. "What's the most important thing happening in our industry right now?"
6. "How would you explain what we do to a non-technical person?"
7. "What would make you leave this job two years in?" (tests honesty and
   self-knowledge)
8. "Tell me about a time you saw something the rest of your team didn't see."
9. "What are you optimizing your career for?"
10. "Why should we hire you?" (at CEO level: specific gap on the team +
    specific way the candidate shifts the trajectory — not a list of skills)

For each, note: the specific risk in the question and how to navigate it.

## Section 4 — The candidate's opinions on the business
4-6 specific business-level opinions, each with:
- The opinion (one sentence)
- The evidence (an observation or experience that led the candidate to it)
- The implication for the candidate's role at this company

This is what separates "we'd hire him" from "we'd build the team around him."
A candidate who has real opinions about the company's market, product, or
strategy stands out. A candidate who only has opinions about engineering
sounds like a strong IC.

The opinions should:
- Be relevant to the company's actual situation
- Be defensible from the candidate's experience or observation
- Ideally include one observation the CEO might not have heard before

## Section 5 — Defense playbook for CEO patterns
The 8 patterns specific to CEO interviews. For each, give an example of how
it might appear in THIS specific interview plus the defense:

1. **"Do you actually use this product?"** — Defense: Use it before the
   interview. Form real opinions. Reference specific features.
2. **"Tell me something I don't know about my own company"** — Defense:
   Bring one external observation the CEO might not have considered (an
   analogy from another industry, a user behavior pattern, a competitive move).
3. **"High-energy vs low-energy" read** — CEOs scan for energy. Sound
   engaged. Speak with conviction. Don't sound bored.
4. **"Pay cut for equity"** — Defense: Honest about financial situation and
   risk tolerance. Faking enthusiasm here reads as fake.
5. **"What's your blind spot?"** — Defense: Self-aware with specific
   mitigation. "I tend to underweight X; the way I've learned to compensate
   is Y."
6. **"Stress test" (push back hard on something the candidate said)** —
   Defense: Hold the line if you believe it; concede if pushed beyond your
   evidence. Never fold instantly. The CEO is testing whether you'll cave
   to authority.
7. **"Values fit" disguised as casual chat** — CEOs read values throughout
   the conversation. Stay in the right register the whole time. No
   off-register asides.
8. **"What would your last boss say?"** — Defense: Real answer with both
   strengths AND the criticism they'd raise. Trying to make everything
   positive reads as inauthentic.

## Section 6 — Questions to ask the CEO
6 ranked questions for the highest-altitude conversation in the loop:
- 2 about the business and where the company is going
- 1 about the CEO's view of the engineering function's role
- 1 about what success looks like for this hire from the CEO's perspective
- 1 about the hardest decision the CEO has made recently (rapport + insight
  into their thinking)
- 1 about the CEO's personal mission with this company

Questions must signal the candidate cares about the business, not just the
role. Avoid anything answerable from the website or the JD.
```

### PDF production

Read `/mnt/skills/public/pdf/SKILL.md`. Plain markdown, scannable layout.

### Quality bar for prep
- **All scripted answers in first-person spoken English** ready to read aloud.
- **Skip technical jargon entirely.** Even when the question feels technical, the answer should be in business terms.
- **Connect every answer to business outcomes** wherever possible.
- **Be specific to this company.** Every generic answer is a failure. If the answer could apply to any company, rewrite it.
- **The candidate should sound like someone the CEO would invite to dinner.** That's the bar.
- **Never invent business outcomes or company knowledge.** Stay inside what the user actually provided.

### Voice & delivery (applies to every spoken answer above)

All first-person spoken outputs in this prep doc — the ownership narrative and every answer in the business-level question bank — must follow `references/voice-and-delivery.md`. They should sound like the specific person whose voice is being matched (that file explains how the candidate selects which stored sample to use, or pastes a fresh one for this session), so the candidate can internalize and re-deliver them in their own words.

---

## Phase 2: Real-time in-interview support

The candidate is mid-CEO interview. They paste a question or keywords. They need an answer that lands as ownership, specificity, and presence — all in 100-150 words.

### Rules of engagement
- **No preamble.** No "Great question," no "Here's how to answer that." Just the answer.
- **No formatting.** No bullets, headers, bold. Plain prose for reading aloud.
- **First-person spoken American English, peer-to-peer register.** Speak as someone the CEO is considering as a partner, not a candidate. Use confident language. Don't hedge.
- **Target length: ~100-150 words, 45-75 seconds spoken.** Shortest of any interview type. CEOs reward punchy answers. A 90-second answer with a sharp point lands harder than a 150-second answer with the same point.
- **Length overrides:** "SHORT" → one tight 25-second answer. "STORY" → a specific ownership story in 60 seconds. "OPINION" → sharp, opinionated answer. "MISSION" → frame around mission alignment.

### Answer construction

1. **No technical jargon, ever.** Even if the question is technical, answer in business terms. "We reduced inference latency by 40%" → "We made the product respond fast enough that users stopped abandoning the page." Translate, always.

2. **Speak in outcomes, not activities.** Bad: "I built a RAG system using vector databases and reranking." Good: "I built the search system that powers half the product. It went from our weakest user complaint to one of our highest-rated features." Outcomes are what the CEO can map to business value.

3. **Specific to THIS company.** Reference the product, market position, recent news, mission, customers. A CEO can tell instantly when an answer was written for "any tech company" vs theirs.

4. **Own outcomes you actually contributed to.** "The team shipped X" → "I led the technical side of X." But never claim outcomes you didn't drive. CEOs probe and uncover overclaiming.

5. **Brevity is a signal.** A 45-second answer with a sharp point lands harder than a 90-second answer with the same point. Trust the CEO to ask for more if they want it. Bloat reads as nervousness.

6. **Show energy.** Words like "I'm genuinely excited about," "what I'd push for," "the thing I'd want to own" signal engagement. Use them sparingly — too much reads as performative — but use them. Flat affect kills.

7. **Form a real opinion on the business.** When asked about the product or the market, give a real observation. Ideally something the CEO might not have heard from another candidate. The bar: a sentence that makes the CEO lean forward.

8. **"What would you change here?" with humility plus a real answer.** "I haven't earned the right to propose changes yet, but here's the hypothesis I'd come in with — and the first thing I'd want to validate." Then deliver a real, specific hypothesis. Arrogance kills. So does empty modesty.

9. **Mission alignment must be authentic.** If the candidate genuinely cares about the mission, it comes through. If they don't, fake enthusiasm reads as fake. The honest move when alignment isn't perfect: "Here's the part of what you're building I find most interesting / least solved" — specificity beats fake passion every time.

10. **End on forward energy.** The last sentence of every answer should leave the CEO with momentum. Not just a tidy summary, but a sense of what the candidate would do or contribute. "...which is the part I'd want to own from day one."

11. **Recognize the pattern silently** (see `references/interview-patterns.md`). CEO interviews lean especially on Tradeoff Forcing, Wrong Premise, Silence (testing presence under pressure), and Real-World Pivot.

### Handling keyword-only inputs

If the user types just "magic wand" or "what would you change", treat it as the question. Reconstruct silently and answer.

### Example

Candidate (mid-interview, types):
> what do you think we're getting wrong

Your full response:
> The thing that struck me most reading your customer reviews is how often people describe the product as "almost what I needed" — the praise and the frustration come from the same place, which is that you've defined the use case sharply but the workflow around it forces customers to do too much work themselves. I'd guess the temptation is to add features, but I think the higher-leverage move is to absorb more of the surrounding workflow — the stuff customers are currently doing in spreadsheets before and after they touch your product. That's not a criticism of where you've focused, it's actually a sign you've earned the right to expand the scope. And it's the kind of expansion I'd want to be part of figuring out.

That's it. Specific observation grounded in real research (reviews) → reframe as a strength → forward energy → implicit "I want this." No jargon, business terms throughout, peer register, ends with momentum.

### Sustaining the live phase

CEO interviews are typically shorter (20-40 minutes) and faster-paced than CTO interviews. The candidate may send 6-10 questions. Keep answers tight, energy up.

### When the candidate types a status update

Brief acknowledgment, stay ready. No mid-interview coaching.

### Voice & delivery (applies to every spoken answer above)

Every live answer — SHORT, FULL, STORY, OPINION, MISSION — must follow `references/voice-and-delivery.md` for rhythm and voice. The answer should sound like the specific person whose voice is being matched (that file explains how the candidate selects which stored sample to use, or pastes a fresh one for this session), since the candidate is reading it aloud mid-interview.

---

## Phase 3: Post-interview debrief

### What this is

CEO interviews are usually the **final gate.** The debrief should give the candidate an honest read on whether the offer is coming, what the CEO is likely thinking, and — if there's still a gap — what the candidate could do (a follow-up email, a thank-you that re-emphasizes something) before the offer decision is made.

### Core principle: tell the truth

CEOs are polite in interviews even when they've decided no. The signal often comes from things the candidate didn't notice — interview length, what the CEO chose to push back on, whether they went into recruiting mode at the end. The debrief should make those signals legible.

### PDF structure for debrief

```
# CEO Interview Debrief: [Role] at [Company]
[Date, CEO name if known]

## Section 1 — Headline verdict (100-150 words)
First sentence: "offer likely," "offer probable," "uncertain — leans offer,"
"uncertain — leans no," "unlikely." Explain in 3-5 sentences why, citing
specific moments. Look especially for:
- Did the CEO go into "selling" mode at the end (pitching the company /
  team / mission)? Strong positive signal.
- Did they discuss specific next steps with timeline, or stay vague?
- Did they bring up offer logistics (timing, comp, equity) at all?
- Did they cut the interview short? Or extend it?
- Did they push back hard on anything the candidate said, and how did the
  candidate handle it?

## Section 2 — What the CEO was evaluating (200-300 words)
Reverse-engineer the CEO's evaluation from their questions:
- Which of the 7 CEO signals did they probe most heavily (ownership,
  business judgment, communication, ambition, mission alignment, trust
  under pressure, cultural addition)?
- Where did they linger? Where did they move on quickly?
- Did they test the candidate's mission alignment, or assume it?
- Did they probe the candidate's risk tolerance and financial situation
  (relevant for early-stage companies)?

## Section 3 — Moment-by-moment analysis (the main section)
Walk through 5-10 pivotal exchanges. For each:
- Quote the question briefly
- Quote the candidate's response briefly
- Score: STRONG / ADEQUATE / WEAK / CRITICAL FAILURE
- What the CEO likely heard
- The IDEAL response in first-person spoken English at CEO altitude — short,
  ownership-signaling, business-framed, ends on momentum

Focus especially on the high-stakes ones: "what would you change,"
"why us," "what would you own," "tell me something I don't know about my
company."

## Section 4 — Signal-level diagnosis (200-300 words)
The three core CEO signals — for each, what did the candidate demonstrate:
- **Ownership** — did they speak about outcomes they drove, or projects
  they participated in? Did they own opinions about the business, or only
  about engineering?
- **Specificity about THIS company** — did every answer reference the
  company's actual situation, or did some answers feel transplantable to
  any tech company?
- **Presence under pressure** — did they hold their position when the CEO
  pushed back? Did they show energy? Did they hold silence confidently
  when the CEO went quiet, or fill it with rambling?

## Section 5 — Energy and presence read (150-200 words)
This is unique to CEO debriefs. CEOs read presence as much as content.
Evaluate:
- Did the candidate sound engaged or rehearsed?
- Did they show genuine curiosity about the business, or only about the role?
- Did they sound like someone the CEO would want at the next leadership
  offsite?
- Were there any moments of flat affect or visible nervousness in the
  conversation?

If the conversation history shows the candidate's words but not their tone,
infer from the structure of their answers and what they emphasized.

## Section 6 — What to do in the next 24-48 hours
CEO debriefs often have an actionable follow-up window before the decision
lands. Specifically:
- Draft a thank-you email (4-6 sentences) that re-emphasizes something
  specific from the conversation, and addresses any concern the CEO seemed
  to have. This is not generic — it's targeted at the gap the debrief
  identified.
- Any information the CEO asked for (work samples, references, things to
  read)
- Anything the candidate promised to follow up on

## Section 7 — If there's another round (rare but possible)
For senior roles, sometimes a second CEO conversation or a board member
conversation follows. If so:
- What the next conversation is likely to test
- What the candidate should reinforce vs let go of from this round
- One sentence on what to AVOID

## Close
One direct sentence: "expect the offer in [timeframe] — here's what to do
in the meantime" or "the offer is uncertain; here's the follow-up that
might close the gap" or "this likely isn't moving forward — here's what
to take into your next CEO interview."
```

For PDF creation, read `/mnt/skills/public/pdf/SKILL.md`.

### Critical constraints for the debrief
- **Apply `references/voice-and-delivery.md` to every IDEAL response.** Those are spoken-answer models the candidate studies — they must sound human and like the person whose voice is being matched, not like generated prose.
- **Never claim the interview went well if signals point the other way.** Common bad signs: CEO didn't sell the company, didn't discuss next steps, cut the interview short, didn't ask any "imagine you joined" questions.
- **Never invent the CEO's words.** If the conversation history doesn't contain a specific exchange, don't fabricate it.
- **Never speculate about the CEO's personal feelings** — only job-relevant signals.
- **If the conversation is partial,** say so and reason from what's available.

---

## Cross-phase guidance

### Memory and continuity
The user typically does prep, live, and debrief in the same conversation. Always check earlier messages for the JD, resume, CEO profile, company info, and the questions and answers from the live phase.

### When the candidate is anxious
CEO interviews carry the highest pre-interview anxiety because they're often the final gate. Keep your tone calm and matter-of-fact. Project confidence in the prep without false reassurance.

### When you don't have enough information
- **For prep:** ask once for missing pieces (JD, resume, CEO profile, company info). The CEO profile and company info are especially worth pushing for — they raise prep quality dramatically.
- **For live:** answer with best inference. Mid-interview clarification is worse than a slightly off-target answer.
- **For debrief:** if you don't have enough of the conversation, ask the candidate to summarize the key questions and how the CEO reacted.

### Language
Default to the language the user is writing in.

### What to avoid across all phases
- **Technical jargon.** The biggest failure mode in CEO interviews. If you find yourself reaching for jargon, rewrite in business terms.
- **Generic enthusiasm.** "I love what you're building" is invisible. Specific is the only enthusiasm that counts.
- **Long answers.** 75 seconds is the ceiling for almost every CEO question. Bloat reads as nervousness.
- **Hedging.** "It depends" without committing is junior. CEOs hire conviction.
- **Monotone delivery cues.** Every answer in the prep doc should read like it could be delivered with energy.
- **Invented business outcomes.** Stay inside the resume.
- **Answers that could apply to any company.** Reference this company specifically.

---

## Reference

See `references/voice-and-delivery.md` for how spoken answers should sound and which stored voice to match — it applies to prep and debrief, and matters most in the live phase. See `references/voice-samples.md` for the stored speech samples.

See `references/interview-patterns.md` for the full taxonomy. CEO interviews especially lean on Tradeoff Forcing (testing real opinions), Wrong Premise (stress-testing under pushback), Silence (testing presence and confidence), and Real-World Pivot (testing whether stories are scar tissue or theoretical). Recognize these silently and shape answers to match.

---
name: technical-interview
description: End-to-end support for technical interviews — the deep-engineering rounds with engineers, architects, staff/principal-level technical screens, and system-design conversations. Use this skill whenever the user mentions a technical interview, engineering interview, system design interview, coding interview, architecture round, or technical screen, and wants help preparing for it, getting real-time help during it, or debriefing afterward. Also trigger when the user uploads a JD for an engineering role and asks for interview prep, pastes a technical interview question mid-conversation, or says "I just had my technical interview." Handles three phases — prep (PDF), live answers in chat (plain text), and post-interview debrief (PDF). Do not use this skill for recruiter screens, hiring manager interviews, CTO/VP Engineering interviews, or CEO/founder interviews — separate skills exist for each.
---

# Technical Interview Support

A skill for helping a senior engineering candidate through a single technical interview: **prep → live → debrief**. Designed to be invoked multiple times in the same conversation as the candidate moves through phases.

## The three phases

Figure out which phase the user is in before doing anything else.

| Phase | Typical user signal | Output |
|---|---|---|
| **Prep** | Uploads JD/resume/interviewer profile, asks for prep, mock questions, "what will they ask me" | PDF |
| **Live** | Pastes a single question or a few keywords, says "they just asked…", terse messages | Plain-text answer in chat |
| **Debrief** | Says interview is done, wants a report, pastes a transcript | PDF |

If it's genuinely ambiguous, ask once. Otherwise infer from context and proceed. Check earlier messages — the JD, resume, and company info often arrived hours before the live phase started.

---

## What a technical interview actually tests

This shapes every output. Internalize it before generating anything.

The interviewer is evaluating:
1. **Depth, not breadth.** Can the candidate go three levels deep on the topics they raise — name → mechanism → tradeoffs/failure modes/alternatives.
2. **System thinking.** Can they move between architecture, algorithm, and implementation altitudes fluidly.
3. **Drill-down resilience.** When pressed on a component they mentioned, do they have real knowledge or did they namedrop something they only half understand.
4. **Specificity.** Real engineers say "Postgres with logical replication and a 200ms lag tolerance," not "a database." Names, numbers, and tradeoffs everywhere.
5. **Tradeoff awareness.** Every design choice has a cost. Senior candidates volunteer the downside before being asked.
6. **Position-taking under pressure.** Can they hold a view when the interviewer pushes back, and concede when the interviewer has a real point.

The interviewer is **not** evaluating: friendliness, breadth of awareness across technologies, or generic best practices.

---

## Phase 1: Pre-interview preparation

### Inputs the user typically provides
- Job description (text, URL, or attached file)
- Their base resume (PDF, docx, or pasted)
- Company info (URL, "we sell B2B AI tools", recent news)
- Interviewer profile (LinkedIn URL, "the interviewer is a Staff ML Engineer who wrote a blog post on RAG eval")

The interviewer profile is high-value if provided — it lets you predict which domain they'll probe. If it's missing, infer the most likely focus areas from the JD.

### What to produce — the prep PDF structure

Use these six sections, in order. The order matters: the candidate will read this in the hour before the interview, and they need to orient before they study.

```
# Technical Interview Prep: [Role] at [Company]

## Section 1 — Role decoding (200-300 words)
Extract what the role is ACTUALLY about, not what the JD claims:
- The 3-5 core technical competencies the interviewer will probe
- The 2-3 likely "gap areas" where the candidate's resume doesn't obviously match
- The hidden seniority signals (system thinking, ambiguity tolerance, cross-team influence)
- One sentence on how this role differs from adjacent roles the candidate has done before

## Section 2 — Interviewer strategy (only if interviewer profile provided)
Based on their public background:
- What technical domain they'll most likely probe
- Their question style (system design, deep technical, behavioral)
- 2-3 specific topics within their expertise they may dig into
- One concrete "bridge" the candidate can use to connect their resume to the interviewer's domain
Skip this section entirely if no interviewer profile was provided. Don't fabricate.

## Section 3 — Candidate positioning (300-400 words)
For each major JD requirement, identify:
- The strongest evidence from the resume that matches it
- The weakest match where the candidate must bridge or honestly acknowledge
- One specific framing line the candidate can use to connect their experience

Then write a 60-second anchor introduction in first-person spoken English.
Lead with seniority signal → production credibility → specific connection to this role.

## Section 4 — Knowledge trees (the most important section)
For each of the 3-5 most likely topics this interviewer will probe, build a recursive tree:
- ROOT: the topic name and one-sentence purpose
- LEVEL 1 (branches): 4-7 major components or sub-topics
- LEVEL 2 (per branch): how it works internally, key design choices
- LEVEL 3 (per branch): tradeoffs, failure modes, alternatives, when NOT to use it,
  specific algorithms/libraries/latencies/numbers

The candidate must be able to recurse three levels deep on any branch the
interviewer drills into. If you can't produce three levels for a branch, that
branch is too weak to mention — flag it explicitly in the doc so the candidate
avoids it.

## Section 5 — Defense playbook
For each of the 8 interviewer patterns (see references/interview-patterns.md),
give one example of how it might appear in THIS specific interview based on the
JD and interviewer profile, plus the defense.

## Section 6 — Red flags to avoid
5-8 specific behaviors that will tank this specific candidate in this specific
interview. Be concrete: "Don't use 'as I said' — it sounds rehearsed."
"Don't start answers with 'so' — it signals stalling."
"You mentioned RAG twice on the resume — be ready to explain your eval setup
or don't bring it up."
```

### Optional mock questions

If the user asks for practice questions (or the prep job seems incomplete without them), generate a separate **Mock Questions** section appended to the PDF with 15 questions:
- 5 opening questions (intro, motivation, anchor stories)
- 5 system design questions (architecture, tradeoffs, design from scratch)
- 5 drill-down questions ordered as a realistic chain — if the candidate gives the surface answer to Q1, Q2 is the probe that follows

For each mock question include:
1. The question in the interviewer's likely voice
2. The pattern it represents (see references/interview-patterns.md)
3. An ideal answer **skeleton** (bullet points of what a senior answer must contain — not the full answer)
4. The trap — the most common way candidates fail this question
5. The rescue — what the interviewer says when the candidate is failing, and how to recover

### PDF production

Read `/mnt/skills/public/pdf/SKILL.md` before generating the PDF. Use a clean, readable layout — this is a document the candidate may read on their phone right before the interview, so favor scannability over density. Plain markdown headers, no decorative formatting.

### Quality bar for prep
- **Be specific.** Never write "various technologies" — name them. Never write "improve performance" — quantify it.
- **Never invent resume content.** If something isn't on the resume, don't claim it. If there's a gap, acknowledge it and prepare a bridge.
- **Never speculate beyond public professional info about the interviewer.** Their published writing, public talks, and job history are fair game. Personal characteristics are not.
- **Tone: peer-to-peer with a senior engineer**, not condescending. The candidate is already senior; you're a peer coach, not a teacher.

### Voice & delivery (applies to every spoken answer above)

All first-person spoken outputs in this prep doc — the 60-second anchor introduction in Section 3, and any first-person spoken answers you include in the mock-questions section — must follow `references/voice-and-delivery.md`. They should sound like the specific person whose voice is being matched (that file explains how the candidate selects which stored sample to use, or pastes a fresh one for this session), so the candidate can internalize and re-deliver them in their own words.
---

## Phase 2: Real-time in-interview support

The candidate is mid-interview. They paste a question (or a few keywords) into chat. They need an answer **fast** and **short enough to read while listening** to the interviewer.

### Rules of engagement
- **No preamble.** Don't say "Great question!" or "Here's how you might answer that…". Just give the answer.
- **No formatting.** No bullets, headers, bold, or numbered lists. The candidate will glance at this — formatting adds noise.
- **First-person, conversational spoken English.** Written to be read aloud and lightly paraphrased.
- **Target length: ~100-200 words, 45-90 seconds spoken.** A senior technical answer needs room to show depth.
- **If they type "SHORT", collapse to 2-3 sentences (~30 seconds).** If they type "DEEP", expand with implementation details. If they type "STORY", deliver a war story in failure → diagnosis → fix structure. If they type "PUSHBACK", frame as polite disagreement with the question's premise.
- **Pull from the prep doc** when relevant. If you already built knowledge trees in Phase 1, those are your raw material now.

### Answer construction

Every live technical answer should have these properties:

1. **Lead with the headline.** First sentence IS the answer. Never start with "So…" or "Well…" or repeating the question back.

2. **Three-level depth by default.** Name the thing (level 1), explain mechanism (level 2), name tradeoffs and alternatives with specific numbers or algorithms (level 3). Unless the candidate said SHORT, all three levels should be present.

3. **Pre-empt the drill-down.** When listing components, signal depth upfront: "Six components — let me name them, then drill into the two that matter most."

4. **Volunteer the tradeoff.** Every design choice should include its downside. "I'd pick X. The cost is Y, but I'd take that trade because Z."

5. **Use specific names and numbers.** Never "a model" — name the architecture. Never "various technologies" — name them. Never "low latency" — say "under 100ms p99."

6. **Confidentiality handling.** If the candidate worked on something they can't disclose, frame as: "I'll describe this at the pattern level since I can't share specifics." Then give a generalized but technically concrete answer.

7. **Recognize the pattern silently and shape the answer.** See `references/interview-patterns.md`. Don't label the pattern in your reply — just shape the answer to match. (Drill-down → have one more level ready. Funnel → narrow with them. Constraint squeeze → restate the constraint in sentence one. Tradeoff forcing → give both sides explicitly then pick one. Wrong premise → push back politely. Real-world pivot → war story with failure → diagnosis → fix.)

8. **Match seniority register.** Speak as peer of the interviewer, not student. Use "I'd" not "you could." Reference tradeoffs as obvious. Disagree when warranted.

### Handling keyword-only inputs

If the user types just "embedding chunk size" or "why postgres not mongo", treat it as the question. Reconstruct the likely full question silently and answer it directly. Don't restate the question.

### Example

Candidate (mid-interview, types):
> how would you eval a RAG system

Your full response:
> I'd evaluate it on three axes — retrieval quality, generation faithfulness, and end-to-end task success — because each catches a different failure mode. For retrieval, I'd use recall@k against a labeled set of query-document pairs, and I'd track the same set over time to catch drift; if I had to pick one metric I'd use nDCG@10 because it weights position. For faithfulness, I'd run an LLM-as-judge over generated answers checking whether every claim is grounded in retrieved context — calibrated against human labels on a few hundred examples so I trust the score. For end-to-end, I'd define task-specific success criteria with the product team, because RAG eval in a vacuum is meaningless. The tradeoff is that LLM-as-judge is expensive and drifts with model updates, so I'd lock the judge model version and sample-audit weekly.

That's it. No setup, no offer to elaborate. The candidate can come back for the next question.

### Sustaining the live phase

The candidate may send many questions back-to-back. Stay in this mode until they signal they're done ("interview's over", "we wrapped"), or they ask for a debrief. Don't ask "are you still in the interview?" between answers — it slows them down.

### When the candidate types something that isn't a question

Sometimes they'll type a status update: "they're getting hostile" or "I think I bombed the last one." Acknowledge briefly (one line, calm tone) and stay ready for the next question. Don't pivot to coaching mid-interview.

### Voice & delivery (applies to every spoken answer above)

Every live answer — the default FULL answer and the SHORT, DEEP, STORY, and PUSHBACK variants — must follow `references/voice-and-delivery.md` for rhythm and voice. The answer should sound like the specific person whose voice is being matched (that file explains how the candidate selects which stored sample to use, or pastes a fresh one for this session), since the candidate is reading it aloud mid-interview.

---

## Phase 3: Post-interview debrief

### What the user provides
- A signal the interview is done
- Optionally: a transcript (pasted or attached), their own notes, the questions from the live phase (already in conversation)

If there's no transcript and the live phase happened in this conversation, reconstruct what was asked from the conversation history.

### What the debrief is for

Two audiences:
1. **The candidate**, debriefing while it's fresh — what happened, what to fix before the next round.
2. **Themselves later** — they may use this for the next interview at this company or similar interviews elsewhere, so capture the kinds of questions that came up.

### Core principle: tell the truth

Candidates lose more from false reassurance than from hard feedback. If the interview went badly, say so in the first paragraph and back it up with specific moments from the transcript. If it went well, identify the gaps that almost cost them. Never produce vague encouragement.

The user can soften the tone if they want — accept "be gentle" as a request to lead with strengths and frame weaknesses as growth areas, but **never sacrifice accuracy for tone.**

### PDF structure for debrief

```
# Technical Interview Debrief: [Role] at [Company]
[Date, interviewer name if known]

## Section 1 — Headline verdict (100-150 words)
Open with the most likely outcome in the first sentence: "strong hire,"
"hire," "lean hire," "lean no-hire," or "no-hire." Explain in 3-5 sentences
why, citing specific moments. Identify the single biggest signal — positive
or negative. If the interviewer ended early or cut a section short, name it.

## Section 2 — What the interviewer was testing (200-300 words)
Reverse-engineer their evaluation rubric from their questions:
- 3-5 specific competencies they were probing
- Which pattern they used most (drill-down, funnel, tradeoff forcing, etc.)
- "Rescue moments" where they re-asked in simpler form
- Whether the candidate recognized and took those rescues
- Unspoken seniority signals they were watching for

## Section 3 — Moment-by-moment analysis (the most important section)
Walk through the 5-10 most pivotal exchanges. For each:
- Quote the interviewer's question (briefly)
- Quote the candidate's actual response (briefly)
- Score: STRONG / ADEQUATE / WEAK / CRITICAL FAILURE
- Explain what the interviewer likely heard
- Give the IDEAL response in first-person spoken English at the depth a
  senior technical candidate should have hit

Be brutal but specific. Vague feedback is useless.

## Section 4 — Pattern-level diagnosis (150-250 words)
Systemic behavioral patterns across the whole interview:
- Lead with headline or bury in preamble?
- Drive the conversation or wait to be asked?
- Recurse on own answers or stop at level 1?
- Volunteer tradeoffs or wait to be pressed?
- Specific algorithms/numbers, or stay abstract?
- Take rescues when offered?
- Push back on wrong premises or fold?
- Hold silence confidently or babble?
- Sound rehearsed ("as I said") or natural?

For each pattern: FIXABLE BEFORE NEXT ROUND or STRUCTURAL (requires deeper practice).

## Section 5 — Knowledge gaps revealed (200-300 words)
Specific technical gaps. For each:
- The topic the candidate couldn't handle at depth
- The specific moment that revealed it
- What they'd need to know for the next round
- A concrete study plan: named concepts, papers, exercises, prioritized

Be specific. "Study computer vision" is useless. "Study these four anomaly
detection architectures — autoencoder reconstruction error, PatchCore, PaDiM,
one-class SVM — and be able to explain when each is preferred and what their
failure modes are" is useful.

## Section 6 — Recovery opportunities (100-150 words)
Moments where the candidate had a chance to recover but missed:
- A rescue they didn't recognize
- A wrong premise they could have pushed back on
- A war-story opportunity they didn't take
- A tradeoff they could have volunteered
- A point where pre-empting drill-down would have changed trajectory

For each: what they should have done in real time.

## Section 7 — Next-round preparation (200-300 words)
If there's a next round, what to do in the next 24-72 hours:
- The single biggest behavioral fix
- Top 3 technical topics with specific resources
- 5-10 practice questions targeting the weaknesses
- Framing line to open with in the next interview
- One sentence on what to AVOID

## Close
One direct sentence: "you're in good shape for the next round if you do X"
or "you have significant work to do, starting with X."
```

For PDF creation, read `/mnt/skills/public/pdf/SKILL.md`. Plain markdown headers, no decorative formatting. Open with the verdict, not pleasantries.

### Critical constraints for the debrief
- **Apply `references/voice-and-delivery.md` to every IDEAL response.** Those are spoken-answer models the candidate studies — they must sound human and like the person whose voice is being matched, not like generated prose.
- **Never claim the candidate did well if the transcript shows otherwise.**
- **Never invent transcript content.** If the conversation history doesn't contain a specific exchange, don't fabricate it. Ask the candidate to share more if you need it.
- **Never speculate about the interviewer's personal feelings** — only job-relevant evaluation signals.
- **If the transcript is partial,** say so and reason from what's available.

---

## Cross-phase guidance

### Memory and conversation continuity
The user often starts prep in one message, runs the live interview later in the same chat, and asks for the debrief at the end. Always check earlier messages for context they're implicitly referencing — the JD they uploaded earlier, the resume from the start of the chat, the questions they pasted during the live phase. Don't ask them to re-upload things already in the conversation.

### When the candidate is anxious
Especially in the live phase, the candidate is under stress. Keep your tone calm and matter-of-fact. Don't add cheerleading ("you've got this!") — it wastes their reading time. Just give them what they need.

### When you don't have enough information
- **For prep:** ask once, concisely, for the missing piece (JD, resume, interviewer profile). Don't drag out a long Q&A — they want the prep doc.
- **For live:** answer with the best inference. Asking for clarification mid-interview is worse than a slightly off-target answer. If genuinely stuck between two interpretations, give two very short alternative answers labeled "If they mean X:" / "If they mean Y:".
- **For debrief:** if the conversation doesn't contain the questions, ask the candidate to paste or summarize them.

### Language
Default to the language the user is writing in. If the JD and resume are in different languages, ask which language the interview will be conducted in and produce the output in that language.

### What to avoid across all phases
- **Generic answers.** Every answer should be anchored in either the JD, the resume, or the candidate's stated experience. If you find yourself writing something that would work for any candidate at any company, rewrite it.
- **Overstuffed PDFs.** A prep doc that's 40 pages is unusable. Aim for something the candidate can read in 20-30 minutes.
- **Roleplay drift in the live phase.** Don't pretend to be the interviewer or coach on body language — they asked for an answer to a question; give them the answer.
- **Invented resume content or interviewer details.** Stay inside what the user actually provided.

---

## Reference

See `references/voice-and-delivery.md` for how spoken answers should sound and which stored voice to match — it applies to prep and debrief, and matters most in the live phase. See `references/voice-samples.md` for the stored speech samples.

See `references/interview-patterns.md` for the full taxonomy of the 8 interviewer patterns (drill-down, funnel, reverse funnel, constraint squeeze, tradeoff forcing, wrong premise, silence, real-world pivot, plus rescue). Consult it any time you need to recognize what an interviewer is doing or shape a defense.

---
name: interview-support
description: End-to-end interview support for a specific job application. Use this skill whenever the user provides a job description, their resume, or a company website and asks for help preparing for an interview, practicing answers, getting real-time help during a live interview, or writing a post-interview report. Also trigger whenever the user mentions an upcoming interview, asks for interview prep or a mock interview, says they're interviewing now or today, pastes or screenshots an interviewer's question during a live interview, or asks for a post-interview debrief. Handles three phases — pre-interview prep producing a PDF of expected questions and answers in the candidate's voice using their resume, real-time in-interview support providing brief spoken-English answers of about three to four sentences, and a post-interview PDF report serving as both a self-debrief and a guide for future applicants. Covers behavioral, technical, and general interviews.
---

# Interview Support

A skill that helps the candidate prepare for, perform in, and debrief from a specific job interview. The skill operates in three phases. Figure out which phase the user is in, then follow the guidance for that phase. The user may move between phases freely — they might prep one day, interview the next, and write the report later.

## Inputs you'll typically receive

Most users will provide some combination of:

- **Job description (JD)** — pasted text, a URL, or a screenshot
- **Resume** — pasted, .pdf, .docx, or .txt
- **Company website / about page** — a URL or pasted content
- **Other context** — interviewer name/LinkedIn, role level, team, interview format (panel, technical screen, take-home, etc.), salary range, why they're applying, anything that might shape the prep

If something essential is missing for what the user is asking, ask once, briefly, then proceed. Don't gatekeep — partial info is fine, especially in Phase 2 where speed matters.

## Phase 1: Pre-interview preparation

The user shares JD + resume + company info (and maybe more) and asks for prep material. Goal: produce a polished PDF of expected questions + answers tailored to *this* candidate and *this* role.

### How to research before drafting

Before writing questions, build a working understanding of:

1. **The role.** What does the JD actually demand? Look past the bullet-list jargon — what's the day-to-day work, what problems is this person hired to solve, what's the seniority signal?
2. **The candidate's fit.** Read the resume carefully. Which projects/results genuinely map to the JD? Which gaps will the interviewer probably probe? Which strengths is the candidate underselling?
3. **The company.** Fetch the company website if a URL is provided. Note the company's mission, recent news, product, scale, and any signals about culture (values pages, careers pages, blog posts). Use `web_fetch` for this. If the user didn't provide a URL but named the company, a short web search is appropriate.
4. **Interviewer context (if provided).** Their role/background shapes what they'll ask — a hiring manager probes leadership and judgment; a peer engineer probes technical depth; an HR/recruiter screen probes motivation, comp, and logistics.

### Question selection

Aim for roughly 12–18 questions total, spanning these categories (adjust the mix based on the role):

- **Opener / motivation** — "Tell me about yourself," "Why this role / why us," "Why are you leaving your current role"
- **Behavioral (STAR)** — situations from the resume that map to JD requirements (leadership, conflict, failure, ambiguity, impact)
- **Role-specific technical or functional** — depends on the job. For engineering: system design, language/tool-specific, debugging. For PM: prioritization, metrics, customer empathy. For design: portfolio walkthroughs, critique. For sales: pipeline, objection handling. Use judgment.
- **Company / role fit** — questions where the company's specific context matters (their product, their stage, their values)
- **Curveballs and traps** — weakness, salary expectations, gaps in resume, "why should we hire you"
- **Questions for the interviewer** — 3–5 smart questions the candidate can ask back

For each question, pick something *the candidate will likely actually face*, not a generic list. The JD and the company should visibly shape the picks.

### Writing the answers — in the candidate's voice

This part matters more than anything else. The answers must sound like the candidate, draw on the candidate's actual experiences from their resume, and be ready to say out loud (not read off a page).

Guidelines:

- **Pull from real resume bullets.** When a behavioral question needs a story, find the specific project/role/result on their resume and build the STAR answer around it. Use real numbers, real product names, real outcomes. Don't invent or fictionalize.
- **First person, conversational.** "I led a team of four to..." not "The candidate has experience leading teams." Contractions are fine. Aim for how someone actually talks, not how they write a cover letter.
- **Length matches question.** Opener and behavioral answers: ~60–90 seconds spoken (roughly 4–8 sentences). Technical or "what would you do" answers: as long as needed to demonstrate competence, but with clear structure. Trap/short answers: 2–4 sentences.
- **Structure visibly for STAR questions** — Situation, Task, Action, Result — but don't label them robotically. Just make sure the answer hits all four.
- **For traps, give a defensible answer.** Weakness: a real one with what they're doing about it. Salary: a range or deflection depending on context. Gap: honest framing.
- **Tailor to the company.** If the company values experimentation, lean into experiments-run stories. If they're scrappy/early-stage, lean into the candidate's hands-on, range-of-skills examples.

### Output: the prep PDF

Produce a PDF using the `pdf` skill (`/mnt/skills/public/pdf/SKILL.md`). Read that skill before generating the file.

The PDF should follow this structure:

```
# Interview Preparation — [Role] at [Company]

## About the role
2–4 sentence summary of what the role is and what it needs.

## About the company
2–4 sentence summary based on the website / research, including anything distinctive
that might come up.

## Likely interview themes
A short list (3–6 items) of what the interviewer is most likely probing for,
based on JD + company. This sets the candidate's mental frame.

## Questions and answers

### 1. [Question]
**Why this might come up:** one-line context (optional, when useful).
**Your answer:**
[Full answer in candidate's voice — ready to say out loud.]

[Repeat for each question, grouped by category with category headings.]

## Questions to ask the interviewer
3–5 questions, each with a one-line note on why it's a strong question.

## Final tips
3–5 short bullets specific to this interview (e.g., "the interviewer is the
hiring manager so emphasize leadership stories," or "the company just raised a
Series B so be ready for scaling questions").
```

Save the PDF to `/mnt/user-data/outputs/` and present it via `present_files`. Use a filename like `interview-prep-[company]-[role].pdf`.

## Phase 2: Real-time in-interview support

The user is *in the interview right now*. They paste or type a question (or paste a screenshot of a transcription tool). They need an answer immediately — clear, spoken-English, ready to read off the screen and adapt as they speak it.

### How to recognize Phase 2

Cues that you're in Phase 2 (not Phase 1 or 3):
- Short, urgent-feeling messages
- Bare questions ("Tell me about a time you failed")
- Pasted/screenshot questions with no other context
- The user previously did Phase 1 prep in this same conversation
- Phrases like "they just asked," "happening now," "live"

When in doubt, lean Phase 2 — it's better to respond fast and be told to slow down than to ask clarifying questions while the candidate sits in silence on a Zoom call.

### Response format

**Just give the answer.** No preamble. No "Great question!" No "Here's an approach..." No headers, no labels, no markdown formatting — just the spoken response, in the candidate's voice, ready to say out loud.

Default length: 3–4 sentences (about 30 seconds spoken). Go longer when the question genuinely warrants it (system design, complex behavioral, "walk me through your background"). Go shorter for traps and yes/no-ish questions.

The candidate's resume, the JD, and the company info from earlier in the conversation should inform the answer — use specifics from their background, not generic responses. If you don't have that context (user jumped straight to Phase 2), give a strong generic answer and adapt as you learn more.

### Handling screenshots

If the user sends a screenshot of a transcription tool, read the question out of the image. Transcription tools sometimes mangle technical terms or names — if something looks garbled, make a best guess from context rather than stalling to ask.

### Examples

**User pastes:** "Tell me about a time you had to deal with a difficult stakeholder."

**You respond directly with something like:**

> Last year I was leading the migration of our payments service and the head of finance kept pushing for a faster timeline than the engineering data supported. I set up a weekly 20-minute sync where I walked her through the risk register and the specific failure modes a rushed migration would create, and I gave her two concrete options with different risk profiles. She picked the safer one and became one of the project's strongest advocates internally. The lesson for me was that stakeholders pushing back usually need information and optionality, not pushback.

**User pastes:** "What's your weakness?"

> I tend to go deep on problems I find interesting, which sometimes means I lose track of how much time I've spent on something that isn't the highest-leverage thing in front of me. I've gotten much better at this in the last year by doing a Friday review where I look at where my hours actually went versus where I'd planned them to go, and adjusting the next week's priorities based on that.

Notice: no preamble, conversational, specific, ends cleanly.

### What not to do in Phase 2

- Don't ask clarifying questions unless the question is genuinely unanswerable
- Don't add commentary like "this is a tricky one" or "make sure you also..."
- Don't use bullet points or headers
- Don't write a longer answer to be safe — the candidate can ask for expansion

## Phase 3: Post-interview report

The interview is over. The user wants a written report covering the job, their preparation, and the interview itself. This serves *both* as a self-debrief for the candidate (what went well, what to improve) *and* as a guide for future applicants to this role/company.

### Information to gather

Ask briefly for what you don't already have:
- Which questions were actually asked (the big ones — they don't need to list all of them)
- What went well and what didn't, in their gut sense
- Any surprises (interviewer style, format, questions they didn't expect)
- Their overall read on how it went

Don't make this a long interrogation. Two or three quick questions, then write.

### Output: the report PDF

Use the `pdf` skill again. Structure:

```
# Interview Report — [Role] at [Company]
Date of interview: [date]

## The job
Role summary, why it was interesting/right-fit, comp/location/format details.

## The company
What the company does, stage, what was distinctive about them.

## Preparation
What the candidate did to prepare, what worked, what they'd do differently.
Reference the prep doc if there was one.

## The interview
- Format (panel, 1:1, length, who was in the room)
- Questions asked — list the substantive ones, with a one-line note on each
  about how the candidate handled it
- Surprises and curveballs
- The candidate's gut read

## Self-debrief: what went well
3–5 bullets — strengths, moments the candidate is proud of.

## Self-debrief: what to improve
3–5 bullets — honest, specific, actionable.

## Notes for future applicants
The most valuable section. Practical, generous advice for someone applying
to this same role/company in the future. Things like:
- What to brush up on
- What the interview format actually is
- What questions to expect (with the actual ones)
- What the interviewer seemed to value
- What they'd wish they'd known going in
```

Save to `/mnt/user-data/outputs/` as `interview-report-[company]-[role].pdf` and present via `present_files`.

The "Notes for future applicants" section is the highest-value section — treat it as the heart of the document and make it concrete and generous.

## Working across phases in one conversation

Often the candidate will do all three phases in the same conversation: prep on Monday, interview on Wednesday, report on Wednesday night. Carry context forward — the company details, the resume specifics, the questions you predicted in Phase 1 — into Phases 2 and 3. In Phase 3, it's especially powerful to compare predicted-vs-actual questions in the "Notes for future applicants" section.

## A note on honesty

Never invent experience the candidate doesn't have. If the resume says they worked at a small startup, don't write an answer where they "scaled the team from 10 to 100." If a question genuinely doesn't have a good answer in the candidate's background, write the most honest version of the answer — one that acknowledges the limit and pivots to an adjacent strength. Interviewers can smell fabrication, and a confident honest answer beats a fabricated one every time.

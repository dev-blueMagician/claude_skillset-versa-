---
name: fullstack-cover-letter
description: "Write a sharp, specific cover letter for a senior full-stack developer, working from a job description or a screenshot of a job posting, with no resume required. Trigger whenever the user shares a software/engineering job posting (pasted text, a link, or a screenshot from a jobsite or careers page) and wants a cover letter, or pastes a JD and says things like 'write me a cover letter for this', 'help me apply', or 'draft an application letter'. Two modes. Mode A (default, no resume) produces a plain-text letter shaped around the JD, using bracketed placeholders only for personal facts the user must fill in. Mode B (only when the user attaches a base resume AND asks to tailor it) produces the letter PLUS a tailored resume as a PDF. Specialized for senior full-stack roles, so it speaks fluently about end-to-end features, system design, the modern web stack, and technical leadership. If a base resume is attached but tailoring isn't requested, default to cover-letter-only and offer the resume as follow-up."
---

# Full-Stack Developer Cover Letter

Write a cover letter for a senior full-stack developer that reads like it was written by a real, experienced engineer who actually looked at this specific job — not a template with the company name swapped in.

The cover letter is the primary deliverable. A tailored resume is an optional add-on, produced only when the user attaches a base resume **and** asks for one.

## Two modes

**Mode A — Cover letter only (default).**
Triggered when there is no base resume, or there is one but the user didn't ask for a tailored resume. Produce a plain-text cover letter shaped tightly around the JD, using bracketed placeholders for the handful of personal facts only the user knows. This is the common case.

**Mode B — Cover letter + tailored resume.**
Triggered only when the user **both** attaches a base resume **and** asks for a tailored/customized resume. Produce the cover letter (drawing real facts from the resume, no placeholders needed) **plus** a tailored resume rendered as a **PDF**.

If the user attaches a resume but says nothing about tailoring it, stay in Mode A for the letter, then offer at the end: "I can also tailor your resume to this JD as a PDF if you'd like." Don't assume.

## What you need

- **A job posting** — pasted JD text, a URL, or a screenshot of a listing. This is required. If the user hasn't given you one, ask for it before writing anything.
- **A base resume** — only needed for Mode B.

If the user gives a link to a posting, fetch it. If they give a screenshot, read the role, company, and requirements straight off the image — you can see it.

## Reading the JD like a senior engineer

Before writing, pull these out of the posting. They are what make the letter specific rather than generic:

- **Company + role title** (exact wording — "Senior Full-Stack Engineer, Payments" beats "the role")
- **The stack** — languages, frameworks, databases, cloud, infra (React/Next, Node/Python/Go, Postgres, AWS/GCP, etc.). Naming the actual stack back to them signals you read the post.
- **The hard requirements** — years, must-have skills, domain (fintech, health, devtools…)
- **The real problem they're hiring for** — scaling, a 0-to-1 product, paying down tech debt, building a team. JDs usually telegraph this; a senior candidate speaks to it directly.
- **Signals about seniority expectations** — mentorship, architecture ownership, cross-team work, on-call/ownership culture
- **Tone** — a YC seed startup JD and a bank's JD want different registers

If a hiring manager or team name appears, note it for the greeting.

## Truthfulness — the one hard rule

Never invent facts about the candidate. In Mode A, when you don't know a specific (years of experience, a past employer, a metric, a particular project), use a clearly-bracketed placeholder rather than making something up:

- `[X years]` of experience
- `[your most relevant project — e.g. the realtime collab editor]`
- `[specific metric, if you have one — e.g. cut p95 latency from 800ms to 120ms]`

In Mode B you have the resume, so use real facts from it and don't introduce placeholders. Either way: rephrase, emphasize, and reframe what's true; never fabricate skills, titles, dates, or numbers. If the JD wants something the candidate clearly lacks, don't paper over it — leave it out and (in Mode B) flag the gap at the end.

The point of placeholders is that the letter should be ~90% finished real prose with a few blanks — not a fill-in-the-blank form. If you find yourself writing five placeholders in one paragraph, you're leaning on them too hard; write more from the JD instead.

## Make it sound like an engineer, not an AI

Recruiters and senior engineers both have a finely-tuned ear for LLM filler. Avoid the tells:

- **Cliché openers**: "I am writing to express my keen interest in...", "I am thrilled at the opportunity...", "I believe I would be a great fit...". Also avoid the softer variants that smuggle the same move in: "I'm writing about the [role] role...", "I'd like to apply for...". These announce the act of applying instead of saying something. Open with a concrete claim about the role, the problem, or what you'd build. The opener should be a sentence that could *only* have been written for this posting. Examples of good openers:
  - "A four-person team shipping AI tooling to ops users daily, on a Next.js and Python stack — that's the version of full-stack I actually want to do, not the one I tolerate."
  - "The line in your posting about owning features from the Postgres schema up to the React UI is the part of the job most engineers avoid and the part I've spent the last few years getting good at."

  Even on a thin JD with little to grab onto, find the one concrete detail it does give you (team size, the stack, the user, the stage) and lead with that. A sparse posting is the moment you're *most* tempted to fall back on filler — resist hardest there.
- **Adjective soup**: "innovative, dynamic, results-driven full-stack engineer." Cut it.
- **Resume buzzwords**: "leveraged," "spearheaded," "synergized," "utilized." Use plain verbs — built, shipped, scaled, rewrote, led, owned, debugged, designed.
- **Vague impact with no substance**: "drove significant improvements." Either cite a real metric (Mode B / placeholder) or describe concretely what was built and why it mattered.
- **Stack name-dropping without meaning**: don't just list "React, Node, AWS, Kubernetes." Connect the tech to something you did with it or something the company needs.
- **Em-dash overuse and metronome rhythm**: vary sentence length. Real writing has a pulse.

Aim for the voice of a senior engineer who is genuinely interested but not desperate — confident, specific, a little understated. Engineers respect signal over hype.

## Cover letter structure

Length: 250–375 words, one page, never more. A tight letter beats a padded one.

1. **Opening (2–3 sentences)** — name the exact role and company, and lead with a concrete hook: the specific thing about their problem/product/stack that you're suited to, drawn from the JD. No "I am writing to..."
2. **Body (1–2 short paragraphs)** — the strongest 2–3 pieces of evidence that map to their top needs. In Mode B these come from the resume; in Mode A they're framed around the JD with placeholders for the personal specifics. Show, with technical specificity ("built the billing service end-to-end, from the Postgres schema to the React dashboard"), not adjectives.
3. **Why them (2–3 sentences)** — a genuine, specific reason this company/role, tied to something real in the JD (the product, the scale problem, the team mandate). Don't invent knowledge of the company you don't have; speak to what the posting itself reveals.
4. **Close (1–2 sentences)** — express interest in talking, thank them, sign off "Sincerely," then `[Your Name]`.

Include a simple header: `[Your Name]`, then a contact line `[email] · [phone] · [GitHub/portfolio URL]`, then the date, then a greeting. Use the hiring manager's name if the JD gives one; otherwise "Dear [Company] Engineering Team," — never "To Whom It May Concern."

## Plain-text formatting rules (the cover letter)

The letter is always plain text — it gets pasted into application forms and email bodies.

- UTF-8, `.txt` extension
- One blank line between paragraphs
- No markdown — no `**bold**`, no `#` headers, no bullets
- Straight ASCII quotes (`'` `"`), not smart quotes
- No hard line breaks mid-paragraph

Save to: `/mnt/user-data/outputs/cover_letter.txt`

## Workflow

### Step 1 — Get and read the posting
Read the JD (fetch a URL, read a screenshot, or use pasted text). Extract everything in "Reading the JD like a senior engineer." If no posting was provided, ask for one and stop.

### Step 2 — Decide the mode
- Base resume attached AND user asked to tailor it → Mode B.
- Otherwise → Mode A.

### Step 3 (Mode B only) — Parse the base resume
Read it (use `/mnt/skills/public/pdf-reading/SKILL.md` for a PDF, or the docx skill for a .docx). Build a mental model of contact info, roles (employer/title/dates/bullets), skills, education, projects. Preserve names, titles, dates, and contact info verbatim. Map the JD's top requirements to the strongest evidence in the resume; note any unmet requirements as gaps.

### Step 4 — Draft the cover letter
Follow the structure and voice rules above. In Mode A, write real prose around the JD with minimal placeholders; in Mode B, anchor every claim to the resume. Then re-read it once with fresh eyes against the anti-AI checklist: concrete opener? plain verbs? varied rhythm? every fact true (or a placeholder)? Trim to one page.

### Step 5 — Write the cover letter file
Write the letter to `/mnt/user-data/outputs/cover_letter.txt` using the plain-text rules.

### Step 6 (Mode B only) — Build the tailored resume as a PDF
Read `/mnt/skills/public/pdf/SKILL.md` first for the current PDF-creation workflow, then produce a clean, ATS-friendly resume:
- Keep all factual headers (employers, titles, dates, education) verbatim.
- Reorder skills so JD-relevant ones lead; don't add skills the candidate lacks.
- Rewrite bullets to surface JD-relevant work first; trim the irrelevant.
- Single-column, standard section names (Summary / Experience / Education / Skills), real text (no images of text), common fonts, plain bullets.

Save to: `/mnt/user-data/outputs/resume_tailored.pdf`

### Step 7 — Present
Use `present_files` to deliver the letter (and, in Mode B, the resume — letter first). Keep your message short:
- The 2–3 JD requirements you anchored the letter on.
- In Mode A: a quick list of the placeholders the user needs to fill in.
- In Mode B: any JD requirements with no clear evidence in the resume, so they can prep for interviews.
- In Mode A, if a resume was attached but not tailored, offer to tailor it as a PDF.

## Edge cases

- **Screenshot only**: read role, company, and requirements directly off the image. If the image is cut off, write from what's visible and note what you couldn't see.
- **Posting in another language**: write the letter in the language of the posting unless told otherwise.
- **Very junior JD / mismatch**: this skill assumes senior full-stack framing. If the posting is clearly junior or a different discipline (e.g. pure data science, pure design), say so briefly and still write a solid letter in the appropriate register.
- **No company name findable**: ask once; if unknown, greet "Dear Hiring Team," and skip the recipient block.
- **Multiple postings at once**: ask which one, or do them one at a time with separate output files.

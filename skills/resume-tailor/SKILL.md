---
name: resume-tailor
description: Generate a tailored .docx resume AND a matching plain-text cover letter that rewrite a candidate's base resume to fit a specific job description. Trigger this skill whenever the user provides BOTH a job description AND a base/original resume (in any format — pasted text, .pdf, .docx, .txt, or screenshot) and is applying or wants help applying to that job. Triggers on phrases like "tailor my resume," "customize this resume for this job," "make a resume for this position," "rewrite my resume for X role," "help me apply to this job," "write me a cover letter for this," or any time the user shares a job posting alongside their existing resume. ALWAYS produces both deliverables together — a polished .docx resume and a plain-text cover letter — keeping every personal fact intact while emphasizing JD-relevant skills and experience in natural, human-sounding language.
---

# Resume & Cover Letter Tailor

Generate a tailored .docx resume and a matching plain-text cover letter that align a candidate's existing resume with a specific job description, while preserving every factual personal detail.

**Every run produces both deliverables.** The cover letter is not optional — generate it together with the resume in the same response. Only skip it if the user explicitly says they don't want one.

## Required inputs

1. **Base resume** — the candidate's existing resume (file or pasted text)
2. **Job description** — the posting they're applying for (file, link, or pasted text)

If only one is provided, ask for the other before doing anything else. Don't guess at missing inputs.

Optional context that improves the cover letter — extract from the JD if possible, ask briefly only if absent and clearly needed:
- Company name
- Hiring manager's name

If no hiring manager is named, default the greeting to "Dear [Company Name] Hiring Team," — never "To Whom It May Concern."

## Core principles — do not violate

These apply to BOTH the resume and the cover letter.

### 1. Truthfulness lock
The base resume is the source of truth for facts. **Never invent**:
- Skills the candidate doesn't list
- Job titles, employers, or dates not in the original
- Quantitative metrics (e.g. "increased revenue 47%") that aren't already there
- Certifications, degrees, languages, or affiliations
- Stories, anecdotes, or projects in the cover letter that aren't grounded in the resume

You may rephrase, reorder, condense, expand, and emphasize what's already in the base resume. You may not introduce new factual claims. If the JD asks for something the candidate doesn't have, leave it out — don't paper over the gap. The cover letter is especially tempting territory for invention; resist.

### 2. Personal info is preserved verbatim
Copy these directly from the base resume without modification:
- Name
- Contact info (email, phone, location, LinkedIn, portfolio URLs)
- Education (institution, degree, dates, GPA if listed)
- Work history facts (employer, title, dates) — only the bullet *content* gets rewritten

The cover letter header must use the same name and contact info as the resume header.

### 3. Adapt skills and bullet content to the JD
- Read the JD for required skills, responsibilities, recurring keywords, and tone
- Reorder the candidate's skills list so JD-matching ones appear first
- Within each role, surface bullets that map to JD requirements; trim or shorten less-relevant ones
- Mirror the JD's vocabulary where the candidate has comparable experience (e.g., if the JD says "stakeholder management" and the resume says "client relations," it's fair to write "client and stakeholder relations")

## Sounding human, not AI

Both recruiters and screening tools pattern-match for AI prose. Avoid these tells in BOTH deliverables:

- **Cliché verb pile-ups**: "leveraged," "spearheaded," "orchestrated," "synergized," "utilized." Use plain verbs (built, ran, led, shipped, wrote, owned, fixed, designed, taught) and don't reuse the same opener twice in a row.
- **Empty adjective stacks**: "innovative, dynamic, results-driven solutions" — cut these entirely.
- **Vague impact claims with no numbers**: "drove significant improvements." If the base resume has a real metric, use it. If it doesn't, write a concrete description of what the person actually did. Never invent a number.
- **Em-dash overuse and one-note rhythm**: Vary punctuation and bullet length. Real human bullets aren't all 14 words long.
- **Generic openers** (resume summary): "Highly motivated professional with X years of experience..." — write something specific to *this* candidate and *this* role.
- **Cover-letter clichés**: "I am writing to express my keen interest...", "I believe I would be a great fit...", "I am thrilled at the opportunity...", "Please find my resume attached for your consideration." Cut these and write what the candidate actually has to say.
- **Robotic parallelism**: Slight variation in structure across bullets reads more naturally than perfect parallel form.

Aim for: specific, concrete, varied rhythm, register appropriate to the industry (a creative agency JD allows looser tone than a federal contractor).

## Cover letter specifics

**Length**: 250–400 words. Never more than one page. If the candidate's relevant experience is thin, a shorter, sharper letter beats padding.

**Structure** (in this order):
1. Header — candidate's name and contact info, matching the resume header exactly
2. Date
3. Recipient block — hiring manager name (if known) and/or company name
4. Greeting — "Dear [Name]," or "Dear [Company] Hiring Team,"
5. Opening paragraph (2–3 sentences) — name the role and company, give a specific reason you're applying, and a one-line positioning hook drawn from the resume. No "I am writing to..." openers.
6. Body paragraph(s) (1–2) — the 2–3 strongest pieces of evidence from the resume that map to the JD's top requirements. Show with specifics, don't list adjectives. Every claim here must trace back to something already in the resume.
7. Closing paragraph (2–3 sentences) — a brief connection to the company's mission or work (only if you can do so without inventing knowledge), express interest in talking further, and thank them.
8. Sign-off — "Sincerely," then the candidate's name on a new line.

**Plain text formatting rules**:
- Save as UTF-8 with a `.txt` extension
- Separate paragraphs with a single blank line
- No markdown — no `**bold**`, no `*italics*`, no `#` headers, no bullet points
- Straight ASCII quotes (`'` and `"`) rather than smart quotes, for cross-system compatibility
- Wrap is soft — don't insert hard line breaks mid-paragraph

**What the cover letter must NOT do**:
- Repeat the resume bullet by bullet
- Make claims about the candidate that aren't grounded in the resume
- Use a generic opener that could be sent to any company
- Exceed one page

## Workflow

### Step 1 — Parse the base resume
If it's a file, read it (use the pdf-reading or docx skills as needed). Extract a structured mental model:
- Contact block
- Summary / objective (if present)
- Work experience: each role's employer, title, dates, and bullets
- Education
- Skills
- Anything else (certs, projects, publications, languages)

Preserve all dates, titles, and employers exactly as written.

### Step 2 — Parse the JD
Pull out:
- Company name, and hiring manager name if present
- Required skills (technical and soft)
- Preferred / nice-to-have skills
- Key responsibilities
- Recurring keywords and phrases
- Seniority level and overall tone

### Step 3 — Map base → JD
For each significant JD requirement, find the strongest evidence in the base resume. Note JD requirements with no evidence — do not fabricate; just don't claim them. Surface these gaps to the user at the end so they can address them in interview prep.

### Step 4 — Draft the resume content
- **Summary** (2–3 sentences): Position the candidate for this specific role, using only facts from the base resume. Avoid generic openers.
- **Skills**: Reorder so JD-relevant skills lead. Don't add new skills.
- **Experience**: Keep every role and all factual headers. Rewrite bullets to lead with JD-relevant accomplishments. Trim or drop bullets that aren't relevant rather than padding.
- **Education / certifications / other**: Copy verbatim.

### Step 5 — Draft the cover letter
Following the structure in "Cover letter specifics" above, draft a 250–400 word letter. Pick the strongest 2–3 pieces of evidence from the resume that map to the JD's top requirements. Use specific examples — not adjectives.

Run a quick anti-AI check before finalizing: does it open with something specific (not "I am writing to express…")? Does it avoid the cliché list above? Do sentence lengths vary? Is every factual claim traceable to the resume?

### Step 6 — Render the resume as .docx
Read the docx skill at `/mnt/skills/public/docx/SKILL.md` first — it has the up-to-date instructions for producing a clean Word document. Follow its workflow.

Save the resume to: `/mnt/user-data/outputs/resume_tailored.docx`

### Step 7 — Write the cover letter as plain text
Write the cover letter directly to a `.txt` file using the formatting rules in "Cover letter specifics." No template, no script — just the text.

Save the cover letter to: `/mnt/user-data/outputs/cover_letter.txt`

### Step 8 — Present and summarize
Use `present_files` to deliver BOTH files together — resume first, cover letter second. In your message, briefly note:
- Which JD requirements you emphasized in the resume
- Which 2–3 pieces of evidence anchor the cover letter
- Any JD requirements where the base resume showed no clear evidence (so the candidate knows where to address gaps in interviews or networking)

Keep this summary short — the documents are the deliverables, not the explanation.

## ATS-friendliness checklist (resume)

Before considering the resume done, confirm:
- Standard section names: "Summary", "Experience" (or "Work Experience"), "Education", "Skills"
- Single-column layout — avoid text boxes, sidebars, or layout tables in the .docx
- All text is real text — no images of text, no rasterized output
- No critical info inside Word headers/footers
- Plain bullet character (•) — not custom Unicode shapes
- Common system fonts only (e.g., Calibri, Arial, Helvetica, Garamond, Georgia)
- Standard date formats (e.g., "Jan 2022 – Present")

## Visual design (resume .docx)

Aim for:
- Candidate name at the top, larger size (18–22pt), with contact info on a single line below
- Section headings (Summary, Experience, Education, Skills) in bold, slightly larger than body text, with a thin border or extra spacing for separation
- Body text 10–11pt, line spacing 1.0–1.15
- Margins around 0.7"–1"
- One typeface family throughout, regular and bold weights only
- One muted accent color for the name and section headings (deep blue or charcoal is a safe default); avoid bright or saturated colors

If the user requests style changes (different color, more conservative look, two-column, etc.), accommodate them — but warn against two-column layouts for ATS reasons unless the user is sure their target system handles them.

## Common edge cases

- **Base resume in another language**: Write both the resume and the cover letter in the language of the JD, unless the user specifies otherwise.
- **Career-change application**: Lean harder on transferable skills in the resume summary and the cover letter opener. Do not invent domain experience.
- **Sparse base resume**: Deliver a tight one-page resume and a shorter cover letter (closer to 200 words) rather than padding either.
- **JD asks for years of experience the candidate doesn't have**: Don't fudge dates. Apply with what they have, and flag the gap to the user at the end.
- **Company name not clearly identifiable in the JD**: Ask the user once, briefly. If they don't know, use a neutral greeting like "Dear Hiring Team," and skip the recipient block.
- **Generic JD with no specific role title**: Use the closest descriptor in the JD (e.g., "the Senior Engineer position on your platform team") rather than inventing a title.

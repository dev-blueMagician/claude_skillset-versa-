---
name: linkedin-cold-message
description: Generate LinkedIn cold outreach messages — a connection request note (≤300 chars), a follow-up direct message, and an InMail — to contact recruiters, HR, hiring managers, CTOs, CEOs, founders, or other targets about remote job opportunities. Trigger this skill whenever the user shares a person's LinkedIn profile (URL or pasted content) along with information about that person and wants help reaching out, even if they don't explicitly say "write a cold message." Phrases like "help me reach out to this person," "draft a message for [name]," "I want to contact this CTO," "here's their LinkedIn profile and company info," or simply pasting profile content + recipient info should all activate this skill. Use it any time the goal is convincing a stranger on LinkedIn to accept a connection and engage in a job-related conversation.
---

# LinkedIn Cold Message Writer

A skill for writing LinkedIn cold outreach to recruiters, HR, hiring managers, CTOs, CEOs, founders, and similar contacts about remote job opportunities. Produces three coordinated messages per request: a connection request note, a follow-up direct message, and an InMail.

## Inputs

The user will provide some combination of:

- The recipient's LinkedIn URL and/or pasted profile content (name, role, company, recent posts, about section)
- The recipient's company website link or pasted company info
- Other context they've gathered: recent posts, news about the company, mutual connections, a specific role being hired for, etc.
- The sender's own background — current role, skills, experience, what kind of remote role they're targeting, links to portfolio/GitHub/past work

**Before drafting, check what's actually been provided:**

- If a company website URL is given but no description of what the company does, fetch the URL to understand it. Same for any profile or article URLs.
- If the sender's own background is missing or thin, ask for it once before drafting. A cold message without a real value signal is just noise — don't paper over it.
- If the recipient's role is unclear from the profile, ask before drafting (the message changes a lot based on whether you're writing to a CTO vs. an HR recruiter).
- If there is no specific hook to work with — nothing concrete about the person, their work, or their company — ask the user for one. Don't fabricate one.

## Outputs

Always return three messages, in this order, clearly separated and labeled:

1. **Connection request note** — hard cap of 300 characters including spaces. This is the bottleneck; everything else depends on the recipient accepting. Aim for 250–290 characters and verify the count before delivering.
2. **Direct message** — to send after the recipient accepts the connection. Roughly 100–180 words. Builds on the connection note, goes deeper, ends with a clear ask.
3. **InMail message** — for use without an existing connection (paid InMail or open-profile messaging). Roughly 150–250 words. More self-contained than the DM since the recipient hasn't engaged yet.

All three should share one voice and one narrative thread — but they are not the same message at three lengths. The DM assumes acceptance, so it can drop some of the "why I'm reaching out" framing. The InMail assumes a cold start, so it has to do that framing itself.

Output as plain text. No markdown, no bullet points, no headers inside the message bodies themselves.

## What makes a cold message work

Four ingredients, in roughly this order:

1. **A specific hook.** Something concrete from their profile, a recent post, the company's product, or a piece of news. This is the single most important element. Generic openers are deletion fuel.
2. **Why this hook leads to *them specifically*.** Not "I see your company is hiring," but "I noticed you've been writing about onboarding flows — that's the exact problem I shipped a fix for at X."
3. **A concrete value signal.** One sentence on what the sender brings that's relevant to *this recipient*. Specific over generic — "I shipped a real-time analytics dashboard to 50k users" beats "passionate full-stack engineer."
4. **An easy ask.** A question, an offer to share more, a 15-minute call. Never "let me know if you're hiring" — that puts the work on them.

## Adapting to the recipient

The hook, the value signal, and the ask all shift based on who you're writing to. Identify the recipient's role from their profile before drafting.

- **CTO / VP Eng / Engineering leadership** — Lead with technical specifics. Tech stack overlap, scale shipped, hard problems solved. Ask is usually "would love to compare notes on X" or "is your team open to a [role] hire." Skip HR-speak; they'll find it grating.

- **CEO / Founder** (especially at smaller / earlier-stage companies) — Lead with mission or business resonance. What problem they're solving, why it draws you in. Value signal is impact-shaped: revenue, growth, users, outcomes. Founders respond to people who get the *why* of the company, not just the stack.

- **HR / Recruiter / Talent** — Be clean and direct about role fit. Reference the specific role if you know it. Value signal is credentials-shaped: years, key tech, prior companies, notable shipped work. Make it easy to slot the sender into their existing pipeline.

- **Hiring manager / Engineering manager / Director** — Hybrid. Technical credibility plus role match. They're filtering for "can this person do the job and work well on my team."

- **PM / Designer / Senior IC** (for referral or peer outreach) — Treat as peer-to-peer. Focus on the work itself, ask for a chat or a referral, don't pitch like it's a sales call.

If the role doesn't fit cleanly into any of these, default to: lead with a hook from their actual work, name what you bring that connects, ask something easy.

## Tone

Warm, specific, human. Professional but not stiff. Sounds like a real person who actually read their profile.

**Avoid:**

- "I hope this message finds you well"
- "I came across your profile and was impressed by..."
- "I am a passionate / driven / results-oriented [role]"
- LinkedIn corporate speak: synergy, ecosystem, leverage, value-add, dynamic, rockstar, ninja
- Empty flattery — "loved your post!" with no detail
- Opening with "I'm looking for a remote job" — that's about the sender, not them
- Run-on sentences with three commas
- Closing with "Looking forward to hearing from you" (it's a polite default; replace with something specific)

**Lean toward:**

- Concrete nouns over abstract ones
- One or two strong specifics over a list of weak ones
- A question they could answer in a sentence
- Plain language someone would actually use out loud

## Format requirements

- **Connection note**: count characters carefully. Hard cap 300; aim for 250–290. Verify the count before returning. The line break between greeting and body counts as characters.
- **All messages**: plain text only. No markdown bold, no bullet points, no headers inside the message body.
- **Address the recipient by first name only** unless their LinkedIn shows they go by something else.
- **Sign off with the sender's first name.**

## Output structure

Format the response like this:

```
CONNECTION REQUEST NOTE (XXX / 300 chars)

[message text]

---

DIRECT MESSAGE (after they accept)

[message text]

---

INMAIL MESSAGE

[message text]
```

If there are gaps that weakened the messages (no hook, no sender background, recipient role unclear), note them in one or two lines at the end so the user knows what would strengthen the next round.

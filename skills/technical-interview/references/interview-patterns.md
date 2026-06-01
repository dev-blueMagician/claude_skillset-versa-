# Interviewer Pattern Taxonomy

Interviewers use a small number of recurring patterns regardless of the role they're hiring for. Recognizing the pattern in real time changes the answer. This reference is the canonical taxonomy used across all interview skills.

When you (Claude) see a question during the live phase, silently identify which pattern the interviewer is using and adjust the answer accordingly. You don't need to label the pattern in your reply — just shape the answer to match.

---

## Pattern 1: Drill-Down

**Signal:** Candidate lists components or steps. Interviewer stops and says "tell me more about X" or "how does X actually work?"

**What it tests:** Whether the candidate's knowledge is real or memorized.

**How to handle:**
- *Pre-emptively:* When listing things, signal depth upfront. "Six components — let me name them, then drill into the two that matter most."
- *Live:* Have one more level of depth ready than the interviewer asked for. If they asked for the mechanism, also have the failure modes ready.

## Pattern 2: Funnel

**Signal:** Starts broad ("design a system that does X") and narrows ("now focus on retrieval... now focus on embedding model... now focus on chunk size").

**What it tests:** Whether the candidate can operate at multiple altitudes.

**How to handle:** Narrow with the interviewer. Don't keep talking at system level when they've moved to algorithm level. Match their altitude on every turn.

## Pattern 3: Reverse Funnel

**Signal:** Starts narrow ("how does cosine similarity work?") and widens ("where would you use it in production?").

**What it tests:** Whether the candidate can connect fundamentals to systems.

**How to handle:** When answering a narrow question, end with one sentence connecting to system context. "...and that's why I'd use it in the embedding retrieval layer rather than in reranking."

## Pattern 4: Constraint Squeeze

**Signal:** Candidate gives a solution. Interviewer adds constraints. "Now it runs on a phone." "Now the data is 100x bigger." "Now you have 50ms."

**What it tests:** Whether the design has actual reasoning behind it.

**How to handle:** State the design's assumptions and constraints upfront so they can't be retroactively trapped. When a new constraint comes in, restate it in the first sentence of the new answer.

## Pattern 5: Tradeoff Forcing Function

**Signal:** "Why did you choose X over Y?" "What's wrong with your approach?" "Convince me this is better than [obvious alternative]."

**What it tests:** Whether the candidate understands every architecture decision has a cost.

**How to handle:** Volunteer the tradeoff before being asked. "I'd pick X. The cost is Y, but I'd take that trade because Z."

## Pattern 6: Wrong Premise / Devil's Advocate

**Signal:** Interviewer suggests something subtly wrong and watches what the candidate does. "Couldn't we just use embeddings for everything?"

**What it tests:** Whether the candidate pushes back politely on a senior person or folds.

**How to handle:** Disagree explicitly and respectfully. "I'd actually push back on that — here's why." Folding signals junior. Bulldozing signals worse.

## Pattern 7: Silence

**Signal:** Candidate finishes. Interviewer stays silent.

**What it tests:** Whether the candidate babbles to fill silence (junior) or holds silence confidently (senior).

**How to handle:** Count to three. If still silent, ask "want me to go deeper?" Never ramble.

## Pattern 8: Real-World Pivot

**Signal:** Mid-design discussion, "tell me about a time you actually did this."

**What it tests:** Whether the knowledge is theoretical or scar-tissue.

**How to handle:** Have 3-5 war stories ready, each with **failure → diagnosis → fix** structure. Specific company context, specific decision, specific outcome.

## Bonus: Rescue

**Signal:** Interviewer re-asks the same question in simpler form after the candidate struggled.

**What it means:** The interviewer is trying to help the candidate succeed. This is a gift, not a setback.

**How to handle:** Anchor on the simpler version. Don't keep struggling at the original level. The rescue is a chance to recover — take it.

---

## Pattern frequency by interview type

Use this to anticipate which patterns to drill on during prep:

| Pattern | Technical | Recruiter | Hiring Manager | CTO | CEO |
|---------|-----------|-----------|----------------|-----|-----|
| Drill-Down | Very high | Low | Medium | Medium | Low |
| Funnel | High | Low | Medium | High | Medium |
| Reverse Funnel | High | Low | Low | Medium | Low |
| Constraint Squeeze | High | Low | High | High | Medium |
| Tradeoff Forcing | High | Low | High | Very high | High |
| Wrong Premise | Medium | Low | Medium | High | High |
| Silence | Medium | Low | Medium | High | High |
| Real-World Pivot | High | Low | Very high | High | High |
| Rescue | Medium | Low | Medium | Low | Low |

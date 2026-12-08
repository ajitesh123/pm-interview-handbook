# AI Product Sense

**TL;DR.** AI product questions are product questions with three extra pressures: the product will sometimes be wrong, every answer costs money and time, and offline quality does not always show up live. Show you can design for all three.

---

## 1. Is AI the right tool?

Start here. Interviewers like candidates who can say "not here".

| Good fit | Poor fit |
|---|---|
| Messy inputs (language, images, audio) | Exact rules already work (tax math, form validation) |
| Many acceptable answers (drafting, summarizing) | One right answer with high cost of error and no review |
| A person can review cheaply | Nobody will check the output |
| The baseline is slow or expensive human work | Users want predictability more than flexibility |

Always name the **non-AI baseline** and why AI beats it.

## 2. Design for being wrong

Every AI feature will produce bad outputs. Plan for it.

| Failure | Example | Design response |
|---|---|---|
| Made-up facts | Cites a policy that does not exist | Ground answers in sources; show citations; say "I'm not sure" |
| Wrong action | Issues a refund it should not | Require confirmation; limit actions; human approval for irreversible steps |
| Unsafe or biased output | Harmful content to a child | Filters, red-teaming, narrower scope |
| Silent quality drift | Model update changes tone | Regression test set; monitoring |

Ask: **how bad is each error, and how will the user notice and fix it?** Match the level of automation to the cost of error.

## 3. Human in the loop

A spectrum, not a switch:

1. **Suggest:** AI drafts, person decides (writing help).
2. **Act with review:** AI acts, person can undo (auto-categorizing email).
3. **Act with escalation:** AI acts on easy cases, hands hard ones to a person (support agent).
4. **Fully automatic:** only when errors are cheap and rare.

Move right only as evidence builds.

## 4. Evaluate before launch

- **Build a test set** from real cases, weighted to the real mix, including hard and risky ones.
- **Define "good"** with a rubric: correctness, completeness, tone, safety.
- **Grade** with people on a sample, and with automated graders at scale (and check the graders against people).
- **Set bars per category.** An average hides the risky tail.
- **Shadow mode:** run the AI alongside the current process and compare.

## 5. Measure after launch

| Type | Examples |
|---|---|
| Task success | Resolved without human, accepted suggestion, completed task |
| Effort | Edits per output, retries, time to finish |
| Explicit feedback | Thumbs up/down, reports |
| Retention | Do people come back to the AI feature? |
| Guardrails | Escalation rate, harmful output rate, cost per task, latency |

**Offline wins that fail live** are common. Causes: the test set did not match real traffic, users behave differently when the AI is visible, latency made people give up, or the metric moved but the job did not get easier.

## 6. Cost and latency

- Cost per task matters as much as quality at scale.
- Levers: smaller models for easy steps, caching, shorter prompts, routing hard cases to bigger models, batching where users do not wait.
- Latency: streaming output, showing progress, doing work before the user asks.
- Say the tradeoff out loud: "A larger model improves accuracy a bit but doubles cost and latency. For this job, a smaller model with retrieval is the better call."

---

## Worked mini-example: users say the assistant is confident but wrong

1. **Clarify.** Which tasks? How often? What harm? Assume factual questions about the user's own company documents.
2. **Diagnose.** Is the source missing, retrieved badly, or ignored by the model? Sample wrong answers and trace each.
3. **Build.** Answers grounded only in retrieved documents, with citations; "I couldn't find this" when retrieval is weak; one-tap "this is wrong" that feeds the test set.
4. **Measure.** Share of answers with a valid citation, wrong-answer reports per thousand answers, task success.
5. **Tradeoff.** More "I don't know" answers will lower perceived helpfulness at first. Accept that; trust is the long-term asset.

## Common mistakes

- Adding a chatbot because it is AI season.
- No plan for wrong outputs.
- Only offline evals.
- Ignoring cost per query.
- Full automation on day one for high-risk actions.

---

## Watch

- [AI product sense](https://www.loom.com/share/3b99f29b5a2c432893285d52323b8645)

## Practice

- [PM Coach · AI Product Sense](https://app.toughtongueai.com/run/pm-coach-ai-product-sense-6ae7885ce530882fff00f19b/) then [PM Mock · AI Product Sense](https://app.toughtongueai.com/run/pm-mock-ai-product-sense-6ae7845de530882fff00f145/)
- Full room: [PM Mock · AI Lab Room](https://app.toughtongueai.com/run/pm-mock-ai-lab-room-6ae785db15fb46c3b6c09288/)
- More questions: [question-bank/ai-product-sense.md](../question-bank/ai-product-sense.md)

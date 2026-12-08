# Root Cause: Why Did the Number Move?

**TL;DR.** Do not guess. Pin the change down, confirm the data is real, separate internal from external causes, slice until the change concentrates somewhere, then test your top hypotheses and act.

---

## What the interviewer is scoring

- A calm, ordered process instead of a brainstorm.
- Good first questions that cut the space in half.
- Knowing which data to pull and what each result would mean.
- Landing on a likely cause **and** an action.

## The five first moves

### 1. Pin it down

| Question | Why it matters |
|---|---|
| Which metric exactly, and how is it defined? | "Users" can mean many things. |
| How big is the change? | A 2 percent wobble may be noise. A 20 percent drop is not. |
| Since when? Sudden or gradual? | Sudden points to a release, outage or data issue. Gradual points to competition, seasonality or product decay. |
| Compared to what? | Week over week, year over year, vs. forecast? |

### 2. Is the data real?

Before anything else, rule out measurement problems:
- Logging or tracking change in a release.
- Pipeline delay or failed job.
- Definition change (e.g. new bot filter).
- Dashboard bug or time zone shift.

Ask: "Do other related metrics show the same drop?" If revenue held but sessions fell, suspect tracking.

### 3. Us or the world?

| Internal | External |
|---|---|
| A new release or experiment | Seasonality, holidays, school calendars |
| An outage or performance regression | Competitor launch or promotion |
| Pricing, policy or ranking change | News events, regulation |
| Marketing spend paused | Platform change (OS update, app store policy, search engine update) |

### 4. Slice it

Cut the metric until the drop concentrates:

- **Platform:** iOS, Android, web. App version.
- **Geography:** country, city.
- **User type:** new vs. returning, free vs. paid, heavy vs. light.
- **Source:** organic, paid, referral, search, notifications.
- **Funnel step:** where in the flow do people drop?

If the drop sits in one slice (e.g. Android, latest version), you have a strong lead.

### 5. Hypothesize, test, act

Rank 2 or 3 hypotheses by likelihood. For each, say:
- What data would confirm or rule it out.
- What you would do if it is confirmed.

End with an action: roll back, fix, communicate, or monitor. Also say what you would add so this is caught faster next time.

---

## Decompose with a formula

Many metrics break into parts. Find which part moved.

```
Daily posts = daily active users × share who post × posts per poster
Revenue     = visitors × conversion rate × average order value
Rides       = ride requests × match rate × (1 − cancellation rate)
```

If DAU is flat but share who post dropped, the problem is in the creation flow, not in growth.

## Worked mini-example: Ride cancellations up 12 percent

1. **Pin down.** Rider or driver cancellations? Since when? All cities? Assume rider cancellations, gradual over 4 weeks, worse in large cities.
2. **Data real?** No definition change. Driver-side metrics also show more cancellations after match. Real.
3. **Us or world?** Internal: a new pricing display shipped 5 weeks ago. External: a competitor ran promotions in large cities.
4. **Slice.** Cancellations concentrate after the match, when the ETA appears. Longer ETAs in large cities.
5. **Hypotheses.** (a) Fewer drivers online → longer ETAs → riders cancel. (b) Competitor promos → riders book both apps and cancel one. Check driver supply hours and multi-app behavior where visible.
6. **Act.** If supply: driver incentives at peak in affected cities. If competition: match promos selectively and improve ETA accuracy. Add an alert on cancellations after match by city.

## Common mistakes

- Brainstorming twenty causes before asking a single clarifying question.
- Skipping the data-quality check.
- Slicing randomly instead of following the biggest change.
- Ending with "it could be many things" instead of a most-likely cause and a next step.
- Forgetting the other side of a marketplace.

---

## Watch

- [Root cause: why did the number move?](https://www.loom.com/share/dcb6597991384f69920a6f9dba23541b)

## Practice

- [PM Coach · Root Cause](https://app.toughtongueai.com/run/pm-coach-root-cause-6ae7893015fb46c3b6c0928f/) then [PM Mock · Root Cause](https://app.toughtongueai.com/run/pm-mock-root-cause-6ae785cf15fb46c3b6c09287/)
- Six-minute drill: [PM Drill · Root-Cause First Moves](https://app.toughtongueai.com/run/pm-drill-root-cause-first-moves-6ae7874415fb46c3b6c0928a/)
- Case mocks: [Reddit Traffic Drop](https://app.toughtongueai.com/run/pm-interview-root-cause-analysis-reddit-traffic-drop-677e5207261d3f3e3803b952/) · [Lyft Cancellations](https://app.toughtongueai.com/run/pm-interview-root-cause-analysis-lyft-cancellations-685b090cfeddee7fe2e60489/)
- More questions: [question-bank/metrics-and-root-cause.md](../question-bank/metrics-and-root-cause.md)

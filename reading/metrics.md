# Metrics: Goal, North Star, Inputs, Guardrails

**TL;DR.** Never start with metrics. Start with what the product is for. Then pick one number that best shows it is working, the few levers that move that number, and the things that must not break.

---

## Why candidates struggle

The question "How would you measure X?" invites a list. Lists feel safe and score badly. The interviewer wants to see you **choose**, then defend the choice under pushback.

## The four layers

| Layer | What it is | Example (a podcast app) |
|---|---|---|
| Goal | Why the product exists, for users and for the business | Help people find and keep listening to shows they love; grow subscriptions |
| North star | One number that captures delivered value | Weekly listening hours per active listener |
| Inputs | 3 to 4 levers that drive the north star | New listeners activated, shows followed per listener, episode completion rate, weekly return rate |
| Guardrails | Things that must not get worse | Ad complaints, unfollow rate, app crashes, creator churn |

## Step 1: Goal

Ask yourself:
- Who uses this, and what do they get?
- What does the company get?
- Where is the product in its life? A new launch cares about adoption. A mature product cares about retention and monetization.

Say the goal in one sentence before anything else.

## Step 2: North star

A good north star:

| Property | Test |
|---|---|
| Reflects user value | If it rises, are users actually better off? |
| Leads revenue | Does it tend to come before business results? |
| Moves on a useful timescale | Can a team see it change within weeks? |
| Hard to game | Can someone push it up without creating value? |

Common shapes:
- **Engagement products:** active users doing the core action, or time in the core action.
- **Marketplaces:** completed transactions (both sides matched).
- **Productivity tools:** tasks completed, or teams active weekly.
- **Commerce:** purchases or revenue per visitor.

Avoid vanity numbers: total downloads, registered users, raw page views.

## Step 3: Inputs

Break the north star into a simple formula. For example:

```
Weekly listening hours = active listeners × sessions per listener × minutes per session
```

Each term is an input a team can own. Add one input for **supply** if the product depends on creators or sellers.

## Step 4: Guardrails

Ask: "How could we hit the north star and still hurt the business or users?"

- Autoplay inflates time but annoys people → guardrail: hide or skip rate.
- More notifications raise sessions → guardrail: notification opt-out.
- Cheaper prices raise purchases → guardrail: margin per order.

One or two guardrails is plenty. Say why each matters.

## Step 5: Answer the follow-ups

Interviewers almost always push. Prepare for these:

| Follow-up | What they want |
|---|---|
| "Only one metric. Which?" | Commit. Say the north star and why. |
| "How could it mislead you?" | Name the gaming risk and the counter-metric. |
| "It went up 5 percent. Good?" | Check guardrails, segments and whether the change was caused by us. |
| "What would you set as a target?" | Compare to baseline and past growth; pick a stretch but plausible number. |
| "How would you know a new feature helped?" | An A/B test or a staged rollout with a holdout. |

---

## Launch metrics vs. mature metrics

| Stage | Focus | Example metrics |
|---|---|---|
| First weeks | Did people try it and get value once? | Trial rate, first-task success, day-1 return |
| First quarter | Do they come back? | Week-4 retention, weekly active users of the feature |
| Mature | Is it growing and paying off? | Retained active users, revenue per user, contribution to the parent product |

## A worked mini-example: an AI chat assistant at launch

- **Goal:** prove people get real value in daily work, and build a habit.
- **North star:** weekly active users who complete at least one multi-turn conversation.
- **Inputs:** new sign-ups, first-session success (user does not abandon after one reply), conversations per user per week, week-4 retention.
- **Guardrails:** thumbs-down rate, safety incidents per million messages, cost per active user.
- **Misleading risk:** sign-up curiosity spikes, then fades. Read retention cohorts, not just totals.

## Common mistakes

- Starting with metrics before the goal.
- A list of fifteen metrics with no pick.
- A north star that the team cannot move (e.g. company revenue for a small feature).
- Forgetting the other side of a marketplace.
- No guardrail, so the answer reads as "grow at any cost".

---

## Watch

- [Metrics: goal, north star, inputs, guardrails](https://www.loom.com/share/f44347ce9ddc418fb3a8c51b2437f5c6)
- [ChatGPT launch metrics, worked](https://www.loom.com/share/8c12bfd83af1489ba7d7453d84e3bfc9)

## Practice

- [PM Coach · Metrics](https://app.toughtongueai.com/run/pm-coach-metrics-6ae78a1d622e61dd05f1b27c/) then [PM Mock · Metrics](https://app.toughtongueai.com/run/pm-mock-metrics-6ae785f4e530882fff00f189/)
- Six-minute drill: [PM Drill · Metric Pick](https://app.toughtongueai.com/run/pm-drill-metric-pick-6ae786e2e530882fff00f18d/)
- More questions: [question-bank/metrics-and-root-cause.md](../question-bank/metrics-and-root-cause.md)

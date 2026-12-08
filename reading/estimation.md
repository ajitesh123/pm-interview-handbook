# Estimation, the PM Way

**TL;DR.** Structure first, numbers second. Say every assumption out loud, keep the math round, check the answer a second way, and end with what the number means for a decision.

---

## Why PMs get estimation questions

Not because PMs do arithmetic all day. Because estimation shows:
- Whether you can break a fuzzy question into parts.
- Whether your assumptions are grounded in how people behave.
- Whether you stay calm and clear under a little pressure.
- Whether you connect a number to a business choice.

## The five steps

### 1. Clarify

Pin down exactly what you are counting.

| Ambiguity | Example question |
|---|---|
| Scope | Worldwide or one country? |
| Unit | Revenue or units? Gross or net? |
| Time | Per day, per year, at peak? |
| Definition | "Users" means monthly active, or anyone with an account? |

### 2. Write the equation

Say it before any number. Two families:

**Top-down (demand side)**
```
Population × share in target segment × adoption rate × frequency × price
```

**Bottom-up (supply side)**
```
Number of outlets × capacity per outlet × utilization × price
```

Pick the one where you have better intuition. Mention the other as your check.

### 3. Plug in numbers

- Round aggressively: 330 million becomes 300 million.
- Use powers of ten: 3 × 10^8.
- Segment when behavior differs a lot (heavy vs. light users, urban vs. rural, consumers vs. businesses).
- Say why each number is reasonable: "About a third of people own a pet, based on how common pets are in my circle and what I've read."

### 4. Sanity check

- Compare to a known anchor (population, company revenue you know roughly, a physical limit).
- Do a quick second route.
- Name the assumption that moves the answer most: "If payer share is 5 percent instead of 10, revenue halves."
- Give a range if the interviewer asks for one.

### 5. So what

One sentence connecting the number to a decision:

> "At roughly $17 billion, growing payer share is a bigger lever than raising prices, so I'd start there."

---

## Handy anchors

Keep a short list in your head. Round is fine. Examples of the kind of anchors that help (check the current numbers yourself before an interview):

- World population, US population, number of households.
- Typical smartphone ownership in developed markets.
- Hours in a year (about 8,760), seconds in a day (about 86,400, round to 10^5).
- Rough revenue scale of a few big companies you follow.

## Math tricks

| Trick | Example |
|---|---|
| Powers of ten | 3×10^8 × 2×10^1 = 6×10^9 |
| Round to friendly numbers | 365 days ≈ 400 for quick work, then adjust |
| Halve and double | 25 × 48 = 50 × 24 = 1,200 |
| Per-second from per-day | Daily count ÷ 10^5 ≈ average per second; multiply by 2 to 3 for peak |

## Worked mini-example: Peak queries per second for a large email service

1. **Clarify.** Requests to the backend from all clients, at the daily peak.
2. **Equation.** Daily active users × actions per user per day ÷ seconds per day × peak factor.
3. **Numbers.** 1 billion DAU. Each user's clients make about 50 requests a day (refreshes, opens, sends, sync). 5×10^10 requests per day ÷ 10^5 seconds ≈ 5×10^5 per second average. Peak factor 2 → about 1 million QPS.
4. **Check.** Background sync is the biggest unknown. If clients poll more often, it could be several times higher.
5. **So what.** Sync design (push vs. poll) matters more for load than user actions.

## Estimation inside a bigger case

Often the estimate is a step inside a strategy or design question ("Is this market big enough to enter?"). Keep it to 5 minutes, round hard, and get back to the decision.

## Common mistakes

- Multiplying before stating the structure.
- Silent assumptions the interviewer cannot follow.
- Four-digit precision on made-up inputs.
- No sanity check.
- Never saying what the number means.

---

## Watch

- [Estimation, step by step](https://www.loom.com/share/c7c724c78b45482093eab6fe38fb8c52)

## Practice

- [Estimation Mock · Revenue and Pricing](https://app.toughtongueai.com/run/estimation-mock-revenue-and-pricing-6ae70752622e61dd05f19728/) · [Sensitivity and Ranges](https://app.toughtongueai.com/run/estimation-mock-sensitivity-and-ranges-6ae707c2e530882fff00cf7c/)
- Case mocks: [Gmail QPS](https://app.toughtongueai.com/run/pm-interview-gmail-qps-estimation-686f4f4a14de8e984c5c79c9/) · [Google Photos Storage](https://app.toughtongueai.com/run/pm-interview-estimation-google-photos-storage-677e54ed261d3f3e3803b95e/)
- More questions: [question-bank/estimation.md](../question-bank/estimation.md)

# A/B Tests: Design, Size, Read, Decide

**TL;DR.** An A/B test question is a decision question. Design a clean test, size it honestly, read the result with skepticism, and finish with a ship, iterate or kill call.

---

## Design

### Hypothesis

Write it as: "If we [change], then [user behavior] will [move], because [reason]."

> "If we show estimated delivery time on the product page, more visitors will buy, because uncertainty about arrival is a reason people leave."

### Unit of randomization

| Unit | Use when | Watch out for |
|---|---|---|
| User | Most product changes | Users on several devices need a stable ID |
| Session or page view | Pure ranking or layout tweaks with no memory | Same user sees both versions |
| Cluster (friend group, team, company) | Social or collaborative features | Fewer units, so you need more time |
| Market or city | Marketplace pricing, supply changes | Very few units; use matched markets or switchback tests |

### Metrics

- **Primary:** one metric the decision hangs on. Close to the goal.
- **Secondary:** help explain why the primary moved.
- **Guardrails:** must not get worse (revenue, latency, complaints, other products).

Decide all of these **before** the test starts.

## Size

What drives sample size:

| Input | Effect |
|---|---|
| Smaller effect you want to detect | Needs far more users (roughly 4× users for half the effect) |
| Lower baseline rate | Needs more users |
| Higher noise in the metric | Needs more users |
| Stricter significance or higher power | Needs more users |

A rough rule of thumb for each arm, at 5 percent significance and 80 percent power:

```
n ≈ 16 × variance / (minimum detectable effect)²
```

For a conversion rate p, variance ≈ p × (1 − p).

Duration:
- Run at least one full week, ideally two, so weekday and weekend behavior both show up.
- Fix the duration in advance. Peeking and stopping the moment it turns significant inflates false positives.

## Read

Before looking at the main result, check the test is healthy:

1. **Sample ratio mismatch.** If you planned 50/50 and got 51.5/48.5 with large numbers, something is broken (assignment bug, logging loss, a crash in one arm). Do not trust the result until it is explained.
2. **Novelty or learning effects.** Plot the effect by day. A big early lift that fades suggests novelty. A slow rise suggests learning.
3. **Segments.** New vs. returning users, platforms, countries. A positive average can hide a negative segment.
4. **Network effects.** If treatment users affect control users, the measured effect is biased.
5. **Multiple comparisons.** Testing many metrics or variants means some will look significant by chance.

Then ask two questions:
- **Statistically significant?** Is the effect unlikely to be noise?
- **Practically significant?** Is it big enough to be worth the cost, complexity and risk?

## Decide

| Result | Typical call |
|---|---|
| Primary up, guardrails flat | Ship |
| Primary up, a guardrail down | Quantify the tradeoff. Iterate or ship with mitigation. |
| Primary flat, secondary up | Probably do not ship; learn why |
| Mixed by segment | Ship to the segment that wins, or iterate |
| Unhealthy test | Fix and rerun. Do not decide on bad data. |

Always say what you would do next and what risk remains.

---

## When not to A/B test

- Too little traffic to detect a meaningful effect in reasonable time.
- Ethical or legal reasons (pricing discrimination, safety).
- Big strategic bets where the short-term metric does not capture the long-term goal.
- Fixes for clear bugs.

Alternatives: staged rollouts with a holdout, before/after with a control market, user research, or a long-term holdout group.

## Common mistakes

- No hypothesis; "let's see what happens".
- Choosing the primary metric after seeing results.
- Ignoring sample ratio mismatch.
- Shipping on a significant but tiny lift that costs more to maintain than it earns.
- Forgetting network effects in social or marketplace products.

---

## Watch

- [A/B tests: design, size, read, decide](https://www.loom.com/share/634a0ac7556f4a2d86f328132fc19222)

## Practice

- [PM Coach · A/B Tests](https://app.toughtongueai.com/run/pm-coach-a-b-tests-6ae78b99e530882fff00f1a7/) then [PM Mock · A/B Tests](https://app.toughtongueai.com/run/pm-mock-a-b-tests-6ae7861d622e61dd05f1b26d/)
- Case mocks: [Facebook Reactions Rollout](https://app.toughtongueai.com/run/a-b-testing-facebook-reactions-rollout-68f392383b522cd4b7a098ef/) · [Google Homepage](https://app.toughtongueai.com/run/a-b-testing-google-homepage-677e50fa261d3f3e3803b94c/)
- More questions: [question-bank/ab-testing.md](../question-bank/ab-testing.md)

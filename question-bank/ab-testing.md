# A/B Tests and Experiments

## What this round tests

- Can you turn a product idea into a **testable hypothesis**?
- Do you pick the right unit of randomization, the right metrics, and a sensible duration?
- Can you read a messy result (mixed metrics, novelty, network effects) and still make a call?
- Do you know when **not** to run an A/B test?

## Answer framework: Design, Size, Read, Decide

| Step | What to cover |
|---|---|
| **Design** | Hypothesis. Unit (user, session, cluster, market). Control and treatment. Primary metric, secondary metrics, guardrails. |
| **Size** | Minimum effect worth detecting. Baseline rate. Traffic. Rough sample size and duration (at least one or two full weekly cycles). |
| **Read** | Is it statistically significant? Is it practically meaningful? Check sample ratio mismatch, novelty, segments, guardrails. |
| **Decide** | Ship, iterate, or kill. Say what you would do next and what risk remains. |

Guide: [reading/ab-testing.md](../reading/ab-testing.md)

---

## Questions

### Warm-up

1. What is the difference between statistical significance and practical significance?
2. Why randomize by user instead of by page view?
3. What is a guardrail metric? Give two for a checkout test.
4. Your test shows a 0.5 percent lift with p = 0.04. Do you ship?
5. What is a novelty effect? How do you spot it?

### Core

6. Design a test for a new ranking model on a search engine homepage.
7. An ads team wants to show one more ad per feed session. Design and evaluate the test.
8. A social network wants to replace "Like" with a set of reactions. How do you test it, given that one user's reaction is seen by friends?
9. Treatment increased click-through rate but decreased purchases. What do you do?
10. You planned a 50/50 split, but with millions of users you see 51.4 percent in control and 48.6 percent in treatment. What could be wrong?
11. The test is positive overall but negative for new users. Ship or not?
12. How long should you run a test, and why not stop the moment it turns significant?
13. You cannot A/B test a pricing change on a marketplace. What do you do instead?
14. Design a test for a new onboarding flow when only 2,000 people sign up per week.
15. A test shows a big lift in week 1 that fades by week 3. How do you report it?

### Stretch

16. How would you test a change to a two-sided marketplace where buyers and sellers affect each other?
17. You ran 20 variants and one is significant at p < 0.05. How much do you trust it?
18. Leadership wants to launch a redesign without a test "because it is obviously better". How do you respond?
19. How do you measure the long-term effect of a change that hurts short-term engagement but should help retention?

---

## Worked example 1: Replace "Like" with reactions on a social network

**Hypothesis.** Giving people more ways to respond increases the share of viewers who respond at all, without lowering comments.

**Unit.** Users interact with friends, so a user-level split leaks: a treatment user's "love" is seen by a control user. Options: cluster randomization (split by friend clusters or by country) or accept leakage and treat the result as a lower bound. Pick **cluster by tightly connected groups** if possible, otherwise **country-level** test with matched markets.

**Metrics.**
- Primary: share of feed viewers who leave any response per day.
- Secondary: total responses, comments per post, posts per poster (do creators feel more rewarded?).
- Guardrails: time spent, hide/report rate, comment volume.

**Size.** Baseline response rate and minimum lift of interest (say 1 percent relative) decide sample size. Cluster tests need more data because users inside a cluster behave alike. Run at least two weeks to get past novelty.

**Read.** If responses rise but comments fall, check whether reactions replace low-effort comments ("lol") or real conversation. Look at comment length.

**Decide.** Ship if responses rise, comments hold, and posters post more. If comments drop meaningfully, iterate on placement before shipping.

## Worked example 2: CTR up, purchases down

**First checks.** Is the test healthy (sample ratio, logging)? Are purchases measured over the same window?

**Likely story.** Treatment makes items more clickable (bigger images, curiosity titles) but less informative, so people click, find a mismatch, and leave. Or it pulls clicks toward cheaper or lower-converting items.

**Dig.** Purchase rate per click, revenue per visitor, returns, time from click to bounce, category mix.

**Decide.** Purchases and revenue per visitor are closer to the goal than CTR. Do not ship. Iterate on the change that raised CTR while keeping the information people need to buy.

---

## Practice this live

- [PM Mock · A/B Tests](https://app.toughtongueai.com/run/pm-mock-a-b-tests-6ae7861d622e61dd05f1b26d/) · [PM Coach · A/B Tests](https://app.toughtongueai.com/run/pm-coach-a-b-tests-6ae78b99e530882fff00f1a7/)
- [A/B Testing: Facebook Reactions Rollout](https://app.toughtongueai.com/run/a-b-testing-facebook-reactions-rollout-68f392383b522cd4b7a098ef/) · [A/B Testing: Google Homepage](https://app.toughtongueai.com/run/a-b-testing-google-homepage-677e50fa261d3f3e3803b94c/) · [A/B Test: Facebook Ads Revenue](https://app.toughtongueai.com/run/pm-interview-a-b-test-facebook-ads-revenue-679a1d29ea5045dfea91233f/)
- Decision rounds that lean on test reading: [Facebook Watch Redesign Decision](https://app.toughtongueai.com/run/pm-interview-facebook-watch-redesign-decision-677e5428261d3f3e3803b958/) · [Spotify AI Playlist Feature Decision](https://app.toughtongueai.com/run/pm-interview-spotify-ai-playlist-feature-decision-685bb52ffeddee7fe2e6069f/)
- Read a full walkthrough: [Facebook Reactions A/B test](https://www.toughtongueai.com/blog/facebook-reactions-ab-testing-pm-interview)

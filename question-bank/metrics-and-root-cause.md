# Metrics and Root Cause

Two question types that usually appear together in the analytical or execution round: "How would you measure X?" and "Metric Y moved. Why?"

## What this round tests

- Do you start from the **goal** of the product, not from a list of metrics?
- Can you pick **one** north star metric and defend it?
- Do you name the inputs that drive it and the guardrails that stop you from gaming it?
- When a number moves, do you diagnose in a calm, ordered way instead of guessing?

## Framework A: measuring a product (G-N-I-G)

| Step | Question to answer |
|---|---|
| **Goal** | What is this product for? What does the company want from it? |
| **North star** | The one number that best tracks value delivered to users and the business. |
| **Inputs** | 3 to 4 levers that drive the north star (acquisition, activation, engagement depth, retention). |
| **Guardrails** | What must not get worse (quality, trust, cost, other products). |

Then answer the follow-up: "If you could track only one, which?" and "How could this metric mislead you?"

## Framework B: root cause (5 first moves)

1. **Pin it down.** Which metric exactly, how big, since when, sudden or gradual, which definition?
2. **Is the data real?** Logging change, dashboard bug, pipeline delay, definition change.
3. **Us or the world?** Internal: launches, experiments, outages, pricing. External: seasonality, holidays, competitor, news, OS or app store change.
4. **Slice it.** Platform, app version, country, new vs. existing users, traffic source, funnel step.
5. **Hypothesize, test, fix.** Rank hypotheses by likelihood and impact. Say what data confirms each. End with an action.

Guides: [reading/metrics.md](../reading/metrics.md) · [reading/root-cause.md](../reading/root-cause.md)

---

## Questions: metrics

### Warm-up

1. What is the north star metric for a ride-sharing app?
2. How would you measure the success of a "save for later" button in an online store?
3. Pick one metric for a podcast app's home screen. Defend it.
4. What is a guardrail metric? Give one for a notification feature.

### Core

5. How would you measure the success of short-form video inside a photo-sharing app?
6. How would you measure the launch of a general-purpose AI chat assistant in its first 90 days?
7. How would you measure Stories on a social app? What is your single most important metric?
8. A video platform gives creators an analytics dashboard. How do you know it is working?
9. A team chat company launches shared channels between companies. How do you measure it?
10. How would you measure the health of a calendar product?
11. How would you measure Polls inside a messaging app?
12. How would you measure an events feature on a social network?

### Stretch

13. Time spent went up 8 percent but daily active users fell 2 percent. Good or bad?
14. Your north star is up, but customer support tickets doubled. What do you tell leadership?
15. Two teams own metrics that trade off against each other. How do you set goals?

## Questions: root cause

### Warm-up

16. Daily active users dropped 5 percent yesterday. What are your first three questions?
17. Sign-ups are flat, but app installs are up 20 percent. Where do you look?

### Core

18. Traffic to a large discussion site dropped 10 percent week over week. Walk me through it.
19. Merchant payments on a mobile wallet dropped sharply in one country. Why?
20. Story posts on a social app are down 15 percent. Diagnose it.
21. Ride cancellations went up 12 percent last month. What happened?
22. Estimated pickup times for a ride-sharing app increased in one city. Investigate.
23. Weekly votes on Polls fell 12 percent. Why?
24. Users of a calendar app are creating fewer events. Diagnose it.

### Stretch

25. Revenue is up, but the number of paying customers is down. Explain how and whether to worry.
26. A metric dropped right after a launch, but the A/B test for that launch was positive. Reconcile.

---

## Worked example 1: Measure short-form video in a photo-sharing app

**Goal.** Win time spent on short video and give creators a reason to stay, without hurting the core photo and friend experience.

**North star.** Daily minutes of short video watched per daily active user, counted only for views over 3 seconds.

**Inputs.**
- Share of DAU who watch at least one video (reach).
- Videos per viewer per day (depth).
- Share of viewers who come back next day (retention).
- Creators posting at least one video per week (supply).

**Guardrails.** Time spent on friend content, messages sent, report and hide rate on videos.

**How it can mislead.** Autoplay inflates minutes. Counter with a completion-rate check and "watched over 3 seconds" rule.

## Worked example 2: Traffic to a discussion site fell 10 percent week over week

**Pin it down.** All traffic or logged-in only? Page views or unique visitors? Sudden on one day or gradual?
Assume: unique visitors, sudden on Tuesday, all regions.

**Data real?** Check for a tracking or consent-banner change, a pipeline delay, a bot-filter update.

**Us or the world?** Internal: a release on Monday night, a ranking change, an outage. External: a search engine ranking update (much of this traffic comes from search), a holiday, a competitor event.

**Slice.** Traffic source first. If search referral fell and direct did not, the cause is likely external search ranking or a site change that hurt indexing (for example a robots or URL change). Then slice by page type and country.

**Act.** If our release broke indexing, roll back and request re-crawl. If it is a ranking update, check which page types lost and improve those. Add an alert on referral mix.

---

## Practice this live

- Metrics: [PM Mock · Metrics](https://app.toughtongueai.com/run/pm-mock-metrics-6ae785f4e530882fff00f189/) · [PM Coach · Metrics](https://app.toughtongueai.com/run/pm-coach-metrics-6ae78a1d622e61dd05f1b27c/) · [Instagram Reels](https://app.toughtongueai.com/run/pm-interview-metrics-instagram-reels-689857d2de3c1e02b0a3cc2a/) · [ChatGPT Launch](https://app.toughtongueai.com/run/pm-interview-metrics-chatgpt-launch-6864e0f926c4cf8c844282a5/) · [Instagram Stories](https://app.toughtongueai.com/run/pm-interview-metrics-instagram-stories-677e516b261d3f3e3803b950/) · [YouTube Analytics](https://app.toughtongueai.com/run/pm-interview-metrics-youtube-analytics-679a1c9aea5045dfea91233d/) · [Slack Connect Launch](https://app.toughtongueai.com/run/pm-interview-metrics-slack-connect-launch-6b09e35c634307937ace8561/)
- Root cause: [PM Mock · Root Cause](https://app.toughtongueai.com/run/pm-mock-root-cause-6ae785cf15fb46c3b6c09287/) · [PM Coach · Root Cause](https://app.toughtongueai.com/run/pm-coach-root-cause-6ae7893015fb46c3b6c0928f/) · [Reddit Traffic Drop](https://app.toughtongueai.com/run/pm-interview-root-cause-analysis-reddit-traffic-drop-677e5207261d3f3e3803b952/) · [Google Pay Merchant Payment Drop](https://app.toughtongueai.com/run/pm-interview-rca-google-pay-merchant-payment-drop-6867754c76343394537f52d2/) · [Instagram Stories Drop](https://app.toughtongueai.com/run/pm-interview-rca-instagram-stories-drop-677e8317de365dba3af0055c/) · [Lyft Cancellations](https://app.toughtongueai.com/run/pm-interview-root-cause-analysis-lyft-cancellations-685b090cfeddee7fe2e60489/) · [Lyft ETA Increase](https://app.toughtongueai.com/run/pm-interview-rca-lyft-eta-increase-685fa6aee7753baafb867ca0/)
- Both in one room: [PM Mock · Google Room](https://app.toughtongueai.com/run/pm-mock-google-room-6ae78557e530882fff00f175/) (Calendar) · [PM Mock · Meta Room](https://app.toughtongueai.com/run/pm-mock-meta-room-6ae7857de530882fff00f17c/) (Events)
- Daily drills: [Metric Pick](https://app.toughtongueai.com/run/pm-drill-metric-pick-6ae786e2e530882fff00f18d/) · [Root-Cause First Moves](https://app.toughtongueai.com/run/pm-drill-root-cause-first-moves-6ae7874415fb46c3b6c0928a/)
- Read a full walkthrough: [Instagram Reels metrics](https://www.toughtongueai.com/blog/facebook-pm-interview-instagram-reels-metrics) · [ChatGPT launch metrics](https://www.toughtongueai.com/blog/openai-pm-interview-chatgpt-launch-metrics) · [Reddit root cause](https://www.toughtongueai.com/blog/product-execution-pm-interview-reddit-root-cause-analysis)

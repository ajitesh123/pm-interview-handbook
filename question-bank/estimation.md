# Estimation

## What this round tests

- Can you build a clear equation **before** touching numbers?
- Do you state assumptions out loud and keep the math simple?
- Do you sanity check the result against something you know?
- Can you say what the number means for a product decision?

## Answer framework: Clarify, Equation, Numbers, Check, So what

| Step | What to say |
|---|---|
| **Clarify** | What exactly are we counting? Which market, which year, revenue or units, daily or yearly? |
| **Equation** | Write the structure first: top-down (population × share × frequency × price) or bottom-up (units × capacity × utilization). |
| **Numbers** | Round, defensible assumptions. Say each one before you use it. Segment where it matters (e.g. heavy vs. light users). |
| **Check** | Compare to a known anchor or do a second route. Name the assumption that moves the answer most. |
| **So what** | One sentence on what this tells the business. |

Tip: write numbers in powers of ten and round to one significant figure while you multiply. Precision is not the point. Clarity is.

Guide: [reading/estimation.md](../reading/estimation.md)

Warm up: [a new guesstimate every day](https://www.pminterviewai.com/guesstimates), with the working shown after you guess

---

## Questions

### Warm-up

1. How many coffee cups are sold in your city each day?
2. How many smartphones are sold in the US each year?
3. How many hours of video are watched on a major streaming service per day?
4. How many people are flying over the US right now?
5. How much shampoo does a country consume in a year?

### Core

6. How much storage does a photo backup service need for all its users?
7. How many queries per second does a large email service handle at peak?
8. How much revenue does an app store make in a year?
9. Estimate the annual revenue of a home-sharing marketplace.
10. Estimate the global revenue of a fast-food chain.
11. Estimate annual revenue from a contextual ad network for website publishers.
12. How many self-driving cars could be on US roads in ten years?
13. How many new phones from one premium brand are sold in the US each year?
14. How many support tickets per month would a 10-million-user SaaS product get?
15. How many delivery drivers does a food delivery app need in a large city at dinner peak?

### Stretch

16. A billboard company wants to put digital ads on screens in cities. Estimate the revenue potential.
17. Estimate the market size for an AI note-taker for doctors in the US.
18. What would it cost per month to serve an AI assistant to 1 million daily users? Which assumption matters most?
19. Size the opportunity, then tell me whether we should enter it.

---

## Worked example 1: Storage needed for a photo backup service

**Clarify.** Total stored bytes for all users today, photos and videos, after compression.

**Equation.** Users × photos per user stored × average size + videos the same way.

**Numbers (round, stated).**
- Users actively backing up: 1 billion (10^9).
- Photos per user stored: about 3,000 over the years (heavy users far more, many far fewer).
- Average photo size after compression: about 2 MB.
- Photos: 10^9 × 3×10^3 × 2×10^6 bytes = 6×10^18 bytes = about 6 exabytes.
- Videos: say 100 per user at 50 MB = 5×10^9 bytes per user → 5×10^18 = about 5 exabytes.
- Total: about 11 exabytes, before replication.

**Check.** Replication for durability (say 3 copies) puts raw disk at about 30 exabytes. The biggest lever is the video assumption. If people keep half as many videos, the total moves by about a quarter.

**So what.** Video dominates growth, so cost controls (compression options, storage tiers) should target video first.

## Worked example 2: App store annual revenue

**Clarify.** Gross consumer spend through the store in one year, worldwide, including in-app purchases and subscriptions.

**Equation.** Active devices × share that pays in a year × average annual spend per payer.

**Numbers.** 3 billion active devices. 10 percent pay anything in a year = 300 million payers. Spend is skewed: say 80 percent spend about $20, 20 percent spend about $200. Average = 0.8×20 + 0.2×200 = $56. Gross = 300M × $56 ≈ $17 billion.

**Check.** Second route: games are most of the spend. Count top-grossing games and subscriptions if time permits. Name the payer share as the swing assumption.

**So what.** A small rise in payer share moves revenue more than raising prices.

---

## Practice this live

- [Estimation Mock · Revenue and Pricing](https://app.toughtongueai.com/run/estimation-mock-revenue-and-pricing-6ae70752622e61dd05f19728/) · [Market Sizing](https://app.toughtongueai.com/run/estimation-mock-market-sizing-6ae70790622e61dd05f197d3/) · [Sensitivity and Ranges](https://app.toughtongueai.com/run/estimation-mock-sensitivity-and-ranges-6ae707c2e530882fff00cf7c/) · [Sizing Inside a Case](https://app.toughtongueai.com/run/estimation-mock-sizing-inside-a-case-6ae707ade530882fff00cf78/)
- [Google Photos Storage](https://app.toughtongueai.com/run/pm-interview-estimation-google-photos-storage-677e54ed261d3f3e3803b95e/) · [Gmail QPS](https://app.toughtongueai.com/run/pm-interview-gmail-qps-estimation-686f4f4a14de8e984c5c79c9/) · [Google Play Store Revenue](https://app.toughtongueai.com/run/pm-interview-estimate-google-play-store-revenue-6854410f4a476c7f974542cb/) · [Airbnb Revenue](https://app.toughtongueai.com/run/pm-interview-estimate-airbnb-revenue-678fcab5a6b7e9533e32edf7/) · [McDonald's Global Revenue](https://app.toughtongueai.com/run/pm-interview-estimate-mcdonald-s-global-revenue-686eb12ba0180d702b6e737d/) · [Google AdSense Revenue](https://app.toughtongueai.com/run/pm-interview-estimate-google-adsense-revenue-6868cc052d785d3a6dde9513/) · [Self-driving Cars in US](https://app.toughtongueai.com/run/pm-interview-estimate-self-driving-cars-in-us-677e5c5a261d3f3e3803b966/) · [iPhone Sales in the US](https://app.toughtongueai.com/run/pm-interview-iphone-sales-in-the-us-686ecf4fa0180d702b6e745a/) · [Shampoo Consumption](https://app.toughtongueai.com/run/pm-interview-estimate-shampoo-consumption-68542b584a476c7f974542a4/) · [Google Billboard Monetization](https://app.toughtongueai.com/run/pm-interview-google-billboard-monetization-686eb7f7a0180d702b6e73c5/)
- Read a full walkthrough: [Google Photos storage estimation](https://www.toughtongueai.com/blog/estimation-pm-interview-google-photos-storage)

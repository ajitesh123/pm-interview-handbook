# Product Design and Product Sense

## What this round tests

- Can you pick **one user** and **one real pain** and defend the choice?
- Can you generate solutions that are genuinely different, then cut to one?
- Do you scope an MVP and know how you would measure it?
- Are you creative without losing touch with what can be built?

## Answer framework: GUPS-MM

| Step | Say it out loud | Time |
|---|---|---|
| **G**oal | Why does the company care? Engagement, revenue, a new market, a mission? Pick one. | 2 min |
| **U**sers | List 3 or 4 segments. Pick one with a reason (size, pain intensity, fit with the goal). | 5 min |
| **P**ains | Walk their journey. List 3 or 4 pains. Pick the sharpest one. | 5 min |
| **S**olutions | Three ideas that differ in kind, not degree: one safe, one bold, one in between. | 8 min |
| **M**VP | Choose one. Say what is in v1 and what is not. | 5 min |
| **M**etric | One success metric, one guardrail. | 3 min |

Close with a 30-second summary: user, pain, solution, metric, biggest risk.

Guide: [reading/product-design.md](../reading/product-design.md)

---

## Questions

### Warm-up

1. What is your favorite product, and how would you improve it?
2. Name a product you think is poorly designed. What would you change first?
3. Pick an app you use daily. Who is it not built for, and what would you build for them?
4. Improve the experience of waiting at a doctor's office.
5. Design a better alarm clock.
6. Improve the checkout experience of a grocery delivery app.

### Core

7. Design a product to help groups plan a trip together.
8. Design a product for borrowing and lending everyday items between neighbors.
9. Improve restaurant search on a maps product.
10. Design an app to help people keep a daily meditation habit.
11. Design a product for parents to get their kids safely to after-school activities.
12. Design a feature that helps people remember and celebrate friends' birthdays in a meaningful way.
13. Improve the signup flow of a professional networking site.
14. Design a fitness product for people who hate going to the gym.
15. Design a spreadsheet app built for a tablet, not ported from a desktop.
16. Critique the "endorsements" feature on a professional networking profile. Keep, kill or redesign?
17. Design an audio product for a large social network.
18. Design a movie experience inside a social network.

### Stretch

19. Design a product for people to enjoy art.
20. You are a PM at a mapping company. Design parking features.
21. Design an API that lets developers send smells over the internet. Who uses it first?
22. Design a platform for operating robots remotely using a brain-computer interface.
23. Design a smart shoe. What is it for?
24. Improve the guest experience at a large amusement park.
25. Design a 10X better version of a presentation tool.
26. A social network wants a killer feature to revive a dying product. What do you build?

---

## Worked example 1: Design a product for groups planning a trip together

**Goal.** For a social company, strengthen real-world connection between friends, measured by trips that actually happen.

**Users.** Organizers (the one friend who does the work), passive joiners, budget-sensitive students, families with kids. Pick **the organizer** of a 4 to 8 person friend trip. They carry most of the pain and drive adoption for everyone else.

**Pains (organizer).**
- Getting everyone to commit to dates.
- Collecting money and tracking who paid.
- Endless group chat with decisions lost in scroll.
- Balancing budgets nobody will say out loud.

Pick **decisions lost in the group chat**. It blocks every later step, and it is where trips die.

**Solutions.**
- Safe: a pinned "decision card" inside an existing group chat (dates, place, budget) with one-tap votes.
- Bold: an assistant in the chat that summarizes open questions and nudges the people who have not answered.
- Middle: a shared trip page that turns chat messages into a checklist with owners.

**Pick.** The decision card. It ships inside a surface people already use, needs no new app, and tests the core bet: faster decisions mean more trips.

**MVP.** Dates poll, destination poll, private budget range (shown only as an aggregate), deadline. No booking, no payments in v1.

**Metric.** Share of trip groups that lock dates within 7 days of creating a card. Guardrail: mute or leave rate in groups that use cards.

**Risk.** Organizers may still do it all by hand. Mitigation: test with groups that already mention "trip" in chat names.

## Worked example 2: Improve restaurant search on a maps product

**Clarify.** Mobile, logged-in users, any city. Goal: more searches that end in a visit.

**Users.** Tourists, locals looking for something new, groups deciding together, people with dietary needs. Pick **groups deciding together**: high intent, painful today, and visits are easy to observe.

**Pain.** Each person searches alone, then pastes links into chat, then nobody decides.

**Solutions.** (1) Shared shortlist with votes. (2) "Works for all of us" filter that combines diets, budget and distance for everyone. (3) Live "where are we going" pin that updates for the group.

**Pick.** Shared shortlist. Low build cost, reuses saved lists, and directly attacks indecision.

**Metric.** Share of shared shortlists that end in a navigation or reservation within 3 hours. Guardrail: solo search satisfaction.

---

## Practice this live

- Core: [PM Mock · Design for Group Travel](https://app.toughtongueai.com/run/pm-mock-design-for-group-travel-6ae784f8e530882fff00f165/) · [Design for Borrowing and Lending](https://app.toughtongueai.com/run/pm-mock-design-for-borrowing-and-lending-6ae7851b622e61dd05f1b247/) · [PM Coach · Design: Users and Pain](https://app.toughtongueai.com/run/pm-coach-design-users-and-pain-6ae789e8e530882fff00f1a2/) · [PM Coach · Design: Solutions and MVP](https://app.toughtongueai.com/run/pm-coach-design-solutions-and-mvp-6ae78b05622e61dd05f1b27e/)
- Favorite / poorly designed: [PM Mock · Favorite Product](https://app.toughtongueai.com/run/pm-mock-favorite-product-6ae784d015fb46c3b6c0926a/) · [Poorly Designed Product](https://app.toughtongueai.com/run/pm-interview-poorly-designed-product-677e5dbd261d3f3e3803b969/) · [Frequently Used Product & Redesign](https://app.toughtongueai.com/run/pm-interview-frequently-used-product-redesign-686a2c80382d0adca55b794e/)
- Improve X: [Improve Restaurant Search](https://app.toughtongueai.com/run/google-pm-interview-improve-restaurant-search-686f740914de8e984c5c7b0b/) · [Improve Google Maps](https://app.toughtongueai.com/run/google-pm-interview-improve-google-maps-686b5573382d0adca55b7e98/) · [Improve Chrome](https://app.toughtongueai.com/run/google-pm-interview-improve-chrome-browser-686b712b382d0adca55b7f3c/) · [Improve Image Search](https://app.toughtongueai.com/run/google-pm-interview-improve-image-search-686a72c9382d0adca55b7b65/) · [Improve PowerPoint](https://app.toughtongueai.com/run/pm-interview-improve-powerpoint-686a5d2b382d0adca55b7aee/) · [Improve LinkedIn Signup](https://app.toughtongueai.com/run/linkedin-pm-interview-improve-signup-process-686a6bec382d0adca55b7b27/) · [Improve LinkedIn Mobile](https://app.toughtongueai.com/run/pm-interview-improve-linkedin-mobile-app-686bd481382d0adca55b814a/) · [Redesign Location Sharing](https://app.toughtongueai.com/run/google-pm-interview-redesign-location-sharing-app-686b83df382d0adca55b7f9e/)
- Design X: [Meditation App](https://app.toughtongueai.com/run/pm-interview-product-design-meditation-app-6853a601a81ccae4c9455c78/) · [Birthday App](https://app.toughtongueai.com/run/pm-interview-product-design-birthday-app-6892f50e2be0da0a4fc7017d/) · [Uber for Kids](https://app.toughtongueai.com/run/pm-interview-product-design-uber-for-kids-6868e0de382d0adca55b7381/) · [Fitness App](https://app.toughtongueai.com/run/pm-interview-product-design-fitness-app-6853b4cba81ccae4c9455cc5/) · [iPad App for Google Spreadsheet](https://app.toughtongueai.com/run/pm-interview-ipad-app-for-google-spreadsheet-686ba76f382d0adca55b8014/) · [Meta Audio Product](https://app.toughtongueai.com/run/meta-pm-interview-design-an-audio-product-68662b5542efb90153c41146/) · [Facebook Movies Experience](https://app.toughtongueai.com/run/pm-interview-facebook-movies-experience-design-6866ee26b86bcbbc107e539d/) · [Movies for Facebook](https://app.toughtongueai.com/run/product-design-movies-for-facebook-67e77d5f6201a56a270bd7e2/)
- Critiques: [Instagram Stories Critique](https://app.toughtongueai.com/run/pm-interview-product-design-critique-instagram-stories-686994cd382d0adca55b7729/) · [LinkedIn Endorsements Critique](https://app.toughtongueai.com/run/pm-interview-product-design-critique-linkedin-endorsements-68699c99382d0adca55b7737/)
- Stretch: [Smell Teleportation API](https://app.toughtongueai.com/run/google-pm-interview-smell-teleportation-api-677bc2e790dbdb50b8d26185/) · [Neural Remote Robotics](https://app.toughtongueai.com/run/pm-interview-neural-remote-robotics-platform-685fb7b4e7753baafb867d0e/) · [Brain-Computer Interface Platform](https://app.toughtongueai.com/run/neuralink-pm-interview-brain-computer-interface-platform-685fb6abe7753baafb867d01/) · [Urban Tree Monitoring API](https://app.toughtongueai.com/run/google-pm-interview-urban-tree-monitoring-api-6856532ffe7f5749a66cfafd/) · [Smart Shoe](https://app.toughtongueai.com/run/pm-interview-design-a-smart-shoe-67e780636201a56a270bd7f4/) · [Six Flags](https://app.toughtongueai.com/run/pm-interview-six-flags-amusement-park-67e7829d6201a56a270bd7f8/) · [Killer Feature for Google+](https://app.toughtongueai.com/run/google-pm-interview-killer-feature-for-google-686b600d382d0adca55b7ec5/) · [10X Ideas](https://app.toughtongueai.com/run/pm-mock-10x-ideas-6ae784ece530882fff00f164/) · [Netflix for Kids](https://app.toughtongueai.com/run/pm-interview-netflix-for-kids-startup-edition-6866f926b86bcbbc107e53cb/) · [Product Design Challenge](https://app.toughtongueai.com/run/pm-interview-product-design-challenge-677e7d04261d3f3e3803b97e/)
- Daily drill: [PM Drill · 10X Idea](https://app.toughtongueai.com/run/pm-drill-10x-idea-6ae7871415fb46c3b6c09289/)

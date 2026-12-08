# Technical Questions for PMs

## What this round tests

You are not expected to write code. You are expected to:

- Explain how a system works in plain words, at the right depth for the listener.
- Know where a request spends its time and money (network, database, compute).
- Ask engineers the questions that surface risk early.
- Make tradeoff calls: speed vs. cost, consistency vs. availability, build vs. buy.

## Answer framework: Explain, Trace, Ask, Trade

| Step | What to do |
|---|---|
| **Explain** | One-sentence version first, then one level deeper. Use an analogy if it helps. |
| **Trace** | Follow one request end to end: client, network, server, database, back. Point to where it could be slow or fail. |
| **Ask** | Scale (users, requests per second), latency needs, data freshness, privacy, failure cost. |
| **Trade** | Name two options and the cost of each. Pick one for this product and say why. |

Useful mental numbers: a round trip across an ocean takes on the order of 100 milliseconds; reading from memory is far faster than from disk; a cache in front of a database trades freshness for speed.

---

## Questions

### Warm-up

1. What happens when you type a web address into a browser and press enter?
2. Explain an API to a non-technical stakeholder.
3. What is a cache and when would you not want one?
4. What is the difference between a SQL and a NoSQL database, in product terms?
5. What is latency, and why does it matter to users?

### Core

6. Design the push notification system for a grocery delivery app. What could go wrong?
7. A shared photo album is slow when 500 people view it at once. Why, and what would you ask engineering?
8. How would a large email service handle peak load? Estimate the queries per second.
9. Engineering says a feature will take six months. How do you respond?
10. How would you explain the tradeoff between consistency and availability using a product example?
11. How does a recommendation feed decide what to show? What data does it need?
12. You are PM for a public API. How do you think about rate limits, versioning and breaking changes?
13. Design an API that lets city governments monitor tree health from sensor data.
14. When would you build a feature in-house versus use a third-party service?

### Stretch

15. Walk me from one server to a system that serves millions of users. What changes at each step?
16. How would you reduce the cost of an AI feature that calls a large model on every request?
17. An outage took the product down for two hours. What do you do in the first hour, the first day, the first week?

---

## Worked example: Push notifications for a grocery delivery app

**Explain.** When something happens (order packed, driver nearby), a backend service decides who to notify and sends a message through the phone platform's push service, which delivers it to the device.

**Trace.** Order event → notification service → user preferences and rate limits → template → platform push gateway → device. Failure points: event lost, duplicate sends, gateway delays, user disabled notifications.

**Ask engineering.**
- Volume at peak (dinner time, holidays)?
- Must "driver nearby" arrive within seconds? Then it needs a real-time path, not a batch job.
- How do we avoid duplicates when retries happen?
- How do we measure delivery and opens?

**Trade.** Real-time for order status (users care about seconds), batched for promotions (cheaper, and can respect quiet hours). Add a per-user daily cap so marketing cannot drown out order updates.

**Metric.** Delivery success rate and time-to-device for order notifications. Guardrail: notification opt-out rate.

---

## Practice this live

- [PM Mock · Technical](https://app.toughtongueai.com/run/pm-mock-technical-6ae7840115fb46c3b6c09262/) · [PM Coach · Technical](https://app.toughtongueai.com/run/pm-coach-technical-6ae7875be530882fff00f199/) · [SD Coach · From One Server to Millions](https://app.toughtongueai.com/run/sd-coach-from-one-server-to-millions-6ae5eba359cfb2ce2aea46b3/)
- API and platform design: [Urban Tree Monitoring API](https://app.toughtongueai.com/run/google-pm-interview-urban-tree-monitoring-api-6856532ffe7f5749a66cfafd/) · [Smell Teleportation API](https://app.toughtongueai.com/run/google-pm-interview-smell-teleportation-api-677bc2e790dbdb50b8d26185/) · [Neural Remote Robotics Platform](https://app.toughtongueai.com/run/pm-interview-neural-remote-robotics-platform-685fb7b4e7753baafb867d0e/)
- Technical estimation: [Gmail QPS](https://app.toughtongueai.com/run/pm-interview-gmail-qps-estimation-686f4f4a14de8e984c5c79c9/) · [Google Photos Storage](https://app.toughtongueai.com/run/pm-interview-estimation-google-photos-storage-677e54ed261d3f3e3803b95e/)
- Want more depth? See the [System Design Interview Handbook](https://github.com/ajitesh123/system-design-interview-handbook).

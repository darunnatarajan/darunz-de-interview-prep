---
id: bh-0003
title: Tell me about a conflict with a stakeholder or teammate
topic: behavioral/conflict-resolution
level: [1-3y, 3-5y, 5-8y]
difficulty: medium
roles: [data-engineer, analytics-engineer, lakehouse-platform-engineer, etl-bi-developer, dataops-engineer]
rounds: [behavioral, managerial, hr]
platforms: []
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Tell me about a conflict with a stakeholder or teammate

## Question

"Tell me about a time you disagreed with a stakeholder or a teammate. How did you handle it?"

## 30-second answer

I pick a real, work-related disagreement where both sides had a fair point, and tell it with STAR. I show that I first understood the other person's goal, then used data or a small test instead of opinions, and found an option that met the real need. I end with the result and how the working relationship was afterwards. I never make the other person look bad, and I make sure the story does not end with "and then my manager decided for us" unless that was the right call.

## Full answer

**What they are checking**

- Do you stay calm and professional?
- Do you listen and understand the other side's goal?
- Do you use data and trade-offs, not ego?
- Can you disagree and still keep a good relationship?
- Do you know when to escalate, and do it respectfully?

**Good kinds of conflict stories for a data engineer**

- A business user wants a quick fix that would create long-term problems.
- A product manager wants a near real-time dashboard when daily data is enough.
- A teammate wants a different design (for example a new tool vs the existing one).
- A source team will not give advance notice of schema changes.
- A deadline that you believe is not realistic.

Avoid stories about personal dislike, salary, or anything where you were clearly rude.

**Sample answer 1: a stakeholder (fictional)**

> **Situation.** At a food delivery company, the marketing head asked for the campaign dashboard to refresh every 5 minutes instead of daily, two weeks before a festival campaign.
>
> **Task.** I owned the pipeline. A 5-minute refresh meant moving to streaming and an always-on cluster, which would roughly triple the monthly cost and needed more than two weeks to build safely.
>
> **Action.** I set up a 20-minute call to ask what decisions they wanted to make with fresher data. It turned out they only needed two numbers in near real time during the campaign: orders by city and coupon redemptions. Everything else was fine daily. I proposed a small hourly job just for those two numbers during the campaign week, and I showed the cost of both options in a short table. I also said clearly that if hourly was not enough after the first day, we would look at streaming for the next campaign.
>
> **Result.** They agreed. The hourly view went live in four days and cost a small fraction of the streaming option. After the campaign, the marketing head asked us to plan a proper streaming design for the next big sale, with enough time to build it. We worked well together after that, because they felt heard.

**Sample answer 2: a teammate (fictional)**

> **Situation.** In a team of four engineers at a logistics company, a senior teammate wanted to rewrite our daily loads in a new framework they liked. I felt it would delay a migration we had already promised.
>
> **Task.** We had to agree on a design before sprint planning.
>
> **Action.** Instead of arguing in the meeting, I suggested we each list the pros and cons against three things the team cared about: delivery date, maintenance effort and skills in the team. I also offered to time-box a two-day spike on their approach for one pipeline. The spike showed it was cleaner, but would add about three weeks across all pipelines.
>
> **Result.** We agreed to finish the migration with the current approach and use the new framework for new pipelines from the next quarter. My teammate led that work. We met the migration date, and the decision was based on numbers, so nobody felt they had lost.

**A simple way to structure the action part**

1. Understand: ask what the other person is trying to achieve.
2. Make it concrete: data, cost, time, risk.
3. Offer options, not a "no".
4. Agree, and say what happens if the choice does not work.
5. Follow up afterwards.

## Follow-ups they ask

- **"What if they still did not agree?"** Escalate together, not behind their back: "Let's take both options to our manager with the trade-offs."
- **"Have you ever been wrong in a disagreement?"** Yes is the right answer. Say what you learned.
- **"How do you say no to a senior stakeholder?"** Say "yes, and here is what it costs", or offer a smaller version that meets the core need.
- **"Tell me about a conflict with your manager."** Keep it about work, such as priorities, and show how you aligned.
- **"How do you handle a teammate who does not do their share?"** Talk to them first, privately and early, to understand why. Involve the manager only if it continues and affects delivery.

## Common mistakes

- Saying "I have never had a conflict". It sounds unrealistic or shows you avoid issues.
- Making the other person the villain.
- A story where you "won" and the relationship got worse.
- No result, or a result that is only "we moved on".
- Choosing a personal or emotional conflict instead of a work one.

## Related questions

- [The STAR method, with a production failure answer](bh-0002-star-method-production-failure.md)
- [The revenue on the dashboard does not match finance](../scenarios/sc-0008-dashboard-revenue-does-not-match-finance.md)
- [A source team added and renamed columns and your job broke](../scenarios/sc-0004-source-team-changed-columns-job-broke.md)

---

**Darunz** · Darun N · Chennai

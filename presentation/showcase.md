---
marp: true
theme: default
paginate: true
size: 16:9
title: Infrastructure Optimization Engine
author: Pongsupa Supapa
style: |
  section {
    font-family: "Segoe UI", "Helvetica Neue", Arial, sans-serif;
    font-size: 28px;
    color: #0b0b0b;
    background: #fcfcfb;
    padding: 56px 64px;
  }
  h1 { color: #0b0b0b; font-size: 48px; }
  h2 { color: #2a78d6; font-size: 36px; margin-bottom: 16px; }
  strong { color: #2a78d6; }
  table { font-size: 22px; }
  th { background: #e9f1fb; }
  .big { font-size: 64px; font-weight: 700; color: #2a78d6; line-height: 1.1; }
  .muted { color: #52514e; font-size: 22px; }
  .flow { font-size: 34px; font-weight: 600; }
  section.title { justify-content: center; }
  section.title h1 { font-size: 56px; }
---

<!-- _class: title -->
<!-- _paginate: false -->

# Infrastructure Optimization Engine

## Where should Cloudflare run a workload, and how big?

Pongsupa Supapa · Prescriptive AI Final Project

<span class="muted">github.com/MostlyWhat/Infrastructure-Optimization-Engine</span>

<!--
[0:00 - 0:05 | Business problem: intro]
Hi, I'm Pongsupa Supapa, and this is my Infrastructure Optimization Engine for Cloudflare.
-->

---

## The business problem

- Cloudflare sells compute close to users: **Workers AI** and **Containers**
- Every customer workload needs two decisions:
  1. **Where** to run it (which regions)
  2. **How much** capacity to give each region
- More regions = faster for users, but **higher cost**
- Cloudflare also has to protect **gross margin** and keep **European data in Europe**

<p class="flow">The core tradeoff: <strong>monthly cost</strong> vs. <strong>response time</strong></p>

<!--
[0:05 - 0:45 | Business problem]
Cloudflare is growing its compute business with products like Workers AI and Containers, and they compete on one thing: speed close to users.

For every workload, someone decides where to run it and how much capacity to give it. More regions mean faster responses, but every region costs money every month. Cloudflare reports gross margin every quarter, so it can't buy speed at any price.

So the core tradeoff is monthly cost versus response time. My system turns that gut-feel call into a decision leadership can defend, with an explanation.
-->

---

## The data behind it

| Source | What it gives |
|---|---|
| **Alibaba** microservice trace | Real CPU, memory and response time for 6 services |
| **RIPE Atlas** | Real network latency between 5 cities |
| **Cloudflare** container pricing | Real published prices and container sizes |

<p class="flow">5 regions × 4 container sizes → <strong>124 possible plans</strong></p>

<span class="muted">All costs and response times are modeled values, not measurements.</span>

<!--
[0:45 - 1:02 | Business problem: data]
It's built on real public data: Alibaba's production workload trace, RIPE Atlas latency between five cities, and Cloudflare's published prices. Five regions times four container sizes gives 124 possible plans. All costs and response times are modeled values.
-->

---

## Phase 1: Finding the efficient plans

**124** plans → **93** fit the workload → only **5** are Pareto optimal (**88** dominated)

![w:1150](../images/pareto_frontier_analysis.png)

<span class="muted">Every efficient plan uses the smallest container that fits (standard-2). Lower-left is better.</span>

<!--
[1:02 - 1:32 | Phase 1: Pareto frontier]
93 of the 124 plans have enough capacity for the workload. A plan is Pareto optimal if nothing else is both cheaper and faster, and only 5 pass that test. That means 88 plans are just wasted money.

The blue line shows the tradeoff: going from one region to two cuts response time in half, and after that each region buys less speed. Also, every efficient plan uses the smallest container that fits.
-->

---

## Inefficient vs. efficient, and the key strategies

**Dominated example:** US West + London (bigger container): $125.02, 81 ms
→ US East + Singapore: **$97.64, 54 ms** (saves $27 *and* 27 ms)

| Strategy | Plan | Cost / month | Response time |
|---|---|---|---|
| Cost priority | US West only | $56.59 | 112.69 ms |
| **Balanced = Equity = Weighted** | **US East + Singapore** | **$97.64** | **54.23 ms** |
| Latency priority | All 5 regions | $220.82 | 15.60 ms |

<span class="muted">Balanced wins for any cost weight from 40% to 70%.</span>

<!--
[1:32 - 2:02 | Phase 1: dominated vs. efficient, strategies]
For example, US West and London on a bigger container costs $125 at 81 milliseconds. US East and Singapore is $27 cheaper and 27 milliseconds faster.

On the frontier, cost priority runs only in US West for $57, and latency priority runs in all five regions for $221. Balanced, equity and weighted all pick US East and Singapore, and it stays the winner for any cost weight from 40 to 70 percent.
-->

---

## Phase 2: Business constraints

![bg right:55% fit](../images/feasible_region.png)

| Constraint | Rule |
|---|---|
| **Budget** | ≤ $200 / month (margin target) |
| **Worst region** | Every region ≤ 150 ms (ITU-T G.114) |
| **Residency** (modeled) | London active and serving London |

- Removes **3 of 5** Pareto plans
- Rebuilding the frontier adds **London + Tokyo**
- Agent has **3** real options

<!--
[2:02 - 2:25 | Phase 2: constraints]
Phase 2 adds a decision agent. It applies three constraints: a $200 budget based on Cloudflare's margin target, every region within 150 milliseconds, and a modeled data residency rule that London must serve London users.

That removes three of the five Pareto plans, and London and Tokyo, dominated before, becomes efficient. Constraints change which options are best.
-->

---

## How the agent decides

1. **Scenario limits** first (a new budget cap or a contract SLA)
2. **Customer pressure** high → choose speed
3. **Stated priority**: cost, latency, balanced or equity
4. **Fallback**: balanced

If no plan meets a limit → **EXCEPTION – REQUIRES APPROVAL**

| Scenario | Agent choice | Cost | Time |
|---|---|---|---|
| AI inference demand surge | 4 regions | $179.76 | 26.81 ms |
| Budget cut (25%) | London + Tokyo | $97.64 | 64.49 ms |
| Normal operations | US East + London + Singapore | $138.70 | 40.43 ms |
| Enterprise contract SLA | US East + London + Singapore | $138.70 | 40.43 ms |

<!--
[2:25 - 2:50 | Phase 2: agent logic and scenarios]
The agent uses readable rules: scenario limits first, speed under competitive pressure, then the stated priority. If no plan meets a limit, it flags an exception that needs approval.

Across four scenarios it picks three different plans: four regions in an AI demand surge, London and Tokyo after a budget cut, and the three-region plan for normal operations.
-->

---

## Final recommendation

![bg right:55% fit](../images/final_recommendation_summary.png)

### US East + London + Singapore

- **$138.70 / month** (69% of budget)
- **40.43 ms** average response
- **24 ms faster** than the cheapest plan
- **$41 cheaper** than the fastest plan

<span class="muted">Modeled values. Full brief: FINAL_RECOMMENDATION.txt</span>

<!--
[2:50 - 3:12 | Phase 2: final recommendation]
For Cloudflare today, balancing AI growth, margins and European customers, the agent recommends US East, London and Singapore: a modeled $138.70 a month with a 40 millisecond response. That's 24 milliseconds faster than the cheapest plan and $41 cheaper than the fastest. The full brief is in the repo.
-->

---

## What I learned

- **Optimization ≠ one right answer**: it narrows 124 plans to a few good ones
- **Constraints change the frontier**, not just filter it
- **Assumptions must be visible**: label modeled values, flag exceptions
- **Explaining the decision** matters as much as computing it

**Where this applies:** operations research · data science · cloud capacity planning / FinOps · solutions engineering

<!--
[3:12 - 4:12 | Professional growth]
This project changed how I think about optimization. I expected one right answer, but optimization narrows 124 options to a few good ones, and then business context decides.

The concept that clicked was that constraints can change the frontier, like London and Tokyo becoming efficient. The hardest challenge was combining messy data from three sources, especially converting Alibaba's normalized values into real CPU and memory. My instructor's feedback pushed me to make every assumption visible, and that made the system more trustworthy.

Building the agent also showed me that explaining a decision matters as much as computing it. An executive won't act on a chart of 93 dots, but they will act on "spend $41 more to be 24 milliseconds faster."

These are the core skills of operations research, data science, cloud capacity planning and FinOps, and solutions engineering: turning data into a decision, respecting real constraints, and explaining the tradeoff to people who don't read code.
-->

---

## Future expansion

- **Real user locations** from traffic logs instead of an equal split
- **More objectives**: availability, carbon, p95 latency
- **Live inputs**: current prices and monitoring data
- **Mixed container sizes** per region and more regions
- **Learned weights** from past decisions, with uncertainty ranges

<!--
[4:12 - 4:57 | Future expansion]
To make this more realistic, I'd first replace the equal demand split with real user locations from traffic logs, because that drives both routing and latency.

Second, I'd add objectives executives actually track, like availability, carbon footprint and p95 latency, not just averages.

Third, I'd connect live prices and latency monitoring, so the agent updates its recommendation when conditions change instead of waiting for someone to rerun a notebook.

Finally, I'd allow different container sizes in each region, add more regions, and let the agent learn its weights from past decisions, with uncertainty ranges so leaders know how confident to be.
-->

---

<!-- _class: title -->
<!-- _paginate: false -->

# Thank you

**From 124 plans to one explained decision**

github.com/MostlyWhat/Infrastructure-Optimization-Engine

<!--
[4:57 - 5:00 | Close]
From 124 plans to one explained decision. The code, data and recommendation are in the GitHub repo on screen. Thank you.
-->

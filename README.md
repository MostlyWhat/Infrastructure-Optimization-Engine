# Infrastructure Optimization Engine

## Overview
This project uses multi-objective optimization to determine the geographic placement of application workloads and the amount of computing capacity allocated to each location. It uses public data from Alibaba and RIPE Atlas to calculate the Pareto frontier between infrastructure cost and application response time. A constraint-aware decision agent then applies business constraints, picks one plan for the current business scenario, and explains its choice in plain language.

## Business Problem
Cloudflare needs to balance the cost of maintaining its infrastructure with the performance of applications running on its network. Increasing capacity and placing applications closer to users can improve response times but also increase operating costs. This project aims to minimize both objectives while finding efficient configurations that satisfy the operational constraints.

## Status
✅ Part 1: Optimization Engine (Unit 11) - Complete \
✅ Part 2: Constraint-Aware Decision Agent (Unit 13) - Complete

## Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Requests and lxml (data download)
- Jupyter Notebook
- Heuristic/rule-based AI
- Multi-objective optimization

## Repository Structure
```
Infrastructure-Optimization-Engine/
├── download_data.ipynb              # Downloads and prepares the public data (optional)
├── optimization_engine.ipynb        # Phase 1 Pareto analysis + Phase 2 decision agent
├── FINAL_RECOMMENDATION.txt         # Executive brief for the current Cloudflare scenario
├── data/
│   ├── DATA_SOURCE.md               # Sources, licenses and relevant variables
│   ├── original_*.csv               # Samples of the downloaded data
│   ├── feasible_scenarios.csv       # 93 plans that fit the workload (Phase 1 input)
│   ├── pareto_frontier.csv          # 5 Pareto optimal plans (Phase 1)
│   ├── feasible_frontier.csv        # 3 plans that pass the business constraints (Phase 2)
│   ├── scenario_results.csv         # Agent choice for each scenario (Phase 2)
│   └── *.csv                        # Other processed data and results
├── images/
│   ├── data_exploration.png             # Phase 1: decision variables vs. objectives
│   ├── pareto_frontier_analysis.png     # Phase 1: three-panel Pareto analysis
│   ├── feasible_region.png              # Phase 2: constraint filtering
│   ├── scenario_recommendations.png     # Phase 2: agent choice in each scenario
│   ├── agent_decision_process.png       # Phase 2: three-stage agent architecture
│   └── final_recommendation_summary.png # Phase 2: one-page executive summary
├── requirements.txt
└── README.md
```

## Setup
1. Install Python 3.10 or newer and the required packages:

   ```bash
   pip install -r requirements.txt
   ```

2. Start Jupyter Notebook from the repository root:

   ```bash
   jupyter notebook
   ```

3. Open `download_data.ipynb` and run all cells to download and prepare the data.
4. Open `optimization_engine.ipynb` and run all cells to run the analysis.

The first notebook needs internet access and downloads about 550 MB of Alibaba archives into `data/raw/`. That folder is in `.gitignore` because the files are too large for GitHub. The processed data is already in `data/`, so you can skip step 3 and run the optimization engine directly.

## Part 1: Optimization Engine (Complete ✓)

### What It Does
This optimization engine analyzes 124 possible combinations of active regions (US East, US West, London, Singapore and Tokyo) and Cloudflare container tiers (standard-1 to standard-4) to identify the Pareto frontier of efficient solutions that balance estimated monthly infrastructure cost vs. predicted response time. Both objectives are minimized, and 93 of the combinations are feasible after checking that the container has enough memory and CPU for the workload.

### Key Findings
- 5.4% of the feasible solutions (5 of 93) are Pareto optimal, all using standard-2 containers with 1 to 5 active regions.
- 88 dominated solutions were identified and should be avoided, including every standard-3 and standard-4 plan, since a bigger container costs more without lowering the response time.
- The frontier goes from \$56.59 per month at 112.69 ms (US West only) to \$220.82 per month at 15.60 ms (all 5 regions).
- The balanced, equity and 60/40 weighted strategies all pick US East and Singapore at \$97.64 per month and 54.23 ms, which gives the biggest drop in response time for the money.

![Pareto frontier analysis](images/pareto_frontier_analysis.png)

### Running the Analysis
1. Ensure you have the required packages: `pip install -r requirements.txt`
2. Run `download_data.ipynb` if you want to download fresh data (optional).
3. Open `optimization_engine.ipynb`
4. Run all cells in order
5. Outputs will be saved to the `images/` and `data/` folders

## Part 2: Constraint-Aware Decision Agent (Complete ✓)

### What It Does
The decision agent takes the Pareto frontier from Phase 1 and applies:
1. Business constraints to filter for feasible solutions
2. Heuristic decision logic based on current business context
3. Transparent explanations of recommendations

The agent works in three stages: Phase 1 finds the 5 Pareto optimal plans, the constraint filter rebuilds the frontier from the plans that pass every constraint (3 plans), and the `DecisionAgent` class picks one plan for a business scenario and writes an executive brief.

### Modeling Assumptions
All costs and response times are modeled values, not measurements.

- **Workload geography:** Demand comes equally (20% each) from US East, US West, London, Singapore and Tokyo, because the Alibaba trace has no user locations. Each client region uses its nearest active region, based on the median RIPE Atlas round trip between anchors.
- **Response time:** The demand-weighted Alibaba RPC time plus the average routed network round trip.
- **Cost model:** Cloudflare's published container prices (customer rates, not internal costs) for 30 days of continuous running. Memory and disk are paid for in each active region, and CPU at the mean usage. Free allowances, network traffic, request charges and daily load changes are not included.
- **Budget:** The \$200 cap assumes the workload brings in about \$800 per month.
- **Data residency:** Modeled. The check requires London to be active and London users to be routed to London. It assumes European traffic and data can be pinned to London, and it does not prove GDPR compliance, so a legal review is needed.

### Business Constraints
| Constraint | Rule | Source |
|---|---|---|
| Budget | Monthly cost \$200 or less | Cloudflare's long-term gross margin target of about 75% to 77%, with an assumed \$800 of monthly revenue |
| Worst-region latency | Every client region within 150 ms round trip | ITU-T G.114 |
| Data residency (modeled) | London is active and serves London users | GDPR Chapter V and Cloudflare's Data Localization Suite |

![Constraint filtering](images/feasible_region.png)

### Agent Decision Rules
1. **Scenario limits:** If the scenario sets its own budget cap or response time limit, the agent removes the plans that break it. If no plan is left, it keeps the closest plan and labels it **EXCEPTION - REQUIRES APPROVAL**, so a plan that breaks a limit is never shown as a normal recommendation.
2. **Customer pressure:** If competitive pressure or urgency is high and cost is not the stated priority, the agent picks the fastest plan.
3. **Stated priority:** `cost` picks the cheapest plan, `latency` the fastest, `equity` the plan with the closest normalized scores, and `balanced` the lowest 50/50 score. If a value per millisecond is given, `balanced` adds regions while each one costs less per ms saved than that value.
4. **Fallback:** An unknown or missing priority uses `balanced`. Ties go to the lower cost, then the lower latency.

### Key Findings
- Applied 3 business constraints
- 2 of 5 Pareto optimal solutions were feasible, and rebuilding the frontier under the constraints added London and Tokyo, which gives the agent 3 options
- Agent successfully adapted recommendations across 4 different scenarios, picking 3 different plans, all within their limits
- Final recommendation: run standard-2 containers in US East, London and Singapore for a modeled \$138.70 per month and 40.43 ms, using 69% of the budget with the slowest client region at 70.0 ms

| Scenario | Agent choice | Modeled cost | Modeled latency | Status |
|---|---|---|---|---|
| AI Inference Demand Surge | US East, London, Singapore, Tokyo | \$179.76 | 26.81 ms | Within limits |
| Budget Cut (\$150 cap) | London, Tokyo | \$97.64 | 64.49 ms | Within limits |
| Normal Operations (\$2.00 per ms) | US East, London, Singapore | \$138.70 | 40.43 ms | Within limits |
| Enterprise Contract SLA (45 ms) | US East, London, Singapore | \$138.70 | 40.43 ms | Within limits |
| Edge case: \$50 budget cap | London, Tokyo | \$97.64 | 64.49 ms | **Exception - requires approval** |

![Agent decision process](images/agent_decision_process.png)

### Agent Features
- **Input**: Business scenario (priority, urgency, competitive pressure, and optional budget cap, response time limit or value per millisecond)
- **Output**: Specific decision recommendation with rationale, runner-up, warnings and an approval status
- **Explainability**: Plain-language executive brief covering status, action, modeled outcomes, reasoning, alternatives, tradeoffs, risks and next steps, plus a what-if analysis
- **Testability**: Demonstrated across multiple realistic scenarios and edge cases (unknown priority, a limit no plan can meet, an empty feasible set)

### Final Recommendation
![Final recommendation summary](images/final_recommendation_summary.png)

The full executive brief is in [FINAL_RECOMMENDATION.txt](FINAL_RECOMMENDATION.txt). It uses the "Balanced growth with margin discipline and modeled EU data residency" scenario.

### Running the Agent
1. Complete Phase 1 first (optimization engine)
2. Run all Phase 2 cells in `optimization_engine.ipynb`
3. Customize scenarios in Part 2.4 to test different business conditions
4. Review final recommendation in Part 2.6 and in `FINAL_RECOMMENDATION.txt`

### Limitations
- Assumes constraints remain stable over time
- Heuristic rules are hand-crafted, not learned from data
- Data residency is modeled from London's presence and routing, not checked against legal requirements
- Equal regional demand and anchor-to-anchor latency stand in for real user locations and measurements
- Requires human oversight for final implementation decisions

### Instructor Feedback Integration
| Feedback | Change |
|---|---|
| Phase 1: make workload-geography and cost-model assumptions explicit | Added a "Modeling Assumptions" section to the notebook and this README, labeled values as modeled, and listed the assumptions in every executive brief |
| Phase 2: update the README to cover the completed decision agent | Added the assumptions, decision rules, scenario status, final recommendation and limitations above |
| Phase 2: treat London's presence as a modeled residency assumption | Renamed the constraint to modeled data residency, added a routing check, and added a legal review step to the brief |
| Phase 2: label recommendations that exceed a scenario limit | The agent now returns an approval status, and any plan that breaks a scenario limit is labeled "EXCEPTION - REQUIRES APPROVAL" in the explanation, the brief and the what-if table |

Earlier fixes: clarified the run order, corrected the access dates and RIPE Atlas variables in `data/DATA_SOURCE.md`, and reused the Phase 1 Pareto function, colors and chart style in Phase 2.

### Next Steps
- Record executive presentation video (Unit 14)
- Discuss limitations and improvements
- Present complete system as portfolio piece

## Data Sources
See [data/DATA_SOURCE.md](data/DATA_SOURCE.md) for the Alibaba Cluster Trace, RIPE Atlas and Cloudflare Containers pricing sources.

## License
This project is licensed under the Apache License 2.0. See [LICENSE.txt](LICENSE.txt).

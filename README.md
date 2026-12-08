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

### Business Constraints
| Constraint | Rule | Source |
|---|---|---|
| Budget | Monthly cost \$200 or less | Cloudflare's long-term gross margin target of about 75% to 77%, with an assumed \$800 of monthly revenue |
| Worst-region latency | Every client region within 150 ms round trip | ITU-T G.114 |
| Data residency | London must be an active region | GDPR Chapter V and Cloudflare's Data Localization Suite |

### Key Findings
- Applied 3 business constraints
- 2 of 5 Pareto optimal solutions were feasible, and rebuilding the frontier under the constraints added London and Tokyo, which gives the agent 3 options
- Agent successfully adapted recommendations across 4 different scenarios, picking 3 different plans
- Final recommendation: run standard-2 containers in US East, London and Singapore for \$138.70 per month and 40.43 ms, using 69% of the budget with the slowest client region at 70.0 ms

| Scenario | Agent choice | Cost | Latency |
|---|---|---|---|
| AI Inference Demand Surge | US East, London, Singapore, Tokyo | \$179.76 | 26.81 ms |
| Budget Cut | London, Tokyo | \$97.64 | 64.49 ms |
| Normal Operations | US East, London, Singapore | \$138.70 | 40.43 ms |
| Enterprise Contract SLA | US East, London, Singapore | \$138.70 | 40.43 ms |

![Agent decision process](images/agent_decision_process.png)

### Agent Features
- **Input**: Business scenario (priority, urgency, competitive pressure, and optional budget cap, response time limit or value per millisecond)
- **Output**: Specific decision recommendation with rationale, runner-up and warnings
- **Explainability**: Plain-language executive brief covering action, outcomes, reasoning, alternatives, tradeoffs and risks, plus a what-if analysis
- **Testability**: Demonstrated across multiple realistic scenarios and edge cases (unknown priority, a limit no plan can meet, an empty feasible set)

### Running the Agent
1. Complete Phase 1 first (optimization engine)
2. Run all Phase 2 cells in `optimization_engine.ipynb`
3. Customize scenarios in Part 2.4 to test different business conditions
4. Review final recommendation in Part 2.6 and in `FINAL_RECOMMENDATION.txt`

### Phase 1 Improvements
- Clarified the run order, so the optimization engine runs from the processed data in `data/` without a new download
- Corrected the access dates and the RIPE Atlas variables in `data/DATA_SOURCE.md`
- Reused the Phase 1 Pareto function, color palette and chart style in Phase 2, so every chart reads the same way

### Next Steps
- Record executive presentation video (Unit 14)
- Discuss limitations and improvements
- Present complete system as portfolio piece

## Data Sources
See [data/DATA_SOURCE.md](data/DATA_SOURCE.md) for the Alibaba Cluster Trace, RIPE Atlas and Cloudflare Containers pricing sources.

## License
This project is licensed under the Apache License 2.0. See [LICENSE.txt](LICENSE.txt).

# Jan Busse

**Analytics Engineer & Data Scientist — Reliable Business Metrics, Robust Statistical Analysis, and Reproducible Evaluation.**

I build and evaluate AI and analytics systems with an emphasis on **correctness, reproducibility, explicit review, and traceable evidence**.

My work connects semantic modeling, statistical analysis, and agent evaluation. I document what each result establishes, how it was checked, and where the evidence stops.

## Featured projects

### [Power BI Semantic Assurance](https://github.com/JanNeoV/pbi-osi-converter)
**Testing whether semantic-model transformations preserve business meaning.**

An evidence-led Power BI-to-Snowflake conversion audit and offline, review-controlled demonstration. The captured audit tracks **46 Power BI measures**, including **25 omitted target metrics** and reviewed translation errors. Runtime numerical equivalence for that historical audit remains unverified. A separate [October Power BI roundtrip](https://github.com/JanNeoV/pbi-osi-converter/blob/01814e41c5153dbdddea33fc7b83ea683a5329d9/labs/semantic_interop/showcase/POWERBI_RUNTIME_VALIDATION.md) records bounded DAX/oracle agreement.

[Repository](https://github.com/JanNeoV/pbi-osi-converter) · [Evidence](https://github.com/JanNeoV/pbi-osi-converter/blob/main/docs/EVIDENCE.md) · [Limitations](https://github.com/JanNeoV/pbi-osi-converter/blob/main/docs/LIMITATIONS.md)

### [AI Agent Evaluation Lab](https://github.com/JanNeoV/ai-agent-evaluation-lab)
**Rigorous evaluation of analytical AI agents — beyond schema-valid JSON.**

A public research harness with separate evaluation stages, deterministic answer scoring, evidence verification, and explicit cost tracking. A documented, small Snowflake Cortex experiment illustrates why improved response structure does not necessarily imply analytical accuracy.

[Repository](https://github.com/JanNeoV/ai-agent-evaluation-lab) · [Methodology](https://github.com/JanNeoV/ai-agent-evaluation-lab/blob/main/docs/methodology.md) · [Results](https://github.com/JanNeoV/ai-agent-evaluation-lab/blob/main/docs/results.md)

### [Energy Markets & Power BI](https://github.com/JanNeoV/public_energy_markets)
**Enterprise BI modeling with energy-market data.**

A Power BI case study covering electricity prices and generation, multiple fact granularities, galaxy-schema modeling, and Object-Level Security examples.

[Repository](https://github.com/JanNeoV/public_energy_markets)

### [Triathlon Analysis](https://github.com/JanNeoV/triathlon_analysis)
**Robust statistical analysis of race results.**

Huber regression, median/MAD residual review, event-grouped validation and sensitivity analyses distinguish course context from unusual records. Exploratory clustering describes performance groups; it does not establish causal training effects or individual development.

[Repository](https://github.com/JanNeoV/triathlon_analysis) · [Flagship notebook](https://github.com/JanNeoV/triathlon_analysis/blob/main/notebooks/05_chasing_ghosts_flagship.ipynb)

## Areas I work on

- **AI engineering:** agent evaluation, stateful workflows, deterministic validators, approval boundaries, failure analysis.
- **Semantic analytics:** Power BI, DAX, TMDL, metric definitions, semantic portability, regression assurance.
- **Data engineering:** Python, SQL, DuckDB, dbt, Microsoft Fabric, reproducible analytics.
- **Statistical analysis:** robust regression, grouped validation, residual diagnostics and sensitivity analysis.

## Writing

Selected published articles:

- [When Bad Data Shouldn’t Break Your dbt Pipeline](https://medium.com/@jan.busse/when-bad-data-shouldnt-break-your-dbt-pipeline-ddea13ed768e) — business contracts and bounded data staleness.
- [Chasing Ghosts in Ironman Data](https://medium.com/@jan.busse/chasing-ghosts-in-ironman-data-d878347f4321) — robust analysis and cautious interpretation.
- [How do you prove that your AI agent actually improved?](https://medium.com/@jan.busse/improving-an-ai-agent-is-not-the-same-as-proving-it-improved-174059cf4877) — development feedback and independent evaluation.

More on [Medium — @jan.busse](https://medium.com/@jan.busse).

---

*The through-line in these projects: make analytical behavior inspectable, and distinguish evidence from plausible output.*

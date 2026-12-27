# Enterprise Agentic Data Science Series — All 5 Projects & Reusable Skills

A consolidated repository containing all **5 projects** and their **reusable interactive agent skills (`SKILL.md`)** from the Google Cloud *Enterprise Agentic Data Science* series (AuraRetail end-to-end labs). Each project lives in its own self-contained folder so relative links between skills, docs, SQL, notebooks, and sibling project cleanup scripts stay intact.

## Projects & Reusable Skills

| # | Project Folder | Reusable Skill (`SKILL.md`) | Blog | Original Repo | Video |
|---|---|---|---|---|---|
| 1 | [`project-01-data-science-agent`](./project-01-data-science-agent/README.md) | [`auraretail-dsa-lab`](./project-01-data-science-agent/.agents/skills/auraretail-dsa-lab/SKILL.md) | [Read Blog](https://medium.com/google-cloud/a-day-in-the-life-of-an-agentic-data-scientist-building-end-to-end-churn-revenue-models-with-the-949b79c624d8) | [GitHub](https://github.com/AbiramiSukumaran/project-01-data-science-agent) | [Watch](https://youtu.be/3-OqHefk2qw) |
| 2 | [`project-02-knowledge-catalog-semantics`](./project-02-knowledge-catalog-semantics/README.md) | [`auraretail-kc-lab`](./project-02-knowledge-catalog-semantics/.agents/skills/auraretail-kc-lab/SKILL.md) | [Read Blog](https://medium.com/google-cloud/agent-ready-data-prep-semantic-enrichment-unstructured-grounding-context-sets-in-google-cloud-7d1051cfe78d) | [GitHub](https://github.com/AbiramiSukumaran/project-02-knowledge-catalog-semantics) | [Watch](https://youtu.be/yHZDcfPdkeI) |
| 3 | [`project-03-borderless-lakehouse`](./project-03-borderless-lakehouse/README.md) | [`auraretail-lakehouse-lab`](./project-03-borderless-lakehouse/.agents/skills/auraretail-lakehouse-lab/SKILL.md) | [Read Blog](https://medium.com/google-cloud/building-a-borderless-lakehouse-on-google-cloud-zero-copy-multi-engine-analytics-004ba2cd44fb) | [GitHub](https://github.com/AbiramiSukumaran/project-03-borderless-lakehouse) | [Watch](https://youtu.be/NY45sXZak2Q) |
| 4 | [`project-04-alloydb-lakehouse-sync`](./project-04-alloydb-lakehouse-sync/README.md) | [`auraretail-alloydb-lab`](./project-04-alloydb-lakehouse-sync/.agents/skills/auraretail-alloydb-lab/SKILL.md) | [Read Blog](https://medium.com/google-cloud/turning-lakehouse-insights-into-millisecond-federated-transactions-6ce7899598ce) | [GitHub](https://github.com/AbiramiSukumaran/project-04-alloydb-lakehouse-sync) | [Watch](https://youtu.be/RMw4NY6_V7E) |
| 5 | [`project-05-adk-mcp-app`](./project-05-adk-mcp-app/README.md) | [`auraretail-adk-mcp-lab`](./project-05-adk-mcp-app/.agents/skills/auraretail-adk-mcp-lab/SKILL.md) | [Read Blog](https://medium.com/google-cloud/building-a-multi-agent-data-app-across-bigquery-iceberg-knowledge-catalog-alloydb-with-google-2273b3cea916) | [GitHub](https://github.com/AbiramiSukumaran/project-05-adk-mcp-app) | [Watch](https://youtu.be/dwr-MPKT6IU) |

## Repository Structure

```text
.
├── README.md
├── .gitignore
├── project-01-data-science-agent/          # Churn & Revenue Models (Gemini Data Science Agent)
│   ├── README.md
│   └── .agents/skills/auraretail-dsa-lab/SKILL.md
├── project-02-knowledge-catalog-semantics/ # Semantic Enrichment & Context Sets (Knowledge Catalog)
│   ├── README.md
│   └── .agents/skills/auraretail-kc-lab/SKILL.md
├── project-03-borderless-lakehouse/        # Zero-Copy Multi-Engine Analytics (Iceberg & BigLake)
│   ├── README.md
│   └── .agents/skills/auraretail-lakehouse-lab/SKILL.md
├── project-04-alloydb-lakehouse-sync/      # Millisecond Federated Transactions (AlloyDB PG18)
│   ├── README.md
│   └── .agents/skills/auraretail-alloydb-lab/SKILL.md
└── project-05-adk-mcp-app/                 # Multi-Agent Data App (Google ADK & MCP Toolbox)
    ├── README.md
    └── .agents/skills/auraretail-adk-mcp-lab/SKILL.md
```

## Project Summaries

1. **Project 1 — Building End-to-End Churn & Revenue Models with the Gemini Data Science Agent**: Uses BigQuery Studio, Colab Enterprise, BigQuery DataFrames 2.0, BigQuery ML, and Apache Spark 4.0 to predict customer churn and forecast revenue.
2. **Project 2 — Semantic Enrichment, Unstructured Grounding & Context Sets in Knowledge Catalog**: Solves the semantic gap with unstructured PDF policy grounding, profiling/DQ scans, OKF v0.2 context sets, `LookupContext` API, and the Knowledge Catalog Remote MCP Server.
3. **Project 3 — Zero-Copy Multi-Engine Analytics (Borderless Lakehouse)**: Implements Apache Iceberg on GCS with BigLake Metastore, credential vending, Managed Spark ACID updates & schema evolution, BigQuery zero-copy joins, time travel audits, and PyIceberg reads.
4. **Project 4 — Turning Lakehouse Insights into Millisecond Federated Transactions**: Connects AlloyDB for PostgreSQL 18 to BigQuery and Iceberg via `bigquery_fdw`, managed table sync (`alloydb_sync`), and direct Iceberg access (`USING iceberg` + Columnar Engine).
5. **Project 5 — Multi-Agent Data App across BigQuery, Iceberg, Knowledge Catalog & AlloyDB**: Combines Parts 1–4 into a single multi-agent app powered by Google ADK, MCP Toolbox for Databases, and Gemini Enterprise Agent Platform deployed on Cloud Run.

## How to Use a Skill

Open any individual project folder (`project-01-...` through `project-05-...`) as your workspace in an agentic coding IDE (such as Antigravity). Its `.agents/skills/<skill-name>/SKILL.md` provides an interactive, step-by-step guided lab workflow with troubleshooting references.

> **Security Note:** Never commit `.env` files, credentials, or rendered SQL containing real project IDs or passwords. Each project includes its own `.env.example` and `.gitignore`.

## Attribution & License

All 5 original projects and skills are authored by [Abirami Sukumaran](https://github.com/AbiramiSukumaran) and licensed under the **Apache License 2.0**. See the `LICENSE` file inside each project folder for details.

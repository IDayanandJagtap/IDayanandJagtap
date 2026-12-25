## Dayanand Jagtap

Software engineer at **Viridium** (Pune, India). I design and build the systems behind an AI product: LLM pipelines, evaluation engines over large hierarchies, auth and tenant routing, the async services that carry them, and the Azure infrastructure they run on.

**A few numbers from that work**

- **p95 latency −92%** (1 min 45 s → 8 s) after leading a live Flask → async FastAPI migration
- **2 min → under 6 s** for the largest hierarchy load, by changing the data shape instead of tuning recursion
- **One LLM call per item, ever**: results cached by content hash, so re-runs skip unchanged data

**Case studies** (problem → decisions → tradeoffs → outcome)

- [An idempotent, cost-aware AI batch pipeline](https://dayanandjagtap.vercel.app/case-studies/idempotent-ai-batch-pipeline)
- [A workflow that only re-does what actually changed](https://dayanandjagtap.vercel.app/case-studies/incremental-workflow-orchestration)
- [One authentication & authorization path for every customer](https://dayanandjagtap.vercel.app/case-studies/multi-tenant-auth-spine)
- [Moving a live service from sync to async, one layer at a time](https://dayanandjagtap.vercel.app/case-studies/sync-to-async-migration)
- [All case studies →](https://dayanandjagtap.vercel.app/#case-studies)

**Stack:** Python · async FastAPI · PostgreSQL · Azure (AKS, Service Bus) · Redis · LangGraph

**Building in public:** [xcalator](https://github.com/IDayanandJagtap/xcalator), which turns what I learn into what I share. Next up: a job queue on plain Postgres (`SKIP LOCKED`, idempotency keys, retries, load-tested).

[Portfolio](https://dayanandjagtap.vercel.app) · [LinkedIn](https://www.linkedin.com/in/idayanandjagtap) · [X](https://x.com/IDayanandJagtap) · [Email](mailto:idayanandjagtap@gmail.com)

# Hands-on learning and interview roadmap

Six weeks, five sessions per week, 60–90 minutes per session. Use disposable local data. No cloud apply or paid model API. Read, run, explain, change, test and record what you personally verified. Do not present AI-assisted lab work as employer experience.

| Week | Focus | Hands-on deliverable | Interview checkpoint |
|---|---|---|---|
| 1 | Java, Spring Boot, PostgreSQL | Run API; trace POST/GET; add a validation test; explain transaction and uniqueness | Explain concurrent duplicate submissions and HTTP 409 |
| 2 | Angular, JWT, Kafka | Run full stack; inspect browser requests; test roles; inspect outbox and DLT; run k6 | Explain at-least-once delivery, idempotency and token trust |
| 3 | Docker, Terraform, AWS | Inspect container layers; run fmt/init/validate; draw VPC and IAM trust; review cost risks | Explain private subnets, NAT, OIDC and state; distinguish plan from apply |
| 4 | Kubernetes and GitOps | Helm lint/template; inspect probes, secrets and resources; simulate a values change locally | Explain readiness vs liveness, manual sync and rollback limitations |
| 5 | SRE | Start monitoring stack; trace request; calculate error budget; repeat controlled outage and record timings | Explain SLI/SLO, alert delay, incident timeline and recovery verification |
| 6 | AI assistant and interviews | Run baseline and optional neural mode; upload synthetic PDF; run evaluation; compare results; rehearse demos | Explain embeddings, cosine similarity, grounding, fallback and persistence |

## Session rhythm
1. Read the relevant source and draw the request path (15 min).
2. Run a local exercise and inspect output (25 min).
3. Make one small change and test it (25 min).
4. Explain the tradeoff aloud and record evidence (15 min).

## Interview demonstrations
Java Full Stack: 8 minutes — submit synthetic verification, repeat it, demonstrate conflict and role restrictions, explain outbox and tests.
SRE: 8 minutes — show metrics and trace, explain SLO and controlled incident evidence, then show Terraform and Helm configuration without claiming live AWS deployment.
AI: 5 minutes — upload a synthetic PDF, ask a grounded question, inspect citations and explain the small evaluation dataset.

## Readiness criteria
- Reproduce each local demo without assistance.
- Explain every component in your own words and identify at least one limitation.
- Make and test a small independent change in each repository.
- Distinguish observed evidence, design intent and professional experience.
- Prepare two mock interviews per role and review gaps.

## Safety
Use synthetic data, disposable credentials and local containers. Do not commit tokens, state, customer data or employer code. Do not run terraform apply or publish to AWS without explicit authorization.

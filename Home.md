**Turn missing or suspect Azure/GCP labels into a reviewed change plan.**

obs-agent imports cloud inventories, explains label suggestions, records human decisions and exports before/after change plans. Label review runs locally without an LLM or cloud credentials. It exports plans; it never applies cloud changes.

This wiki is a starting point. The [repository README](https://github.com/redbarron23/obs-agent#readme) and versioned guides linked below are the maintained implementation reference.

Start with [Label review in plain English](https://github.com/redbarron23/obs-agent/blob/cf2116199cd7eae50aa5c39079c22445fdb1d4f8/docs/five-minute-demo.md#label-review-in-plain-english): an equipment-sticker analogy, accept/reject/override, and a short explain-it-yourself exercise.

## Get started

Requirements: Python **3.11+** and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/redbarron23/obs-agent.git
cd obs-agent
uv sync --locked
uv run streamlit run app.py
```

Start with the bundled synthetic inventory on **Label review**. Enter a reviewer name or ID, inspect a suggestion, save a decision and download **Reviewed change plan**. No provider key is needed.

Follow the [five-minute walkthrough](https://github.com/redbarron23/obs-agent/blob/main/docs/five-minute-demo.md).

## The review workflow

1. **Import or reopen an inventory.** Map CSV columns and provide the team's label vocabulary. Saved snapshots can also be accessed through the REST API and CLI.
2. **Inspect evidence.** Review missing or suspect `team` and `env` labels, alternatives and model scores. Unsupported ownership evidence can produce no suggestion.
3. **Resolve and collaborate.** Accept, reject or override suggestions; assign work, leave notes and track unresolved questions. Notes and assignments do not approve changes.
4. **Export and verify.** Export a reviewed plan, validate it against a fresh inventory before external delivery, and reconcile another snapshot after delivery.

Approvals are tied to the inventory and inference context. Keep saved inventories and decision databases private and backed up. Reviewer IDs are self-reported; deployments must establish authenticated identity at their boundary.

## Work with rag-observability

[rag-observability](https://github.com/redbarron23/rag-observability) supplies cited policy and runbook excerpts. obs-agent supplies resource facts, inference evidence and the human review workflow.

- **Label review:** the optional **Show policy context** action displays excerpts beside a selected resource without calling an LLM.
- **Cost chat:** the existing provider loop can use the read-only documentation-search tool and cite its sources. Cost and label facts in chat use the synthetic estate; imported-review chat is separate planned work.
- **Evidence boundaries:** policy allowed values cannot prove resource ownership or change model confidence. Source freshness, corpus identity and conflicting guidance remain visible.

The integration is off by default. Configure it with the [policy-context guide](https://github.com/redbarron23/obs-agent/blob/main/docs/policy-context.md), including authentication, data handling and failure behavior. Ordinary reviews and exports remain usable without RAG.

## Find the right guide

| Task | Guide |
| --- | --- |
| Prepare CSVs and label vocabularies | [Import inventory](https://github.com/redbarron23/obs-agent/blob/main/docs/importing.md) |
| Understand suggestions, abstention and drift | [Label inference](https://github.com/redbarron23/obs-agent/blob/main/docs/label-inference.md) |
| Use REST, CLI or Docker | [Interfaces](https://github.com/redbarron23/obs-agent/blob/main/docs/api.md) |
| Run obs-agent and RAG together locally | [Docker Compose simulation](https://github.com/redbarron23/obs-agent/wiki/Docker-Compose) |
| Understand approvals, revocations and collaboration | [Decision storage](https://github.com/redbarron23/obs-agent/blob/main/docs/decision-storage.md) |
| Operate and recover the app | [Operations](https://github.com/redbarron23/obs-agent/blob/main/docs/operations.md) · [Backup and restore](https://github.com/redbarron23/obs-agent/blob/main/docs/backup-restore.md) |
| Assess quality and contribute | [Evaluation](https://github.com/redbarron23/obs-agent/blob/main/docs/evaluation.md) · [Testing](https://github.com/redbarron23/obs-agent/blob/main/docs/testing.md) · [Architecture](https://github.com/redbarron23/obs-agent/blob/main/docs/architecture.md) |
| Decide where cross-repo tests belong | [Integration test ownership](https://github.com/redbarron23/obs-agent#testing-the-rag-integration) |

## Future direction

Use the [open-source roadmap board](https://github.com/users/redbarron23/projects/2) for current status and priorities across integration compatibility, retained policy evidence, billing imports, runbook guidance and searchable review history.

Issues on the board describe proposed work, not features guaranteed to be available. Implementation details and setup instructions should be updated in the repository guides first.

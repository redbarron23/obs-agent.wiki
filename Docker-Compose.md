Run the real obs-agent API, review UI and rag-observability retrieval service together, using fictional sample data and no paid LLM.

This setup is introduced in [PR #105](https://github.com/redbarron23/obs-agent/pull/105). Until it is merged, use its `feature/local-rag-compose` checkout; after merge, use `main`. Run the commands below from a checkout containing `compose.rag.yml`.

## Start the stack

Use Docker Desktop or Colima with a running Docker daemon, and Docker Compose 2.24 or newer. The first build/start downloads CPU model libraries and the embedding model, so allow several minutes.

```bash
docker compose -f compose.rag.yml up -d --build --wait --wait-timeout 600
docker compose -f compose.rag.yml ps
```

| Service | Address |
| --- | --- |
| Label review UI | http://127.0.0.1:8501 |
| obs-agent API docs | http://127.0.0.1:8000/docs |
| RAG health | http://127.0.0.1:8765/health (bearer authentication required) |

Open **Label review**, choose a resource and press **Show policy context** below the review table. Inspect the cited sections, corpus identity and freshness alongside the label evidence.

The stack uses a pinned RAG revision and dedicated volumes for reviews, the index and the model cache. Published ports bind to host loopback. Its fixed demo keys are `local-obs-simulation` for obs-agent's `X-API-Key` and `local-rag-simulation` for RAG's bearer header. These are public local-demo values, so use fictional or sanitized data only.

Generated cost chat needs a separately configured model/provider. Startup, policy context and the checks below do not call an LLM.

## Check the integration

Start the stack first, then run:

```bash
docker compose -f compose.rag.yml --profile checks run --rm --no-deps smoke
```

This checks inventory access, real policy retrieval, source/section attribution, corpus identity/freshness, an empty retrieval and rejection of a wrong bearer key. Keep `--no-deps`: the services share the API container's network namespace, so checks must not recreate that running container.

## Simulate a RAG outage

```bash
docker compose -f compose.rag.yml stop rag
docker compose -f compose.rag.yml --profile checks run --rm --no-deps smoke --rag-down
```

The obs-agent API and UI remain running. Request policy context again to see the unavailable-service warning; ordinary review and export remain usable.

Restore retrieval:

```bash
docker compose -f compose.rag.yml start rag
docker compose -f compose.rag.yml logs -f rag
```

Once RAG reports it is serving, leave the log view with **Ctrl-C** and repeat the normal smoke command.

## Stop and retain state

```bash
docker compose -f compose.rag.yml down
```

This preserves the simulation's reviews, index and model cache. Add `-v` only for a disposable reset: it deletes those volumes and their contents. Other stacks using ports 8000, 8501 or 8765 must be stopped before this one starts.

The [full versioned guide](https://github.com/redbarron23/obs-agent/blob/cdebfa13c0a32cbc61f7353e1259f6e27b4e0f8a/docs/local-rag-stack.md) covers local RAG source overrides, networking, troubleshooting and CI verification. The real-container normal and outage checks passed in [CI](https://github.com/redbarron23/obs-agent/actions/runs/41336675951).

# Auto Ontology NVIDIA pilot

This repository is a pilot of NVIDIA Auto Ontology v1.5.0, commit [`d1ca25881a31547e65b5d5828053acd36cd3b2ce`](https://github.com/NVIDIA/auto-ontology/commit/d1ca25881a31547e65b5d5828053acd36cd3b2ce).

Upstream project: [https://github.com/NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology)

The application source is that release. This README replaces the upstream README for the pilot. `LICENSE` and `THIRD_PARTY_NOTICES.md` are the upstream files. Further product documentation is in [`docs/`](docs/) and the upstream repository.

## Local setup

Run the stack on one machine with Docker Compose:

```bash
cp .env.example .env
# Replace placeholder passwords and secrets. Do not commit .env.
docker compose up -d --build
```

Docker Engine and Compose v2 are required. Copy `.env.example` to `.env` and set generated values for `AUTH_SECRET`, Postgres, pgAdmin, and the bootstrap admin. The published placeholders in `.env.example` are examples only.

The UI is served at [http://localhost:3000](http://localhost:3000) after sign-in.

### Sample database

The sample is Wide World Importers, loaded into the Compose Postgres service as database `wideworldimporters`. Seed it with `scripts/seed/seed_wwi.py` from [https://github.com/NVIDIA/auto-ontology-eval](https://github.com/NVIDIA/auto-ontology-eval). The loaded sample is about 2.26 million rows.

Inside Compose, the sample connection host must be `postgres`, not `localhost`.

### Read-only role

Auto Ontology connects to the sample only as the read-only role `ao_reader`. That role can log in, has `SELECT` on the sample schemas, and cannot insert, update, delete, or create tables. The session default is read-only.

Configure the connection with `CONNECTION_STRINGS` so ingestion and answering use the same source. Do not add a separate UI-managed connection for the same database: mixing the two paths makes ingestion and answering disagree. See [`docs/connections.md`](docs/connections.md).

### Model API keys

Model API keys are required for semantic compilation and chat. Catalog ingestion can run without them, but embedding the catalog, enabling compilation, and asking a question that returns an answer and SQL cannot.

Set a model key before those steps. The variables are:

- `DEFAULT_MODELS_API_KEY`
- `REASONING_API_KEY`
- `NON_REASONING_API_KEY`
- `EMBED_API_KEY`
- `RERANK_API_KEY`
- legacy fallback `NVIDIA_API_KEY`

In `.env.example`, the per-role `nvapi-your-api-key-here` placeholders override `DEFAULT_MODELS_API_KEY`. Replace those placeholder lines with a real key, or omit them so the default key is used. Do not commit API keys.

## License

Apache-2.0. See [`LICENSE`](LICENSE) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

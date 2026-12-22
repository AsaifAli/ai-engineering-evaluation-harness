# Deployment

The service is a small shared Engineering Assurance API and read-only dashboard. The website remains the public front door; this is supporting infrastructure, not a portfolio application workspace.

## Render topology

The root `render.yaml` defines one web service:

- `ai-engineering-evaluation-harness` — FastAPI health/readiness, read-only dashboard, replay-quality API, and bounded application-event ingestion.

It does not provision PostgreSQL. Configure a managed database on Render for persistent event and replay history. Without a persistent `DATABASE_URL`, the application may use local SQLite storage, which is not durable across instance replacement.

## Environment

Configure:

- `DATABASE_URL` — recommended managed PostgreSQL connection string. Without it, hosted SQLite history is not durable across instance replacement.
- `DB_SCHEMA=harness`.
- `HUB_API_KEY` — optional operator key for manually triggering deterministic replay evaluation.
- `HARNESS_EVIDENCEFLOW_INGEST_TOKEN` — dedicated private token for EvidenceFlow.
- `HARNESS_QUOTESENSE_INGEST_TOKEN` — dedicated private token for QuoteSense.
- `HARNESS_FLOWPILOT_INGEST_TOKEN` — dedicated private token for FlowPilot.

Generate three independent random values (run the command once per project):

```bash
openssl rand -hex 32
openssl rand -hex 32
openssl rand -hex 32
```

Set each value only in hosting environment settings. The dedicated variables take precedence over the legacy `HARNESS_INGEST_TOKENS_JSON` map, which remains supported for backward compatibility. Do not commit secrets.

## Connected applications

Configure the matching project token in each service:

| Application | Environment variable |
|---|---|
| EvidenceFlow | `EVALUATION_HARNESS_URL`, `EVALUATION_HARNESS_INGEST_TOKEN` |
| QuoteSense | `EVALUATION_HARNESS_URL`, `EVALUATION_HARNESS_INGEST_TOKEN` |
| FlowPilot | `EVALUATION_HARNESS_URL`, `EVALUATION_HARNESS_INGEST_TOKEN` |

The URL is `https://ai-engineering-evaluation-harness.onrender.com`. Each application receives a different token matching its corresponding Harness secret. Never reuse one project's token for another project.

The application clients send only bounded, content-free run metadata and numeric metrics. Telemetry is best-effort: missing tokens or a temporarily unavailable harness must not prevent the application workflow from completing.

## Live verification boundary

The following checks were recorded in the historical 27 November 2026 audit snapshot; they are not a fresh production acceptance result:

- `/health` returned service status `ok`, version `4.0.0`.
- `/ready` returned `ready` with database status `ok`.
- `/api/application-summary` returned HTTP 200 data, but showed **zero live events** for EvidenceFlow and QuoteSense in that historical check.
- `/api/ai-quality` returned stored replay-fixture runs for the two retained targets. These are synthetic reference measurements, not current live model accuracy or production application outcomes.
- The root page HTML loaded, but its browser-side data widget displayed `Failed to fetch` in the inspection session even though the JSON APIs responded. Normal-browser dashboard hydration should be checked separately.

Therefore, that historical check established service reachability only. Re-run synthetic ingestion for all three applications and verify dashboard hydration in a normal authenticated browser before claiming production acceptance.

## Local development

```bash
cp .env.example .env
docker compose up --build
```

The local dashboard is available at `http://localhost:8000`.

## Coordinated remediation verification — 22 December 2026

Latest inspected code/config commit: `896f3bcaf408da6313641d64de2c8be4d5565372`.

Latest inspected GitHub Actions run: [CI run 50873229372](https://github.com/AsaifAli/ai-engineering-evaluation-harness/actions/runs/50873229372), successful.

- Backend tests: **79 passed**, 2 warnings.
- Deterministic replay evaluation for all configured targets: passed.

The Render Blueprint now declares dedicated private ingestion secrets for EvidenceFlow, QuoteSense and FlowPilot. The matching project-specific token variables take precedence over the legacy JSON token map, which remains supported for compatibility. Source tests already cover all three project slugs and independent token authentication.

This does not establish that live event ingestion has occurred. The historical 27 November check showed no live events for EvidenceFlow/QuoteSense and a browser-side dashboard hydration error.

## Remaining production gates

1. Set the three independent tokens in the hosted Harness and each producer service; no secrets were created or changed during this code pass.
2. Send one synthetic content-free event from each producer and verify the accepted records appear under the correct project.
3. Verify dashboard hydration in an ordinary browser.
4. Provision/confirm persistent PostgreSQL for hosted event history and conduct a backup/restore drill. Local SQLite fallback is not durable across instance replacement.
5. Keep synthetic replay scores distinct from live quality outcomes.

## Coordinated portfolio remediation — current code and CI — 22 December 2026

Current main commit: `31f46cdd87175b59e62f6ea5af96fb504acb223a`.
GitHub Actions: [CI run 50878193140](https://github.com/AsaifAli/ai-engineering-evaluation-harness/actions/runs/50878193140) — **passed, 79 passed, 2 warnings**. Deterministic replay evaluation for all configured targets also passed in the workflow.

The Render Blueprint and producer documentation now name the three independent project secrets: `HARNESS_EVIDENCEFLOW_INGEST_TOKEN`, `HARNESS_QUOTESENSE_INGEST_TOKEN`, and `HARNESS_FLOWPILOT_INGEST_TOKEN`. Producer-side `EVALUATION_HARNESS_INGEST_TOKEN` settings are separate, best-effort credentials; event payloads remain bounded and content-free.

**Still not production-accepted:** no fresh synthetic event has been confirmed from each hosted producer; browser dashboard hydration has not been revalidated in a normal browser; the deployment still needs persistent PostgreSQL confirmation and an isolated backup/restore drill. The local SQLite fallback remains non-durable across instance replacement. Do not treat replay fixtures as live application quality results.

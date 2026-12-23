# Changelog

## 1.2.35

- Bump upstream pins from 1.3.3 to 1.4.1: `hindsight-api-slim[local-llm,local-onnx]==1.4.1` (PyPI, uploaded 2026-12-22T13:39:18Z) and `@vectorize-io/hindsight-control-plane@1.4.1` (npm, gitHead 7dcd90e). GitHub release `v1.4.1` published 2026-12-22T14:01:13Z. No add-on config or runtime behavior changes; wait for `/health` after update.

## 1.2.34

- Bump upstream pins from 1.3.2 to 1.3.3: `hindsight-api-slim[local-llm,local-onnx]==1.3.3` (PyPI, uploaded 2026-12-18T14:33:06Z) and `@vectorize-io/hindsight-control-plane@1.3.3` (npm, gitHead b4d4232). GitHub API release metadata was not readable from this runtime (unauthenticated/redirected endpoint), but both package registries confirm 1.3.3. No add-on config or runtime behavior changes; wait for `/health` after update.


## 1.2.33

- Bump upstream pins from 1.3.1 to 1.3.2: `hindsight-api-slim[local-llm,local-onnx]==1.3.2` (PyPI, published 2026-12-10T16:59:03Z) and `@vectorize-io/hindsight-control-plane@1.3.2` (npm, gitHead a37f1f3). GitHub API release metadata was not readable from this runtime (unauthenticated rate/endpoint limit), but both package registries confirm 1.3.2. No add-on config or runtime behavior changes; wait for `/health` after update.

## 1.2.32

- Bump upstream pins from 1.3.0 to 1.3.1: `hindsight-api-slim[local-llm,local-onnx]==1.3.1` (PyPI) and `@vectorize-io/hindsight-control-plane@1.3.1` (npm). GitHub release `v1.3.1` published 2026-12-02T14:51:08Z. No add-on config or runtime behavior changes; wait for `/health` after update.

## 1.2.31

- Pin `openai<3` in the API venv. `hindsight-api-slim==1.3.0` only requires `openai>=1.66.0` and `litellm` allows `<4.0.0`, so a build made after 2026-11-30 resolved openai 3.x, which depends on `httpx2`. The openai client then rejects the `httpx.Timeout` object hindsight-api hands it: `TypeError: Invalid timeout: expected a number, None, a tuple or httpx2.Timeout, got <class 'httpx.Timeout'>`. `/etc/services.d/hindsight/run` crashed five times and s6 gave up, so the app installed but never served `/health` — the 1.2.28 image from 2026-11-29 was unaffected because it was built against openai 2.x. openai 2.54.0 is the newest 2.x release and depends on plain `httpx<1`. `httpx2` stays in the venv regardless, because `mcp`/`fastmcp` require it; that is harmless, so only the openai pin is enforced (the first attempt also asserted the absence of `httpx2` and failed its own build).

## 1.2.26

- Expose a dedicated consolidation-LLM route in expert mode: `consolidation_llm_provider`, `consolidation_llm_model`, `consolidation_llm_base_url` and `consolidation_llm_api_key` map to Hindsight 1.3.0's `HINDSIGHT_API_CONSOLIDATION_LLM_*` variables. Verified against the local 1.3.0 configuration reference and `hindsight_api/config.py` — each variable falls back to its normal `HINDSIGHT_API_LLM_*` counterpart when unset. All four options default to `""`, so an upgrade writes no new variable and keeps today's routing. `simple` mode resets them to empty, so a stored expert value cannot turn a local-only install into a remote caller. This is an operational throughput fix for the pending-consolidation backlog, not a recall/capture fix; the model recommendation must be measured on the real 52,758-character prompt (no measured model finished inside 240 s here, so no "fast" claim is made). Regression coverage: `test_source_defaults.py` checks the four empty defaults and schema types, and `test_continit_providers.py` covers present, partial, absent and simple-mode mapping (cases h–k). Upstream pins stay at 1.3.0.

## 1.2.25

- Bump both upstream pins from 1.2.3 to 1.3.0: `hindsight-api-slim[local-llm,local-onnx]` (PyPI) and `@vectorize-io/hindsight-control-plane` (npm). Compatibility was verified before bumping: npm 1.3.0 carries gitHead `937886199e0e…`, the upstream `Release v1.3.0` commit updates the Python packages and the Control Plane together, and both packages were published on 2026-11-24. The two extras used by this add-on still exist and no configuration key was removed or renamed. Upstream 1.3.0 ships migration work (PR #6825 fixes the migration search_path) and enables knowledge banks by default; allow extra time for the first start and wait for `/health`.
- Document the 2026-11-26 consolidation incident. Bank `hermes` had 1566 `consolidation_state=pending` memories and 314 consolidation operations (one still processing 8/1550 when inspected). This was not an add-on code defect: the `auto/best-fast` extraction alias on OmniRoute failed over through dead providers (502/404/400, 60–115 s per call) and consolidation calls on 14k-token prompts took 110–327 s, so the worker could not drain the queue. Fixed at runtime by routing extraction through a working `combo` alias and tightening the per-bank consolidation limits; no source change is needed for that fix. README and DOCS now describe the three diagnostic endpoints, how to tell a dead route from the earlier OmniRoute heap-503, safe `env_vars` / per-bank `{"updates":{...}}` mitigations, and why pending memories must not be deleted (consolidation regenerates observations from them).

## 1.2.24

- Fix the `llm_provider: custom` crash-loop: cont-init now maps `custom` to `openai` (the Hindsight API rejects `custom` with `ValueError: Invalid LLM provider`). `custom` requires a non-empty `llm_base_url`; without it the add-on fails fast with a clear error instead of crash-looping. Keyless custom endpoints get a fixed placeholder API key (`local`) because upstream `openai` refuses an empty key; a configured `llm_api_key` is passed through unchanged. `env_vars` can no longer override `HINDSIGHT_API_LLM_PROVIDER` (ignored with a warning), so the mapping cannot be undone. In `simple` mode everything still resolves to the local `llamacpp` stack. New regression suite `hindsight/tests/test_continit_providers.py` runs in the pre-push gate and CI.

## 1.2.23

- The GitHub regression workflow now runs the same four suites as the local pre-push hook, including the source-defaults guard. Docs clarify that `custom` is rejected by the Hindsight API and warn about the resulting crash-loop.
- Expose `llm_base_url` in the add-on Configuration tab with an empty default, so a custom LLM endpoint (Ollama / OpenAI-compatible gateway) can be set without hand-editing options. Its schema type is `str` (not optional), matching the default. Source defaults stay `simple`/local with no credentials; in `simple` mode the base URL is ignored.

## 1.2.22

- Documented the fact-extraction failure mode: a hosted LLM that returns `402 Insufficient Balance` / `429` silently stops **all** retains (fact extraction is mandatory). Added guidance to route `llm_provider: openrouter` + `llm_model: combo` through a local OpenAI-compatible gateway (e.g. OmniRoute), so extraction fails over across free providers instead of dying with one depleted upstream. Source defaults stay `simple`/local and contain no credentials; the routed config is a per-install runtime setting.

## 1.2.21

- Pin `hindsight-api-slim` to 1.2.3 so the built image matches `versions.json` and the control-plane pin; a daily version watch now opens a review task instead of silently drifting.

## 1.2.20

- Restore the bank-selector path rewrite (`^\/banks\/` → `^.*\/banks\/`). It was dropped with the JS literal rewrites in 1.2.19, so the bank dropdown could no longer recognize the selected bank under HA ingress.

## 1.2.19

- Ship the ingress double-prefix fix as a new image: the control plane now receives the runtime HA ingress base through `NEXT_PUBLIC_BASE_PATH` on `window.process.env`, so `withBasePath()` prefixes each API call exactly once. Removed the nginx `sub_filter` rules that injected the base into API path suffixes (`/memories-timeseries`, `/observations/scopes`, ...), which produced URLs like `/api/banks/<id>/<base>/memories-timeseries` and the `Client Error / HTTP 404` toast. HTML asset/link rewriting and the direct :9999 port are unchanged. (The fix was recorded under 1.2.18, but that image had already been built, so a version bump was required for Supervisor to offer the update.)

## 1.2.18

- Pin the Control Plane to `@vectorize-io/hindsight-control-plane` 1.2.3 to match hindsight-api 1.2.3, fixing UI/API version-mismatch 404s and empty Memories/Experience/Observations tabs
- Fix the "Client Error / HTTP 404" toast on bank pages behind HA ingress. JS string rewriting also matched API path suffixes, producing double-prefixed URLs such as `/api/banks/<id>/<ingress-base>/memories-timeseries`. The browser now receives the runtime base path through `NEXT_PUBLIC_BASE_PATH` on `window.process.env`, so `withBasePath()` prefixes every API call exactly once. Removed the fragile JS literal rewrites; HTML asset and link rewriting stays.

## 1.2.17

- Send no-store cache headers for the Control Plane so stale UI assets cannot survive an update

## 1.2.16

- Serve the dashboard on two ports: direct access on 9999 without rewriting, ingress on 9997 with path rewriting

## 1.2.15

- Force full page reloads for programmatic navigation too, so bank creation opens the new bank instead of a Next.js error

## 1.2.14

- Stop rewriting double-quoted route fragments that corrupted API URLs with duplicate ingress prefixes, fixing bank creation and bank pages

## 1.2.13

- Force full page loads for internal links so Next.js client routing does not break under ingress

## 1.2.12

- Rewrite the bank-selector path regex so a bank opens after clicking it in the sidebar


## 1.2.11

- Rewrite client-side navigation routes too, so clicking a bank opens it inside ingress
  instead of navigating to a Home Assistant 404

## 1.2.10

- Wrap the generated nginx config in `events`/`http` blocks so nginx actually starts

## 1.2.9

- Rewrite the Control Plane's root-absolute asset/API paths at runtime through nginx,
  using the ingress path from the Supervisor. Fixes broken images, assets and bank
  create/click in the Home Assistant sidebar
- Document the Hermes memory plugin in `local_external` mode in the README and addon docs

## 1.2.8

- Remove the leading slash from `ingress_entry` so the sidebar URL has no double slash
  and opens `/dashboard` directly

## 1.2.7

- Set `ingress_entry: /dashboard` so the sidebar panel opens the Control Plane directly
  instead of following the root 307 redirect into Home Assistant's main panel

## 1.2.6

- Add a `mode` switch. `simple` (default) ignores all provider/model options and uses
  the free local stack with automatic models; `expert` passes all options through for
  subscriptions, Ollama, or self-hosted models
- Document both modes in the README and addon docs

## 1.2.5

- Bind the Control Plane to `0.0.0.0` so Supervisor's port mapping and ingress can
  reach port 9999

## 1.2.4

- Add the official Hindsight icon as the addon icon (`icon.png`)
- Enable ingress so the Control Plane dashboard opens from the Home Assistant sidebar
  (`ingress_port: 9999`, `panel_title: Hindsight`)
- Add a watchdog health check on the API `/health` endpoint
- Link the official Hindsight project and credit Deepdelver in the description, README
  and addon docs

## 1.2.3

- Source the generated env with `set -a` so `hindsight-api` actually receives the
  LLM, embeddings and reranker settings instead of falling back to provider defaults
- Create the database and enable pgvector after PostgreSQL is accepting connections

## 1.2.2

- Make embeddings and reranker model selection automatic by default. `embeddings_model`
  and `reranker_model` now default to `auto`, which leaves the model id unset so
  Hindsight uses (and downloads) its own provider default. An explicit model id in the
  Configuration tab still overrides it
- Document how to opt into `hindsight-ai/hs-embed-1` and the re-embed requirement
  when switching models on an install that already holds memories

## 1.2.1

- Keep `next` in the control plane bundle and clean up stale PostgreSQL PID files on
  restart

## 1.2.0

- Zero-config local models: built-in llama.cpp LLM plus local ONNX embeddings and
  reranker, so no API key or external model server is needed with the defaults
- Fix the PostgreSQL user switch during cluster init

## 1.1.1

- Remove the `image:` key so the Supervisor builds locally from the Dockerfile;
  the referenced GHCR images do not exist and would make install fail.

## 1.1.0

- Add the Hindsight Control Plane as a separate, menu-selectable service
  (`control_plane` on/off, `control_plane_port` for its port)
- Install Node.js 22 and `@vectorize-io/hindsight-control-plane` from npm
- Bind the control plane as `localhost` with `--dns-result-order=ipv4first`,
  the workaround for the Next.js loopback redirect defect (#1926)
- Drop the invented `HINDSIGHT_API_MCP_LOCAL_BANK_ID`, `HINDSIGHT_API_CONTROL_PLANE_PORT`
  and `HINDSIGHT_API_DATA_DIR` variables — the bank is part of the MCP URL path
- Healthcheck now probes `/health`
- Start period raised to 180s for the first-run model and database setup

## 1.0.5

- Rebuild on the Debian base image (`hassio-addons/debian-base`) instead of Alpine
- Adopt the standard HAOS addon layout: S6 `cont-init.d` + `services.d`, `build.json`, `apparmor.txt`
- Add `env_vars` passthrough so any `HINDSIGHT_API_*` variable can be set from the UI
- Install PostgreSQL 15 and pgvector from the PGDG repository
- Install `hindsight-api-slim` into an isolated venv (no local ML models)
- Default embeddings to OpenAI `text-embedding-3-small`, reranker to `rrf`
- Secrets typed as `password` so the Supervisor masks them
- Healthcheck against the API port

## 1.0.4

- Correct `webui` port template (no `/tcp` suffix) and base image reference

## 1.0.3

- Switch to the slim image, external embeddings, `rrf` reranker

## 1.0.2

- Clean up `config.yaml` for Supervisor compatibility

## 1.0.1

- Add LLM, embeddings, reranker, MCP, worker and log-level options

## 1.0.0

- Initial release

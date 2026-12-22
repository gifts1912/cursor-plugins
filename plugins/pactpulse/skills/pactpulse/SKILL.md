---
name: pactpulse
description: Check 3-way API contract drift (Backend routes <-> OpenAPI 3.x <-> Frontend callers), run local .http/REST/SSE requests with secret masking, and spin up deterministic 127.0.0.1 OpenAPI mock servers with PactPulse.
---

# API Contract Drift & OpenAPI Mock · PactPulse

Use PactPulse whenever the user wants to:
1. Scan backend routes (Express, Fastify, Koa, Hono, Next.js, NestJS, Nitro, SvelteKit, FastAPI, Flask, Spring, Gin, Echo, Fiber, Chi, and Go net/http) and frontend callers (`fetch`, `axios`) via `pactpulse_scan_endpoints`.
2. Detect 3-way contract drift across Backend, OpenAPI 3.x / Swagger 2.0 (`JSON`/`YAML`), and Frontend callers via `pactpulse_check_drift` — catching `MISSING_BACKEND_ROUTE`, `UNDOCUMENTED_ROUTE`, `METHOD_MISMATCH`, `FIELD_CASING_DRIFT` (`user_id` vs `userId`), `MISSING_REQUIRED_PARAM`, `RESPONSE_FIELD_DRIFT`, and `UNHANDLED_ERROR_STATUS`.
3. Execute `.http` text, pasted cURL commands, REST calls, or SSE streams locally with automatic `Authorization` / `x-api-key` secret masking via `pactpulse_send_request`.
4. Start, stop, inspect, or preview a deterministic `127.0.0.1` OpenAPI mock server via `pactpulse_manage_mock`.
5. Open the local PactPulse Studio UI via `pactpulse_open`.

## Pro & Error Handling

- Scanning, drift checks, requests, history and mock previews are free and unlimited, without sign-in. So are the built-in example (`demo: true`) and `stop` / `status`.
- Starting a mock server of the user's own API or of recorded responses needs Pro (¥19.9 lifetime (7-day full refund) in mainland China, $5 lifetime (7-day full refund) elsewhere). Say so before planning work around a running mock; previewing responses with `action: "preview"` is free. If the tool answers that Pro is needed, nothing was started: tell the user the price it states and that `pactpulse_open` opens the Studio where they buy or sign in, and stop without attempting manual workarounds.
- `Note:` lines in the brief state assumptions (which OpenAPI file was used, prefixes that were lined up, calls left out). Repeat the relevant ones when you report the result.
- Use `<pactpulse_brief>` output to fix exact `file:line` contract mismatches directly.

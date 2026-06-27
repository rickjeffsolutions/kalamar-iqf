# KalamarIQF REST API Reference

> **v2.3.1** — *last updated 2026-06-14 by me, Søren, at some ungodly hour*
> NOTE: v2.2.x endpoints are still live but Dmitri said we're deprecating custody/v2 by Q3. I'll believe it when I see it.

---

## Overview

Three services. Three ports. Don't mix them up again like you did in staging last month.

| Service | Base URL | Port |
|---|---|---|
| Custody | `/api/custody/v3` | 8741 |
| Certificate Generator | `/api/certgen/v1` | 8742 |
| Species Classification | `/api/species/v2` | 8743 |

Auth is Bearer token on all of them. Token comes from `/auth/token` — see the auth service docs (TODO: write those, been saying this since March). If you get 403 on species classification, it's probably because your vessel profile doesn't have `PELAGIC_WRITE` scope. Ask Fatima.

Base URL for production: `https://api.kalamar-iqf.io`
Staging: `https://staging.kalamar-iqf.io` — **do not run load tests here**, Nikolaj will find out

<!-- TODO: add the Canary Islands proxy endpoint once CR-2291 is resolved -->

---

## Authentication

```
POST /auth/token
```

**Request body:**

```json
{
  "client_id": "your_vessel_mmsi",
  "client_secret": "...",
  "grant_type": "client_credentials",
  "scope": "custody:read custody:write certgen:write species:read"
}
```

**Response:**

```json
{
  "access_token": "eyJhb...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "custody:read custody:write certgen:write species:read"
}
```

Tokens expire in 1 hour. Refresh before they expire — the certificate generator will silently fail with a 200 if your token is stale, which is a known bug (#441, nobody wants to touch it). Set up a cron to rotate every 50 minutes and don't think about it.

---

## Custody Service

Handles chain-of-custody records from catch event through blast freeze through transfer. The EU wants an unbroken log or they will literally turn your vessel away. This is not hypothetical. It happened to the *Merel van Hoorn* in February.

---

### POST /api/custody/v3/events

Record a custody event. This is the main one you'll be calling.

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
X-Vessel-MMSI: 123456789
```

**Request body:**

```json
{
  "event_type": "BLAST_FREEZE_START" | "BLAST_FREEZE_END" | "TRANSFER" | "CATCH" | "OFFLOAD",
  "timestamp_utc": "2026-06-14T02:17:43Z",
  "hold_id": "H03",
  "species_code": "ILX",
  "mass_kg": 4820.5,
  "temp_celsius": -18.4,
  "position": {
    "lat": 46.3312,
    "lon": -9.7821
  },
  "operator_id": "crew_072",
  "metadata": {}
}
```

`temp_celsius` is required for `BLAST_FREEZE_START` and `BLAST_FREEZE_END`. The acceptable range is **−18°C to −60°C**. If you send something outside that range the service returns 422 with `TEMP_OUT_OF_COMPLIANCE`. Do NOT send values from a faulty sensor just to make it pass — Bartosz hardcoded a secondary validation that cross-checks against the hold ambient sensor and it will catch you.

**Response 201:**

```json
{
  "event_id": "evt_9f3a2c1b-...",
  "custody_chain_id": "chain_4d8e...",
  "sequence_number": 47,
  "accepted_at": "2026-06-14T02:17:44.312Z",
  "warnings": []
}
```

`warnings` will contain things like `TEMP_MARGINAL` (within 2°C of threshold) or `POSITION_STALE` (GPS hasn't updated in >15 min). Warnings don't block but they show up on the certificate and inspectors notice.

**Response 422:**

```json
{
  "error": "TEMP_OUT_OF_COMPLIANCE",
  "detail": "temp_celsius -16.1 exceeds maximum variance of 2°C from target −18°C",
  "event_rejected": true
}
```

---

### GET /api/custody/v3/chains/{chain_id}

Get the full custody chain for a given ID.

```
GET /api/custody/v3/chains/chain_4d8e...
```

**Response 200:**

```json
{
  "chain_id": "chain_4d8e...",
  "vessel_mmsi": "123456789",
  "vessel_name": "Atlántico Sur III",
  "status": "OPEN" | "CLOSED" | "FLAGGED",
  "events": [ ... ],
  "compliance_score": 0.97,
  "opened_at": "2026-06-12T08:44:00Z",
  "closed_at": null
}
```

`compliance_score` is a float 0–1. Anything below 0.85 and the certgen service will refuse to issue. The formula is... somewhere in the codebase. JIRA-8827. I've been meaning to document it.

<!-- honestly the score formula is embarrassing, remind me to rewrite it before anyone audits -->

---

### GET /api/custody/v3/chains?vessel_mmsi={mmsi}&since={iso8601}&status={status}

List chains for a vessel. All params optional but you probably want `since` or you'll get back three years of records and timeout.

Max page size is 100. Use `?page=2` etc. No cursor pagination yet — #388, on the backlog.

---

### PATCH /api/custody/v3/chains/{chain_id}/close

Closes a chain. After this no more events can be appended. Do this before requesting a certificate or certgen will throw a `CHAIN_NOT_CLOSED` error that is somehow both accurate and unhelpful.

**Request body:**

```json
{
  "closed_by": "crew_id or system",
  "reason": "OFFLOAD_COMPLETE"
}
```

---

### DELETE /api/custody/v3/events/{event_id}

Soft-deletes an event. Marks it as `RETRACTED`. The event stays in the chain for audit purposes — it just doesn't count toward compliance scoring. You need `custody:admin` scope for this. If you're using it a lot, something is wrong upstream.

<!-- Javier used this 41 times in one day in April. We had a talk. -->

---

## Certificate Generation Service

Takes a closed custody chain and generates an EU Catch Certificate (ECC) compatible with IUU Regulation 1005/2008. Outputs PDF and machine-readable JSON. The JSON variant is what port inspection systems actually consume; the PDF is for when someone prints it out and hands it to a guy on a dock.

---

### POST /api/certgen/v1/certificates

**Request body:**

```json
{
  "chain_id": "chain_4d8e...",
  "certificate_type": "ECC" | "ECC_PROCESSING" | "REEXPORT",
  "destination_country": "NL",
  "exporter": {
    "name": "Pesqueira Atlántico S.L.",
    "address": "Calle del Puerto 14, Vigo, España",
    "eori": "ES123456789012",
    "contact_email": "ops@pesqueira-atlantico.es"
  },
  "language": "en" | "nl" | "fr" | "es" | "pt",
  "output_formats": ["pdf", "json"]
}
```

`destination_country` is ISO 3166-1 alpha-2. We only validate against our list of countries that participate in EU catch cert validation — there are 34 of them. If you pass one we don't know about you get `DESTINATION_NOT_SUPPORTED`. Full list is in `certgen/config/supported_destinations.json` in the repo.

**Response 202** (async — certificate generation is not instant):

```json
{
  "certificate_request_id": "creq_7b2f...",
  "status": "QUEUED",
  "estimated_completion_seconds": 12,
  "poll_url": "/api/certgen/v1/certificates/creq_7b2f.../status"
}
```

Poll the status URL. When `status` is `COMPLETE` the response includes download URLs. They expire in 6 hours — download and store them yourself, we don't archive them forever. I think the retention is 72h but don't quote me on that, ask Fatima.

---

### GET /api/certgen/v1/certificates/{request_id}/status

```json
{
  "certificate_request_id": "creq_7b2f...",
  "status": "QUEUED" | "PROCESSING" | "COMPLETE" | "FAILED",
  "created_at": "...",
  "completed_at": "...",
  "error": null,
  "downloads": {
    "pdf": "https://cdn.kalamar-iqf.io/certs/creq_7b2f.../certificate.pdf?sig=...",
    "json": "https://cdn.kalamar-iqf.io/certs/creq_7b2f.../certificate.json?sig=..."
  }
}
```

If `status` is `FAILED`, `error` will have a code and a description. Common ones:

| Error code | Meaning |
|---|---|
| `CHAIN_NOT_CLOSED` | You forgot to close the chain first |
| `COMPLIANCE_SCORE_TOO_LOW` | Chain score < 0.85, no cert for you |
| `SPECIES_UNVERIFIED` | Classification confidence below threshold (see species service) |
| `MISSING_CATCH_EVENT` | Chain has no CATCH event, 어떻게 잡았냐고 |
| `EORI_INVALID` | EORI format wrong or not recognized — double-check the format |

---

### GET /api/certgen/v1/certificates?chain_id={chain_id}

Check if a cert already exists for a chain before you try to generate a new one. Returns list of previous certificate requests for that chain. If one is `COMPLETE` and recent, maybe you don't need a new one. The EU systems accept certs up to 90 days old for processed product.

---

## Species Classification Service

This one is the weird one. It takes acoustic signature data or sensor telemetry from the hold and tries to confirm species. The EU has been cracking down on IUU mislabeling — *Dosidicus gigas* labeled as *Illex argentinus* is exactly the kind of thing that gets a vessel blacklisted.

Current supported target species:

- `ILX` — *Illex argentinus* (Argentine shortfin squid)  
- `DGX` — *Dosidicus gigas* (Humboldt squid)  
- `TDX` — *Todarodes sagittatus* (European flying squid)  
- `OVX` — *Ommastrephes bartramii* (neon flying squid)

More coming. We were going to add *Sthenoteuthis oualaniensis* by now but the training data from the Pacific fleets is a mess. ETA: vielleicht Q4, vielleicht nie.

---

### POST /api/species/v2/classify

Submit a classification job.

**Request body:**

```json
{
  "vessel_mmsi": "123456789",
  "hold_id": "H03",
  "session_id": "sess_unique_per_haul",
  "input_type": "ACOUSTIC_SIGNATURE" | "MORPHOMETRIC" | "COMBINED",
  "data": {
    "acoustic": {
      "frequency_hz": [...],
      "amplitude_db": [...],
      "sample_rate": 44100,
      "duration_ms": 3000
    },
    "morphometric": {
      "mantle_length_mm": 312,
      "fin_width_ratio": 0.41,
      "tentacle_club_width_mm": 8.2
    }
  },
  "expected_species": "ILX"
}
```

`expected_species` is optional but if you provide it and the classifier disagrees with high confidence, you'll get a `SPECIES_CONFLICT` warning instead of just a result. Include it. The certgen service takes it into account.

For `ACOUSTIC_SIGNATURE` mode you need at minimum 2 seconds of signal at ≥22050 Hz sample rate. Anything below that and it'll return `SIGNAL_INSUFFICIENT`. The 847ms minimum I mentioned in the Slack thread was wrong — I was looking at the old v1 spec. v2 is 2000ms. Sorry.

**Response 202:**

```json
{
  "classification_id": "cls_3e9a...",
  "status": "PROCESSING",
  "poll_url": "/api/species/v2/classify/cls_3e9a.../result"
}
```

Usually done in under 3 seconds. Occasionally spikes to 15s under load — we need to look at the inference queue (TODO: ask Dmitri about the GPU scheduling, been blocked since April 2nd).

---

### GET /api/species/v2/classify/{classification_id}/result

```json
{
  "classification_id": "cls_3e9a...",
  "status": "COMPLETE",
  "result": {
    "species_code": "ILX",
    "species_name": "Illex argentinus",
    "confidence": 0.943,
    "confidence_band": "HIGH",
    "alternatives": [
      { "species_code": "DGX", "confidence": 0.041 },
      { "species_code": "TDX", "confidence": 0.016 }
    ],
    "method_used": "COMBINED",
    "warnings": [],
    "certifiable": true
  },
  "processing_time_ms": 2841
}
```

`confidence_band` values:
- `HIGH` ≥ 0.92 → `certifiable: true`, no questions asked
- `MEDIUM` 0.75–0.91 → `certifiable: true` but certgen adds a flag and a human-readable note on the certificate
- `LOW` 0.50–0.74 → `certifiable: false`, you need a manual review
- `INCONCLUSIVE` < 0.50 → `certifiable: false`, something is wrong with your sensors or your catch

If `certifiable: false` the certificate generation will fail with `SPECIES_UNVERIFIED`. You need to either fix your sensor data and resubmit or go through manual override (contact ops@kalamar-iqf.io, they are not happy about it but they'll do it).

---

### GET /api/species/v2/classify?session_id={session_id}

Get all classification results for a session. Useful for hauls where you're processing multiple holds simultaneously.

---

### GET /api/species/v2/supported

Returns the list of supported species and current model versions. Use this to check if a species code is valid before submitting — don't hardcode the species list, it changes.

```json
{
  "species": [
    {
      "code": "ILX",
      "name": "Illex argentinus",
      "model_version": "2.1.4",
      "model_updated": "2026-04-18"
    },
    ...
  ]
}
```

---

## Error Format

All errors follow the same structure:

```json
{
  "error": "ERROR_CODE",
  "detail": "human readable explanation",
  "request_id": "req_...",
  "timestamp": "2026-06-14T02:17:44Z"
}
```

Always log the `request_id`. When you open a support ticket without one I have to dig through Datadog and it makes me tired.

Common HTTP status codes:

| Status | Meaning |
|---|---|
| 400 | Bad request — malformed JSON or missing required field |
| 401 | Not authenticated — check your token |
| 403 | Not authorized — wrong scopes |
| 404 | Resource not found |
| 409 | Conflict — usually means you're trying to reopen a closed chain |
| 422 | Validation error — request was understood but values are wrong |
| 429 | Rate limited — see below |
| 500 | Our problem. Sorry. Please do include the request_id when you report it |
| 503 | Service temporarily unavailable — usually a deploy, check status.kalamar-iqf.io |

---

## Rate Limits

| Service | Limit |
|---|---|
| Custody events | 120 req/min per vessel |
| Certificate generation | 10 req/min per vessel |
| Species classification | 30 req/min per vessel |

If you hit 429, back off exponentially. Don't just hammer it. The retry-after header tells you how many seconds to wait.

The custody event limit feels low I know. The vessel onboard systems batch events and we designed for that. If you're hitting 429 on custody events you're probably not batching. Events can be batched up to 50 per request using the bulk endpoint — see below.

---

### POST /api/custody/v3/events/bulk

Same as the single event endpoint but `body` is an array of up to 50 events. They're processed in order and the response is an array of per-event results. If one fails the others still process — there's no transaction rollback. This was a deliberate choice and also kind of a mistake but changing it now would break everything.

```json
[
  { ... event 1 ... },
  { ... event 2 ... }
]
```

Response is array of individual event results, same shape as single POST but ordered. Failed events have `"accepted": false` and an `error` field.

---

## Webhooks

Instead of polling certificate status and classification results, you can register a webhook.

```
POST /api/certgen/v1/webhooks
POST /api/species/v2/webhooks
```

```json
{
  "url": "https://your-system/callback",
  "secret": "your_hmac_secret_for_signature_verification",
  "events": ["certificate.complete", "certificate.failed"]
}
```

We sign the payload with HMAC-SHA256 using your secret and put the signature in `X-KalamarIQF-Signature`. Verify it. Unverified webhooks are how bad things happen.

<!-- TODO: document the species webhook events, I know there are three of them but can't remember the exact names right now, check webhook.go -->

---

## SDK

There's a Python SDK in a separate repo (`kalamar-iqf-python-sdk`). It wraps all of this. I wrote it in one sitting and it shows. But it works, mostly. The Go SDK is still — *gestures vaguely* — in progress.

---

## Changelog

**v2.3.1** (2026-06-14) — fixed a bug where PATCH /chains/.../close was returning 200 instead of 204. Technically a breaking change but nobody was checking the status code apparently so.

**v2.3.0** (2026-05-29) — added `REEXPORT` certificate type. Added bulk events endpoint. Species classification confidence band `MEDIUM` now allows cert generation (previously it blocked).

**v2.2.x** — deprecated, will be removed Q3 2026 allegedly

**v2.1.0** (2026-02-01) — species service v2, acoustic signatures now supported

---

*¿Preguntas? Slack #kalamar-dev o mándame un mensaje directo. No me mandes email, nunca reviso el email.*
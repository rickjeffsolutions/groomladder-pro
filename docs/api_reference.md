# GroomLadder Pro — API Reference

**Last updated:** 2025-11-03 (theoretically — Reina keeps changing endpoints without telling me)
**Base URL:** `https://api.groomladder.pro/v2`
**Auth:** Bearer token in header. Yes it has to be v2. No, v1 doesn't work anymore, I'm sorry, stop emailing me.

---

## Authentication

All routes require `Authorization: Bearer <token>` unless marked public.

Get your token from the dashboard under Settings → API Access. Tokens expire after 90 days. No refresh tokens yet — see JIRA-2291, blocked since August.

```
Authorization: Bearer gl_prod_7tRxK9mWqP2nB4vL8dA3cE6fH0jI5yU1oS
```

---

## Brackets

### GET /brackets

Returns all active competition brackets. Paginated. Default page size 25 because Pavel thought 50 would "stress the DB" which, okay, maybe he was right after the November incident.

**Query params:**
- `breed_group` — filter by AKC group (Sporting, Herding, etc.)
- `status` — `pending`, `open`, `locked`, `complete`
- `page` — integer, 1-indexed (I know, I know)
- `per_page` — max 100

```bash
curl -s -X GET "https://api.groomladder.pro/v2/brackets?breed_group=Herding&status=open" \
  -H "Authorization: Bearer gl_prod_7tRxK9mWqP2nB4vL8dA3cE6fH0jI5yU1oS" \
  | jq .
```

**Response:**
```json
{
  "brackets": [
    {
      "id": "brk_01hxkr8m3p",
      "name": "Pacific NW Regional — Herding",
      "breed_group": "Herding",
      "status": "open",
      "entry_count": 47,
      "max_entries": 64,
      "closes_at": "2025-12-01T23:59:00Z",
      "created_by": "judge_reina_voss"
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 25,
    "total": 3
  }
}
```

---

### POST /brackets

Create a new bracket. Only users with role `organizer` or `admin` can do this. If you get a 403 it's not a bug, talk to whoever manages your org.

**Body (application/json):**
```json
{
  "name": "string, required",
  "breed_group": "string, required — must match AKC group exactly, case sensitive, yes really",
  "max_entries": "integer, required, must be power of 2 (8/16/32/64/128)",
  "closes_at": "ISO8601 datetime, required",
  "scoring_schema": "standard|modified_westminster|custom",
  "notes": "string, optional"
}
```

```bash
curl -s -X POST "https://api.groomladder.pro/v2/brackets" \
  -H "Authorization: Bearer gl_prod_7tRxK9mWqP2nB4vL8dA3cE6fH0jI5yU1oS" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Pacific NW Regional — Toy Group",
    "breed_group": "Toy",
    "max_entries": 32,
    "closes_at": "2025-12-15T23:59:00Z",
    "scoring_schema": "standard"
  }' | jq .
```

**Response 201:**
```json
{
  "id": "brk_01hxkr9z4q",
  "name": "Pacific NW Regional — Toy Group",
  "status": "pending",
  "created_at": "2025-11-03T02:14:37Z"
}
```

**Errors:**
- `400` — invalid breed_group or max_entries not a power of 2
- `403` — insufficient role
- `409` — bracket with that name already exists in the same season (yeah this validation is stricter than you'd expect, CR-2291)

---

### GET /brackets/:id

Get one bracket. Pretty straightforward. The `seedings` array is only populated once bracket is `locked`.

```bash
curl -s "https://api.groomladder.pro/v2/brackets/brk_01hxkr8m3p" \
  -H "Authorization: Bearer gl_prod_7tRxK9mWqP2nB4vL8dA3cE6fH0jI5yU1oS" \
  | jq .
```

---

### PATCH /brackets/:id/lock

Locks the bracket and generates seedings. **This is irreversible.** I mean it. We lost two regional qualifiers last season because someone thought they could unlock it. You cannot unlock it. Ask Dmitri if you want the SQL migration to manually fix it and he will say no.

```bash
curl -s -X PATCH "https://api.groomladder.pro/v2/brackets/brk_01hxkr8m3p/lock" \
  -H "Authorization: Bearer gl_prod_7tRxK9mWqP2nB4vL8dA3cE6fH0jI5yU1oS"
```

Response includes seedings array with `entry_id`, `seed`, and `region` fields.

---

## Scheduling

### GET /schedule

Returns the full event schedule. This one's public (no auth needed) because we embedded it in the venue website and nobody wants to deal with CORS headers for a token flow. Don't abuse it.

```bash
curl -s "https://api.groomladder.pro/v2/schedule?bracket_id=brk_01hxkr8m3p&date=2025-12-20"
```

**Query params:**
- `bracket_id` — filter to one bracket
- `date` — YYYY-MM-DD, returns matches scheduled for that day
- `ring` — ring number (1-12)
- `tz` — IANA timezone string, defaults to `America/Los_Angeles` because that's where we are, sorry everyone else

**Response:**
```json
{
  "schedule": [
    {
      "match_id": "mch_04p2xv7",
      "ring": 3,
      "scheduled_start": "2025-12-20T09:00:00",
      "estimated_duration_min": 45,
      "entries": ["ent_a3k1", "ent_b9r2"],
      "judge_id": "judge_reina_voss",
      "breed": "Pembroke Welsh Corgi"
    }
  ]
}
```

### POST /schedule/generate

Auto-generates a schedule for a locked bracket. Uses our constraint solver that took me three weeks and I'm still not totally sure it's correct for brackets with byes. It works though. Mostly. Run this and then manually check ring 1 on day 1 because something weird happens there sometimes. TODO: figure out why before nationals.

```bash
curl -s -X POST "https://api.groomladder.pro/v2/schedule/generate" \
  -H "Authorization: Bearer gl_prod_7tRxK9mWqP2nB4vL8dA3cE6fH0jI5yU1oS" \
  -H "Content-Type: application/json" \
  -d '{
    "bracket_id": "brk_01hxkr8m3p",
    "venue_id": "vnue_portland_expo",
    "start_date": "2025-12-20",
    "end_date": "2025-12-21",
    "rings_available": 6,
    "break_between_matches_min": 15
  }' | jq .
```

This is async. You get back a `job_id`. Poll `/schedule/jobs/:job_id` until status is `complete` or `failed`. Usually takes 8-20 seconds. Don't retry before 10s, the solver needs time.

```bash
# poll for completion
curl -s "https://api.groomladder.pro/v2/schedule/jobs/job_8x3mv" \
  -H "Authorization: Bearer gl_prod_7tRxK9mWqP2nB4vL8dA3cE6fH0jI5yU1oS" | jq .status
```

---

## Certifications

### GET /certifications

List certifications for entries or handlers. I added handler-level cert tracking in v2.1 after nationals told us our data was "inadequate" — Fatima knows the backstory.

**Query params:**
- `handler_id` — filter by handler
- `entry_id` — filter by entry
- `cert_type` — `grooming_level_1` through `grooming_level_5`, `breed_specialist`, `junior_handler`, `apprentice_judge`
- `status` — `active`, `expired`, `pending_renewal`
- `expiring_before` — ISO date, useful for sending renewal reminders (yes we do this manually, yes it's bad, #441)

```bash
curl -s "https://api.groomladder.pro/v2/certifications?handler_id=hdl_m3v9px&status=active" \
  -H "Authorization: Bearer gl_prod_7tRxK9mWqP2nB4vL8dA3cE6fH0jI5yU1oS" | jq .
```

**Response:**
```json
{
  "certifications": [
    {
      "id": "cert_0029xkr",
      "handler_id": "hdl_m3v9px",
      "cert_type": "grooming_level_3",
      "issued_at": "2024-03-15",
      "expires_at": "2026-03-15",
      "issuing_body": "NACA",
      "status": "active",
      "document_url": "https://cdn.groomladder.pro/certs/cert_0029xkr.pdf"
    }
  ]
}
```

### POST /certifications

Submit a new certification. Requires `admin` or the handler to be submitting their own cert. The PDF gets uploaded separately via the `/certifications/:id/document` endpoint — don't try to base64 encode it in the body, we tried, it was a nightmare, max size 500kb just get a scanner that doesn't produce 8MB files.

```bash
curl -s -X POST "https://api.groomladder.pro/v2/certifications" \
  -H "Authorization: Bearer gl_prod_7tRxK9mWqP2nB4vL8dA3cE6fH0jI5yU1oS" \
  -H "Content-Type: application/json" \
  -d '{
    "handler_id": "hdl_m3v9px",
    "cert_type": "grooming_level_3",
    "issued_at": "2025-10-01",
    "expires_at": "2027-10-01",
    "issuing_body": "NACA",
    "cert_number": "NACA-2025-39471"
  }'
```

### PUT /certifications/:id/document

Upload the PDF. Multipart form, field name `document`. Accepted MIME types: `application/pdf` only. We had `image/jpeg` for about a week and it caused so many problems.

```bash
curl -s -X PUT "https://api.groomladder.pro/v2/certifications/cert_0029xkr/document" \
  -H "Authorization: Bearer gl_prod_7tRxK9mWqP2nB4vL8dA3cE6fH0jI5yU1oS" \
  -F "document=@/path/to/cert.pdf"
```

---

## Packet Generation

Show packets. The bane of my existence. Generates the full competitor info packet — breed standard sheets, ring assignments, schedule, cert summaries. Used to be a Google Doc template. Now it's this. Debatable if this was progress.

### POST /packets/generate

```bash
curl -s -X POST "https://api.groomladder.pro/v2/packets/generate" \
  -H "Authorization: Bearer gl_prod_7tRxK9mWqP2nB4vL8dA3cE6fH0jI5yU1oS" \
  -H "Content-Type: application/json" \
  -d '{
    "bracket_id": "brk_01hxkr8m3p",
    "recipient_type": "all_entries",
    "include_sections": ["schedule", "ring_assignments", "breed_standards", "certifications", "judge_bios"],
    "format": "pdf",
    "delivery": "email"
  }' | jq .
```

`recipient_type` can be `all_entries`, `single_entry` (requires `entry_id`), or `judges_only`.

`include_sections` — any subset of the above. `breed_standards` pulls from our standards DB which is sometimes wrong for rare breeds, Reina is the one who edits those, ask her.

`format` — `pdf` or `zip_pdf` (one PDF per entry, zipped). `html` theoretically supported, don't use it, the CSS is broken on Firefox.

`delivery` — `email` (sends to handler on file), `download_url` (returns a signed S3 URL, expires 72h). If you want both, call it twice, I didn't build multi-delivery. TODO someday.

**Response (async, same job pattern):**
```json
{
  "job_id": "job_pk93vw",
  "status": "queued",
  "estimated_completion_sec": 45,
  "poll_url": "https://api.groomladder.pro/v2/packets/jobs/job_pk93vw"
}
```

When the job completes and delivery was `download_url`:

```json
{
  "job_id": "job_pk93vw",
  "status": "complete",
  "result": {
    "download_url": "https://glpro-packets.s3.us-west-2.amazonaws.com/job_pk93vw/packet_brk01hxkr8m3p.zip?X-Amz-Signature=...",
    "expires_at": "2025-11-06T02:14:37Z",
    "file_size_bytes": 2847392,
    "entry_count": 47
  }
}
```

### GET /packets/jobs/:job_id

```bash
curl -s "https://api.groomladder.pro/v2/packets/jobs/job_pk93vw" \
  -H "Authorization: Bearer gl_prod_7tRxK9mWqP2nB4vL8dA3cE6fH0jI5yU1oS" | jq .
```

---

## Errors

Standard HTTP codes. Error bodies always look like:

```json
{
  "error": {
    "code": "BRACKET_NOT_FOUND",
    "message": "No bracket with id brk_xxxxxxxx",
    "request_id": "req_9xkpv3mb"
  }
}
```

Include `request_id` if you're emailing about a bug. Without it I have to dig through Datadog for 20 minutes and I will be passive aggressive about it.

Common codes:
- `BRACKET_NOT_FOUND` / `ENTRY_NOT_FOUND` / `HANDLER_NOT_FOUND`
- `BRACKET_LOCKED` — you tried to modify a locked bracket
- `BRACKET_NOT_LOCKED` — you tried to generate a schedule for an unlocked bracket
- `INVALID_BREED_GROUP` — see the breed group list in `/v2/meta/breed_groups`
- `ENTRY_LIMIT_REACHED` — bracket is full
- `CERT_ALREADY_EXISTS` — duplicate cert number for that handler
- `INSUFFICIENT_ROLE` — you're not allowed
- `RATE_LIMITED` — 120 req/min per token, don't hammer the schedule generator

---

## Rate Limits

120 requests/minute per API token. Packet generation jobs count as 1 request to start, not per entry. The schedule generator is also 1 request. If you're building a dashboard that polls `/schedule` frequently, please add jitter, I can see your traffic in Datadog and it looks like a DDoS.

---

## Versioning

We're on v2. v1 still technically exists but I stopped backporting fixes in September. If something's broken in v1 the answer is migrate to v2. The changelog is in `/docs/changelog.md` and is only partially accurate.

v3 is planned. Probably Q2 next year. Will have WebSocket support for live scoring updates. Don't quote me on that timeline.

---

*질문 있으면 Slack의 #groomladder-api 채널로 — email is slow and I miss things*
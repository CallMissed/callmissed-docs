---
title: "Pre-recorded calls"
description: "Play a recorded or typed script on outbound calls, with keypress options, an optional AI takeover when the person speaks, per-contact placeholders, and ₹2 a minute pricing."
slug: "prerecorded-calls"
breadcrumb: "Numbers (PSTN)"
---

# Pre-recorded calls

Play a recorded or typed script on outbound calls, with keypress options, an optional AI takeover when the person speaks, per-contact placeholders, and ₹2 a minute pricing.

## Overview

A **pre-recorded call** plays a script you prepared instead of opening with a conversation. Use it for reminders, notices and announcements sent to a long list.

There are two modes. You choose one per [campaign](/docs/voice-campaigns), or per single call placed with [`POST /api/v1/telephony/calls`](/docs/telephony-api):

| `call_mode` | What happens on the call |
| --- | --- |
| `ai` (default) | Your voice agent holds a conversation, as before |
| `prerecorded` | The script plays and the person can press keys. No AI runs on the call |
| `prerecorded_ai` | The script plays. If the person speaks, or presses the talk key, the script stops and the campaign's voice agent takes over. The agent is told what the script said |

**Script sources.** A script is either typed text spoken in the voice you choose, or a recording you upload (WAV or MP3). Typed text can carry per-contact placeholders such as `{name}` and `{due_date}`.

**Authentication.** Every endpoint accepts a **JWT** or an **API key** (`Authorization: Bearer cm_<key>`). Reading scripts needs `telephony:read`. Creating, changing, uploading and previewing a typed script need `telephony:write` (from the dashboard, an owner or admin).

## Pricing

A pre-recorded call costs **₹2 a minute**, plus the usual phone-carrier charge for the call. It is billed per second, with a 30-second minimum per call.

| Part of the call | Rate |
| --- | --- |
| The recorded part (the whole call in `prerecorded` mode) | ₹2 a minute |
| After an AI takeover (`prerecorded_ai`) | Your agent's own rate from that second: its [plan](/docs/voice-tiers) rate, or its metered components plus the ₹1 a minute platform fee |

The 30-second minimum applies once per call, to the recorded part. A call taken over at 10 seconds that ends at 20 seconds bills 20 seconds at ₹2 a minute and 10 seconds at the agent's rate.

**Speaking a typed script is included.** Turning a typed script into speech is part of the ₹2 a minute price: it is never charged separately, for calls or for previews. Each distinct wording is turned into speech once and reused, so a script with no placeholders is spoken once in total, and a script with placeholders once per distinct set of values (two contacts with the same name and due date share one recording).

## Scripts

**Base path:** `https://api.callmissed.com/api/v1/call-scripts`

| Endpoint | Scope | What it does |
| --- | --- | --- |
| `GET /` | `telephony:read` | List your scripts, newest first (`limit` 1–100, `offset`) |
| `POST /` | `telephony:write` | Create a typed script |
| `GET /{script_id}` | `telephony:read` | Read one script |
| `PATCH /{script_id}` | `telephony:write` | Change `name`, `text`, `voice` or `language` |
| `DELETE /{script_id}` | `telephony:write` | Delete the script and its audio (`409` while a scheduled, running or paused campaign uses it) |
| `POST /{script_id}/audio` | `telephony:write` | Upload a recording (`multipart/form-data`, field `file`) |
| `POST /{script_id}/preview` | `telephony:write` (`telephony:read` for an uploaded recording) | Hear the script as a call would play it |

### Create a typed script

```bash
curl -X POST https://api.callmissed.com/api/v1/call-scripts \
  -H "Authorization: Bearer cm_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Payment reminder",
    "text": "Hello {name}, this is a reminder that your payment is due on {due_date}. Press 1 to speak to our team, press 2 to stop these calls, or press 9 to hear this again.",
    "voice": "priya",
    "language": "en-IN"
  }'
```

```json
{
  "id": "0b6c...",
  "name": "Payment reminder",
  "source": "text",
  "text": "Hello {name}, this is a reminder ...",
  "voice": "priya",
  "language": "en-IN",
  "placeholders": ["name", "due_date"],
  "audio_seconds": null,
  "audio_state": "pending",
  "created_at": "2026-12-10T09:00:00Z",
  "updated_at": "2026-12-10T09:00:00Z"
}
```

`text` holds up to 2,500 characters, including after the placeholders are filled. A placeholder is a name in braces, `{due_date}` or `{{due_date}}`. `audio_state` is `ready` (a recording is uploaded), `pending` (typed: spoken on first use) or `empty` (nothing to play yet).

### Upload a recording

```bash
curl -X POST https://api.callmissed.com/api/v1/call-scripts/0b6c.../audio \
  -H "Authorization: Bearer cm_your_api_key" \
  -F "file=@reminder.mp3"
```

The file must really be a WAV or MP3 (its contents are checked, not its name), at most 10 MB and between 1 and 300 seconds long. Otherwise the upload returns `422`, or `413` when it is too large. After an upload the script's `source` is `upload` and its `audio_seconds` is the measured length. Any `text` you keep on an uploaded script is used only to tell the AI what the recording says, in `prerecorded_ai` mode.

### Preview

`POST /{script_id}/preview` with sample values returns a link, valid for 15 minutes, to the audio a call would play:

```bash
curl -X POST https://api.callmissed.com/api/v1/call-scripts/0b6c.../preview \
  -H "Authorization: Bearer cm_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{"variables": {"name": "Asha", "due_date": "12 January"}}'
```

```json
{ "url": "https://...", "text": "Hello Asha, this is a reminder that your payment is due on 12 January. ...", "audio_seconds": 11.4 }
```

A placeholder with no value returns `422` naming it. A preview is free, and calls reuse the recording it makes. Only the placeholder values change between previews (each up to 200 characters); the words are always the script's own.

You can make up to 30 previews with new values an hour. Past that, a preview with new values returns `429` with a `Retry-After` header (seconds); replaying a preview you already made is never counted. A preview recording that no call plays is deleted after 7 days.

## Run a pre-recorded campaign

Set `call_mode` and `script_id` when you create or update a [campaign](/docs/voice-campaigns):

```bash
curl -X POST https://api.callmissed.com/api/v1/voice-campaigns \
  -H "Authorization: Bearer cm_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "December reminders",
    "call_mode": "prerecorded",
    "script_id": "0b6c...",
    "from_number_id": "9f2a...",
    "dlt_principal_entity_id": "1201159000000001",
    "dlt_header": "CMISSD",
    "dlt_consent_ref": "consent-2026-11"
  }'
```

| Field | Type | Notes |
| --- | --- | --- |
| `call_mode` | string | `ai`, `prerecorded` or `prerecorded_ai`. Sending `ai` removes the script settings |
| `script_id` | uuid | Required for a pre-recorded mode. Must be one of your scripts, or `404` |
| `keypress_map` | object | What each key does (below). Omit it for the defaults; send `{}` to go back to them |

A `prerecorded` campaign needs no voice agent. A `prerecorded_ai` campaign needs one, like an AI campaign. A campaign whose script is missing or has nothing to play cannot start (`409`).

### Per-contact values

Each contact can carry `variables` for the script's placeholders:

```bash
curl -X POST https://api.callmissed.com/api/v1/voice-campaigns/6d1e.../contacts \
  -H "Authorization: Bearer cm_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{"contacts": [{"phone": "+919812345678", "name": "Asha", "variables": {"due_date": "12 January"}}]}'
```

`{name}` and `{phone}` are filled from the contact itself. When you [upload a CSV](/docs/voice-campaigns#upload-a-csv), a column whose header matches a placeholder (`due_date` for `{due_date}`) becomes that contact's value, so set the campaign's script before you upload. Up to 50 values per contact, each up to 200 characters.

If a contact has no value for a placeholder, it is never dialled: the contact is marked `failed` with `last_error` set to `missing_field:` and the placeholder's name (for example `missing_field:due_date`), and it uses none of its attempts. It is not retried. Nobody hears a sentence with a gap in it.

If the campaign's script cannot be played (it was deleted, an uploaded script has no recording, or its audio cannot be prepared right now), the campaign is paused before the next call and its `status_reason` says why. Fix the script and set the campaign back to `running`.

## Keypresses

The person can press keys at any time while the script plays, and for 6 seconds after it ends. Defaults:

| Key | `prerecorded` | `prerecorded_ai` |
| --- | --- | --- |
| `1` | Connect to a person (`transfer`) | Talk to the AI agent (`ai_takeover`) |
| `2` | Stop these calls (`opt_out`) | Stop these calls (`opt_out`) |
| `9` | Play the script again (`repeat`) | Play the script again (`repeat`) |

Set your own map with `keypress_map`. Keys are `0`–`9`, `*` and `#`:

```json
{
  "1": {"action": "transfer", "target": "Collections desk"},
  "2": {"action": "opt_out"},
  "3": {"action": "hangup"},
  "9": {"action": "repeat"}
}
```

| `action` | What it does |
| --- | --- |
| `transfer` | Dials a person into the call. `target` is the name of one of the agent's [transfer targets](/docs/call-handling-api); without it, the agent's first target. If nobody answers, a `prerecorded` call ends and a `prerecorded_ai` call goes to the agent |
| `ai_takeover` | `prerecorded_ai` only. The script stops and the agent greets the person |
| `opt_out` | Adds the number to your [do-not-call list](/docs/voice-campaigns#do-not-call-list) on every channel and ends the call |
| `repeat` | Plays the script again from the start, up to 3 times per call |
| `hangup` | Ends the call |

A key with no mapping is ignored and the script keeps playing. `ai_takeover` in `prerecorded` mode returns `422`.

A `transfer` key needs someone to connect to. Creating, updating or starting a campaign, or placing a single call, returns `422` naming the key when:

- its `target` is not one of the agent's transfer targets, or
- in `prerecorded` mode, it has no `target` and the agent has no transfer target (or the call has no agent), which includes the default key `1`.

Add a transfer target to the agent, or remap the key (for example to `repeat`). In `prerecorded_ai` mode a `transfer` key without a `target` hands the person to the agent instead when there is no one to transfer to. If the target is removed after the campaign starts, pressing the key does not connect anyone: a `prerecorded` call keeps playing the script and a `prerecorded_ai` call goes to the agent. The result's `outcome` is then `transfer_unavailable` unless something later replaces it, such as an opt-out or the AI taking over.

## AI takeover

In `prerecorded_ai` mode the script plays with your agent listening. The first thing the person says stops the script, and the agent answers it with the script's words in its instructions. Before the script starts, a short "hello" from the person is waited out, so their greeting does not count as a reply. If nobody speaks or presses a key, the call ends after the script.

From the takeover second on, the call bills at the agent's own rate (see [Pricing](#pricing)).

## Answering machines

With `amd_enabled` on a `prerecorded` campaign, the call listens for up to 4 seconds after it is answered. The script starts as soon as the person speaks. If a voicemail beep is heard before anyone speaks, the call leaves your campaign's [voicemail drop](/docs/voice-campaigns#answering-machine-detection) when one is set, or the script itself, and ends; the result's `outcome` is then `machine`. If nothing is heard in 4 seconds, the script plays. A voicemail greeting is speech too, so a mailbox that speaks before its beep gets the script played over its greeting.

In `prerecorded_ai` mode with `amd_enabled`, the call waits out the greeting first (up to 8 seconds) and leaves the voicemail drop on a beep.

## A single pre-recorded call

`POST /api/v1/telephony/calls` takes the same three fields, and `variables` fills the placeholders:

```bash
curl -X POST https://api.callmissed.com/api/v1/telephony/calls \
  -H "Authorization: Bearer cm_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "from_number_id": "9f2a...",
    "to_e164": "+919812345678",
    "call_mode": "prerecorded",
    "script_id": "0b6c...",
    "variables": {"name": "Asha", "due_date": "12 January"}
  }'
```

A placeholder without a value returns `422` before anything is dialled.

## TRAI readiness (India)

TRAI's [press release 119/2026](https://www.trai.gov.in/sites/default/files/2026-09/PR_No119of2026.pdf) names pre-recorded calls as A2P calls, and an A2P call made without the declaration to your telecom provider is treated as unsolicited commercial communication. So pre-recorded calls **always** pass the [TRAI readiness check](/docs/voice-campaigns#trai-readiness-for-ai-calls-india), whether or not enforcement is switched on for your account:

- **Campaigns** need a declared calling number and the DLT fields, exactly as with enforcement on. With a [caller ID pool](/docs/caller-id-pools), calls to Indian numbers go out only from the pool's declared numbers, so the pool needs at least one. A foreign calling number does not get around this: a pre-recorded campaign needs a declared Indian number (code `prerecorded_needs_declared_indian_number`). A campaign that is not ready cannot be scheduled or started (`409`), and a running one that stops being ready is paused before its next call. `GET /{campaign_id}/trai-readiness` reports `"enforced": true` for it.
- **Single calls** from an Indian number need that number declared, and a call to an Indian number from a foreign number is refused (`prerecorded_needs_declared_indian_number`). A call to an Indian number must also go out between 10:00 and 21:00 IST, unless it comes from a declared 1600 or 1601-series number. A call to a +1 (US or Canadian) number must go out between 08:00 and 21:00 in the callee's local time, judged from the area code, and a +1 number whose area code has no known time zone is refused (`outside_us_calling_window`). Otherwise the call returns `409`:

```json
{
  "detail": {
    "message": "TRAI readiness check failed: ...",
    "issues": [
      { "code": "number_not_declared", "message": "..." },
      { "code": "outside_calling_window", "message": "..." }
    ]
  }
}
```

Campaign calls to Indian numbers already keep to the 10:00–21:00 IST window, and to +1 numbers to 08:00–21:00 local time.

AI-only campaigns (`call_mode: "ai"`) keep following your account's enforcement setting.

## Results

Each pre-recorded call records what happened. It appears on the call (`GET /api/v1/telephony/calls/{call_id}`, field `prerecorded`), in the `call.completed` and `call.failed` [webhooks](/docs/webhooks) under `prerecorded`, and as four extra columns in the [campaign results CSV](/docs/voice-campaigns#download-the-results-as-csv): `keys_pressed`, `listened_percent`, `ai_takeover`, `prerecorded_outcome`.

```json
{
  "prerecorded": {
    "outcome": "opted_out",
    "keys": ["9", "2"],
    "listened_percent": 100,
    "ai_takeover": false,
    "opted_out": true
  }
}
```

| Field | Meaning |
| --- | --- |
| `outcome` | `played` (heard without acting), `opted_out`, `transferred`, `transfer_unavailable` (pressed a transfer key with no one to transfer to), `ai_takeover`, `hung_up` (pressed a hang-up key) or `machine` |
| `keys` | Keys pressed, in order (up to 20) |
| `listened_percent` | How far into the script the person got, 0–100, across repeats |
| `ai_takeover` | Whether the AI agent took over |
| `opted_out` | Whether the number was added to the do-not-call list |

## Errors

| Status | When |
| --- | --- |
| `404` | The script or campaign is not yours |
| `409` | The script has nothing to play, a campaign that can still call uses the script you are deleting, or a pre-recorded call or campaign is not TRAI-ready |
| `413` | The uploaded recording is over 10 MB |
| `422` | Not WAV/MP3, too short or long, a placeholder without a value, an invalid `keypress_map`, or a `transfer` key with no one to transfer to |
| `429` | Too many new previews this hour; wait the `Retry-After` seconds |
| `503` | Audio storage is temporarily unavailable |

## Related

- [Campaigns API](/docs/voice-campaigns)
- [Telephony API](/docs/telephony-api)
- [Call handling: voicemail drops and transfer targets](/docs/call-handling-api)

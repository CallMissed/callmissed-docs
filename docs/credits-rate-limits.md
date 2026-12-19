---
title: "Credits & Rate Limits"
description: "How CallMissed credits are priced and spent, the per-plan call caps and request rates, and how to handle 402 and 429."
slug: "credits-rate-limits"
breadcrumb: "Getting Started"
---

# Credits & Rate Limits

How CallMissed credits are priced and spent, the per-plan call caps and request rates, and how to handle 402 and 429.

## Credits

One currency for every service. **1 credit = ₹1 ≈ US$0.0104 (US$1 = ₹96).**

Every call deducts credits: LLM tokens, STT audio, TTS characters, an image, a
web search. Credits do not expire.

| Grant | Amount |
|-------|--------|
| Signup bonus (once per account) | 1,000 credits |
| Starter, monthly | 550 credits your first month, then 500 a month |
| Pro, monthly | 6,000 credits your first month, then 5,000 a month |
| Enterprise, monthly | 26,000 credits your first month, then 20,000 a month |
| Scale, monthly | 65,000 credits your first month, then 52,500 a month |
| Business, monthly | 1,30,000 credits your first month, then 1,10,000 a month |
| Corporate, monthly | 2,60,000 credits your first month, then 2,30,000 a month |
| Top-up | Any amount from 10 to 50,000 credits, at ₹1 per credit |

### Free and paid credits

Your balance is made of two kinds of credits. **Free credits** are the signup
bonus, coupons, staff grants and any other credit you did not buy. **Paid
credits** come from top-ups and from plans you pay for. Both are worth the same
per credit.

- Usage (LLM, STT, TTS, calls, images, web search) spends free credits first,
  then paid credits.
- Phone numbers are different: buying a number and renewing it can only be paid
  with paid credits, on any plan. Free credits never pay for a number. If your
  paid credits are short, the request returns `402` and asks you to top up.

Usage is always metered. There is no unlimited tier — Pro and above remove the
monthly call caps, not the per-call credit cost.

## How each service is metered

| Service | Unit | Worked example |
|---------|------|----------------|
| LLM | per 1M input + 1M output tokens | `kimi-k2.5` at $0.8438 in / $4.219 out: 500 in + 200 output tokens = $0.001266 = **0.1215 credits** |
| Speech to text | per audio hour | `saaras:v4` at $0.3125/hr: a 4-minute call = **2 credits** |
| Text to speech | per 10,000 characters | `bulbul:v3` at $0.3125/10K (`bulbul:v4-flash` is $0.2083/10K): a 400-character reply = **1.2 credits** |
| Image generation | per image | `flux-2-pro` at $0.1042: one image = **10 credits** |
| Web search | flat | **1 credit** per search, whichever provider serves it |

Per-model rates are in the [model catalog](/docs/models#pricing) and live at
`GET /api/v1/models`.

## Plan call caps

Monthly caps counted per service, reset on the 1st. Only Free and Starter have caps; Pro and above are uncapped and limited by request rate instead.

| Plan | LLM | STT | TTS | Image | Storage | Team |
|------|-----|-----|-----|-------|---------|------|
| Free | 100 | 50 | 50 | 50 | 100 MB | 2 |
| Starter | 5,000 | 2,500 | 2,500 | 500 | 1 GB | 5 |
| Pro | uncapped | uncapped | uncapped | uncapped | 10 GB | 20 |
| Enterprise, Scale, Business, Corporate | uncapped | uncapped | uncapped | uncapped | uncapped | uncapped |

Caps are separate from credits. Exceeding a cap returns `429` even with credits
in the balance; running out of credits returns `402` even under the cap.

Only calls you make count toward a cap: your API requests and your voice agents'
turns. Work CallMissed runs for you, such as post-call summaries, WhatsApp
auto-replies and the dashboard assistant, is charged in credits but does not
use up the cap. Failed requests do not count either.

## Request rate

Per API key, requests per minute:

| Plan | Default RPM |
|------|-------------|
| Free | 60 |
| Starter | 500 |
| Pro | 3,000 |
| Enterprise | 10,000 |
| Scale | 20,000 |
| Business | 40,000 |
| Corporate | 80,000 |

Override a single key with `rate_limit_rpm` in the dashboard. An explicit
override can only lower the plan default; a higher value is capped at the
plan's limit.

## Response headers

Every response to a metered endpoint carries the current cap state.

| Header | Meaning |
|--------|---------|
| `X-RateLimit-Limit` | Monthly call cap for that service |
| `X-RateLimit-Remaining` | Calls left this month |
| `X-RateLimit-Reset` | ISO-8601 timestamp when the cap resets (the 1st) |
| `X-Usage-Warning` | Present at 80% (`warning:`) and 95% (`critical:`) of the cap |
| `X-Credits-Balance` | Credits remaining (sent on 402 responses and on search) |

## 402 — out of credits

```json
{
  "error": {
    "message": "Insufficient credits (balance: 0.0). Purchase more at https://console.callmissed.com/org/billing",
    "type": "insufficient_quota",
    "code": "insufficient_credits"
  }
}
```

Do not retry. Top up first.

## 429 — monthly cap reached

```json
{
  "error": {
    "message": "Plan limit exceeded: 100/100 AI (LLM) calls this month (free plan). Resets 1 Dec. Upgrade at console.callmissed.com/org/billing",
    "type": "insufficient_quota",
    "code": "quota_exceeded"
  }
}
```

This 429 carries `Retry-After` in seconds until the 1st of next month. Do not
retry inside that window — upgrade the plan instead.

## 429 — too many concurrent requests

```json
{
  "error": {
    "message": "Too many concurrent requests for this API key. Retry shortly.",
    "type": "rate_limit_error",
    "code": "too_many_concurrent_requests"
  }
}
```

This one clears in seconds. Retry with jittered backoff.

```python
import time
from openai import OpenAI, RateLimitError

client = OpenAI(api_key="cm_your_key", base_url="https://api.callmissed.com/v1")

try:
    resp = client.chat.completions.create(
        model="kimi-k2.5",
        messages=[{"role": "user", "content": "Hello"}],
    )
except RateLimitError as e:
    retry_after = int(e.response.headers.get("Retry-After", 0))
    if 0 < retry_after < 120:
        time.sleep(retry_after)
        resp = client.chat.completions.create(
            model="kimi-k2.5",
            messages=[{"role": "user", "content": "Hello"}],
        )
    else:
        raise  # monthly cap — upgrade rather than wait
```

See [Errors](/docs/errors) for the full status and code tables.

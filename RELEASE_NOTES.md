# AI Quota 0.1.7 — Public Beta 6

Codex and Claude now refresh independently. If one service is slow or temporarily unavailable, the other can still update its quota and activity graph.

## What changed

- After wake, AI Quota retries interrupted requests as the network recovers and respects provider retry delays.
- Codex can show the five-hour and weekly limits together when both are available. A five-hour reset keeps the current weekly reading visible.
- When a live Codex request fails, AI Quota can use valid local records. Check the source and last update time to see how recent the reading is.
- Switching Claude organizations starts a new usage rate estimate so the previous organization's activity does not affect the forecast.
- The activity graph handles replaced log files more reliably and reports read failures.

## Before you install

Download the ZIP below, unzip it, quit the previous version of AI Quota, and move the app to Applications. This beta requires macOS 14 or later and supports Apple silicon and Intel. Updates are manual.

Quota readings depend on the provider and your plan. Local records can lag behind the provider. Usage rates and forecasts are estimates. Repeated changes to the Codex log database structure between refreshes can occasionally overcount graph activity. This does not change the reported quota.

This release has not been tested on a clean Mac or a physical Intel Mac. AI Quota is independent and is not affiliated with, endorsed by, or sponsored by OpenAI or Anthropic.

## Verify your download

The app is signed with Developer ID and notarized by Apple. Download both files into the same folder and run this command there.

```sh
shasum -a 256 -c AI-Quota-0.1.7-81-macOS-arm64-x86_64.zip.sha256
```

The expected SHA-256 digest is `24f0612cbdf8b058fa60bf4b70a3352c8f067a377783d31fe66c1140a3140bba`.

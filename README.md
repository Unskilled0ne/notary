> **Moved.** This guard is now `notary` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# notary

**Inbound webhooks verified by signature — a spoofed event proven blocked both ways in CI.**

A webhook endpoint that acts on whatever JSON arrives can be driven by anyone who
learns the URL: forge a `payment_succeeded` event and the attacker grants
themselves goods. Providers sign webhooks with a shared secret (Stripe/GitHub
style) — an HMAC over `timestamp.body`. The receiver must recompute it, compare
in **constant time**, and reject **stale** timestamps (replay). `notary` shows a
forged event **being processed** by a no-check handler, then shows verification
rejecting forgery, tampering and replay — on every push.

```
verify_unsafe(body, "t=…,v1=deadbeef")                 ─► processed            → SPOOF (the risk)
verify_safe(  body, bogus signature)                    ─► rejected             → BLOCK (bad sig)
verify_safe(  tampered body, genuine signature)         ─► rejected             → BLOCK (tamper)
verify_safe(  body, signature with a 1-hour-old t)      ─► rejected             → BLOCK (replay)
verify_safe(  body, genuine fresh signature)            ─► accepted             → OK
```

## How it works

[`notary.py`](notary.py):

- **`verify_safe(body, header, secret, tolerance, now)`** — parses `t=` and
  `v1=` from the header, recomputes `HMAC-SHA256(secret, "t.body")`, compares it
  with `hmac.compare_digest` (constant time), and rejects a timestamp outside the
  tolerance window (default 300s) so a captured request can't be replayed later.
- **`sign`** — produces the header value, used by the test (and a sender).
- **`verify_unsafe`** — accepts unconditionally, included only to demonstrate the
  spoof in the tests.

## Run it

Requires Docker.

```bash
bash tests/run_webhook.sh
```

Expected tail:

```
 notary webhook signature: 7 passed, 0 failed
```

## Layout

```
notary.py            sign + verify_safe (HMAC + timestamp, constant-time) + verify_unsafe (the demo)
tests/test_notary.py the two-way proof (forgery/tamper/replay/wrong-secret rejected; genuine accepted)
tests/run_webhook.sh runs it in a pinned Python image
.github/workflows/   CI: the webhook-signature proof + shellcheck
```

## Limits (what this does and does not prove)

- **Verify over the raw body, before parsing.** Compute the HMAC on the exact
  bytes received; re-serializing the JSON first changes them and breaks the
  signature (or hides a mismatch). Read the raw body, verify, then parse.
- **The timestamp check needs a tolerance and ideally idempotency.** A small
  window bounds replay; also record processed event ids and ignore duplicates, so
  a within-window replay is still harmless (complements the companion `cadence`
  one-time repo).
- **Rotate the signing secret and support overlap.** Providers roll secrets;
  accept the current and previous secret during rotation, and keep the secret out
  of source/logs (pairs with the companion `shroud` repo).
- **`verify_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).

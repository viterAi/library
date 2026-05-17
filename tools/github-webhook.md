# GitHub Webhook (HMAC Verification + Repo Parser)

## What it does
Two small TypeScript helpers used by Vita's GitHub-webhook receiver:
1. **`verifyGitHubSignature256(rawBody, signatureHeader, secret)`** — verifies an incoming GitHub webhook's `X-Hub-Signature-256` header against the raw request body using HMAC-SHA256 with the configured shared secret. Uses `timingSafeEqual` to avoid timing-attack leakage and tolerates the optional `sha256=` prefix on the header.
2. **`parseGitHubRepositoryFullName(rawBody)`** — extracts `repository.full_name` (e.g. `viterAi/vita`) from the JSON payload without throwing on malformed JSON.

## Where it's used / when it's called
- **App:** Vita (genUI).
- **Caller:** the webhook receiver Next.js API route that accepts GitHub events (push, pull_request, issue, etc.) and routes them into Vita's L2 event normalization pipeline. ⚠️ *Exact route path needs verification — likely `app/api/webhooks/github/route.ts` or similar.*
- **Trigger:** every GitHub webhook delivery; the function gates which deliveries are accepted.

## Inputs

`verifyGitHubSignature256(rawBody, signatureHeader, secret)`:
| Name | Type | Required | Notes |
|------|------|----------|-------|
| `rawBody` | string | yes | The **raw** request body as a UTF-8 string — must not be re-serialized JSON. Any whitespace difference vs. what GitHub signed will fail verification. |
| `signatureHeader` | `string \| null` | yes | The `X-Hub-Signature-256` header. May or may not include the `sha256=` prefix. |
| `secret` | string | yes | The shared secret configured in both GitHub's webhook settings and Vita's env. |

`parseGitHubRepositoryFullName(rawBody)`:
| Name | Type | Required | Notes |
|------|------|----------|-------|
| `rawBody` | string | yes | The raw request body. JSON-parsed; non-JSON returns `null`. |

## Returns
- `verifyGitHubSignature256`: `boolean` — `true` only if the HMAC matches **and** the two byte buffers are equal length. Any exception during decoding returns `false`.
- `parseGitHubRepositoryFullName`: `string | null` — repo full name like `"viterAi/vita"` or `null` if missing / malformed.

## Code
- File: [`vita/lib/genui/github-webhook.ts`](https://github.com/viterAi/vita/blob/main/lib/genui/github-webhook.ts) (36 lines total)

```typescript
import { createHmac, timingSafeEqual } from "node:crypto";

const GITHUB_SIG_PREFIX = "sha256=";

export function verifyGitHubSignature256(
  rawBody: string,
  signatureHeader: string | null,
  secret: string,
): boolean {
  if (!signatureHeader || !secret) return false;
  const expected = createHmac("sha256", secret).update(rawBody, "utf8").digest("hex");
  const provided = signatureHeader.startsWith(GITHUB_SIG_PREFIX)
    ? signatureHeader.slice(GITHUB_SIG_PREFIX.length)
    : signatureHeader;
  try {
    const a = Buffer.from(expected, "hex");
    const b = Buffer.from(provided, "hex");
    return a.length === b.length && timingSafeEqual(a, b);
  } catch {
    return false;
  }
}

export function parseGitHubRepositoryFullName(rawBody: string): string | null {
  try {
    const j = JSON.parse(rawBody) as { repository?: { full_name?: string } };
    const fn = j.repository?.full_name;
    return typeof fn === "string" && fn.length > 0 ? fn : null;
  } catch {
    return null;
  }
}
```

## Background / reasoning

- **`timingSafeEqual` is mandatory for HMAC comparison.** A naive `===` or `==` short-circuits on the first byte mismatch, leaking timing information that lets an attacker recover the expected signature byte by byte. Constant-time comparison is a non-negotiable security primitive for any signed-webhook verification.
- **Length pre-check before `timingSafeEqual`.** Node's `timingSafeEqual` throws if buffer lengths differ. The explicit `a.length === b.length` check avoids the throw — but it does leak the *length* of the signature to a sufficiently determined attacker. For GitHub HMAC-SHA256 this is fine (length is constant: 64 hex chars), but it's worth knowing.
- **Optional `sha256=` prefix.** GitHub *always* sends the header with the prefix in production, but tests and replays sometimes strip it. Tolerating both shapes makes the function easy to test without weakening security.
- **Empty signature → `false`, not throw.** If the request arrives without the header at all, return false instead of throwing. The webhook receiver can then return a clean 401/403 without try/catch.
- **`try/catch` on Buffer.from.** `Buffer.from(invalidHex, "hex")` doesn't always throw, but it can produce a shorter buffer than expected for malformed input. Wrapping in try/catch + returning false collapses every parse failure to "signature invalid."
- **`parseGitHubRepositoryFullName` doesn't validate `rawBody` is a webhook payload.** It's intentionally permissive — if the JSON is malformed or lacks `repository.full_name`, return null and let the caller decide what to do. This makes the helper reusable for ad-hoc parsing of saved webhook payloads, not just live verification.
- **Why this lives in `lib/genui/` and not `lib/integrations/`.** In Vita's directory layout, `genui/` is the layer that handles "events flowing in from external sources." GitHub webhooks land here, get verified, then get normalized into Vita's abstract L2 event format. Adjacent files in `lib/genui/` handle the normalization step.

## Evaluation

- **Used in production** — Vita's GitHub-source ingest depends on this; if it broke, the L2 event flow would silently stop.
- **Confidence: high (~90%)** — the function is small, the crypto primitives are battle-tested, the failure paths are explicit.
- **No automated tests** in the codebase for this specific helper. (Implicit verification: GitHub deliveries keep landing in L2.)
- **What it would take to know rigorously:** unit tests with known signature/secret/body triples — valid signature passes, tampered body fails, wrong secret fails, malformed header returns false, missing header returns false.

## Source

- File: [`vita/lib/genui/github-webhook.ts`](https://github.com/viterAi/vita/blob/main/lib/genui/github-webhook.ts)
- App: **Vita (genUI)**
- Reusability: **reusable** — directly portable to any service that needs to verify GitHub webhooks. The HMAC-SHA256 + `timingSafeEqual` pattern also generalizes to other webhook providers (Stripe, Slack, Linear, etc.) — swap the hash algorithm and the prefix.
- Dependencies: Node `node:crypto` (built-in). No external packages.

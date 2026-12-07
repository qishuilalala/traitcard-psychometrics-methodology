# Zero-Login Duo Comparison URL Specification (`?d=`)

TraitCard supports instant two-person comparison links without user registration, OAuth logins, or database persistence for free results.

## Payload Structure

```json
{
  "s": "communication-style-test",
  "v": 1,
  "a": [4, 2, 5, 1, 3, ...]
}
```

- `s` (`string`): Exact quiz slug (`communication-style-test`, `conflict-style-test`, `people-pleaser-test`, `overthinking-test`, or `aesthetic-type-quiz`).
- `v` (`integer >= 1`): Config version number so schema updates reject incompatible tokens safely.
- `a` (`number[]`): Integer answer array validated strictly against `cfg.questions.length` (`1..5` for Likert, `0 | 1` for Binary).

## URL-Safe Encoding

1. UTF-8 encode JSON string -> Base64 -> replace `+` with `-`, `/` with `_`, strip trailing `=`.
2. Attach as query parameter `?d=<token>` on the canonical quiz URL (e.g., `https://traitcard.com/communication-style-test/?d=...`).
3. Decoding enforces:
   - Character set `^[A-Za-z0-9_-]+$` and `token.length <= 4096`.
   - Exact slug and version equality (`obj.s === cfg.slug && obj.v === cfg.version`).
   - Element-wise integer domain validation (`1..5` or `0 | 1`).

## Privacy Properties

- Contains **no** names, emails, IP addresses, timestamps, or tracking identifiers.
- Decoding happens purely in client-side JavaScript (`TextDecoder` + local scoring engine) without storing answers on external servers.

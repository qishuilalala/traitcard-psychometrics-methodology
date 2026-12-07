# TraitCard 6-Axis Psychometrics & Zero-Login Comparison Methodology

Open scoring equations, URL-safe zero-login comparison specifications, and a standalone HTML5 score inspector behind [TraitCard](https://traitcard.com/) — browser-based communication, conflict, boundary, overthinking, and visual aesthetic diagnostics paired with the 2027 Ins & Outs 9:16 list maker.

> **Scope note**: TraitCard frameworks are non-clinical, everyday communication and self-reflection models designed for clarity and personal habit design. They are not medical, diagnostic, or hiring assessments.

## 1. Deterministic 6-Axis Scoring Engine

Every TraitCard diagnostic normalizes answers into bounded `0..100` behavioral dimensions using reverse-scored balance checks:

| Engine | Input Domain | Dimension Normalization | Archetype Assignment |
| --- | --- | --- | --- |
| **Likert (`1..5`)** | Centered `w * (answer - 3)` (`w ∈ {-1, +1}`) | `round(((sum + 2 * N) / (4 * N)) * 100)` clamped `[0, 100]` | Minimum Euclidean distance `dist` to preset `0..100` archetype profiles (`matchPct = round(100 * (1 - dist / (100 * sqrt(k))))`) |
| **Binary Aesthetic Choice (`0 | 1`)** | Option weight vector `w[dim]` per A/B pair | Min-max range normalization `round(((raw - min) / (max - min)) * 100)` clamped `[0, 100]` | Same Euclidean distance ranking across archetype presets |

## 2. Live Tools & Guides

- **2027 Ins & Outs 9:16 List Maker**: [`https://traitcard.com/2027-ins-and-outs-maker/`](https://traitcard.com/2027-ins-and-outs-maker/)
- **Communication Style Test (6-Axis + Duo)**: [`https://traitcard.com/communication-style-test/`](https://traitcard.com/communication-style-test/)
- **Conflict Style Test (6-Axis + Duo)**: [`https://traitcard.com/conflict-style-test/`](https://traitcard.com/conflict-style-test/)
- **People-Pleaser & Boundary Test**: [`https://traitcard.com/people-pleaser-test/`](https://traitcard.com/people-pleaser-test/)
- **Overthinking Loop Test**: [`https://traitcard.com/overthinking-test/`](https://traitcard.com/overthinking-test/)
- **Aesthetic Type Quiz**: [`https://traitcard.com/aesthetic-type-quiz/`](https://traitcard.com/aesthetic-type-quiz/)
- **Field Guides Index**: [`https://traitcard.com/guides/`](https://traitcard.com/guides/)

## 3. Repository Contents

- [`docs/six-axis-scoring-model.md`](docs/six-axis-scoring-model.md) — Exact Likert/binary normalization equations, Euclidean distance archetype matching, and non-clinical scope constraints.
- [`docs/zero-login-duo-encoding.md`](docs/zero-login-duo-encoding.md) — How `?d=` URL-safe Base64URL payloads allow side-by-side partner comparison without accounts, logins, or server-side PII storage.
- [`docs/ins-and-outs-2027-spec.md`](docs/ins-and-outs-2027-spec.md) — `1080×1920` (`9:16`) editorial Canvas rendering specification and the Jan-19 habit friction model.
- [`tools/score_inspector.html`](tools/score_inspector.html) — Standalone zero-dependency browser utility to inspect normalized 6-axis scores, archetype Euclidean distance, and pairwise duo match percentages locally.

## License

MIT — see [LICENSE](LICENSE).

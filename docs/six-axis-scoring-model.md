# 6-Axis Scoring & Archetype Matching Model

TraitCard replaces vague categorical labels with six continuous behavioral spectrums (`0` to `100`) per diagnostic, plus transparent reverse-scored items to counter acquiescence bias.

## 1. Likert Engine Normalization (`1..5`)

Each prompt `i` targets one dimension `d` with polarity weight `w_i ∈ {-1, +1}`:

1. Center each 5-point response around neutral (`3`):
   - `centered_i = w_i * (answer_i - 3)` (`centered_i ∈ [-2, +2]`)
2. Accumulate per-dimension totals (`sum_d`, `count_d = N_d`):
   - `raw_min = -2 * N_d`, `raw_max = +2 * N_d`, `span = 4 * N_d`
3. Normalize to `0..100`:
   - `dim_score[d] = clamp(0, 100, round(((sum_d + 2 * N_d) / (4 * N_d)) * 100))`
   - Empty dimensions safely default to `50`.

## 2. Binary Choice Normalization (`0 | 1`)

Visual preference prompts present two swatch/layout pairs (`a` and `b`) with multi-axis weight deltas `w[d]`:

1. Track observed weight `raw_d`, theoretical minimum `min_d = sum(min(a.w[d], b.w[d]))`, and maximum `max_d = sum(max(a.w[d], b.w[d]))`.
2. Normalize:
   - If `max_d === min_d`, `dim_score[d] = 50`.
   - Otherwise `dim_score[d] = clamp(0, 100, round(((raw_d - min_d) / (max_d - min_d)) * 100))`.

## 3. Euclidean Distance Archetype Ranking

Given user vector `V = [dim_score[d_0], ..., dim_score[d_{k-1}]]` and archetype centroid `P = [p_0, ..., p_{k-1}]`:

- Maximum possible distance across `k` axes: `maxDist = 100 * sqrt(k)`
- Euclidean distance: `dist = sqrt(sum((V[j] - P[j])^2))`
- Percentage fit: `matchPct = clamp(0, 100, round(100 * (1 - dist / maxDist)))`

Ties break deterministically by lowest index in the preset archetype table.

## 4. Pairwise Duo Match Percentage

Given two scored profiles `A` and `B` across `k` axes:

- `diff_d = |A[d] - B[d]|`
- `avgDiff = mean(diff_d)`
- `match = clamp(0, 100, round(100 - avgDiff))`

Bracketed interpretation (`>=85` Near-twin wavelength, `>=65` Natural rhythm, `>=45` Balanced contrast, `<45` Opposite instincts) highlights both the closest shared axis and widest divergence axis.

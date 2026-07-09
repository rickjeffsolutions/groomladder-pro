# GroomLadder Pro — Breed Standard Rubric Scoring Specification

**Version:** 2.7.1 (or 2.7.2, need to check what Marcus pushed last Thursday)
**Status:** MOSTLY FINAL — do not treat as gospel, Renata is still arguing about the corded weights
**Owner:** @pdelacroix (backend scoring engine), @renata_v (judge calibration), me (everything else apparently)
**Last touched:** 2026-07-09 at like 1:47am because I cannot stop

---

## Overview

This document is the canonical specification for how GroomLadder Pro calculates breed standard compliance scores for the grooming rubric system. If you are reading this and something contradicts what the app actually does, the app is wrong and this doc is right, except for section 4.3 where the app is right and the doc is outdated. TODO: fix that before the AKC demo.

The scoring system covers **14 coat texture categories**. These 14 categories have been the source of more Slack arguments in the past 8 months than anything else we've built. Judges cannot agree. I will not pick a side. I will implement what is written here and if Renata and Frank want to fight about it they can file a ticket.

Base rubric scores run from **0–100**, weighted by category multipliers defined in section 3. A passing score for show eligibility is ≥ 72 after weighting, which was chosen by committee and I think is arbitrary but whatever, JIRA-4401 is closed.

---

## 1. Judging Philosophy (brief, because I am tired)

The core tension in breed standard compliance scoring is between **objective measurement** (coat density per cm², curl radius, texture resistance score) and **gestalt impression** — what judges call "the overall picture." We tried to encode both. Section 2 covers the objective metrics. Section 6 is where gestalt lives and honestly that whole section is a hack.

> Note: The AKC and FCI weight tables are **not identical**. We maintain separate profiles. See `src/rubric/profiles/` for the config files. Do NOT assume AKC weights apply globally. Nicolás learned this the hard way at the Rotterdam integration test in February.

---

## 2. Input Metrics Per Category

Each coat sample or photo submission is evaluated on the following input dimensions before scoring:

| Metric ID | Description | Unit | Notes |
|-----------|-------------|------|-------|
| `tex_resist` | Texture resistance (hand-feel proxy) | 0–10 | Sensor or judge manual input |
| `curl_radius` | Average curl radius for curly/wavy types | mm | null for straight coats |
| `density_score` | Hair per cm² normalized to breed baseline | float 0–1 | see CR-2291 for normalization logic |
| `sheen_index` | Light reflectance proxy | 0–10 | camera module or null |
| `undercoat_pct` | Undercoat proportion (double/plush/woolly) | % | |
| `length_deviation` | Deviation from breed standard length | mm | signed, negative = too short |
| `mat_penalty` | Matting detected (0 = clean, 10 = severe) | 0–10 | auto-detected or override |

Not all metrics apply to all categories. See the weight tables in section 3.

---

## 3. The 14 Coat Texture Categories & Weight Tables

This is the section everyone keeps linking to in Slack. I'm going to write it very carefully.

Weights are **multipliers applied to the raw metric scores** before aggregation. A weight of 0 means the metric is ignored for that category. Weights sum to 1.0 per category (or they're supposed to — there's a rounding issue in categories 9 and 12 that Marcus says is "fine" and I don't fully believe him, see TODO at bottom).

---

### Category 1: Smooth (Glatthaar / lisse)

Clean, close-lying coat with minimal texture variance. Think Dobermann, Weimaraner.

| Metric | Weight |
|--------|--------|
| tex_resist | 0.30 |
| sheen_index | 0.35 |
| density_score | 0.20 |
| length_deviation | 0.15 |
| curl_radius | 0.00 |
| undercoat_pct | 0.00 |
| mat_penalty | 0.00 |

> Sheen is disproportionately weighted here because judges WILL ding a dull smooth coat every time. This is empirically correct per our calibration sessions. Don't touch.

---

### Category 2: Double Coat — Hard Outer / Soft Under

Husky, Akita, Malamute type. Two distinct layers. Both matter enormously.

| Metric | Weight |
|--------|--------|
| tex_resist | 0.20 |
| undercoat_pct | 0.30 |
| density_score | 0.25 |
| length_deviation | 0.15 |
| mat_penalty | 0.10 |
| sheen_index | 0.00 |
| curl_radius | 0.00 |

Undercoat proportion is the big one. If the dog has been blow-dried incorrectly and the undercoat is compressed, `undercoat_pct` will read low and score will tank. This is correct behavior, not a bug. Renata thinks it's a bug. She's wrong. See thread in #breed-scoring from March 14.

---

### Category 3: Wire / Rough (Drahthaar)

Broken-textured harsh outer coat, German Wirehaired Pointer, Airedale, etc. tex_resist is king here.

| Metric | Weight |
|--------|--------|
| tex_resist | 0.45 |
| density_score | 0.20 |
| length_deviation | 0.15 |
| undercoat_pct | 0.15 |
| mat_penalty | 0.05 |
| sheen_index | 0.00 |
| curl_radius | 0.00 |

The 0.45 on tex_resist is intentional and yes, it feels high. A wire coat with low resistance is not a wire coat. That's the whole point. Filed under "obvious to everyone except ticket #441."

---

### Category 4: Curly

Poodle, Portuguese Water Dog, Irish Water Spaniel. curl_radius is load-bearing.

| Metric | Weight |
|--------|--------|
| curl_radius | 0.35 |
| density_score | 0.25 |
| tex_resist | 0.15 |
| mat_penalty | 0.15 |
| length_deviation | 0.10 |
| sheen_index | 0.00 |
| undercoat_pct | 0.00 |

curl_radius scoring: tighter is better for most curly breeds but **not universally** — Portuguese Water Dog loose wave variants have a separate profile (`curly_loose` subtype). TODO: verify that Sebastião's breed profile file actually handles this correctly, I think he may have hardcoded the wrong radius threshold

---

### Category 5: Wavy

Spaniel types, Golden Retriever (sort of), some setters. Between straight and curly.

| Metric | Weight |
|--------|--------|
| curl_radius | 0.25 |
| sheen_index | 0.20 |
| tex_resist | 0.15 |
| density_score | 0.15 |
| length_deviation | 0.15 |
| mat_penalty | 0.10 |
| undercoat_pct | 0.00 |

This category is genuinely the hardest to score consistently. The boundary between Wavy and Smooth-wavy is subjective. We punted on it. JIRA-5102 is open and will probably stay open.

---

### Category 6: Corded (Schnürenlhaar)

Komondor, Puli, Bergamasco. Completely different from everything else. The cords ARE the product.

| Metric | Weight |
|--------|--------|
| density_score | 0.30 |
| mat_penalty | -0.40 |
| length_deviation | 0.30 |
| tex_resist | 0.15 |
| curl_radius | 0.15 |
| sheen_index | 0.00 |
| undercoat_pct | 0.00 |

**IMPORTANT:** `mat_penalty` is **negative** here. Cords look like mats. They are not mats. The mat detection algorithm has a corded breed override flag (`is_corded: true` in breed profile) that flips the mat_penalty contribution. If you disable that flag for a Komondor you will give it a score of like 12 and the judge will think the app is broken. Ask me how I know. (Incident report: 2026-03-02, demo at Tualatin dog club. I still hear Renata laughing.)

Weights for this category sum to 0.50 because of the negative mat_penalty. The final normalization step handles this. Don't try to fix it — Marcus tried and broke everything for two days.

---

### Category 7: Silky (Seidenhaar)

Yorkshire Terrier, Silky Terrier, Afghan Hound. Flow, sheen, movement.

| Metric | Weight |
|--------|--------|
| sheen_index | 0.35 |
| tex_resist | 0.05 |
| length_deviation | 0.25 |
| density_score | 0.15 |
| mat_penalty | 0.20 |
| curl_radius | 0.00 |
| undercoat_pct | 0.00 |

Low tex_resist weight is correct — silky coats are supposed to have almost no resistance. A high resistance score should not penalize a silky coat heavily, it should just be... not a silky coat. The 0.05 is effectively a sanity check.

---

### Category 8: Woolly / Fleece

Soft, dense, often low-shedding. Labradoodle types (yes, we have to support them, Priya's client list demanded it), Bedlington Terrier.

| Metric | Weight |
|--------|--------|
| density_score | 0.30 |
| tex_resist | 0.20 |
| curl_radius | 0.20 |
| undercoat_pct | 0.15 |
| mat_penalty | 0.15 |
| sheen_index | 0.00 |
| length_deviation | 0.00 |

길이 편차가 점수에 영향 없음 — this was a deliberate call for woolly coats because length is so variable and breed standards are loose. If Priya's clients want length scoring they can use the custom rubric builder.

---

### Category 9: Harsh / Bristle (Borstelcoat)

Scottish Terrier, West Highland White, Cairn. Different from wire — harder, shorter, more erect.

| Metric | Weight |
|--------|--------|
| tex_resist | 0.40 |
| density_score | 0.25 |
| length_deviation | 0.20 |
| mat_penalty | 0.10 |
| undercoat_pct | 0.07 |
| sheen_index | 0.00 |
| curl_radius | 0.00 |

<!-- TODO: these sum to 1.02 — Marcus said rounding, I think there's an actual logic error somewhere. JIRA-5889 -->

---

### Category 10: Plush (Plüsch / pelúcia)

Chow Chow, Keeshond, Samoyed show coat. Maximum drama. Dense, stand-off, cloud-like.

| Metric | Weight |
|--------|--------|
| density_score | 0.35 |
| undercoat_pct | 0.30 |
| length_deviation | 0.20 |
| mat_penalty | 0.10 |
| tex_resist | 0.05 |
| sheen_index | 0.00 |
| curl_radius | 0.00 |

The Samoyed whiteness correction is handled separately in `src/rubric/corrections/color_correction.py`. Do not try to encode color into these weights. I made that mistake in v1.3 and it was a disaster.

---

### Category 11: Flat (Flachhaar)

Flat Coat Retriever, Border Collie (flat variant). Lies close but not smooth-close.

| Metric | Weight |
|--------|--------|
| sheen_index | 0.25 |
| tex_resist | 0.20 |
| density_score | 0.20 |
| length_deviation | 0.20 |
| mat_penalty | 0.15 |
| curl_radius | 0.00 |
| undercoat_pct | 0.00 |

Flat vs. Smooth (Cat 1) distinction: tex_resist is the differentiator. Flat coats have slight texture. Smooth coats don't. The boundary in our sensor data is tex_resist ≥ 2.5. Below that, the classifier should flag for human review. Currently it doesn't. JIRA-5714. Blocked since April 3.

---

### Category 12: Long Flowing (Langhaar / Langhaarig)

Maltese, Shih Tzu show coat, Lhasa Apso. Length is the whole game.

| Metric | Weight |
|--------|--------|
| length_deviation | 0.40 |
| sheen_index | 0.25 |
| mat_penalty | 0.20 |
| tex_resist | 0.08 |
| density_score | 0.05 |
| curl_radius | 0.00 |
| undercoat_pct | 0.00 |

<!-- these sum to 0.98 — yes I know — нет времени чинить это прямо сейчас -->

length_deviation scoring here is asymmetric: negative deviation (too short) is penalized at 1.5x the normal rate because a Maltese in show coat that has been cut is essentially disqualified. Positive deviation (too long, dragging) is penalized at 0.8x. See `src/rubric/scoring.py:293`, function `apply_length_asymmetry`.

---

### Category 13: Combination / Broken Coat (Stockhaar)

Jack Russell Terrier (rough x smooth), some spaniels. Mixed texture across body zones.

| Metric | Weight |
|--------|--------|
| tex_resist | 0.30 |
| density_score | 0.20 |
| length_deviation | 0.20 |
| mat_penalty | 0.15 |
| sheen_index | 0.10 |
| curl_radius | 0.05 |
| undercoat_pct | 0.00 |

This one requires **zone segmentation** from the photo module to score correctly. If zone segmentation is disabled (low-res input, single-photo mode) we fall back to a body-average which is significantly less accurate. Score confidence drops to 0.6 for combination coats without zone data. The UI should show a warning. Does it? TODO: ask Dmitri if the confidence badge is wired up for this case.

---

### Category 14: Hairless / Minimal Coat

Xoloitzcuintli, Chinese Crested (hairless), Peruvian Inca Orchid. Scoring is inverted.

| Metric | Weight |
|--------|--------|
| density_score | 0.50 |
| mat_penalty | 0.00 |
| tex_resist | 0.10 |
| sheen_index | 0.25 |
| length_deviation | 0.15 |
| curl_radius | 0.00 |
| undercoat_pct | 0.00 |

**INVERTED SCORING:** For hairless breeds, `density_score` scoring is reversed — lower density = higher score. The breed profile flag `invert_density: true` handles this. Without it, a perfect Xolo scores near 0. This has bitten us twice. The flag is in the breed profile JSON, not here. Do not hardcode it. JIRA-4807.

skin_health metrics (not listed in the global table above) are also surfaced for hairless breeds as a supplementary panel but do NOT factor into the rubric score. They're advisory only. Priya wants to make them mandatory. She's wrong and I will die on this hill.

---

## 4. Aggregation Formula

```
raw_score = Σ (metric_value × category_weight)
adjusted_score = apply_corrections(raw_score, breed_profile, judge_profile)
final_score = clamp(adjusted_score × 100, 0, 100)
```

Corrections applied (in order):
1. Color correction (if breed profile specifies color standards)
2. Age correction (puppy coat vs. adult — factor in `breed_profile.age_correction_curve`)
3. Season correction (optional, disabled by default, Frank keeps asking for it)
4. Judge calibration offset (per-judge bias correction, trained on historical data, see CR-2291)

Minimum viable score to pass eligibility check: **72.0**

Score bands:
- 90–100: Exceptional — queue for featured placement
- 80–89: Meets standard fully
- 72–79: Passes — minor deviations noted
- 60–71: Below standard — advisory report generated
- < 60: Fails — report required

---

## 5. Judge Calibration

This is a whole document on its own. Short version: judges are biased and we know it. We have calibration data from 14 judges across 6 sanctioned events (as of June 2026). The calibration pipeline is in `ml/judge_calibration/` and I refuse to explain it in this document because it's already 2am and it deserves its own spec.

TODO: write `judge_calibration_spec.md` before the Q3 release. Blocked on Renata providing the rubric alignment data she promised in May. Asked three times. Will ask again Monday.

---

## 6. Gestalt Impression Scoring (The Hack Section)

Judges in our user testing consistently overrode objectively correct scores because something "just looked wrong." We could not fully capture this in metrics. So we have a gestalt adjustment field.

Judges can apply a ±10 point gestalt adjustment with a **required written justification** (minimum 20 characters — yes I know that's easy to game, that's fine, it's for audit trail not enforcement).

The gestalt adjustment is logged, flagged in the score report as human-modified, and excluded from the automated accuracy benchmarks. This makes the ML team happy. It makes Renata happy. It makes me slightly uncomfortable but I cannot encode "it just feels wrong" into a weight table so here we are.

---

## 7. Open Issues / Won't Fix / Maybe Later

| Ticket | Issue | Status |
|--------|-------|--------|
| JIRA-4401 | 72.0 threshold is arbitrary | Closed, won't revisit |
| JIRA-4807 | Hairless invert_density flag UX | Fixed in v2.5 |
| JIRA-5102 | Wavy/smooth-wavy boundary | Open — probably v3 |
| JIRA-5714 | Flat vs smooth auto-flag | Blocked since April |
| JIRA-5889 | Cat 9 weight sum 1.02 | Open |
| CR-2291 | Normalization logic docs | In progress (Marcus) |
| #441 | Wire coat tex_resist complaints | Closed, judges are wrong |

---

## 8. Change History

- **v2.7.1** — Added corded mat_penalty sign clarification after the Tualatin incident. Added Judge calibration note. Minor corrections to Woolly weights per Renata calibration session 2026-06-28.
- **v2.6.0** — Introduced zone segmentation for combination coats. Confidence scoring added.
- **v2.5.0** — Hairless breed support. invert_density flag introduced.
- **v2.3.x** — Judge calibration pipeline introduced. Gestalt adjustment formalized.
- **v2.0.0** — Full 14-category system. Previous 8-category system deprecated (RIP).
- **v1.3.0** — Color encoding mistake. Do not look at this version. It's embarrassing.

---

*— Philippe*

*si vous lisez ça et que quelque chose ne va pas, ouvrez un ticket au lieu de me pinger à minuit s.v.p.*
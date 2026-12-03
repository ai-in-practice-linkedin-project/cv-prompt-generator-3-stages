---
name: cv-budzet-tekstu
description: Overlay on Stage 2 + 3. Deterministic text budget: counts → character targets per section → allocation to bullets → trim order. Soft targets (orientation); Stage 3A fits the text to them by count, the budget is the guard for 2 pages.
---
# Text budget (soft targets)
Notation: ✗ forbidden · src = master CV · tpl = template · KA = Key Achievements · PAE = problem–actions–effect · Plan §n = CV Plan section · znak = character.
Overlay on Stage 2 + 3 (changes none of their rules). Decides by fixed arithmetic how much text each section gets BEFORE writing: same counts → same budget. Every number is a TARGET (orientation), not a limit per element. Truth, Plan decisions and content outrank it; an element may deviate ±30% if its block sum holds. The only real limit is 2 pages, guarded by this budget: Stage 3A counts by code and fits text; nothing renders afterwards.
Calibrated on 10 rendered CVs, Segoe UI profile (tpl font).

## 1 Units
- znak = visible character incl. spaces and `.kw` label + colon; ✗ HTML tags. Count by code (`len()` per element), ✗ by eye (error 10–15%). ✗ words as unit (1 word ≈ 7.7 znaków).
- Line → znaki: summary/KA 1 line ≈ 115 · bullet 1 line ≈ 80 · pill caption 1 line ≈ 24 · tag row ≈ 27 znaków of tags.
- Font w/o Segoe UI (Arial fallback, other environment): main column ×0.93, tags ×0.83.

## 2 Anchors: soft advice in znaki
| Soft advice | In znaki |
|---|---|
| Summary ≤5 lines | tier by length: ≤355 (3 lines) · ≤474 (4) · ≤592 (5); length inside a tier costs the same page space; aim ≈530 for 5 |
| Bullet ≈3 lines | ≈250–290 (median in rendered CVs 276); list bullets ("Other Responsibilities", "Technologies") ≈110–170 |
| Main role 8–12 bullets | N_main = round(C_main / 290), step D |
| Side role 2–4 bullets | ≈200 each |
| KA 3–5 lines | 4–5 items, aim ≈145 each; ≤116 = 1 line, 117–233 = 2 lines |
| 5 pills | label ≈22, caption ≈50 (2 lines ≈ ≤48) |
| Tags, several dozen | ≈32–36 tags, ≈18 znaków each |

## 3 Inputs (count after Stage 2 decisions and ranks)
- S = summary lines (3/4/5), chosen by length per §2.
- N = bullets in main column: all non-heading bullets (main + side + earlier-roles lines + projects).
- K = KA lines rendered = Σ ceil(znaki/116) per item (reference 9: four 2-line items + one 1-line).
- Q = pill caption lines, tallest caption (reference 3).
- G = tag groups (reference 5).
- P = personal-projects block yes/no.

## 4 Procedure (fixed order)
A. Ceiling (main column, znaki):
`Cmax = 5,920 + 105·(5−S) − 73·N + 105·(9−K) + 55·(3−Q) + 380·[P=no]`
N ≤12: Cmax ≤ 415·N. Orientation per bullet ≤ ~415 znaków (5 lines): longer bullets waste space at page break.
B. Target `C = 0.9 · Cmax`. Lookup (P=yes, K=9, Q=3), C / Cmax:
| S \ N | 12 | 14 | 16 | 18 | 20 |
|---|---|---|---|---|---|
| 3 (≤355) | 4,480 / 4,980 | 4,600 / 5,110 | 4,470 / 4,960 | 4,330 / 4,820 | 4,200 / 4,670 |
| 4 (≤474) | 4,480 / 4,980 | 4,500 / 5,000 | 4,370 / 4,860 | 4,240 / 4,710 | 4,110 / 4,560 |
| 5 (≤592) | 4,480 / 4,980 | 4,410 / 4,900 | 4,280 / 4,750 | 4,150 / 4,610 | 4,010 / 4,460 |
C. Tags: ceiling `= 632 (S=5) · 660 (S=4) · 687 (S=3), + 27·(9−K) + 15·(3−Q) + 40·(5−G)`; target = 0.9 · ceiling.
D. Split C between blocks. P=yes: main role 75% · side positions + earlier-roles block 10% · projects 15%. P=no: 87% / 13% / 0. Side-role bullets (≈200 each) are paid from 10%; any excess from main role. `N_main = round(C_main / 290)` (gives 8–12 for C_main 2,350–3,500).
E. Average bullet `avg = C_block / n_block`. 230–330 = normal. <230: too many bullets → Stage 2 adds ranks, lowest first, until avg ≥230 or floors (Stage 2 rule 8) stop it. >330: budget loose, no SKRÓĆ needed.
F. Element target `t_i`. ZOSTAJE: `t_i = s_i` (s = znaki in src; wording edits only, ±10%). SKRÓĆ: `t_i = f · s_i`, `f = (C_block − Σ_ZOSTAJE s) / Σ_SKRÓĆ s`, clamped 0.5–1.0; PAE points keep problem + effect + metric (actions shortened first). List bullets stay ≈110–170. Invariant = block sum; one element may run long if another in same block runs short.
G. Over target, in order: (1) filler and repetition; (2) SKRÓĆ bullets down to f = 0.6; (3) ranked elements ascending (Plan ranks) until Σ ≤ Cmax. Between C and Cmax: allowed only if no further fit step improves block. Above Cmax after all ranks: report "ponad Cmax".
H. Fit loop (Stage 3A §2): before every edit headroom = limit − current Σ; edits are planned by delta on edited snippets, then one full count.

## 5 Plan §9 "Budżet tekstu" (after §8; Stage 2 fills, Stage 3A reports column "Faktycznie" in its log)
| Sekcja | Cel (znaki) | Pasmo miękkie | Elementów | Faktycznie |
|---|---|---|---|---|
| Summary | tier + aim | tier | 1 | |
| Pigułki (etykieta / podpis) | 22 / 50 | ±30% | 5 | |
| KA | K lines, aim 145 per item | ±30% | 4–5 | |
| Tagi | step C | −15% … ceiling | tags count | |
| Rola główna | C_main | −15% … +10% | N_main | |
| Role poboczne + wcześniejsze | step D | ±30% | | |
| Projekty własne | step D | ±30% | | |
| Kolumna główna razem | C (Cmax in "Pasmo") | | N | |
Header row of §9 also records S, N, K, Q, G, P.

## 6 Hooks in stage prompts
- Stage 2: input + this file. Fill §9. Rule 8 simulation: Σ s_i of remaining main-column elements vs Cmax; add ranks (assignment order) until ≤ Cmax. "Docelowo bulletów" = N_main from step D.
- Stage 3A: count znaki by code, compare with §9, write to target, run fit loop (§4H); returns per-pass counts for `.log`. "Summary ≤5 lines", "bullet ≤~3 lines" read as §2 anchors.
- Batch (sub-agent): read this file as one more input; no questions; §9 goes into plan_cv.md.

## 7 Worked example
S=5, N=16, KA 4 items = 8 lines (K=8), Q=3, G=5, P=yes.
`Cmax = 5,920 − 1,168 + 105 = 4,857` · `C = 4,370` → main role 3,280 (11 bullets × ≈298) · side + earlier 440 (2 × ≈220) · projects 660 (3 × ≈220) · tags ceiling 659, target ≈590.

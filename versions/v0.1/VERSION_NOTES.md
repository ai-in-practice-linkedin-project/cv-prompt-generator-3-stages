# Version v0.1

Date: 2026-12-22
Files in this snapshot: Etap1_Mapa_oferty_AKTUALNA_v14.md, Etap2_Plan_AKTUALNA_v22min.md, Etap3A_Writer_AKTUALNA_v6min.md, Etap3B_Assembly_AKTUALNA_v3min.md, Prompt_CV_Budzet_Tekstu.md, SKILL3G_Budzet_min.md
Models tested: none recorded in this repository; no model compatibility claim.

## Version delta

First approved version of the staged CV prompt chain: offer map (Stage 1), plan (Stage 2), text budget,
writer (Stage 3A), assembly (Stage 3B) and the skill that runs them.

## Architectural rationale

The four stage prompts are byte-for-byte copies of the files in `sources/original/_AKTUALNE_INSTRUKCJE/`.
`Prompt_CV_Budzet_Tekstu.md` has the same content as `sources/original/0051_Prompt_CV_Budzet_Tekstu_v8_min.md`;
it keeps this fixed file name because the skill takes the text budget only from a file with that name.

## Resolved issues

No version had been approved, so `versions/` and `deliverables/` held no documents of the chain.

## Approval
Approved by the owner on 2026-12-22.

## Known limits

No tests and no tested models are recorded for this version. `SKILL3G_Budzet_min.md` was delivered by the
owner for this version and has no copy in `sources/`.

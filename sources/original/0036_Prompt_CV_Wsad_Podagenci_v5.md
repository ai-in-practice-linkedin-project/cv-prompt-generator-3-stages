# ORCHESTRATOR: Batch Pipeline
- Run isolated sub-agent per JD (clean session).
- Inputs: `master_cv_pl.txt`/`master_cv_en.txt`, JD, Phase 2, Phase 3, `candidate_agreements.md`.
- Rules: Zero hallucination (Master CV source only; report gaps). Zero questions (fully autonomous, conservative interpretation, log doubts to `report.md`). One offer = one sub-agent = one output dir.
- Defaults: HTML+PDF, JD language, parallel 3.
- Output: `mapa_oferty.md`, `plan_cv.md`, CV (HTML/PDF ≤ 2 pages, `pdfinfo`), `report.md`.
- Return Line: `STATUS=OK|DECISION|ERROR | HTML=... | PDF=... | PAGES=n | ATS=n% | CONTRAST=x:1 | GAPS=... | TO_CONFIRM=n`
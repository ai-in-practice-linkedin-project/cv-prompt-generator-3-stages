# ORCHESTRATOR: Multi-Agent CV Batch Pipeline

1. Uruchom osobnego podagenta dla każdej oferty pracy w dedykowanej, czystej sesji.
2. Przekaż podagentowi wyłącznie:
   - Czysty plik Master CV (`master_cv_pl.txt` lub `master_cv_en.txt`).
   - Treść docelowej oferty pracy (Job Description).
   - Instrukcje Etapu 2 oraz Etap 3.
3. Bezwzględny zakaz zmyślania faktów (Zero Hallucination) – brak pokrycia w Master CV zgłoś jako lukę w raporcie.
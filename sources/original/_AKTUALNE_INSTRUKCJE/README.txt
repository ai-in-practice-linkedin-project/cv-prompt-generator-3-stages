AKTUALNE INSTRUKCJE — CV Prompt Generator (3 etapy)
==========================================================

Aktualny, używany łańcuch 3 promptów (każdy etap to osobny prompt, w kolejności):

1) Etap1_Mapa_oferty_AKTUALNA_v14.md
   - analiza oferty pracy -> "Mapa oferty" (wejście Etapu 2).
   - źródło: 0009_Prompt_CV_Etap1_Mapa_oferty_v14.md (odnaleziony w folderze
     03_Algorytm_Oceny_Ofert_Pracy_SFIA9, gdzie trafił przez pomyłkę przy
     sortowaniu — merytorycznie to część tego pipeline'u, nie SFIA9).
     Pełna historia (v12, v13, v14) jest w podfolderze
     "_z_folderu_03_Etap1_Mapa_oferty" w tym projekcie.

2) Etap2_Plan_AKTUALNA_v22min.md
   - Mapa oferty + CV bazowe -> Plan CV (co zostaje/skraca się/odpada).
   - źródło: 0052_Prompt_CV_Etap2_Plan_v22min.md

3) Etap3A_Writer_AKTUALNA_v6min.md
   - Plan + budżet znaków -> tekst CV dopasowany do budżetu (subagent).
   - źródło: 0053_Prompt_CV_Etap3A_Writer_Budzet_v6_min.md

4) Etap3B_Assembly_AKTUALNA_v3min.md
   - tekst z 3A + szablon HTML -> finalny plik CV w HTML.
   - źródło: 0054_Prompt_CV_Etap3B_Assembly_Budzet_v3_min.md

UWAGA: w głównym folderze projektu jest też osobna, równoległa ścieżka
"Prompt_Generator_CV_v14_GPT..." (pliki 0055-0074) — to warianty tego samego
pomysłu dostosowane pod ChatGPT (inny format/limit znaków), rozwijane
równolegle do powyższego 3-etapowego łańcucha. Jeśli chcesz, mogę je też
oznaczyć jako osobny, "aktualny" wariant GPT.

Osiem plików "INSTRUKCJE_PROJEKTU" / "WYKONAWCZE_INSTRUKCJE_PROJEKTU" /
"META_INSTRUKCJE_PROJEKTU" (dawne numery 0075-0082), które wcześniej leżały
w TYM folderze, zostały przeniesione (skopiowane) do folderu
"01_AI_Delivery_Orchestrator_Blueprint" — treściowo dotyczą tamtego projektu,
nie generatora CV.

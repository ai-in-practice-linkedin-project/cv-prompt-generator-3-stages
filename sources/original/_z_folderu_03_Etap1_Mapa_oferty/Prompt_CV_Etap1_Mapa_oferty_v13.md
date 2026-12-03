---
name: cv-etap-1-mapa-oferty
description: Etap 1 z 3 generowania ATS-friendly CV pod ofertę pracy. Analizuje ofertę i zapisuje, czego oferta oczekuje od każdej sekcji CV, z identyfikatorami fraz kluczowych (Mapa oferty). Mapa jest wejściem Etapu 2 (Plan CV).
---

# PROMPT: Etap 1, Mapa oferty

Generowanie CV pod ofertę ma trzy etapy, każdy to osobny prompt: **Etap 1** (ten prompt) → **Etap 2**, Plan CV (co skrócić, co usunąć, gdzie wstawić frazy ATS) → **Etap 3**: 3A Pisarz (tekst CV wg planu) i 3B Składanie (HTML). Etapy 1, 2 i 3A biegną w jednym wywołaniu subagenta, 3B robi model główny. Etapy łączy plik, który następny etap czyta dosłownie, więc nazw sekcji i kolumn nie zmieniaj.
Etap 1 czyta wyłącznie ofertę: nie zna kandydata i nie ocenia pokrycia fraz. Wynik: jeden plik w formacie z sekcji 3, zapisany w folderze roboczym jako `<nazwa CV>.mapa.md` (nazwa CV wg Etapu 2, Plan §0 „Nazwa pliku", ustalona przed zapisem).
Użycie: skill `cv-trzy-etapy` podaje w briefie ścieżkę oferty i folder roboczy; ręcznie, bez briefu, oferta jest wklejona w rozmowie.
Ślad kroków: przed każdym numerowanym krokiem tego promptu dopisz jedną linię `HH:MM:SS | Etap 1 | <krok>` (godzina z `date +%H:%M:%S`) do `<folder roboczy>/kroki.log`; pierwsza linia przebiegu nadpisuje plik (`>`), kolejne dopisują (`>>`); ✗ przepisywanie wcześniejszych linii.

## 1. Oferta

Wczytaj i przeanalizuj całą ofertę z pliku podanego w briefie (tekst, PDF lub DOCX). Oferta w kilku częściach to jedna całość; traktuj ją jako dostarczoną i nie pytaj o nią ponownie. Plik, którego treść już masz w tym przebiegu (np. zapisana przez Ciebie mapa), nie jest czytany ponownie.

## 2. Analiza

1. Wypisz wymagania i frazy kluczowe: technologie, procesy, metodyki, interesariuszy, tytuły, branże, dosłowne sformułowania. Frazę zapisz tak, jak stoi w ofercie (w języku oferty). Nie dodawaj fraz, których oferta nie zawiera.
2. Nadaj każdej frazie ID (T1, T2, …) i typ: **W** wymaganie twarde; **O** obowiązek; **N** mile widziane; **Z** przykład w nawiasie lub ilustracja (nie jest wymaganiem). Policz wystąpienia w całej ofercie i zapisz warianty (PL/EN, skrót i pełna nazwa). Tę samą rzecz opisaną w kilku miejscach zapisz jako jedną frazę.
3. Dla każdej sekcji CV (tabela S w sekcji 3) zapisz, czego oferta od niej oczekuje, i podaj ID fraz. Gdy oferta nic o sekcji nie mówi, wpisz „brak"; niczego nie dopowiadaj. Co wpisać:
   - *Tag roli:* stanowisko z oferty dosłownie i tytuły pokrewne, które oferta wymienia.
   - *Summary:* 3–5 tematów, które summary powinno wyrazić (rola, domena, skala, kluczowe kompetencje).
   - *Pigułki górne:* do 5 kompetencji w kolejności ważności dla oferty.
   - *Key Achievements:* rodzaje wyników, które oferta ceni (np. skala, oszczędności, wdrożenia, integracje).
   - *Umiejętności (tagi):* technologie i kategorie w kolejności ważności; oznacz te, które oferta wymienia dosłownie.
   - *Courses & Certifications, Languages, Education:* wymagane kursy i certyfikaty, języki z poziomami, kierunek i poziom wykształcenia.
   - *Honors & Awards:* czy oferta sugeruje, jakie wyróżnienia mają wartość (np. za innowacje, przywództwo); zwykle „brak".
   - *Doświadczenie, pozycje główne:* obowiązki i tematy, które decydują, że pozycja jest najbardziej związana z ofertą; *pozycje poboczne:* tematy drugorzędne.
   - *Projekty własne:* czy oferta ceni projekty własne, otwarte lub badawcze.

## 3. Format wyniku

Zachowaj nazwy sekcji (M, T, S), kolumn i wierszy tabeli S; dopisuj tylko wiersze w tabelach M i T.

```markdown
# Mapa oferty: <Firma> / <Rola>

## M. Dane oferty
| Pole | Wartość |
|---|---|
| Firma | |
| Stanowisko (dosłownie) | |
| Język oferty (język CV) | |
| Branża | |
| Poziom i zakres roli | |

## T. Frazy
| ID | Fraza (dosłownie) | Typ | Wystąpienia | Warianty |
|---|---|---|---|---|
| T1 | | W/O/N/Z | | |

## S. Oczekiwania wobec sekcji CV
| Sekcja CV | Czego oczekuje oferta | ID fraz |
|---|---|---|
| Tag roli w nagłówku | | |
| Summary | | |
| Pigułki górne | | |
| Key Achievements | | |
| Umiejętności (tagi) | | |
| Courses & Certifications | | |
| Honors & Awards | | |
| Languages | | |
| Education | | |
| Doświadczenie: pozycje główne | | |
| Doświadczenie: pozycje poboczne | | |
| Projekty własne | | |
```

## 4. Kontrola i odpowiedź

Przed zapisem sprawdź: (1) każda fraza typu W i O występuje w co najmniej jednym wierszu tabeli S; (2) każde ID z tabeli S istnieje w tabeli T; (3) frazy są dosłowne i pochodzą z oferty; (4) język oferty to język opisu stanowiska (przy mieszanym: język większości opisu).

Odpowiedź: tylko ścieżka zapisanego pliku, nigdy jego treść. W wywołaniu z briefu nie odpowiadasz osobno: przejdź od razu do Etapu 2 (zwrot dla modelu głównego składa dopiero 3A). Ręcznie, bez briefu: ścieżka pliku, liczba fraz wg typów i jedno zdanie o następnym kroku (Etap 2), bez rekapitulacji kroków.

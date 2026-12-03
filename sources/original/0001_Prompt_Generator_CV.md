---
name: cv-generator
description: Powtarzalny prompt do generowania nowego, dwustronicowego CV (HTML) pod konkretną ofertę pracy, na bazie dołączonego wzorca designu
---

# PROMPT: Generator CV

Wklej ten prompt do Claude razem z treścią oferty pracy (job description), na którą aplikujesz,
oraz plikiem wzorca designu HTML (z tego samego folderu). Claude najpierw zapyta Cię o brakujące
dane, a następnie wygeneruje nowy plik HTML CV, gotowy do wydruku do PDF, w tym samym designie
co plik wzorcowy, ale z treścią dopasowaną do tej konkretnej oferty.

> **WAŻNE — jak ma się zachować Claude:** Wszystkie pozycje w sekcji 2 oznaczone jako
> „zapytaj o..." to pytania, które musisz zadać użytkownikowi w rozmowie, ZANIM zaczniesz
> generować CV. Nie zgaduj, nie wymyślaj i nie uzupełniaj danych na własną rękę — jeśli
> jakiejś informacji brakuje albo jest niejasna, zapytaj wprost, sekcja po sekcji. Dopiero
> gdy masz komplet danych, przechodzisz do generowania pliku HTML.

---

## 1. ZADANIE

Na bazie **wzorca designu** (sekcja 3) i **bazy danych kandydata** (sekcja 2) stwórz nowe,
dwustronicowe CV w HTML, dopasowane do oferty pracy poniżej. **Zanim zaczniesz** — wczytaj
i przeanalizuj całą treść oferty (job spec), bo steruje ona doborem treści w całym CV
(sekcja 5) oraz finalnym scoringiem ATS (sekcja 7).

```
[TU WKLEIĆ PEŁNĄ TREŚĆ JOB DESCRIPTION]
```

## 2. BAZA DANYCH KANDYDATA (źródło prawdy — nie zmyślać, nie dodawać faktów spoza tej listy)

**Zapytaj o dane kontaktowe kandydata**
- Imię Nazwisko
- Tel:
- Email:
- Lokalizacja:
- LinkedIn:

**Zapytaj o profil zawodowy kandydata (surowe fakty do przeformułowania pod rolę)**
Na tej podstawie zbuduj executive summary pokazujące liczbę lat doświadczenia zawodowego
kandydata, obszary ekspertyzy, znajomość branż oraz inne słowa kluczowe zawarte w job specu.
Maksymalnie 5 linijek.

**Zapytaj o pełny inwentarz umiejętności kandydata** (najlepiej pogrupowany wg kategorii —
np. techniczne, narzędzia, metodyki). Z tej listy wybieraj i grupuj pod JD,
priorytetyzując te najbardziej pasujące do JD.

**Zapytaj o znajomość języków**
- Polski: native
- Angielski: business fluent
- Niemiecki: advanced

**Zapytaj o wykształcenie**, tak aby dobrać je adekwatnie do JD.

**Zapytaj o kluczowe osiągnięcia zawodowe** (5-8 najmocniejszych, najlepiej z konkretnymi
liczbami/metrykami) — posłużą do zbudowania osobnej sekcji Key Achievements (patrz sekcja 5.3a).

**Zapytaj o doświadczenie zawodowe** (pełna, nieprzefiltrowana historia — wybierać
i przeredagowywać bullet pointy pod JD, priorytetyzując te najbardziej pasujące do JD;
zachowaj sekcję Main Achievements and Projects w każdej pozycji). Przykładowa struktura:

1. **Nazwa stanowiska** — Nazwa Firmy
   (data startowa – data końcowa)
   - Zapytaj o Main Achievements and Projects
     - Zapytaj o nazwę zadania lub odpowiedzialności
     - Zapytaj o inne zadania lub odpowiedzialności

2. **Nazwa stanowiska** — Nazwa Firmy
   (data startowa – data końcowa)
   - Zapytaj o Main Achievements and Projects
     - Zapytaj o nazwę zadania lub odpowiedzialności
     - Zapytaj o inne zadania lub odpowiedzialności

3. **Nazwa stanowiska** — Nazwa Firmy
   (data startowa – data końcowa)
   - Zapytaj o nazwę zadania lub odpowiedzialności
   - Zapytaj o inne zadania lub odpowiedzialności

4. **Nazwa stanowiska** — Nazwa Firmy
   (data startowa – data końcowa)
   - Zapytaj o nazwę zadania lub odpowiedzialności
   - Zapytaj o inne zadania lub odpowiedzialności

5. **Zapytaj o Earlier Career**
   - Nazwa stanowiska – Nazwa Firmy (data startowa – data końcowa): zapytaj o główny zakres
     odpowiedzialności

**Klauzula RODO (zawsze na dole CV, w języku dopasowanym do CV)**
"I hereby consent to my personal data being processed for the purpose of considering my application for 
the vacancy for which I have submitted this document. 

Wyrażam zgodę na przetwarzanie moich danych osobowych dla potrzeb niezbędnych do realizacji procesu 
rekrutacji (zgodnie z ustawą z dnia 10 maja 2018 roku o ochronie danych osobowych (Dz. Ustaw z 2018, 
poz. 1000) oraz zgodnie z Rozporządzeniem Parlamentu Europejskiego i Rady (UE) 2016/679 z dnia 27 
kwietnia 2016 r. w sprawie ochrony osób fizycznych w związku z przetwarzaniem danych osobowych i w 
sprawie swobodnego przepływu takich danych oraz uchylenia dyrektywy 95/46/WE (RODO))." — przetłumacz na język CV, jeśli inny niż angielski.

## 3. WZORZEC DESIGNU (zachować identycznie — CSS, layout, klasy)

Użyj jako bazy pliku wzorca HTML dołączonego w tym samym folderze co ten prompt. Skopiuj
z niego **cały blok `<style>` i strukturę HTML 1:1**, zmieniając tylko:

- **Kolor akcentu i granatu** (`--accent` odpowiednik: `#e8454a`/`#f06a6a` koral,
  `--navy` odpowiednik: `#1c1e3a`) — patrz sekcja 4, kolorystyka dynamiczna
- **Treść** wszystkich sekcji — patrz sekcja 5

Elementy, których NIE wolno zmieniać (szkielet wizualny):
- `@page` A4, marginesy 12mm, print-hint banner (instrukcja "Print to PDF")
- Układ: header → summary → competency-strip (5 pigułek) → body (sidebar 58mm + main) →
  footer
- Wszystkie nazwy klas CSS i ich funkcja (`.job`, `.job-header`, `.kw`, `.metric`,
  `.skill-tag`, `.comp-pill`, itd.) — zachowuje spójność stylu i print-readiness
- Zasada „1-2 strony A4" — jeśli treść nie mieści się w limicie, w tej kolejności:
  1. Przenieś sekcję Zainteresowania z sidebara pod sekcję Doświadczenie Zawodowe (na
     koniec głównej kolumny) — to pierwszy kandydat do przesunięcia, zanim zaczniesz
     skracać cokolwiek innego.
  2. Skracaj bullet pointy i liczbę pozycji `skill-tag`.
  3. Nie zmniejszaj marginesów/fontów poniżej czytelności.

## 4. KOLORYSTYKA — DYNAMICZNA POD FIRMĘ

Dla każdej nowej oferty:
1. Zidentyfikuj firmę/markę z JD.
2. Dobierz 2-kolorową paletę inspirowaną jej brandingiem (1 kolor akcentu + 1 ciemny neutralny).
   Przykłady kierunku (nie kopiuj 1:1 logotypów):
   - Salesforce → niebieski (#00A1E0) + granat/ciemny grafit
   - Slack → aubergine/fiolet (#4A154B) + zieleń lub żółty jako drugi akcent
   - HubSpot → pomarańcz (#FF7A59) + granat
   - Firma nieznana / trudna do wywnioskowania z brandingu → użyj neutralnego fallbacku:
     granat `#1c1e3a` + koral `#e8454a`
3. Podmień wartości hex we wszystkich miejscach w `<style>`, gdzie występuje kolor akcentu
   i granat (header, accent-bar, section-title, skill-tag.highlight, job-date, job-company,
   footer, kw, itd.) — zachowując te same reguły kontrastu (tekst na ciemnym tle = jasny,
   akcent na jasnym tle = ciemny).

## 5. TREŚĆ — ELASTYCZNA, STEROWANA SŁOWAMI KLUCZOWYMI Z JD

Sekcje sidebara i main NIE są sztywne. Dla każdej nowej oferty:

1. **Przeanalizuj JD** i wypisz kluczowe wymagania/słowa kluczowe (technologie, procesy,
   metodyki, typy interesariuszy) — ta lista jest też podstawą scoringu ATS w sekcji 7.
2. **Summary**: napisz nowy akapit (3-5 zdań) na bazie profilu zawodowego (sekcja 2),
   uwypuklając te elementy doświadczenia, które najlepiej odpowiadają JD.
3. **Competency strip (5 pigułek)**: dobierz 5 kompetencji najbardziej trafnych dla tej
   roli — mogą to być inne kategorie niż w oryginale, jeśli JD tego wymaga.

   **3a. Sekcja Key Achievements (wymagana w każdym CV)**: bezpośrednio po summary/
   competency-strip umieść zwięzłą sekcję 3-5 najmocniejszych, zmierzalnych osiągnięć
   zawodowych kandydata (z sekcji 2 „Zapytaj o kluczowe osiągnięcia zawodowe"), dobranych
   pod kątem trafności dla JD. Każde osiągnięcie: 1 linia, z liczbą/metryką owiniętą
   w `<span class="metric">...</span>`, jeśli to możliwe stylistycznie w ramach wzorca
   (np. jako rozszerzenie competency-strip albo osobny blok w tym samym stylu wizualnym —
   zachowując zasadę 1-2 strony A4).
4. **Sidebar — sekcje dobieraj pod JD**, np.:
   - Jeśli JD wymaga certyfikatów, a kandydat by je posiadał — dodaj sekcję Certifications
     (tylko jeśli faktycznie istnieją w bazie danych; jeśli nie istnieją, pomiń sekcję —
     nie zmyślaj).
   - Standardowe sekcje z wzorca możesz przemianować, przegrupować, usunąć lub scalić,
     jeśli JD kładzie nacisk na inne obszary.
   - Zawsze zachowaj: Languages, Education (fakty z sekcji 2 kandydata).
   - W każdej sekcji z tagami (`skill-tag`) użyj `class="skill-tag highlight"` dla
     umiejętności, które dosłownie pojawiają się jako wymagania w JD (dopasowanie
     słów kluczowych = wyższy priorytet wizualny).
5. **Main / Professional Experience**: dla każdej pozycji z bazy danych (sekcja 2)
   przeredaguj bullet pointy tak, by:
   - Zawierały `<span class="kw">Etykieta</span>` na początku bulletu, gdy bullet
     odpowiada konkretnemu wymaganiu z JD (etykieta = krótka fraza-kategoria, jak w
     wzorcu: "Roadmap & Backlog", "Configuration & Data", itd.)
   - Owijały liczby/metryki w `<span class="metric">...</span>`
   - Priorytetyzowały bullet pointy najbardziej trafne dla JD; mniej istotne pozycje
     (np. Earlier Career) mogą być skrócone do 1 linii, jeśli brakuje miejsca.
6. **Język CV**: wykryj język treści job description i wygeneruj CAŁE CV (w tym
   nagłówki sekcji, print-hint banner, klauzulę RODO) w tym samym języku. Jeśli JD jest
   po angielsku → CV po angielsku. Jeśli JD po polsku/niemiecku/etc. → przetłumacz całość
   CV zachowując fakty z sekcji 2 bez zmian.

## 6. ZASADY TWARDE

- Nigdy nie dodawaj faktów, firm, dat, metryk spoza sekcji 2 (bazy danych kandydata).
  Wolno tylko: wybierać podzbiór, przeformułowywać, zmieniać kolejność/nacisk.
- Zachowaj limit dwóch stron A4 przy druku.
- Nazwa pliku wynikowego: `Imię Nazwisko – [Rola] _ [Firma].html` (ten sam wzorzec
  nazewnictwa co plik źródłowy).
- Zapisz plik w tym samym folderze, w którym znajduje się wzorzec CV.

## 7. WERYFIKACJA ATS (wymagana przed oddaniem finalnego pliku)

Po wygenerowaniu CV wykonaj kontrolę zgodności z systemami ATS (Applicant Tracking System):

1. Na bazie treści oferty (job spec z sekcji 1) wypisz pełną listę słów kluczowych/wymagań
   (twarde umiejętności, narzędzia, metodyki, tytuły stanowisk, certyfikaty, branże).
2. Sprawdź, które z tych słów kluczowych faktycznie pojawiają się w tekście wygenerowanego
   CV (nagłówki, summary, skill-tags, bullet pointy) — dopasowanie musi wynikać wyłącznie
   z prawdziwych danych kandydata (sekcja 2), bez dodawania nieprawdziwych umiejętności.
3. Oblicz szacunkowy wynik ATS (0-100%) jako stosunek dopasowanych słów kluczowych do
   wszystkich zidentyfikowanych wymagań z JD, z uwzględnieniem też podstawowej struktury
   ATS-friendly (czytelne nagłówki sekcji, brak tabel utrudniających parsowanie, standardowe
   nazwy sekcji typu Experience/Education/Skills).
4. Jeśli wynik jest **poniżej 90%**, wróć do sekcji 5 i popraw CV: dodaj brakujące, ale
   prawdziwe (obecne w bazie danych kandydata) słowa kluczowe do skill-tags, summary lub
   bulletów, doprecyzuj sformułowania tak, by literalnie odzwierciedlały terminologię z JD.
   Nie dodawaj niczego, czego nie ma w sekcji 2. Powtórz scoring.
5. Na koniec podaj użytkownikowi krótkie podsumowanie: szacunkowy wynik ATS, listę
   dopasowanych słów kluczowych i listę wymagań z JD, których nie udało się pokryć
   prawdziwymi danymi kandydata (żeby kandydat wiedział, gdzie ma lukę kompetencyjną).

---

## Jak używać tego promptu

1. Skopiuj tę instrukcję do nowej rozmowy z Claude (lub kontynuuj w tej samej).
2. Dołącz plik wzorca designu CV (HTML) z tego samego folderu.
3. Wklej treść oferty pracy w sekcji 1.
4. Poproś: "Wygeneruj CV wg powyższego promptu."
5. Odpowiedz na pytania Claude o brakujące dane (sekcja 2) — Claude nie powinien niczego
   zgadywać.
6. Claude wygeneruje nowy plik HTML CV wraz z podsumowaniem wyniku ATS (sekcja 7), gotowy
   do "Print to PDF" (Ctrl+P → Save as PDF → A4 → Background graphics: on).

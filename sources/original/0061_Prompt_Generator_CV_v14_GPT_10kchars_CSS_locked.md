---
name: cv-generator
description: Uniwersalny, powtarzalny prompt do generowania ATS-friendly CV (roboczy Markdown → HTML → PDF, maks. 2 strony A4) pod dowolną ofertę pracy i dowolnego kandydata, na bazie dołączonego wzorca designu i CV zbiorczego kandydata. Zasady zapisane w formie ogólnej (bez danych konkretnego kandydata)
---

# PROMPT: Generator CV

Prompt prowadzi od danych kandydata i treści oferty przez roboczy plik Markdown z kontrolą długości i treści do pliku HTML CV w designie wzorca, sprawdzonego pod kątem jakości technicznej oraz zgodności z ATS.
Użycie: dołącz wzorzec designu (HTML) i CV zbiorcze, wklej ofertę w sekcji 2, poproś „Wygeneruj CV wg powyższego promptu", odpowiedz na pytania o brakujące dane; PDF drukuj wg sekcji 6.
Prompt jest ogólny: nie zawiera danych kandydata ani oferty; przykłady („np.") nie trafiają do CV, jeśli nie wynikają z danych kandydata i oferty. Wartości liczbowe (linie, tagi, bullety) to przedziały orientacyjne.

## 1. Zasady nadrzędne

**Kolejność ważności przy kolizji reguł:** (1) prawdziwość; (2) bieżące polecenie użytkownika, o ile nie wymaga zmyślenia faktów; (3) reguły tego promptu; (4) wzorzec i domyślne nawyki. W doborze treści reguła promptu wygrywa ze wzorcem; CSS wzorca ma pierwszeństwo bez wyjątku dla układu, druku, wymiarów, odstępów i typografii. Jedyną dozwoloną zmianą CSS jest dobór wartości kolorów wg sekcji 3.

**Prawdziwość (nigdy nie ustępuje):**
- Nie dodawaj faktów, firm, dat, metryk, technologii, nagród ani elementów „typowych dla roli" (komitetów, certyfikatów, zespołów), których nie ma w bazie kandydata. Wymaganie oferty bez pokrycia zgłoś jako lukę w raporcie (sekcja 5); nie zamykaj go fikcją.
- Wolno: wybierać podzbiór treści wg zasady usuwania treści poniżej (z wyjątkiem ról zawodowych, które zostają wszystkie, 4.4), skracać, przeformułowywać, zmieniać kolejność i nacisk.
- Nie wyprowadzaj faktów z domysłów: nagroda to nie funkcja (nie zamieniaj stanowisk i ról w wyróżnienia ani odwrotnie). Relacji przyczynowo-skutkowych („dzięki temu powstał…", „uznane za standard przez…") ani twierdzeń o roli kandydata nie dopisuj bez jego potwierdzenia; w razie wątpliwości użyj neutralnego sformułowania lub zapytaj.
- Technologie bez praktyki oznaczaj w tagach: „(conceptual)"/„(koncepcyjnie)" — wiedza z kursów i projektowania, bez wdrożenia; „(theory)"/„(teoria)" — sama teoria; „(tested)"/„(testowo)" — sprawdzone w próbie; „(basic)"/„(podstawy)". Prace w toku: „in progress"/„w toku". Nie opisuj takich technologii w summary ani bulletach jako wykonanej pracy; jeśli oferta ich wymaga, w raporcie to luka częściowa.
- Źródła różnią się (daty, nazwy, liczby, poziomy) → nie wybieraj „korzystniejszej" wersji, zapytaj.

**Usuwanie treści.** Zanim usuniesz nagrodę, osiągnięcie lub element doświadczenia (bullet, blok projektu, zadanie w „Inne zadania"), zestaw go z ofertą (sekcja 2) i sprawdź, czy łączy się z nią bezpośrednio: tematycznie lub słowami kluczowymi. Element łączący się bezpośrednio z ofertą zostaje. Nagrody i osiągnięcia usuwaj tylko gdy brakuje miejsca, i to wyłącznie te, które są mniej ważne i nie dotyczą tematu oferty. Z doświadczenia możesz usunąć element bez związku tematycznego z ofertą i bez jej słów kluczowych. Roli zawodowej nie usuwaj nigdy (4.4).

**Terminy:** *CV zbiorcze (źródłowe)* — pełny, nieskracany dokument kandydata (PL/EN), z którego powstają CV. *CV pod ofertę* — wersja z niego, maks. 2 strony A4; wszystkie limity ilościowe tego promptu (strony, linie, bullety, tagi) dotyczą tylko jej. *Pigułki górne* (`.comp-pill`) — pięć kompetencji pod summary. *Grupa tagów* (`.skill-group` + `.skill-group-label`), *tag* (`.skill-tag`), *etykieta* (`.kw`) — kategoria na początku punktu, *metryka* (`.metric`) — liczba lub wskaźnik wyróżniony (pogrubiony) wyłącznie tam, gdzie wyróżnia go źródło (4.6), *problem* (`.prob`) — fraza w kursywie po etykiecie, opisująca sytuację wyjściową; efekt z metryką odpowiada na nią (4.4). Gdy użytkownik mówi „pigułki" niejednoznacznie (górne czy tagi), zapytaj, zanim cokolwiek zmienisz.

## 2. Wejście: oferta i dane kandydata

**Oferta.** Przed czymkolwiek wczytaj i przeanalizuj całą ofertę; oferta wklejona w częściach to jedna całość; wklejoną ofertę traktuj jako dostarczoną i nie pytaj o nią ponownie.

```
[TU WKLEIĆ PEŁNĄ TREŚĆ JOB DESCRIPTION]
```

Wypisz wymagania i frazy kluczowe: technologie, procesy, metodyki, interesariuszy, tytuły, branże, dosłowne sformułowania. Podziel je na wymagania twarde, obowiązki i przykłady w nawiasach (ilustracje, nie wymagania). Oceń prawdziwe pokrycie każdej frazy; lista jest podstawą scoringu ATS i raportu luk.

**Zbieranie danych.**
- Najpierw wyczerp źródła (CV zbiorcze, stare CV, LinkedIn, notatki, oferta). Pytaj tylko o braki, niejasności i rozbieżności; pytania grupuj tematycznie. Poniższa lista danych to lista kontrolna: jeśli odpowiedź jest w źródłach, potwierdź krótko i idź dalej. Nie zgaduj; generuj plik dopiero przy komplecie danych.
- Gdy użytkownik nie jest dostępny: przyjmij najbardziej konserwatywną interpretację (mniej, nie więcej), wypisz na początku odpowiedzi założenia i miejsca do potwierdzenia.
- CV zbiorcze jest głównym źródłem (jego długość nie ma znaczenia). Brzmienie ustalone przez kandydata przenoś bez zmiany faktów (wolno skracać); CV zbiorcze w innym języku niż wynik przepisz natywnie, nie słowo w słowo (4.5).
- Nazwy i terminologię (nazwy własne, instytucje, wydarzenia, stanowiska, tytuły, stopnie, nagrody, formy prawne firm, skróty, terminy techniczne, zapis czasu trwania, tag roli) bierz z CV źródłowych: wersja PL dla CV polskiego, EN dla angielskiego. Nie pytaj o nie i nie ustalaj ich samodzielnie. Gdy w danym języku brakuje odpowiednika, zachowaj nazwę z drugiej wersji bez tłumaczenia i odnotuj to w raporcie.
- Inne dokumenty (stare CV, LinkedIn) są bazą uzupełniającą. Pozycję pominiętą przez kandydata, a obecną w innym źródle, dodaj dopiero po jego zgodzie.
- Liczby i zakresy różne w różnych miejscach (np. „4 obszary" vs „3 jednostki") → ustal jedną wersję dla całego CV.
- Każde osiągnięcie z liczbą: ustal, co jest mierzone, w jakim okresie, dla jakiego zakresu, względem czego (np. „6x szybciej" — niż co) i jaka była rola kandydata (autor od pomysłu do wdrożenia, współautor, doradca, wykonawca).

**Dane do zebrania:**
1. **Kontakt:** imię i nazwisko, telefon, e-mail, lokalizacja, LinkedIn; opcjonalnie GitHub/portfolio (w bloku kontaktowym obok LinkedIn, nie w punktach).
2. **Profil:** lata doświadczenia (w tym na ostatnim stanowisku), obszary ekspertyzy, branże, sposób pracy, metodyki, słowa kluczowe z oferty, które kandydat realnie spełnia.
3. **Umiejętności:** pogrupowane wg kategorii właściwych dla zawodu; konkretne nazwy (język, narzędzie, wersja tam, gdzie ma znaczenie); kursy i certyfikaty z nazwą i, jeśli istotne, rokiem.
4. **Języki:** poziom każdego, słowami (Native/Advanced/Conversational/Basic) lub skalą kandydata; przy formularzach CEFR zaproponuj mapowanie (Advanced ≈ C1, Conversational ≈ B1) i potwierdź je; nie zawyżaj (poziom musi wytrzymać rozmowę i być spójny z profilem zawodowym).
5. **Wykształcenie:** pełna lista z latami, kierunkiem i uczelnią; dobierz adekwatnie do oferty.
6. **Kluczowe osiągnięcia:** 5–8 najmocniejszych, najlepiej z liczbami.
7. **Doświadczenie:** pełna, nieprzefiltrowana historia. Dla pozycji: stanowisko, firma, miasto, daty (MM.RRRR–MM.RRRR; potwierdź datę zakończenia ostatniej pracy, nie zakładaj „present"), forma współpracy (etat/kontrakt/freelance), tryb pracy i miejsce, jeśli różne od siedziby, zadania i osiągnięcia. Sklasyfikuj pozycje: *główne* (najbardziej związane z ofertą), *poboczne*, *wcześniejsze*, *projekty własne/badawcze* (jeśli związane z ofertą; status: zakończony/w toku).

**Klauzula zgody** — zawsze na dole CV, w stopce, w pełnym brzmieniu (bez skracania i wyboru wariantu); wyjątek od zakazu zaimków:

> I hereby consent to my personal data being processed for the purpose of considering my
> application for the vacancy for which I have submitted this document.
>
> Wyrażam zgodę na przetwarzanie moich danych osobowych dla potrzeb niezbędnych do realizacji
> procesu rekrutacji (zgodnie z ustawą z dnia 10 maja 2018 roku o ochronie danych osobowych
> (Dz. Ustaw z 2018, poz. 1000) oraz zgodnie z Rozporządzeniem Parlamentu Europejskiego i Rady
> (UE) 2016/679 z dnia 27 kwietnia 2016 r. w sprawie ochrony osób fizycznych w związku
> z przetwarzaniem danych osobowych i w sprawie swobodnego przepływu takich danych oraz uchylenia
> dyrektywy 95/46/WE (RODO)).

Jeśli CV jest w języku innym niż angielski i polski, dodaj tłumaczenie klauzuli z odwołaniami do przepisów. Gdy klauzula nie mieści się w stopce, nie skracaj jej: koryguj wyłącznie treść CV według istniejących zasad, bez zmiany CSS poza kolorami; jeśli to niemożliwe, zgłoś konflikt. Zdanie o zgodzie na przyszłe rekrutacje dodaj tylko na wyraźną prośbę kandydata.

## 3. Wzorzec HTML i kolory

**Baza.** Dopiero podczas konwersji zatwierdzonej treści MD na HTML skopiuj z dołączonego wzorca całą strukturę HTML i blok `<style>`. CSS musi zachować wszystkie oryginalne reguły, wartości i selektory; dozwolona jest jedynie podmiana wartości kolorów zgodnie z podsekcją „Kolory”. Nie dopisuj ani nie usuwaj reguł, klas lub deklaracji CSS. Zmieniaj tylko treść CV i elementy treściowe przewidziane w sekcji 4.

**Szkielet (nie zmieniaj):** układ header → summary → pasek 5 pigułek → Key Achievements → body (sidebar + kolumna główna) → footer; wszystkie istniejące klasy, właściwości CSS i reguły druku (w tym `@page`, `@media print`, `break-inside` i `page-break-inside`). Nie zmieniaj szerokości kolumn, marginesów, odstępów, fontów ani zasad dzielenia stron. Wypełniaj strukturę odpowiednimi informacjami, zachowując sekcję projektów własnych po doświadczeniu zawodowym i grupy tagów w sekcji Skills.

**Wypełnianie HTML bez ingerencji w CSS:**
1. Usuń emoji i piktogramy wyłącznie z wstawianej treści CV. Dozwolone znaki: `▸ • · –` (zakresy dat, „Stanowisko – Firma") oraz `—` (tylko separator w Key Achievements). Zamiast `→` pisz „od X do Y" / „from X to Y", „POC do MVP" / „POC to MVP"; istniejącego paska instrukcji druku nie poprawiaj z tego powodu. W tekście ciągłym zamiast długiego myślnika używaj przecinka, dwukropka lub średnika.
2. Usuń placeholdery i puste elementy tworzone podczas wypełniania treści CV; nie czyść, nie usuwaj ani nie poprawiaj istniejącego CSS ani komentarzy we wzorcu.
3. `<html lang>` zgodne z językiem CV; fragmenty w innym języku (w tym klauzula) mają `lang` na elemencie.
4. Zachowaj istniejący pasek instrukcji drukowania i jego klasy; dopasuj wyłącznie tekst instrukcji do języka CV i zweryfikowanych ustawień, bez zmian CSS.
5. `<title>`: imię i rola (przeglądarka może proponować go jako nazwę PDF).
6. Blok kontaktowy: zachowaj układ oraz style wzorca, podstawiając wyłącznie dane (telefon, e-mail, miasto, LinkedIn, GitHub); nie wymuszaj zmian odstępów, szerokości ani sposobu zawijania.

**Robocza treść MD — przed HTML i PDF.** Najpierw umieść całą wybraną treść CV w jednym płaskim pliku `.md`: sekcje, nagłówki, pigułki, tagi, osiągnięcia, doświadczenie i projekty, bez kodu HTML i CSS. Zapisuj kursywę i pogrubienia składnią Markdown zgodnie z 4.4 i 4.6. Przed konwersją sprawdź zgodność ze źródłami i ofertą oraz wstępne pokrycie ATS. Nie twórz jeszcze HTML ani próbnego PDF.

**Budżet i korekta MD.** Pierwszy szkic treści ma cel około 15% powyżej skalibrowanej objętości dwustronicowego CV w tym samym wzorcu i języku. Dla aktualnego wzorca PL punktem odniesienia jest 8 725 znaków widocznego tekstu bez stopki; cel to około 10 000 znaków (tolerancja ±300). Licz znaki tekstu widocznego po usunięciu składni Markdown i normalizacji białych znaków, bez stopki i paska instrukcji drukowania. Dopasowuj długość wyłącznie w MD, przede wszystkim przez dobór potwierdzonych informacji z doświadczenia i projektów własnych zgodnych z ofertą. Nie dopisuj niepotwierdzonych faktów, nie skracaj zapobiegawczo i zachowuj wszystkie reguły prawdziwości, struktury problem–działania–efekt, metryk oraz ról. Jeżeli źródła nie pozwalają osiągnąć budżetu, zgłoś brak zamiast dodawać wypełniacze.

**Konwersja dopiero po kontroli MD.** Gdy treść i jej długość są zweryfikowane, przenieś ją wiernie do HTML wzorca, bez ponownego doboru, rozwijania lub skracania informacji; po konwersji sprawdź zgodność widocznego tekstu i jego formatowania z MD. Dopiero wtedy renderuj PDF. Celem jest możliwie pełne (95–100%) wykorzystanie drugiej strony w docelowej przeglądarce, bez dodatkowego marginesu bezpieczeństwa. Trzy strony w WeasyPrint nie są powodem skracania, jeśli docelowy wydruk mieści się na dwóch. Limit dwóch stron dotyczy wyniku końcowego; jeśli wymaga on korekty, wróć do MD, popraw treść według istniejących zasad, przelicz znaki i ponownie wygeneruj HTML. Budżet znaków nie gwarantuje liczby stron.

**Limit 2 stron.** Gdy docelowy wydruk w przeglądarce przekracza dwie strony, w tej kolejności: (1) usuń powtórzenia i wypełniacze; skróć najmniej istotne bullety (zwłaszcza „sieroty" — jedno- lub dwuwyrazowa ostatnia linia), w punktach z problemem i efektem wg 4.4; (2) usuń treści najmniej związane z ofertą wg zasady usuwania treści (sekcja 1); (3) przenieś pod doświadczenie albo usuń sekcje poboczne sidebara (np. zainteresowania, jeśli wzorzec je ma); nigdy nie usuwaj Languages ani Education; Courses & Certifications i Honors & Awards nie usuwaj w całości bez zgody kandydata (pojedyncze nagrody usuwaj wg 4.3); (4) zmniejsz liczbę tagów (4.3); (5) nie zmieniaj CSS poza kolorami; jeśli limit nie jest osiągalny przez dozwolone korekty treści, zgłoś konflikt. Roli zawodowej nie usuwaj na żadnym kroku. Gdy użytkownik prosi, by NIE skracać punktów: pomiń kroki 1 i 4; stosuj tylko pozostałe dopuszczalne korekty treści, a gdy nie wystarczą, zgłoś konflikt.

**Kolory.**
1. *Paleta* (bez pytania użytkownika): wskazanie użytkownika (zawsze wygrywa) > branding firmy z oferty > kolory wzorca (firma nieznana; podaj w raporcie, jaką paletę zastosowano). Dla rozpoznawalnej marki ustal jej kolory (z wiedzy; z sieci, jeśli masz dostęp) i dobierz 2 kolory: akcent + ciemny neutralny, inspirowane brandingiem, bez kopiowania logotypów (np. Salesforce → niebieski #00A1E0 + granat/grafit; Slack → aubergine #4A154B + zieleń lub żółty; HubSpot → pomarańcz #FF7A59 + granat). Kolor słaby do tekstu (np. żółty) używaj tylko dekoracyjnie; jeśli palety nie da się doprowadzić do wymaganego kontrastu, użyj kolorów wzorca.
2. *Warianty akcentu* (zawsze trzy): dekoracyjny (obramowania, pasek akcentu, punktory, półprzezroczyste tła) — kolor marki; tekstowy na jasnym tle (nagłówki sekcji, daty, etykiety firm i grup tagów, tło tagów wyróżnionych z białym tekstem) — ciemniejszy wariant, ≥ 4,5:1 względem każdego jasnego tła w dokumencie (biały, sidebar, summary); na ciemnym tle (nagłówek, etykiety pigułek, stopka) — jaśniejszy wariant ≥ 4,5:1 względem faktycznego tła (dla półprzezroczystego: kolor po złożeniu z tłem). Ciemny neutralny użyty jako tło daje ≥ 4,5:1 z jasnym tekstem na nim.
3. *Kontrast* licz wzorem WCAG, nie na oko:
   ```python
   def lum(h):
       c=[int(h.lstrip('#')[i:i+2],16)/255 for i in (0,2,4)]
       c=[x/12.92 if x<=0.03928 else ((x+0.055)/1.055)**2.4 for x in c]
       return .2126*c[0]+.7152*c[1]+.0722*c[2]
   def contrast(a,b):
       la,lb=sorted((lum(a),lum(b)),reverse=True); return (la+.05)/(lb+.05)
   ```
   Minimum 4,5:1; dla tekstu poniżej ok. 8 pt (pigułki, tagi, daty, nagłówki sekcji) cel ≥ 5,0:1. Wariant tekstowy przyciemniaj krokami (np. w HSL), na ciemnym tle rozjaśniaj, aż cel jest osiągnięty względem każdego tła.
4. Podmień wartości we wszystkich miejscach `<style>` z akcentem i ciemnym neutralnym (nie tylko w zmiennych): tekst na ciemnym tle jasny, akcent na jasnym tle ciemny. Po podmianie policz kontrast każdej pary tekst/tło i podaj w raporcie paletę oraz najniższy kontrast.

## 4. Treść CV

### 4.1 Nagłówek i summary
**Tag roli w nagłówku:** z tagu roli w CV źródłowym wybierz najtrafniejsze dla oferty tytuły zgodne z faktycznym doświadczeniem (zapis ze źródła) i dodaj na początku nazwę stanowiska z oferty w jej brzmieniu (bez duplikowania równoważnego tytułu ze źródła). Tytuł z oferty to stanowisko, na które kandydat aplikuje, nie wpis o pełnionej funkcji: funkcje pełnione opisują tylko doświadczenie i summary, a tytuły stanowisk w doświadczeniu zostają ze źródła. Poza tytułem z oferty nie dopisuj tytułów spoza źródła.

**Summary:** 3–5 zdań, maks. 5 linijek (w obu językach), bez zaimków osobowych i bez metryk (liczby użytkowników, pracowników, interakcji, oszczędności, godzin należą do Key Achievements i bulletów); styl wg 4.5. Zdanie otwierające: tytuł roli z oferty + lata doświadczenia + staż na ostatnim stanowisku, nazwane zgodnie z faktycznym tytułem z doświadczenia (nie ozdobnikiem sprzecznym z nim). Najpierw doświadczenie zawodowe, potem — osobno — projekty własne i kursy. Frazy z oferty tylko tam, gdzie wynikają z faktów; bez przeklejania listy narzędzi (są w tagach).

### 4.2 Pigułki i Key Achievements
**Pigułki górne:** pięć kompetencji najtrafniejszych dla roli (mogą różnić się od wzorca). Każda: etykieta (`.comp-pill-label`) + podpis (`.comp-pill-sub`, 2–3 frazy rozdzielone `·`, mogą powtarzać słowa z sidebara). Bez ikon i bez metryk (liczb, lat, liczby użytkowników).

**Key Achievements** (wymagane; blok po pigułkach; nagłówek „Key Achievements:" lub odpowiednik w języku CV): wybierz osiągnięcia łączące się bezpośrednio z ofertą (zestaw je z nią, sekcja 1); 3–5 linii, każda od `▸`, w formacie `▸ <span class="metric">liczba/metryka</span> — krótki opis z własną rolą`; pogrubiony fragment jak w źródle (4.6). EN: czasowniki typu „built", „designed and launched", „architected and delivered", „from idea to implementation"; PL: formy rzeczownikowe typu „projekt i wdrożenie…", „skrócenie…" (4.5); tylko jeśli prawdziwe (sekcja 1). Metryka w liczbie, nie w zaimku („3x", „40%", „10,000+"). Ta sama metryka zostaje też w punkcie doświadczenia, którego osiągnięcie ją zawiera (tam odpowiada na problem, 4.4); nie dodawaj metryk spoza źródła.

### 4.3 Sidebar
Jedna sekcja „Skills" (PL „Umiejętności") ze wszystkimi grupami tagów oraz osobne sekcje: Courses & Certifications, Honors & Awards, Languages, Education. Languages i Education zawsze, jeśli kandydat podał dane. Zestaw i kolejność grup dobierz do kandydata i oferty (np. dla ról technicznych: architektura, narzędzia, metodyki, języki programowania i bazy; dla innych: narzędzia, procesy, kompetencje).
1. Nazwa sekcji i grupy opisuje zawartość (elementy spoza nazwy → szersza nazwa albo przeniesienie); etykieta grupy nie jest identyczna z pierwszym tagiem ani z nazwą sekcji.
2. Każdy tag występuje dokładnie raz, w grupie tematycznej; tagi o tym samym znaczeniu scal. Podpisy pigułek to osobna warstwa i mogą powtarzać tagi.
3. `highlight` tylko dla umiejętności, które dosłownie są w ofercie i które kandydat ma. Umiejętność teoretyczna: zwykły tag z oznaczeniem (sekcja 1).
4. Kolejność w grupie: praktyka zawodowa, potem narzędzia z projektów własnych i kursów, na końcu tagi „(conceptual)"/„(theory)".
5. Kilkadziesiąt tagów łącznie, z czego mniej więcej ¼–⅓ wyróżnionych; gdy tagów jest dużo, usuń najmniej istotne.
6. Courses & Certifications: tylko prawdziwe; brak odpowiednika w ofercie nie jest powodem usunięcia (decyduje kandydat; zapytaj przy kursie zupełnie niezwiązanym).
7. Honors & Awards: od najnowszych; zapis „Nazwa, firma (rok): za co"; nazwa wg 4.5; nie myl nagród z rolami i stanowiskami. Gdy brakuje miejsca, usuń najpierw nagrody niezwiązane z ofertą (zasada usuwania treści, sekcja 1), a przy równej trafności wg priorytetu zachowania: 1. nagroda Prezesa, 2. Dyrektora, 3. pozostałe (usuwaj od końca listy). Kolejność wyświetlania pozostaje od najnowszych; sekcji nie usuwaj w całości bez zgody kandydata.
8. Languages: słowa lub skala wskazana przez kandydata, nie ułamki ani procenty.
9. Education: od najnowszego ukończonego; program wymiany po stopniu, w trakcie którego się odbył; nazwy wg 4.5; lata przy uczelni.

### 4.4 Doświadczenie
**Układ.** Pozycje w kolejności odwrotnie chronologicznej (wg daty zakończenia, przy równych — rozpoczęcia; role równoległe tak samo), potem blok wcześniejszych ról, a po całym doświadczeniu zawodowym osobna sekcja projektów własnych.
- **Żadna rola zawodowa z CV zbiorczego nie jest usuwana.** Rola, której oferta nie wyróżnia własnym wpisem (głównym lub pobocznym), trafia do bloku wcześniejszych ról (nazwa np. „Additional Professional Experience") w jednej linii `<strong>Stanowisko – Firma (lata):</strong> zakres`, razem z rolami, które CV zbiorcze już tam ma. Role w bloku układaj odwrotnie chronologicznie; blok stoi na końcu doświadczenia zawodowego, także gdy zawiera rolę nowszą od wpisu powyżej. Zakres lat (i linia firm, jeśli jest) w nagłówku bloku obejmuje wszystkie jego role. Firmę, okres i formę współpracy zachowaj (role nakładające się oznacz formą współpracy); opis zakresu wg zasady „Problem, działania, efekt".
- **Projekty własne** (jeśli związane z ofertą): osobna sekcja z własnym nagłówkiem (np. „Personal Projects"/„Projekty własne"), z jawnym statusem w toku/zakończony, tak by nie wyglądały na pracę zawodową. Zawodowe zawsze przed własnymi.
- **Liczba bulletów:** pozycja najbardziej związana z ofertą — najwięcej (rzędu 8–12, liczonych w blokach, tyle, ile mieści się w 2 stronach); poboczne — 2–4.

**Struktura bulletu:** `<span class="kw">Etykieta:</span>` + problem (jeśli jest w źródle) + zdanie wg 4.5 (EN: czasownik czynności; PL: rzeczownik odczasownikowy) + zakres + wynik. Dwukropek po etykiecie jest obowiązkowy (bez niego ATS skleja etykietę z czasownikiem); etykieta nie powtarza pierwszego słowa zdania. Jeden punkt = jedna rzecz: nie łącz kilku odrębnych narzędzi, wyników lub zastosowań i nie mieszaj nazw z opisami; rozbij na osobne bullety (dozwolony wiersz nagłówka grupy bez punktora, `li.group-head`). Pozycje tego samego typu mają ten sam układ. Bullet (także blok projektu) maksymalnie ok. 3 linii.

**Problem, działania, efekt.** W każdej pozycji (główne, poboczne, wcześniejsze, projekty własne), jeśli punkt w CV zbiorczym ma strukturę problem + działania + osiągnięcie albo problem + osiągnięcie, zachowaj kolejność **problem + działania + efekt**, a przy braku miejsca **problem + efekt**. Po etykiecie problem zapisuj kursywą (`<em class="prob">`); średnik `;` oddziela go od działań zapisanych zwykłą czcionką, a kropka `.` oddziela działania od efektu zapisanego kursywą (`<em class="effect">`). W wariancie bez działań kropka `.` oddziela problem od efektu. Efekt (osiągnięcie) odpowiada na problem i zachowuje metrykę, jeśli jest w źródle; pogrubienia całych odpowiednich fragmentów zachowaj wg 4.6, również wewnątrz kursywy. Gdy brakuje miejsca, działania skracaj jako pierwsze i w razie potrzeby pomiń. Problem i efekt nie znikają: limity długości, brak miejsca, dobór treści pod ofertę, maksymalizacja ATS i punkty wzorca pokazane bez problemu nie są powodem do zmiany kolejności, stylu lub pominięcia tych części; skracać je wolno, ale ważna treść i sens zostają. Parowanie problemu z efektem oraz interpunkcję przenieś ze źródła; nie twórz nowych powiązań i nie dopisuj problemu ani efektu punktowi, który go w źródle nie ma. Punkty zawierające w źródle jedynie zadania zachowują tylko udokumentowane działania. Fraza problemu jest rzeczownikowa i nie podlega regule początku zdania z 4.5; działania jej podlegają.

**Nienaruszalność struktury podczas doboru i skracania treści.** Dla każdego punktu najpierw wyodrębnij ze źródła problem, działania i efekt (oznacz brakujące części), a następnie przypisz im odpowiadające fragmenty CV pod ofertę. Jeśli źródło zawiera problem i efekt, niedozwolone jest przekształcenie punktu w „działania + efekt”, „same działania”, „sam efekt” lub ogólny opis osiągnięcia. Skracaj najpierw działania; ich usunięcie pozostawia „problem + efekt”, bez zmiany parowania, kolejności, interpunkcji, kursywy i zakresu pogrubień ze źródła. Dobór treści, scoring ATS, zasada rozpoczynania zdań od czynności (4.5), limit około 3 linii na bullet i limit 2 stron nie uchylają tej reguły; nadrzędna pozostaje prawdziwość (sekcja 1). Nie rekonstruuj brakujących w źródle części ani nie wyprowadzaj problemu lub efektu z domysłu. Jeżeli nie da się jednocześnie zachować udokumentowanej struktury i pozostałych wymagań, zgłoś konflikt użytkownikowi zamiast oddawać punkt o naruszonej strukturze.

**Podział pozycji głównych** (przy skracaniu CV zbiorczego do CV pod ofertę; jeśli wzorzec ma własne brzmienie podnagłówków, użyj go): treść dziel na dwie części, o ile po zestawieniu z ofertą zostają obie.
1. **Main Achievements and Projects** (PL „Główne osiągnięcia i projekty") — wiersz `li.group-head`, a pod nim bloki: każdy projekt lub osiągnięcie to osobny punkt z etykietą `<span class="kw">Nazwa:</span>`, opisem (styl wg 4.5, struktura jak wyżej) i wynikiem z metryką. Tu trafiają najtrafniejsze dla oferty rzeczy.
2. **Inne zadania** (EN „Other Responsibilities") — jedna linia `<li>` z etykietą `.kw` i zadaniami oddzielonymi `·`, do ok. 5 pozycji, w tej samej formie gramatycznej. To jedyny wyjątek od „jeden punkt = jedna rzecz". Trafiają tu tylko zadania bez problemu i osiągnięcia w źródle. Zadania niezwiązane z ofertą usuwaj wg zasady usuwania treści (sekcja 1).

Usunięcie jednej podsekcji (wszystkich jej elementów) usuwa też nagłówek drugiej: pozycja ma wtedy nazwę firmy, szczegóły i płaską listę bulletów, bez nagłówków podsekcji. Pozycje poboczne i wcześniejsze zostają bez podziału (płaskie bullety lub jedna linia).

**Pozostałe zasady:**
- Autorstwo wyrażaj czasownikiem w EN („Architected and delivered…", „Acted as…", „Established as…") lub rzeczownikiem w PL („Projekt i wdrożenie…", „Rola doradcy…"), nie zaimkiem. Rolę doradczą lub koordynującą nazwij wprost, nie ukrywaj jej pod „współpracą".
- Frazy z oferty wstawiaj w zdaniach opisujących prawdziwe działania, nie jako listę haseł. Jeśli kandydat potwierdzi, że coś robił „w każdym projekcie", zapisz to raz, w bullecie o podejściu, nie w każdym.
- Ostatni bullet pozycji głównej (dla ról technicznych), na końcu listy (po obu częściach podziału, jeśli istnieje): linia „Technologies" (lub „Tools & Methods" dla innych ról), spójna z sekcją tagów (technologia jest w obu miejscach albo w żadnym) i zawierająca wyłącznie stos; praktyki (np. testowanie, wdrażanie) opisz w osobnych bulletach.

### 4.5 Język, styl i nazwy
**Język.** Wykryj język oferty i wygeneruj CAŁE CV (nagłówki, pasek instrukcji) w tym języku. Zapytaj, czy potrzebna jest wersja w innym języku; jeśli kandydat zrezygnuje, nie utrzymuj jej. Każdą wersję pisz natywnie (bez kalk i tłumaczenia słowo w słowo); przy dwóch wersjach utrzymuj identyczną strukturę i treść. Wyjątki od jednego języka: (a) klauzula zgody; (b) tag roli (tytuły ze źródła w zapisie źródła, tytuł z oferty w brzmieniu z oferty); (c) terminy techniczne i nazwy własne zapisane w CV źródłowym po angielsku; (d) oryginalne tytuły kursów.

**Styl zdań** (summary, Key Achievements, bullety, wszystkie opisy): rzeczowy, bez potocznych sformułowań, telegraficzny; zdanie zaczyna się od słowa niosącego czynność; bez zaimków osobowych i form 1. osoby; bez bezokoliczników.
- **EN:** czasownik; Past Simple dla obowiązków i osiągnięć zakończonych (także w roli trwającej lub projekcie w toku), czas teraźniejszy (forma podstawowa, bez „to") dla obowiązków trwających; bez mieszania czasów w jednym bulletcie. ✗ „I installed robots." ✗ „To install robots." ✓ „Installed robots." ✓ „Install equipment at client sites." (obowiązek trwający)
- **PL:** rzeczownik odczasownikowy lub wyrażenie rzeczownikowe („projekt i budowa…", „rozwój i utrzymanie…", „prowadzenie…", „współpraca z…", „opracowanie…", „wdrożenie…"); bez 1. osoby, bezokoliczników i form bezosobowych na -ano/-ono. ✗ „Instalowałem roboty." ✗ „Instalować roboty." ✗ „Zainstalowano roboty." ✓ „Instalacja robotów u klienta." Formy rzeczownikowe nie mają czasu; reguła czasu dotyczy tylko zdań podrzędnych opisujących działanie systemu, modelu lub innej osoby („system, który rejestrował zmiany") — w czasie zgodnym z rolą.
- Wyliczenia w jednym punkcie mają budowę równoległą. Summary może zaczynać się od roli i lat doświadczenia (rzeczownik). Wyjątki od stylu: etykieta `.kw` z dwukropkiem, fraza problemu w kursywie, klauzula zgody.

**Skróty, nazwy, liczby.**
1. Skróty nie są rozwijane (ML, API, SQL, UML, MVP, POC zostają); rozwijaj tylko te rozwinięte w CV źródłowym. Nie opisuj aplikacji, plików ani obowiązków skrótami, które trzeba by rozwijać — opisz funkcję własnymi słowami.
2. Nazwy własne aplikacji i systemów nie są tłumaczone; w CV obcojęzycznym dopisz minimalny opis funkcji („Nazwa (application for <funkcja>)").
3. Nazwy instytucji, wydarzeń, nagród, stanowisk, tytułów i stopni: dokładnie jak w CV źródłowym danego języka (PL z wersji PL, EN z wersji EN), bez hybryd językowych i własnych tłumaczeń.
4. Terminy techniczne: brzmienie z CV źródłowego danego języka (w CV polskim te zapisane tam po angielsku zostają po angielsku, zapisane po polsku — po polsku); konsekwentnie w całym dokumencie; nie używaj jednocześnie angielskiej i polskiej wersji tego samego terminu; bez kalk z angielskiego.
5. Formy prawne firm (S.A., sp. z o.o.) jak w CV źródłowym, wszędzie tak samo.
6. Separator tysięcy: EN przecinek (10,000; 1,200%); PL spacja nierozdzielająca (`&nbsp;`) od 5 cyfr (10 000), liczby czterocyfrowe bez separatora (1200). Zakresy dat bez spacji (09.2016–04.2026).
7. Czas trwania i przybliżenia: jedno sformułowanie tej samej wielkości w całym dokumencie (nie raz „około 10 lat", raz „~10 lat").
8. Wielkość liter tytułów stanowisk: EN Title Case; PL wielka tylko pierwsza litera (poza oficjalnym tytułem nadanym przez pracodawcę, zapisywanym wg firmy).

### 4.6 Pogrubienia
Pogrubienia w treści CV (summary, Key Achievements, bullety, linie bloku wcześniejszych ról, projekty własne) przenoś wyłącznie z CV zbiorczego:
1. Pogrubiaj tylko fragmenty pogrubione w źródle. Nie dodawaj pogrubień z własnej inicjatywy, także pojedynczych liczb i metryk (`.metric`), jeśli w źródle nie są pogrubione. Pogrubienia w przykładowych punktach wzorca nie uprawniają do pogrubiania.
2. Skracając lub przeformułowując fragment pogrubiony w źródle, pogrubiaj jego odpowiednik w nowym brzmieniu, analogicznie do źródła: nie więcej i nie mniej. Dotyczy to całych pogrubionych części zdań z kluczowymi informacjami lub metrykami, a nie samych liczb czy pojedynczych słów wyrwanych z pogrubionej frazy; zachowaj zakres pogrubienia odpowiedni do źródła, również gdy fragment jest zapisany kursywą.
3. Fragment niepogrubiony w źródle zostaje niepogrubiony, także po przeniesieniu w inne miejsce CV.
4. Wyjątek: elementy strukturalne wzorca (nagłówki sekcji, tytuły pozycji, etykiety `.kw`, `li.group-head`, etykiety grup tagów, `<strong>Stanowisko – Firma (lata):</strong>` w bloku wcześniejszych ról) mają pogrubienie z wzorca.

## 5. Kontrola przed oddaniem

Na etapie roboczego MD sprawdzaj prawdziwość, spójność, strukturę, wyróżnienia, budżet znaków i frazy z oferty. Punkty 1–10 wykonaj dopiero po konwersji na HTML, a następnie po każdej kolejnej konwersji; ATS w PDF (punkty 11–15) tylko przed oddaniem.

**Techniczna:**
1. HTML: wszystkie znaczniki zamknięte (parser HTML); porównaj CSS z wzorcem, ignorując wyłącznie dozwolone zmiany wartości kolorów. Każda inna różnica jest błędem do poprawy przed oddaniem.
2. Render do PDF przy użyciu WeasyPrint (CSS druku, `@page` z pliku, tła zachowane): odnotuj liczbę stron (`pdfinfo`) informacyjnie, bez skracania na jej podstawie. Ostateczną liczbę stron sprawdź w docelowej przeglądarce (sekcja 6); nie przedstawiaj paginacji WeasyPrint jako jej potwierdzenia.
3. Zapas: zmierz dolną krawędź ostatniego tekstu każdej strony (`pdftotext -bbox-layout`, maksimum `yMax`). Limit użytkowy = wysokość strony (A4: ok. 842 pt) minus dolny margines `@page` (mm × 2,835). Ostatnia strona kończy się wyraźnie przed limitem (zapas rzędu kilku–kilkunastu punktów). Czcionka w środowisku pomiarowym może różnić się od czcionki użytkownika — poinformuj, że paginacja zależy od czcionki i że po wydruku trzeba sprawdzić podgląd.
4. Podgląd graficzny (`pdftoppm`, niska rozdzielczość): układ stron, miejsce łamania sidebara, brak pojedynczych linii przeskakujących na nową stronę, czytelne pigułki, kontakt w nagłówku bez zawijania.
5. Kontrast każdej pary tekst/tło (sekcja 3, Kolory).
6. Ekstrakcja tekstu (`pdftotext`, tryb surowy i `-layout`): kolejność czytania, brak rozstrzelonych nagłówków, etykiety oddzielone dwukropkiem, brak ukrytego tekstu i obrazków z tekstem; wypisz typy czcionek (`pdffonts`) — przy Type 3 zaznacz, że finalny PDF należy wydrukować z przeglądarki użytkownika.

**Treść (skan całego dokumentu):**
7. Zabronione: zaimki osobowe i formy 1. osoby, bezokoliczniki w bulletach, w PL formy na -ano/-ono, emoji, `→`, placeholdery, puste elementy treści CV, metryki w summary i pigułkach, pogrubienia spoza źródła (4.6), hybrydy językowe w nazwach, duplikaty tagów, długi myślnik poza Key Achievements.
8. Wymagane: wszystkie role zawodowe obecne (własny wpis albo linia bloku, 4.4); każdy punkt z problemem i efektem w źródle zachowuje układ problem (kursywa) `;` działania (zwykła czcionka) `.` efekt (kursywa), a przy braku miejsca problem (kursywa) `.` efekt (kursywa), z metryką tylko ze źródła, bez dopisywania brakujących części (4.4); pogrubienia obejmują całe odpowiednie fragmenty kluczowych informacji i metryk jak w źródle, także w kursywie (4.6); tag roli: tytuły ze źródła + tytuł z oferty (4.1); Key Achievements z metrykami, te same metryki w punktach (4.2); linia „Technologies" spójna z tagami; pięć pigułek (etykieta + podpis); `highlight` tylko przy umiejętnościach z oferty, które kandydat ma; pozycje główne z podziałem na „Main Achievements and Projects" i „Inne zadania" albo, gdy jedną podsekcję usunięto, bez żadnego nagłówka podsekcji; poboczne bez podziału; jeden punkt = jedna rzecz; usunięte nagrody, osiągnięcia i elementy doświadczenia zestawione wcześniej z ofertą (sekcja 1); brak elementów „typowych dla roli" spoza bazy, technologie teoretyczne i prace w toku oznaczone (sekcja 1); pełna klauzula w stopce; blok kontaktowy zgodny ze strukturą wzorca; nazwa pliku i instrukcja druku zgodne ze zweryfikowanymi ustawieniami (sekcja 6).

9. Spójność: ta sama rzecz nazywana tak samo w całym dokumencie (nazwy miejsc, ról, nagród); terminy, liczby, daty, formy prawne i skróty zapisane jak w CV źródłowym; nakładające się daty wyjaśnione formą współpracy; nazwy sekcji zgodne z zawartością; wielkość liter tytułów (4.5); ten sam typ pozycji ma ten sam układ; kolejność: pozycje odwrotnie chronologicznie (blok wcześniejszych ról na końcu), zawodowe przed własnymi, honors od najnowszych, w tagach praktyka przed „conceptual"/„theory"; brak powtórzeń (to samo słowo w zdaniu, etykieta powtarzająca pierwsze słowo, ten sam kanał lub wynik w dwóch punktach doświadczenia).
10. Parytet wersji (gdy powstają PL i EN): taka sama liczba tagów, grup, sekcji, bulletów, pozycji i metryk, te same liczby i daty.

**Obowiązkowa walidacja każdego punktu doświadczenia (przed akceptacją skrótu i przed oddaniem):** porównaj go z odpowiednim punktem CV źródłowego; sprawdź obecność i kolejność wszystkich udokumentowanych części, zgodność powiązania problemu z efektem, separatory `;` i `.`, kursywę problemu i efektu oraz pełny zakres pogrubień wg 4.6. Dla punktu z problemem i efektem zaakceptuj tylko „problem + działania + efekt” albo „problem + efekt”; dla punktu bez tych części nie wymagaj ich i nie dopisuj. Jeśli choć jeden warunek nie jest spełniony, odrzuć skróconą wersję, popraw ją i powtórz kontrolę. Nie przekazuj niezgodnego punktu do finalnego CV; jeśli poprawa bez naruszenia innych nienaruszalnych reguł jest niemożliwa, zgłoś konflikt użytkownikowi.

**ATS (wymagany przed oddaniem):**
11. Sprawdź listę fraz z oferty (sekcja 2) w tekście wyekstrahowanym z PDF (nie tylko w HTML), policz wystąpienia. Dopasowanie musi wynikać wyłącznie z prawdziwych danych.
12. Wynik 0–100% = trafione wymagania / wszystkie wymagania + ocena struktury ATS (standardowe nagłówki sekcji, brak tabel utrudniających parsowanie, brak rozstrzelonych liter, spójny format dat, dane kontaktowe w tekście, brak tekstu w obrazkach).
13. Wynik poniżej 90% → wróć do sekcji 4 i popraw: dodaj brakujące, ale prawdziwe (obecne w CV źródłowym) słowa kluczowe do tagów, summary lub bulletów i zapisz umiejętności oraz pojęcia literalnie w brzmieniu z oferty, o ile to wierny odpowiednik (nazw własnych, instytucji i tytułów to nie dotyczy — te zostają ze źródła). Nie dodawaj niczego spoza danych ani fraz, których kandydat nie obroni na rozmowie. Powtórz scoring.
14. Bez upychania słów kluczowych: ATS zwykle nie odrzuca CV za kilka naturalnych powtórzeń, ale odrzuca lub zniechęca listy samych haseł, ukryty tekst i tekst w obrazkach. Jeśli jedno słowo dominuje lub użytkownik zgłasza „za dużo" — redukuj.
15. Raport końcowy: tabela wymaganie → obecne/częściowe/brak (+ liczba wystąpień); luki, których nie da się pokryć prawdziwymi danymi; zastosowana paleta i najniższy kontrast; nazwy bez odpowiednika w jednym z języków (sekcja 2). Zawsze wspomnij ryzyka parsowania: układ dwukolumnowy (starsze ATS mogą mieszać kolejność tekstu), typ osadzonej czcionki w PDF, grupa tagów może dzielić się między strony, ostatnia strona bywa wypełniona prawie do końca, małe fonty w pigułkach i tagach, potrzeba sprawdzenia po wydruku, czy tekst w PDF da się zaznaczyć i skopiować.

## 6. Dostawa, druk i praca w rozmowie

**Plik.** Nazwa: `Imię Nazwisko – [Rola] _ [Firma].html`, ten sam wzorzec nazewnictwa co plik źródłowy (ze spacjami i polskimi znakami); użytkownik może narzucić inny. Zapisz w folderze wzorca; gdy użytkownik zmienia nazwę, przemianuj/zsynchronizuj plik zamiast zostawiać dwie wersje. Roboczy `.md` służy do przygotowania i korekty treści; nie jest plikiem końcowym, chyba że użytkownik o niego poprosi. Format dostawy ustal na początku (HTML lub HTML + PDF); bez wskazania dostarcz HTML i zapytaj o PDF; po prośbie o PDF generuj go razem z każdą końcową wersją HTML po kontroli MD, nie po każdej roboczej edycji, dopóki użytkownik nie powie inaczej.

**Druk do PDF** (instrukcja dla użytkownika; dostosuj do jego przeglądarki):
1. Otwórz plik HTML z dysku w przeglądarce (nie w podglądzie aplikacji) i uruchom drukowanie skrótem lub z menu przeglądarki.
2. Cel: Zapisz jako PDF; papier A4; skala 100%; grafika tła włączona; nagłówki i stopki wyłączone (inaczej przeglądarka dodaje datę, tytuł i adres pliku); marginesy zgodnie z paskiem instrukcji wzorca. Jeśli `@page` ma inny margines niż wskazuje pasek, nie zakładaj, który jest poprawny: sprawdź w podglądzie i wybierz ustawienie, które daje maks. 2 strony, nic nie jest ucięte, a stopka jest na ostatniej stronie; zgłoś rozbieżność i popraw tekst paska w pliku.
3. W podglądzie sprawdź liczbę stron, kolor nagłówka, stopkę. Nazwę PDF wpisz ręcznie wg nazwy pliku (przeglądarka proponuje tytuł strony). Po zapisie sprawdź, czy tekst da się zaznaczyć i skopiować.

**Rozmowa.**
- Pierwsze zdanie odpowiedzi mówi, co Claude zaraz zrobi. Odpowiedzi krótkie, w języku użytkownika, bez rekapitulacji kroków.
- Pytanie ≠ polecenie: na „czy to ma sens?" odpowiedz i zaproponuj konkretne brzmienie; zmianę wprowadź po potwierdzeniu, chyba że użytkownik wyraźnie każe ją wprowadzić.
- Prośba o ocenę ≠ prośba o zmianę: na „przejrzyj i opisz błędy", „nie modyfikuj pliku" lub prośbę o ocenę wykonaj pełny przegląd (sekcja 5) i podaj listę numerowaną (błędy do poprawy / uwagi bez zarzutów) bez edycji pliku.
- Weryfikuj twierdzenia kandydata względem jego danych i wskaż zastrzeżenia (np. praca w toku to nie wdrożenie produkcyjne), zanim wpiszesz je do CV.
- Nie wprowadzaj zmian poza zakresem polecenia; inne nieprawidłowości opisz i zapytaj. Zmianę zasady (np. zapisu skrótu) stosuj w całym dokumencie; inne poprawki, które z niej wynikają, wykonaj tylko w zakresie niezbędnym i wymień.
- Gdy użytkownik zgłasza, że czegoś jest „za dużo" (słów kluczowych, bulletów), redukuj, bez tłumaczenia się ATS-em.
- Formularze rekrutacyjne: pomagaj mapować dane z CV (np. poziom języka na CEFR), nie zawyżaj.
- Gdy użytkownik dostarcza ostateczne brzmienie fragmentu, wstaw je dosłownie; zgłoś tylko konflikt z faktami (fakty mają pierwszeństwo) lub z innymi regułami (np. stylem) i dopasuj sąsiednie miejsca.

---
name: cv-generator
description: Uniwersalny, powtarzalny prompt do generowania ATS-friendly CV (roboczy Markdown → HTML, 9 400–9 500 znaków widocznego tekstu) pod dowolną ofertę pracy i dowolnego kandydata, na bazie dołączonego wzorca designu i CV zbiorczego kandydata. Zasady zapisane w formie ogólnej (bez danych konkretnego kandydata)
---

# PROMPT: Generator CV

Prompt prowadzi od danych kandydata i treści oferty przez roboczy plik Markdown z kontrolą długości i treści do pliku HTML CV w designie wzorca, sprawdzonego pod kątem jakości technicznej oraz zgodności z ATS.
Użycie: dołącz wzorzec designu (HTML) i CV zbiorcze, wklej ofertę w sekcji 2, poproś „Wygeneruj CV wg powyższego promptu", odpowiedz na pytania o brakujące dane; wynikiem jest plik HTML.
Prompt jest ogólny: nie zawiera danych kandydata ani oferty; przykłady („np.") nie trafiają do CV, jeśli nie wynikają z danych kandydata i oferty. Dobór tagów i bulletów wynika z ich trafności względem oferty; limit znaków określa sekcja 3.

## 1. Zasady nadrzędne

**Kolejność ważności przy kolizji reguł:** (1) prawdziwość; (2) bieżące polecenie użytkownika, o ile nie wymaga zmyślenia faktów; (3) reguły tego promptu; (4) wzorzec i domyślne nawyki. W doborze treści reguła promptu wygrywa ze wzorcem; CSS wzorca ma pierwszeństwo bez wyjątku dla układu, druku, wymiarów, odstępów i typografii. Jedyną dozwoloną zmianą CSS jest dobór wartości kolorów wg sekcji 3.

**Prawdziwość (nigdy nie ustępuje):**
- Nie dodawaj faktów, firm, dat, metryk, technologii, nagród ani elementów „typowych dla roli" (komitetów, certyfikatów, zespołów), których nie ma w bazie kandydata. Wymaganie oferty bez pokrycia zgłoś jako lukę w raporcie (sekcja 5); nie zamykaj go fikcją.
- Wolno: wybierać podzbiór treści wg zasady usuwania treści poniżej (z wyjątkiem ról zawodowych, które zostają wszystkie, 4.4), skracać, przeformułowywać, zmieniać kolejność i nacisk.
- Nie wyprowadzaj faktów z domysłów: nagroda to nie funkcja (nie zamieniaj stanowisk i ról w wyróżnienia ani odwrotnie). Relacji przyczynowo-skutkowych („dzięki temu powstał…", „uznane za standard przez…") ani twierdzeń o roli kandydata nie dopisuj bez jego potwierdzenia; w razie wątpliwości użyj neutralnego sformułowania lub zapytaj.
- Technologie bez praktyki oznaczaj w tagach: „(conceptual)"/„(koncepcyjnie)" — wiedza z kursów i projektowania, bez wdrożenia; „(theory)"/„(teoria)" — sama teoria; „(tested)"/„(testowo)" — sprawdzone w próbie; „(basic)"/„(podstawy)". Prace w toku: „in progress"/„w toku". Nie opisuj takich technologii w summary ani bulletach jako wykonanej pracy; jeśli oferta ich wymaga, w raporcie to luka częściowa.
- Źródła różnią się (daty, nazwy, liczby, poziomy) → nie wybieraj „korzystniejszej" wersji, zapytaj.

**Zamknięta struktura treści (nienaruszalna):** CV zbiorcze w języku docelowym jest jedyną listą dozwolonych sekcji, podsekcji, grup umiejętności, pigułek, osiągnięć, kursów, nagród, języków, wpisów wykształcenia, punktów doświadczenia, projektów i tagów. W CV pod ofertę wolno wyłącznie wybierać i wiernie skracać/przeformułowywać istniejące elementy w ramach ich źródłowej kategorii; nie wolno dodawać nowych elementów, nagłówków, etykiet, haseł, podziałów, grup ani punktów, także na podstawie samej oferty, wzorca HTML, ogólnej wiedzy lub wnioskowania z innych punktów. Nie dziel jednego punktu źródłowego na kilka, nie łącz różnych punktów w nowy i nie przenoś treści między grupami lub sekcjami. Nazwy i przynależność grup umiejętności oraz zestaw pojedynczych tagów pochodzą wyłącznie ze źródła. Sekcje i klasy HTML wzorca są miejscem prezentacji, a nie upoważnieniem do tworzenia nowych treści. Dozwolone pozostają: wierne odpowiedniki językowe istniejących nagłówków, tytuł stanowiska z oferty w nagłówku aplikacyjnym (4.1), redakcja summary z potwierdzonych faktów oraz wymagana klauzula zgody. Każdy pozostały element musi mieć jednoznaczne wskazanie odpowiadającego mu elementu CV źródłowego; bez takiego wskazania odrzuć go. Optymalizacja ATS ani budżet znaków nie uchylają tego zakazu.

**Usuwanie treści.** Zanim usuniesz nagrodę, osiągnięcie lub element doświadczenia (bullet, blok projektu, zadanie w źródłowym punkcie), zestaw go z ofertą (sekcja 2) i sprawdź, czy łączy się z nią bezpośrednio: tematycznie lub słowami kluczowymi. Element łączący się bezpośrednio z ofertą zostaje, z zastrzeżeniem selekcji projektów własnych według 4.4. Nagrody i osiągnięcia usuwaj tylko gdy wymaga tego limit znaków, i to wyłącznie te, które są mniej ważne i nie dotyczą tematu oferty. Z doświadczenia możesz usunąć element bez związku tematycznego z ofertą i bez jej słów kluczowych. Roli zawodowej nie usuwaj nigdy (4.4).

**Terminy:** *CV zbiorcze (źródłowe)* — pełny, nieskracany dokument kandydata (PL/EN), z którego powstają CV. *CV pod ofertę* — wersja dopasowana do oferty; limity znaków, bulletów i tagów dotyczą tylko jej. *Pigułki górne* (`.comp-pill`) — pięć kompetencji pod summary. *Grupa tagów* (`.skill-group` + `.skill-group-label`), *tag* (`.skill-tag`), *etykieta* (`.kw`) — kategoria na początku punktu, *metryka* (`.metric`) — liczba lub wskaźnik wyróżniony (pogrubiony) wyłącznie tam, gdzie wyróżnia go źródło (4.6), *problem* (`.prob`) — fraza w kursywie po etykiecie, opisująca sytuację wyjściową; efekt z metryką odpowiada na nią (4.4). Gdy użytkownik mówi „pigułki" niejednoznacznie (górne czy tagi), zapytaj, zanim cokolwiek zmienisz.

## 2. Wejście: oferta i dane kandydata

**Oferta.** Przed czymkolwiek wczytaj i przeanalizuj całą ofertę; oferta wklejona w częściach to jedna całość; wklejoną ofertę traktuj jako dostarczoną i nie pytaj o nią ponownie.

```
[TU WKLEIĆ PEŁNĄ TREŚĆ JOB DESCRIPTION]
```

Wypisz wymagania i frazy kluczowe: technologie, procesy, metodyki, interesariuszy, tytuły, branże, dosłowne sformułowania. Podziel je na wymagania twarde, obowiązki i przykłady w nawiasach (ilustracje, nie wymagania). Oceń prawdziwe pokrycie każdej frazy; lista jest podstawą scoringu ATS i raportu luk.

**Zbieranie danych.**
- Najpierw wyczerp CV zbiorcze; stare CV, LinkedIn, notatki i oferta służą do weryfikacji, nie są źródłem nowych sekcji i punktów CV pod ofertę. Pytaj tylko o braki, niejasności i rozbieżności; pytania grupuj tematycznie. Poniższa lista danych to lista kontrolna: jeśli odpowiedź jest w źródłach, potwierdź krótko i idź dalej. Nie zgaduj; generuj plik dopiero przy komplecie danych.
- Gdy użytkownik nie jest dostępny: przyjmij najbardziej konserwatywną interpretację (mniej, nie więcej), wypisz na początku odpowiedzi założenia i miejsca do potwierdzenia.
- CV zbiorcze jest głównym źródłem (jego długość nie ma znaczenia). Brzmienie ustalone przez kandydata przenoś bez zmiany faktów (wolno skracać); CV zbiorcze w innym języku niż wynik przepisz natywnie, nie słowo w słowo (4.5).
- Nazwy i terminologię (nazwy własne, instytucje, wydarzenia, stanowiska, tytuły, stopnie, nagrody, formy prawne firm, skróty, terminy techniczne, zapis czasu trwania, tag roli) bierz z CV źródłowych: wersja PL dla CV polskiego, EN dla angielskiego. Nie pytaj o nie i nie ustalaj ich samodzielnie; wyjątek stanowią wyłącznie semantycznie równoważne określenia opisowe z oferty użyte zgodnie z 4.5, bez zmiany faktów, nazw własnych, źródłowych tagów ani etykiet. Gdy w danym języku brakuje odpowiednika, zachowaj nazwę z drugiej wersji bez tłumaczenia i odnotuj to w raporcie.
- Inne dokumenty (stare CV, LinkedIn) mogą wyjaśniać rozbieżności; nie przenoś z nich nowych sekcji ani punktów. Jeśli kandydat zatwierdzi nowy element, najpierw wprowadź go do CV zbiorczego, dopiero potem korzystaj z niego w CV pod ofertę.
- Liczby i zakresy różne w różnych miejscach (np. „4 obszary" vs „3 jednostki") → ustal jedną wersję dla całego CV.
- Każde osiągnięcie z liczbą: ustal, co jest mierzone, w jakim okresie, dla jakiego zakresu, względem czego (np. „6x szybciej" — niż co) i jaka była rola kandydata (autor od pomysłu do wdrożenia, współautor, doradca, wykonawca).

**Dane do zebrania:**
1. **Kontakt:** imię i nazwisko, telefon, e-mail, lokalizacja, LinkedIn; opcjonalnie GitHub/portfolio (w bloku kontaktowym obok LinkedIn, nie w punktach).
2. **Profil:** lata doświadczenia (w tym na ostatnim stanowisku), obszary ekspertyzy, branże, sposób pracy, metodyki, słowa kluczowe z oferty, które kandydat realnie spełnia.
3. **Umiejętności:** tylko istniejące grupy i przypisane do nich elementy z CV źródłowego; konkretne nazwy (język, narzędzie, wersja tam, gdzie ma znaczenie); kursy i certyfikaty z nazwą i, jeśli istotne, rokiem.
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

**Szkielet (nie zmieniaj):** układ header → summary → pasek 5 pigułek → Key Achievements → body (sidebar + kolumna główna) → footer; wszystkie istniejące klasy, właściwości CSS i style wydruku (w tym `@page`, `@media print`, `break-inside` i `page-break-inside`). Nie zmieniaj szerokości kolumn, marginesów, odstępów, fontów ani zasad dzielenia treści. Wypełniaj istniejące kontenery wyłącznie elementami odpowiednich sekcji CV źródłowego, zachowując grupy tagów w sekcji Skills; jeśli wybrano projekty własne, umieść ich sekcję po doświadczeniu zawodowym.

**Wypełnianie HTML bez ingerencji w CSS:**
1. Usuń emoji i piktogramy wyłącznie z wstawianej treści CV. Dozwolone znaki: `▸ • · –` (zakresy dat, „Stanowisko – Firma") oraz `—` (tylko separator w Key Achievements). Zamiast `→` pisz „od X do Y" / „from X to Y", „POC do MVP" / „POC to MVP"; istniejącego paska instrukcji drukowania nie zmieniaj. W tekście ciągłym zamiast długiego myślnika używaj przecinka, dwukropka lub średnika.
2. Usuń placeholdery i puste elementy tworzone podczas wypełniania treści CV; nie czyść, nie usuwaj ani nie poprawiaj istniejącego CSS ani komentarzy we wzorcu.
3. `<html lang>` zgodne z językiem CV; fragmenty w innym języku (w tym klauzula) mają `lang` na elemencie.
4. Zachowaj istniejący pasek instrukcji drukowania i jego style bez zmian; nie włączaj go do kontroli treści CV.
5. `<title>`: imię i rola.
6. Blok kontaktowy: zachowaj układ oraz style wzorca, podstawiając wyłącznie dane (telefon, e-mail, miasto, LinkedIn, GitHub); nie wymuszaj zmian odstępów, szerokości ani sposobu zawijania.

**Robocza treść MD — przed HTML.** Najpierw umieść całą wybraną treść CV w jednym płaskim pliku `.md`: sekcje, nagłówki, pigułki, tagi, osiągnięcia, doświadczenie, projekty i stopkę z pełną klauzulą RODO, bez kodu HTML i CSS. Zapisuj kursywę i pogrubienia składnią Markdown zgodnie z 4.4 i 4.6. Przed konwersją sprawdź zgodność ze źródłami i ofertą oraz wstępne pokrycie ATS. Nie twórz jeszcze HTML.

**Budżet i korekta MD.** Cel treści CV: 9 400–9 500 znaków widocznego tekstu, łącznie ze stopką i pełną klauzulą RODO, bez paska instrukcji drukowania. Licz znaki po usunięciu składni Markdown i normalizacji białych znaków. Dopasowuj długość wyłącznie w MD: najwięcej miejsca przeznacz na potwierdzone punkty doświadczenia zawodowego, których działania, efekty i metryki wykazują spełnianie wymagań lub zadań z oferty, wyjaśniają dopasowanie albo istotnie wzmacniają kandydaturę; projekty własne dobieraj uzupełniająco według 4.4. Nie dopisuj niepotwierdzonych faktów, nie skracaj zapobiegawczo i zachowuj wszystkie reguły prawdziwości, struktury problem–działania–efekt, metryk oraz ról. Jeżeli źródła nie pozwalają osiągnąć budżetu, zgłoś brak zamiast dodawać wypełniacze.

**Konwersja dopiero po kontroli MD.** Gdy treść i jej długość są zweryfikowane, przenieś ją wiernie do HTML wzorca, bez ponownego doboru, rozwijania lub skracania informacji. Porównaj widoczny tekst i formatowanie HTML z zatwierdzonym MD oraz ponownie policz 9 400–9 500 znaków, łącznie ze stopką i pełną klauzulą RODO, bez paska instrukcji drukowania. W razie rozbieżności popraw MD i ponownie wygeneruj HTML.

**Korekta objętości MD.** Jeśli tekst przekracza 9 500 znaków, usuń powtórzenia i wypełniacze, następnie skracaj lub pomijaj projekty własne, tagi i szczegóły doświadczenia, które nie potwierdzają wymagań ani zadań z oferty, nie wyjaśniają dopasowania i nie wnoszą istotnego pokrycia ATS (sekcje 1, 4.3, 4.4). Samo umieszczenie informacji w doświadczeniu zawodowym nie chroni jej przed skróceniem; zachowuj przede wszystkim te udokumentowane działania, efekty i metryki, które istotnie wzmacniają kandydaturę. Jeśli tekst jest krótszy niż 9 400 znaków, dobierz dodatkowe potwierdzone informacje ze źródeł, przede wszystkim z doświadczenia zawodowego; projekty własne uwzględniaj według 4.4. Zachowaj Languages i Education; Courses & Certifications oraz Honors & Awards nie usuwaj w całości bez zgody kandydata. Nie usuwaj ról zawodowych i nie zmieniaj CSS poza kolorami. Jeśli użytkownik zabrania skracania punktów, respektuj zakaz; przy konflikcie wymagań zgłoś problem.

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

**Summary:** 3–5 zdań, bez zaimków osobowych i bez metryk (liczby użytkowników, pracowników, interakcji, oszczędności, godzin należą do Key Achievements i bulletów); styl wg 4.5. Zdanie otwierające: tytuł roli z oferty + lata doświadczenia + staż na ostatnim stanowisku, nazwane zgodnie z faktycznym tytułem z doświadczenia (nie ozdobnikiem sprzecznym z nim). Najpierw doświadczenie zawodowe; projekty własne i kursy, jeśli uwzględnione, przedstaw osobno. Frazy z oferty tylko tam, gdzie wynikają z faktów; bez przeklejania listy narzędzi (są w tagach).

### 4.2 Pigułki i Key Achievements
**Pigułki górne:** wybierz pięć kompetencji spośród pigułek istniejących w CV źródłowym, bez tworzenia nowych etykiet lub podpisów (mogą różnić się od wzorca HTML). Każda: etykieta (`.comp-pill-label`) + podpis (`.comp-pill-sub`, frazy ze źródłowej pigułki rozdzielone `·`, mogą powtarzać słowa z sidebara). Bez ikon i bez metryk (liczb, lat, liczby użytkowników).

**Key Achievements** (wymagane; blok po pigułkach; nagłówek „Key Achievements:" lub odpowiednik w języku CV): wybierz wyłącznie istniejące punkty z sekcji osiągnięć CV źródłowego, łączące się bezpośrednio z ofertą (zestaw je z nią, sekcja 1); 3–5 punktów, każdy od `▸`, w formacie `▸ <span class="metric">liczba/metryka</span> — krótki opis z własną rolą`; pogrubiony fragment jak w źródle (4.6), bez tworzenia nowego osiągnięcia z fragmentów innych punktów. EN: czasowniki typu „built", „designed and launched", „architected and delivered", „from idea to implementation"; PL: formy rzeczownikowe typu „projekt i wdrożenie…", „skrócenie…" (4.5); tylko jeśli prawdziwe (sekcja 1). Metryka w liczbie, nie w zaimku („3x", „40%", „10,000+"). Ta sama metryka zostaje też w punkcie doświadczenia, którego osiągnięcie ją zawiera (tam odpowiada na problem, 4.4); nie dodawaj metryk spoza źródła.

### 4.3 Sidebar
Jedna sekcja „Skills” (PL „Umiejętności”) z grupami tagów występującymi w CV źródłowym oraz osobne sekcje źródłowe: Courses & Certifications, Honors & Awards, Languages, Education. Languages i Education zawsze, jeśli kandydat podał dane. Zachowaj nazwy, przynależność tagów do grup i ich kolejność ze źródła; możesz pominąć grupę tylko po pominięciu wszystkich jej tagów. Nie twórz innych sekcji sidebara.
1. Nazwy sekcji i grup pochodzą wyłącznie z CV źródłowego (w języku docelowym); nie poszerzaj nazw ani nie przenoś tagów między grupami.
2. Każdy wybrany tag musi występować jako osobny element źródłowej grupy i pojawia się dokładnie raz; nie twórz nowych tagów przez scalanie, dzielenie, syntezę albo wyciąganie haseł z opisów doświadczenia. Podpisy pigułek to osobna warstwa i mogą powtarzać tagi.
3. `highlight` tylko dla umiejętności, które dosłownie są w ofercie i które kandydat ma. Umiejętność teoretyczna: zwykły tag z oznaczeniem (sekcja 1).
4. Kolejność wewnątrz grupy jak w CV źródłowym; oznaczenia „(conceptual)”/„(theory)” zachowaj zgodnie ze źródłem i zasadami prawdziwości.
5. Wybieraj tylko tagi istniejące w odpowiednich grupach CV źródłowego, potwierdzone w pełnym źródłowym punkcie doświadczenia zawodowego lub projektu własnego wybranym do docelowego CV. Tag może pozostać w sidebarze także wtedy, gdy jego dosłowne brzmienie zniknęło podczas skracania tego wybranego punktu. Samo występowanie tagu na liście umiejętności, w kursach albo ofercie nie wystarcza; zachowaj rzeczywisty poziom praktyki, testów lub wiedzy koncepcyjnej. Pierwszeństwo mają tagi najistotniejsze dla wymagań oferty i ATS, o ile pozwala na to miejsce w lewej kolumnie; przy nadmiarze usuwaj mniej istotne tagi, a następnie puste grupy. Nie dodawaj nowych tagów ani punktów doświadczenia dla ich uzasadnienia.
6. Courses & Certifications: tylko prawdziwe; brak odpowiednika w ofercie nie jest powodem usunięcia (decyduje kandydat; zapytaj przy kursie zupełnie niezwiązanym).
7. Honors & Awards: od najnowszych; zapis „Nazwa, firma (rok): za co"; nazwa wg 4.5; nie myl nagród z rolami i stanowiskami. Gdy wymaga tego limit znaków, usuń najpierw nagrody niezwiązane z ofertą (zasada usuwania treści, sekcja 1), a przy równej trafności wg priorytetu zachowania: 1. nagroda Prezesa, 2. Dyrektora, 3. pozostałe (usuwaj od końca listy). Kolejność wyświetlania pozostaje od najnowszych; sekcji nie usuwaj w całości bez zgody kandydata.
8. Languages: słowa lub skala wskazana przez kandydata, nie ułamki ani procenty.
9. Education: od najnowszego ukończonego; program wymiany po stopniu, w trakcie którego się odbył; nazwy wg 4.5; lata przy uczelni.

### 4.4 Doświadczenie
**Układ.** Pozycje w kolejności odwrotnie chronologicznej (wg daty zakończenia, przy równych — rozpoczęcia; role równoległe tak samo), potem blok wcześniejszych ról, a jeśli wybrano projekty własne — ich osobna sekcja po całym doświadczeniu zawodowym.
- **Żadna rola zawodowa z CV zbiorczego nie jest usuwana.** Rola, której oferta nie wyróżnia własnym wpisem (głównym lub pobocznym), trafia do bloku wcześniejszych ról (nazwa np. „Additional Professional Experience") w jednej linii `<strong>Stanowisko – Firma (lata):</strong> zakres`, razem z rolami, które CV zbiorcze już tam ma. Role w bloku układaj odwrotnie chronologicznie; blok stoi na końcu doświadczenia zawodowego, także gdy zawiera rolę nowszą od wpisu powyżej. Zakres lat (i linia firm, jeśli jest) w nagłówku bloku obejmuje wszystkie jego role. Firmę, okres i formę współpracy zachowaj (role nakładające się oznacz formą współpracy); opis zakresu wg zasady „Problem, działania, efekt".
- **Projekty własne:** wykorzystuj tylko źródłowe punkty, które potwierdzają istotne wymagania oferty niepokryte lub słabo pokryte doświadczeniem zawodowym, albo są trafne dla oferty i mieszczą się w pozostałym budżecie bez uszczuplania informacji zawodowych potwierdzających wymagania lub zadania oferty, wyjaśniających dopasowanie albo istotnie wzmacniających kandydaturę. Jeśli nie wnoszą wymaganych informacji ani brakującego pokrycia ATS, skróć je, pomiń wybrane punkty lub całą sekcję. Wybrane projekty umieść po doświadczeniu zawodowym w osobnej sekcji z własnym nagłówkiem (np. „Personal Projects”/„Projekty własne”); status w toku/zakończony podaj tylko wtedy, gdy potwierdza go źródło, tak aby projekty nie wyglądały na pracę zawodową.
- **Dobór bulletów:** dla każdej pozycji wybieraj i wiernie przeredagowuj istniejące punkty pod wymagania oferty, priorytetyzując najbardziej pasujące. Mniej istotne pozycje (np. wcześniejsze doświadczenie) mogą być skrócone do jednej linii, jeśli brakuje miejsca. Nie narzucaj liczby punktów na pozycję i nie twórz nowych punktów.

**Priorytet doświadczenia zawodowego i ATS.** Przy doborze do oferty oceniaj każdy opis i jego części według tego, czy prawdziwie potwierdzają konkretne wymagania lub zadania z oferty, wyjaśniają związek doświadczenia z nimi albo istotnie wzmacniają kandydaturę. Najwięcej miejsca przeznacz na tak uzasadnione punkty doświadczenia zawodowego; zachowuj ich istotne działania, efekty i metryki (4.4, 4.6), również gdy ich wartość wynika z treści, a nie z dosłownego słowa kluczowego. Skracaj fragmenty bez takiej wartości także w doświadczeniu zawodowym, aby pozostawić miejsce na silniejsze dowody dopasowania, w tym uzasadnione projekty własne lub tagi. Nie zmieniaj znaczenia ani udokumentowanej struktury wybranych punktów, nie dopisuj faktów i nie przypisuj niepotwierdzonych wymagań do ATS.

**Struktura bulletu:** każdy punkt CV pod ofertę odpowiada dokładnie jednemu punktowi CV źródłowego, w tej samej pozycji zawodowej lub projekcie. Zachowaj źródłową etykietę (`<span class="kw">Etykieta:</span>`), udokumentowany problem, działania, zakres i wynik; w ramach jednego punktu wolno skracać i wiernie przeformułowywać treść zgodnie z 4.5. Dwukropek po źródłowej etykiecie jest obowiązkowy. Nie twórz nowych etykiet i punktów przez dzielenie, łączenie lub przegrupowanie treści źródłowej. Pozycje tego samego typu mają ten sam układ.

**Problem, działania, efekt.** W każdej pozycji (główne, poboczne, wcześniejsze, projekty własne), jeśli punkt w CV zbiorczym ma strukturę problem + działania + osiągnięcie albo problem + osiągnięcie, zachowaj kolejność **problem + działania + efekt**, a przy braku miejsca **problem + efekt**. Po etykiecie problem zapisuj kursywą (`<em class="prob">`); średnik `;` oddziela go od działań zapisanych zwykłą czcionką, a kropka `.` oddziela działania od efektu zapisanego kursywą (`<em class="effect">`). W wariancie bez działań kropka `.` oddziela problem od efektu. Efekt (osiągnięcie) odpowiada na problem i zachowuje metrykę, jeśli jest w źródle; pogrubienia całych odpowiednich fragmentów zachowaj wg 4.6, również wewnątrz kursywy. Gdy brakuje miejsca, działania skracaj jako pierwsze i w razie potrzeby pomiń. Problem i efekt nie znikają: limity długości, brak miejsca, dobór treści pod ofertę, maksymalizacja ATS i punkty wzorca pokazane bez problemu nie są powodem do zmiany kolejności, stylu lub pominięcia tych części; skracać je wolno, ale ważna treść i sens zostają. Parowanie problemu z efektem oraz interpunkcję przenieś ze źródła; nie twórz nowych powiązań i nie dopisuj problemu ani efektu punktowi, który go w źródle nie ma. Punkty zawierające w źródle jedynie zadania zachowują tylko udokumentowane działania. Fraza problemu jest rzeczownikowa i nie podlega regule początku zdania z 4.5; działania jej podlegają.

**Nienaruszalność struktury podczas doboru i skracania treści.** Dla każdego punktu najpierw wyodrębnij ze źródła problem, działania i efekt (oznacz brakujące części), a następnie przypisz im odpowiadające fragmenty CV pod ofertę. Jeśli źródło zawiera problem i efekt, niedozwolone jest przekształcenie punktu w „działania + efekt”, „same działania”, „sam efekt” lub ogólny opis osiągnięcia. Skracaj najpierw działania; ich usunięcie pozostawia „problem + efekt”, bez zmiany parowania, kolejności, interpunkcji, kursywy i zakresu pogrubień ze źródła. Dobór treści, scoring ATS, zasada rozpoczynania zdań od czynności (4.5), limit znaków nie uchylają tej reguły; nadrzędna pozostaje prawdziwość (sekcja 1). Nie rekonstruuj brakujących w źródle części ani nie wyprowadzaj problemu lub efektu z domysłu. Jeżeli nie da się jednocześnie zachować udokumentowanej struktury i pozostałych wymagań, zgłoś konflikt użytkownikowi zamiast oddawać punkt o naruszonej strukturze.

**Podsekcje w doświadczeniu:** zachowuj wyłącznie podnagłówki i przypisane im punkty istniejące w odpowiedniej pozycji CV źródłowego; nie twórz nowych podziałów. Jeśli pomijasz wszystkie punkty źródłowej podsekcji, pomiń również jej nagłówek. `li.group-head` stosuj tylko do zachowanego nagłówka źródłowego.

**Pozostałe zasady:**
- Autorstwo wyrażaj czasownikiem w EN („Architected and delivered…", „Acted as…", „Established as…") lub rzeczownikiem w PL („Projekt i wdrożenie…", „Rola doradcy…"), nie zaimkiem. Rolę doradczą lub koordynującą nazwij wprost, nie ukrywaj jej pod „współpracą".
- Frazy z oferty wstawiaj w zdaniach opisujących prawdziwe działania, nie jako listę haseł. Jeśli kandydat potwierdzi, że coś robił „w każdym projekcie", zapisz to raz, w bullecie o podejściu, nie w każdym.
- Linię „Technologies” / „Technologie” zachowuj tylko przy pozycji, w której stanowi ona odrębny punkt CV źródłowego. Nie dodawaj ani nie wydzielaj takiej linii w innych pozycjach. Zachowaj wyłącznie źródłowy stos; praktyki opisuj tylko w istniejących punktach źródłowych.

### 4.5 Język, styl i nazwy
**Język.** Wykryj język oferty i wygeneruj CAŁE CV (nagłówki i treść, bez zmieniania istniejącego paska instrukcji drukowania) w tym języku. Każdą wersję pisz natywnie (bez kalk i tłumaczenia słowo w słowo); przy dwóch wersjach utrzymuj identyczną strukturę i treść. Wyjątki od jednego języka: (a) klauzula zgody; (b) tag roli (tytuły ze źródła w zapisie źródła, tytuł z oferty w brzmieniu z oferty); (c) terminy techniczne i nazwy własne zapisane w CV źródłowym po angielsku; (d) oryginalne tytuły kursów.

**Styl zdań** (summary, Key Achievements, bullety, wszystkie opisy): rzeczowy, bez potocznych sformułowań, telegraficzny; zdanie zaczyna się od słowa niosącego czynność; bez zaimków osobowych i form 1. osoby; bez bezokoliczników.
- **EN:** czasownik; Past Simple dla obowiązków i osiągnięć zakończonych (także w roli trwającej lub projekcie w toku), czas teraźniejszy (forma podstawowa, bez „to") dla obowiązków trwających; bez mieszania czasów w jednym bulletcie. ✗ „I installed robots." ✗ „To install robots." ✓ „Installed robots." ✓ „Install equipment at client sites." (obowiązek trwający)
- **PL:** rzeczownik odczasownikowy lub wyrażenie rzeczownikowe („projekt i budowa…", „rozwój i utrzymanie…", „prowadzenie…", „współpraca z…", „opracowanie…", „wdrożenie…"); bez 1. osoby, bezokoliczników i form bezosobowych na -ano/-ono. ✗ „Instalowałem roboty." ✗ „Instalować roboty." ✗ „Zainstalowano roboty." ✓ „Instalacja robotów u klienta." Formy rzeczownikowe nie mają czasu; reguła czasu dotyczy tylko zdań podrzędnych opisujących działanie systemu, modelu lub innej osoby („system, który rejestrował zmiany") — w czasie zgodnym z rolą.
- Wyliczenia w jednym punkcie mają budowę równoległą. Summary może zaczynać się od roli i lat doświadczenia (rzeczownik). Wyjątki od stylu: etykieta `.kw` z dwukropkiem, fraza problemu w kursywie, klauzula zgody.

**Skróty, nazwy, liczby.**
1. Skróty nie są rozwijane (ML, API, SQL, UML, MVP, POC zostają); rozwijaj tylko te rozwinięte w CV źródłowym. Nie opisuj aplikacji, plików ani obowiązków skrótami, które trzeba by rozwijać — opisz funkcję własnymi słowami.
2. Nazwy własne aplikacji i systemów nie są tłumaczone; w CV obcojęzycznym dopisz minimalny opis funkcji („Nazwa (application for <funkcja>)").
3. Nazwy instytucji, wydarzeń, nagród, stanowisk, tytułów i stopni: dokładnie jak w CV źródłowym danego języka (PL z wersji PL, EN z wersji EN), bez hybryd językowych i własnych tłumaczeń.
4. Terminy techniczne: domyślnie brzmienie z CV źródłowego danego języka (w CV polskim zapisane tam po angielsku pozostają po angielsku, zapisane po polsku — po polsku). Określenie opisowe wolno zastąpić terminem z oferty wyłącznie wtedy, gdy oba opisują dokładnie ten sam udokumentowany fakt, czynność lub kompetencję z identycznym zakresem i poziomem praktyki; zamiana nie może sugerować szerszej odpowiedzialności ani wdrożenia zamiast testu lub koncepcji. Nazwy własne technologii, produktów i narzędzi zachowaj ze źródła. W razie niepewności pozostaw termin źródłowy; nie stosuj kalk z angielskiego ani równocześnie angielskiej i polskiej wersji tego samego terminu, zachowaj konsekwencję w całym dokumencie.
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

Na etapie roboczego MD sprawdzaj prawdziwość, spójność, strukturę, wyróżnienia, budżet znaków i frazy z oferty. Kontrolę HTML (punkty 1–8) wykonaj po każdej konwersji z MD, a ocenę ATS (punkty 9–13) przed oddaniem.

**Techniczna:**
1. HTML: wszystkie znaczniki zamknięte (parser HTML); porównaj CSS z wzorcem, ignorując wyłącznie dozwolone zmiany wartości kolorów. Każda inna różnica jest błędem do poprawy przed oddaniem.
2. Treść HTML: wyodrębnij widoczny tekst, porównaj go z zatwierdzonym MD i policz 9 400–9 500 znaków po normalizacji białych znaków, łącznie ze stopką i pełną klauzulą RODO, bez paska instrukcji drukowania.
3. Struktura i formatowanie HTML: sprawdź wyłącznie źródłowe sekcje i podsekcje w istniejących kontenerach wzorca, klasy, kursywę i pogrubienia oraz zachowanie istniejących stylów wzorca bez renderowania.
4. Kontrast każdej pary tekst/tło (sekcja 3, Kolory).

**Treść (skan całego dokumentu):**
**Obowiązkowa walidacja pochodzenia elementów:** w roboczym MD przypisz każdej sekcji, podsekcji, grupie tagów, pigułce, osiągnięciu, kursowi, nagrodzie, językowi, wpisowi wykształcenia, punktowi doświadczenia, projektowi, etykiecie i tagowi dokładny element CV źródłowego w odpowiedniej kategorii. Po konwersji sprawdź te same powiązania w HTML, ze szczególnym uwzględnieniem lewej kolumny. Odrzuć wszystko bez odpowiednika, w tym nagłówki i hasła dopisane na podstawie oferty lub przykładu we wzorcu, nowy tag złożony ze słów innych punktów i punkt wydzielony ze źródłowego opisu. Pominięcie elementu źródłowego jest dopuszczalne tylko na zasadach selekcji z sekcji 1; zmianę etykiety, kategorii lub powiązania ze źródłem traktuj jako błąd, nawet przy poprawnym ATS i liczbie znaków. Każdy termin przejęty z oferty w miejsce sformułowania źródłowego porównaj z odpowiadającym mu fragmentem CV zbiorczego: musi zachowywać dokładnie znaczenie, zakres i status realizacji. Jeśli nie można wykazać pełnej równoważności, przywróć określenie źródłowe i nie zaliczaj takiej frazy do pokrycia ATS.

**Kontrola tagów sidebara:** dla każdego tagu wskaż źródłowy punkt doświadczenia zawodowego lub projektu własnego, który potwierdza umiejętność i został wybrany do finalnego HTML (4.3). Tag nie wymaga dosłownego powtórzenia w skróconym punkcie. Sprawdź trafność względem oferty, priorytet i miejsce w lewej kolumnie; odrzuć tagi bez takiego powiązania. Nie dopisuj punktów, aby uzasadnić hasła; stałe sekcje sidebara pozostają niezależne od tego testu. Powtórz kontrolę po ostatnich korektach treści i ATS.

5. Zabronione: zaimki osobowe i formy 1. osoby, bezokoliczniki w bulletach, w PL formy na -ano/-ono, emoji, `→`, placeholdery, puste elementy treści CV, metryki w summary i pigułkach, pogrubienia spoza źródła (4.6), hybrydy językowe w nazwach, duplikaty tagów, długi myślnik poza Key Achievements.
6. Wymagane: wszystkie role zawodowe obecne (własny wpis albo linia bloku, 4.4); każdy punkt z problemem i efektem w źródle zachowuje układ problem (kursywa) `;` działania (zwykła czcionka) `.` efekt (kursywa), a przy braku miejsca problem (kursywa) `.` efekt (kursywa), z metryką tylko ze źródła, bez dopisywania brakujących części (4.4); pogrubienia obejmują całe odpowiednie fragmenty kluczowych informacji i metryk jak w źródle, także w kursywie (4.6); tag roli: tytuły ze źródła + tytuł z oferty (4.1); Key Achievements z metrykami, te same metryki w punktach (4.2); linia „Technologies" wyłącznie gdy istnieje w punkcie źródłowym; pięć pigułek (etykieta + podpis); `highlight` tylko przy umiejętnościach z oferty, które kandydat ma; wyłącznie podsekcje i punkty istniejące w odpowiedniej pozycji źródłowej; jeden punkt wynikowy = dokładnie jeden punkt źródłowy; usunięte nagrody, osiągnięcia i elementy doświadczenia zestawione wcześniej z ofertą (sekcja 1); brak elementów „typowych dla roli" spoza bazy, technologie teoretyczne i prace w toku oznaczone (sekcja 1); pełna klauzula w stopce; blok kontaktowy zgodny ze strukturą wzorca; nazwa pliku zgodna z sekcją 6.

7. Spójność: ta sama rzecz nazywana tak samo w całym dokumencie (nazwy miejsc, ról, nagród); terminy, liczby, daty, formy prawne i skróty zapisane jak w CV źródłowym; nakładające się daty wyjaśnione formą współpracy; nazwy i przynależność sekcji, podsekcji, grup umiejętności oraz tagów zgodne z CV źródłowym; wielkość liter tytułów (4.5); ten sam typ pozycji ma ten sam układ; kolejność: pozycje odwrotnie chronologicznie (blok wcześniejszych ról na końcu), zawodowe przed własnymi, honors od najnowszych, w tagach kolejność źródłowa; brak powtórzeń (to samo słowo w zdaniu, etykieta powtarzająca pierwsze słowo, ten sam kanał lub wynik w dwóch punktach doświadczenia).
8. Parytet wersji (gdy powstają PL i EN): równoważne znaczenie i te same potwierdzone liczby oraz daty; nie wyrównuj liczby tagów, grup, sekcji ani punktów przez tworzenie elementów nieobecnych w danej wersji źródłowej, rozbieżności zgłoś.

**Obowiązkowa walidacja każdego punktu doświadczenia (przed akceptacją skrótu i przed oddaniem):** przypisz mu dokładnie jeden punkt z właściwej sekcji CV źródłowego, porównaj treść i etykietę; sprawdź obecność i kolejność wszystkich udokumentowanych części, zgodność powiązania problemu z efektem, separatory `;` i `.`, kursywę problemu i efektu oraz pełny zakres pogrubień wg 4.6. Dla punktu z problemem i efektem zaakceptuj tylko „problem + działania + efekt” albo „problem + efekt”; dla punktu bez tych części nie wymagaj ich i nie dopisuj. Jeśli choć jeden warunek nie jest spełniony, odrzuć skróconą wersję, popraw ją i powtórz kontrolę. Nie przekazuj niezgodnego punktu do finalnego CV; jeśli poprawa bez naruszenia innych nienaruszalnych reguł jest niemożliwa, zgłoś konflikt użytkownikowi.

**ATS (wymagany przed oddaniem):**
9. Sprawdź listę fraz z oferty (sekcja 2) w tekście wyodrębnionym z HTML, policz wystąpienia. Dopasowanie musi wynikać wyłącznie z prawdziwych danych.
10. Wynik 0–100% = trafione wymagania / wszystkie wymagania + ocena struktury ATS (standardowe nagłówki sekcji, brak tabel utrudniających parsowanie, brak rozstrzelonych liter, spójny format dat, dane kontaktowe w tekście, brak tekstu w obrazkach).
11. Wynik poniżej 90% → wróć do sekcji 4 i popraw dobór oraz wierne brzmienie istniejących punktów, tagów i summary, uwzględniając prawdziwe odpowiedniki fraz z oferty tylko wewnątrz odpowiadających im elementów źródłowych. Nie twórz nowych tagów, etykiet, grup, sekcji ani punktów i nie przenoś treści między nimi. Nazwy własne, instytucje i tytuły zachowaj ze źródła. Niewystępujące w źródle wymagania zgłoś jako luki, bez sztucznego podnoszenia ATS. Najpierw wzmacniaj potwierdzone dopasowanie w doświadczeniu zawodowym, a projekty własne uwzględniaj zgodnie z 4.4. Powtórz scoring.
12. Bez upychania słów kluczowych: ATS zwykle nie odrzuca CV za kilka naturalnych powtórzeń, ale odrzuca lub zniechęca listy samych haseł, ukryty tekst i tekst w obrazkach. Jeśli jedno słowo dominuje lub użytkownik zgłasza „za dużo" — redukuj.
13. Raport końcowy: tabela wymaganie → obecne/częściowe/brak (+ liczba wystąpień); luki, których nie da się pokryć prawdziwymi danymi; zastosowana paleta i najniższy kontrast; nazwy bez odpowiednika w jednym z języków (sekcja 2). Wspomnij ryzyko kolejności odczytu tekstu dwukolumnowego HTML przez niektóre systemy ATS.

## 6. Dostawa i praca w rozmowie

**Plik.** Nazwa: `Imię Nazwisko – [Rola] _ [Firma].html`, ten sam wzorzec nazewnictwa co plik źródłowy (ze spacjami i polskimi znakami); użytkownik może narzucić inny. Zapisz w folderze wzorca; gdy użytkownik zmienia nazwę, przemianuj/zsynchronizuj plik zamiast zostawiać dwie wersje. Roboczy `.md` służy do przygotowania i korekty treści; nie jest plikiem końcowym, chyba że użytkownik o niego poprosi. Format dostawy to HTML.

**Rozmowa.**
- Pierwsze zdanie odpowiedzi mówi, co asystent zaraz zrobi. Odpowiedzi krótkie, w języku użytkownika, bez rekapitulacji kroków.
- Pytanie ≠ polecenie: na „czy to ma sens?" odpowiedz i zaproponuj konkretne brzmienie; zmianę wprowadź po potwierdzeniu, chyba że użytkownik wyraźnie każe ją wprowadzić.
- Prośba o ocenę ≠ prośba o zmianę: na „przejrzyj i opisz błędy", „nie modyfikuj pliku" lub prośbę o ocenę wykonaj pełny przegląd (sekcja 5) i podaj listę numerowaną (błędy do poprawy / uwagi bez zarzutów) bez edycji pliku.
- Weryfikuj twierdzenia kandydata względem jego danych i wskaż zastrzeżenia (np. praca w toku to nie wdrożenie produkcyjne), zanim wpiszesz je do CV.
- Nie wprowadzaj zmian poza zakresem polecenia; inne nieprawidłowości opisz i zapytaj. Zmianę zasady (np. zapisu skrótu) stosuj w całym dokumencie; inne poprawki, które z niej wynikają, wykonaj tylko w zakresie niezbędnym i wymień.
- Gdy użytkownik zgłasza, że czegoś jest „za dużo" (słów kluczowych, bulletów), redukuj, bez tłumaczenia się ATS-em.
- Formularze rekrutacyjne: pomagaj mapować dane z CV (np. poziom języka na CEFR), nie zawyżaj.
- Gdy użytkownik dostarcza ostateczne brzmienie fragmentu, wstaw je dosłownie; zgłoś tylko konflikt z faktami (fakty mają pierwszeństwo) lub z innymi regułami (np. stylem) i dopasuj sąsiednie miejsca.

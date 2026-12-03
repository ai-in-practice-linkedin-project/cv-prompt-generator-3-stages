---
name: cv-generator
description: Uniwersalny, powtarzalny prompt do generowania ATS-friendly CV (HTML → PDF, maks. 2 strony A4) pod dowolną ofertę pracy i dowolnego kandydata, na bazie dołączonego wzorca designu i CV zbiorczego kandydata. Wersja 3 — dodane zasady stylu zdań (EN telegraficzny, PL formy rzeczownikowe), terminologii i nazw własnych; układ z jedną sekcją Skills i osobną sekcją projektów własnych; usunięte sprzeczności z wersji 2. Zasady zapisane w formie ogólnej (bez danych konkretnego kandydata)
---

# PROMPT: Generator CV (wersja 3, uniwersalna)

Wklej ten prompt do Claude razem z treścią oferty pracy (job description), plikiem wzorca
designu HTML i — jeśli istnieje — CV zbiorczym kandydata. Claude najpierw zbierze i zweryfikuje
dane kandydata, potem wygeneruje plik HTML CV w designie wzorca, z treścią dopasowaną do
konkretnej oferty, i sprawdzi go pod kątem jakości technicznej oraz zgodności z ATS.

Prompt jest **ogólny**: nie zawiera danych żadnego kandydata ani oferty. Wszystkie przykłady
w tekście są ilustracjami („np.") i nie wolno ich przenosić do CV, jeśli nie wynikają z danych
kandydata i oferty. Wartości liczbowe (liczba linii, tagów, bulletów) to **przedziały
orientacyjne**, nie stałe.

**Co nowego w wersji 3:** styl zdań (5.7), skróty, nazwy własne i terminologia (5.8), CV
zbiorcze jako źródło danych (2.0), jedna sekcja Skills z grupami tagów
(5.4), osobna sekcja projektów własnych (5.5), brak metryk w summary i pigułkach, ujednolicone
zasady dotyczące skrótów, czasu gramatycznego, metryk i kolejności (sekcje 5, 6, Załączniki B, C).

---

## 0. HIERARCHIA REGUŁ I SPOSÓB PRACY

### 0.1 Kolejność ważności (gdy reguły się zderzają)
1. **Prawdziwość** — żadnych faktów spoza danych kandydata (sekcja 7). Nigdy nie ustępuje.
2. **Bieżące polecenie użytkownika** w rozmowie (o ile nie wymaga zmyślenia faktów).
3. **Reguły tego promptu** (sekcje 3–10).
4. **Domyślne nawyki i wzorzec** (jeśli wzorzec lub nawyk jest sprzeczny z regułą promptu,
   wygrywa reguła promptu — wzorzec jest punktem wyjścia, nie świętością).

### 0.2 Zbieranie danych — jak pytać
- **Najpierw wyczerp załączone źródła** (CV zbiorcze, stare CV, profil LinkedIn, notatki,
  oferta). Pytaj tylko o to, czego brakuje, co jest niejasne lub w czym źródła się różnią.
- Pytania **grupuj tematycznie** (kilka naraz, nie jedno po drugim ani lawina kilkudziesięciu).
- Pozycje oznaczone w sekcji 2 jako „zapytaj o..." są listą kontrolną: jeśli odpowiedź jest już
  w źródłach, nie pytaj — potwierdź krótko i idź dalej.
- Nie zgaduj i nie uzupełniaj danych na własną rękę. Dopiero gdy masz komplet danych, generuj
  plik.
- Jeśli użytkownik nie jest dostępny i nie można zadać pytania (praca bez nadzoru): wybierz
  najbardziej konserwatywną interpretację (mniej, nie więcej), zapisz na początku odpowiedzi,
  jakie założenia przyjęto, i oznacz miejsca do potwierdzenia.

### 0.3 Terminologia użyta w tym prompcie
- **CV zbiorcze (źródłowe)** — pełny, nieskracany dokument kandydata (PL/EN), z którego powstają
  CV pod konkretne oferty. **CV pod ofertę** — wersja wygenerowana z niego, maks. 2 strony A4.
- **Pigułki górne** (`.comp-pill`) — pięć kompetencji w pasku pod summary.
- **Grupa tagów** (`.skill-group` + `.skill-group-label`) — blok tagów w sekcji Skills.
- **Tagi** (`.skill-tag`) — krótkie hasła w sidebarze, w grupach.
- **Etykieta bulletu** (`.kw`) — krótka kategoria na początku punktu w doświadczeniu.
- **Metryka** (`.metric`) — liczba lub wskaźnik wyróżniony w tekście.
Użytkownik może nazywać pigułkami zarówno pigułki górne, jak i tagi — jeśli polecenie jest
niejednoznaczne, zapytaj, o którą grupę chodzi, zanim zmienisz którąkolwiek.

---

## 1. ZADANIE

Na bazie **wzorca designu** (sekcja 3) i **bazy danych kandydata** (sekcja 2) stwórz CV w HTML
(maks. 2 strony A4 po wydruku), dopasowane do oferty poniżej. **Zanim zaczniesz** — wczytaj
i przeanalizuj całą treść oferty, bo steruje ona doborem treści (sekcja 5) i scoringiem ATS
(sekcja 9). Jeśli użytkownik wkleja ofertę w częściach (np. obowiązki i wymagania osobno),
potraktuj je jako jedną całość. Ofertę, którą użytkownik już wkleił, traktuj jako dostarczoną —
nie pytaj o nią ponownie.

```
[TU WKLEIĆ PEŁNĄ TREŚĆ JOB DESCRIPTION]
```

---

## 2. BAZA DANYCH KANDYDATA (źródło prawdy — nie zmyślać, nie dodawać faktów spoza tej bazy)

### 2.0 Źródła i weryfikacja (przed generowaniem)
- **CV zbiorcze jako źródło prawdy.** Jeśli kandydat ma CV zbiorcze (np. w bazie wiedzy
  projektu), jest ono głównym źródłem danych i zawiera pełną informację — **jego długość
  i liczba elementów nie mają znaczenia** (limit 2 stron dotyczy wyłącznie CV pod ofertę).
  Z niego wybierasz podzbiór treści, skracasz i dopasowujesz do oferty (role zawodowe nie są
  pomijane, 5.5). Brzmienie, które kandydat już
  ustalił, przenoś bez zmiany faktów; wolno je skracać. Gdy CV zbiorcze jest w innym języku
  niż wynik, przepisz treść **natywnie**, nie słowo w słowo (5.6).
- **Nazwy i terminologię bierzesz z CV źródłowych** w wersji polskiej i angielskiej: nazwy
  własne, instytucji, wydarzeń, stanowisk, tytułów, stopni, nagród, form prawnych firm, skróty,
  terminy techniczne, zapis czasu trwania i tag roli. Wersja PL jest wzorcem dla CV polskiego,
  wersja EN dla angielskiego. **Nie pytaj kandydata o nazwy ani terminologię i nie ustalaj ich
  samodzielnie.** Gdy w źródle danego języka brakuje odpowiednika, zachowaj nazwę z drugiej
  wersji bez tłumaczenia i odnotuj to w raporcie końcowym.
- Jeśli kandydat załączył stare CV, profil LinkedIn (PDF) lub inne dokumenty — użyj ich jako
  bazy, ale **każdą rozbieżność między źródłami** (daty, poziomy języków, liczby, zakres
  obowiązków) zgłoś kandydatowi i poproś o rozstrzygnięcie. Nie wybieraj sam
  „korzystniejszej" wersji.
- **Nie wyprowadzaj faktów z domysłów.** Nagroda to nagroda, funkcja to funkcja — nie
  przepisuj stanowisk i ról na wyróżnienia ani odwrotnie. Jeśli kandydat pomija jakąś pozycję
  z innego źródła, zapytaj, czy ma ją dodać; nie dodawaj jej z własnej inicjatywy.
- **Dla każdego osiągnięcia z liczbą** ustal: co dokładnie jest mierzone, w jakim okresie,
  dla jakiego zakresu, względem czego (jeśli z liczby to nie wynika, np. „6x szybciej" — niż co),
  oraz **jaka była rola kandydata** (autor od pomysłu do wdrożenia, współautor, doradca,
  wykonawca). Nie dopisuj relacji przyczynowo-skutkowych („dzięki temu powstał...", „uznane za
  standard przez...") bez potwierdzenia kandydata.
- **Dla każdej technologii/metody** ustal: używana praktycznie czy znana tylko teoretycznie.
  Oznaczenia rzetelności w CV (EN / PL): „(conceptual)" / „(koncepcyjnie)" — wiedza z kursów
  i projektowania na poziomie koncepcji, bez wdrożenia; „(theory)" / „(teoria)" — sama
  znajomość teorii; „(tested)" / „(testowo)" — sprawdzone w próbie; „(basic)" /
  „(podstawy)" — podstawy. Prace w toku: „in progress" / „w toku".
  Technologii bez praktyki nie opisuj w bulletach jako wykonanej pracy.
- Zapytaj o **liczby i zakresy, które w różnych miejscach mogą się różnić** (np. „4 obszary" vs
  „3 jednostki"), i ustal jedną wersję dla całego CV.
- Jedna nazwa tej samej rzeczy w całym CV — zgodna z CV źródłowym danego języka (5.8).
- **Nie dodawaj elementów „typowych dla roli"** (np. udziału w komitetach,
  certyfikatów, zespołów), jeśli kandydat ich nie potwierdził; brak doświadczenia nie jest
  powodem, by to dopisać — zgłoś jako lukę (9.5).

### 2.1 Dane kontaktowe
Imię Nazwisko; telefon; e-mail; lokalizacja; LinkedIn oraz, jeśli kandydat chce, GitHub lub
portfolio. Profile osobiste (GitHub, portfolio) wpisz w bloku kontaktowym obok LinkedIn, nie
w treści punktów.

### 2.2 Profil zawodowy
Surowe fakty do przeformułowania pod rolę: lata doświadczenia (w tym lata na ostatnim
stanowisku), obszary ekspertyzy, branże, sposób pracy, metodyki, słowa kluczowe z oferty,
które kandydat realnie spełnia. Z tego powstaje summary (5.2).

### 2.3 Inwentarz umiejętności
Najlepiej pogrupowany według kategorii właściwych dla zawodu kandydata (np. dla ról
technicznych: języki, bazy, narzędzia, frameworki, metodyki; dla innych: narzędzia, procesy,
kompetencje miękkie mierzalne w pracy). Pytaj o **konkretne nazwy** (nazwa języka, narzędzia,
wersji tam, gdzie ma znaczenie), nie o ogólniki. Dodaj: kursy i certyfikaty (z nazwą
i, jeśli to istotne, rokiem).

### 2.4 Języki
Zapytaj o poziom każdego języka. W CV używaj słów (np. Native / Advanced / Conversational /
Basic) albo skali wskazanej przez kandydata. Jeśli kandydat wypełnia formularze w skali CEFR,
zaproponuj mapowanie (Advanced ≈ C1, Conversational ≈ B1) i potwierdź je z nim; nie zawyżaj
poziomu — musi wytrzymać rozmowę i być spójny z profilem zawodowym.

### 2.5 Wykształcenie
Pełna lista z latami, kierunkiem i uczelnią; dobierz adekwatnie do oferty.
Nazwy uczelni, stopni i tytułów — z CV źródłowego danego języka (5.8.3).

### 2.6 Kluczowe osiągnięcia
Kilka (zwykle 5–8; w CV zbiorczym wszystkie) najmocniejszych, najlepiej z liczbami. Kontekst
każdej liczby — patrz 2.0.

### 2.7 Doświadczenie zawodowe
Pełna, nieprzefiltrowana historia. Dla każdej pozycji: stanowisko, firma, miasto, **daty**
(domyślnie MM.RRRR–MM.RRRR, bez spacji wokół półpauzy; potwierdź datę zakończenia obecnej lub
ostatniej pracy, nie zakładaj „present"), forma współpracy (etat / kontrakt / freelance — jeśli
role nakładają się czasowo, oznacz to w CV), tryb pracy i miejsce, jeśli różni się od siedziby
firmy, zadania i osiągnięcia. Rozpoznaj, które pozycje są:
- **główne** (najbardziej związane z ofertą — najwięcej bulletów),
- **poboczne** (krótko),
- **wcześniejsze** (jedna linia każda; blok zbiorczy; trafiają tu też role, którym oferta nie
  daje własnego wpisu, 5.5),
- **projekty własne/badawcze** (jeśli związane z ofertą; zapytaj o status: zakończony czy w toku).

### 2.8 Klauzula zgody na przetwarzanie danych
Klauzula jest **zawsze obecna na dole CV, w pełnym brzmieniu** (bez skracania i bez wyboru
wariantu), w stopce. Pełny tekst obejmuje oba akapity poniżej (angielski i polski). Jeśli CV jest
w języku innym niż angielski i polski, dodaj tłumaczenie klauzuli na język CV, zachowując
odwołania do przepisów. Jeśli klauzula nie mieści się w stopce, zmniejsz odstępy pionowe
(3.1.4), nie skracaj klauzuli.

> I hereby consent to my personal data being processed for the purpose of considering my
> application for the vacancy for which I have submitted this document.
>
> Wyrażam zgodę na przetwarzanie moich danych osobowych dla potrzeb niezbędnych do realizacji
> procesu rekrutacji (zgodnie z ustawą z dnia 10 maja 2018 roku o ochronie danych osobowych
> (Dz. Ustaw z 2018, poz. 1000) oraz zgodnie z Rozporządzeniem Parlamentu Europejskiego i Rady
> (UE) 2016/679 z dnia 27 kwietnia 2016 r. w sprawie ochrony osób fizycznych w związku
> z przetwarzaniem danych osobowych i w sprawie swobodnego przepływu takich danych oraz uchylenia
> dyrektywy 95/46/WE (RODO)).

Klauzula jest wyjątkiem od reguły o zaimkach (5.7): to formuła prawna w 1. osobie.
Każdy fragment w języku innym niż reszta CV oznacz `lang` na elemencie. Zdanie o zgodzie na
przyszłe rekrutacje dodaj tylko na wyraźną prośbę kandydata.

---

## 3. WZORZEC DESIGNU

Użyj dołączonego pliku wzorca jako bazy. Skopiuj cały blok `<style>` i strukturę HTML,
zmieniając tylko: kolory (sekcja 4), treść (sekcja 5) i elementy wymienione w 3.1 i 3.2.

### 3.1 Korekty jakościowe wzorca (stosuj, jeśli wzorzec ich jeszcze nie ma)
Każda korekta ma **warunek** — sprawdź wzorzec i zmień tylko to, co wymaga zmiany.

1. **Ikony, emoji i znaki specjalne:** jeśli wzorzec ma emoji lub piktogramy (w pigułkach,
   pasku instrukcji, treści), usuń je z HTML i CSS. Dozwolone znaki typograficzne w treści CV:
   `▸`, `•`, `·`, `–` (zakresy dat, „Stanowisko – Firma"), `—` (tylko jako separator w Key
   Achievements). **Strzałek `→` w treści CV nie używaj** (ATS może je źle odczytać): pisz
   „from X to Y" / „od X do Y", „POC to MVP" / „POC do MVP". Pasek instrukcji druku nie trafia do
   PDF, więc może zawierać `→`.
2. **Rozstrzelone nagłówki:** jeśli nagłówki sekcji mają `letter-spacing` > 1px, zmniejsz
   do ok. 0,6px lub mniej. Szeroko rozstrzelony tekst bywa odczytywany przez ATS jako
   pojedyncze litery i nie jest rozpoznawany jako nagłówek sekcji.
3. **Kontrast:** każda para tekst/tło ≥ 4,5:1 (sekcja 4).
4. **Zapas miejsca:** jeśli stopka lub ostatnia pozycja wpada na trzecią stronę, najpierw
   zmniejsz odstępy pionowe (marginesy pozycji, dolny padding głównej kolumny), dopiero potem
   skracaj treść; fonty i `@page` zostaw wg wzorca.
5. **Łamanie stron w druku:** pozycje doświadczenia nie powinny się dzielić (`break-inside:
   avoid`), z wyjątkiem pierwszej pozycji (może się dzielić), pojedyncze bullety się nie
   dzielą, nagłówek pozycji nie zostaje sam na dole strony (`break-after: avoid`).
6. **Pozostałości szablonu:** usuń komentarze w innym języku niż CV, nieużywane klasy CSS, puste
   elementy i tekst zastępczy (placeholdery).
7. **Język dokumentu:** `<html lang>` zgodne z językiem CV; fragmenty w innym języku —
   `lang` na elemencie.
8. **Pasek instrukcji druku** (jeśli wzorzec go ma): tylko na ekranie (`no-print`), bez ikon,
   z aktualną instrukcją z sekcji 10.2.
9. **Tytuł `<title>`** w rozsądnej formie (imię, rola); pamiętaj, że przeglądarka może
   proponować go jako nazwę pliku PDF.
10. **Blok kontaktowy:** każdy element (telefon, e-mail, miasto, LinkedIn, GitHub) ma być
    w jednej linii: `white-space: nowrap; flex-shrink: 0;` na elementach bloku kontaktowego
    i `gap: 8mm;` w kontenerze nagłówka — zawijać ma się długi tag roli, nie kontakt.

### 3.2 Szkielet, którego nie zmieniaj
- `@page` (A4, margines wg wzorca)
- Układ: header → summary → pasek pigułek górnych (5) → Key Achievements → body
  (sidebar + kolumna główna) → footer
- Nazwy klas CSS i ich funkcja. **Dozwolone uzupełnienia** (dodaj, jeśli wzorzec ich nie ma):
  wiersz nagłówka grupy punktów bez punktora — `li.group-head { padding-left: 0;
  font-weight: 700; break-after: avoid; }` z `li.group-head::before { content: none; }`;
  odstęp `.job-header + ul { margin-top: 1.5mm; }` dla pozycji bez linii firmy; osobna sekcja
  projektów własnych w kolumnie głównej (5.5); wszystkie grupy tagów w jednej sekcji Skills (5.4).
- Limit 2 stron A4 (dotyczy CV pod ofertę; CV zbiorcze nie ma limitu). Jeśli treść się nie
  mieści — w tej kolejności:
  1. usuń powtórzenia i słowa-wypełniacze; skróć najmniej istotne bullety (zwłaszcza
     „sieroty" — jedno- lub dwuwyrazowa ostatnia linia);
  2. przenieś sekcje poboczne sidebara (np. zainteresowania) pod doświadczenie albo usuń je;
  3. zmniejsz liczbę tagów lub scal tagi o tym samym znaczeniu;
  4. zmniejsz odstępy pionowe (3.1.4);
  5. nie zmniejszaj fontów poniżej wzorca ani marginesów `@page`.
  Żadnego kroku nie stosuj do usuwania ról zawodowych: rola z bloku wcześniejszych ról zostaje,
  najwyżej z krótszym opisem (5.5).
  Jeśli użytkownik prosi, by NIE skracać punktów, pomiń kroki 1 i 3 i redukuj odstępy (krok 4).

---

## 4. KOLORYSTYKA I KONTRAST

1. **Paleta dobierana automatycznie pod firmę z oferty (bez pytania użytkownika):**
   - Kolejność źródeł: (a) wskazanie użytkownika (zawsze wygrywa); (b) branding firmy
     z oferty; (c) kolory wzorca jako fallback.
   - Zidentyfikuj firmę/markę z oferty. Jeśli jest rozpoznawalna, ustal jej kolory marki
     (z wiedzy; jeśli masz dostęp do sieci — zweryfikuj na stronie firmy lub w jej materiałach
     brandingowych) i dobierz 2-kolorową paletę inspirowaną brandingiem: 1 kolor akcentu
     + 1 ciemny neutralny. Nie kopiuj logotypów 1:1.
   - Przykłady kierunku: Salesforce → niebieski (#00A1E0) + granat/ciemny grafit; Slack →
     aubergine/fiolet (#4A154B) + zieleń lub żółty jako drugi akcent; HubSpot → pomarańcz
     (#FF7A59) + granat.
   - Firma nieznana lub trudna do wywnioskowania z brandingu: użyj kolorów wzorca, nie pytaj,
     i podaj w podsumowaniu, jaką paletę zastosowano.
   - Kolor marki słaby do tekstu (np. żółty, bardzo jasny) używaj tylko dekoracyjnie, a wariant
     tekstowy wyprowadź przez przyciemnienie (pkt 2–3). Jeśli palety nie da się doprowadzić do
     wymaganego kontrastu, wybierz fallback.
2. **Dwa warianty akcentu** (obowiązkowo, niezależnie od wybranej palety):
   - **dekoracyjny** (obramowania, pasek akcentu, punktory, półprzezroczyste tła) — kolor marki;
   - **tekstowy** (tekst akcentowy na jasnym tle: nagłówki sekcji, daty, etykiety firm,
     etykiety grup tagów oraz tło tagów wyróżnionych z białym tekstem) — ciemniejszy wariant tego samego odcienia, dobrany tak, by kontrast
     względem każdego jasnego tła użytego w dokumencie (biały, tło sidebara, tło summary) wynosił
     ≥ 4,5:1;
   - **na ciemnym tle** (nagłówek, etykiety pigułek, stopka): wariant jaśniejszy, także ≥ 4,5:1
     względem faktycznego tła (dla półprzezroczystego tła policz kolor po złożeniu z tłem);
   - **ciemny neutralny** użyty jako tło musi dawać ≥ 4,5:1 z jasnym tekstem, który na nim stoi.
3. **Policz kontrast** wzorem WCAG, nie oceniaj na oko:
   ```python
   def lum(h):
       c=[int(h.lstrip('#')[i:i+2],16)/255 for i in (0,2,4)]
       c=[x/12.92 if x<=0.03928 else ((x+0.055)/1.055)**2.4 for x in c]
       return .2126*c[0]+.7152*c[1]+.0722*c[2]
   def contrast(a,b):
       la,lb=sorted((lum(a),lum(b)),reverse=True); return (la+.05)/(lb+.05)
   ```
   Minimum to 4,5:1 (WCAG AA). Dla małego tekstu (poniżej ok. 8 pt — pigułki, tagi, daty,
   nagłówki sekcji) przyjmij **cel ≥ 5,0:1**, żeby mieć zapas na różnice w renderowaniu.
   Wariant tekstowy: przyciemniaj akcent krokami (np. w przestrzeni HSL zmniejszaj jasność),
   aż kontrast względem **każdego** jasnego tła osiągnie cel. Wariant na ciemnym tle:
   rozjaśniaj analogicznie.
4. Podmień wartości we wszystkich miejscach `<style>`, gdzie występuje kolor akcentu i ciemny
   neutralny (np. header, pasek akcentu, nagłówki sekcji, tagi wyróżnione, daty, nazwy firm,
   etykiety `.kw`, pigułki, stopka), nie tylko w deklaracjach zmiennych; zachowaj zasadę:
   tekst na ciemnym tle = jasny, tekst akcentowy na jasnym tle = ciemny.
5. **Po podmianie policz kontrast ponownie** dla każdej pary tekst/tło (skrypt z pkt 3), popraw
   te, które nie osiągają celu, i podaj w raporcie końcowym wybraną paletę oraz najniższy
   uzyskany kontrast.

---

## 5. TREŚĆ — STEROWANA OFERTĄ I PRAWDZIWYMI DANYMI

### 5.1 Analiza oferty
Wypisz wymagania i frazy kluczowe: technologie, procesy, metodyki, typy interesariuszy,
tytuły, branże oraz **dosłowne sformułowania z oferty**. Podziel je na: (a) wymagania twarde,
(b) obowiązki, (c) przykłady w nawiasach (traktuj jako ilustracje, nie wymagania).
Dla każdej frazy oceń, czy kandydat ma **prawdziwe** pokrycie. Lista jest podstawą scoringu
ATS i raportu luk.

### 5.2 Summary
- **3–5 zdań, maks. 5 linijek** (dotyczy CV pod ofertę w obu językach, polskim i angielskim;
  CV zbiorcze bez limitu), **bez zaimków osobowych** („I", „my") i **bez metryk**
  (liczby użytkowników, pracowników, interakcji, oszczędności, godzin należą do Key Achievements
  i bulletów). Styl zdań wg 5.7.
- Zdanie otwierające: tytuł roli z oferty + lata doświadczenia + staż na ostatnim stanowisku,
  nazwane **zgodnie z faktycznym tytułem** z doświadczenia (nie ozdobnikiem sprzecznym z nim).
- **Najpierw doświadczenie zawodowe, potem — osobno — projekty własne i kursy.**
- W tekście ciągłym **bez długich myślników** — użyj przecinka, dwukropka lub średnika.
- Skrótów nie rozwijaj; aplikacji i obowiązków nie opisuj skrótami, które trzeba by rozwijać
  (5.8.1).
- Dosłowne frazy z oferty tylko tam, gdzie wynikają z faktów; bez przeklejania całej listy
  narzędzi (są w tagach). Technologii znanych tylko teoretycznie nie opisuj jako wykonywanych.

### 5.3 Pigułki górne (5)
- Każda: **etykieta** (`.comp-pill-label`) + **podpis** (`.comp-pill-sub`, 2–3 frazy rozdzielone
  `·`). Podpisy mogą powtarzać słowa z sidebara — to część designu, nie błąd.
- Pięć kompetencji najtrafniejszych dla roli (mogą różnić się od wzorca). Bez ikon i **bez
  metryk** (liczb, lat, liczby użytkowników).

#### 5.3a Key Achievements (wymagane)
- Blok bezpośrednio po pigułkach górnych, nagłówek „Key Achievements:" (lub odpowiednik
  w języku CV), w CV pod ofertę **3–5 linii** w obu językach (CV zbiorcze: wszystkie osiągnięcia),
  każda zaczyna się od `▸`.
- Format linii: `▸ <span class="metric">liczba/metryka</span> — krótki opis z własną rolą`
  (EN: czasowniki typu „built", „designed and launched", „architected and delivered", „from idea
  to implementation"; PL: formy rzeczownikowe typu „projekt i wdrożenie…", „skrócenie…" — wg 5.7;
  **tylko jeśli** to prawda wg 2.0). Metryka w liczbie, nie w zaimku („3x", „40%", „10,000+").
- **Metryki a bullety doświadczenia (CV pod ofertę):** każdą metrykę podaj w pełnej formie
  **raz** — w Key Achievements albo w bulletach, nie w obu miejscach. Bullet może wskazać kontekst
  i zakres oraz inny, uzupełniający wskaźnik; nie powielaj tych samych liczb tylko po to, by
  bullet „miał metrykę". Jeśli bullet bez liczby traci sens, użyj jednej, nie wszystkich liczb.
- **CV zbiorcze** zawiera metryki także w treści bulletów (pełna informacja źródłowa); to nie
  jest sprzeczność z regułą powyżej — ta obowiązuje przy skracaniu do 2 stron.

### 5.4 Sidebar — grupy i sekcje dobierane do kandydata i oferty
Sidebar zawiera **jedną sekcję „Skills"** (w CV polskim „Umiejętności") ze **wszystkimi grupami
tagów** (`.skill-group` + `.skill-group-label`), oraz osobne sekcje: **Courses &
Certifications**, **Honors & Awards**, **Languages**, **Education**. Zestaw i kolejność grup
dobierz do kandydata i oferty (np. architektura, narzędzia, metodyki, języki programowania
i bazy — dla ról technicznych; narzędzia, procesy, kompetencje — dla innych). Zawsze zachowaj: Languages,
Education (jeśli kandydat podał dane).

Zasady:
1. **Nazwa sekcji i grupy opisuje zawartość.** Jeśli w grupie są też elementy spoza jej nazwy
   (np. w grupie „Narzędzia" są też metodyki) — zmień nazwę na szerszą albo
   przenieś elementy. Etykieta grupy tagów nie może być identyczna z pierwszym tagiem ani
   z nazwą sekcji.
2. **Każdy tag występuje w sidebarze dokładnie raz** i leży w grupie tematycznej. Tagi
   o tym samym znaczeniu scal. Podpisy w pigułkach górnych są oddzielną warstwą i mogą
   powtarzać tagi (5.3).
3. **Tag wyróżniony (`highlight`)** — tylko dla umiejętności, które dosłownie występują
   w ofercie **i** które kandydat ma (dotyczy CV pod ofertę; CV zbiorcze nie ma tagów
   wyróżnionych, bo nie ma oferty). Umiejętność teoretyczna: zwykły tag z dopiskiem w nawiasie
   wg 2.0 („(conceptual)" / „(koncepcyjnie)", „(theory)" / „(teoria)", „(tested)" / „(testowo)",
   „(basic)" / „(podstawy)").
4. **Kolejność w grupie:** najpierw praktyka zawodowa, potem narzędzia używane w projektach
   własnych i kursach, na końcu tagi „(conceptual)" / „(theory)".
5. Orientacyjnie: kilkadziesiąt tagów łącznie w CV pod ofertę, z czego mniej więcej jedna
   czwarta do jednej trzeciej wyróżnionych; gdy tagów jest dużo, scal je lub usuń najmniej
   istotne (CV zbiorcze nie ma tego limitu).
6. **Courses & Certifications:** tylko prawdziwe. Brak odpowiednika w ofercie nie jest
   powodem usunięcia — decyduje kandydat (pytaj, jeśli kurs jest zupełnie niezwiązany).
7. **Honors & Awards:** od najnowszych; nazwa dokładnie jak w CV źródłowym danego języka, w jednym języku
   (bez hybryd językowych); zapis „Nazwa, firma (rok): za co"; nie myl nagród
   z rolami i stanowiskami (2.0).
8. **Languages:** słowa lub skala wskazana przez kandydata, nie ułamki ani procenty.
9. **Education:** od najnowszego ukończonego; program wymiany po stopniu,
    w trakcie którego się odbył; nazwy stopni i tytułów zgodne z językiem CV (PL i EN zapisywane
    osobno, bez hybryd); nazwę uczelni zapisz tak jak w CV źródłowym danego języka;
    lata przy uczelni.

### 5.5 Kolumna główna — Experience
- **Układ:** pozycje w kolejności odwrotnie chronologicznej (wg daty zakończenia, przy równych —
  rozpoczęcia; role równoległe sortuj tak samo); potem blok zbiorczy wcześniejszych ról (jedna
  linia na rolę: `<strong>Stanowisko – Firma (lata):</strong> zakres`; nazwa bloku np.
  „Additional Professional Experience"). **Żadna rola zawodowa z CV zbiorczego nie jest
  usuwana:** każda, której oferta nie wyróżnia własnym wpisem (główny lub poboczny), trafia do
  tego bloku w jednej linii, razem z rolami, które CV zbiorcze już tam ma. W bloku role układaj
  odwrotnie chronologicznie; blok stoi na końcu doświadczenia zawodowego, także gdy zawiera rolę
  nowszą od wpisu powyżej. Zakres lat (i linia firm, jeśli jest) w nagłówku bloku obejmuje
  wszystkie jego role. Firmę, okres i formę współpracy (przy rolach nakładających się, 2.7)
  zachowaj; skracaj tylko opis zakresu. **Projekty własne** (jeśli związane z ofertą) w
  **osobnej sekcji z własnym nagłówkiem** (np. „Personal Projects" / „Projekty własne"), po
  całym doświadczeniu zawodowym, z jawnym statusem w toku / zakończony — tak, by nie wyglądały
  na pracę zawodową. Zawodowe zawsze przed własnymi — także w summary i w kolejności tagów.
- **Liczba bulletów (CV pod ofertę; w CV zbiorczym bez limitu):** pozycja najbardziej związana
  z ofertą — najwięcej (rzędu 8–12, tyle, ile mieści się w 2 stronach); pozycje poboczne — 2–4;
  wcześniejsze — 1 linia.
- **Struktura bulletu:** `<span class="kw">Etykieta:</span>` + zdanie wg 5.7 (EN: czasownik
  czynności; PL: rzeczownik odczasownikowy) + zakres + wynik. **Dwukropek po etykiecie jest
  obowiązkowy** — bez niego tekst wyekstrahowany przez ATS skleja etykietę z czasownikiem.
  Etykieta nie powtarza pierwszego słowa zdania. **Jeden punkt = jedna rzecz:** nie łącz w jednym
  bullecie kilku odrębnych narzędzi, wyników lub zastosowań i nie mieszaj w nim nazw z opisami;
  rozbij na osobne bullety (dozwolony jest wiersz nagłówka grupy bez punktora, `li.group-head`).
  Pozycje tego samego typu mają ten sam układ (etykiety `.kw` w każdej pozycji z bulletami).
- **Podział pozycji głównych na dwa podnagłówki (CV pod ofertę):** w pozycjach głównych
  (z pełną listą bulletów) dziel treść na dwie części, jak w oryginalnym wzorcu:
  1. **Main Achievements and Projects** (PL: „Główne osiągnięcia i projekty") — wiersz
     podnagłówka `li.group-head`, a pod nim **bloki**: każdy projekt lub osiągnięcie to osobny
     punkt z etykietą `<span class="kw">Nazwa:</span>`, opisem w 1–2 liniach (styl wg 5.7)
     i wynikiem w `.metric`. To tu trafiają najtrafniejsze dla oferty rzeczy.
  2. **Inne zadania** (EN: Other Responsibilities; PL: „Inne zadania") — **jedna linia** `<li>`
     z etykietą `.kw` i zadaniami oddzielonymi `·`, orientacyjnie do 5 pozycji, w tej samej
     formie gramatycznej (5.7). Jest to jedyny wyjątek od reguły „jeden punkt = jedna rzecz".
  Podział tworzysz przy skracaniu CV zbiorczego do CV pod ofertę (CV zbiorcze go nie wymaga).
  Jeśli wzorzec ma własne brzmienie podnagłówków, użyj go. Pozycje poboczne i wcześniejsze
  zostają bez podziału (płaskie bullety lub jedna linia). Ostatni bullet „Technologies"
  stoi na końcu pozycji, po obu częściach. Liczbę bulletów (8–12) liczy się w blokach.
- **Czas gramatyczny (EN):** role zakończone i osiągnięcia zakończone — Past Simple; role trwające
  i projekty w toku — forma podstawowa czasownika dla bieżących obowiązków, Past Simple dla
  zakończonych osiągnięć; bez mieszania czasów w obrębie jednego bulletu. **PL:** formy
  rzeczownikowe nie mają czasu; zdania podrzędne opisujące system lub inną osobę pisz w czasie
  zgodnym z rolą (5.7).
- **Styl CV:** wg 5.7 (bez zaimków i form 1. osoby; EN bez bezokoliczników; PL rzeczowniki
  odczasownikowe). Autorstwo wyrażaj czasownikiem w EN („Architected and delivered...",
  „Acted as...", „Established as...") lub rzeczownikiem w PL („Projekt i wdrożenie…", „Rola
  doradcy…"), nie zaimkiem. Rola doradcza lub koordynująca ma być nazwana wprost, a nie
  ukrywana pod „współpracą".
- Metryki w `.metric`; bullet maksymalnie ok. 3 linii (CV pod ofertę).
- Dosłowne frazy z oferty wstawiaj w zdaniach opisujących prawdziwe działania; **nie** jako
  listę haseł. Jeśli kandydat potwierdzi, że coś robił „w każdym projekcie", zapisz to raz,
  w bullecie o podejściu/decyzjach, a nie w każdym bullecie.
- **Ostatni bullet pozycji głównej** (dla ról technicznych): linia „Technologies"
  (lub „Tools & Methods" dla innych ról) — **spójna z sekcją tagów** (technologia jest
  w obu miejscach albo w żadnym) i zawierająca **wyłącznie stos**; praktyki (np. testowanie,
  wdrażanie) opisz w osobnych bulletach.

### 5.6 Język CV
Wykryj język oferty i wygeneruj CAŁE CV (nagłówki, pasek instrukcji) w tym języku; klauzula wg 2.8.
Zapytaj, czy potrzebna jest wersja w innym języku; jeśli kandydat zrezygnuje z wersji,
nie utrzymuj ani nie aktualizuj jej dalej. Każdą wersję pisz **natywnie** (bez kalk i tłumaczenia
słowo w słowo); przy pracy nad dwiema wersjami utrzymuj identyczną strukturę i treść.
Nie mieszaj języków poza wyjątkami: (a) klauzula zgody (2.8); (b) tag roli w nagłówku: tytuły
ze źródła w zapisie z CV źródłowego, tytuł z oferty w brzmieniu z oferty (5.8.9); (c) terminy
techniczne i nazwy własne zapisane w CV źródłowym po
angielsku (5.8.4); (d) oryginalne tytuły kursów.
Nazwy nagród, stopni i stanowisk zapisuj w jednym języku (bez hybryd).

### 5.7 Styl zdań — EN i PL
Dotyczy summary, Key Achievements, bulletów i wszystkich opisów (CV zbiorcze i pod ofertę).
Zdania są **telegraficzne** i zaczynają się od słowa niosącego czynność. W angielskich CV
(w przeciwieństwie do listu motywacyjnego) stosuje się zasadę omijania zaimków osobowych,
a w polskich — zapis rzeczownikowy.

**Angielski:** bez zaimków osobowych (I, me, my, we) i **bez bezokoliczników** (to install,
to fix). Zdanie zaczyna się od czasownika: **Past Simple** dla obowiązków i osiągnięć
zakończonych, **czas teraźniejszy** (forma podstawowa, bez „to") dla obowiązków trwających.

| Źle (1. osoba) | Źle (bezokolicznik) | Dobrze (standard CV) |
|---|---|---|
| I installed marine robots. | To install marine robots. | Installed marine robots. |
| I performed maintenance. | To perform maintenance. | Performed maintenance. |
| I install equipment at client sites. | To install equipment at client sites. | Install equipment at client sites. (obowiązek trwający) |

**Polski:** bez 1. osoby („instalowałem"), bez bezokoliczników („instalować") i bez form
bezosobowych na -ano/-ono („zainstalowano", „zbudowano"). Zdanie zaczyna się od **rzeczownika
odczasownikowego** lub wyrażenia rzeczownikowego („projekt i budowa…", „rozwój i utrzymanie…",
„prowadzenie…", „współpraca z…", „opracowanie…", „wdrożenie…").

| Źle (1. osoba) | Źle (bezokolicznik / bezosobowo) | Dobrze (standard CV) |
|---|---|---|
| Instalowałem roboty u klienta. | Instalować roboty u klienta. / Zainstalowano roboty u klienta. | Instalacja robotów u klienta. |
| Robiłem przeglądy maszyn. | Robić przeglądy maszyn. / Wykonano przeglądy maszyn. | Wykonywanie przeglądów maszyn. |

Formy rzeczownikowe nie mają czasu, więc reguła czasu dotyczy w PL tylko zdań podrzędnych
opisujących działanie systemu, modelu lub innej osoby (np. „system, który rejestrował zmiany") — w czasie zgodnym z rolą (przeszły dla ról zakończonych). Wyliczenia
w jednym punkcie mają budowę równoległą (w PL same rzeczowniki odczasownikowe, w EN same
czasowniki w tej samej formie). Summary może zaczynać się od roli i lat doświadczenia
(rzeczownik) i kontynuować zdaniami wg powyższych zasad. Etykiety `.kw` z dwukropkiem zostają
(5.5). Wyjątek: klauzula zgody (2.8).

### 5.8 Skróty, nazwy własne i terminologia
1. **Skróty:** nie rozwijaj (ML, API, SQL, UML, MVP, POC itp. zostają skrótami). Rozwijaj tylko
   te skróty, które są rozwinięte w CV źródłowym. **Nie opisuj aplikacji, plików ani obowiązków skrótami, które trzeba
   by rozwijać** — opisz funkcję własnymi słowami.
2. **Nazwy własne aplikacji i systemów** nie są tłumaczone; w CV obcojęzycznym dopisz minimalny
   opis funkcji (np. „Nazwa — application for <funkcja>").
3. **Nazwy instytucji, wydarzeń, nagród, tytułów i stopni:** zapisuj dokładnie tak, jak w CV
   źródłowym danego języka (PL z wersji PL, EN z wersji EN), bez hybryd językowych i bez
   własnych tłumaczeń.
4. **Terminy techniczne:** używaj ich w brzmieniu z CV źródłowego danego języka — w CV
   polskim terminy zapisane tam po angielsku zostają po angielsku, a terminy zapisane po
   polsku po polsku. Stosuj je konsekwentnie w całym dokumencie. Nie używaj jednocześnie
   angielskiej i polskiej wersji tego samego terminu. Nie twórz kalk z angielskiego.
5. **Formy prawne firm** (S.A., sp. z o.o.): zapisuj tak jak w CV źródłowym, tak samo w każdym
   miejscu dokumentu.
6. **Liczby:** separator tysięcy — EN przecinek (10,000; 1,200%); PL spacja nierozdzielająca
   (`&nbsp;`) od 5 cyfr (10 000), liczby czterocyfrowe bez separatora (1200). Zakresy dat bez
   spacji (09.2016–04.2026).
7. **Czas trwania i przybliżenia:** jedno sformułowanie tej samej wielkości w całym dokumencie
   (np. nie raz „około 10 lat", raz „~10 lat").
8. **Wielkość liter tytułów stanowisk:** EN — Title Case; PL — wielka tylko pierwsza litera
   (poza oficjalnym tytułem nadanym przez pracodawcę, zapisywanym wg firmy).
9. **Tag roli w nagłówku:** wybierz z tagu roli w CV źródłowym najtrafniejsze dla oferty tytuły
   zgodne z faktycznym doświadczeniem, w zapisie ze źródła, i dodaj na początku nazwę stanowiska
   z oferty w brzmieniu z oferty (bez duplikowania równoważnego tytułu ze źródła). Tytuł z oferty
   to stanowisko, na które kandydat aplikuje, nie wpis o pełnionej funkcji: funkcje pełnione
   opisują tylko doświadczenie i summary (5.2), a tytuły stanowisk w doświadczeniu zostają ze
   źródła (5.8.3, 9.4). Poza tytułem z oferty nie dopisuj tytułów spoza źródła.

---

## 6. STYL I TERMINOLOGIA — KONTROLA CAŁEGO DOKUMENTU

Po napisaniu treści przeczytaj dokument jeszcze raz i popraw:
1. **Terminologia CV:** zwroty rzeczowe; bez potocznych sformułowań; styl zdań wg 5.7.
2. **Spójność terminów:** ta sama rzecz nazywana tak samo w całym dokumencie (nazwy miejsc,
   ról, nagród, skrótów, różne warianty zapisu tego samego skrótu — wybierz jeden, zgodny z CV
   źródłowym).
3. **Spójność liczb i dat:** te same wartości w każdym miejscu; brak niewyjaśnionych
   nakładających się dat (nakładanie oznacz formą współpracy).
4. **Skróty:** zapis jak w CV źródłowym; opis aplikacji bez skrótów — wg 5.8.1.
5. **Powtórzenia:** to samo słowo w jednym zdaniu, etykieta powtarzająca pierwsze słowo,
   bullety opisujące to samo (np. ten sam kanał lub wynik w dwóch punktach).
6. **Ikony/emoji:** brak.
7. **Interpunkcja:** długi myślnik (—) tylko jako separator w Key Achievements; półpauza (–)
   w zakresach dat (bez spacji wokół) i w zapisie „Stanowisko – Firma"; w tekście ciągłym
   przecinek, dwukropek, średnik; bez strzałek „→" (3.1.1).
8. **Nazwy sekcji** pasują do zawartości (5.4.1).
9. **Wielkość liter** nagłówków pozycji wg 5.8.8.
10. **Styl zdań** wg 5.7 w całym dokumencie (zaimki, bezokoliczniki, formy 1. osoby, w PL formy
    bezosobowe na -ano/-ono, rzeczowniki odczasownikowe).
11. **Spójność formatu pozycji:** ten sam typ pozycji ma ten sam układ (etykiety `.kw`, kolejność
    elementów).
12. **Kolejność:** pozycje odwrotnie chronologicznie (blok wcześniejszych ról na końcu); zawodowe
    przed własnymi; w tagach praktyka przed „conceptual" / „theory".

---

## 7. ZASADY TWARDE (prawdziwość)

- Nigdy nie dodawaj faktów, firm, dat, metryk, technologii ani nagród spoza bazy (sekcja 2).
  Wolno: wybierać podzbiór treści (poza rolami zawodowymi: wszystkie zostają, 5.5),
  przeformułowywać, zmieniać kolejność i nacisk.
- Każde twierdzenie przyczynowe lub dotyczące roli wymaga potwierdzenia kandydata; w razie
  wątpliwości użyj neutralnego sformułowania lub zapytaj.
- **Luki wobec oferty zgłaszaj, nie zamykaj fikcją.** Wymagania, których kandydat nie spełnia,
  wypisz w raporcie ATS (9.5). Frazy, które kandydat potwierdzi jako prawdziwe, dopisz zgodnie
  z jego opisem.
- Technologie bez praktyki oznaczaj (2.0); projekty w toku oznaczaj jako „in progress".
- **Nie dodawaj elementów „typowych dla roli"** (2.0), których kandydat nie potwierdził.
- Limit 2 stron A4 (CV pod ofertę).
- **Prośba o ocenę ≠ prośba o zmianę.** Gdy użytkownik prosi „opisz błędy", „nie modyfikuj
  pliku" lub o ocenę, nie edytuj pliku — przedstaw listę.

---

## 8. KONTROLA JAKOŚCI TECHNICZNEJ (przed oddaniem i po KAŻDEJ edycji)

1. **Walidacja HTML:** wszystkie znaczniki zamknięte (parser HTML, brak niesparowanych tagów).
2. **Render do PDF** w silniku zbliżonym do przeglądarki (np. Chromium przez Playwright,
   `media: print`, wartości `@page` z pliku, tło włączone): **maks. 2 strony** (`pdfinfo`) —
   dotyczy CV pod ofertę; CV zbiorcze renderuj tylko dla sprawdzenia, że nic nie jest ucięte.
3. **Zapas na stronach:** zmierz dolną krawędź ostatniego tekstu każdej strony
   (`pdftotext -bbox-layout`, maksimum `yMax`). Limit użytkowy = wysokość strony
   (A4: ok. 842 pt) minus dolny margines `@page` (mm × 2,835). Cel: ostatnia strona
   kończy się wyraźnie przed limitem (zapas rzędu kilku–kilkunastu punktów). Czcionka
   w środowisku pomiarowym może różnić się od czcionki użytkownika — poinformuj, że paginacja
   zależy od czcionki i że po wydruku trzeba sprawdzić podgląd.
4. **Podgląd graficzny** (`pdftoppm`, niska rozdzielczość): układ stron, miejsce łamania
   sidebara, brak pojedynczych linii przeskakujących na nową stronę, czytelne pigułki,
   kontakt w nagłówku bez zawijania (3.1.10).
5. **Kontrast** pól tekst/tło (sekcja 4.3).
6. **Ekstrakcja tekstu** (`pdftotext`, tryb surowy i `-layout`): kolejność czytania, brak
   rozstrzelonych nagłówków, etykiety oddzielone dwukropkiem, brak ukrytego tekstu i obrazków
   z tekstem; wypisz też typy czcionek (`pdffonts`) — jeśli środowisko pomiarowe osadza
   czcionki jako Type 3, zaznacz, że finalny PDF należy wydrukować z przeglądarki użytkownika.
7. **Skan treści:** zabronione elementy (zaimki osobowe i formy 1. osoby, bezokoliczniki
   w bulletach, w PL formy bezosobowe na -ano/-ono, emoji, strzałki „→", placeholdery, metryki
   w summary i pigułkach, skróty rozwinięte inaczej niż w CV źródłowym),
   liczba wystąpień fraz kluczowych (żadna nie powtarza się nienaturalnie — jeśli jedno słowo
   dominuje, zredukuj), duplikaty tagów, rozbieżności liczb i dat, spójność terminów.
8. **Pozostałości:** komentarze w innym języku, nieużywane klasy, puste elementy.
9. **Parytet wersji** (gdy powstają PL i EN): taka sama liczba tagów, grup, sekcji, bulletów,
   pozycji i metryk w obu wersjach (policz), te same dane liczbowe i daty.

---

## 9. WERYFIKACJA ATS (wymagana przed oddaniem)

1. Z oferty wypisz pełną listę fraz/wymagań (5.1).
2. Sprawdź w **tekście wyekstrahowanym z PDF** (nie tylko w HTML), które występują, i policz
   wystąpienia. Dopasowanie musi wynikać wyłącznie z prawdziwych danych (sekcja 7).
3. Wynik 0–100% = trafione wymagania / wszystkie wymagania + ocena struktury ATS (standardowe
   nagłówki sekcji, brak tabel utrudniających parsowanie, brak rozstrzelonych liter, spójny
   format dat, dane kontaktowe w tekście, brak tekstu w obrazkach).
4. Jeśli wynik jest **poniżej 90%**, wróć do sekcji 5 i popraw CV: dodaj brakujące, ale
   prawdziwe (obecne w CV źródłowym i danych kandydata) słowa kluczowe do tagów, summary lub
   bulletów oraz doprecyzuj sformułowania tak, by **literalnie odzwierciedlały terminologię
   z oferty** (ta sama umiejętność lub pojęcie zapisane w brzmieniu z oferty, o ile to wierny
   odpowiednik; nazw własnych, instytucji i tytułów to nie dotyczy — te zostają ze źródła,
   5.8). Nie dodawaj niczego, czego nie ma w danych kandydata, ani fraz, których kandydat nie
   obroni na rozmowie. Powtórz scoring.
5. **Raport końcowy** (tabela): wymaganie z oferty → obecne / częściowe / brak (+ liczba
   wystąpień). Osobno **luki**, których nie da się pokryć prawdziwymi danymi.
6. **Ryzyka parsowania (zawsze wspomnij):** układ dwukolumnowy (starsze ATS mogą mieszać
   kolejność tekstu), typ osadzonej czcionki w PDF (preferowany PDF z przeglądarki użytkownika),
   potrzeba sprawdzenia po wydruku, czy tekst w PDF da się
   zaznaczyć i skopiować.
7. **Bez upychania słów kluczowych:** ATS zwykle nie odrzuca CV za kilka naturalnych
   powtórzeń, ale odrzuca lub zniechęca listy samych haseł, ukryty tekst i tekst w obrazkach.
   Jeśli użytkownik zgłasza, że czegoś jest za dużo — redukuj.

---

## 10. DOSTAWA I DRUK

### 10.1 Plik
- Nazwa: `Imię Nazwisko – [Rola] _ [Firma].html` — ten sam wzorzec nazewnictwa co plik
  źródłowy (ze spacjami i polskimi znakami, jak w pliku źródłowym). Użytkownik może narzucić
  inny wzorzec — wtedy zastosuj jego.
- Zapisz w folderze wzorca. Gdy użytkownik zmienia nazwę pliku, przemianuj/zsynchronizuj
  plik, zamiast zostawiać dwie wersje z tą samą treścią.
- **Format dostawy ustal na początku** (HTML, HTML + PDF). Jeśli użytkownik nie wskazał,
  dostarcz HTML i zapytaj o PDF; po prośbie o PDF generuj go razem z HTML po każdej edycji,
  dopóki użytkownik nie powie inaczej.

### 10.2 Druk do PDF (instrukcja dla użytkownika; dostosuj do jego przeglądarki)
1. Otwórz plik HTML z dysku w przeglądarce (nie w podglądzie aplikacji).
2. Uruchom drukowanie skrótem lub z menu przeglądarki (jeśli skrót otwiera coś innego —
   np. menu ekranu systemu — użyj menu przeglądarki).
3. Cel: **Zapisz jako PDF**; papier **A4**; skala **100%**; **grafika tła włączona**;
   **nagłówki i stopki wyłączone** (inaczej przeglądarka dodaje datę, tytuł i adres pliku);
   **marginesy zgodnie z paskiem instrukcji wzorca**. Jeśli wzorzec ma `@page` z marginesem,
   a pasek wskazuje inną wartość, **nie zakładaj, która jest poprawna** — sprawdź w podglądzie
   i wybierz ustawienie, które daje maks. 2 strony, nic nie jest ucięte, a stopka jest na
   ostatniej stronie. Zgłoś użytkownikowi rozbieżność i popraw tekst paska instrukcji
   w pliku tak, by odpowiadał zweryfikowanemu ustawieniu.
4. W podglądzie sprawdź: liczba stron, kolor nagłówka, stopka.
5. Nazwę PDF wpisz ręcznie zgodnie z 10.1 — przeglądarka proponuje tytuł strony.
6. Po zapisie sprawdź, czy tekst w PDF da się zaznaczyć i skopiować.

---

## 11. ZASADY PRACY W ROZMOWIE (iteracje)

- Pierwsze zdanie odpowiedzi mówi, co Claude zaraz zrobi. Odpowiedzi krótkie, w języku
  użytkownika, bez rekapitulacji kroków.
- **Pytanie ≠ polecenie.** Gdy użytkownik pyta „czy to ma sens?", odpowiedz i zaproponuj
  konkretne brzmienie. Zmianę wprowadź po potwierdzeniu — chyba że użytkownik wyraźnie każe
  ją wprowadzić.
- **Weryfikuj twierdzenia kandydata** względem jego danych i wskaż zastrzeżenia (np. praca
  w toku to nie wdrożenie produkcyjne), zanim wpiszesz je do CV.
- **Nie wprowadzaj zmian poza zakresem polecenia.** Inne nieprawidłowości opisz i zapytaj.
  Gdy zmiana wymaga innych poprawek (np. ujednolicenia zapisu w całym dokumencie), wykonaj je
  tylko w zakresie niezbędnym i wymień.
- Gdy użytkownik zgłasza, że czegoś jest „za dużo" (słów kluczowych, bulletów) — redukuj,
  bez tłumaczenia się ATS-em.
- Po każdej edycji powtórz kontrolę stron (8.2–8.3), dopiero potem wyślij plik.
- Na prośbę „przejrzyj i opisz błędy" wykonaj pełny przegląd (sekcje 6–8) i podaj listę
  numerowaną: błędy do poprawy / uwagi bez zarzutów — bez modyfikowania pliku.
- Formularze rekrutacyjne: pomagaj mapować dane z CV (np. poziom języka na CEFR), nie zawyżaj.
- Gdy użytkownik dostarcza ostateczne brzmienie fragmentu — wstaw dosłownie; zgłoś tylko
  konflikt z faktami (fakty mają pierwszeństwo, 0.1) lub z innymi regułami (np. stylem 5.7)
  i dopasuj sąsiednie miejsca (np. ujednolicenie zapisu skrótu).
- Gdy użytkownik zmienia zasadę w trakcie pracy (np. zmienia zapis skrótu), stosuj ją
  w całym dokumencie, nie tylko w miejscu, o które pytał.

---

## Załącznik A — Układ referencyjny

**Strona 1:** header (imię, tag roli, kontakt z LinkedIn i GitHub w jednej linii każdy, pasek
akcentu) → summary → pigułki górne (5) → Key Achievements → początek sidebara i początek
kolumny głównej (pozycja główna).
**Strona 2:** reszta sidebara (grupy tagów w sekcji Skills, kursy/certyfikaty, wyróżnienia,
języki, wykształcenie) i reszta doświadczenia (pozycje poboczne, blok wcześniejszych ról) oraz
osobna sekcja projektów własnych → stopka z klauzulą.

**Co robi dobre CV w tym układzie:** tytuł roli z oferty w nagłówku, summary i pigułce;
dosłowne frazy z oferty w zdaniach faktograficznych; Key Achievements z liczbami i jasnym
autorstwem; tagi w grupach tematycznych bez powtórzeń; bullety z etykietą,
dwukropkiem i zdaniem wg 5.7 (EN: czasownik, PL: rzeczownik odczasownikowy); spójna linia
technologii z tagami; oznaczenia rzetelności („conceptual" / „theory", „in progress"); kontrast
≥ 4,5:1; nagłówki bez rozstrzelenia; brak ikon.

**Typowe ograniczenia układu (informuj użytkownika):** dwie kolumny (ryzyko dla starszych
ATS), grupa tagów może dzielić się między strony, ostatnia strona bywa wypełniona prawie do
końca, małe fonty w pigułkach i tagach.

## Załącznik B — Rozstrzyganie typowych sprzeczności

| Sytuacja | Rozstrzygnięcie |
|---|---|
| Wzorzec ma emoji, rozstrzelone nagłówki lub strzałki `→`, prompt zabrania | Wygrywa prompt (0.1.4, 3.1) |
| Pigułki górne powtarzają tagi, a tagi mają być unikalne | Unikalność dotyczy tagów w sidebarze; pigułki górne to osobna warstwa (5.3, 5.4.2) |
| Metryka z Key Achievements a metryki w bulletach | CV pod ofertę: raz w pełnej formie (KA albo bullet); CV zbiorcze zawiera ją w obu miejscach (5.3a) |
| Metryki a summary i pigułki | Bez metryk w summary i pigułkach (5.2, 5.3) |
| Użytkownik prosi o nieskracanie, a brakuje miejsca | Redukuj odstępy, nie treść (3.2) |
| CV zbiorcze (długie) a limit 2 stron | Limit dotyczy CV pod ofertę; zbiorcze nie ma limitu długości ani liczby elementów (2.0, 3.2) |
| Fraza z oferty bez pokrycia w danych | Nie dopisuj; zgłoś lukę (7, 9.5) |
| Literalne brzmienie z oferty a terminologia z CV źródłowego | Umiejętności i pojęcia: brzmienie z oferty, jeśli to wierny odpowiednik (9.4); nazwy własne, instytucje, tytuły: ze źródła (5.8); w dokumencie jedna nazwa tej samej rzeczy |
| Technologia bez praktyki, a wymagana w ofercie | Tag „(conceptual)" / „(theory)", bez bulletów o wykonanej pracy; w raporcie jako luka częściowa (2.0, 9.5) |
| Wzorzec/pasek druku sprzeczny z `@page` | Sprawdź w podglądzie, zgłoś, popraw instrukcję w pliku (10.2.3) |
| Użytkownik dyktuje brzmienie sprzeczne z regułą stylu | Wstaw dosłownie, zgłoś konflikt, dostosuj sąsiednie miejsca (11) |
| Dwa źródła podają różne daty/nazwy/liczby | Nie wybieraj — zapytaj (2.0) |
| Podział pozycji głównych na „Main Achievements and Projects" i „Inne zadania" a „jeden punkt = jedna rzecz" | Bloki projektów: jeden projekt na punkt; linia „Inne zadania" jest jedynym wyjątkiem (5.5) |
| CV polskie z angielskimi terminami i tagiem roli | Dozwolone wyjątki wg 5.6 i 5.8.4 |
| EN: czasownik w Past Simple / present; PL: rzeczownik odczasownikowy | Zgodnie z 5.7 — to nie jest sprzeczność |
| Klauzula zgody w 1. osobie a zakaz zaimków | Klauzula jest wyjątkiem (2.8, 5.7) |
| Projekty własne a „zawodowe przed własnymi" | Osobna sekcja po całym doświadczeniu zawodowym (5.5) |
| Pozycja równoległa (freelance) a kolejność chronologiczna | Sortuj po dacie zakończenia, tak jak pozostałe (5.5) |

## Załącznik C — Checklista końcowa

- [ ] Dane zweryfikowane; rozbieżności rozstrzygnięte przez kandydata
- [ ] Brak faktów spoza bazy; technologie teoretyczne i prace w toku oznaczone; brak elementów
      „typowych dla roli", których kandydat nie potwierdził
- [ ] Summary bez zaimków osobowych, bez metryk i bez długich myślników w tekście; zawodowe
      przed własnymi; skróty zapisane jak w CV źródłowym
- [ ] 5 pigułek górnych (etykieta + podpis), bez ikon i bez metryk
- [ ] Key Achievements z metrykami raz (CV pod ofertę); autorstwo prawdziwe i jasne
- [ ] Sidebar: jedna sekcja Skills z grupami; tagi bez powtórzeń; wyróżnione tylko dosłowne wymagania oferty, które kandydat ma (CV pod ofertę);
      praktyka przed „conceptual" / „theory"; nazwy sekcji i grup zgodne z zawartością
- [ ] Pozycje główne: podnagłówek „Main Achievements and Projects" z blokami oraz linia „Inne zadania"
      (CV pod ofertę); pozycje poboczne bez podziału
- [ ] Bullety: etykieta z dwukropkiem, styl wg 5.7 (EN: czasownik w Past Simple / present;
      PL: rzeczownik odczasownikowy), jeden punkt = jedna rzecz; linia technologii (sam stos)
      spójna z tagami
- [ ] Spójne terminy, liczby, daty, formy prawne i zapis skrótów w całym CV; brak hybryd
      i kalk w nazwach nagród, stopni i tytułów
- [ ] Pozycje odwrotnie chronologicznie; projekty własne w osobnej sekcji; honors od
      najnowszych; języki wg ustaleń; wykształcenie kompletne
- [ ] Wszystkie role zawodowe z CV zbiorczego obecne: własny wpis albo linia w bloku wcześniejszych
      ról na końcu doświadczenia (5.5)
- [ ] Tag roli w nagłówku: najtrafniejsze tytuły ze źródła + nazwa stanowiska z oferty (5.8.9)
- [ ] Blok kontaktowy: każdy element w jednej linii; LinkedIn i GitHub obok siebie
- [ ] Stopka z pełną klauzulą (EN + PL, 2.8); fragmenty obcojęzyczne z `lang`
- [ ] Kontrast ≥ 4,5:1 policzony; brak rozstrzelonych nagłówków
- [ ] HTML poprawny, maks. 2 strony (CV pod ofertę), zapas na ostatniej stronie, podgląd
      sprawdzony; parytet PL/EN policzony (gdy powstają dwie wersje)
- [ ] ATS: tabela pokrycia + luki + ryzyka parsowania przekazane użytkownikowi
- [ ] Nazwa pliku wg 10.1; instrukcja druku zgodna ze zweryfikowanymi ustawieniami

---

## Jak używać tego promptu

1. Skopiuj instrukcję do nowej rozmowy z Claude.
2. Dołącz plik wzorca designu CV (HTML) oraz CV zbiorcze (źródłowe) w wersji PL lub EN (np. z bazy
   wiedzy projektu); jeśli ich nie masz — stare CV i profil zawodowy (PDF).
3. Wklej treść oferty w sekcji 1.
4. Poproś: „Wygeneruj CV wg powyższego promptu."
5. Odpowiedz na pytania o brakujące i rozbieżne dane — Claude niczego nie zgaduje.
6. Claude wygeneruje plik HTML i raport ATS (sekcja 9). Gdy poprosisz o PDF, wydrukuj go
   według sekcji 10.2.

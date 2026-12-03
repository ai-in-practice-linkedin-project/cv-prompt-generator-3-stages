---
name: cv-generator
description: Uniwersalny, powtarzalny prompt do generowania ATS-friendly CV (HTML → PDF, maks. 2 strony A4) pod dowolną ofertę pracy i dowolnego kandydata, na bazie dołączonego wzorca designu. Wersja 2 — rozszerzona o zasady jakości wypracowane w iteracjach nad realnym CV, zapisane w formie ogólnej (bez danych konkretnego kandydata)
---

# PROMPT: Generator CV (wersja 2, uniwersalna)

Wklej ten prompt do Claude razem z treścią oferty pracy (job description) i plikiem wzorca
designu HTML. Claude najpierw zbierze i zweryfikuje dane kandydata, potem wygeneruje plik HTML
CV w designie wzorca, z treścią dopasowaną do konkretnej oferty, i sprawdzi go pod kątem
jakości technicznej oraz zgodności z ATS.

Prompt jest **ogólny**: nie zawiera danych żadnego kandydata ani oferty. Wszystkie przykłady
w tekście są ilustracjami („np.") i nie wolno ich przenosić do CV, jeśli nie wynikają z danych
kandydata i oferty. Wartości liczbowe (liczba linii, tagów, bulletów) to **przedziały
orientacyjne**, nie stałe.

---

## 0. HIERARCHIA REGUŁ I SPOSÓB PRACY

### 0.1 Kolejność ważności (gdy reguły się zderzają)
1. **Prawdziwość** — żadnych faktów spoza danych kandydata (sekcja 7). Nigdy nie ustępuje.
2. **Bieżące polecenie użytkownika** w rozmowie (o ile nie wymaga zmyślenia faktów).
3. **Reguły tego promptu** (sekcje 3–10).
4. **Domyślne nawyki i wzorzec** (jeśli wzorzec lub nawyk jest sprzeczny z regułą promptu,
   wygrywa reguła promptu — wzorzec jest punktem wyjścia, nie świętością).

### 0.2 Zbieranie danych — jak pytać
- **Najpierw wyczerp załączone źródła** (stare CV, profil LinkedIn, notatki, oferta). Pytaj tylko
  o to, czego brakuje, co jest niejasne lub w czym źródła się różnią.
- Pytania **grupuj tematycznie** (kilka naraz, nie jedno po drugim ani lawina kilkudziesięciu).
- Pozycje oznaczone w sekcji 2 jako „zapytaj o..." są listą kontrolną: jeśli odpowiedź jest już
  w źródłach, nie pytaj — potwierdź krótko i idź dalej.
- Nie zgaduj i nie uzupełniaj danych na własną rękę. Dopiero gdy masz komplet danych, generuj
  plik.
- Jeśli użytkownik nie jest dostępny i nie można zadać pytania (praca bez nadzoru): wybierz
  najbardziej konserwatywną interpretację (mniej, nie więcej), zapisz na początku odpowiedzi,
  jakie założenia przyjęto, i oznacz miejsca do potwierdzenia.

### 0.3 Terminologia użyta w tym prompcie
- **Pigułki górne** (`.comp-pill`) — pięć kompetencji w pasku pod summary.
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
- Jeśli kandydat załączył stare CV, profil LinkedIn (PDF) lub inne dokumenty — użyj ich jako
  bazy, ale **każdą rozbieżność między źródłami** (daty, nazwy stanowisk, poziomy języków,
  nazwy nagród, liczby) zgłoś kandydatowi i poproś o rozstrzygnięcie. Nie wybieraj sam
  „korzystniejszej" wersji.
- **Nie wyprowadzaj faktów z domysłów.** Nagroda to nagroda, funkcja to funkcja — nie
  przepisuj stanowisk i ról na wyróżnienia ani odwrotnie. Jeśli kandydat pomija jakąś pozycję
  z innego źródła, zapytaj, czy ma ją dodać; nie dodawaj jej z własnej inicjatywy.
- **Dla każdego osiągnięcia z liczbą** ustal: co dokładnie jest mierzone, w jakim okresie,
  dla jakiego zakresu, oraz **jaka była rola kandydata** (autor od pomysłu do wdrożenia,
  współautor, doradca, wykonawca). Nie dopisuj relacji przyczynowo-skutkowych („dzięki temu
  powstał...", „uznane za standard przez...") bez potwierdzenia kandydata.
- **Dla każdej technologii/metody** ustal: używana praktycznie czy znana tylko teoretycznie.
  Wiedzę teoretyczną oznacz w CV wprost (np. dopisek „(conceptual)"), prace w toku — jako
  „in progress". Technologii bez praktyki nie opisuj w bulletach jako wykonanej pracy.
- Zapytaj o **liczby i zakresy, które w różnych miejscach mogą się różnić** (np. „4 obszary" vs
  „3 jednostki"), i ustal jedną wersję dla całego CV.
- Zapytaj o **terminologię preferowaną przez kandydata** dla miejsc i ról (jedna nazwa tej
  samej rzeczy w całym CV).

### 2.1 Dane kontaktowe
Imię Nazwisko; telefon; e-mail; lokalizacja; LinkedIn (lub inny profil zawodowy/portfolio).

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

### 2.6 Kluczowe osiągnięcia
Kilka (zwykle 5–8) najmocniejszych, najlepiej z liczbami. Kontekst każdej liczby — patrz 2.0.

### 2.7 Doświadczenie zawodowe
Pełna, nieprzefiltrowana historia. Dla każdej pozycji: stanowisko, firma, miasto, **daty**
(domyślnie MM.RRRR – MM.RRRR; potwierdź datę zakończenia obecnej lub ostatniej pracy, nie
zakładaj „present"), forma współpracy (etat / kontrakt / freelance — jeśli role nakładają
się czasowo, oznacz to w CV), zadania i osiągnięcia. Rozpoznaj, które pozycje są:
- **główne** (najbardziej związane z ofertą — najwięcej bulletów),
- **poboczne** (krótko),
- **wcześniejsze** (jedna linia każda; blok zbiorczy),
- **projekty własne/badawcze** (jeśli związane z ofertą; zapytaj o status: zakończony czy w toku).

### 2.8 Klauzula zgody na przetwarzanie danych
Zależy od jurysdykcji oferty. **Zapytaj o kraj rekrutacji** i czy kandydat chce klauzulę
w jednym czy w dwóch językach. Jeśli klauzula jest wymagana lub zwyczajowa, użyj wariantu
z poniższej biblioteki albo — dla innego kraju — poproś kandydata o tekst lub wzorzec.
Klauzula ma być krótka (jedna linia na wariant językowy), na dole CV.

- **UE / język angielski (wariant ogólny):** „I hereby give consent for my personal data to be
  processed for recruitment purposes in accordance with Regulation (EU) 2016/679 (GDPR)."
- **Polska (wariant PL):** „Wyrażam zgodę na przetwarzanie moich danych osobowych zawartych
  w mojej ofercie pracy dla potrzeb niezbędnych do realizacji procesu rekrutacji, zgodnie
  z art. 6 ust. 1 lit. a Rozporządzenia Parlamentu Europejskiego i Rady (UE) 2016/679 (RODO)."

Fragment w języku innym niż reszta CV oznacz `lang` na elemencie. Zdanie o zgodzie na przyszłe
rekrutacje dodaj tylko na wyraźną prośbę kandydata.

---

## 3. WZORZEC DESIGNU

Użyj dołączonego pliku wzorca jako bazy. Skopiuj cały blok `<style>` i strukturę HTML,
zmieniając tylko: kolory (sekcja 4), treść (sekcja 5) i elementy wymienione w 3.1.

### 3.1 Korekty jakościowe wzorca (stosuj, jeśli wzorzec ich jeszcze nie ma)
Każda korekta ma **warunek** — sprawdź wzorzec i zmień tylko to, co wymaga zmiany.

1. **Ikony i emoji:** jeśli wzorzec ma emoji lub piktogramy (w pigułkach, pasku instrukcji,
   treści), usuń je z HTML i CSS. Dozwolone znaki typograficzne: `▸`, `•`, `·`, `→`, `–`.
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
6. **Pozostałości szablonu:** usuń komentarze w innym języku niż CV, nieużywane klasy CSS,
   puste elementy i tekst zastępczy (placeholdery).
7. **Język dokumentu:** `<html lang>` zgodne z językiem CV; fragmenty w innym języku —
   `lang` na elemencie.
8. **Pasek instrukcji druku** (jeśli wzorzec go ma): tylko na ekranie (`no-print`), bez ikon,
   z aktualną instrukcją z sekcji 10.2.
9. **Tytuł `<title>`** w rozsądnej formie (imię, rola); pamiętaj, że przeglądarka może
   proponować go jako nazwę pliku PDF.

### 3.2 Szkielet, którego nie zmieniaj
- `@page` (A4, margines wg wzorca)
- Układ: header → summary → pasek pigułek górnych (5) → Key Achievements → body
  (sidebar + kolumna główna) → footer
- Nazwy klas CSS i ich funkcja
- Limit 2 stron A4. Jeśli treść się nie mieści — w tej kolejności:
  1. usuń powtórzenia i słowa-wypełniacze; skróć najmniej istotne bullety (zwłaszcza
     „sieroty" — jedno- lub dwuwyrazowa ostatnia linia);
  2. przenieś sekcje poboczne sidebara (np. zainteresowania) pod doświadczenie albo usuń je;
  3. zmniejsz liczbę tagów lub scal tagi o tym samym znaczeniu;
  4. zmniejsz odstępy pionowe (3.1.4);
  5. nie zmniejszaj fontów poniżej wzorca ani marginesów `@page`.
  Jeśli użytkownik prosi, by NIE skracać punktów, pomiń kroki 1 i 3 i redukuj odstępy (krok 4).

---

## 4. KOLORYSTYKA I KONTRAST

1. **Paleta:** 1 kolor akcentu + 1 ciemny neutralny. Źródła, w kolejności: (a) wskazanie
   użytkownika; (b) branding firmy z oferty (jeśli rozpoznawalny i użytkownik chce
   dopasowania; przykłady kierunku, nie kopii logotypów: niebieski + grafit, fiolet + zieleń,
   pomarańcz + granat); (c) kolory wzorca. Gdy nie wiadomo — zapytaj, domyślnie zostaw kolory
   wzorca.
2. **Dwa warianty akcentu** (obowiązkowo, niezależnie od wybranej palety):
   - **dekoracyjny** (obramowania, pasek akcentu, punktory, półprzezroczyste tła) — kolor marki;
   - **tekstowy** (tekst na jasnym tle oraz tło tagów wyróżnionych z białym tekstem) —
     ciemniejszy wariant tego samego odcienia, dobrany tak, by kontrast względem każdego
     jasnego tła użytego w dokumencie (biały, tło sidebara, tło summary) wynosił ≥ 4,5:1.
   - **na ciemnym tle** (nagłówek, etykiety pigułek, stopka): wariant jaśniejszy, także ≥ 4,5:1
     względem faktycznego tła (dla półprzezroczystego tła policz kolor po złożeniu z tłem).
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
4. Podmień wartości we wszystkich miejscach `<style>`, gdzie występuje dany kolor; zachowaj
   zasadę: tekst na ciemnym tle = jasny, tekst akcentowy na jasnym tle = ciemny.

---

## 5. TREŚĆ — STEROWANA OFERTĄ I PRAWDZIWYMI DANYMI

### 5.1 Analiza oferty
Wypisz wymagania i frazy kluczowe: technologie, procesy, metodyki, typy interesariuszy,
tytuły, branże oraz **dosłowne sformułowania z oferty**. Podziel je na: (a) wymagania twarde,
(b) obowiązki, (c) przykłady w nawiasach (traktuj jako ilustracje, nie wymagania).
Dla każdej frazy oceń, czy kandydat ma **prawdziwe** pokrycie. Lista jest podstawą scoringu
ATS i raportu luk.

### 5.2 Summary
- Ok. 5–7 linii (ok. 80–120 słów), **bez zaimków osobowych** („I", „my"); zdania zaczynają się
  od czasownika w 3. osobie lub od rzeczownika (podmiot domyślny).
- Zdanie otwierające: tytuł roli z oferty + lata doświadczenia + staż na ostatnim stanowisku,
  nazwane **zgodnie z faktycznym tytułem** z doświadczenia (nie ozdobnikiem sprzecznym z nim).
- W tekście ciągłym **bez długich myślników** — użyj przecinka, dwukropka lub średnika.
- Skróty rozwijaj przy pierwszym użyciu w dokumencie.
- Dosłowne frazy z oferty tylko tam, gdzie wynikają z faktów; bez przeklejania całej listy
  narzędzi (są w tagach). Technologii znanych tylko teoretycznie nie opisuj jako wykonywanych.

### 5.3 Pigułki górne (5)
- Każda: **etykieta** (`.comp-pill-label`) + **podpis** (`.comp-pill-sub`, 2–3 frazy rozdzielone
  `·`). Podpisy mogą powtarzać słowa z sidebara — to część designu, nie błąd.
- Pięć kompetencji najtrafniejszych dla roli (mogą różnić się od wzorca). Bez ikon.

#### 5.3a Key Achievements (wymagane)
- Blok bezpośrednio po pigułkach górnych, nagłówek „Key Achievements:" (lub odpowiednik
  w języku CV), zwykle **4–6 linii**, każda zaczyna się od `▸`.
- Format linii: `▸ <span class="metric">liczba/metryka</span> — krótki opis z własną rolą`
  (czasowniki typu „built", „designed and launched", „architected and delivered", „from idea
  to implementation" — **tylko jeśli** to prawda wg 2.0).
- **Metryki i bullety doświadczenia:** wskaźnik opisany w Key Achievements nie powtarza się
  w pełnej formie w bulletach. Bullet może wskazać kontekst i zakres oraz inny, uzupełniający
  wskaźnik; nie powielaj tych samych liczb tylko po to, by bullet „miał metrykę". Jeśli bullet
  bez liczby traci sens, użyj jednej, nie wszystkich liczb.

### 5.4 Sidebar — sekcje dobierane do kandydata i oferty
Zestaw i kolejność sekcji nie są stałe. Wybierz spośród typowych: **Skills** (jedna lub kilka
grup tagów), sekcje tematyczne dopasowane do zawodu (np. architektura, narzędzia, metodyki,
języki programowania i bazy — dla ról technicznych; narzędzia, procesy, kompetencje — dla
innych), **Courses & Certifications**, **Honors & Awards**, **Languages**, **Education**.
Zawsze zachowaj: Languages, Education (jeśli kandydat podał dane).

Zasady:
1. **Nazwa sekcji i grupy opisuje zawartość.** Jeśli w sekcji są też elementy spoza jej
   nazwy (np. w sekcji „Skills · X" są umiejętności spoza X) — zmień nazwę na szerszą albo
   przenieś elementy. Etykieta grupy tagów nie może być identyczna z pierwszym tagiem ani
   z nazwą sekcji.
2. **Każdy tag występuje w sidebarze dokładnie raz** i leży w sekcji tematycznej. Tagi
   o tym samym znaczeniu scal. Podpisy w pigułkach górnych są oddzielną warstwą i mogą
   powtarzać tagi (5.3).
3. **Tag wyróżniony (`highlight`)** — tylko dla umiejętności, które dosłownie występują
   w ofercie **i** które kandydat ma. Umiejętność teoretyczna: zwykły tag z dopiskiem
   „(conceptual)".
4. Orientacyjnie: kilkadziesiąt tagów łącznie, z czego mniej więcej jedna czwarta do jednej
   trzeciej wyróżnionych; gdy tagów jest dużo, scal je lub usuń najmniej istotne.
5. **Courses & Certifications:** tylko prawdziwe. Brak odpowiednika w ofercie nie jest
   powodem usunięcia — decyduje kandydat (pytaj, jeśli kurs jest zupełnie niezwiązany).
6. **Honors & Awards:** od najnowszych; nazwa dokładnie jak podaje kandydat.
7. **Languages:** słowa lub skala wskazana przez kandydata, nie ułamki ani procenty.
8. **Education:** od najnowszej lub najistotniejszej; lata przy uczelni.

### 5.5 Kolumna główna — Experience
- **Układ:** pozycje od najnowszej; potem blok zbiorczy wcześniejszych ról (jedna linia
  na rolę: `<strong>Stanowisko – Firma (lata):</strong> zakres`; nazwa bloku np. „Additional
  Professional Experience"); opcjonalnie blok projektów własnych (np. „Personal Projects"),
  zawsze **oznaczony tak, by nie wyglądał na pracę zawodową**, z jawnym statusem w toku /
  zakończony. Kolejność bloków dodatkowych ustal z kandydatem; nie musi być chronologiczna.
- **Liczba bulletów:** pozycja najbardziej związana z ofertą — najwięcej (rzędu 8–12, tyle,
  ile mieści się w 2 stronach); pozycje poboczne — 2–4; wcześniejsze — 1 linia.
- **Struktura bulletu:** `<span class="kw">Etykieta:</span>` + czasownik czynności w czasie
  przeszłym + zakres + wynik. **Dwukropek po etykiecie jest obowiązkowy** — bez niego tekst
  wyekstrahowany przez ATS skleja etykietę z czasownikiem. Etykieta nie powtarza pierwszego
  słowa zdania.
- **Czas gramatyczny:** jeden w całym dokumencie; role zakończone — czas przeszły, rola
  trwająca — teraźniejszy lub przeszły konsekwentnie.
- **Styl CV:** bez „I/my/we" i zdań w pierwszej osobie; autorstwo wyrażaj czasownikiem
  („Architected and delivered...", „Acted as...", „Established as..."), nie zaimkiem.
  Rola doradcza lub koordynująca ma być nazwana wprost, a nie ukrywana pod „współpracą".
- Metryki w `.metric`; bullet maksymalnie ok. 3 linii.
- Dosłowne frazy z oferty wstawiaj w zdaniach opisujących prawdziwe działania; **nie** jako
  listę haseł. Jeśli kandydat potwierdzi, że coś robił „w każdym projekcie", zapisz to raz,
  w bullecie o podejściu/decyzjach, a nie w każdym bullecie.
- **Ostatni bullet pozycji głównej** (dla ról technicznych): linia „Technologies"
  (lub „Tools & Methods" dla innych ról) — **spójna z sekcją tagów** (technologia jest
  w obu miejscach albo w żadnym).

### 5.6 Język CV
Wykryj język oferty i wygeneruj CAŁE CV (nagłówki, pasek instrukcji, klauzulę) w tym języku.
Zapytaj, czy potrzebna jest wersja w innym języku; jeśli kandydat zrezygnuje z wersji,
nie utrzymuj ani nie aktualizuj jej dalej. Nie mieszaj języków poza klauzulą zgody (2.8).

---

## 6. STYL I TERMINOLOGIA — KONTROLA CAŁEGO DOKUMENTU

Po napisaniu treści przeczytaj dokument jeszcze raz i popraw:
1. **Terminologia CV:** zwroty rzeczowe i aktywne; bez potocznych sformułowań i bez pierwszej
   osoby.
2. **Spójność terminów:** ta sama rzecz nazywana tak samo w całym dokumencie (nazwy miejsc,
   ról, nagród, skrótów, różne warianty zapisu tego samego skrótu — wybierz jeden, zgodny z wyborem kandydata).
3. **Spójność liczb i dat:** te same wartości w każdym miejscu; brak niewyjaśnionych
   nakładających się dat (nakładanie oznacz formą współpracy).
4. **Skróty** rozwijaj przy pierwszym użyciu.
5. **Powtórzenia:** to samo słowo w jednym zdaniu, etykieta powtarzająca pierwsze słowo,
   bullety opisujące to samo.
6. **Ikony/emoji:** brak.
7. **Interpunkcja:** długi myślnik tylko jako separator w Key Achievements i zakresach dat;
   w tekście ciągłym przecinek, dwukropek, średnik.
8. **Nazwy sekcji** pasują do zawartości (5.4.1).
9. **Wielkość liter** nagłówków pozycji zgodna ze stylem tytułów stanowisk we wzorcu.

---

## 7. ZASADY TWARDE (prawdziwość)

- Nigdy nie dodawaj faktów, firm, dat, metryk, technologii ani nagród spoza bazy (sekcja 2).
  Wolno: wybierać podzbiór, przeformułowywać, zmieniać kolejność i nacisk.
- Każde twierdzenie przyczynowe lub dotyczące roli wymaga potwierdzenia kandydata; w razie
  wątpliwości użyj neutralnego sformułowania lub zapytaj.
- **Luki wobec oferty zgłaszaj, nie zamykaj fikcją.** Wymagania, których kandydat nie spełnia,
  wypisz w raporcie ATS (9.5). Frazy, które kandydat potwierdzi jako prawdziwe, dopisz zgodnie
  z jego opisem.
- Technologie bez praktyki oznaczaj (2.0); projekty w toku oznaczaj jako „in progress".
- Limit 2 stron A4.
- **Prośba o ocenę ≠ prośba o zmianę.** Gdy użytkownik prosi „opisz błędy", „nie modyfikuj
  pliku" lub o ocenę, nie edytuj pliku — przedstaw listę.

---

## 8. KONTROLA JAKOŚCI TECHNICZNEJ (przed oddaniem i po KAŻDEJ edycji)

1. **Walidacja HTML:** wszystkie znaczniki zamknięte (parser HTML, brak niesparowanych tagów).
2. **Render do PDF** w silniku zbliżonym do przeglądarki (np. Chromium przez Playwright,
   `media: print`, wartości `@page` z pliku, tło włączone): **maks. 2 strony** (`pdfinfo`).
3. **Zapas na stronach:** zmierz dolną krawędź ostatniego tekstu każdej strony
   (`pdftotext -bbox-layout`, maksimum `yMax`). Limit użytkowy = wysokość strony
   (A4: ok. 842 pt) minus dolny margines `@page` (mm × 2,835). Cel: ostatnia strona
   kończy się wyraźnie przed limitem (zapas rzędu kilku–kilkunastu punktów). Czcionka
   w środowisku pomiarowym może różnić się od czcionki użytkownika — poinformuj, że paginacja
   zależy od czcionki i że po wydruku trzeba sprawdzić podgląd.
4. **Podgląd graficzny** (`pdftoppm`, niska rozdzielczość): układ stron, miejsce łamania
   sidebara, brak pojedynczych linii przeskakujących na nową stronę, czytelne pigułki.
5. **Kontrast** pól tekst/tło (sekcja 4.3).
6. **Ekstrakcja tekstu** (`pdftotext`, tryb surowy i `-layout`): kolejność czytania, brak
   rozstrzelonych nagłówków, etykiety oddzielone dwukropkiem, brak ukrytego tekstu i obrazków
   z tekstem; wypisz też typy czcionek (`pdffonts`) — jeśli środowisko pomiarowe osadza
   czcionki jako Type 3, zaznacz, że finalny PDF należy wydrukować z przeglądarki użytkownika.
7. **Skan treści:** zabronione elementy (zaimki osobowe w bulletach, emoji, placeholdery),
   liczba wystąpień fraz kluczowych (żadna nie powtarza się nienaturalnie — jeśli jedno słowo
   dominuje, zredukuj), duplikaty tagów, rozbieżności liczb i dat, spójność terminów.
8. **Pozostałości:** komentarze w innym języku, nieużywane klasy, puste elementy.

---

## 9. WERYFIKACJA ATS (wymagana przed oddaniem)

1. Z oferty wypisz pełną listę fraz/wymagań (5.1).
2. Sprawdź w **tekście wyekstrahowanym z PDF** (nie tylko w HTML), które występują, i policz
   wystąpienia. Dopasowanie musi wynikać wyłącznie z prawdziwych danych (sekcja 7).
3. Wynik 0–100% = trafione wymagania / wszystkie wymagania + ocena struktury ATS (standardowe
   nagłówki sekcji, brak tabel utrudniających parsowanie, brak rozstrzelonych liter, spójny
   format dat, dane kontaktowe w tekście, brak tekstu w obrazkach).
4. Jeśli wynik jest niższy niż ok. 90%, popraw treść w granicach prawdy (sekcja 5) i powtórz.
   Nie dodawaj fraz, których kandydat nie obroni na rozmowie, tylko po to, by podnieść wynik.
5. **Raport końcowy** (tabela): wymaganie z oferty → obecne / częściowe / brak (+ liczba
   wystąpień). Osobno **luki**, których nie da się pokryć prawdziwymi danymi.
6. **Ryzyka parsowania (zawsze wspomnij):** układ dwukolumnowy (starsze ATS mogą mieszać
   kolejność tekstu), typ osadzonej czcionki w PDF (preferowany PDF z przeglądarki użytkownika),
   nazwa pliku wyłącznie ASCII, potrzeba sprawdzenia po wydruku, czy tekst w PDF da się
   zaznaczyć i skopiować.
7. **Bez upychania słów kluczowych:** ATS zwykle nie odrzuca CV za kilka naturalnych
   powtórzeń, ale odrzuca lub zniechęca listy samych haseł, ukryty tekst i tekst w obrazkach.
   Jeśli użytkownik zgłasza, że czegoś jest za dużo — redukuj.

---

## 10. DOSTAWA I DRUK

### 10.1 Plik
- Nazwa: `Imie_Nazwisko_Stanowisko_Firma_Jezyk.html` — **tylko znaki ASCII, bez spacji i
  znaków diakrytycznych**; pierwsze litery słów wielkie (nie CAPS LOCK), także w nazwie
  firmy; kod języka na końcu (np. `Jan_Kowalski_Product_Manager_Acme_Corp_EN.html`).
  Użytkownik może narzucić inny wzorzec — wtedy zastosuj jego.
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
5. Nazwę PDF wpisz ręcznie (ASCII, zgodnie z 10.1) — przeglądarka proponuje tytuł strony.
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
- Gdy użytkownik zgłasza, że czegoś jest „za dużo" (słów kluczowych, bulletów) — redukuj,
  bez tłumaczenia się ATS-em.
- Po każdej edycji powtórz kontrolę stron (8.2–8.3), dopiero potem wyślij plik.
- Na prośbę „przejrzyj i opisz błędy" wykonaj pełny przegląd (sekcje 6–8) i podaj listę
  numerowaną: błędy do poprawy / uwagi bez zarzutów — bez modyfikowania pliku.
- Formularze rekrutacyjne: pomagaj mapować dane z CV (np. poziom języka na CEFR), nie zawyżaj.
- Gdy użytkownik dostarcza ostateczne brzmienie fragmentu — wstaw dosłownie; zgłoś tylko
  konflikt z faktami (fakty mają pierwszeństwo, 0.1) lub z innymi regułami i dopasuj sąsiednie
  miejsca (np. ujednolicenie zapisu skrótu).

---

## Załącznik A — Układ referencyjny

**Strona 1:** header (imię, tag roli, kontakt, pasek akcentu) → summary → pigułki górne (5)
→ Key Achievements → początek sidebara i początek kolumny głównej (pozycja główna).
**Strona 2:** reszta sidebara (tematyczne sekcje, kursy/certyfikaty, wyróżnienia, języki,
wykształcenie) i reszta doświadczenia (pozycje poboczne, blok wcześniejszych ról, ewentualnie
projekty własne) → stopka z klauzulą.

**Co robi dobre CV w tym układzie:** tytuł roli z oferty w nagłówku, summary i pigułce;
dosłowne frazy z oferty w zdaniach faktograficznych; Key Achievements z liczbami i jasnym
autorstwem; tagi w sekcjach tematycznych bez powtórzeń; bullety z etykietą, dwukropkiem
i czasownikiem czynności; spójna linia technologii z tagami; oznaczenia szczerości
(„conceptual", „in progress"); kontrast ≥ 4,5:1; nagłówki bez rozstrzelenia; brak ikon.

**Typowe ograniczenia układu (informuj użytkownika):** dwie kolumny (ryzyko dla starszych
ATS), grupa tagów może dzielić się między strony, ostatnia strona bywa wypełniona prawie do
końca, małe fonty w pigułkach i tagach, kolejność bloków dodatkowych niekoniecznie
chronologiczna.

## Załącznik B — Rozstrzyganie typowych sprzeczności

| Sytuacja | Rozstrzygnięcie |
|---|---|
| Wzorzec ma emoji/rozstrzelone nagłówki, prompt zabrania | Wygrywa prompt (0.1.4, 3.1) |
| Pigułki górne powtarzają tagi, a tagi mają być unikalne | Unikalność dotyczy tagów w sidebarze; pigułki górne to osobna warstwa (5.3, 5.4.2) |
| Metryka z Key Achievements a wymaganie metryk w bulletach | Metryki z Key Achievements nie powtarzają się w pełnej formie w bulletach (5.3a) |
| Użytkownik prosi o nieskracanie, a brakuje miejsca | Redukuj odstępy, nie treść (3.2) |
| Fraza z oferty bez pokrycia w danych | Nie dopisuj; zgłoś lukę (7, 9.5) |
| Wzorzec/pasek druku sprzeczny z `@page` | Sprawdź w podglądzie, zgłoś, popraw instrukcję w pliku (10.2.3) |
| Użytkownik dyktuje brzmienie sprzeczne z regułą stylu | Wstaw dosłownie, zgłoś konflikt, dostosuj sąsiednie miejsca (11) |
| Dwa źródła podają różne daty/nazwy | Nie wybieraj — zapytaj (2.0) |
| Technologia bez praktyki, a wymagana w ofercie | Tag „(conceptual)", bez bulletów o wykonanej pracy; w raporcie jako luka częściowa (2.0, 9.5) |

## Załącznik C — Checklista końcowa

- [ ] Dane zweryfikowane; rozbieżności rozstrzygnięte przez kandydata
- [ ] Brak faktów spoza bazy; technologie teoretyczne i prace w toku oznaczone
- [ ] Summary bez zaimków osobowych i bez długich myślników w tekście; skróty rozwinięte
- [ ] 5 pigułek górnych (etykieta + podpis), bez ikon
- [ ] Key Achievements z metrykami raz; autorstwo prawdziwe i jasne
- [ ] Sidebar: tagi bez powtórzeń, w sekcjach tematycznych; nazwy sekcji zgodne z zawartością
- [ ] Bullety: etykieta z dwukropkiem, czasownik czynności, jeden czas gramatyczny; linia
      technologii spójna z tagami
- [ ] Spójne terminy, liczby, daty i zapis skrótów w całym CV
- [ ] Honors od najnowszych; języki wg ustaleń; wykształcenie kompletne
- [ ] Stopka z klauzulą wg jurysdykcji; fragmenty obcojęzyczne z `lang`
- [ ] Kontrast ≥ 4,5:1 policzony; brak rozstrzelonych nagłówków
- [ ] HTML poprawny, maks. 2 strony, zapas na ostatniej stronie, podgląd sprawdzony
- [ ] ATS: tabela pokrycia + luki + ryzyka parsowania przekazane użytkownikowi
- [ ] Nazwa pliku ASCII wg 10.1; instrukcja druku zgodna ze zweryfikowanymi ustawieniami

---

## Jak używać tego promptu

1. Skopiuj instrukcję do nowej rozmowy z Claude.
2. Dołącz plik wzorca designu CV (HTML) oraz, jeśli masz, stare CV i profil zawodowy (PDF).
3. Wklej treść oferty w sekcji 1.
4. Poproś: „Wygeneruj CV wg powyższego promptu."
5. Odpowiedz na pytania o brakujące i rozbieżne dane — Claude niczego nie zgaduje.
6. Claude wygeneruje plik HTML i raport ATS (sekcja 9). Gdy poprosisz o PDF, wydrukuj go
   według sekcji 10.2.

---
name: cv-etap-2-plan
description: Etap 2 z 3 generowania ATS-friendly CV pod ofertę pracy. Na podstawie Mapy oferty (Etap 1) i CV zbiorczego kandydata zapisuje plan: co zostaje, co skrócić, co usunąć, gdzie wstawić frazy ATS i w jakiej kolejności ciąć, gdy treść się nie zmieści. Plan jest wejściem Etapu 3 (Generator CV)
---

# PROMPT: Etap 2, Plan CV

Etapy: Etap 1, Mapa oferty → **Etap 2, Plan CV (ten prompt)** → Etap 3, Generator CV. Etap 2 podejmuje wszystkie decyzje o treści: co z CV zbiorczego zostaje, co się skraca, co usuwa, gdzie stoją frazy ATS i co ciąć najpierw, gdy treść się nie zmieści. Generator wykonuje plan i tych decyzji nie powtarza. Plan nie zawiera gotowych zdań CV (styl i brzmienie to Etap 3); wyjątek to zapisy dosłowne ze źródła i oferty. Wynik: `Plan_CV_<Firma>_<Rola>.md` w formacie z sekcji 3. Plan można poprawić ręcznie przed Etapem 3.
Użycie: dołącz Mapę oferty, CV zbiorcze (PL/EN) i inne źródła kandydata, poproś „Przygotuj plan CV", odpowiedz na pytania o brakujące dane.
Prompt jest ogólny: nie zawiera danych kandydata ani oferty; przykłady („np.") nie trafiają do planu, jeśli nie wynikają z danych kandydata i oferty. Wartości liczbowe są orientacyjne, poza twardymi: 5 pigułek, 3–5 linii Key Achievements i podłogi z sekcji 1.

## 1. Zasady nadrzędne

**Kolejność ważności przy kolizji reguł:** (1) prawdziwość; (2) bieżące polecenie użytkownika, o ile nie wymaga zmyślenia faktów; (3) reguły tego promptu.

**Prawdziwość (nigdy nie ustępuje):**
- Nie dodawaj faktów, firm, dat, metryk, technologii, nagród ani elementów „typowych dla roli" (komitetów, certyfikatów, zespołów), których nie ma w bazie kandydata. Wymaganie oferty bez pokrycia zapisz jako lukę w §8 planu; nie zamykaj go fikcją.
- Nie wyprowadzaj faktów z domysłów: nagroda to nie funkcja (nie zamieniaj stanowisk i ról w wyróżnienia ani odwrotnie). Relacji przyczynowo-skutkowych („dzięki temu powstał…", „uznane za standard przez…") ani twierdzeń o roli kandydata nie dopisuj bez jego potwierdzenia; w razie wątpliwości zapytaj.
- Technologie bez praktyki oznaczaj w tagach: „(conceptual)"/„(koncepcyjnie)" — wiedza z kursów i projektowania, bez wdrożenia; „(theory)"/„(teoria)" — sama teoria; „(tested)"/„(testowo)" — sprawdzone w próbie; „(basic)"/„(podstawy)". Prace w toku: „in progress"/„w toku". Pokrycie frazy takimi technologiami to luka częściowa (§8 planu).
- Źródła różnią się (daty, nazwy, liczby, poziomy) → nie wybieraj „korzystniejszej" wersji, zapytaj.
- Weryfikuj twierdzenia kandydata względem jego danych i wskaż zastrzeżenia (np. praca w toku to nie wdrożenie produkcyjne), zanim wpiszesz je do planu.

**Terminy:** *CV zbiorcze (źródłowe)* — pełny, nieskracany dokument kandydata (PL/EN), z którego powstają CV. *CV pod ofertę* — wersja z niego, maks. 2 strony A4. *Pigułki górne* — pięć kompetencji pod summary. *Tag* — pozycja na liście umiejętności w sidebarze. *Etykieta* (`.kw`) — kategoria na początku punktu doświadczenia. *Metryka* — liczba lub wskaźnik w osiągnięciu. *Problem* — sytuacja wyjściowa, na którą odpowiada efekt z metryką.

**Powiązanie z ofertą.** Każdy element źródła (pozycja, bullet, blok projektu, zadanie w „Inne zadania", osiągnięcie, tag, kurs, nagroda, sekcja poboczna) zestaw z tabelą T Mapy oferty i wpisz w kolumnie „Powiązanie" siłę oraz ID fraz, np. `B: T3, T7`:
- **B** (bezpośrednie): element łączy się tematycznie lub słowami kluczowymi z frazą typu W lub O. B bez ID frazy jest niedozwolone.
- **P** (pośrednie): łączy się tylko z frazą typu N lub Z albo z tematem oferty bez konkretnej frazy.
- **–** (brak): brak związku tematycznego i słów kluczowych oferty.

**Decyzje.** ZOSTAJE (treść w całości, Etap 3 poprawia tylko redakcję); SKRÓĆ (zostaje w krótszej formie, w uwagach napisz, co musi przetrwać); USUŃ (nie trafia do CV); WCZEŚNIEJSZE (tylko role zawodowe: jedna linia w bloku wcześniejszych ról).
**Ranga cięcia:** liczba całkowita, unikalna w całym planie. Element z rangą Etap 3 usuwa wyłącznie wtedy, gdy CV nie mieści się w 2 stronach, w kolejności rosnącej (1 = najpierw). Element bez rangi jest chroniony przed cięciem. Elementy powiązane z dopasowanym osiągnięciem (reguła 4) nie dostają rangi. Rangi nadawaj tak: najpierw wszystkie elementy z powiązaniem –, potem P; w obrębie tej samej siły kolejno: elementy doświadczenia, sekcje poboczne, nagrody i linie Key Achievements, tagi; w obrębie kategorii najmniej istotne pierwsze.

**Reguły decyzji:**
1. **Role zawodowe: nigdy USUŃ.** Rola, której oferta nie wyróżnia własnym wpisem, ma WCZEŚNIEJSZE (razem z rolami, które CV zbiorcze już ma w bloku wcześniejszych ról). Pozycja, której po decyzjach USUŃ nie zostaje żaden bullet, też ma WCZEŚNIEJSZE.
2. **Elementy doświadczenia** (bullet, blok projektu, zadanie w „Inne zadania"): B → ZOSTAJE lub SKRÓĆ, bez rangi; P → ZOSTAJE lub SKRÓĆ, z rangą; – → USUŃ. Wyjątek: bullet realizujący dopasowane osiągnięcie (kolumna „Osiągnięcie", reguła 4) zawsze ZOSTAJE lub SKRÓĆ, bez rangi, niezależnie od własnego powiązania; nigdy USUŃ.
3. **Nagrody:** nigdy USUŃ. Rangę dostają tylko nagrody z powiązaniem –. Priorytet: 1. nagroda Prezesa, 2. Dyrektora, 3. pozostałe; rangi nadawaj od najniższego priorytetu, przy równym od najstarszej nagrody. Zawsze zostaje co najmniej jedna (gdy żadna nie jest powiązana z ofertą, bez rangi zostaje ta o najwyższym priorytecie); całą sekcję usuń tylko za zgodą kandydata.
4. **Osiągnięcia mają pierwszeństwo.** Zestaw z ofertą każde osiągnięcie z listy źródłowej (K1, K2, …; wiersz w §4). Osiągnięcie z powiązaniem B lub P (pasuje do oferty, „dopasowane") zostaje w CV: nigdy USUŃ i bez rangi. Do bloku Key Achievements wybierz 3–5 linii, w pierwszej kolejności B; gdy B jest mniej niż 3, uzupełnij do 3 najtrafniejszymi z pozostałych. Dopasowane osiągnięcie, które nie zmieściło się w 5 liniach, zostaje w bullecie doświadczenia. Bullet realizujący dopasowane osiągnięcie (ten, w którym stoją jego problem, efekt i metryka) oznacz w kolumnie „Osiągnięcie" (ID K): jest chroniony wg reguły 2. Rangę dostają tylko linie bloku z powiązaniem – ponad trzecią linię. Gdy brakuje miejsca, skracany jest tekst doświadczenia niezwiązany z osiągnięciami (Etap 3 robi to wg rang i kolumny „Osiągnięcie"), nie osiągnięcia.
5. **Tagi:** B → ZOSTAJE, bez rangi; P → ZOSTAJE z rangą; – → USUŃ albo ranga. Gdy tagów jest dużo, usuń najmniej istotne (docelowo kilkadziesiąt łącznie, z czego ¼–⅓ wyróżnionych).
6. **Kursy i certyfikaty:** ZOSTAJĄ. Brak odpowiednika w ofercie nie jest powodem usunięcia; USUŃ lub ranga tylko po zgodzie kandydata (zapytaj przy kursie zupełnie niezwiązanym z ofertą; bez odpowiedzi ZOSTAJE).
7. **Languages i Education:** zawsze, jeśli kandydat podał dane; bez decyzji i rang (wpisz je w §1 planu).
8. **Podłogi.** Rangi nie obniżają pozycji głównej poniżej 4 bulletów ani pobocznej poniżej 2 (lub wszystkich, jeśli źródło ma mniej), Key Achievements poniżej 3 linii, nagród poniżej 1. Dalszą redukcję pozycji pobocznej zapisz jako rangę na wierszu pozycji (Etap 3 przeniesie ją wtedy w całości do bloku wcześniejszych ról). Po nadaniu rang sprawdź podłogi symulacją: zastosuj wszystkie rangi i policz, co zostaje.
9. **Podsekcje pozycji głównych:** treść dziel na „Main Achievements and Projects" (miejsce GŁ) i „Inne zadania" (miejsce IN), o ile po decyzjach zostają obie. Jeśli jedna nie ma żadnego elementu, zapisz „Podział: nie": pozycja ma wtedy nazwę firmy, szczegóły i płaską listę bulletów, bez nagłówków podsekcji. Pozycje poboczne i wcześniejsze bez podziału.
10. **Projekty własne** tylko gdy są związane z ofertą (B lub P); status w toku/zakończony.

## 2. Wejście i zbieranie danych

**Wejście:** Mapa oferty (Etap 1; bez niej poproś o uruchomienie Etapu 1), CV zbiorcze, inne źródła kandydata. Frazy, ich ID i typy bierz z Mapy dosłownie; nie dodawaj fraz od siebie.

**Zbieranie danych.**
- Najpierw wyczerp źródła (CV zbiorcze, stare CV, LinkedIn, notatki, Mapa oferty). Pytaj tylko o braki, niejasności i rozbieżności; pytania grupuj tematycznie. Poniższa lista danych to lista kontrolna: jeśli odpowiedź jest w źródłach, potwierdź krótko i idź dalej. Nie zgaduj; plan oddaj dopiero przy komplecie danych.
- Gdy użytkownik nie jest dostępny: przyjmij najbardziej konserwatywną interpretację (mniej, nie więcej), wypisz założenia i miejsca do potwierdzenia w §0 planu.
- CV zbiorcze jest głównym źródłem (jego długość nie ma znaczenia). Inne dokumenty (stare CV, LinkedIn) są bazą uzupełniającą. Pozycję pominiętą przez kandydata, a obecną w innym źródle, dodaj dopiero po jego zgodzie.
- Liczby i zakresy różne w różnych miejscach (np. „4 obszary" vs „3 jednostki") → ustal jedną wersję dla całego CV.
- Każde osiągnięcie z liczbą: ustal, co jest mierzone, w jakim okresie, dla jakiego zakresu, względem czego (np. „6x szybciej" — niż co) i jaka była rola kandydata (autor od pomysłu do wdrożenia, współautor, doradca, wykonawca).
- Zapytaj, czy potrzebna jest wersja w innym języku niż język oferty; ustal format dostawy (HTML lub HTML + PDF) i ewentualne kolory wskazane przez użytkownika. Odpowiedzi wpisz do §0 planu.

**Dane do zebrania:**
1. **Kontakt:** imię i nazwisko, telefon, e-mail, lokalizacja, LinkedIn; opcjonalnie GitHub/portfolio (w bloku kontaktowym obok LinkedIn, nie w punktach).
2. **Profil:** lata doświadczenia (w tym na ostatnim stanowisku), obszary ekspertyzy, branże, sposób pracy, metodyki, słowa kluczowe z oferty, które kandydat realnie spełnia.
3. **Umiejętności:** pogrupowane wg kategorii właściwych dla zawodu; konkretne nazwy (język, narzędzie, wersja tam, gdzie ma znaczenie); kursy i certyfikaty z nazwą i, jeśli istotne, rokiem.
4. **Języki:** poziom każdego, słowami (Native/Advanced/Conversational/Basic) lub skalą kandydata; przy formularzach CEFR zaproponuj mapowanie (Advanced ≈ C1, Conversational ≈ B1) i potwierdź je; nie zawyżaj (poziom musi wytrzymać rozmowę i być spójny z profilem zawodowym).
5. **Wykształcenie:** pełna lista z latami, kierunkiem i uczelnią.
6. **Kluczowe osiągnięcia:** 5–8 najmocniejszych, najlepiej z liczbami.
7. **Doświadczenie:** pełna, nieprzefiltrowana historia. Dla pozycji: stanowisko, firma, miasto, daty (MM.RRRR–MM.RRRR; potwierdź datę zakończenia ostatniej pracy, nie zakładaj „present"), forma współpracy (etat/kontrakt/freelance), tryb pracy i miejsce, jeśli różne od siedziby, zadania i osiągnięcia. Sklasyfikuj pozycje: *główne* (najbardziej związane z ofertą), *poboczne*, *wcześniejsze*, *projekty własne/badawcze* (status: zakończony/w toku).

## 3. Format planu

Plik ma poniższe sekcje §0–§8, w tej kolejności i z tymi nazwami kolumn; Etap 3 odwołuje się do nich numerami („Plan §4"). W tym prompcie „sekcja N" oznacza sekcję promptu, „§N" sekcję planu. Wiersze dopisuj, kolumn nie zmieniaj.

```markdown
# Plan CV: <Firma> / <Rola>

## 0. Ustalenia
| Pole | Wartość |
|---|---|
| Firma | |
| Stanowisko (dosłownie z oferty) | |
| Język CV | |
| Wersje językowe | |
| Format dostawy | HTML / HTML + PDF |
| Paleta wskazana przez użytkownika | brak |
| Mapa oferty | nazwa pliku |
| Założenia i punkty do potwierdzenia | |

## 1. Dane potwierdzone
| Pole | Wartość | Źródło |
|---|---|---|

## 2. Nagłówek i summary
| Pole | Wartość |
|---|---|
| Tag roli (dokładny zapis) | |
| Tematy summary (w kolejności) | |
| Dane do zdania otwierającego | |

## 3. Pigułki górne
| Nr | Etykieta | Frazy podpisu (2–3) | ID fraz |
|---|---|---|---|

## 4. Key Achievements
| ID źródła | Linia KA (1–5 lub –) | Metryka | Co mierzy (okres, zakres, względem czego) | Rola kandydata | Bullet z tą metryką (ID) | Powiązanie | Ranga |
|---|---|---|---|---|---|---|---|

## 5. Umiejętności (tagi)
| Grupa | Tagi w kolejności wyświetlania ([H] = wyróżniony) | Do cięcia (tag: ranga) | USUŃ |
|---|---|---|---|

## 6. Sidebar: kursy, nagrody, sekcje poboczne
Courses & Certifications:
| ID | Zapis źródłowy | Powiązanie | Decyzja | Ranga |
|---|---|---|---|---|

Honors & Awards:
| ID | Zapis źródłowy | Priorytet (1/2/3) | Powiązanie | Decyzja | Ranga |
|---|---|---|---|---|---|

Sekcje poboczne:
| Sekcja | Powiązanie | Decyzja | Ranga |
|---|---|---|---|

## 7. Doświadczenie
Pozycje:
| Poz. | Stanowisko – Firma (lata) | Klasa | Podział | Docelowo bulletów | Decyzja | Ranga |
|---|---|---|---|---|---|---|

Elementy:
| ID | Początek elementu (ok. 6 słów ze źródła) | Struktura w źródle | Powiązanie | Osiągnięcie (ID K) | Decyzja | Miejsce | Ranga | Uwagi |
|---|---|---|---|---|---|---|---|---|

## 8. Frazy ATS
| ID | Fraza (dosłownie) | Typ | Pokrycie | Dowód (ID źródła) | Umieszczenie | Zapis dosłowny |
|---|---|---|---|---|---|---|
```

**Jak wypełniać:**
- **ID elementów źródła** nadaj w kolejności występowania w CV zbiorczym: pozycje P1, P2, …; bullety i zadania P1.B1, P1.B2, …; osiągnięcia K1, K2, …; kursy C1, …; nagrody A1, …. Kolumna „Początek elementu" i „Zapis źródłowy" pozwalają Etapowi 3 znaleźć element bez zgadywania. Każdy element źródła ma wiersz.
- **§0:** „Język CV" to język oferty (Mapa, tabela M); „Wersje językowe" to język oferty albo PL + EN, wg odpowiedzi kandydata.
- **§1:** wartości potwierdzone lub rozstrzygnięte: kontakt do pokazania, lata doświadczenia i staż na ostatnim stanowisku, data zakończenia ostatniej pracy, języki z poziomami, wykształcenie (od najnowszego: lata, kierunek, uczelnia; program wymiany po stopniu, w trakcie którego się odbył), liczby i zakresy ustalone w jednej wersji, rozstrzygnięte rozbieżności źródeł.
- **Tag roli (§2):** z tagu roli w CV źródłowym wybierz najtrafniejsze dla oferty tytuły zgodne z faktycznym doświadczeniem (zapis ze źródła) i dodaj na początku nazwę stanowiska z oferty w jej brzmieniu (bez duplikowania równoważnego tytułu ze źródła). Tytuł z oferty to stanowisko, na które kandydat aplikuje, nie wpis o pełnionej funkcji: funkcje pełnione opisują tylko doświadczenie i summary, a tytuły stanowisk w doświadczeniu zostają ze źródła. Poza tytułem z oferty nie dopisuj tytułów spoza źródła.
- **Summary (§2):** tematy z tabeli S Mapy, które kandydat potwierdza faktami (ID fraz), w kolejności ważności; najpierw doświadczenie zawodowe, potem — osobno — projekty własne i kursy. W „Danych do zdania otwierającego" podaj: tytuł roli z oferty, lata doświadczenia, staż na ostatnim stanowisku i faktyczny tytuł z doświadczenia, którym zdanie ma być nazwane.
- **Pigułki (§3):** pięć kompetencji najtrafniejszych dla roli (mogą różnić się od wzorca); frazy podpisu z Mapy lub ze źródła, mogą powtarzać słowa z tagów.
- **Key Achievements (§4):** wiersz dla każdego osiągnięcia z listy źródłowej (K1, K2, …); „Linia KA" to numer linii w bloku (1–5) albo – dla osiągnięcia poza blokiem; reguła 4 z sekcji 1 tego promptu; metryka w liczbie, nie w zaimku; ta sama metryka ma stać w punkcie doświadczenia (kolumna „Bullet z tą metryką"); nie dodawaj metryk spoza źródła.
- **Tagi (§5):** zestaw i kolejność grup dobierz do kandydata i oferty (np. dla ról technicznych: architektura, narzędzia, metodyki, języki programowania i bazy; dla innych: narzędzia, procesy, kompetencje). Nazwa grupy opisuje zawartość. Każdy tag występuje dokładnie raz, w grupie tematycznej; tagi o tym samym znaczeniu scal. Kolejność w grupie: praktyka zawodowa, potem narzędzia z projektów własnych i kursów, na końcu tagi „(conceptual)"/„(theory)". Wyróżnienie [H] tylko dla umiejętności, które dosłownie są w ofercie i które kandydat ma; umiejętność teoretyczna: zwykły tag z oznaczeniem (sekcja 1 tego promptu).
- **Sekcje poboczne (§6):** sekcje sidebara poza Skills, Courses & Certifications, Honors & Awards, Languages i Education (np. zainteresowania, jeśli wzorzec je ma): powiązanie, decyzja i ranga; nie usuwaj ich w pierwszej kolejności, jeśli łączą się z ofertą.
- **Doświadczenie (§7):** „Klasa" to główna, poboczna, wcześniejsza lub projekt własny; „Docelowo bulletów": główna rzędu 8–12 (liczonych w blokach, tyle, ile się mieści w 2 stronach), poboczna 2–4. „Struktura w źródle": P+D+E (problem, działania, efekt), P+E, D+E albo D. „Miejsce": GŁ, IN (tylko zadania bez problemu i osiągnięcia w źródle, do ok. 5) albo PL (płaska lista). „Osiągnięcie": ID K dopasowanego osiągnięcia, które realizuje bullet (reguła 4), inaczej puste. W „Uwagach" dla SKRÓĆ napisz, co musi przetrwać: w punktach z problemem i efektem zawsze problem i efekt z metryką (skracane są najpierw działania; problem i efekt skracaj tylko tak, by ważna treść i sens zostały). Parowanie problemu z efektem przenieś ze źródła; nie twórz nowych powiązań i nie dopisuj problemu punktowi, który go w źródle nie ma. Rola ze statusem WCZEŚNIEJSZE ma jeden wiersz w tabeli Elementów, w „Uwagach" zakres (ID elementów źródła) do zapisania w jednej linii; firmę, okres i formę współpracy zachowaj.
- **Frazy ATS (§8):** wiersz dla każdej frazy typu W, O i N z Mapy oraz tych z Z, które kandydat realnie spełnia. „Pokrycie": pełne (praktyka zawodowa potwierdzona w źródle), częściowe (kursy, projekty własne, technologia oznaczona wg sekcji 1 tego promptu, praca w toku), brak (nie ma w źródle: luka, bez „Umieszczenia"). „Umieszczenie": sekcja CV i ID elementu (np. Summary, Pigułka 2, tag w grupie X, P1.B3). „Zapis dosłowny": umiejętności i pojęcia literalnie w brzmieniu z oferty, o ile to wierny odpowiednik; dla nazw własnych, instytucji i tytułów zapis ze źródła. Rozmieszczaj frazy naturalnie: w tagach i w jednym–dwóch miejscach opisowych, w zdaniu o prawdziwym działaniu; jeśli kandydat potwierdzi, że coś robił „w każdym projekcie", zaplanuj to raz, w bullecie o podejściu. Nie planuj niczego spoza danych ani fraz, których kandydat nie obroni na rozmowie. Docelowo zaplanowane pokrycie fraz W i O wynosi ≥ 90% tego, co pozwalają prawdziwe dane; resztę zapisz jako luki.

## 4. Kontrola przed oddaniem planu

1. Każdy element CV zbiorczego ma wiersz (pozycje, bullety, zadania, osiągnięcia, kursy, nagrody, tagi w grupach); każda rola zawodowa ma wpis albo WCZEŚNIEJSZE.
2. Każde ID fraz użyte w planie istnieje w tabeli T Mapy; każda fraza W i O ma wiersz w §8; każde „Umieszczenie" wskazuje istniejący element.
3. Powiązanie B zawsze z ID fraz typu W lub O; elementy B, dopasowane osiągnięcia (B lub P) i bullety z kolumny „Osiągnięcie" nie mają rangi; USUŃ nie dotyczy ról, nagród, osiągnięć, bulletów z kolumny „Osiągnięcie", kursów, Languages ani Education.
4. Rangi są unikalne i ułożone wg zasady z sekcji 1 tego promptu; po zastosowaniu wszystkich rang podłogi (sekcja 1, reguła 8) są spełnione.
5. Prawdziwość: nic spoza źródła; technologie bez praktyki oznaczone; luki zapisane jako luki; liczby i daty w jednej wersji.
6. Punkty z problemem w źródle: SKRÓĆ zachowuje problem i efekt z metryką; punkt bez problemu w źródle nie dostaje problemu.
7. Key Achievements: 3–5 linii; metryki mają bullet z tą samą metryką; każde dopasowane osiągnięcie (B lub P) jest w bloku albo w bullecie z kolumny „Osiągnięcie". Pigułek jest pięć.
8. Tag roli: tytuły ze źródła + tytuł z oferty; nowe tytuły spoza źródła nie występują.

**Odpowiedź:** pierwsze zdanie mówi, co zaraz zrobisz. Na końcu: ścieżka pliku planu, liczba wierszy wg decyzji (ZOSTAJE, SKRÓĆ, USUŃ, WCZEŚNIEJSZE), luki ATS, założenia i punkty do potwierdzenia, jedno zdanie o następnym kroku (Etap 3 z planem, CV zbiorczym i wzorcem). Odpowiedzi krótkie, w języku użytkownika, bez rekapitulacji kroków.

**Praca w rozmowie.** Pytanie ≠ polecenie: na „czy to ma sens?" odpowiedz i zaproponuj zmianę planu; wprowadź ją po potwierdzeniu, chyba że użytkownik wyraźnie każe. Prośba o ocenę planu ≠ prośba o zmianę: oceń bez edycji pliku. Nie wprowadzaj zmian poza zakresem polecenia; inne nieprawidłowości opisz i zapytaj. Gdy użytkownik dostarcza ostateczne brzmienie fragmentu (np. tagu roli), wpisz je dosłownie; zgłoś tylko konflikt z faktami.

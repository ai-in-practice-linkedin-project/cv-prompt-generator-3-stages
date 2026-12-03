---
name: cv-etap-3-generator
description: Etap 3 z 3 generowania ATS-friendly CV (HTML → PDF, maks. 2 strony A4) pod ofertę pracy. Wykonuje Plan CV (Etap 2) na bazie wzorca designu i CV zbiorczego kandydata; nie podejmuje własnych decyzji o tym, co usunąć lub skrócić. Zasady zapisane w formie ogólnej (bez danych konkretnego kandydata)
---

# PROMPT: Etap 3, Generator CV

Etapy: Etap 1, Mapa oferty → Etap 2, Plan CV → **Etap 3, Generator CV (ten prompt)**. Generator buduje plik HTML CV w designie wzorca, wykonując Plan CV: nie ocenia na nowo, co jest związane z ofertą, i nie decyduje, co usunąć lub skrócić. Sprawdza jakość techniczną oraz zgodność z ATS.
Użycie: dołącz Plan CV (Etap 2), CV zbiorcze i wzorzec designu (HTML), poproś „Wygeneruj CV wg planu"; PDF drukuj wg sekcji 5.
Prompt jest ogólny: nie zawiera danych kandydata ani oferty; przykłady („np.") nie trafiają do CV, jeśli nie wynikają z danych kandydata i planu. Wartości liczbowe (linie, tagi, bullety) to przedziały orientacyjne, poza twardymi limitami: 2 strony, summary maks. 5 linii, 5 pigułek, 3–5 linii Key Achievements, ATS ≥ 90%.

## 1. Zasady nadrzędne

**Wejście.** Plan CV jest jedynym źródłem decyzji o treści. Poza nim potrzebujesz CV zbiorczego (brzmienie, fakty, nazwy, pogrubienia) i wzorca designu (HTML). Brak któregokolwiek → poproś o brakujący plik; nie decyduj sam, co zostaje, skraca się lub znika. Mapa oferty nie jest potrzebna: firma, język i frazy ATS stoją w Planie (§0, §8).

**Kolejność ważności przy kolizji reguł:** (1) prawdziwość; (2) bieżące polecenie użytkownika, o ile nie wymaga zmyślenia faktów; (3) Plan CV w sprawach treści (co zostaje, skraca się, znika, gdzie stoją frazy); (4) reguły tego promptu w sprawach formy, stylu i układu; (5) wzorzec i domyślne nawyki (wzorzec jest punktem wyjścia; reguła promptu wygrywa ze wzorcem).

**Wykonanie planu.**
- Każdy wiersz planu ma realizację: ZOSTAJE (treść w całości, tylko redakcja wg 3.5), SKRÓĆ (wg „Uwag" w Planie §7 (tabela Elementy) i zasady „Problem, efekt, działania", 3.4), USUŃ (elementu nie ma w CV), WCZEŚNIEJSZE (jedna linia w bloku wcześniejszych ról, 3.4).
- Nie dodawaj elementu spoza planu i nie usuwaj elementu bez decyzji USUŃ, chyba że tnie go reguła limitu 2 stron (rangi, sekcja 2). Element CV zbiorczego bez wiersza w planie pomiń i zgłoś w raporcie jako lukę planu.
- Plan sprzeczny z prawdą lub regułą formy (np. punkt niemożliwy do zapisania bez zmyślenia): nie wykonuj tego punktu, wykonaj resztę, zgłoś w raporcie i zapytaj.
- Każde odstępstwo od planu i każde cięcie wg rang zapisz w raporcie (sekcja 4, pkt 15).

**Prawdziwość (nigdy nie ustępuje):**
- Nie dodawaj faktów, firm, dat, metryk, technologii, nagród ani elementów „typowych dla roli" (komitetów, certyfikatów, zespołów), których nie ma w bazie kandydata. Wymaganie oferty bez pokrycia zgłoś jako lukę w raporcie (sekcja 4, pkt 15); nie zamykaj go fikcją.
- Wolno: wykonywać decyzje planu (usuwać, skracać), przeformułowywać, zmieniać kolejność i nacisk w jego granicach.
- Nie wyprowadzaj faktów z domysłów: nagroda to nie funkcja (nie zamieniaj stanowisk i ról w wyróżnienia ani odwrotnie). Relacji przyczynowo-skutkowych („dzięki temu powstał…", „uznane za standard przez…") ani twierdzeń o roli kandydata nie dopisuj bez jego potwierdzenia; w razie wątpliwości użyj neutralnego sformułowania lub zapytaj.
- Technologie bez praktyki oznaczaj w tagach: „(conceptual)"/„(koncepcyjnie)" — wiedza z kursów i projektowania, bez wdrożenia; „(theory)"/„(teoria)" — sama teoria; „(tested)"/„(testowo)" — sprawdzone w próbie; „(basic)"/„(podstawy)". Prace w toku: „in progress"/„w toku". Nie opisuj takich technologii w summary ani bulletach jako wykonanej pracy; jeśli oferta ich wymaga, w raporcie to luka częściowa.
- Źródła różnią się w sprawie, której plan nie rozstrzygnął (daty, nazwy, liczby, poziomy) → nie wybieraj „korzystniejszej" wersji, zapytaj.

**Terminy:** *CV zbiorcze (źródłowe)* — pełny, nieskracany dokument kandydata (PL/EN), z którego powstają CV. *CV pod ofertę* — wersja z niego, maks. 2 strony A4; wszystkie limity ilościowe tego promptu (strony, linie, bullety, tagi) dotyczą tylko jej. *Plan CV* — wynik Etapu 2; *ranga cięcia* — liczba w planie, wg której usuwa się element przy braku miejsca. *Pigułki górne* (`.comp-pill`) — pięć kompetencji pod summary. *Grupa tagów* (`.skill-group` + `.skill-group-label`), *tag* (`.skill-tag`), *etykieta* (`.kw`) — kategoria na początku punktu, *metryka* (`.metric`) — liczba lub wskaźnik wyróżniony (pogrubiony) wyłącznie tam, gdzie wyróżnia go źródło (3.6), *problem* (`.prob`) — fraza w kursywie po etykiecie, opisująca sytuację wyjściową; *efekt* (`.eff`) — wynik z metryką, też w kursywie, odpowiadający na problem (3.4). Gdy użytkownik mówi „pigułki" niejednoznacznie (górne czy tagi), zapytaj, zanim cokolwiek zmienisz.

## 2. Wzorzec, układ i kolory

**Baza.** Skopiuj z dołączonego wzorca cały blok `<style>` i strukturę HTML; zmieniaj tylko kolory, treść i elementy opisane w tej sekcji.

**Szkielet (nie zmieniaj):** `@page` (A4, margines wg wzorca); układ header → summary → pasek 5 pigułek → Key Achievements → body (sidebar + kolumna główna) → footer; nazwy klas CSS i ich funkcja. Dozwolone uzupełnienia, jeśli wzorzec ich nie ma: `li.group-head { padding-left: 0; font-weight: 700; break-after: avoid; }` z `li.group-head::before { content: none; }`; `.job-header + ul { margin-top: 1.5mm; }` dla pozycji bez linii firmy; `.prob, .eff { font-style: italic; }`; osobna sekcja projektów własnych w kolumnie głównej; wszystkie grupy tagów w jednej sekcji Skills.

**Korekty wzorca** (tylko jeśli wzorzec ich nie ma):
1. Usuń emoji i piktogramy z HTML i CSS. W treści CV dozwolone znaki: `▸ • · –` (zakresy dat, „Stanowisko – Firma") oraz `—` (tylko separator w Key Achievements). Zamiast `→` pisz „od X do Y" / „from X to Y", „POC do MVP" / „POC to MVP" (pasek instrukcji druku, którego nie ma w PDF, może mieć `→`). W tekście ciągłym zamiast długiego myślnika używaj przecinka, dwukropka lub średnika.
2. Nagłówki sekcji z `letter-spacing` > 1px zmniejsz do ok. 0,6px (rozstrzelony tekst bywa czytany przez ATS jako pojedyncze litery).
3. Pozycje doświadczenia: `break-inside: avoid` (pierwsza pozycja może się dzielić); bullety się nie dzielą; nagłówek pozycji nie zostaje sam na dole strony (`break-after: avoid`).
4. Usuń pozostałości szablonu: komentarze w innym języku niż CV, nieużywane klasy CSS, puste elementy, placeholdery.
5. `<html lang>` zgodne z językiem CV; fragmenty w innym języku (w tym klauzula) mają `lang` na elemencie.
6. Pasek instrukcji druku (jeśli jest): tylko na ekranie (`no-print`), bez ikon, z instrukcją z sekcji 5.
7. `<title>`: imię i rola (przeglądarka może proponować go jako nazwę PDF).
8. Blok kontaktowy: każdy element (telefon, e-mail, miasto, LinkedIn, GitHub) w jednej linii — `white-space: nowrap; flex-shrink: 0;` na elementach i `gap: 8mm;` w kontenerze nagłówka; zawijać ma się długi tag roli, nie kontakt.

**Limit 2 stron.** Gdy treść się nie mieści, w tej kolejności: (1) usuń powtórzenia i wypełniacze; skróć bullety, zaczynając od „sierot" (jedno- lub dwuwyrazowa ostatnia linia), potem bullety bez osiągnięcia, które plan tnie najwcześniej (najniższe numery rang), na końcu bullety z kolumną „Osiągnięcie" w Planie §7 (u nich skracaj wyłącznie działania; problem, efekt i metryka zostają); w punktach z problemem i efektem wg 3.4; (2) tnij elementy z rangą w kolejności rosnącej (1 = pierwszy), po jednym, i po każdym cięciu sprawdź, czy treść się mieści; dotyczy to bulletów, tagów, nagród, linii Key Achievements, sekcji pobocznych sidebara i pozycji pobocznych przenoszonych w całości do bloku wcześniejszych ról; (3) zmniejsz odstępy pionowe (marginesy pozycji, dolny padding głównej kolumny); (4) nie zmniejszaj fontów poniżej wzorca ani marginesów `@page`. Elementów bez rangi nie usuwaj na żadnym kroku (rola zawodowa, Languages, Education, kursy, element z powiązaniem B, dopasowane osiągnięcie i bullet z kolumną „Osiągnięcie"). Gdy po wszystkich krokach treść nadal się nie mieści: zatrzymaj się, podaj liczbę stron i zaproponuj użytkownikowi, co skrócić. Gdy użytkownik prosi, by NIE skracać punktów: pomiń skracanie bulletów w kroku (1) i cięcie tagów w kroku (2), redukuj odstępy.

**Kolory.**
1. *Paleta* (bez pytania użytkownika): wskazanie użytkownika (Plan §0, zawsze wygrywa) > branding firmy z oferty (firma z Planu §0) > kolory wzorca (firma nieznana; podaj w raporcie, jaką paletę zastosowano). Dla rozpoznawalnej marki ustal jej kolory (z wiedzy; z sieci, jeśli masz dostęp) i dobierz 2 kolory: akcent + ciemny neutralny, inspirowane brandingiem, bez kopiowania logotypów (np. Salesforce → niebieski #00A1E0 + granat/grafit; Slack → aubergine #4A154B + zieleń lub żółty; HubSpot → pomarańcz #FF7A59 + granat). Kolor słaby do tekstu (np. żółty) używaj tylko dekoracyjnie; jeśli palety nie da się doprowadzić do wymaganego kontrastu, użyj kolorów wzorca.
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

## 3. Treść CV

### 3.1 Nagłówek i summary
**Tag roli w nagłówku:** wstaw dokładny zapis z Planu §2.

**Summary:** 3–5 zdań, maks. 5 linijek (w obu językach), bez zaimków osobowych i bez metryk (liczby użytkowników, pracowników, interakcji, oszczędności, godzin należą do Key Achievements i bulletów); styl wg 3.5. Tematy, ich kolejność i dane zdania otwierającego bierz z Planu §2. Zdanie otwierające: tytuł roli z oferty + lata doświadczenia + staż na ostatnim stanowisku, nazwane zgodnie z faktycznym tytułem z doświadczenia (nie ozdobnikiem sprzecznym z nim). Najpierw doświadczenie zawodowe, potem — osobno — projekty własne i kursy. Frazy z oferty tylko tam, gdzie wynikają z faktów; bez przeklejania listy narzędzi (są w tagach).

### 3.2 Pigułki i Key Achievements
**Pigułki górne:** pięć, wg Planu §3. Każda: etykieta (`.comp-pill-label`) + podpis (`.comp-pill-sub`, 2–3 frazy rozdzielone `·`, mogą powtarzać słowa z sidebara). Bez ikon i bez metryk (liczb, lat, liczby użytkowników).

**Key Achievements** (wymagane; blok po pigułkach; nagłówek „Key Achievements:" lub odpowiednik w języku CV): linie z Planu §4 (kolumna „Linia KA", w tej kolejności; 3–5), każda od `▸`, w formacie `▸ <span class="metric">liczba/metryka</span> — krótki opis z własną rolą`; pogrubiony fragment jak w źródle (3.6). EN: czasowniki typu „built", „designed and launched", „architected and delivered", „from idea to implementation"; PL: formy rzeczownikowe typu „projekt i wdrożenie…", „skrócenie…" (3.5); tylko jeśli prawdziwe (sekcja 1). Metryka w liczbie, nie w zaimku („3x", „40%", „10,000+"). Ta sama metryka zostaje też w punkcie doświadczenia wskazanym w Planie §4 (tam odpowiada na problem, 3.4); nie dodawaj metryk spoza źródła.

### 3.3 Sidebar
Jedna sekcja „Skills" (PL „Umiejętności") ze wszystkimi grupami tagów oraz osobne sekcje: Courses & Certifications, Honors & Awards, Languages, Education (Languages i Education zawsze, jeśli Plan §1 zawiera dane) i sekcje poboczne, które Plan §6 zostawia. Zestaw i kolejność grup, tagów, wyróżnień (`highlight`) i oznaczeń („conceptual" itd.) bierz z Planu §5.
1. Nazwa sekcji i grupy opisuje zawartość (element spoza nazwy → szersza nazwa albo zgłoszenie w raporcie); etykieta grupy nie jest identyczna z pierwszym tagiem ani z nazwą sekcji.
2. Każdy tag występuje dokładnie raz, w grupie tematycznej. Podpisy pigułek to osobna warstwa i mogą powtarzać tagi.
3. `highlight` tylko tam, gdzie plan wyróżnia tag. Umiejętność teoretyczna: zwykły tag z oznaczeniem (sekcja 1).
4. Courses & Certifications: tylko prawdziwe; nazwy kursów oryginalne (3.5).
5. Honors & Awards: od najnowszych; zapis „Nazwa, firma (rok): za co"; nazwa wg 3.5; nie myl nagród z rolami i stanowiskami.
6. Languages: słowa lub skala wskazana przez kandydata (Plan §1), nie ułamki ani procenty.
7. Education: od najnowszego ukończonego; program wymiany po stopniu, w trakcie którego się odbył; nazwy wg 3.5; lata przy uczelni.

### 3.4 Doświadczenie
**Układ.** Pozycje w kolejności odwrotnie chronologicznej (wg daty zakończenia, przy równych — rozpoczęcia; role równoległe tak samo), potem blok wcześniejszych ról, a po całym doświadczeniu zawodowym osobna sekcja projektów własnych. Klasę pozycji (główna, poboczna, projekt własny) i listę bulletów bierz z Planu §7.
- **Wcześniejsze role.** Każda rola z decyzją WCZEŚNIEJSZE (także pozycja poboczna przeniesiona wg rangi cięcia) trafia do bloku wcześniejszych ról (nazwa np. „Additional Professional Experience") w jednej linii `<strong>Stanowisko – Firma (lata):</strong> zakres`, razem z rolami, które CV zbiorcze już tam ma. Role w bloku układaj odwrotnie chronologicznie; blok stoi na końcu doświadczenia zawodowego, także gdy zawiera rolę nowszą od wpisu powyżej. Zakres lat (i linia firm, jeśli jest) w nagłówku bloku obejmuje wszystkie jego role. Firmę, okres i formę współpracy zachowaj (role nakładające się oznacz formą współpracy); opis zakresu wg zasady „Problem, efekt, działania".
- **Projekty własne:** osobna sekcja z własnym nagłówkiem (np. „Personal Projects"/„Projekty własne"), z jawnym statusem w toku/zakończony, tak by nie wyglądały na pracę zawodową. Zawodowe zawsze przed własnymi.

**Struktura bulletu:** `<span class="kw">Etykieta:</span>` + problem (jeśli jest w źródle) + działania, czyli zdanie wg 3.5 (EN: czasownik czynności; PL: rzeczownik odczasownikowy) + zakres + efekt (wynik); kursywa i interpunkcja wg zasady „Problem, efekt, działania". Dwukropek po etykiecie jest obowiązkowy (bez niego ATS skleja etykietę z czasownikiem); etykieta nie powtarza pierwszego słowa zdania. Jeden punkt = jedna rzecz: nie łącz kilku odrębnych narzędzi, wyników lub zastosowań i nie mieszaj nazw z opisami; rozbij na osobne bullety (dozwolony wiersz nagłówka grupy bez punktora, `li.group-head`). Pozycje tego samego typu mają ten sam układ. Bullet (także blok projektu) maksymalnie ok. 3 linii.

**Problem, efekt, działania.** W każdej pozycji (główne, poboczne, wcześniejsze, projekty własne), jeśli punkt w CV zbiorczym ma strukturę problem + działania + osiągnięcie albo problem + osiągnięcie (kolumna „Struktura w źródle" w Planie §7), podstawą punktu jest **problem + efekt**: po etykiecie problem w kursywie (`<em class="prob">`), na końcu efekt (osiągnięcie) z metryką, która odpowiada na ten problem, też w kursywie (`<em class="eff">`). **Jeśli się mieści**, między nimi stoją działania zwykłym pismem, bez kursywy (problem → działania → efekt); gdy brakuje miejsca, działania skracaj jako pierwsze i w razie potrzeby pomiń. **Interpunkcja:** problem, działania i efekt to osobne zdania: każde zaczyna się wielką literą (także pierwsze po etykiecie z dwukropkiem) i kończy kropką, bez średników i przecinków między nimi; dotyczy to też układu działania + efekt (bez problemu) i problem + efekt (bez działań). Pogrubienia ze źródła (3.6) zostają w każdym segmencie, także wewnątrz kursywy. Punkt, który w źródle ma same działania, zostaje bez kursywy i bez zmian interpunkcji. Układ (przykład formy, nie treść): PL `Etykieta: <em class="prob">Ręczne zestawianie raportów z czterech zespołów.</em> Projekt i automatyzacja raportowania. <em class="eff">Skrócenie przygotowania raportu z 3 dni do 4 godzin.</em>`; EN `Label: <em class="prob">Manual consolidation of reports from four teams.</em> Designed and automated the reporting. <em class="eff">Cut report preparation from 3 days to 4 hours.</em>` Problem i efekt nie znikają: limity długości, brak miejsca i punkty wzorca pokazane bez problemu nie są powodem do ich pominięcia; skracać je wolno, ale ważna treść i sens zostają. Parowanie problemu z efektem przenieś ze źródła; nie twórz nowych powiązań i nie dopisuj problemu punktowi, który go w źródle nie ma. Fraza problemu jest rzeczownikowa i nie podlega regule początku zdania z 3.5 (zaczyna się wielką literą); działania i efekt jej podlegają.

**Podział pozycji głównych** (jeśli wzorzec ma własne brzmienie podnagłówków, użyj go). Miejsce elementu wskazuje Plan §7 (kolumna „Miejsce"):
1. **GŁ: Main Achievements and Projects** (PL „Główne osiągnięcia i projekty") — wiersz `li.group-head`, a pod nim bloki: każdy projekt lub osiągnięcie to osobny punkt z etykietą `<span class="kw">Nazwa:</span>`, opisem (styl wg 3.5, struktura jak wyżej) i wynikiem z metryką.
2. **IN: Inne zadania** (EN „Other Responsibilities") — jedna linia `<li>` z etykietą `.kw` i zadaniami oddzielonymi `·`, do ok. 5 pozycji, w tej samej formie gramatycznej. To jedyny wyjątek od „jeden punkt = jedna rzecz".

Gdy w pozycji zostaje tylko jedna podsekcja (plan mówi „Podział: nie" albo cięcia wg rang usunęły wszystkie elementy drugiej), nie używaj żadnego nagłówka podsekcji: pozycja ma nazwę firmy, szczegóły i płaską listę bulletów; pozostała linia „Inne zadania" jest wtedy zwykłym bulletem z etykietą `.kw`. Pozycje poboczne i wcześniejsze zostają bez podziału (płaskie bullety lub jedna linia).

**Pozostałe zasady:**
- Autorstwo wyrażaj czasownikiem w EN („Architected and delivered…", „Acted as…", „Established as…") lub rzeczownikiem w PL („Projekt i wdrożenie…", „Rola doradcy…"), nie zaimkiem. Rolę doradczą lub koordynującą nazwij wprost, nie ukrywaj jej pod „współpracą".
- Frazy ATS wstawiaj tam, gdzie wskazuje Plan §8, w zdaniach opisujących prawdziwe działania, nie jako listę haseł.
- Ostatni bullet pozycji głównej (dla ról technicznych), na końcu listy (po obu częściach podziału, jeśli istnieje): linia „Technologies" (lub „Tools & Methods" dla innych ról), spójna z sekcją tagów (technologia jest w obu miejscach albo w żadnym) i zawierająca wyłącznie stos; praktyki (np. testowanie, wdrażanie) opisz w osobnych bulletach.

### 3.5 Język, styl i nazwy
**Język.** CAŁE CV (nagłówki, pasek instrukcji) pisz w języku z Planu §0; wersje językowe wg planu. Brzmienie ustalone przez kandydata przenoś bez zmiany faktów (wolno skracać); CV zbiorcze w innym języku niż wynik przepisz natywnie, nie słowo w słowo. Każdą wersję pisz natywnie (bez kalk i tłumaczenia słowo w słowo); przy dwóch wersjach utrzymuj identyczną strukturę i treść. Wyjątki od jednego języka: (a) klauzula zgody; (b) tag roli (tytuły ze źródła w zapisie źródła, tytuł z oferty w brzmieniu z oferty); (c) terminy techniczne i nazwy własne zapisane w CV źródłowym po angielsku; (d) oryginalne tytuły kursów.

**Styl zdań** (summary, Key Achievements, bullety, wszystkie opisy): rzeczowy, bez potocznych sformułowań, telegraficzny; zdanie zaczyna się od słowa niosącego czynność; bez zaimków osobowych i form 1. osoby; bez bezokoliczników.
- **EN:** czasownik; Past Simple dla obowiązków i osiągnięć zakończonych (także w roli trwającej lub projekcie w toku), czas teraźniejszy (forma podstawowa, bez „to") dla obowiązków trwających; bez mieszania czasów w jednym bulletcie. ✗ „I installed robots." ✗ „To install robots." ✓ „Installed robots." ✓ „Install equipment at client sites." (obowiązek trwający)
- **PL:** rzeczownik odczasownikowy lub wyrażenie rzeczownikowe („projekt i budowa…", „rozwój i utrzymanie…", „prowadzenie…", „współpraca z…", „opracowanie…", „wdrożenie…"); bez 1. osoby, bezokoliczników i form bezosobowych na -ano/-ono. ✗ „Instalowałem roboty." ✗ „Instalować roboty." ✗ „Zainstalowano roboty." ✓ „Instalacja robotów u klienta." Formy rzeczownikowe nie mają czasu; reguła czasu dotyczy tylko zdań podrzędnych opisujących działanie systemu, modelu lub innej osoby („system, który rejestrował zmiany") — w czasie zgodnym z rolą.
- Wyliczenia w jednym punkcie mają budowę równoległą. Summary może zaczynać się od roli i lat doświadczenia (rzeczownik). Wyjątki od stylu: etykieta `.kw` z dwukropkiem, fraza problemu w kursywie, klauzula zgody.

**Skróty, nazwy, liczby.**
1. Skróty nie są rozwijane (ML, API, SQL, UML, MVP, POC zostają); rozwijaj tylko te rozwinięte w CV źródłowym. Nie opisuj aplikacji, plików ani obowiązków skrótami, które trzeba by rozwijać — opisz funkcję własnymi słowami.
2. Nazwy własne aplikacji i systemów nie są tłumaczone; w CV obcojęzycznym dopisz minimalny opis funkcji („Nazwa (application for <funkcja>)").
3. Nazwy instytucji, wydarzeń, nagród, stanowisk, tytułów i stopni: dokładnie jak w CV źródłowym danego języka (PL z wersji PL, EN z wersji EN), bez hybryd językowych i własnych tłumaczeń; nie pytaj o nie i nie ustalaj ich samodzielnie. Gdy w danym języku brakuje odpowiednika, zachowaj nazwę z drugiej wersji bez tłumaczenia i odnotuj to w raporcie.
4. Terminy techniczne: brzmienie z CV źródłowego danego języka (w CV polskim te zapisane tam po angielsku zostają po angielsku, zapisane po polsku — po polsku); konsekwentnie w całym dokumencie; nie używaj jednocześnie angielskiej i polskiej wersji tego samego terminu; bez kalk z angielskiego.
5. Formy prawne firm (S.A., sp. z o.o.) jak w CV źródłowym, wszędzie tak samo.
6. Separator tysięcy: EN przecinek (10,000; 1,200%); PL spacja nierozdzielająca (`&nbsp;`) od 5 cyfr (10 000), liczby czterocyfrowe bez separatora (1200). Zakresy dat bez spacji (09.2016–04.2026).
7. Czas trwania i przybliżenia: jedno sformułowanie tej samej wielkości w całym dokumencie (nie raz „około 10 lat", raz „~10 lat").
8. Wielkość liter tytułów stanowisk: EN Title Case; PL wielka tylko pierwsza litera (poza oficjalnym tytułem nadanym przez pracodawcę, zapisywanym wg firmy).

### 3.6 Pogrubienia
Pogrubienia w treści CV (summary, Key Achievements, bullety, linie bloku wcześniejszych ról, projekty własne) przenoś wyłącznie z CV zbiorczego:
1. Pogrubiaj tylko fragmenty pogrubione w źródle. Nie dodawaj pogrubień z własnej inicjatywy, także pojedynczych liczb i metryk (`.metric`), jeśli w źródle nie są pogrubione. Pogrubienia w przykładowych punktach wzorca nie uprawniają do pogrubiania.
2. Skracając lub przeformułowując fragment pogrubiony w źródle, pogrubiaj jego odpowiednik w nowym brzmieniu, analogicznie do źródła: nie więcej i nie mniej.
3. Fragment niepogrubiony w źródle zostaje niepogrubiony, także po przeniesieniu w inne miejsce CV.
4. Wyjątek: elementy strukturalne wzorca (nagłówki sekcji, tytuły pozycji, etykiety `.kw`, `li.group-head`, etykiety grup tagów, `<strong>Stanowisko – Firma (lata):</strong>` w bloku wcześniejszych ról) mają pogrubienie z wzorca.

## 4. Kontrola przed oddaniem

Punkty 1–10 wykonaj po każdej edycji i przed oddaniem pliku; ATS (punkty 11–15) tylko przed oddaniem.

**Techniczna:**
1. HTML: wszystkie znaczniki zamknięte (parser HTML).
2. Render do PDF w silniku zbliżonym do przeglądarki (np. Chromium przez Playwright, `media: print`, `@page` z pliku, tło włączone): maks. 2 strony (`pdfinfo`).
3. Zapas: zmierz dolną krawędź ostatniego tekstu każdej strony (`pdftotext -bbox-layout`, maksimum `yMax`). Limit użytkowy = wysokość strony (A4: ok. 842 pt) minus dolny margines `@page` (mm × 2,835). Ostatnia strona kończy się wyraźnie przed limitem (zapas rzędu kilku–kilkunastu punktów). Czcionka w środowisku pomiarowym może różnić się od czcionki użytkownika — poinformuj, że paginacja zależy od czcionki i że po wydruku trzeba sprawdzić podgląd.
4. Podgląd graficzny (`pdftoppm`, niska rozdzielczość): układ stron, miejsce łamania sidebara, brak pojedynczych linii przeskakujących na nową stronę, czytelne pigułki, kontakt w nagłówku bez zawijania.
5. Kontrast każdej pary tekst/tło (sekcja 2, Kolory).
6. Ekstrakcja tekstu (`pdftotext`, tryb surowy i `-layout`): kolejność czytania, brak rozstrzelonych nagłówków, etykiety oddzielone dwukropkiem, brak ukrytego tekstu i obrazków z tekstem; wypisz typy czcionek (`pdffonts`) — przy Type 3 zaznacz, że finalny PDF należy wydrukować z przeglądarki użytkownika.

**Treść (skan całego dokumentu):**
7. Zabronione: zaimki osobowe i formy 1. osoby, bezokoliczniki w bulletach, w PL formy na -ano/-ono, emoji, `→`, placeholdery, komentarze w innym języku, nieużywane klasy, puste elementy, metryki w summary i pigułkach, pogrubienia spoza źródła (3.6), hybrydy językowe w nazwach, duplikaty tagów, długi myślnik poza Key Achievements, średnik zamiast kropki między problemem, działaniami i efektem.
8. Wymagane: wykonanie planu (każdy wiersz Planu zrealizowany zgodnie z decyzją, cięcia tylko wg rang, brak elementów spoza planu); wszystkie role zawodowe obecne (własny wpis albo linia bloku, 3.4); każdy punkt z problemem lub efektem w źródle ma w CV problem i efekt (z metryką) w kursywie, działania zwykłym pismem, a segmenty oddzielone kropką i wielką literą; problemu nie ma tam, gdzie źródło go nie ma (3.4); tag roli zgodny z Planem §2; Key Achievements z metrykami, te same metryki w punktach (3.2); bullety z kolumną „Osiągnięcie" w Planie §7 obecne z problemem, efektem i metryką; linia „Technologies" spójna z tagami; pięć pigułek (etykieta + podpis); `highlight` tylko przy umiejętnościach z oferty, które kandydat ma; pozycje główne z podziałem na „Main Achievements and Projects" i „Inne zadania" albo, gdy w pozycji zostaje jedna podsekcja, bez żadnego nagłówka podsekcji; poboczne bez podziału; jeden punkt = jedna rzecz; brak elementów „typowych dla roli" spoza bazy, technologie teoretyczne i prace w toku oznaczone (sekcja 1); pełna klauzula w stopce; blok kontaktowy po jednym elemencie w linii; nazwa pliku i instrukcja druku zgodne ze zweryfikowanymi ustawieniami (sekcja 5).
9. Spójność: ta sama rzecz nazywana tak samo w całym dokumencie (nazwy miejsc, ról, nagród); terminy, liczby, daty, formy prawne i skróty zapisane jak w CV źródłowym; nakładające się daty wyjaśnione formą współpracy; nazwy sekcji zgodne z zawartością; wielkość liter tytułów (3.5); ten sam typ pozycji ma ten sam układ; kolejność: pozycje odwrotnie chronologicznie (blok wcześniejszych ról na końcu), zawodowe przed własnymi, honors od najnowszych, w tagach praktyka przed „conceptual"/„theory"; brak powtórzeń (to samo słowo w zdaniu, etykieta powtarzająca pierwsze słowo, ten sam kanał lub wynik w dwóch punktach doświadczenia).
10. Parytet wersji (gdy powstają PL i EN): taka sama liczba tagów, grup, sekcji, bulletów, pozycji i metryk, te same liczby i daty.

**ATS (wymagany przed oddaniem):**
11. Sprawdź listę fraz z Planu §8 w tekście wyekstrahowanym z PDF (nie tylko w HTML), policz wystąpienia. Dopasowanie musi wynikać wyłącznie z prawdziwych danych.
12. Wynik 0–100% = trafione wymagania / wszystkie wymagania + ocena struktury ATS (standardowe nagłówki sekcji, brak tabel utrudniających parsowanie, brak rozstrzelonych liter, spójny format dat, dane kontaktowe w tekście, brak tekstu w obrazkach).
13. Wynik poniżej 90% → najpierw wprowadź zaplanowane frazy, których brakuje w PDF (Plan §8, „Umieszczenie"). Jeśli nadal poniżej, dodaj brakujące, ale prawdziwe (obecne w CV źródłowym) słowa kluczowe do tagów, summary lub bulletów i zapisz umiejętności oraz pojęcia literalnie w brzmieniu z oferty, o ile to wierny odpowiednik (nazw własnych, instytucji i tytułów to nie dotyczy — te zostają ze źródła); każde uzupełnienie ponad plan wpisz w raporcie jako odstępstwo. Nie dodawaj niczego spoza danych ani fraz, których kandydat nie obroni na rozmowie. Powtórz scoring.
14. Bez upychania słów kluczowych: ATS zwykle nie odrzuca CV za kilka naturalnych powtórzeń, ale odrzuca lub zniechęca listy samych haseł, ukryty tekst i tekst w obrazkach. Jeśli jedno słowo dominuje lub użytkownik zgłasza „za dużo" — redukuj.
15. Raport końcowy: (a) tabela fraza → obecne/częściowe/brak (+ liczba wystąpień) i luki, których nie da się pokryć prawdziwymi danymi; (b) wykonanie planu: liczba wierszy wg decyzji, lista elementów USUŃ (ID), lista cięć wg rang przy limicie 2 stron (ID, ranga), odstępstwa od planu i luki planu; (c) zastosowana paleta i najniższy kontrast; (d) nazwy bez odpowiednika w jednym z języków (3.5). Zawsze wspomnij ryzyka parsowania: układ dwukolumnowy (starsze ATS mogą mieszać kolejność tekstu), typ osadzonej czcionki w PDF, grupa tagów może dzielić się między strony, ostatnia strona bywa wypełniona prawie do końca, małe fonty w pigułkach i tagach, potrzeba sprawdzenia po wydruku, czy tekst w PDF da się zaznaczyć i skopiować.

## 5. Dostawa, druk i praca w rozmowie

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

Jeśli CV jest w języku innym niż angielski i polski, dodaj tłumaczenie klauzuli z odwołaniami do przepisów. Gdy klauzula nie mieści się w stopce, zmniejsz odstępy pionowe (sekcja 2), nie skracaj klauzuli. Zdanie o zgodzie na przyszłe rekrutacje dodaj tylko na wyraźną prośbę kandydata.

**Plik.** Nazwa: `Imię Nazwisko – [Rola] _ [Firma].html`, ten sam wzorzec nazewnictwa co plik źródłowy (ze spacjami i polskimi znakami); użytkownik może narzucić inny. Zapisz w folderze wzorca; gdy użytkownik zmienia nazwę, przemianuj/zsynchronizuj plik zamiast zostawiać dwie wersje. Format dostawy wg Planu §0; bez wskazania dostarcz HTML i zapytaj o PDF; po prośbie o PDF generuj go razem z HTML po każdej edycji, dopóki użytkownik nie powie inaczej.

**Druk do PDF** (instrukcja dla użytkownika; dostosuj do jego przeglądarki):
1. Otwórz plik HTML z dysku w przeglądarce (nie w podglądzie aplikacji) i uruchom drukowanie skrótem lub z menu przeglądarki.
2. Cel: Zapisz jako PDF; papier A4; skala 100%; grafika tła włączona; nagłówki i stopki wyłączone (inaczej przeglądarka dodaje datę, tytuł i adres pliku); marginesy zgodnie z paskiem instrukcji wzorca. Jeśli `@page` ma inny margines niż wskazuje pasek, nie zakładaj, który jest poprawny: sprawdź w podglądzie i wybierz ustawienie, które daje maks. 2 strony, nic nie jest ucięte, a stopka jest na ostatniej stronie; zgłoś rozbieżność i popraw tekst paska w pliku.
3. W podglądzie sprawdź liczbę stron, kolor nagłówka, stopkę. Nazwę PDF wpisz ręcznie wg nazwy pliku (przeglądarka proponuje tytuł strony). Po zapisie sprawdź, czy tekst da się zaznaczyć i skopiować.

**Rozmowa.**
- Pierwsze zdanie odpowiedzi mówi, co Claude zaraz zrobi. Odpowiedzi krótkie, w języku użytkownika, bez rekapitulacji kroków.
- Pytanie ≠ polecenie: na „czy to ma sens?" odpowiedz i zaproponuj konkretne brzmienie; zmianę wprowadź po potwierdzeniu, chyba że użytkownik wyraźnie każe ją wprowadzić.
- Prośba o ocenę ≠ prośba o zmianę: na „przejrzyj i opisz błędy", „nie modyfikuj pliku" lub prośbę o ocenę wykonaj pełny przegląd (sekcja 4) i podaj listę numerowaną (błędy do poprawy / uwagi bez zarzutów) bez edycji pliku.
- Weryfikuj twierdzenia kandydata względem jego danych i wskaż zastrzeżenia (np. praca w toku to nie wdrożenie produkcyjne), zanim wpiszesz je do CV.
- Nie wprowadzaj zmian poza zakresem polecenia; inne nieprawidłowości opisz i zapytaj. Zmianę zasady (np. zapisu skrótu) stosuj w całym dokumencie; inne poprawki, które z niej wynikają, wykonaj tylko w zakresie niezbędnym i wymień.
- Gdy użytkownik zgłasza, że czegoś jest „za dużo" (słów kluczowych, bulletów), redukuj, bez tłumaczenia się ATS-em.
- Formularze rekrutacyjne: pomagaj mapować dane z CV (np. poziom języka na CEFR), nie zawyżaj.
- Gdy użytkownik dostarcza ostateczne brzmienie fragmentu, wstaw je dosłownie; zgłoś tylko konflikt z faktami (fakty mają pierwszeństwo) lub z innymi regułami (np. stylem) i dopasuj sąsiednie miejsca.

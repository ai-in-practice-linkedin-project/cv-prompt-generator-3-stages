---
name: cv-etap-2-plan
description: Stage 2. Offer Map (Stage 1) + master CV → CV Plan: what stays/shortens/goes, ATS phrase placement, cut ranks. Input of 3A.
---
# Stage 2: CV Plan
Notation: ✗ forbidden · src = master CV · KA = Key Achievements · Plan §n = section of the Plan produced here.
Stage 2 makes ALL content decisions; 3A executes, never repeats them. Plan holds no ready CV sentences (style/wording = 3A) except verbatim src/offer entries. Output: Plan file `<file>.plan.md` (work dir; format §3). Examples ("e.g.") enter Plan only if from candidate/offer data. Numbers approximate except: 5 pills, 3–5 KA lines, floors (rule 8).

## 1 Core
Precedence: truth > user instruction (unless fabrication) > this prompt.
No dialogue: unattended subagent run after Stage 1; ✗ questions.
Truth (absolute):
- ✗ facts, companies, dates, metrics, technologies, awards, "role-typical" elements (committees, certs, teams) absent from candidate base. Uncovered offer requirement → gap in §8, never fiction.
- ✗ inference: award ≠ function (never convert positions/roles to awards or reverse). ✗ cause–effect claims ("thanks to this X was created", "recognized as standard by…") and role claims not written in src.
- Practice-less tech → tag: "(conceptual)"/"(koncepcyjnie)" courses/design, no deployment; "(theory)"/"(teoria)"; "(tested)"/"(testowo)" trial only; "(basic)"/"(podstawy)". WIP: "in progress"/"w toku". Phrase covered by such tech = partial gap (§8).
- src values (dates, names, numbers, levels): copy as written.
Terms: tailored CV = src version ≤2 A4 pages · pills = 5 competencies under summary · tag = sidebar skill item · label `.kw` = bullet category · metric = number/indicator in achievement · problem = starting situation answered by effect + metric.

Link to offer. Match every src element (position, bullet, project block, "Inne zadania" task, achievement, tag, course, award, side section) to Map table T; column "Powiązanie" = strength + phrase IDs (e.g. `B: T3, T7`):
- B direct: thematic/keyword link to phrase type W or O. B without phrase ID ✗.
- P indirect: link only to type N or Z, or to offer topic w/o specific phrase.
- – none.
Decisions: ZOSTAJE (full; 3A edits wording only) · SKRÓĆ (shorter; notes say what must survive) · USUŃ (not in CV) · WCZEŚNIEJSZE (professional roles only; 1 line in earlier-roles block; no rank).
Rank: unique integer across Plan. 3A cuts a ranked element only when text exceeds budget (budget §4G), ascending (1 first). No rank = protected. Elements tied to a matched achievement (rule 4): no rank. Assignment order: all link-– first, then P; within strength: experience elements, side sections, awards + KA lines, tags; within category least important first.

Rules:
1. Professional roles: never USUŃ. Role not singled out by offer → WCZEŚNIEJSZE (with roles src already holds in earlier-roles block). Position left with 0 bullets after USUŃ → WCZEŚNIEJSZE.
2. Experience elements. Main position (class main, all main positions together; bullets and project blocks with placement GŁ or PL): chosen by quota, not by link alone.
   - Quota q = N_main − 1 (tech line) − 1 (if "Inne zadania" stays), q ≥ 4. N_main from `plan` (budget §8; S, K, Q, G = budget §3 references, P = 1 if personal projects stay else 0, `--lang` = Plan §0 Język CV) with N = N_main + other bullets (1 per WCZEŚNIEJSZE role, project bullets): start from the middle of the budget §2 anchor (main role 8–12 → 10), repeat with the printed N_main until it repeats; if it alternates between two values, take the smaller.
   - In first: bullets realizing a matched achievement (column "Osiągnięcie", rule 4): no rank, never USUŃ, count toward q (if they exceed q: q = their number, nothing else is picked).
   - Pick the rest from link B and P, greedily: next = the element adding the most W/O phrase IDs (column "Powiązanie") not yet linked to an element already in, per src znak; ties: B before P, then src order. Until q is reached.
   - Picked: ZOSTAJE/SKRÓĆ, no rank. Not picked: USUŃ (the position stays; only whole roles go to WCZEŚNIEJSZE, rule 1).
   - Other experience elements ("Inne zadania" tasks, personal projects): B → ZOSTAJE/SKRÓĆ, no rank · P → ZOSTAJE/SKRÓĆ, rank · – → USUŃ.
3. Awards: never USUŃ. Rank only awards with link –. Priority 1 = President's, 2 = Director's, 3 = other; rank from lowest priority, ties oldest first. ≥1 always stays (none linked → highest priority stays, unranked). Whole section never removed.
4. Achievements first. Match each src achievement (K1, K2, …; row in §4) to offer. Link B or P ("matched") → stays: never USUŃ, no rank. KA block: 3–5 lines, B first; B <3 → fill to 3 with best-fitting others. Matched achievement not fitting 5 lines → stays in experience bullet. Bullet realizing matched achievement (holds its problem, effect, metric) → mark in column "Osiągnięcie" (ID K); protected by rule 2. Rank only block lines with link – beyond line 3. Short of space: shorten experience text unrelated to achievements (3A, by ranks + column "Osiągnięcie"), never achievements.
5. Tags: B → ZOSTAJE, no rank · P → ZOSTAJE, rank · – → USUŃ or rank. Many tags → drop least relevant (target several dozen total, ¼–⅓ highlighted).
6. Courses/certs: always ZOSTAJĄ, no rank. No offer match ≠ reason to remove.
7. Languages + Education: always, if given; no decisions/ranks (put in §1).
8. Floors. Ranks never push below: main position 4 bullets · KA 3 lines · awards 1. Then confirm once: table `<file>.elementy.tsv` of the src experience elements (ID, block, decision, rank, src text or znaki; work dir) → `sim --lang <Plan §0 Język CV>` (budget §8). Whatever it prints, continue to 3A (3A reports "ponad Cmax" if the text does not fit).
9. Main-position sub-sections: split into "Main Achievements and Projects" (placement GŁ) + "Inne zadania" (placement IN) when both remain. One empty → "Podział: nie" (position = company, details, flat bullets, no sub-headings). Earlier roles: no split.
10. Personal projects: only if linked to offer (B/P); status in progress/completed.

## 2 Input, data
In: Offer Map (Stage 1 output file), src, other candidate sources given in brief, budget (`cv-budzet-tekstu` + its script `cv_budget.py` (budget §8; saved into the work dir if absent): N_main as quota and the `sim` confirmation only; the Plan carries no budget section). Phrases, IDs, types from Map verbatim; ✗ own phrases. A file already held in this run (the Map from Stage 1, the budget) is not read again.
Collection:
- Exhaust sources first (src, other given sources, Map). List below = checklist. ✗ guessing.
- src = main source (length irrelevant). Old CVs/LinkedIn = supplementary.
- Each achievement with a number: what is measured, period, scope, against what (e.g. "6x faster" — than what), candidate's role (author idea→deployment, co-author, advisor, executor).
- One CV, in the offer's language (Plan §0); ✗ further language versions.
Data list:
1. Contact: full name, phone, e-mail, location, LinkedIn; optional GitHub/portfolio (contact block beside LinkedIn, not in bullets).
2. Profile: years of experience (incl. last position), expertise areas, industries, working style, methodologies, offer keywords candidate truly meets.
3. Skills: grouped by profession-proper categories; concrete names (language, tool, version if relevant); courses/certs with name (+ year if relevant).
4. Languages: level each, in words (Native/Advanced/Conversational/Basic) or candidate's scale (also CEFR, if src has it), as in src; ✗ converting scales; ✗ inflating (must survive interview, fit profile).
5. Education: full list, years, field, university.
6. Key achievements: 5–8 strongest, ideally with numbers.
7. Experience: full unfiltered. Per position: title, company, city, dates (MM.RRRR–MM.RRRR), cooperation form (employment/contract/freelance), work mode/place if differing from seat, tasks, achievements. Classify: main (closest to offer) / earlier / personal-research projects (completed/in progress).

## 3 Plan format
Sections §0–§8 only (no budget section), this order, these column names; 3A cites by number ("Plan §4"). "section N" = this prompt, "§N" = Plan. Add rows, ✗ change columns.

```markdown
# Plan CV: <Firma> / <Rola>

## 0. Ustalenia
| Pole | Wartość |
|---|---|
| Firma | |
| Stanowisko (dosłownie z oferty) | |
| Język CV | |
| Nazwa pliku | |
| Mapa oferty | nazwa pliku |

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

Filling:
- Src IDs in src order: positions P1, P2…; bullets/tasks P1.B1, P1.B2…; achievements K1, K2…; courses C1…; awards A1…. "Początek elementu"/"Zapis źródłowy" let 3A find element w/o guessing. Every src element has a row.
- §0: "Język CV" = offer language (Map table M), always, no exceptions; exactly one CV. "Nazwa pliku" = `<file>`, set first, before Stage 1 writes the map (every file of this CV carries it): candidate name from src, literal offer title, company, CV language as `PL`/`EN`/other two-letter code (mixed-language offer: language of most of the description, as Stage 1 §4). ASCII letters, digits and `_` only; build it with this function, ✗ by hand. Same name = same CV: files overwritten, ✗ numbering, ✗ asking:
```python
import re,unicodedata
M=str.maketrans({'ł':'l','Ł':'L','ø':'o','Ø':'O','đ':'d','Đ':'D','ß':'ss','æ':'ae','Æ':'AE','œ':'oe','Œ':'OE'})
slug=lambda s:re.sub(r'[^A-Za-z0-9]+','_',unicodedata.normalize('NFKD',s.translate(M)).encode('ascii','ignore').decode()).strip('_')
def cv_name(name,role,company,lang,n=100):
    a,r,c,L=slug(name),slug(role),slug(company),slug(lang).upper()[:2]
    r=r[:max(10,n-len(a)-len(c)-6)].strip('_')
    return ('_'.join(x for x in(a,r,c) if x)[:n-3].strip('_') or 'CV')+'_'+L
```
- §1: confirmed/settled values: contact to show, years of experience + last-position tenure, last job end date, languages + levels, education (newest first: years, field, university; exchange programme after the degree during which it took place).
- Offer title (absolute rule). "Offer title" = Map table M "Stanowisko", literal, in offer wording. It stands in exactly two places and nowhere else: (a) first item of the role tag (§2 "Tag roli"); (b) first words of the Summary opening sentence (§2 "Dane do zdania otwierającego"). "Offer title is not a held function" means ONLY: ✗ in experience (position titles, company lines, dates stay as src) and ✗ as a claim of employment. It does NOT restrict the role tag or the Summary. ✗ dropping the offer title from the Summary because it was never held. ✗ replacing it with a src title. ✗ titles outside src besides the offer title.
- Role tag (§2): offer title first, then src titles that fit the offer and real experience (src wording); ✗ duplicating an equivalent src title.
- Summary (§2): topics from Map table S with facts from src (phrase IDs), by importance; professional experience first, then (separately) personal projects + courses. "Dane do zdania otwierającego" = 3 slots, always in this order: 1. offer title (literal, first words of the sentence); 2. years of experience; 3. tenure in the last position, named by its actual src title (as in src, ✗ upgraded or renamed). The offer title is the profile headline; slot 3 keeps the sentence true. Pattern EN: "<Offer title> with <N>+ years of experience, including <M> years at <Company> as <actual src title>." Pattern PL: "<Tytuł z oferty> z ponad <N>-letnim doświadczeniem, w tym <M> latami w <Firma> na stanowisku <rzeczywisty tytuł ze źródła>."
- Pills (§3): 5 competencies best fitting role (may differ from tpl); caption phrases from Map or src, may repeat tag words.
- KA (§4): row per src achievement (K1, K2…); "Linia KA" = line 1–5 or – (outside block); rule 4; metric = number, ✗ pronoun; same metric must stand in an experience bullet (column "Bullet z tą metryką"); ✗ metrics absent from src.
- Tags (§5): group set/order per candidate + offer (technical roles e.g.: architecture, tools, methodologies, programming languages + databases; others: tools, processes, competencies). Group name describes content. Each tag exactly once in thematic group; merge same-meaning tags. Group order: professional practice → tools from personal projects/courses → "(conceptual)"/"(theory)" last. [H] only for skills literally in offer that candidate has; theoretical skill: plain tag + marker (§1).
- Side sections (§6): sidebar sections besides Skills, Courses & Certifications, Honors & Awards, Languages, Education (e.g. interests, if tpl has): link, decision, rank; not removed first if linked to offer.
- Experience (§7): "Klasa" = main/earlier/personal project. "Docelowo bulletów": main N_main (`plan`, rule 2; includes tech line and "Inne zadania" line). "Struktura w źródle": P+D+E / P+E / D+E / D. "Miejsce": GŁ · IN (only tasks w/o problem + achievement in src, ≤~5) · PL (flat list). "Osiągnięcie": ID K of matched achievement the bullet realizes (rule 4), else empty. "Uwagi" for SKRÓĆ: what must survive; in problem+effect points always problem + effect + metric (shorten actions first; shorten problem/effect only so key content + meaning stay). Problem↔effect pairing from src; ✗ new pairings; ✗ problem for point w/o one in src. WCZEŚNIEJSZE role: one row in Elementy, "Uwagi" = scope (src element IDs) for one line; keep company, period, cooperation form.
- ATS phrases (§8): row per phrase type W, O, N from Map + Z the candidate truly meets. "Pokrycie": pełne (professional practice confirmed in src) · częściowe (courses, personal projects, tech marked per §1, WIP) · brak (not in src: gap, no "Umieszczenie"). "Umieszczenie": CV section + element ID (e.g. Summary, Pigułka 2, tag in group X, P1.B3). "Zapis dosłowny": skills/concepts literally as in offer if faithful equivalent; proper names, institutions, titles as src. Spread naturally: tags + 1–2 descriptive places, in sentence about real action. ✗ anything outside data or phrases candidate couldn't defend in interview. Target: W + O coverage ≥90% of what true data allow; rest = gaps.

## 4 Checks
1. Every src element has a row (positions, bullets, tasks, achievements, courses, awards, tags in groups); every professional role has entry or WCZEŚNIEJSZE.
2. Every phrase ID used exists in Map table T; every W/O phrase has a §8 row; every "Umieszczenie" points to an existing element.
3. B always with W/O phrase IDs; B elements, WCZEŚNIEJSZE rows, matched achievements (B/P), bullets from column "Osiągnięcie" have no rank; USUŃ never on roles, awards, achievements, "Osiągnięcie" bullets, courses, Languages, Education.
4. Ranks unique, ordered per §1; floors (rule 8) hold after applying all.
5. Truth: nothing outside src; practice-less tech marked; gaps recorded; numbers/dates one version.
6. Problem-in-src points: SKRÓĆ keeps problem + effect + metric; point w/o problem in src gets none.
7. KA 3–5 lines; metrics have bullet with same metric; each matched achievement (B/P) in block or in "Osiągnięcie" bullet. 5 pills.
8. Role tag: src titles + offer title; no titles outside src.
10. "Dane do zdania otwierającego" slot 1 = Plan §0 "Stanowisko", literal.
9. Quota applied before any rank (rule 2); `sim` run once (rule 8).
Output: `<file>.plan.md` + working table `<file>.elementy.tsv`, both in the work dir. Reply = their paths only, never their content; in the single subagent call no separate reply: continue to 3A. Wording given in the request (e.g. role tag): enter verbatim.

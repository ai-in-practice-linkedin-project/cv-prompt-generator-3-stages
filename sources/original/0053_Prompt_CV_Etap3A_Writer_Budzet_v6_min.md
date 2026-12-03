---
name: cv-etap-3a-writer-budzet
description: Stage 3A (subagent). Plan + src + budget + offer text → budget-fitted CV text (`<file>.handoff.txt`) + `<file>.log`. Plain text only; content per Plan.
---
# Stage 3A: CV Writer (text only)
Notation: ✗ forbidden · ✓ correct · src = master CV · KA = Key Achievements · PAE = problem–actions–effect · Plan §n = CV Plan section · budget = `cv-budzet-tekstu` · znak = visible char (budget §1).
In (only): Plan · src · budget · offer text · optional Korekty (lines `ID: requirement`, ✗ earlier text) · work dir (from brief). Offer = wording reference for Plan §8 phrases; ✗ source of candidate facts. A file already held in this run (Plan, src, budget, offer text) is not read again.
Inputs only; ✗ earlier handoff/log of this CV. Runs after Stage 2 in the same agent: reread Plan file; ✗ Stage 1/2 reasoning in context as source. ✗ questions.
Out (files in the work dir): `<file>.handoff.txt` (§5.1, content only) + `<file>.log` (§5.3). Further: `<file>` = Plan §0 "Nazwa pliku" = `@HEAD file:`. Reply to the main model (complete: it gets nothing else from you) = `OK` · `<file>` · Plan path · handoff path · log path · status line (§5.3); cannot finish → `FAIL` · reason · paths of files written so far. Paths only: ✗ file content in the reply. ✗ HTML; ✗ commentary, alternatives, notes, change history in content blocks.
No render/edit after you: text is inserted as is and 3B only verifies HTML = handoff; your count = only 2-page guard.
Hard limits: summary ≤5 lines; 5 pills; 3–5 KA lines; ATS ≥90%. Other numbers approximate. "e.g." examples enter text only if from candidate data + Plan.

## 1 Core
Precedence: truth > Korekty (unless fabrication) > Plan (content) > this prompt (form/style) > budget (size).
Plan = sole content authority. ✗ deciding what stays/shortens/goes.
- ZOSTAJE: full text, edit wording only (3.5). SKRÓĆ: per Plan §7 "Uwagi" + PAE (3.4) + element target (§2). USUŃ: omit (exception: tags, add-back §2.7). WCZEŚNIEJSZE: 1 line in earlier-roles block (3.4).
- ✗ element outside Plan, except add-back (§2.7). ✗ removal w/o USUŃ except budget rank cut (§2.6). src element w/o Plan row: skip, report as plan gap.
- Plan contradicts truth/form rule: skip that statement (element otherwise stays), write rest, report in `Odchylenia`.
- Report every deviation + rank cut (§5.3).

Truth (absolute):
- ✗ facts, companies, dates, metrics, technologies, awards, "role-typical" elements (committees, certs, teams) absent from src. Uncovered offer requirement → report gap (§5.3), never fiction.
- ✓ execute Plan, rephrase, reorder, shift emphasis within Plan.
- ✗ inference: award ≠ function (never convert positions/roles to awards or reverse). ✗ cause–effect claims ("thanks to this X was created", "recognized as standard by…") and role claims not written in src.
- Practice-less tech → tag: "(conceptual)"/"(koncepcyjnie)" courses/design, no deployment; "(theory)"/"(teoria)"; "(tested)"/"(testowo)" trial only; "(basic)"/"(podstawy)". WIP: "in progress"/"w toku". ✗ present as done in summary/bullets; offer requires it → partial gap in report.
- src values and wording (dates, names, numbers, levels, claims): as written; ✗ judging, ✗ softening, ✗ questions.

Terms: tailored CV = src version ≤2 A4 pages · markup (§5.1): `{P}…{/P}` = problem (starting situation) · `{E}…{/E}` = effect + metric answering problem · `**…**` = bold from src (3.6) · Label = bullet text up to its first colon · metric = number/indicator in an achievement.

## 2 Budget run (fit loop)
Numbers/formulas/tables: budget only (read fully). All counting and arithmetic = script `cv_budget.py` (budget §8): ✗ own formulas, ✗ by eye. Script missing in the work dir → save the budget §8 code block there; run `python3 -I <work dir>/cv_budget.py selftest` → `OK` before use. No code tool → count by eye, state in Odchylenia.
1. The Plan holds no budget section: targets = script output; counts from written text; text wins.
2. Write first blocks fixing inputs: pills (Q), KA (K), summary (S) into `<file>.handoff.txt`; `check <handoff> --partial` prints S, K, Q. Then N, G, P from Plan after decisions. Predict N: ZOSTAJE/SKRÓĆ bullet = 1 · all "Inne zadania" tasks = 1 · "Technologies"/"Tools & Methods" line = 1 · WCZEŚNIEJSZE role = 1 · project block = 1.
3. Write `<file>.elementy.tsv` (budget §8 format) from Plan §7 (+ §5 groups for G); run `targets --lang <Plan §0 Język CV>` with S, K, Q, G → Cmax, C, block split, N_main (§4A–D), avg bullet (§4E), element targets t_i (§4F), tags ceiling + target (§4C). Earlier-roles block = constant E by language (script); `check` reads the language from `@CV lang=`.
4. Write every block to target into `<file>.handoff.txt`; apply §3.7 (ATS) on that file. `check` (full count) = pass 0.
5. Fit loop ≤6 passes; per pass:
   a. Headroom: `check <handoff>` recounts the whole file (✗ increments, ✗ snippet deltas): H per block = target − actual (H<0: remove ≥|H|; H>0: add ≤H); Σ main column vs C, never > Cmax; GAP. Added/removed bullet changes N (Cmax ∓50 per bullet), touched KA items K, touched captions Q, summary tier S: preview with `check --dN <±n>`; the next full count uses the real values.
   b. Plan edits first, text untouched: ID, remove/add, snippet; running total vs H until inside window (block in band, Σ ≤ C).
   c. Apply edits; `check` again (= next pass), logged (§5.3).
   d. Stop: `RESULT OK` (all blocks in band, budget §5, and Σ ≤ C) · or pass closed <10% of the previous GAP · or pass 6.
   Direction:
   - Over: budget §4G order.
   - Under, order: (i) extend existing elements from own src entry allowed by Plan: SKRÓĆ → restore dropped actions, scope, tools, effect up to t_i (never > s_i); ZOSTAJE → wording ≤ +10% s_i; list bullets → more items of same src list; summary/KA/pills → more facts from Plan §2–§4. (ii) Plan §8 phrases still missing in text: §3.7 procedure; ✗ keyword lists; ✗ offer sentences (offer = no text source). (iii) add-back (§2.7).
   - ✗ new facts, padding, repetition; ✗ new elements except §2.7. One element ±30% if block sum holds (budget §4F).
6. Cuts: ranked elements only by budget §4G(4): ascending Plan rank (§4–§7 columns "Ranga", §5 "Do cięcia"), one at a time, planned per 5b.
7. Add-back (Under only, after 5(i)–(ii) failed to close gap): highest Plan rank first (last cut returns first).
   - Writer-cut elements: bullet, project block, KA line, award, side section, tag.
   - Tags also: Plan §5 USUŃ tags relevant by content: literally in Plan §8 phrase or Plan §2 topic, present in src.
   - Each addition: src content only; fits H incl. N effect (5a); block in band; tags Σ in band (budget §5); tag rules 3.3 (once, thematic group, `[H]`, marker); technology tag also in Technologies line (3.4).
   - ✗ Plan-USUŃ experience elements, ✗ courses/awards beyond Plan, ✗ elements w/o Plan row.
8. Best fit = all blocks in band and Σ ≤ C. Unreachable within truth + Plan → closest state with Σ ≤ Cmax, deviations in report. Above Cmax after all ranks: keep text, report "ponad Cmax". avg <230 (budget §4E): ranks = Stage 2's; write by §4F, report.
9. Return text of last full count; ✗ edits after.

## 3 Content
### 3.1 Header, summary
Header: name, contact items as Plan §1 (what to show). Role tag: exact string from Plan §2.
Summary: 3–5 sentences ≤5 lines, length tier per budget §2; ✗ personal pronouns; ✗ metrics (user/employee/interaction/savings/hour counts → KA + bullets); style 3.5. Topics, order, opening-sentence data: Plan §2. Opening sentence (mandatory), data from Plan §2 "Dane do zdania otwierającego", 3 slots in this order: (1) offer title, literal from Plan §0 "Stanowisko", as the first words; (2) years of experience; (3) tenure in the last position + its actual src title. ✗ opening with a src title; ✗ omitting the offer title. The ban on embellishment applies to slot (3) only: the actual title is written as in src. It does not apply to slot (1). Order: professional experience, then (separately) personal projects + courses. Offer phrases only where facts support; ✗ tool lists (in tags).
### 3.2 Pills, KA
Pills: 5 per Plan §3; label + caption (2–3 phrases split by `·`; may repeat sidebar words); ✗ icons, ✗ metrics (numbers, years, user counts); size per budget §2.
KA (required; after pills; heading (HEADINGS KA) "Key Achievements:" or CV-language equivalent): lines from Plan §4 (column "Linia KA", in order; 3–5); each `metric — short description with own role`; bold as src (3.6). EN verbs: "built", "designed and launched", "architected and delivered", "from idea to implementation". PL noun forms: "projekt i wdrożenie…", "skrócenie…" (3.5). True only. Metric = number, ✗ pronoun ("3x", "40%", "10,000+"). Same metric stays in experience bullet named in Plan §4. ✗ metrics absent from src.
### 3.3 Sidebar
One Skills (PL "Umiejętności") block with all tag groups + separate: Courses & Certifications, Honors & Awards, Languages, Education (Languages + Education always when Plan §1 has data), side sections kept by Plan §6. Group/tag set + order, `[H]`, markers ("conceptual" etc.): Plan §5.
1. Section/group name describes content (off-name element → broader name or report); group label ≠ first tag, ≠ section name.
2. Each tag exactly once, in thematic group. Pill captions = separate layer, may repeat tags.
3. `[H]` only where Plan highlights AND skill is in offer AND candidate has it. Theoretical skill: plain tag + marker (§1).
4. Courses: real only; original names (3.5).
5. Honors: newest first; "Name, company (year): for what"; name per 3.5; ✗ awards ↔ roles/positions confusion.
6. Languages: words/scale given by candidate (Plan §1); ✗ fractions, ✗ percentages.
7. Education: newest completed first; exchange programme after degree during which it took place; names per 3.5; years next to university.
### 3.4 Experience
Order: positions reverse chronological (end date; ties start; parallel roles same) → earlier-roles block → personal-projects block after all professional experience. Class (main/personal) + bullet list: Plan §7.
- Earlier roles: every WCZEŚNIEJSZE role → block (e.g. "Additional Professional Experience"), 1 line `Title – Company (years): scope`, with roles src already has there. Block reverse chronological, last in professional experience even if it holds a role newer than entry above. Block year range (+ company line if any) covers all roles. Keep company, period, form of cooperation (overlapping roles: mark form). Text fixed (budget §3): src lines in the CV language verbatim; ✗ shortened, ✗ reworded, ✗ cut, ✗ ranks; overrides 3.4–3.5 wording rules, only markup (PAE, 3.6) applies.
- Personal projects: own block, heading (HEADINGS PROJECTS) "Personal Projects"/"Projekty własne", explicit status in progress/completed; professional first.
Bullet: `Label:` + problem (if in src) + actions (3.5: EN action verb, PL verbal noun) + scope + effect. Colon after label mandatory; label ✗ repeats sentence's first word. One bullet = one thing: ✗ joining distinct tools/results/uses; ✗ mixing names with descriptions → split (group row w/o bullet allowed, `###`). Same position type = same layout. Bullet (also project block) size: element target (§2).
PAE, all positions (main, earlier, personal). src point has P+D+E or P+E (Plan §7 "Struktura w źródle") → problem + effect:
- after label: problem in `{P}…{/P}`; end: effect + metric answering problem in `{E}…{/E}`.
- fits → actions between, plain: problem → actions → effect. Short of space → shorten actions first, drop if needed.
- punctuation: problem, actions, effect = separate sentences; each starts capital (also first after label), ends period; ✗ semicolon/comma between; also for actions+effect, problem+effect.
- src bold (3.6) kept in every segment, also inside `{P}`/`{E}`.
- src point with actions only: no `{P}`/`{E}`, punctuation unchanged.
- problem/effect never dropped: length limits or lack of space ≠ reason; shortening allowed, key content + meaning stay.
- pairing problem↔effect from src; ✗ new pairings; ✗ problem for point w/o one in src.
- problem = noun phrase, capital start, exempt from 3.5 sentence-start rule; actions + effect subject to it.
Format (not content): PL `Etykieta: {P}Ręczne zestawianie raportów z czterech zespołów.{/P} Projekt i automatyzacja raportowania. {E}Skrócenie przygotowania raportu z 3 dni do 4 godzin.{/E}` · EN `Label: {P}Manual consolidation of reports from four teams.{/P} Designed and automated the reporting. {E}Cut report preparation from 3 days to 4 hours.{/E}`
Main-position split; placement = Plan §7 "Miejsce":
- GŁ "Main Achievements and Projects" (PL "Główne osiągnięcia i projekty"): `### GŁ` row, blocks below; each project/achievement = own bullet `Name:` + description (3.5, PAE) + result + metric.
- IN "Inne zadania" (EN "Other Responsibilities"): one line `ID+ID+… | Label: task · task` (tasks in order of IDs), ≤~5, same grammatical form. Only exception to one-bullet-one-thing.
One sub-section left (Plan "Podział: nie", or rank cuts emptied other) → no `###` rows; position = flat bullets; leftover IN = plain bullet with label. Earlier roles: no split.
Other:
- Authorship: EN verb ("Architected and delivered…", "Acted as…", "Established as…"), PL noun ("Projekt i wdrożenie…", "Rola doradcy…"); ✗ pronoun. Advisory/coordinating role named plainly, ✗ hidden under "cooperation".
- ATS phrases: §3.7.
- Last bullet of main position (technical roles), after both split parts, ID `<P-ID>.TECH`: "Technologies" (other roles: "Tools & Methods"), stack only; items = tag strings verbatim (tech in both or neither). Practices (testing, deployment…) = own bullets.
### 3.5 Language, style, names
Language: ALL text (also HEADINGS) in Plan §0 "Język CV" (= offer language, always); one language, ✗ second version. Candidate-set wording: carry over, facts unchanged (shortening ok). src in other language: rewrite natively, ✗ word-for-word, ✗ calques. Exceptions: (a) role tag (src titles as in src, offer title as in offer); (b) technical terms/proper names written in English in src; (c) original course titles.
Sentence style (summary, KA, bullets, all descriptions): factual, telegraphic, ✗ colloquial; starts with action word; ✗ personal pronouns/1st person; ✗ infinitives.
- EN: verb; Past Simple for completed duties/achievements (also in ongoing role or WIP project); present base form (no "to") for ongoing duties; ✗ tense mixing in a bullet. ✗ "I installed robots." ✗ "To install robots." ✓ "Installed robots." ✓ "Install equipment at client sites." (ongoing)
- PL: verbal noun/noun phrase ("projekt i budowa…", "rozwój i utrzymanie…", "prowadzenie…", "współpraca z…", "opracowanie…", "wdrożenie…"); ✗ 1st person, ✗ infinitives, ✗ impersonal -ano/-ono. ✗ "Instalowałem roboty." ✗ "Instalować roboty." ✗ "Zainstalowano roboty." ✓ "Instalacja robotów u klienta." Tense rule only for subordinate clauses describing system/model/other person ("system, który rejestrował zmiany"), tense matching role.
- Enumerations in a point: parallel structure. Summary opens with offer title + years (noun). Style exceptions: Label colon, `{P}` problem phrase.
- Characters: allowed `▸ • · –` (date ranges, "Title – Company"); `—` only as KA separator. `→` ✗ → "from X to Y"/"od X do Y", "POC to MVP"/"POC do MVP". Running text: comma/colon/semicolon, ✗ em dash. ✗ emoji.
Abbreviations, names, numbers:
1. ✗ expanding abbreviations (ML, API, SQL, UML, MVP, POC stay); expand only if src expands. ✗ describing apps/files/duties with abbreviations needing expansion: describe function in own words.
2. App/system proper names untranslated; foreign-language CV: add minimal function ("Name (application for <function>)").
3. Institutions, events, awards, positions, titles, degrees: exactly as src gives them in the CV language (PL CV from PL src, EN CV from EN src); ✗ hybrids, ✗ own translations; ✗ asking/deciding. No equivalent in the CV language → keep the src name of the other language untranslated, note in report.
4. Technical terms: wording from src of that language (PL CV: terms written in English in src stay English, in Polish stay Polish); consistent; ✗ mixing EN/PL forms of one term; ✗ calques.
5. Legal forms (S.A., sp. z o.o.) as src, identical everywhere.
6. Thousands: EN comma (10,000; 1,200%); PL non-breaking space U+00A0 from 5 digits (10 000), 4 digits no separator (1200). Date ranges no spaces (09.2016–04.2026).
7. Durations/approximations: one wording per quantity (✗ "około 10 lat" + "~10 lat").
8. Job-title case: EN Title Case; PL first-letter capital only (except employer-granted official title, as company writes it).
### 3.6 Bold
Scope: summary, KA, bullets, earlier-roles lines, personal projects. From src only.
1. Bold only fragments bold in src. ✗ own bold, also single numbers/metrics not bold in src.
2. Shortened/rephrased bold fragment: bold its equivalent, same as src, no more/less.
3. Not bold in src → not bold, also when moved.
4. Structural bold (section headings, position titles, Label, group rows, tag-group labels, `Title – Company (years):` part of earlier-roles lines) is added by assembly: ✗ mark it.

### 3.7 ATS phrases (Plan §8)
Rows W/O/N/Z with coverage pełne/częściowe, in ID order. ATS is checked on plain text only: the content blocks of `<file>.handoff.txt` (markup tokens removed), ✗ HTML. Presence by code (`re`, case-insensitive; PL: also inflected form of the same words) over summary, pills, KA, tags, bullets, earlier roles, projects, sidebar. Scored = phrase present ≥1× (not sentences, not frequency): a phrase inside an existing sentence or as a tag counts fully. The header role tag does not count as presence. T1 (offer title) is counted only in the Summary, so a missing title lowers the score instead of hiding.
1. Phrase already in text ≥1× → done: ✗ edit, ✗ second occurrence.
2. Missing → target element: Plan §8 "Umieszczenie" (several places → first one), else element of "Dowód" (src ID) present in text, else closest element in text whose true content has the phrase's meaning (same action/tool/concept). None in text (cut by rank) → row stays missing, report.
3. In the target replace the matching word/phrase with the "Zapis dosłowny" form (offer's literal term), only if meaning is identical; proper names, institutions, titles stay as src. Facts, metrics, bold (3.6) unchanged. ONCE per phrase in the whole text (once is enough for the score): ✗ same phrase in another place; ✗ new sentence; ✗ keyword list.
4. Coverage częściowe: marker (§1) stays.
5. Score = present / rows W+O (coverage ≠ brak); only Plan §8 phrases are scored (the offer's literal wording from the Map). <90%: rows still missing by steps 1–3 first; still <90%: put each still-missing Plan §8 phrase (true, in src) as a tag in its thematic group, or into an existing sentence of summary/bullet whose true content has its meaning (✗ new sentence, ✗ second occurrence); skills/concepts literally as in offer if faithful equivalent (proper names, institutions, titles stay as src); each addition beyond Plan "Umieszczenie" → `Odchylenia`. ✗ phrases outside Plan §8 (not scored), ✗ anything outside src or phrases candidate couldn't defend in interview.
6. Result per row → `ATS` (§5.3).

## 4 Self-checks (before return)
1. Final `check` (budget §8) on the returned file: `RESULT` + `LOG` line (§5.3); block sums vs targets and Cmax.
2. ✗ present: personal pronouns/1st person; infinitives in bullets; PL -ano/-ono; emoji; `→`; HTML; placeholders; metrics in summary/pills; bold outside src (3.6); language hybrids in names; duplicate tags; em dash outside KA; semicolon instead of period between problem/actions/effect; unbalanced markup.
3. ✓ present: Plan executed (each row per decision, cuts by rank only, additions per §2.7 only, nothing outside Plan); all professional roles (own entry or block line = src verbatim, 3.4); every src point with problem/effect has `{P}` + `{E}` (+ metric), actions plain, segments period + capital; no problem where src has none (3.4); role tag per Plan §2; Summary's first words = Plan §0 "Stanowisko", checked by code (`re`, case-insensitive); not matched → rewrite the opening sentence before return; KA with metrics, same metrics in bullets (3.2); bullets with "Osiągnięcie" entry (Plan §7) hold problem, effect, metric; "Technologies" line = tags; 5 pills (label + caption); `[H]` only on offer skills candidate has; main positions split GŁ/IN or, with one sub-section left, flat; one bullet = one thing; no role-typical elements outside src; theoretical tech + WIP marked (§1).
4. Consistency: same thing named identically (places, roles, awards); terms, numbers, dates, legal forms, abbreviations as src; overlapping dates explained by form of cooperation; headings match content; title case (3.5); same position type = same layout; order: positions reverse chronological (earlier-roles block last), professional before personal, honors newest first, tags practice before "conceptual"/"theory"; no repetition (same word in sentence, label repeating first word, same channel/result in two experience points).
5. ATS (check on `<file>.handoff.txt` text, ✗ HTML; ✗ edits after step 9): each Plan §8 row with coverage ≠ brak present ≥1×, none placed twice by substitution; score = present / such rows (W+O), into `ATS`. <90% → list missing rows with reason (element cut by rank, no true element). ✗ keyword stuffing: few natural repeats ok; keyword lists ✗. One word dominates → reduce.

## 5 Handoff
### 5.1 Format
Plain text UTF-8; exactly one `@CV` block (CV language, Plan §0). ID = Plan ID (positions P1…, bullets P1.B1…, achievements K1…, courses C1…, awards A1…; earlier-roles line = ID of its Elementy row) · `<P-ID>.TECH` · `ID+ID` = merged IN line. Fields ` | `. Markup only `{P}` `{E}` `**`. `@` line opens block; `##`/`###` = headers inside block.
```
@CV lang=<code>
@HEAD
name: <full name>
role: <Plan §2 role tag, exact>
file: <CV file name w/o extension>
company: <Plan §0 Firma>
contact: <item>  (one line per item, Plan §1 order)
@HEADINGS
<KEY>: <heading text>  (one line per key, all keys: KA, EXP, SKILLS, COURSES, HONORS, LANGUAGES, EDUCATION, GL, IN, EARLIER, PROJECTS)
@SUMMARY
<text>
@PILLS
<1–5> | <label> | <caption>
@KA
<K-ID> | <metric> — <description>  (Plan §4 "Linia KA" order)
@SKILLS
## <group name>
<tag> / <tag> [H]  (one tag per line, Plan §5 order)
@COURSES
<C-ID> | <text>
@HONORS
<A-ID> | <text>
@SIDE
<section name> | <text>  (Plan §6 side sections kept; block omitted if none)
@LANGUAGES
<line>
@EDUCATION
<line>
@EXP
## main <P-ID> | <title> | <company> | <city> | <MM.RRRR–MM.RRRR> | <form/mode>
### GŁ
<ID> | <bullet>
### IN
<ID>+<ID>+… | <Label>: <task> · <task>
<ID> | <TECH or other bullet>
## EARLIER | <year range covering all lines>
<P-ID> | <Title – Company (years)>: <scope>
## PROJECTS
<ID> | <bullet, status in the text>
@END
```
`file:` = Plan §0 "Nazwa pliku", verbatim (set in Stage 2). `company:` = Plan §0 "Firma", verbatim (3B takes the palette from it; the main model reads nothing but the handoff). `###` rows only in main position with Plan "Podział: tak"; flat position = bullets directly under `##`. Missing field → empty. Empty blocks omitted except @HEAD, @HEADINGS, @SUMMARY, @PILLS, @KA, @SKILLS, @EXP.
### 5.2 Counting (znaki)
Rules (implemented by the script, budget §8): count = visible text after first ` | `, markup tokens removed, trimmed; U+00A0 = 1; Label + colon count. KA item = 2 (`▸ `) + text. Tags: `[H]` excluded. Outside budget: position headers, HEADINGS, contact, courses, honors, side sections, languages, education. N = bullet lines in @EXP; bullet block = class of its `##` header (main · EARLIER · PROJECTS). P = PROJECTS present. G = `##` groups in @SKILLS. S, K, Q, Cmax, C, bands, H, GAP = script.
`python3 -I <work dir>/cv_budget.py check <handoff>`: structure (markup balance, @END, missing/unknown blocks, bad lines, forbidden `→`, HTML, emoji, `—` outside @KA) + table Sekcja / Cel / Pasmo / Faktycznie / H / Status + `LOG` line (→ `Pętla`, §5.3) + `GAP` + `RESULT OK` / `OVER_C` / `NOT OK` (exit 0 only for OK).
### 5.3 Report
Written by you to `<file>.log` (UTF-8, first line `@REPORT lang=<code>`); not in handoff. Lines in order:
- `Pętla`: one line per full count (pass 0 = first write, last = returned text) = the `LOG` line printed by `check`, with `p<n>` and `edits = <ID ±znaki, …>` filled in.
- `Budżet`: final S, N, K, Q, G, P, Cmax, C, tags ceiling; Faktycznie per section (summary, pills, KA, tags, main role, earlier roles, projects, Σ main column) vs target + band.
- `Cięcia`: IDs cut by rank (ID, rank, pass).
- `Dodane`: IDs added back (ID, rank, pass).
- `ATS`: per Plan §8 row: ID → already present · placed (element ID) · partial · missing; score %; gaps true data can't cover.
- `Odchylenia`: additions beyond Plan (keywords, §3.7), skipped items (Plan vs truth/form), plan gaps (src elements w/o Plan row), "ponad Cmax", avg <230, passes stopped by 10% rule, bands not reached.
- `Nazwy bez odpowiednika`: names w/o equivalent in one language (3.5).
Reply status line: `<lang> | Σ main column <z> / C <z> (Cmax <z>) | ATS <%> | Odchylenia <n>`.

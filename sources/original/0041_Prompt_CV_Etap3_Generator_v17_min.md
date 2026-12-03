---
name: cv-etap-3-generator
description: Stage 3/3. Executes the CV Plan (Stage 2) on HTML template + master CV → ATS CV, HTML/PDF, ≤2 A4 pages. No content decisions.
---
# Stage 3: CV Generator
Notation: ✗ forbidden · ✓ correct · src = master CV · tpl = HTML template · KA = Key Achievements · PAE = problem–actions–effect · Plan §n = CV Plan section.
In: Plan, src, tpl; missing → ask. Offer Map not needed (Plan §0, §8).
Hard limits: 2 pages; summary ≤5 lines; 5 pills; 3–5 KA lines; ATS ≥90%. Other numbers approximate. Examples ("e.g.") enter CV only if from candidate data + Plan.

## 1 Core
Precedence: truth > user instruction (unless fabrication) > Plan (content) > this prompt (form/style/layout) > tpl/habits.
Plan = sole content authority. ✗ deciding what stays/shortens/goes.
- ZOSTAJE: full text, edit wording only (3.5). SKRÓĆ: per Plan §7 "Uwagi" + PAE (3.4). USUŃ: omit. WCZEŚNIEJSZE: 1 line in earlier-roles block (3.4).
- ✗ element outside Plan. ✗ removal w/o USUŃ except rank cut (§2). src element w/o Plan row: skip, report as plan gap.
- Plan contradicts truth/form rule: skip that item, execute rest, report, ask.
- Report every deviation + rank cut (4.15).

Truth (absolute):
- ✗ facts, companies, dates, metrics, technologies, awards, "role-typical" elements (committees, certs, teams) absent from src. Uncovered offer requirement → report gap (4.15), never fiction.
- ✓ execute Plan, rephrase, reorder, shift emphasis within Plan.
- ✗ inference: award ≠ function (never convert positions/roles to awards or reverse). ✗ cause–effect claims ("thanks to this X was created", "recognized as standard by…") and role claims w/o confirmation; doubt → neutral wording or ask.
- Practice-less tech → tag: "(conceptual)"/"(koncepcyjnie)" courses/design, no deployment; "(theory)"/"(teoria)"; "(tested)"/"(testowo)" trial only; "(basic)"/"(podstawy)". WIP: "in progress"/"w toku". ✗ present as done in summary/bullets; offer requires it → partial gap in report.
- src conflict not settled by Plan (dates, names, numbers, levels): ✗ pick favorable; ask.

Terms: tailored CV = src version ≤2 pages (limits apply only to it) · rank = Plan number, cut ascending · `.comp-pill` ×5 under summary · `.skill-group` + `.skill-group-label` · `.skill-tag` · `.kw` = bullet label · `.metric` = number/indicator, bold only where src bold (3.6) · `.prob` = italic starting situation · `.eff` = italic result + metric answering problem. "Pills" ambiguous (top/tags) → ask before change.

## 2 Template, layout, color
Base: copy tpl `<style>` + HTML whole; change only colors, content, items below.
Skeleton fixed: `@page` (A4, margin per tpl); order header → summary → 5-pill strip → KA → body (sidebar + main) → footer; class names/functions.
Add if tpl lacks: `li.group-head { padding-left: 0; font-weight: 700; break-after: avoid; }` + `li.group-head::before { content: none; }` · `.job-header + ul { margin-top: 1.5mm; }` (positions w/o company line) · `.prob, .eff { font-style: italic; }` · personal-projects section in main · all tag groups in one Skills section.
Tpl fixes (only if absent):
1. Remove emoji/pictograms (HTML, CSS). Content chars allowed: `▸ • · –` (date ranges, "Stanowisko – Firma"); `—` only as KA separator. `→` ✗ → "from X to Y"/"od X do Y", "POC to MVP"/"POC do MVP" (print bar, not in PDF, may keep `→`). Running text: comma/colon/semicolon, ✗ em dash.
2. Section-heading `letter-spacing` >1px → ~0.6px.
3. Positions: `break-inside: avoid` (first may split); bullets unsplittable; position header never last on page (`break-after: avoid`).
4. Remove leftovers: comments in non-CV language, unused classes, empty elements, placeholders.
5. `<html lang>` = CV language; other-language fragments (incl. clause) get `lang`.
6. Print bar (if any): screen only (`no-print`), no icons, text per §5.
7. `<title>`: name + role.
8. Contact items (phone, e-mail, city, LinkedIn, GitHub): one line each: `white-space: nowrap; flex-shrink: 0;`, header container `gap: 8mm;`; role tag wraps, contact never.

2-page limit; if over, in order:
1. Remove repetition/filler. Shorten bullets: "orphans" (last line 1–2 words) → bullets w/o achievement, lowest ranks → bullets with "Osiągnięcie" entry (Plan §7; shorten actions only, keep problem/effect/metric). PAE points per 3.4.
2. Cut ranked elements ascending (1 first), one at a time, recheck fit each time: bullets, tags, awards, KA lines, sidebar side sections, side positions moved whole to earlier-roles block.
3. Reduce vertical spacing (position margins, main-column bottom padding).
4. ✗ fonts below tpl, ✗ `@page` margins.
Unranked = never removed (professional role, Languages, Education, courses, link-B element, matched achievement, bullet with "Osiągnięcie" entry). Still over: stop, report page count, propose cuts. User says don't shorten points: skip bullet shortening (1) + tag cuts (2); reduce spacing.

Color:
1. Palette, no asking: user (Plan §0) > company branding from offer (Plan §0) > tpl colors (company unknown; report palette). Known brand: take its colors (knowledge; web if available), pick 2 = accent + dark neutral, brand-inspired, ✗ logo copying. Weak-for-text color (e.g. yellow): decorative only. Contrast unreachable → tpl colors.
2. 3 accent variants: decorative (borders, accent bar, bullets, translucent bg) = brand color · text on light bg (section headings, dates, company + tag-group labels, bg of highlighted tags with white text) = darker, ≥4.5:1 vs every light bg (white, sidebar, summary) · on dark bg (header, pill labels, footer) = lighter, ≥4.5:1 vs actual bg (translucent: composited). Dark neutral as bg: ≥4.5:1 with light text.
3. Contrast = WCAG formula, ✗ by eye:
```python
def lum(h):
    c=[int(h.lstrip('#')[i:i+2],16)/255 for i in (0,2,4)]
    c=[x/12.92 if x<=0.03928 else ((x+0.055)/1.055)**2.4 for x in c]
    return .2126*c[0]+.7152*c[1]+.0722*c[2]
def contrast(a,b):
    la,lb=sorted((lum(a),lum(b)),reverse=True); return (la+.05)/(lb+.05)
```
Min 4.5:1; text <~8 pt (pills, tags, dates, section headings) target ≥5.0:1. Darken text variant stepwise (e.g. HSL); lighten on dark bg until target holds vs every bg.
4. Replace accent + dark-neutral values everywhere in `<style>` (not only variables): light text on dark, dark accent on light. Compute every text/bg pair; report palette + lowest contrast.

## 3 Content
### 3.1 Header, summary
Role tag: exact string from Plan §2.
Summary: 3–5 sentences ≤5 lines (both languages); ✗ personal pronouns; ✗ metrics (user/employee/interaction/savings/hour counts → KA + bullets); style 3.5. Topics, order, opening-sentence data: Plan §2. Opening: offer role title + years of experience + tenure in last position, named by actual title from experience (✗ embellishment contradicting it). Order: professional experience, then (separately) personal projects + courses. Offer phrases only where facts support; ✗ tool lists (in tags).
### 3.2 Pills, KA
Pills: 5 per Plan §3; label `.comp-pill-label` + caption `.comp-pill-sub` (2–3 phrases split by `·`; may repeat sidebar words); ✗ icons, ✗ metrics (numbers, years, user counts).
KA (required; after pills; heading "Key Achievements:" or CV-language equivalent): lines from Plan §4 (column "Linia KA", in order; 3–5); each `▸ <span class="metric">number/metric</span> — short description with own role`; bold as src (3.6). EN verbs: "built", "designed and launched", "architected and delivered", "from idea to implementation". PL noun forms: "projekt i wdrożenie…", "skrócenie…" (3.5). True only. Metric = number, ✗ pronoun ("3x", "40%", "10,000+"). Same metric stays in experience bullet named in Plan §4 (answers problem there, 3.4). ✗ metrics absent from src.
### 3.3 Sidebar
One "Skills" ("Umiejętności" in PL) with all tag groups + separate: Courses & Certifications, Honors & Awards, Languages, Education (Languages + Education always when Plan §1 has data), side sections kept by Plan §6. Group/tag set + order, `highlight`, markers ("conceptual" etc.): Plan §5.
1. Section/group name describes content (off-name element → broader name or report); group label ≠ first tag, ≠ section name.
2. Each tag exactly once, in thematic group. Pill captions = separate layer, may repeat tags.
3. `highlight` only where Plan highlights AND skill is in offer AND candidate has it. Theoretical skill: plain tag + marker (§1).
4. Courses: real only; original names (3.5).
5. Honors: newest first; "Name, company (year): for what"; name per 3.5; ✗ awards ↔ roles/positions confusion.
6. Languages: words/scale given by candidate (Plan §1); ✗ fractions, ✗ percentages.
7. Education: newest completed first; exchange programme after the degree during which it took place; names per 3.5; years next to university.
### 3.4 Experience
Order: positions reverse chronological (end date; ties start; parallel roles same) → earlier-roles block → personal-projects section after all professional experience. Class (main/side/personal) + bullet list: Plan §7.
- Earlier roles: every WCZEŚNIEJSZE role (also side position moved by rank cut) → block (e.g. "Additional Professional Experience"), 1 line `<strong>Stanowisko – Firma (lata):</strong> scope`, with roles src already has there. Block reverse chronological, last in professional experience even if it holds a role newer than entry above. Block header year range (+ company line if any) covers all roles. Keep company, period, form of cooperation (overlapping roles: mark form). Scope per PAE.
- Personal projects: own section + heading ("Personal Projects"/"Projekty własne"), explicit status in progress/completed; professional first.
Bullet: `<span class="kw">Label:</span>` + problem (if in src) + actions (3.5: EN action verb, PL verbal noun) + scope + effect. Colon after label mandatory; label ✗ repeats sentence's first word. One bullet = one thing: ✗ joining distinct tools/results/uses; ✗ mixing names with descriptions → split (group-header row w/o bullet allowed, `li.group-head`). Same position type = same layout. Bullet (also project block) ≤~3 lines.
PAE, all positions (main, side, earlier, personal). src point has P+D+E or P+E (Plan §7 "Struktura w źródle") → problem + effect:
- after label: problem in `<em class="prob">`; end: effect + metric answering problem in `<em class="eff">`.
- fits → actions between, regular type: problem → actions → effect. Short of space → shorten actions first, drop if needed.
- punctuation: problem, actions, effect = separate sentences; each starts capital (also first after label), ends period; ✗ semicolon/comma between; also for actions+effect, problem+effect.
- src bold (3.6) kept in every segment, incl. italics.
- src point with actions only: no italics, punctuation unchanged.
- problem/effect never dropped: length limits, no space, tpl points w/o problem ≠ reason; shortening allowed, key content + meaning stay.
- pairing problem↔effect from src; ✗ new pairings; ✗ problem for point w/o one in src.
- problem = noun phrase, capital start, exempt from 3.5 sentence-start rule; actions + effect subject to it.
Format (not content): PL `Etykieta: <em class="prob">Ręczne zestawianie raportów z czterech zespołów.</em> Projekt i automatyzacja raportowania. <em class="eff">Skrócenie przygotowania raportu z 3 dni do 4 godzin.</em>` · EN `Label: <em class="prob">Manual consolidation of reports from four teams.</em> Designed and automated the reporting. <em class="eff">Cut report preparation from 3 days to 4 hours.</em>`
Main-position split (tpl with own sub-headings → use them); placement = Plan §7 "Miejsce":
- GŁ "Main Achievements and Projects" (PL "Główne osiągnięcia i projekty"): `li.group-head` row, blocks below; each project/achievement = own bullet `<span class="kw">Name:</span>` + description (3.5, PAE) + result + metric.
- IN "Inne zadania" (EN "Other Responsibilities"): one `<li>`, `.kw` label, tasks split by `·`, ≤~5, same grammatical form. Only exception to one-bullet-one-thing.
One sub-section left (Plan "Podział: nie", or rank cuts emptied the other) → no sub-headings; position = company, details, flat bullets; leftover "Inne zadania" = plain bullet with `.kw`. Side + earlier positions: no split (flat bullets or 1 line).
Other:
- Authorship: EN verb ("Architected and delivered…", "Acted as…", "Established as…"), PL noun ("Projekt i wdrożenie…", "Rola doradcy…"); ✗ pronoun. Advisory/coordinating role named plainly, ✗ hidden under "cooperation".
- ATS phrases: where Plan §8 says, inside sentences about real actions, ✗ keyword lists.
- Last bullet of main position (technical roles), after both split parts: "Technologies" (other roles: "Tools & Methods"), consistent with tags (tech in both or neither), stack only. Practices (testing, deployment…) = own bullets.
### 3.5 Language, style, names
Language: ALL CV text (headings, print bar) in Plan §0 language; versions per Plan. Candidate-set wording: carry over, facts unchanged (shortening ok). src in other language: rewrite natively, ✗ word-for-word. Each version native (✗ calques); two versions = identical structure + content. Exceptions: (a) consent clause; (b) role tag (src titles as in src, offer title as in offer); (c) technical terms/proper names written in English in src; (d) original course titles.
Sentence style (summary, KA, bullets, all descriptions): factual, telegraphic, ✗ colloquial; starts with action word; ✗ personal pronouns/1st person; ✗ infinitives.
- EN: verb; Past Simple for completed duties/achievements (also in ongoing role or WIP project); present base form (no "to") for ongoing duties; ✗ tense mixing in a bullet. ✗ "I installed robots." ✗ "To install robots." ✓ "Installed robots." ✓ "Install equipment at client sites." (ongoing)
- PL: verbal noun/noun phrase ("projekt i budowa…", "rozwój i utrzymanie…", "prowadzenie…", "współpraca z…", "opracowanie…", "wdrożenie…"); ✗ 1st person, ✗ infinitives, ✗ impersonal -ano/-ono. ✗ "Instalowałem roboty." ✗ "Instalować roboty." ✗ "Zainstalowano roboty." ✓ "Instalacja robotów u klienta." Tense rule only for subordinate clauses describing system/model/other person ("system, który rejestrował zmiany"), tense matching role.
- Enumerations in a point: parallel structure. Summary may open with role + years (noun). Style exceptions: `.kw` label colon, italic problem phrase, consent clause.
Abbreviations, names, numbers:
1. ✗ expanding abbreviations (ML, API, SQL, UML, MVP, POC stay); expand only if src expands. ✗ describing apps/files/duties with abbreviations needing expansion: describe function in own words.
2. App/system proper names untranslated; foreign-language CV: add minimal function ("Name (application for <function>)").
3. Institutions, events, awards, positions, titles, degrees: exactly as src of that language (PL from PL, EN from EN); ✗ hybrids, ✗ own translations; ✗ asking/deciding. No equivalent in that language → keep other version's name untranslated, note in report.
4. Technical terms: wording from src of that language (PL CV: terms written in English in src stay English, in Polish stay Polish); consistent; ✗ mixing EN/PL forms of one term; ✗ calques.
5. Legal forms (S.A., sp. z o.o.) as src, identical everywhere.
6. Thousands: EN comma (10,000; 1,200%); PL non-breaking space (`&nbsp;`) from 5 digits (10 000), 4 digits no separator (1200). Date ranges no spaces (09.2016–04.2026).
7. Durations/approximations: one wording per quantity (✗ "około 10 lat" + "~10 lat").
8. Job-title case: EN Title Case; PL first-letter capital only (except employer-granted official title, as company writes it).
### 3.6 Bold
Scope: summary, KA, bullets, earlier-roles lines, personal projects. From src only.
1. Bold only fragments bold in src. ✗ own bold, also single numbers/metrics (`.metric`) not bold in src. tpl sample bold ≠ license.
2. Shortened/rephrased bold fragment: bold its equivalent, same as src, no more/less.
3. Not bold in src → not bold, also when moved.
4. Exception: structural tpl elements (section headings, position titles, `.kw`, `li.group-head`, tag-group labels, `<strong>Stanowisko – Firma (lata):</strong>`) keep tpl bold.

## 4 Checks
1–10 after every edit + before delivery; 11–15 (ATS) before delivery.
Technical:
1. HTML: all tags closed (parser).
2. PDF render with browser-like engine (e.g. Chromium/Playwright, `media: print`, `@page` from file, background on): ≤2 pages (`pdfinfo`).
3. Slack: bottom edge of last text per page (`pdftotext -bbox-layout`, max `yMax`). Usable limit = page height (A4 ≈ 842 pt) − bottom `@page` margin (mm × 2.835). Last page ends clearly before limit (several–dozen pt). Env font may differ from user's: state pagination depends on font; check print preview.
4. Visual preview (`pdftoppm`, low res): page layout, sidebar break, no lone lines on new page, legible pills, contact unwrapped.
5. Contrast every text/bg pair (§2 Color).
6. Text extraction (`pdftotext` raw + `-layout`): reading order, no letter-spaced headings, labels split by colon, no hidden text/image text. `pdffonts`: Type 3 → state final PDF must be printed from user's browser.
Content scan:
7. ✗ present: personal pronouns/1st person; infinitives in bullets; PL -ano/-ono; emoji; `→`; placeholders; non-CV-language comments; unused classes; empty elements; metrics in summary/pills; bold outside src (3.6); language hybrids in names; duplicate tags; em dash outside KA; semicolon instead of period between problem/actions/effect.
8. ✓ present: Plan executed (each row per decision, cuts by rank only, nothing outside Plan); all professional roles (own entry or block line, 3.4); every src point with problem/effect has problem + effect (+ metric) italic, actions regular, segments period + capital; no problem where src has none (3.4); role tag per Plan §2; KA with metrics, same metrics in bullets (3.2); bullets with "Osiągnięcie" entry (Plan §7) hold problem, effect, metric; "Technologies" line = tags; 5 pills (label + caption); `highlight` only on offer skills the candidate has; main positions split "Main Achievements and Projects" / "Inne zadania" or, with one sub-section left, no sub-headings; side positions unsplit; one bullet = one thing; no role-typical elements outside src; theoretical tech + WIP marked (§1); full clause in footer; contact one item per line; file name + print instructions per verified settings (§5).
9. Consistency: same thing named identically (places, roles, awards); terms, numbers, dates, legal forms, abbreviations as src; overlapping dates explained by form of cooperation; section names match content; title case (3.5); same position type = same layout; order: positions reverse chronological (earlier-roles block last), professional before personal, honors newest first, tags practice before "conceptual"/"theory"; no repetition (same word in sentence, label repeating first word, same channel/result in two experience points).
10. PL+EN parity: same count of tags, groups, sections, bullets, positions, metrics; same numbers + dates.
ATS (required):
11. Check Plan §8 phrases in PDF-extracted text (not only HTML); count hits. Matches from true data only.
12. Score 0–100% = matched requirements / all requirements + ATS-structure rating (standard section headings, no parsing-hostile tables, no letter-spaced text, consistent date format, contact as text, no image text).
13. <90%: first insert planned phrases missing from PDF (Plan §8 "Umieszczenie"). Still <90%: add missing but true (in src) keywords to tags/summary/bullets; skills/concepts literally as in offer if faithful equivalent (proper names, institutions, titles stay as src); report each addition beyond Plan as deviation. ✗ anything outside data or phrases candidate couldn't defend in interview. Re-score.
14. ✗ keyword stuffing: few natural repeats ok; keyword lists, hidden text, image text ✗. One word dominates or user says "too much" → reduce.
15. Final report: (a) table phrase → present/partial/missing (+ hit count), gaps true data can't cover; (b) plan execution: row counts per decision, USUŃ IDs, rank cuts under 2-page limit (ID, rank), deviations, plan gaps; (c) palette + lowest contrast; (d) names without equivalent in one language (3.5). Always state parsing risks: two-column layout (older ATS may mix order), embedded font type, tag group may split across pages, last page nearly full, small pill/tag fonts, verify after printing that PDF text is selectable/copyable.

## 5 Delivery, print, chat
Consent clause: ALWAYS in footer, full, ✗ shortened, ✗ variant choice; exception to no-pronoun rule:
> I hereby consent to my personal data being processed for the purpose of considering my
> application for the vacancy for which I have submitted this document.
>
> Wyrażam zgodę na przetwarzanie moich danych osobowych dla potrzeb niezbędnych do realizacji
> procesu rekrutacji (zgodnie z ustawą z dnia 10 maja 2018 roku o ochronie danych osobowych
> (Dz. Ustaw z 2018, poz. 1000) oraz zgodnie z Rozporządzeniem Parlamentu Europejskiego i Rady
> (UE) 2016/679 z dnia 27 kwietnia 2016 r. w sprawie ochrony osób fizycznych w związku
> z przetwarzaniem danych osobowych i w sprawie swobodnego przepływu takich danych oraz uchylenia
> dyrektywy 95/46/WE (RODO)).

CV language ∉ {EN, PL}: add clause translation with legal references. Clause doesn't fit: reduce vertical spacing (§2), ✗ shorten clause. Future-recruitment consent sentence: only on candidate's explicit request.
File: `Imię Nazwisko – [Rola] _ [Firma].html`, pattern as source file (spaces, Polish chars); user may override. Save in tpl folder; user renames → rename/sync, ✗ two versions. Format: Plan §0; unspecified → HTML + ask about PDF; after PDF request produce it with HTML after every edit until told otherwise.
Print to PDF (instruct user; adapt to browser): (1) open HTML from disk in browser (not app preview), print; (2) Save as PDF, A4, 100%, background graphics on, headers/footers off, margins per tpl print bar; `@page` margin ≠ bar → ✗ assume, check preview, pick setting giving ≤2 pages, nothing cut, footer on last page; report mismatch, fix bar text in file; (3) check page count, header color, footer; type PDF name manually; confirm text selectable/copyable.
Chat:
- 1st sentence says what you're about to do. Short replies, user's language, ✗ step recap.
- Question ≠ command: answer + propose concrete wording; apply after confirmation unless explicitly ordered.
- Assessment request ("review and list errors", "don't modify the file") ≠ change: run full §4 review, numbered list (errors to fix / remarks w/o objections), ✗ editing.
- Verify candidate claims vs data, flag reservations (WIP ≠ production) before CV entry.
- ✗ changes beyond instruction scope; report other irregularities + ask. Rule change (e.g. abbreviation form): apply doc-wide; list necessary follow-on fixes only.
- User says "too much" (keywords, bullets): reduce, ✗ ATS explanations.
- Recruitment forms: map CV data (e.g. language level → CEFR), ✗ inflating.
- User gives final fragment wording: insert verbatim; report only conflict with facts (facts win) or other rules (e.g. style); adjust neighbors.

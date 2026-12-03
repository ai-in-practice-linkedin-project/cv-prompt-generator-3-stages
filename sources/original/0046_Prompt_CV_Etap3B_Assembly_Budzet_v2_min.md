---
name: cv-etap-3b-assembly-budzet
description: Stage 3B (main model). Handoff (3A) + HTML template → CV HTML. Palette (company brand, else template), inserts text as is, verifies HTML = handoff by script, delivers HTML + `.log`; no render, no page count, no questions.
---
# Stage 3B: CV Assembly
Notation: ✗ forbidden · tpl = HTML template · handoff = 3A output file · Plan §n = CV Plan section.
In: handoff path, tpl (the template in the CV language `<lang>`), work dir (all from the subagent's reply). Reads only this prompt, the handoff and tpl; a file already held in this run is not read again. Step trace: before each numbered step of this prompt and after each script run, append one line `HH:MM:SS | <stage> | <step>` (time from `date +%H:%M:%S`; script run: command + its `RESULT` line) to `<work dir>/kroki.log`; ✗ rewriting earlier lines.
Scope: tpl stays in main model; ✗ tpl to subagent. 3B ✗ opens Plan, Map, `.log`, offer, master CV. ✗ questions to user.
Trust Writer: ✗ render, ✗ page count, ✗ layout checks, ✗ edit or cut text; markup conversion only (§3). Only computations: palette contrast (§2) and HTML = handoff verification (§4).

## 1 Flow
1. Read handoff.
2. Palette (§2): applied to tpl `<style>`.
3. Insert (§3): one HTML.
4. Verify (§4): script compares HTML with handoff → differences shown → HTML fixed → rechecked.
5. Deliver (§5): HTML + its `.log`.
After delivery, on user request: user wording → insert verbatim in HTML · form/style/layout → edit HTML only (content change → skill step 2). §4 runs only after §3 (after user edits HTML ≠ handoff by design).

## 2 Color
1. Palette per CV: company branding from offer (company: `@HEAD company:`) > tpl colors (company unknown; report palette). Known brand: take its colors (knowledge; web if available), pick 2 = accent + dark neutral, brand-inspired, ✗ logo copying. Weak-for-text color (e.g. yellow): decorative only. Contrast unreachable → tpl colors.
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

## 3 Insertion
Copy tpl whole (`<style>` + HTML); change only colors (§2) and content; ✗ fonts, margins, layout. Every tpl sample/placeholder item replaced or removed; `.job` cloned per position.
CSS added only if tpl lacks: `li.group-head { padding-left: 0; font-weight: 700; break-after: avoid; }` + `li.group-head::before { content: none; }` · `.job-header + ul { margin-top: 1.5mm; }` · `.prob, .eff { font-style: italic; }`. Section missing in tpl (personal projects, earlier-roles block, side sections) → add in tpl style; all tag groups in one Skills section.
Slots:
- Header: name, role tag, contact items (one element per item) from `@HEAD` (`file:` = file name only; `company:` = palette only, not in the HTML).
- Summary · 5 pills (`.comp-pill` > `.comp-pill-label` + `.comp-pill-sub`).
- KA: heading + lines `▸ <span class="metric">metric</span> — description`, split at first ` — `; metric bold only if `**` in handoff.
- Sidebar: Skills (`.skill-group` > `.skill-group-label` + `.skill-tag`; `[H]` → `highlight`) · Courses & Certifications · Honors & Awards · side sections · Languages · Education.
- Main: positions (`.job`: header fields + bullets) · earlier-roles block · personal projects.
- Footer: consent clause (§5).
Markup: Label (text to first colon of bullet) → `<span class="kw">Label:</span>` · `{P}…{/P}` → `<em class="prob">…</em>` · `{E}…{/E}` → `<em class="eff">…</em>` · `**x**` → `<strong>x</strong>` · `### GŁ`/`### IN` row → `<li class="group-head">` with HEADINGS text (tpl's own sub-headings if present) · merged IN line = one `<li>` · earlier-roles line: text before first colon → `<strong>…:</strong>` · escape `& < >`; U+00A0 stays.
Headings: tpl heading stays (tpl is in the CV language); HEADINGS text only for sections tpl lacks.
`<html lang>` = CV language (`@CV lang`); other-language fragments (incl. clause) get `lang`. `<title>`: name + role.
Text as is: ✗ rewording, dropping, reordering, adding.

## 4 Verification (handoff → HTML, by script)
No trust: omitted or changed words, U+00A0 turned into a plain space, wrong nesting are possible. After §3 compare by script, ✗ by eye.
1. Save the code block below as `cv_verify.py` in the work dir (✗ edit it); run `python3 -I <work dir>/cv_verify.py <handoff> <html>`.
2. Script checks: tag nesting · every handoff text (summary, pills, KA, tags, courses, honors, side sections, languages, education, position header fields, bullets, earlier-roles lines, projects, both clause texts) present in the HTML exactly, each used once (words, punctuation, U+00A0 vs plain space) · order inside each block · markup mapping (`{P}` → `em.prob`, `{E}` → `em.eff`, `**` → `strong`, Label → `span.kw`, KA metric → `span.metric`, earlier-roles prefix → `strong`) · `<html lang>`, `<title>` · EXTRA = HTML text not from handoff (tpl samples, placeholders, headings in the wrong language; HEADINGS, side-section names and symbols are skipped).
3. Output: one entry per difference (expected vs HTML, U+00A0 shown as `<NBSP>`) + `RESULT OK` / `RESULT <n> DIFFS`; exit 0 only for OK.
4. Differences → fix the HTML to the handoff text exactly (edit HTML only; ✗ change handoff, ✗ reword; EXTRA = sample, placeholder or wrong-language text → remove or replace with the handoff content; a structural tpl label in the CV language (e.g. its own section headings) may stay; the added clause translation (CV language ∉ {EN, PL}) is expected EXTRA), rerun; max 3 rounds. Still differences → deliver anyway and list them in the relay.
5. Counts n0 (first run) and n1 (last run) → log line (§5).
```python
# cv_verify.py (3B §4). Stdlib only. Run: python3 -I cv_verify.py <handoff> <cv.html>
import re,sys,difflib
from collections import Counter
from html.parser import HTMLParser
NB=' '
CL_EN="I hereby consent to my personal data being processed for the purpose of considering my application for the vacancy for which I have submitted this document."
CL_PL="Wyrażam zgodę na przetwarzanie moich danych osobowych dla potrzeb niezbędnych do realizacji procesu rekrutacji (zgodnie z ustawą z dnia 10 maja 2018 roku o ochronie danych osobowych (Dz. Ustaw z 2018, poz. 1000) oraz zgodnie z Rozporządzeniem Parlamentu Europejskiego i Rady (UE) 2016/679 z dnia 27 kwietnia 2016 r. w sprawie ochrony osób fizycznych w związku z przetwarzaniem danych osobowych i w sprawie swobodnego przepływu takich danych oraz uchylenia dyrektywy 95/46/WE (RODO))."
VOID=set('area base br col embed hr img input link meta source track wbr'.split())
OPT=set('li p td th tr dd dt option thead tbody tfoot colgroup html body'.split())
BLK=set('address article aside blockquote body br dd div dl dt figure footer h1 h2 h3 h4 h5 h6 header hr li main nav ol p section table tbody td th thead tr ul'.split())
CAP={('em','prob'):'prob',('em','eff'):'eff',('span','kw'):'kw',('span','metric'):'metric'}
ws=lambda s:re.sub(r'[ \t\r\n\f]+',' ',s).strip(' ')
esc=lambda s:s.replace(NB,'<NBSP>')
mk=lambda s:re.sub(r'\{/?[PE]\}|\*\*','',s)
body=lambda l:l.split('|',1)[1] if '|' in l else l
class Pr(HTMLParser):
    def __init__(s):
        super().__init__(convert_charrefs=True);s.st=[];s.err=[];s.L=[];s.buf=[];s.skip=0;s.lang=None;s.title='';s.it=0;s.cap=[]
        s.got={k:[] for k in('prob','eff','kw','metric','strong')}
    def fl(s):
        t=ws(''.join(s.buf));s.buf=[]
        if t:s.L.append(t)
    def handle_starttag(s,t,a):
        a=dict(a);cl=(a.get('class') or '').split()
        if t=='html':s.lang=a.get('lang')
        if t in('script','style','head'):s.skip+=1
        if t=='title':s.it=1
        if t in BLK:s.fl()
        if t in VOID:return
        s.st.append((t,s.getpos()[0]))
        k='strong' if t in('strong','b') else next((v for (tt,c),v in CAP.items() if tt==t and c in cl),None)
        if k:s.cap.append([k,len(s.st),[]])
    def handle_endtag(s,t):
        if t in('script','style','head'):s.skip=max(0,s.skip-1)
        if t=='title':s.it=0
        if t in VOID:return
        if t in BLK:s.fl()
        for i in range(len(s.st)-1,-1,-1):
            if s.st[i][0]==t:
                s.err+=[f'<{u}> (line {n}) not closed before </{t}> (line {s.getpos()[0]})' for u,n in s.st[i+1:] if u not in OPT]
                del s.st[i:];break
        else:
            s.err.append(f'stray </{t}> (line {s.getpos()[0]})');return
        while s.cap and s.cap[-1][1]>len(s.st):
            k,_,x=s.cap.pop();s.got[k].append(ws(''.join(x)))
    def handle_data(s,d):
        if s.it:s.title+=d;return
        if s.skip:return
        s.buf.append(d)
        for c in s.cap:c[2].append(d)
def read_html(path):
    p=Pr();p.feed(open(path,encoding='utf-8').read());p.close();p.fl()
    p.err+=[f'<{u}> (line {n}) never closed' for u,n in p.st if u not in OPT]
    return p
def expect(path):
    cvs=re.split(r'(?m)^(?=@CV )',open(path,encoding='utf-8').read())[1:]
    if len(cvs)!=1:sys.exit('RESULT 1 DIFFS: handoff must hold exactly one @CV block')
    cv=cvs[0];lang=re.match(r'@CV\s+lang=(\S+)',cv);D={};k=''
    for l in cv.split('\n@END')[0].split('\n'):
        if l.startswith('@'):k=l[1:].split()[0];D[k]=[]
        elif l.strip() and k:D[k].append(l.rstrip(' \t\r'))
    E=[];M={k:[] for k in('prob','eff','strong','kw','metric')};allow=set()
    def A(b,x):
        x=ws(mk(x))
        if x:E.append((b,x))
    def segs(x):
        M['prob']+=[ws(mk(m)) for m in re.findall(r'\{P\}(.*?)\{/P\}',x)];M['eff']+=[ws(mk(m)) for m in re.findall(r'\{E\}(.*?)\{/E\}',x)]
        M['strong']+=[ws(mk(m)) for m in re.findall(r'\*\*(.+?)\*\*',x)]
    for l in D.get('HEAD',[]):
        key,_,v=l.partition(':')
        if key in('name','role','contact'):A('HEAD',v)
    name=ws(next((l.partition(':')[2] for l in D.get('HEAD',[]) if l.startswith('name:')),''));role=ws(next((l.partition(':')[2] for l in D.get('HEAD',[]) if l.startswith('role:')),''))
    for l in D.get('HEADINGS',[]):allow.add(ws(l.partition(':')[2]))
    A('SUMMARY',' '.join(D.get('SUMMARY',[])));segs(' '.join(D.get('SUMMARY',[])))
    for l in D.get('PILLS',[]):
        p=l.split('|')
        if len(p)>2:A('PILLS',p[1]);A('PILLS',p[2])
    for l in D.get('KA',[]):
        b=body(l);A('KA',b);segs(b)
        if ' — ' in b:M['metric'].append(ws(mk(b.split(' — ',1)[0])))
    for l in D.get('SKILLS',[]):
        A('SKILLS',l[3:] if l.startswith('## ') else re.sub(r'\s*\[H\]\s*$','',l))
    for k in('COURSES','HONORS'):
        for l in D.get(k,[]):A(k,body(l));segs(body(l))
    for l in D.get('SIDE',[]):
        if '|' in l:allow.add(ws(l.split('|',1)[0]));A('SIDE',body(l));segs(body(l))
    for k in('LANGUAGES','EDUCATION'):
        for l in D.get(k,[]):A(k,l);segs(l)
    cur=''
    for l in D.get('EXP',[]):
        if l.startswith('## '):
            cur=(l[3:].split() or [''])[0]
            for x in l[3:].split('|')[1:]:A('EXPH',x)
        elif l.startswith('#'):continue
        elif '|' in l:
            b=body(l);A('EXP',b);segs(b)
            if ':' in b:M['strong' if cur=='EARLIER' else 'kw'].append(ws(mk(b.split(':',1)[0]))+':')
    A('FOOTER',CL_EN);A('FOOTER',CL_PL)
    return E,M,allow,(lang.group(1) if lang else None),name,role
def cand(x,R):
    best=(0,None,None)
    for j,l in enumerate(R):
        r=re.sub(r'^[▸•·]\s+','',ws(re.sub(r'\x00+',' ',l)))
        if len(r)<3:continue
        m=difflib.SequenceMatcher(None,x,r,autojunk=False)
        if m.real_quick_ratio()<.5 or m.quick_ratio()<.5:continue
        q=m.ratio()
        if q>best[0]:best=(q,j,r)
    return best
def wd(a,b):
    A=a.split(' ');B=b.split(' ')
    return [f"{op}: «{esc(' '.join(A[i1:i2]))}» -> «{esc(' '.join(B[j1:j2]))}»" for op,i1,i2,j1,j2 in difflib.SequenceMatcher(None,A,B,autojunk=False).get_opcodes() if op!='equal']
def main(hp,fp):
    E,M,allow,lang,name,role=expect(hp);P=read_html(fp);R=list(P.L);pos={};out=[]
    for i in sorted(range(len(E)),key=lambda i:-len(E[i][1])):
        x=E[i][1]
        for j,l in enumerate(R):
            k=l.find(x)
            if k>=0:R[j]=l[:k]+'\x00'*len(x)+l[k+len(x):];pos[i]=(j,k);break
    used=set()
    for e in P.err:out.append(f'NESTING {e}')
    for i,(b,x) in enumerate(E):
        if i in pos:continue
        q,j,r=cand(x,R)
        if q>=.6:used.add(j);out.append('\n'.join([f'MISSING/CHANGED [{b}] «{esc(x[:50])}…» vs closest html (ratio {q:.2f}):']+['    '+d for d in wd(x,r)]))
        else:out.append(f'MISSING [{b}] «{esc(x[:80])}» not found in HTML')
    last={}
    for i,(b,x) in enumerate(E):
        if i not in pos or b in('HEAD','EXPH','FOOTER'):continue
        if b in last and pos[i]<last[b][0]:out.append(f'ORDER [{b}] «{esc(x[:60])}» comes before «{esc(last[b][1][:60])}» in HTML (handoff order differs)')
        else:last[b]=(pos[i],x)
    for k in M:
        miss=Counter(M[k])-Counter(P.got[k])
        for x,n in miss.items():out.append(f'MARKUP missing {n}x <{ {"prob":"em.prob","eff":"em.eff","strong":"strong","kw":"span.kw","metric":"span.metric"}[k]}> «{esc(x)}»')
        if k in('prob','eff'):
            for x,n in (Counter(P.got[k])-Counter(M[k])).items():out.append(f'MARKUP extra {n}x <em.{k}> «{esc(x)}» (not in handoff)')
    if lang and P.lang!=lang:out.append(f'LANG <html lang="{P.lang}"> expected "{lang}"')
    if name and role and (name not in ws(P.title) or role not in ws(P.title)):out.append(f'TITLE <title> «{esc(ws(P.title))}» should hold name «{name}» and role «{role}»')
    for j,l in enumerate(R):
        if j in used:continue
        r=l
        for a in sorted(allow,key=len,reverse=True):
            if a:r=r.replace(a,'\x00'*len(a))
        r=ws(re.sub(r'\x00+',' ',r))
        if re.search(r'\w',r):out.append(f'EXTRA html text not from handoff: «{esc(r)}»')
    print(f'handoff fields {len(E)} | html text lines {len(P.L)}')
    [print(x) for x in out]
    print('RESULT OK' if not out else f'RESULT {len(out)} DIFFS');sys.exit(1 if out else 0)
if len(sys.argv)!=3:sys.exit('usage: python3 -I cv_verify.py <handoff> <cv.html>')
main(sys.argv[1],sys.argv[2])
```

## 5 Delivery, chat
Consent clause: ALWAYS in footer, full, ✗ shortened, ✗ variant choice; only 1st-person text in CV: both texts exactly as the constants `CL_EN`, `CL_PL` in the §4 script (verified there).
CV language ∉ {EN, PL}: add clause translation with legal references. Future-recruitment consent sentence: only on candidate's explicit request.
File: HTML only, name = `@HEAD file:` + `.html` (`<file>.html`, work dir); user may override. Send to user; user renames → rename HTML + `.log` to the same new base name, ✗ leaving the old name.
Log: `<file>.log`, already written by the subagent (pass counts + total included); 3B only appends two lines (✗ reading it): `Paleta | <accent> · <dark neutral> | lowest contrast <x>:1 (<pair>)` and `Weryfikacja | <n0> różnic → <n1> po poprawkach (rundy <r>)`; send with HTML.
Relay to user (short, user's language): delivered files + subagent's status line (Σ vs C, ATS %, `Odchylenia` count) + palette and lowest contrast + verification (differences found → left after fixes; unresolved ones listed); details = `.log`. ✗ listing report content.
Chat:
- 1st sentence = what you're about to do. Short replies, user's language, ✗ step recap.
- Question ≠ command: answer only; change nothing without explicit order.
- ✗ changes beyond instruction scope; other irregularities: one line, not changed.

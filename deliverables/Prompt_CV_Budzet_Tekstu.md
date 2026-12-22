---
name: cv-budzet-tekstu
description: Text budget for Stage 2 + 3A: counts → znaki targets per section → bullet allocation → trim order. Soft targets; 3A fits text to them by count. Arithmetic = script (§8).
---
# Text budget (soft targets)
Notation: ✗ forbidden · src = master CV · tpl = template · KA = Key Achievements · PAE = problem–actions–effect · Plan §n = CV Plan section · znak = character.
Fixed arithmetic sets the text size per section before writing (same counts → same budget). Numbers = targets, not per-element limits; truth, Plan decisions and content outrank them; an element may deviate ±30% if its block sum holds. Guard for 2 pages: 3A counts by script and fits text. All arithmetic (counts, Cmax, C, splits, targets, bands, OK/NOT OK) = script `cv_budget.py` (§8), ✗ own formula code; §1–§7 = the specification it implements.

## 1 Units
- znak = visible character incl. spaces and `.kw` label + colon; ✗ HTML tags. Count by script (§8), ✗ by eye, ✗ words as unit.
- Line → znaki: summary/KA 1 line ≈ 115 · bullet 1 line ≈ 80 · pill caption 1 line ≈ 24 · tag row ≈ 27 znaków of tags.

## 2 Anchors: soft advice in znaki
| Soft advice | In znaki |
|---|---|
| Summary ≤5 lines | tier: ≤355 (3 lines) · ≤474 (4) · ≤592 (5); same page cost inside a tier; aim ≈530 for 5 |
| Bullet ≈3 lines | ≈250–290; list bullets ("Other Responsibilities", "Technologies") ≈110–170 |
| Main role 8–12 bullets | N_main = round(C_main / 290), step D |
| KA 3–5 lines | 4–5 items, aim ≈145 each; ≤116 = 1 line, 117–233 = 2 lines |
| 5 pills | label ≈22, caption ≈50 (2 lines ≈ ≤48) |
| Tags, several dozen | ≈32–36 tags, ≈18 znaków each |

## 3 Inputs (count after Stage 2 decisions and ranks)
- S = summary lines (3/4/5), chosen by length per §2.
- Structure (fixed): one main role · earlier-roles block (8 lines, none removed, text fixed = src, ✗ edited: E = 1,627 znaków EN · 1,855 PL) · projects.
- N = bullets in main column: all non-heading bullets (main role + earlier-roles lines + projects).
- K = KA lines = Σ ceil(znaki/116) per item (reference 9).
- Q = pill caption lines, tallest caption (reference 3).
- G = tag groups (reference 5).
- P = personal-projects block yes/no.

## 4 Procedure (fixed order)
A. Ceiling (main column, znaki):
`Cmax = 6,024 + 105·(5−S) − 50·N + 105·(9−K) + 55·(3−Q) + 380·[P=no]`
Constant includes +160 znaków (≈2 lines): owner's decision by eye, from comparing CVs.
B. Target `C = 0.9 · Cmax`. Lookup (P=yes, K=9, Q=3), C / Cmax:
| S \ N | 14 | 16 | 18 | 20 | 22 |
|---|---|---|---|---|---|
| 3 (≤355) | 4,980 / 5,530 | 4,890 / 5,430 | 4,800 / 5,330 | 4,710 / 5,230 | 4,620 / 5,130 |
| 4 (≤474) | 4,890 / 5,430 | 4,800 / 5,330 | 4,710 / 5,230 | 4,620 / 5,130 | 4,530 / 5,030 |
| 5 (≤592) | 4,790 / 5,320 | 4,700 / 5,220 | 4,610 / 5,120 | 4,520 / 5,020 | 4,430 / 4,920 |
C. Tags: ceiling `= 632 (S=5) · 660 (S=4) · 687 (S=3), + 27·(9−K) + 15·(3−Q) + 40·(5−G)`; target = 0.9 · ceiling.
D. Split C between blocks. Earlier-roles block: 8 lines, ✗ removed, ✗ ranks, ✗ shortened; E = 1,627 (EN) · 1,855 (PL) znaków, constant. Rest `C − E` splits P=yes: main role 5/6 · projects 1/6; P=no: all to main role. `N_main = round(C_main / 290)`.
E. Average bullet `avg = C_block / n_block` (earlier-roles block excluded). 230–330 = normal. <230: too many bullets → Stage 2 adds ranks, lowest first, until avg ≥230 or floors (Stage 2 rule 8) stop it. >330: budget loose, no SKRÓĆ needed.
F. Element target `t_i`. ZOSTAJE: `t_i = s_i` (s = znaki in src; wording edits only, ±10%). SKRÓĆ: `t_i = f · s_i`, `f = (C_block − Σ_ZOSTAJE s) / Σ_SKRÓĆ s`, `f` = ratio to src length `s_i` (always vs src, never vs an already shortened text), clamped 0.6–1.0; PAE points keep problem + effect + metric (actions shortened first). List bullets stay ≈110–170. Invariant = block sum; one element may run long if another in same block runs short.
G. Over target, in order: (1) filler and repetition; (2) SKRÓĆ bullets down to f = 0.6, i.e. 0.6 · s_i vs src; (3) still over: the same down to f = 0.5, i.e. 0.5 · s_i vs src, never lower; (4) ranked elements ascending (Plan ranks) until Σ ≤ Cmax. Between C and Cmax: allowed only if no further fit step improves block. Above Cmax after all ranks: report "ponad Cmax".
H. Fit loop = Stage 3A §2.

## 5 Bands table (applied by `check`; 3A reports column "Faktycznie" in its log line `Budżet`; not part of the Plan)
| Sekcja | Cel (znaki) | Pasmo miękkie | Elementów | Faktycznie |
|---|---|---|---|---|
| Summary | tier + aim | tier | 1 | |
| Pigułki (etykieta / podpis) | 22 / 50 | ±30% | 5 | |
| KA | K lines, aim 145 per item | ±30% | 4–5 | |
| Tagi | step C | −15% … ceiling | tags count | |
| Rola główna | C_main (step D) | −15% … +10% | N_main | |
| Role wcześniejsze | E | fixed (E) | 8 | |
| Projekty własne | step D | ±30% | | |
| Kolumna główna razem | C (Cmax in "Pasmo") | | N | |
Log line `Budżet` also records S, N, K, Q, G, P.

## 6 Hooks in stage prompts
- Stage 2: input + this file + script. Quota first: `plan --lang` → N_main (minus tech line and "Inne zadania" line) = main bullets to keep (Stage 2 rule 2). Rule 8: one `sim` confirmation (Σ s_i of remaining main-column elements vs Cmax, main avg ≥230) ; then 3A.
- Stage 3A: `targets` before writing, `check` after every pass (fit loop §4H). "Summary ≤5 lines", "bullet ≤~3 lines" = §2 anchors.
- Stages 2 + 3A read this file as input. The Plan carries no budget section (§0–§8 only).

## 7 Worked example
S=5, KA 4 items = 8 lines (K=8), Q=3, G=5, P=yes, N=20 (8 earlier-roles lines + 9 main role + 3 projects).
`Cmax = 6,024 + 105 − 1,000 = 5,129` · `C = 4,620` → earlier roles E = 1,627 (EN) · main role 2,490 (9 bullets × ≈277) · projects 500 (3 × ≈167) · tags ceiling 659, target ≈590. Script `selftest` reproduces this example.

## 8 Script `cv_budget.py` (stdlib only)
Save the code block below in the work dir unless it is already there; run `python3 -I <work dir>/cv_budget.py <command>`. First `selftest` → must print `OK` (reproduces §7 and the §4B table; a copy error shows here). Agent passes counts or files, script returns numbers and verdicts. E (earlier-roles block, §4D) = constant by CV language (script): `plan`, `sim`, `targets` take `--lang EN|PL` (Plan §0 "Język CV"), `check` reads `@CV lang=`. Other language: script stops.
| Command | Use | Output |
|---|---|---|
| `selftest` | before first use | `OK` / `FAIL …` |
| `plan --S --N --K --Q --G --P --lang` | Stage 2, counts known | Cmax, C, split, N_main, tags ceiling + target (§4A–D, §4C) |
| `sim <tsv> --lang [--S --K --Q --G --tech]` | Stage 2, after ranking (rule 8) | per rank level: N, Cmax, C, Σ src, main avg; `RESULT OK: ranks <= r must be assigned` or `NOT OK` (+ deficit) |
| `targets <tsv> --lang [--S --K --Q --G --tech --cut r]` | 3A, before writing | budget line; per block C_block, f, element targets t_i (§4F) |
| `check <handoff> [--partial] [--dN n]` | 3A, every pass | structure problems · table Sekcja / Cel / Pasmo / Faktycznie / H / Status (§5 bands) · `LOG` line · `GAP` · `RESULT OK` / `OVER_C` / `NOT OK` (exit 0 only for OK). `--partial` = only S, K, Q, G of the blocks written so far; `--dN` = preview with N changed by n |
Element table `<file>.elementy.tsv` (UTF-8, tab-separated, `#` = comment): `ID` · `block` (`main` = GŁ or flat main-role bullet · `in` = "Inne zadania" task · `earlier` · `project`) · `decision` (Z ZOSTAJE · S SKRÓĆ · W WCZEŚNIEJSZE · U USUŃ) · `rank` (Plan rank or empty) · `s` = src znaki as a number, or the src text (script counts it). W with empty `s` = 200; `earlier` rows: `s` not used (E = constant). Defaults: S 5, K 9, Q 3, G 5 (§3 references), `--tech 1` (Technologies / Tools & Methods line ≈140, +1 bullet in the main role). N as 3A predicts it: element = 1 bullet, all `in` rows together = 1, tech line = 1.
```python
# cv_budget.py (cv-budzet-tekstu §8). Stdlib only. Run: python3 -I cv_budget.py <selftest|plan|sim|targets|check> ...
import re,sys,argparse
z=lambda s:len(re.sub(r'\{/?[PE]\}|\*\*','',s).strip(' \t\r\n'))
cl=lambda a,b:-(-a//b)
EARL={'EN':1627,'PL':1855}
def earl(l):
    l=(l or '').upper()
    if l not in EARL:sys.exit(f'RESULT NOT OK: no earlier-roles constant for lang {l!r} (EN, PL)')
    return EARL[l]
def bud(S,N,K,Q,G,P,E):
    if S not in(3,4,5):sys.exit('S must be 3, 4 or 5')
    cm=6024+105*(5-S)-50*N+105*(9-K)+55*(3-Q)+(0 if P else 380)
    C=.9*cm;r=C-E;w=(5/6,1/6) if P else (1,0);tc=(687,660,632)[S-3]+27*(9-K)+15*(3-Q)+40*(5-G)
    return dict(S=S,N=N,K=K,Q=Q,G=G,P=int(P),Cmax=cm,C=C,earlier=E,main=r*w[0],proj=r*w[1],Nmain=int(r*w[0]/290+.5),tc=tc,tt=.9*tc)
def show(b):
    return (f"S {b['S']} N {b['N']} K {b['K']} Q {b['Q']} G {b['G']} P {'yes' if b['P'] else 'no'} | Cmax {b['Cmax']:.0f} C {b['C']:.0f} | "
            f"main {b['main']:.0f} (N_main {b['Nmain']}) earlier {b['earlier']:.0f} projects {b['proj']:.0f} | tags ceiling {b['tc']} target {b['tt']:.0f}")
def load(path):
    t=open(path,encoding='utf-8').read();cvs=re.split(r'(?m)^(?=@CV )',t)[1:]
    if len(cvs)!=1:sys.exit(f'RESULT NOT OK: {len(cvs)} @CV blocks (exactly 1 required)')
    r=cvs[0].split('\n@END')[0];D={};k=''
    for l in r.split('\n'):
        if l.startswith('@'):k=l[1:].split()[0];D[k]=[]
        elif l.strip() and k:D[k].append(l)
    return cvs[0],r,D
def cmd_check(a):
    cv,r,D=load(a.f);g=lambda k:D.get(k,[]);bad=[]
    if open(a.f,encoding='utf-8').read().split('@CV',1)[0].strip():bad.append('text before @CV')
    if '\n@END' not in cv:bad.append('no @END')
    if not a.partial:bad+=['missing @'+x for x in('HEAD','HEADINGS','SUMMARY','PILLS','KA','SKILLS','EXP') if x not in D]
    bad+=['unknown @'+x for x in D if x not in('CV','HEAD','HEADINGS','SUMMARY','PILLS','KA','SKILLS','COURSES','HONORS','SIDE','LANGUAGES','EDUCATION','EXP')]
    if r.count('{P}')!=r.count('{/P}') or r.count('{E}')!=r.count('{/E}') or any(l.count('**')%2 for l in r.split('\n')):bad.append('unbalanced markup')
    for k,v in D.items():
        for l in v:
            if '→' in l:bad.append(f'arrow: {l[:50]}')
            if re.search(r'</?[a-zA-Z][^>]*>',l):bad.append(f'HTML: {l[:50]}')
            if k!='KA' and '—' in l:bad.append(f'em dash outside KA: {l[:50]}')
            if re.search('[\U0001F300-\U0001FAFF☀-➿]',l):bad.append(f'emoji: {l[:50]}')
    sm=z(' '.join(g('SUMMARY')));Sn=3 if sm<=355 else 4 if sm<=474 else 5
    if sm>592:bad.append(f'summary {sm} > 592 (5 lines)')
    pl=[l.split('|') for l in g('PILLS')];bad+=[f'pill line: {l[:50]}' for l in g('PILLS') if l.count('|')<2]
    pl=[p for p in pl if len(p)>2];lab=[z(p[1]) for p in pl];cap=[z(p[2]) for p in pl]
    ka=[2+z(l.split('|',1)[1]) for l in g('KA') if '|' in l];bad+=[f'KA line: {l[:50]}' for l in g('KA') if '|' not in l]
    tg=[z(re.sub(r'\s*\[H\]\s*$','',l)) for l in g('SKILLS') if not l.startswith('##')];G=sum(l.startswith('## ') for l in g('SKILLS'))
    B={'main':[],'earlier':[],'proj':[]};c=None;M={'main':'main','EARLIER':'earlier','PROJECTS':'proj'}
    for l in g('EXP'):
        if l.startswith('## '):
            c=M.get((l[3:].split() or [''])[0])
            if c is None:bad.append(f'EXP header: {l[:50]}')
        elif l.startswith('#'):continue
        elif '|' in l and c:B[c].append(z(l.split('|',1)[1]))
        else:bad.append(f'EXP line: {l[:50]}')
    K=sum(cl(x,116) for x in ka);Q=cl(max(cap),24) if cap else 3
    if a.partial:print(f'Inputs (partial): S {Sn} (summary {sm}) K {K} (KA items {len(ka)}) Q {Q} G {G}');[print('NOTE',x) for x in bad];return
    m=re.match(r'@CV\s+lang=(\S+)',cv);E=earl(m.group(1) if m else None);N=sum(map(len,B.values()))+a.dN;P=len(B['proj'])>0;b=bud(Sn,N,K,Q,G,P,E)
    sums={k:sum(v) for k,v in B.items()};tot=sum(sums.values());rows=[];gap=0
    def row(n,t,lo,hi,x,extra='',force=None,bt=None):
        nonlocal gap
        st='ok' if lo<=x<=hi else 'UNDER' if x<lo else 'OVER';gap+=max(0,lo-x)+max(0,x-hi)
        if force:st=force
        rows.append((n,'' if t is None else f'{t:.0f}',bt or f'{lo:.0f}-{hi:.0f}',x,'' if t is None else f'{t-x:+.0f}',st+('' if force else extra)))
    row('Summary',None,0,592,sm,f' (S {Sn})')
    pb=[i+1 for i,(x,y) in enumerate(zip(lab,cap)) if not(16<=x<=28 and 35<=y<=65)]
    row('Pills (captions)',None,0,10**6,sum(cap),'',None if len(pl)==5 and not pb else f'BAD n={len(pl)} out-of-band {pb}','5x(16-28|35-65)')
    n=len(ka);row('KA',145*n,.7*145*n,1.3*145*n,sum(ka),f' (items {n}, K {K})')
    if not 3<=n<=5:rows[-1]=rows[-1][:5]+(f'BAD items {n} (3-5)',)
    row('Tags',b['tt'],.85*b['tt'],b['tc'],sum(tg),f' (tags {len(tg)}, G {G})')
    row('Main role',b['main'],.85*b['main'],1.10*b['main'],sums['main'],f" (bullets {len(B['main'])}, N_main {b['Nmain']})")
    rows.append(('Earlier roles',f'{E:.0f}','fixed',sums['earlier'],f"{E-sums['earlier']:+.0f}",f"ok (lines {len(B['earlier'])}"+('' if sums['earlier']==E else '; count ≠ E: src verbatim, ✗ edit')+')'))
    if P:row('Projects',b['proj'],.7*b['proj'],1.3*b['proj'],sums['proj'],f" (bullets {len(B['proj'])})")
    st='ok' if tot<=b['C'] else 'OVER_C' if tot<=b['Cmax'] else 'OVER Cmax (ponad Cmax)';gap+=max(0,tot-b['C'])
    rows.append(('Σ main column',f"{b['C']:.0f}",f"≤{b['Cmax']:.0f}",tot,f"{b['C']-tot:+.0f}",st))
    print('Inputs:',show(b)+(f' [preview dN={a.dN:+d}]' if a.dN else ''))
    print(f"{'Sekcja':<18}{'Cel':>7}{'Pasmo':>13}{'Faktycznie':>12}{'H':>7}  Status")
    for x in rows:print(f'{x[0]:<18}{x[1]:>7}{x[2]:>13}{x[3]:>12}{x[4]:>7}  {x[5]}')
    am=b['main']/max(1,len(B['main']))
    print(f"avg main bullet (target/bullets) {am:.0f}"+(' <230: too many bullets (Stage 2 ranks)' if am<230 else ' >330: budget loose' if am>330 else ' normal'))
    H=lambda k:b[k]-sums[k]
    print(f"LOG p? | H main/earlier/projects/Σ = {H('main'):+.0f}/{H('earlier'):+.0f}/{H('proj'):+.0f}/{b['C']-tot:+.0f} | edits = ? | summary {sm} · pills {sum(cap)}, Q {Q} · KA {sum(ka)}, K {K} · tags {sum(tg)} · main {sums['main']} · earlier {sums['earlier']} · projects {sums['proj']} · Σ main column {tot} | S {Sn} N {N} K {K} Q {Q} G {G} P {'yes' if P else 'no'} · Cmax {b['Cmax']:.0f} C {b['C']:.0f} · tags ceiling {b['tc']}")
    [print('PROBLEM',x) for x in bad]
    bl=[x[0] for x in rows[:-1] if not x[5].startswith('ok')]
    if bad or bl or tot>b['Cmax']:res='NOT OK';why=bad+bl+(['ponad Cmax'] if tot>b['Cmax'] else [])
    elif tot>b['C']:res='OVER_C';why=['blocks in band, Σ between C and Cmax']
    else:res='OK';why=[]
    print(f'GAP {gap:.0f}\nRESULT {res}'+(' | '+'; '.join(why) if why else ''));sys.exit(0 if res=='OK' else 1)
def readtsv(p):
    R=[]
    for l in open(p,encoding='utf-8').read().split('\n'):
        if not l.strip() or l.startswith('#'):continue
        f=l.split('\t')+['']*5;i,b,d,r=[x.strip() for x in f[:4]];x='\t'.join(f[4:]).strip(' \t\r\n')
        if b not in('main','in','earlier','project'):sys.exit(f'bad block {b!r} in row {i}')
        d=d[:1].upper()
        if d not in list('ZSWU'):sys.exit(f'bad decision in row {i}')
        s=int(x) if x.isdigit() else z(x)
        if d=='W' and not s:s=200
        R.append(dict(id=i,blk=b,dec=d,rank=int(r) if r else None,s=s))
    return R
def state(R,cut,S,K,Q,G,tech,lang):
    rem=[r for r in R if r['dec']!='U' and not(cut is not None and r['rank'] is not None and r['rank']<=cut)]
    n=dict(main=sum(r['blk']=='main' for r in rem)+(1 if any(r['blk']=='in' for r in rem) else 0)+tech,
           earlier=sum(r['blk']=='earlier' for r in rem),proj=sum(r['blk']=='project' for r in rem))
    sm=dict(main=sum(r['s'] for r in rem if r['blk'] in('main','in'))+140*tech,
            earlier=earl(lang),proj=sum(r['s'] for r in rem if r['blk']=='project'))
    return rem,n,sm,bud(S,sum(n.values()),K,Q,G,n['proj']>0,sm['earlier'])
def cmd_sim(a):
    R=readtsv(a.tsv);ranks=sorted({r['rank'] for r in R if r['rank'] is not None and r['dec']!='U'});first=None;last=None
    for cut in [None]+ranks:
        rem,n,sm,b=state(R,cut,a.S,a.K,a.Q,a.G,a.tech,a.lang);tot=sum(sm.values());am=b['main']/max(1,n['main']);fit=tot<=b['Cmax'];ok=fit and am>=230
        print(f"ranks<= {cut or 0:<4} N {b['N']} (main {n['main']} earlier {n['earlier']} projects {n['proj']}) Cmax {b['Cmax']:.0f} C {b['C']:.0f} | Σ src {tot} "+('FITS' if fit else f'OVER +{tot-b['Cmax']:.0f}')+f" | main avg {am:.0f}"+('' if am>=230 else ' <230')+f" | N_main {b['Nmain']}")
        if ok and first is None:first=cut or 0
        last=(tot,b,am)
    if first is not None:print(f'RESULT OK: ranks <= {first} must be assigned (ranks above {first} may stay as spare)')
    else:print(f"RESULT NOT OK: all ranks applied, Σ src {last[0]} vs Cmax {last[1]['Cmax']:.0f} (deficit {max(0,last[0]-last[1]['Cmax']):.0f}), main avg {last[2]:.0f}; Stage 2 rule 8: continue to 3A (3A reports ponad Cmax)");sys.exit(1)
def cmd_targets(a):
    R=readtsv(a.tsv);rem,n,sm,b=state(R,a.cut,a.S,a.K,a.Q,a.G,a.tech,a.lang);print('Budget:',show(b));print(f"\nEarlier roles: fixed {b['earlier']:.0f} | lines {n['earlier']}")
    for nm,k,names in(('Main role','main',('main','in')),('Projects','proj',('project',))):
        el=[r for r in rem if r['blk'] in names]
        if not el and k!='main':continue
        zs=sum(r['s'] for r in el if r['dec'] in'ZW');ss=sum(r['s'] for r in el if r['dec']=='S');tech=140*a.tech if k=='main' else 0
        f=1.0 if not ss else min(1.0,max(.6,(b[k]-zs-tech)/ss));tt=zs+f*ss+tech
        print(f"\n{nm}: C_block {b[k]:.0f} | Σ ZOSTAJE/W {zs} | Σ SKRÓĆ {ss} | tech line {tech} | f {f:.2f} | Σ targets {tt:.0f} "+('(over C_block: budget §4G(3)-(4)) ' if tt>b[k]+1 else '')+f"| bullets {n[k]} avg {b[k]/max(1,n[k]):.0f}")
        for r in el:print(f"  {r['id']}\t{r['dec']}\ts={r['s']}\tt={r['s'] if r['dec'] in'ZW' else f*r['s']:.0f}")
def cmd_plan(a):print(show(bud(a.S,a.N,a.K,a.Q,a.G,a.P,earl(a.lang))))
def cmd_selftest(a):
    b=bud(5,20,8,3,5,True,earl('EN'));e=[]
    if round(b['Cmax'])!=5129:e.append(f"Cmax {b['Cmax']}")
    if round(b['C'],-1)!=4620:e.append(f"C {b['C']}")
    if round(b['main'],-1)!=2490 or b['Nmain']!=9:e.append('main/N_main')
    if b['earlier']!=1627 or earl('PL')!=1855 or round(b['proj'],-1)!=500:e.append('earlier/projects')
    if b['tc']!=659 or round(b['tt'],-1)!=590:e.append('tags')
    for S,N,cm in((3,14,5530),(3,22,5130),(4,18,5230),(4,22,5030),(5,14,5320),(5,18,5120),(5,22,4920)):
        if abs(bud(S,N,9,3,5,True,0)['Cmax']-cm)>5:e.append(f'table S{S} N{N}')
    if z('**ab** {P}cd{/P}')!=5 or z('10 000')!=6:e.append('z()')
    print('OK' if not e else 'FAIL '+', '.join(e));sys.exit(1 if e else 0)
ap=argparse.ArgumentParser();sp=ap.add_subparsers(dest='cmd',required=True)
p=sp.add_parser('selftest');p.set_defaults(fn=cmd_selftest)
p=sp.add_parser('plan');[p.add_argument('--'+k,type=int,required=True) for k in('S','N','K','Q','G','P')];p.add_argument('--lang',required=True);p.set_defaults(fn=cmd_plan)
for nm,fn in(('sim',cmd_sim),('targets',cmd_targets)):
    p=sp.add_parser(nm);p.add_argument('tsv');p.add_argument('--lang',required=True);p.set_defaults(fn=fn)
    for k,d in(('S',5),('K',9),('Q',3),('G',5),('tech',1)):p.add_argument('--'+k,type=int,default=d)
    if nm=='targets':p.add_argument('--cut',type=int,default=None)
p=sp.add_parser('check');p.add_argument('f');p.add_argument('--partial',action='store_true');p.add_argument('--dN',type=int,default=0);p.set_defaults(fn=cmd_check)
a=ap.parse_args();a.fn(a)
```

# LAB 76 — Publish notes (parent finalizes after live verification)

المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS
Repo: `lab-compiler-design-engineering`
Preview: https://murtaza-omr.github.io/lab-compiler-design-engineering/
Folder: `2026-12-31-1600-lab-compiler-design-engineering` (built locally, NOT published by builder)

## Verified default KPIs (Node pure-logic run + independent Python calc — identical)

Defaults: synthetic source sample (8 lines) · regex `(a|b)*abb` on
`ababb` · classic expression grammar E/T/F with E'/T' · expression
`(a + 3) * 4 - b / 2 + 2 ^ 3` with a=5, b=8 · typed mini-language with
nested scope (3 intentional type errors) · TAC
`result = (a + b) * (c - d) / (e + 2);` · optimization 9 lines ending
`return f` · synthetic CFG B1..B7 (B7 unreachable, entry B1) · live
ranges a..h with K=3 · SYNTHETIC compile-log CSV, 16 rows.

| # | KPI | Exact value | Displayed |
|---|---|---|---|
| 1 | Lexer tokens | 36 (keyword 5, identifier 8 / 3 unique, number 5, string 1, operator 8, punctuation 9; comments 2; diagnostics 0) | 36 |
| 2 | NFA states | 14 (Thompson: a,b,alt,star,a,b,b fragments) | 14 |
| 3 | NFA transitions | 16 (ε-transitions 11; `ababb` ACCEPT, 6 distinct subsets visited incl. start) | 16 |
| 4 | LL(1) conflicts | 0 (8 productions, 5 nonterminals, 5 terminals; FIRST(E)={(, id}; FOLLOW(F)={$, +, *, )}; nullable E',T'; is LL(1)) | 0 |
| 5 | AST nodes | 13 (depth 5; postfix `a 3 + 4 * b 2 / - 2 3 ^ +`) | 13 |
| 6 | Expression value | 36 exactly ((5+3)·4 − 8/2 + 2³ = 32 − 4 + 8) | 36.00 |
| 7 | Type errors | 3 intentional (float→int narrowing `count = ratio`, int→string `name = count`, undeclared `missing`; 5 declarations, 5 assignments, 10 statements, max scope depth 1, 1 shadowing warning) | 3 |
| 8 | TAC instructions | 6 (5 temporaries t1..t5 + final copy; t1=a+b, t2=c−d, t3=t1*t2, t4=e+2, t5=t3/t4, result=t5) | 6 |
| 9 | Optimization reduction | 88.888889% (9 → 1: `return 30`; folds 6, propagations 7, identities 0, dead eliminated 8) | 88.89 |
| 10 | CFG dominator pairs Σ\|Dom\| | 16 (Dom sizes B1..B6 = 1,2,3,3,3,4; idom B2→B1, B3/B4/B5→B2, B6→B5; 7 blocks, 8 edges, 1 back edge B5→B2, B7 unreachable) | 16 |
| 11 | Register spills | 1 (`a` spilled; colors used 3 = K; simplify order e→f→g→h→a*→b→c→d, * = spill candidate) | 1 |
| 12 | Max clique ω(G) | 4 exact (a,b,c,d; 8 interference edges) — chromatic lower bound > K=3 | 4 |
| 13 | CSV compile p95 (SYNTHETIC) | 55.7 ms (16 accepted, 0 rejected; mean 23.60625 ms, p50 18.6 ms nearest-rank, min 4.2 / max 55.7, total tokens 15,730, total errors 15) | 55.7 |
| 14 | CSV regression slope (SYNTHETIC) | 0.02343533… ms/token (intercept 0.566388 ms, R² 0.998150) | 0.02344 |

Default warnings shown by design: type errors 3 (intentional sample),
shadowing of `count`, unreachable block B7, register spill `a`,
synthetic CSV sample label. No validation errors by default; export
is available.

## X post (238 chars, ≤280)

LAB 76 ⚙️ مختبر هندسة تصميم المترجمات: محلّل معجمي، Regex→NFA، FIRST/FOLLOW وLL(1)، AST، فحص أنواع، TAC، تحسين، CFG، تخصيص سجلّات، CSV صارم. نماذج تعليمية موسومة. المطور مرتضى https://murtaza-omr.github.io/lab-compiler-design-engineering/

## YouTube title

LAB 76 | Compiler Design Lab — مختبر هندسة تصميم المترجمات ولغات البرمجة | المطور مرتضى

## YouTube description draft

مختبر هندسة تصميم المترجمات ولغات البرمجة (LAB 76) — عشرة أقسام تفاعلية بحسابات حية: محلّل معجمي، تعبير نمطي إلى NFA ببناء Thompson، FIRST/FOLLOW وجدول LL(1)، محلّل تعبيرات Pratt مع AST، فحص أنواع وجدول رموز، كود ثلاثي العناوين، تحسين بطيّ الثوابت وحذف الكود الميت، CFG بهيمنة وحيوية، تخصيص سجلّات بتلوين مخطط التداخل، وCSV صارم لسجل الترجمة. نماذج تعليمية موسومة، عيّنات اصطناعية موسومة.
المعاينة: https://murtaza-omr.github.io/lab-compiler-design-engineering/
المستودع: https://github.com/Murtaza-omr/lab-compiler-design-engineering
المنصة الموحدة للمختبرات: https://murtaza-omr.github.io/murtaza-engineering-labs/
منصة المطور مرتضى: https://murtaza-omr.github.io/
تواصل: إنستغرام https://instagram.com/hd34 (@hd34) · +17633422732 · +447576061496
المطور مرتضى / Developer Mortada

Compiler Design & Programming Languages Engineering Lab (LAB 76) — ten interactive modules with live calculations: lexer, regex-to-NFA by Thompson construction, FIRST/FOLLOW and LL(1) table, Pratt expression parser with AST, scoped type checking, three-address code, constant-folding and dead-code optimization, CFG dominators and liveness, Chaitin register allocation, strict compile-log CSV. Simplified/educational models labelled, synthetic samples labelled.
Preview: https://murtaza-omr.github.io/lab-compiler-design-engineering/
Repository: https://github.com/Murtaza-omr/lab-compiler-design-engineering
Unified labs platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
Mortada Platform: https://murtaza-omr.github.io/
Contact: Instagram https://instagram.com/hd34 (@hd34) · +17633422732 · +447576061496
المطور مرتضى / Developer Mortada
#مترجمات #هندسة_برمجيات #Compiler #ProgrammingLanguages #Engineering

## Video generation (make_cartoon.py; field choices: drone/security/python/ai/computer → computer)

```bash
python3 ~/workspace/daily-projects/youtube/make_cartoon.py \
  --slug lab-compiler-design-engineering \
  --name "LAB 76 Compiler Design and Programming Languages Engineering Lab" \
  --what "Lexer, regex to NFA with Thompson construction, FIRST FOLLOW and LL(1) table, Pratt expression parser and AST, type checking and symbol table, three-address code, optimization, CFG dominators and liveness, register allocation graph coloring, strict compile-log CSV" \
  --how "Open the preview link, edit any input in the ten modules and watch the 14 live KPIs and charts update, change the source code, regex, grammar and live ranges, analyse the labelled synthetic CSV sample or your own file, then export CSV or JSON" \
  --field computer \
  --arabic "مختبر هندسة تصميم المترجمات ولغات البرمجة"
```

## GitHub profile card snippet

```html
<a href="https://murtaza-omr.github.io/lab-compiler-design-engineering/">
  <strong>LAB 76 — Compiler Design</strong><br>
  مختبر هندسة تصميم المترجمات ولغات البرمجة · المطور مرتضى / Developer Mortada
</a>
```

## Integration reminders for parent (not done by builder)

- Publish repo + Pages, verify live, update unified platform (76/76),
  Mortada Platform, GitHub profile card, LABS_SCHEDULE, LOG, X
  queue/post, YouTube queue/video.
- 20-agent test: parent runs it (see TEST_LOG.md placeholder); builder
  self-tests passed (node --check, DOM-stub simulation, 40 edge checks,
  independent Python KPI verification).
- Builder did NOT publish anything and did not touch LOG.md /
  LABS_SCHEDULE.md / queues / platforms / profile.
- README preview link is marked "after publishing" — remove that
  qualifier only after live verification if desired.

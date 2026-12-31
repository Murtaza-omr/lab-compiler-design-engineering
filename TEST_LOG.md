# LAB 76 — Test log / سجل الاختبار

المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS

## Builder self-tests (local, before parent 20-agent test)

- `node --check` on the extracted single `<script>`: PASS.
- Pure-logic run in Node with the exact HTML defaults: KPIs
  [36, 14, 16, 0, 13, 36, 3, 6, 88.888889, 16, 1, 4, 55.7,
  0.02343533], no validation errors, warnings exactly the intentional
  ones (shadowing, unreachable B7, spill `a`, synthetic CSV, 3 type
  errors).
- Independent Python verification: lexer token enumeration (36;
  5/8/5/1/8/9), Thompson state/transition count (14/16), expression
  value 36, optimization f=30 and 9→1 = 88.888889%, dominator pairs
  16, clique 4 / edges 8, CSV mean 23.60625, p50 18.6, p95 55.7,
  slope 0.02343533…, intercept 0.566388, R² 0.998150 — all identical.
- DOM-stub simulation in Node (390×844, DPR capped 1.5): page init,
  KPI grid, module rendering, global warnings, event log and hero
  animation frames ran with no errors (959 canvas draw ops over
  3 animation frames + charts).
- 40 edge checks in Node: lexer diagnostics (unterminated
  string/comment, illegal chars), regex classes/negation/`\d+`/
  optional and rejection of `{m,n}`, double quantifiers, unclosed
  paren; grammar left recursion + conflicts + undefined nonterminal +
  eps mixing; expression right-associative `^`, `−2^2=−4`, division by
  zero, unknown variable, sqrt/abs, unsupported function; type
  narrowing, unclosed block, redeclaration, `//` inside a string
  literal; TAC temporary order; optimization propagation/identities/
  div-by-zero not folded/no-return no-DCE; CFG dominators, unknown
  successor/entry; register K=1 non-overlap, invalid K/range; strict
  CSV rejection reasons, bad header, 500-row cap; garbage inputs to
  `computeAll` produce errors and null KPIs, never NaN. All PASS.
- Text checks: Sabouna endpoint string present once, no API-key field
  text, no `eval(`, contact @hd34 / +17633422732 / +447576061496 in
  footer, SYNTHETIC labels, animation v2 markers,
  `prefers-reduced-motion` handling.

## Not tested by builder

- Real iPhone rendering/animation (needs Mortada's eye after publish).
- Live Sabouna general-question endpoint (network call not made
  locally; local answers tested by construction, failure path is
  honest by code).
- Browser file-upload interaction (FileReader path code-reviewed;
  CSV parsing itself unit-tested).

## 20-agent test — findings fixed locally (2026-12-31, not published)

The parent ran the 20-agent test; all reported findings were fixed
locally in `index.html` (+ docs), with default KPIs unchanged
[36, 14, 16, 0, 13, 36, 3, 6, 88.89, 16, 1, 4, 55.7, 0.02344]:

1. Prototype-key safety: every user-identifier-keyed map (keywords,
   `uniq`, grammar sets/table, CFG blocks, register ranges/adjacency,
   type scopes, optimizer env/copies/liveness, expression vars) now
   uses null-prototype objects / `Set`, so `constructor`, `toString`
   and `__proto__` work as identifiers everywhere (incl. grammar LHS).
2. TAC temporaries skip names used in the AST/destination; a
   temp-named destination takes the root operation directly (no
   `t1 = a + b; t1 = t1` self-copy).
3. `renderAst` parenthesizes left-nested `^` (`(2^3)^2`) and negative
   numeric literals inside operators (`(-2)^2`).
4. Optimizer DCE keeps possibly-trapping RHS live (`/`, `%`, `^`,
   `sqrt`, free-variable reads); non-finite literals (`1e999`)
   rejected in the shared expression tokenizer; manual structured
   AST clone (no JSON round-trip); separate div-zero / sqrt-negative
   / overflow-fold warnings.
5. Type checker rejects reserved words as identifiers, flags
   self-initialization (even with an outer declaration), strips
   `/* */` block comments (string-aware, line numbers preserved);
   the "(intentional in default sample)" note is conditional on the
   exact default sample.
6. Grammar rejects `eps`/`ε` as LHS nonterminal and `$` as a symbol.
7. Regex: `\D\W\S` inside classes; dot also excludes `\r`,
   U+2028, U+2029; POSIX `[]a]` behaviour documented and `[]`/`[^]`
   error message made accurate.
8. CFG deduplicates successors and def/use tokens; `-` mixed with
   variables in def/use is rejected.
9. Register endpoints capped at 1,000,000 (finite); greedy clique
   bound (n>24) qualified in KPI label, warning and Sabouna; `*`
   spill-candidate legend added.
10. CSV caps (compile_ms ≤10,000,000; errors/warnings ≤1,000,000)
    with per-row reasons; UTC offset range validated (±14:00,
    minutes <60); duplicate instants detected across `Z`/offsets/
    no-offset (no-offset treated as UTC, documented); rejected table
    shows "+N more" beyond 30; file input cleared after upload so the
    same file can be re-selected; constant-`compile_ms` R²-null
    warning; error returns carry `n: 0`.
11. Sabouna local answers report module errors bilingually instead of
    fake defaults; «جدول الرموز» keywords added; type note
    conditional; modal focus trap (Tab) + inert background where
    supported; eyes also on `pointerdown` and respect
    reduced-motion.
12. Synthetic tags dynamic (SYNTHETIC vs USER DATA) for source, type
    and CFG samples by exact-default equality, like CSV; JSON/CSV
    export synthetic flags dynamic incl. type sample; model summary
    lists all synthetic defaults.
13. Animation/perf/mobile/a11y: IntersectionObserver pauses hero
    drawing and offscreen CSS animations; hero labels abbreviated
    and token pills thinned at 390px; canvas setup cached (no
    per-frame resize) and hero height respects mobile; background
    canvas resizes on height/DPR change; reduced-motion change
    listener + static redraw on resize; 16px form font on mobile
    (iOS zoom); footer links ≥44px; dashboard x-labels rotate on
    narrow widths; negative-KPI bar indication; export status
    cleared on recompute; lexer diagnostics capped at 30 + N more;
    `aria-invalid`/`aria-describedby` on fields of errored modules;
    `th scope="col"`; Sabouna label contrast improved; `applyLang()`
    at init; `dir="ltr"` on single-line code inputs; non-finite
    expression variable values rejected even if unused.
14. Docs: MODEL_NOTES identity list adds `0+x` and `1*x` (plus the
    behaviours above); YouTube description adds the unified labs
    platform link; this log records the test and fixes.

Regression evidence after fixes (local only, nothing published):
`node --check` on the extracted script PASS; scripted pure-logic
suite 78/78 PASS covering each numbered bug above plus exact default
KPIs; DOM-stub suite (390px) 32/32 PASS covering init/`applyLang`,
dynamic tags, aria state, Sabouna error answers and «جدول الرموز»,
diagnostics/rejected caps, negative KPI bar, greedy-clique label,
spill legend, focus trap + inert, reduced-motion eyes, file-input
clearing, hero pause/resume via IntersectionObserver and export
synthetic flags; bilingual parity check 75 `data-ar`/`data-en` pairs
and 6 aria pairs, all matched. Parent finalizes publish state.

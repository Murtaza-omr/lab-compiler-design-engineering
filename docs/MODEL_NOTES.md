# LAB 76 — Model notes / ملاحظات النموذج

المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS

## Equations / المعادلات

- Lexer: longest-match multi-character operators; keyword vs identifier
  by table lookup; `//` and `/* */` comments counted, not tokenized.
- Thompson NFA: literal/class = 2 states; concatenation = ε-link;
  `a|b` and `a*` add new start/accept with 4 ε-transitions; `a+`/`a?`
  analogous. Simulation: S₀ = ε-closure(start),
  Sᵢ₊₁ = ε-closure(move(Sᵢ, c)); accept iff accept state ∈ S_last.
- Grammar: nullable/FIRST/FOLLOW by least fixed-point iteration.
  FIRST(α) walks symbols while nullable; FOLLOW(A) collects
  FIRST(β)\{ε} for B → αAβ and FOLLOW(B) when β ⇒* ε; $ ∈ FOLLOW(start).
  LL(1): M[A,a] gets production A→α for a ∈ FIRST(α), plus a ∈
  FOLLOW(A) when α ⇒* ε. Conflicts = cells with >1 production.
  Left recursion: A reaches A in the "can appear first" graph.
- Pratt parser binding powers: `^` (right-associative) > unary `−` >
  `* / %` > `+ −`; `−2^2 = −(2^2)`. Postfix = post-order traversal;
  depth = 1 + max(child depths), leaf = 1.
- Type rules: assignable(src→dst) iff src = dst or (int→float);
  int op int = int (truncating division semantics, labelled);
  any float operand ⇒ float; comparisons/equality ⇒ bool;
  `&&`/`||`/`!` require bool; string+string = string.
- TAC: post-order temporaries t1..tn skipping any tN already used in
  the AST or as the destination (a temp-named destination receives the
  root operation directly, avoiding a redundant self-copy), one
  operator per instruction;
  quadruple (op, arg1, arg2, result); copy = (=, src, —, dst).
- Optimization: constant folding + constant/copy propagation +
  identities (+0, 0+x, −0, *1, 1*x, /1, ^1, −−x) + dead-code elimination
  (backward liveness from `return`) iterated to a fixed point.
  DCE removes only provably total right-hand sides: a dead assignment
  whose RHS may trap (`/`, `%`, `^` overflow, `sqrt` of a negative, or
  reading a free/undefined variable) is kept live. Non-finite numeric
  literals (e.g. `1e999`) are rejected by the expression tokenizer
  (modules 4/6/7); constant folding that would overflow is not folded
  and is warned separately from division-by-zero and sqrt-negative.
  reduction% = 100·(before−after)/before, return counted.
  Constant division/modulo by zero and sqrt(negative) are not folded.
- CFG dominators: Dom(entry) = {entry};
  Dom(n) = {n} ∪ ⋂ Dom(p) over reachable predecessors;
  idom = strict dominator with largest Dom set.
  Liveness: LiveOut(n) = ⋃ LiveIn(s); LiveIn(n) = use(n) ∪
  (LiveOut(n) \ def(n)), iterated backwards.
  Back edge: u→v where v dominates u (both reachable).
- Register allocation: interference ⇔ inclusive live-range intervals
  intersect. Chaitin simplify removes degree<K nodes (else a
  max-degree spill candidate), select assigns the lowest color not
  used by colored neighbors; uncolorable ⇒ spill.
  χ(G) ≥ ω(G); ω exact by branch-and-bound for n≤24, labelled greedy
  lower bound above that.
- CSV: exact header `timestamp,tokens,compile_ms,errors,warnings`;
  nearest-rank percentile rank = ⌈p/100·n⌉ (p50 is that rank, not an
  interpolated median); OLS slope = Σ(x−x̄)(y−ȳ)/Σ(x−x̄)²,
  intercept = ȳ − slope·x̄, R² = r².

## Limits / الحدود

All models are labelled educational simplifications: one mini-language
(no template strings, hex literals, preprocessor, functions, arrays or
objects); a regex subset (no `{m,n}`, anchors, backreferences or
lookahead — rejected explicitly; `\d\D\w\W\s\S` work inside and
outside classes; dot excludes `\n`, `\r`, U+2028, U+2029; POSIX class
rule — `]` immediately after `[` or `[^` is a literal, so `[]a]` is a
class containing `]` and `a` while `[]`/`[^]` are unterminated here,
unlike JavaScript); space-separated grammar symbols (undefined
capitalized symbol = explicit error; `|` cannot be a terminal;
`eps`/`ε` cannot be a left-hand nonterminal and `$` is reserved as the
end-of-input marker); type checking rejects reserved words
(int/float/bool/string/true/false) as identifiers, flags
self-initialization (`int x = x;`) as an error even when an outer `x`
exists, and strips `//` and `/* */` comments; single-statement TAC
without jumps/labels; optimization assumes pure assignments (no side
effects/calls/volatile; `x*0` not applied because of NaN/infinity;
without `return` nothing is dead; trapping RHS kept live, see above);
CFG successors and def/use tokens are deduplicated and `-` is only the
whole-field empty marker in def/use; block-level (not
instruction-level) dominators/liveness; one interval live range per
variable (endpoints finite and ≤1,000,000; no
splitting/coalescing/preferences; `*` in the simplify order marks a
spill candidate; clique value above 24 variables is a greedy lower
bound, not exact). CSV caps per row: tokens ≤10,000,000,
compile_ms ≤10,000,000, errors/warnings ≤1,000,000; UTC offsets must
be within ±14:00 with offset minutes <60; duplicate detection
normalizes `Z`/offsets to an instant and treats a timestamp with no
offset as UTC.
Default source, type-checking, CFG and CSV samples are SYNTHETIC
(labelled dynamically: editing a default switches its tag to
USER DATA). CSV regression is
descriptive only and proves no causality. No user code is executed.

كل النماذج تعليمية مبسّطة موسومة: لغة مصغّرة واحدة (بلا قوالب سلاسل
ولا أعداد سداسية ولا معالج قبلي ولا دوال/مصفوفات/كائنات)؛ مجموعة
regex فرعية (بلا `{m,n}` ولا مراسي ولا إحالة خلفية ولا نظرة أمامية —
تُرفض صراحة)؛ رموز قواعد مفصولة بمسافات (رمز كبير غير معرّف خطأ
صريح؛ `|` لا تكون طرفية)؛ TAC لعبارة واحدة بلا قفزات/تسميات؛
التحسين يفترض إسنادات نقية (بلا آثار جانبية؛ `x*0` لا تُطبَّق بسبب
NaN/لانهاية؛ بلا `return` لا شيء ميت)؛ هيمنة/حيوية على مستوى
الكتلة؛ مدى حياة فاصلة واحدة لكل متغير. عيّنات المصدر/CFG/CSV
الافتراضية اصطناعية SYNTHETIC. انحدار CSV وصفي فقط. لا يُنفَّذ أي
كود مستخدم.

## References / المراجع

- Aho, Lam, Sethi, Ullman — Compilers: Principles, Techniques, and
  Tools (Dragon Book), 2nd ed.
- Cooper & Torczon — Engineering a Compiler, 3rd ed.
- Thompson, K. (1968) — Regular expression search algorithm, CACM 11(6).
- Pratt, V. (1973) — Top down operator precedence, POPL.
- Chaitin, G. J. (1982) — Register allocation & spilling via graph
  coloring, SIGPLAN Notices 17(6).
- Muchnick, S. — Advanced Compiler Design and Implementation.

Contact / التواصل: Instagram [@hd34](https://instagram.com/hd34) ·
+17633422732 · +447576061496 · المطور مرتضى / Developer Mortada

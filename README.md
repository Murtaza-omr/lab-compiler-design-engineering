# LAB 76 — Compiler Design & Programming Languages Engineering Lab
# مختبر هندسة تصميم المترجمات ولغات البرمجة

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA ·
MURTAZA ENGINEERING & TECHNOLOGY LABS

- Preview / المعاينة (after publishing / بعد النشر):
  https://murtaza-omr.github.io/lab-compiler-design-engineering/
- Repository / المستودع:
  https://github.com/Murtaza-omr/lab-compiler-design-engineering
- Unified platform / المنصة الموحدة:
  https://murtaza-omr.github.io/murtaza-engineering-labs/
- Developer platform / منصة المطور مرتضى: https://murtaza-omr.github.io/

> **Educational calculation lab / مختبر حسابي تعليمي:** every module
> computes live from inputs you edit. Simplified/educational models are
> explicitly labelled in both languages; the default source sample,
> type-checking sample, CFG graph and CSV sample are SYNTHETIC
> (tags switch to USER DATA when edited). No user code is executed —
> expression evaluation walks a hand-written AST (never `eval`).
> كل قسم يحسب حياً من مدخلات تحرّرها. النماذج المبسّطة/التعليمية موسومة
> صراحة باللغتين، وعيّنة الكود الافتراضية وعيّنة الأنواع ورسم CFG
> وعيّنة CSV اصطناعية SYNTHETIC (تتحول الوسوم إلى بيانات مستخدم
> عند التحرير). لا يُنفَّذ أي كود مستخدم — التقييم بشجرة AST مكتوبة يدوياً
> بلا `eval` إطلاقاً.

## What it does / ماذا يفعل

Ten interactive modules with a prominent live 14-KPI dashboard:
(1) **Lexer** — tokenize your source into keywords, identifiers, numbers,
strings, operators and punctuation, with comment counting and diagnostics
for unterminated string/comment and illegal characters;
(2) **Regex → NFA** — Thompson construction for a labelled subset
(concatenation, `|`, `*`, `+`, `?`, parentheses, classes, `.`, `\d\w\s`)
plus ε-closure simulation with a subset trace and accept/reject;
(3) **Grammar** — nullable/FIRST/FOLLOW by fixed-point iteration, LL(1)
table with conflict, left-recursion and unreachable detection;
(4) **Pratt expression parser** — precedence/associativity, AST node
count/depth, postfix, safe evaluation with division-by-zero and
unknown-variable errors;
(5) **Type checking** — scoped symbol table for a mini-language
(int/float/bool/string), only implicit widening int→float, shadowing
allowed, same-scope redeclaration an error (the default sample
intentionally contains 3 type errors);
(6) **Three-address code** — post-order temporaries and a quadruples
table (op, arg1, arg2, result);
(7) **Optimization** — constant folding/propagation, copy propagation,
algebraic identities and dead-code elimination iterated to a fixed
point, with before/after counts and reduction %;
(8) **CFG** — reachability, iterative dominators and immediate
dominators, block-level liveness, back edges, unreachable blocks
(the default synthetic graph intentionally has one);
(9) **Register allocation** — interference graph from live ranges,
Chaitin simplify/select with K registers, spills, and an exact maximum
clique (n≤24) as a chromatic lower bound (the default 4-clique with
K=3 intentionally spills one variable);
(10) **Strict compile-log CSV** — exact header, no silent normalization,
row rejection reasons, 500-row cap, mean/p50/p95 (nearest-rank),
regression of compile_ms vs tokens, file upload/paste/restore sample.

Sabouna AI (red ball, eyes follow pointer/touch) answers lab/KPI
questions locally from live data in Arabic and English; general
questions go to the Sabouna site endpoint with an honest failure
message. No API key is ever requested.

عشرة أقسام تفاعلية مع لوحة 14 مؤشراً حية بارزة: (1) محلّل معجمي
يقطّع كودك إلى كلمات مفتاحية ومعرّفات وأعداد وسلاسل ومشغّلات وفواصل
مع عدّ التعليقات وتشخيص سلسلة/تعليق غير منتهٍ وحرف غير قانوني؛
(2) تعبير نمطي ← NFA ببناء Thompson لمجموعة فرعية موسومة مع محاكاة
بإغلاق ε وأثر مجموعات جزئية وقبول/رفض؛ (3) قواعد nullable/FIRST/FOLLOW
بتكرار حتى الثبات وجدول LL(1) مع كشف التعارضات والعودية اليسرى وغير
القابلة للوصول؛ (4) محلّل تعبيرات Pratt بأسبقية وترابط وعدد/عمق عقد
AST ولاحقي وتقييم آمن؛ (5) فحص أنواع وجدول رموز بنطاقات للغة مصغّرة،
التوسيع الضمني الوحيد int→float (العيّنة الافتراضية فيها 3 أخطاء أنواع
مقصودة)؛ (6) كود ثلاثي العناوين بمؤقتات وجدول رباعيات؛ (7) تحسين بطيّ/
نشر ثوابت ونسخ وهويات جبرية وحذف كود ميت حتى الثبات مع خفض %؛
(8) CFG بقابلية وصول وهيمنة تكرارية ومهيمن فوري وحيوية وحواف خلفية
(الرسم الاصطناعي الافتراضي فيه كتلة غير قابلة للوصول مقصودة)؛
(9) تخصيص سجلّات بتلوين مخطط التداخل Chaitin وانسكاب وأكبر زمرة دقيقة
كحد لوني (زمرة 4 الافتراضية مع K=3 تنسكب واحداً مقصوداً)؛
(10) CSV صارم لسجل ترجمة بترويسة دقيقة بلا تطبيع صامت وأسباب رفض
وسقف 500 صف ومتوسط/p50/p95 وانحدار compile_ms مقابل tokens ورفع
ملف/لصق/استعادة عيّنة.

صابونة AI (كرة حمراء، عيون تتبع المؤشر/اللمس) تجيب عن أسئلة
المختبر/المؤشرات محلياً من البيانات الحية بالعربية والإنجليزية،
والأسئلة العامة تذهب إلى نقطة موقع صابونة مع رسالة عدم توفر صادقة
عند الفشل. لا يُطلب أي مفتاح API أبداً.

## How to use (English)

1. Open the preview link (after publishing) or `index.html` locally.
2. Read the 14-KPI dashboard at the top — every KPI is computed live.
3. Edit any module input (source code, regex, grammar, expression,
   typed code, TAC assignment, optimization lines, CFG, live ranges,
   CSV) and watch results, tables and charts update immediately.
4. Structural validation errors show explicitly, the affected KPI
   displays — (never NaN), and export is blocked with a reason.
   Semantic diagnostics (type errors, LL(1) conflicts, spills,
   unreachable blocks) are real results shown as warnings.
5. In module 10, paste CSV with the exact header
   `timestamp,tokens,compile_ms,errors,warnings`, upload a file, or
   restore the labelled synthetic sample.
6. Export results as CSV or JSON from the dashboard.
7. Toggle Arabic RTL / English LTR with the top button — inputs are
   preserved. Ask Sabouna AI (red ball) about KPIs or any module.

## طريقة الاستخدام (عربي)

1. افتح رابط المعاينة (بعد النشر) أو `index.html` محلياً.
2. اقرأ لوحة 14 مؤشراً في الأعلى — كل مؤشر محسوب حياً.
3. عدّل أي مدخل (كود مصدري، نمط، قواعد، تعبير، كود أنواع، عبارة TAC،
   سطور تحسين، CFG، مديات حياة، CSV) وستتحدث النتائج والجداول والرسوم
   فوراً.
4. أخطاء التحقق البنيوية تظهر صراحة والمؤشر المتأثر «—» أبداً لا NaN،
   والتصدير يُمنع مع ذكر السبب. التشخيصات الدلالية (أخطاء أنواع،
   تعارضات LL(1)، انسكاب، كتل غير قابلة للوصول) نتائج حقيقية
   تُعرض كتحذيرات.
5. في القسم 10 الصق CSV بالترويسة الدقيقة
   `timestamp,tokens,compile_ms,errors,warnings` أو ارفع ملفاً أو استعد
   العيّنة الاصطناعية الموسومة.
6. صدّر النتائج CSV أو JSON من لوحة التحكم.
7. بدّل عربي RTL / إنجليزي LTR بالزر العلوي — المدخلات محفوظة. واسأل
   صابونة AI (الكرة الحمراء) عن المؤشرات أو أي قسم.

## Equations, references & limits / المعادلات والمراجع والحدود

See the § section inside the lab and `docs/MODEL_NOTES.md`.
References: Aho et al. (Dragon Book), Cooper & Torczon, Thompson
(1968), Pratt (1973), Chaitin (1982), Muchnick.
انظر قسم § داخل المختبر و`docs/MODEL_NOTES.md`.

## Contact / التواصل

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) ·
  [+447576061496](tel:+447576061496)

**المطور مرتضى / Developer Mortada** · MURTAZA ENGINEERING &
TECHNOLOGY LABS · LAB 76 · MIT License (see `LICENSE`).

# ترجمة عربية (سوريا، ar_SY) لمحاكاة PhET — مسودة

هذا الفرع (`arabic`) في نسخة متفرعة (fork) من مستودع [phetsims/babel](https://github.com/phetsims/babel)،
وهو المستودع الذي تحفظ فيه PhET نصوص الترجمة لمحاكاتها.

**هذا مشروع شخصي غير رسمي، ولا تتبناه PhET ولا جامعة كولورادو.** اسم PhET وشعارها علامتان تجاريتان
لجامعة كولورادو (Regents of the University of Colorado).

## المحتوى

- 159 ملفًا بصيغة babel نفسها: `‹repo›/‹repo›-strings_ar_SY.json` (4,724 نصًا).
  - 155 ملفًا جديدًا.
  - 4 ملفات كانت موجودة (`joist`، `scenery-phet`، `soccer-common`، `center-and-variability`):
    أُبقي على النصوص والسجل (history) فيها، وأُضيفت المفاتيح الناقصة، وعُدّلت 6 قيم فقط
    (وحدات بالعربية: م، متر، ركلة).
- `ar_SY_all_strings.csv`: جدول مراجعة لكل النصوص (repo، المفتاح، الإنجليزي، العربي، المصدر).

## مصدر النصوص

عمود `source` في الجدول يبيّن مصدر كل نص:

- معظم النصوص مأخوذة من ترجمات عربية موجودة أصلًا في babel (`ar`، `ar_SA`، `ar_MA`، `ar_LY`، `ar_KW`)
  مع توحيد المصطلحات والوحدات على أسلوب الكتب المدرسية السورية.
- النصوص التي لم تكن مترجمة تُرجمت ترجمة جديدة.

الوحدات مكتوبة بالعربية: م، كغ، ث، د (دقيقة)، س (ساعة)، وغيرها.

## الحالة

- مسودة راجعها عمار بدر (Ammar Bader).
- التقديم الرسمي يكون عبر أداة الترجمة في PhET (Rosetta)، وهو بانتظار صلاحية «مترجم موثوق»
  (trusted translator). الصيغة هنا مطابقة لصيغة babel حتى يسهل نقلها لاحقًا.
- لم تُبنَ المحاكاة من هذه النصوص بعد.

## الترخيص

مستودع babel مرخّص بترخيص MIT (انظر `LICENSE` في جذر المستودع)، والإضافات هنا تحت الترخيص نفسه.
المحاكاة نفسها لها شروط ترخيص خاصة من PhET: https://phet.colorado.edu/en/licensing/html

---

# Arabic (Syria, ar_SY) translation of PhET simulations — draft

Unofficial personal fork of phetsims/babel, not endorsed by PhET Interactive Simulations or the
University of Colorado. "PhET" and its logo are trademarks of the Regents of the University of Colorado.

- 159 string files in babel's own layout (`<repo>/<repo>-strings_ar_SY.json`), 4,724 strings.
- 155 new files. The 4 existing ar_SY files were merged: their values and history are kept, missing
  keys were added, and 6 values were changed (Arabic unit symbols).
- `ar_SY_all_strings.csv` lists every string with its source (reused from existing Arabic locales in
  babel, or newly translated).
- Official submission goes through PhET's Translation Utility (Rosetta) once trusted-translator access is
  granted.
- License: MIT, same as babel.

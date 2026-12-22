# فاحص اتجاه صفحات HTML | HTML Direction Checker v0.2.0

## بالعربية

1. فكّ الضغط. افتح `Direction-Checker.html` نفسه بمتصفح يدعم JavaScript. **لا تفتح الملف الذي تريد فحصه في المتصفح**؛ اختَره من داخل الأداة.
2. اختَر **العربية** أو **English** لتغيير اتجاه الواجهة ولغة التقرير معاً. هذا الاختيار ما بيغيّر النتيجة ولا اتجاه الصفحة المطلوب.
3. اختَر **RTL** أو **LTR** كاتجاه مطلوب للصفحة، ثم اختَر ملف HTML محلياً واضغط «افحص الملف». للتجربة اضغط «جرّب مثالاً»، أو اختَر `example-mixed.html` من داخل الأداة.
4. التقرير يبيّن الاتجاه المكتوب، عدد الملاحظات والسطر والإصلاح المقترح. إذا بدّلت اتجاه الصفحة بعد الفحص، شغّل الفحص من جديد. تبديل اللغة يترجم التقرير نفسه فوراً من دون إعادة فحص.

تقرأ الأداة ملف UTF-8 واحداً بإذن صاحبه، حتى 1 MiB و50 ألف وسم افتتاحي حسب المحلّل، وتعرض أول 100 ملاحظة وتحسب الكل. لا ترفع الملف ولا تحفظه؛ «امسح الملف والنتيجة» يمسح الاختيار من الواجهة. لا يُنفّذ محتوى الملف ولا تُفتح روابطه؛ يظهر اسم الملف فقط كنص. احتفظ بالملفات الحساسة على جهاز موثوق، ولا تستخدم إضافات متصفح غير موثوقة.

الفحص للتصريحات فقط: وجود `lang` (مش التحقق من اللغة أو صحة الرمز بكل الحالات)، تصريحات `dir`، القيم المكررة أو غير الصالحة، و`bdo`. وجود `auto` أو اتجاه مختلف في جزء داخلي ما يعني وجود خطأ. المحلّل ثابت ومحدود، لا يقلّد بناء شجرة HTML بالمتصفّح كاملاً ولا يحكم على التنسيق، CSS، JavaScript، Safari، إمكانية الوصول الشاملة، أو الأمان. قد تحتاج الصفحات غير السليمة أو المحتوى الأجنبي أو القوالب المعقّدة لمراجعة يدوية. نتيجة بدون ملاحظات ليست موافقة على الصفحة.

للرجوع: الأصل كما هو داخل `fallback-v0.1.0.zip`، وهو فاحص Python عربي للنسخة الأولى فقط.

## English

1. Extract the ZIP and open **`Direction-Checker.html`** in a JavaScript-enabled browser. Do not open the file you want to inspect; select it from inside the checker instead.
2. Choose **العربية** or **English**. The interface and current report switch language and direction together. The expected direction of your input is a separate control.
3. Set the expected direction to **RTL** or **LTR**, select one local HTML file, and choose **Check file**. For a quick walk-through, choose **Try an example** or select the included `example-mixed.html` inside the checker.
4. Review the observed declaration, counts, line numbers and suggestions. Changing the expected direction clears the old report; run the check again. Changing language translates the current report immediately without rechecking.

Use one owner-approved UTF-8 file, up to 1 MiB and 50,000 scanner-recognized start tags. All findings are counted and the first 100 are shown. The checker does not upload or store the input. **Clear file and report** clears the selection and report. It does not run the input or open its URLs. Only the filename is displayed as text. Use a trusted local browser profile for sensitive files, without untrusted browser extensions.

This checks declarations: explicit HTML and a non-empty `lang` (not language detection or comprehensive tag validation), root `dir`, repeated or invalid attributes, and `bdo` without an explicit fixed direction. `auto` and mixed-direction content can be valid. The scanner is not a browser HTML tree builder; malformed HTML, foreign content and complex templates may need human review. It does not evaluate CSS, JavaScript, computed layout, Safari rendering, accessibility conformance or security. No findings is not a sign-off.

Rollback: open the unchanged `fallback-v0.1.0.zip` for the original Arabic Python CLI. It does not include the new bilingual UI.

## Test evidence and architecture

- `TEST-RESULTS.txt`: measured browser run. The numeric timing is for that test environment and fixture, not a promise for all devices and files.
- `verify.mjs`: optional local browser suite, requiring Node.js, `playwright-core` and a Chrome/Chromium executable. With those available, run `CHROME_PATH=/path/to/chrome PROOF_DIR=. node verify.mjs`. `PLAYWRIGHT_MODULE` can point to an existing `playwright-core` installation. None of these dependencies is needed to use the checker.
- ADR-002: package one offline HTML document with three boundaries: bounded text-only scanner, structured findings, bilingual UI. Rejected a hosted service or input preview because neither is needed for declarations; both add requirements and a preview would load untrusted markup. The scanner uses bounded sequential scanning instead of browser DOM construction; reports contain predefined text and numeric facts, and CSP blocks resource fetches and form submissions as an additional guard. Browser extensions, browser/OS bookkeeping, and how other apps handle the ZIP are outside this guard.

# سراب | مولّد توقيع البريد v0.1.0

1. فك الضغط وافتح `Signature-Builder.html` في المتصفح. ما تحتاج إنترنت أو تثبيت أو حساب.
2. اختَر لغة الواجهة. غيّر اتجاه التوقيع من أزرار عربي/إنجليزي، بشكل مستقل. عبّي أيّاً من الحقول الستة أو جرّب المثال الوهمي.
3. انسخ النص العادي لأي محرّر. زر «نسخ كود HTML» ينسخ الشفرة كنص، مش كتوقيع منسّق جاهز للصق؛ استعملها فقط إذا كان محرّر التوقيع يدعم لصق الشفرة. وإذا تعذّر النسخ، افتح خيار النسخ اليدوي وحدّد النص وانسخه.

الحد 120 وحدة UTF-16 لكل حقل (إجمالي 720). بعض الرموز، ومنها كثير من الإيموجي، تحسب وحدتين. إذا تجاوز حقل الحد ما في معاينة أو تصدير لحد ما تختصره. الأداة ما بتحفظ ولا ترسل البيانات. ما بتترجم النص اللي بتكتبه؛ اتجاه التوقيع يحدّد اتجاه عرضه. العناوين نص بلا روابط مولّدة، لكن ممكن برنامج البريد يحوّلها إلى روابط. المعاينة مش اختبار توافق مع برنامج البريد.

## Sarab | Email Signature Builder v0.1.0

1. Unzip and open `Signature-Builder.html` in your browser. No installation, internet or account needed.
2. Choose the interface language and the signature direction separately. Fill any of the six fields, or try the sample with placeholders and reserved example addresses.
3. Copy plain text into a signature editor. **Copy HTML source** copies code as text, not a rich-text clipboard item. Use it only if your editor accepts HTML source. If clipboard access is unavailable, open the manual-copy section and select and copy the text yourself.

The limit is 120 UTF-16 code units per field (720 total). Some symbols, including many emoji, count as two. An over-limit field blocks preview and export until shortened. Blank fields are omitted, and the app removes control characters and bidi overrides. It does not translate your entries or validate contact details. No state is shared between tabs or saved by the app. Your system clipboard, browser extensions or email client may handle or store copied text separately. The app creates no links, but an email client may auto-link addresses. This preview is not an email-client compatibility test.

### Verify locally

`qa/results.json` records the included test run. The tool itself requires no QA dependencies. For a rerun with Google Chrome, Python 3 and `websocket-client` already available:

```sh
python3 qa/test_chrome.py --screens /tmp/sarab-signature-screens
```

The harness takes screenshots using two local Chrome profiles for concurrent frame measurements, plus separate tabs in the same profile for tab-isolation checks. At the cap, all six fields hold 120 double quotes, which expand to six ASCII characters apiece when HTML-escaped. Elapsed time includes the live DOM and export update plus two animation-frame callbacks. The recorded overlap covers those elapsed windows, not overlapping CPU time. The harness checks that adding one UTF-16 unit to any field blocks both exports, checks generated HTML as an inert fragment, and uses a mock clipboard to test copy arguments and the permission-denial fallback through trusted keyboard clicks. It does not touch the OS clipboard. Requests are observed at the tested page targets with remote URLs blocked as a test guard. That is not an OS-wide network audit.

Tested in desktop Chrome on Linux, including narrow viewport emulation. No real email clients, email sends, Safari, Firefox, physical phones, screen readers, or other assistive technology were tested. No claim of universal speed, accessibility conformance, or email render compatibility.

### Decision

Keep normalization, formatting and preview/export in one local HTML file. A hosted service or email extension would introduce accounts, network requests and permissions without helping this version format a signature. There are no queues, cache, or shared data. If the tool is unavailable, use your email editor to type a plain-text signature manually.

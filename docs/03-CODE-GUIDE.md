# دليل الكود — HTML, CSS, JavaScript

هذا الملف يربط **الأجزاء المهمة في الكود** بما يمكن قوله شفهيًا أثناء مناقشة المشروع.

---

## 1. HTML — البنية المشتركة

### كل صفحة تتبع نمطًا واحدًا

1. **`<head>`**
   - `meta charset`, `viewport`, `description`, `title` خاص بالصفحة.
   - **سكربت صغير فوري** (Inline IIFE) يقرأ `localStorage` للمفتاح `veloura-theme`؛ إذا كانت القيمة `dark` يضع `data-theme="dark"` على `<html>` **قبل** الرسم لتفادي وميض الوضع الفاتح.
   - `<link rel="stylesheet" href="css/style.css">`

2. **`<body>`**
   - `nav.navbar` — شريط علوي ثابت، روابط، زر ثيم، زر همبرغر للموبايل.
   - **محتوى الصفحة** (يختلف: `hero` في الرئيسية فقط، أو `page-banner` في الصفحات الداخلية، ثم أقسام `section`).
   - `footer.footer` — أعمدة روابط ومعلومات.
   - `<script src="js/main.js"></script>` في النهاية.

### مكوّنات HTML متكررة (أسماء الصنف)

- **ترويسة صفحة داخلية**: `section.page-banner` — عنوان كبير ووصف قصير.
- **أقسام**: `section.section` و `section.section--alt` للخلفية البديلة.
- **عناوين فرعية صغيرة**: `p.section-label` (حروف كبيرة، لون برونز).
- **شبكات**: `div.grid.grid--2|3|4`.
- **صورة + نص**: `div.split` مع `split__img` و `split__content`.
- **بطاقات منتج/محتوى**: `div.card`، وفي المنتجات `div.card.product-card` مع `data-category="blend|single-origin|espresso|decaf"`.
- **ظهور عند التمرير**: إضافة الصنف `reveal` للعنصر المراد مراقبته.

### صفحة خاصة: `team.html`

- يحتوي `<style>` **داخل الصفحة** لتنسيق `.team-grid`, `.team-card`, `.project-info`, `.tech-tags` — أي أن جزءًا من التصميم **محلي** لهذه الصفحة بينما باقي الموقع يعتمد على `style.css`.

---

## 2. CSS — `css/style.css`

### أولويات الملف (من الأعلى للأسفل تقريبًا)

1. **استيراد خطوط Google**: Inter, Lato, Playfair Display.
2. **متغيّرات الوضع الفاتح** على `:root` (ألوان، تدرج خلفية، ظلال، خطوط، مسافات، `transition`).
3. **متغيّرات الوضع الداكن** على `html[data-theme="dark"]` — نفس الأسماء، قيم مختلفة؛ كل المكوّنات تقرأ من المتغيّرات فلا حاجة لتكرار قواعد كثيرة.
4. **Reset خفيف** وإعدادات `body` (تدرج الخلفية، `scroll-behavior: smooth`).
5. **مكوّنات الواجهة** بالترتيب المنطقي: حاوية، أزرار، بطاقات، بانر الصفحة، **هيرو مع فيديو وتأثيرات تدرج وshimmer للعنوان**، شبكات، ميزات، شهادات، CTA، فلاتر، معرض، عروض، نماذج، فوتر.
6. **`.reveal` / `.reveal.revealed`** لحركة الظهور.
7. **وسائط `@media`** لـ tablet/mobile تقلّل أعمدة الشبكة وتكدس الـ split وتوسّع قائمة الجوال.
8. **`prefers-reduced-motion`**: يوقف أنيميشن الهيرو والـ reveal عندما يطلب المستخدم تقليل الحركة — نقطة إيجابية للإتاحة.

### نقاط تبرزها للدكتورة

- **BEM-like naming**: `block__element` مثل `navbar__logo`, `card__footer` — يسهّل الصيانة.
- **Mobile-first تقريبًا**: القيم الأساسية للشبكة واسعة، ثم Media queries تكسرها لعمودين/عمود واحد.
- **Glass / blur** في الناف بار والأزرار الزجاجية في الهيرو (`backdrop-filter`).

---

## 3. JavaScript — `js/main.js`

الكامل ملفوف داخل:

```js
document.addEventListener('DOMContentLoaded', () => { ... });
```

### أ) فيديو الهيرو

- يختار `.hero__video` إن وُجد ويستدعي `.play().catch(() => {})` لأن بعض المتصفحات ترفض التشغيل التلقائي حسب السياسات.

### ب) الثيم (فاتح / داكن)

- مفتاح التخزين: `veloura-theme`.
- `setTheme('dark'|'light')` يضبط أو يزيل `data-theme` من `document.documentElement` ويكتب في `localStorage`.
- `updateThemeToggle()` يحدّث `aria-pressed`, `title`, `aria-label` على الزر حسب الوضع الحالي.

### ج) قائمة الجوال

- النقر على `.navbar__toggle` يبدّل الصنف `open` على الزر وعلى `.navbar__links`.
- النقر على أي رابط داخل القائمة يغلق القائمة.

### د) رابط التنقّل النشط

- استخراج اسم الملف من `window.location.pathname` ومقارنته بـ `href` لكل رابط في الناف.

### هـ) فلترة المنتجات

- عند النقر على `.filter-btn`:
  - إزالة `active` من الجميع وإضافتها للزر المضغوط.
  - قراءة `data-filter` من الزر.
  - لكل `.product-card`: إظهاء إذا كان الفلتر `all` أو يطابق `data-category`، وإلا `display: none`.
  - أنيميشن بسيط بإعادة ضبط `opacity` و `transform` بـ `setTimeout` — ملاحظة: هذا يستخدم inline styles على البطاقة.

### و) Scroll reveal

- إذا `prefers-reduced-motion: reduce`: يضيف `revealed` لكل `.reveal` مباشرة.
- وإلا: `IntersectionObserver` مع `threshold` و `rootMargin`؛ عند تقاطع العنصر مع الشاشة يضيف `revealed` ويتوقف عن مراقبة ذلك العنصر.

### ز) نموذج الاتصال

- يعمل فقط إذا وُجد `#contact-form`.
- `submit` → `preventDefault()`.
- يمسح أخطاء سابقة (إزالة class `error` و `visible` من الرسائل).
- قواعد:
  - الاسم: طول النص بعد تقليم المسافات ≥ 2
  - البريد: تعبير منتظم بسيط
  - الموضوع: ≥ 2
  - الرسالة: ≥ 10 حروف
- عند النجاح: يغيّر نص الزر مؤقتًا إلى «MESSAGE SENT ✓» بلون أخضر، يفرّغ الحقول، ثم يعيد الزر بعد 3 ثوانٍ.

**لا يوجد** `fetch` أو إرسال إلى API — التحقق **واجهة فقط**.

---

## 4. ملفات مساعدة

| الملف | الغرض |
|--------|--------|
| `.gitignore` | تجاهل `.DS_Store`, `Thumbs.db`, `*.log` |
| `copy-images.bat` | أوامر `copy` على Windows من مسارات محلية إلى `assets/images` — مفيد لمن يجهّز الأصول على جهاز معيّن؛ ليس جزءًا من تشغيل الموقع للمستخدم النهائي |
| `assets/images/README.txt` | ملاحظة placeholder |

---

## 5. أسئلة متوقعة وأجوبة مختصرة

**لماذا تكرار الناف والفوتر في كل HTML؟**  
لأن المشروع بدون نظام قوالب (مثل PHP include أو framework). التكرار شائع في واجبات الويب الأساسية؛ البديل لاحقًا هو مكوّنات أو Static Site Generator.

**هل يوجد SEO؟**  
على المستوى الأساسي: `meta description` و `title` لكل صفحة. لا يوجد Open Graph معقّد.

**هل الموقع آم؟**  
إنه واجهة ثابتة؛ لا مصادقة ولا تخزين بيانات حساسة. النموذج لا يرسل بيانات لجهة خارجية.

---

## 6. مراجع المسارات في الكود (للمراجعة السريعة)

- الثيم في HTML قبل CSS: `localStorage.getItem('veloura-theme') === 'dark'`
- الثيم في JS: نفس المفتاح `veloura-theme` مع `setItem` عند التبديل
- المنتجات: أزرار `.filter-btn` + `data-filter` ↔ بطاقات `.product-card` + `data-category`
- الظهور: `.reveal` ↔ كلاس `revealed` عبر CSS transition

بهذا تكون قد غطّيت **كل ملفات الكود الرئيسية** في المشروع كما هي منظمّة حاليًا.

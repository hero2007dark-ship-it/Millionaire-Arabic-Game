# 🏆 من سيربح المليون؟ — Millionaire Arabic Game

لعبة مسابقات عربية باتجاه RTL، مصممة للهواتف وتعمل كتطبيق ويب تقدمي (PWA).

## تشغيل اللعبة
افتح رابط GitHub Pages بعد تفعيل النشر، أو افتح `index.html` محلياً في المتصفح.

## النشر
يوجد سير عمل GitHub Actions في `.github/workflows/pages.yml` ينشر الموقع تلقائياً عند كل تحديث على فرع `main`.

1. افتح **Settings → Pages** في المستودع.
2. من **Build and deployment → Source** اختر **GitHub Actions**.
3. افتح تبويب **Actions** وانتظر نجاح سير عمل **Deploy to GitHub Pages**.

## التثبيت على الهاتف
بعد نشر الموقع وفتحه عبر HTTPS:
- **Android / Chrome:** القائمة ⋮ ثم **Install app** أو **Add to Home screen**.
- **iPhone / Safari:** زر المشاركة ثم **Add to Home Screen**.

## المحتويات
- 15 سؤالاً رئيسياً + أسئلة احتياطية لوسيلة تغيير السؤال.
- 50:50، تصويت الجمهور، وتغيير السؤال.
- محطات أمان عند 10,000 و100,000 درهم.
- واجهة عربية متجاوبة، مع دعم التخزين المؤقت للعمل دون إنترنت بعد أول زيارة.

## التقنية
HTML, CSS, JavaScript, Web App Manifest, Service Worker, GitHub Actions.

# فنك ماركت - Fenk Market 🇩🇿
نظام متكامل لإدارة المبيعات (الكاشير)، المخزون، والديون، والبيع بالجملة (Gros) مع دعم العمل دون إنترنت وتوليد الفواتير والتقارير.

---

## 🚀 النشر والرفع على GitHub (GitHub Hosting / GitHub Pages)

المشروع مهيأ ومجهز بالكامل للعمل المباشر على **GitHub Pages** ومستودعات **GitHub**:

### الطريقة 1: النشر التلقائي عبر GitHub Actions (الأسهل والموصى به)
1. قم برفع المشروع (Push) إلى مستودع GitHub الخاص بك في الفرع `main` أو `master`.
2. ادخل إلى إعدادات المستودع **Settings** -> **Pages**.
3. في خيار **Source**، اختر **GitHub Actions**.
4. سيقوم ملف سير العمل `.github/workflows/deploy.yml` ببناء ونشر الموقع تلقائياً على الرابط الخاص بك: `https://<your-username>.github.io/<repo-name>/`.

---

### الطريقة 2: النشر اليدوي عبر أمر gh-pages
1. افتح الطرفية (Terminal) في مجلد المشروع.
2. شغّل أمر النشر:
```bash
npm run deploy
```
سيقوم هذا الأمر ببناء المشروع ونشر مجلد `dist/` مباشرة إلى فرع `gh-pages`.

---

## 💻 التشغيل والتطوير محلياً (Local Development)

```bash
# تثبيت الحزم
npm install

# تشغيل بيئة التطوير
npm run dev

# بناء النسخة الثابتة للويب
npm run build:client

# بناء النسخة الكاملة
npm run build
```

---

## 📁 هيكلية ملفات النشر المضافة
- `.github/workflows/deploy.yml`: سير عمل GitHub Actions للنشر الآلي.
- `public/.nojekyll`: يمنع محرك Jekyll من حظر ملفات الأصول في GitHub Pages.
- `public/404.html`: حل مشكلة إعادة توجيه الروابط وصفحات SPA على GitHub Pages.
- `index.html`: مزود بـ SPA Redirect Decoder لضمان عمل كافة الروابط بدون أخطاء 404.
- `vite.config.ts`: إعداد `base: './'` لدعم المسارات النسبية في أي مسار فرعي على GitHub.

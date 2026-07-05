# الموقع الشخصي — د. م. عمر عبد الرحيم | Personal Portfolio

موقع شخصي تفاعلي ثنائي اللغة (عربي / إنجليزي) لعرض الخبرات والإنجازات والشهادات، مصمّم على هوية **أمانة منطقة المدينة المنورة** (الأخضر والذهبي).

An interactive, bilingual (Arabic / English) personal portfolio showcasing experience, achievements and certifications — styled after the **Madinah Municipality** visual identity (green & gold).

---

## ✨ المزايا | Features

- 🌐 **ثنائي اللغة** — تبديل فوري بين العربية (RTL) والإنجليزية (LTR) مع حفظ الاختيار.
- 🌙 **الوضع الليلي/النهاري** — مع حفظ التفضيل.
- 📊 **عدّادات متحركة** للأرقام (بأرقام عربية أو لاتينية حسب اللغة).
- 🧩 **خط زمني تفاعلي** للخبرات قابل للطي والفتح.
- 🎯 تبويبات للمهارات، وبطاقات للشهادات والمؤهلات والأبحاث.
- 📱 **متجاوب بالكامل** مع الجوال والأجهزة اللوحية.
- ⚡ HTML/CSS/JS خالص — **بدون أي مكتبات أو خطوات بناء**.

---

## 🖥️ التشغيل محليًا | Run Locally

الموقع ملفات ثابتة (static)، ويمكن تشغيله بأي من الطرق التالية:

**الأسهل:** افتح ملف `index.html` مباشرة بالمتصفح (نقرة مزدوجة).

**عبر خادم محلي** (يُفضَّل، لتجنّب قيود المتصفح):

```bash
# باستخدام Node.js
npx serve .

# أو باستخدام Python
python -m http.server 4173
```

ثم افتح: `http://localhost:4173`

---

## 🚀 النشر على الإنترنت | Deploy Online

الموقع ثابت 100٪، لذا يمكن رفعه مجانًا على أي من هذه المنصّات:

### GitHub Pages
1. أنشئ مستودعًا على GitHub وارفع الملفات:
   ```bash
   git init
   git add .
   git commit -m "Personal portfolio"
   git branch -M main
   git remote add origin https://github.com/<USERNAME>/<REPO>.git
   git push -u origin main
   ```
2. من إعدادات المستودع → **Settings › Pages** → اختر الفرع `main` والمجلد `/root`.
3. سيصبح الموقع متاحًا على: `https://<USERNAME>.github.io/<REPO>/`

### Netlify (بالسحب والإفلات)
اذهب إلى [app.netlify.com/drop](https://app.netlify.com/drop) واسحب مجلد المشروع بالكامل — يُنشر خلال ثوانٍ.

### Vercel
```bash
npm i -g vercel
vercel
```

---

## 📁 هيكل المشروع | Project Structure

```
codecl/
├── index.html            # صفحة الموقع (الهيكل)
├── assets/
│   ├── css/style.css     # التصميم + الوضع الليلي + RTL/LTR
│   ├── js/data.js        # كل المحتوى ثنائي اللغة (عدّله من هنا)
│   ├── js/app.js         # منطق العرض والتفاعل
│   └── img/linkedin-qr.png
└── README.md
```

---

## ✏️ تعديل المحتوى | Editing Content

كل النصوص (بالعربية والإنجليزية) موجودة في ملف واحد:
**`assets/js/data.js`** — عدّل القيم داخله ثم حدّث الصفحة. لا حاجة للمس ملفات أخرى.

> لإضافة صورة شخصية بدل الأحرف الأولى: ضع الصورة في `assets/img/` واستبدل كتلة `.monogram` داخل دالة `renderHero()` في `app.js` بوسم `<img>`.

---

© 2026 — د. م. عمر محمد علي عبد الرحيم · Dr. Omer Abd Alraheem

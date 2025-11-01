# نظام تسجيل الحضور للطلبة | Student Attendance System

نظام إدارة متكامل لتسجيل حضور الطلبة بالمختبرات مع واجهة عربية حديثة.

## المميزات
- 📝 تسجيل الطلبة (الاسم، الرقم الامتحاني، المرحلة، الشعبة، المختبر)
- 🔍 بحث متقدم عن الطلبة وسجل حضورهم
- ✅ تسجيل الحضور بالمادة والتاريخ
- 📊 تصدير تقارير Excel و PDF بدعم كامل للعربية
- 🗂️ إدارة الطلبة (تعديل/حذف/استيراد من Excel)
- 🌓 واجهة حديثة مع وضع داكن

## المتطلبات
- Python 3.10+
- تثبيت الحزم:

```bash
pip install -r requirements.txt
```

## التشغيل (بيئة تطوير)

```bash
python run.py
```

سيفتح الموقع على `http://127.0.0.1:5000`.

## الصفحات
- **الرئيسية**: إحصائيات سريعة (عدد الطلبة، حضور اليوم، غياب اليوم)
- **تسجيل الطلبة**: إضافة طالب جديد يدوياً
- **البحث**: البحث بالاسم أو الرقم الامتحاني مع عرض سجل الحضور الكامل
- **تسجيل الحضور**: تسجيل حضور/غياب مع اختيار المرحلة/الشعبة/المختبر/المادة
- **إدارة الطلبة**: تعديل/حذف الطلبة + استيراد من Excel
- **تصدير التقارير**: تصدير Excel و PDF مع فلاتر شاملة (المادة/المرحلة/الشعبة/المختبر/التاريخ)

يتم حفظ قاعدة البيانات في ملف `attendance.db` داخل نفس المجلد (SQLite).

## النشر على الإنترنت

### Railway (موصى به)
1. سجل على [railway.app](https://railway.app)
2. أنشئ مشروع جديد
3. اضغط "Deploy from GitHub repo" وربط المستودع
4. اضبط BUILD COMMAND: `pip install -r requirements.txt`
5. اضبط START COMMAND: `gunicorn run:app`
6. رايلوي ينشر تلقائياً مع HTTPS وقرص دائم للـ SQLite

### Render
1. سجل على [render.com](https://render.com)
2. أنشئ Web Service جديد
3. اربط مستودع GitHub
4. Build: `pip install -r requirements.txt`
5. Start: `gunicorn run:app --bind 0.0.0.0:$PORT`
6. Render يعطيك URL تلقائياً

### إرشادات عامة
- تأكد وجود `Procfile` في الجذر
- أضف `gunicorn` إلى requirements.txt
- يمكنك رفع attendance.db إلى VPS بنفسك إذا احتجت استيراد بيانات سابقة

## التقنيات المستخدمة
- **Backend**: Flask 3.0
- **Database**: SQLite
- **Frontend**: HTML5, CSS3, Bootstrap 5 RTL
- **Export**: XlsxWriter, ReportLab, OpenPyXL
- **Arabic Support**: arabic-reshaper, python-bidi
- **Deployment**: Gunicorn

## الترخيص
هذا المشروع مفتوح المصدر للاستخدام التعليمي.

## المطور
طُوّر باستخدام AI Assistant للحفاظ على معايير جودة عالية.

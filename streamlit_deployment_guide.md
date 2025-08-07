# دليل نشر Glanzwerk Rechnungssystem على Streamlit Cloud

## 📋 الخطوات المطلوبة

### 1. رفع الملفات إلى GitHub

قم بتنفيذ الأوامر التالية في terminal أو command prompt:

```bash
# الانتقال إلى مجلد المشروع
cd /path/to/your/project

# رفع الملفات إلى GitHub
git push -u origin master
```

**ملاحظة**: إذا كان هذا أول مرة تستخدم فيها Git مع GitHub، ستحتاج إلى:
- إدخال اسم المستخدم وكلمة المرور الخاصة بـ GitHub
- أو استخدام Personal Access Token

### 2. إنشاء حساب على Streamlit Cloud

1. اذهب إلى [https://streamlit.io/cloud](https://streamlit.io/cloud)
2. انقر على "Sign up" أو "Get started"
3. قم بتسجيل الدخول باستخدام حساب GitHub الخاص بك

### 3. ربط Repository

1. بعد تسجيل الدخول، انقر على "New app"
2. اختر Repository: `nourolabi/test`
3. اختر Branch: `master` (أو `main`)
4. اختر Main file path: `app.py`

### 4. إعدادات التطبيق

في صفحة إعدادات التطبيق:
- **App name**: `glanzwerk-rechnungssystem` (أو أي اسم تفضله)
- **App URL**: سيتم إنشاؤه تلقائياً
- **Python version**: 3.9 (أو الأحدث)

### 5. Deploy التطبيق

1. انقر على "Deploy!"
2. انتظر حتى يكتمل التحميل (قد يستغرق بضع دقائق)
3. ستحصل على رابط دائم للتطبيق

## 🔧 إعدادات إضافية

### متطلبات النظام (requirements.txt)
```
streamlit==1.48.0
fpdf2==2.7.9
```

### ملفات المشروع المطلوبة
- ✅ `app.py` - الملف الرئيسي
- ✅ `pdf_generator_new.py` - مولد PDF
- ✅ `requirements.txt` - المتطلبات
- ✅ `glanzwerk_logo.png` - اللوغو
- ✅ `README.md` - وثائق المشروع

## 🚀 بعد النشر

### الرابط الدائم
بعد النشر الناجح، ستحصل على رابط مثل:
`https://glanzwerk-rechnungssystem-[random-id].streamlit.app`

### إدارة التطبيق
- يمكنك إدارة التطبيق من لوحة تحكم Streamlit Cloud
- إعادة تشغيل التطبيق عند الحاجة
- مراقبة الأداء والاستخدام

### تحديث التطبيق
لتحديث التطبيق:
1. قم بتعديل الملفات محلياً
2. ارفع التغييرات إلى GitHub:
```bash
git add .
git commit -m "Update: description of changes"
git push
```
3. سيتم تحديث التطبيق تلقائياً على Streamlit Cloud

## 🔒 الأمان والخصوصية

### قاعدة البيانات
- يتم إنشاء ملف `glanzwerk.db` تلقائياً
- البيانات محفوظة محلياً في التطبيق
- **تحذير**: البيانات قد تُفقد عند إعادة تشغيل التطبيق

### للاستخدام الإنتاجي
لاستخدام أكثر أماناً:
1. استخدم قاعدة بيانات خارجية (PostgreSQL, MySQL)
2. أضف متغيرات البيئة للإعدادات الحساسة
3. فعّل HTTPS للأمان

## 📞 الدعم الفني

إذا واجهت أي مشاكل:
1. تحقق من logs في Streamlit Cloud
2. تأكد من أن جميع الملفات موجودة في GitHub
3. تحقق من ملف requirements.txt

## 🎉 تهانينا!

بعد اتباع هذه الخطوات، سيكون تطبيق Glanzwerk Rechnungssystem متاحاً على الإنترنت بشكل دائم!

---

**تم إعداد هذا الدليل بواسطة Mazen Design**
**للاستفسارات التقنية، يرجى الرجوع إلى وثائق Streamlit Cloud الرسمية**


# ⚡ دليل البدء السريع - Railway.app

## 🚀 الطريقة الأسرع (5 دقائق)

### الخطوة 1: إنشاء حساب
1. اذهب إلى [railway.app](https://railway.app)
2. اضغط **Login** واختر GitHub
3. سجل دخول بحساب GitHub

### الخطوة 2: رفع المشروع
1. اضغط **New Project**
2. اختر **Deploy from GitHub repo**
3. إذا لم يكن لديك مستودع، اختر **Empty Project**

### الخطوة 3: رفع الملفات (إذا اخترت Empty Project)

#### طريقة A: عبر Railway CLI
```bash
# تثبيت Railway CLI
npm install -g @railway/cli

# تسجيل الدخول
railway login

# في مجلد المشروع
railway link
railway up
```

#### طريقة B: عبر GitHub
```bash
# في مجلد المشروع
git init
git add .
git commit -m "Initial commit"
git remote add origin YOUR_GITHUB_REPO_URL
git push -u origin main
```

ثم في Railway:
- اضغط **New Project**
- اختر **Deploy from GitHub repo**
- اختر المستودع

### الخطوة 4: التحقق
1. انتظر حتى ينتهي النشر (1-2 دقيقة)
2. اذهب إلى **Logs**
3. يجب أن ترى: `🤖 Bot is running...`
4. جرب البوت على تيليجرام!

---

## 📁 الملفات المطلوبة

تأكد من وجود هذه الملفات:

✅ `paypal_bot_english.py` - الكود الرئيسي
✅ `requirements.txt` - المكتبات المطلوبة
✅ `Procfile` - أمر التشغيل
✅ `runtime.txt` - إصدار Python
✅ `.gitignore` - ملفات التجاهل

---

## ⚙️ إعدادات مهمة

بعد النشر، تأكد من:

1. **Service Type**: Worker (وليس Web)
2. **Auto Deploy**: مفعّل
3. **Region**: اختر الأقرب لك

---

## 💰 الاستخدام المجاني

- **500 ساعة/شهر** مجاناً
- يكفي لتشغيل البوت ~20 يوم متواصل
- لتشغيل 24/7، أضف بطاقة ائتمان (تحصل على $5 شهرياً)

---

## 🔄 تحديث البوت

إذا أردت تحديث الكود:

```bash
# عدل الملفات ثم
git add .
git commit -m "Update bot"
git push
```

Railway سيعيد النشر تلقائياً!

---

## ❓ مشاكل شائعة

**البوت لا يعمل؟**
- تحقق من Logs
- تأكد من Procfile: `worker: python paypal_bot_english.py`

**خطأ في المكتبات؟**
- تحقق من requirements.txt
- أعد النشر

**البوت يتوقف؟**
- تحقق من الساعات المتبقية في Usage
- أضف بطاقة ائتمان للحصول على رصيد إضافي

---

## 🎉 تم!

الآن البوت يعمل على Railway 24/7!

**لأي استفسار، راجع RAILWAY_GUIDE.md للدليل الكامل**

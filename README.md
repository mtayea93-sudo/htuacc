# حسابات مرضى الوحدة العلاجية

موقع لمتابعة حسابات مرضى الوحدة العلاجية: نفقة / تأمين / اقتصادي / تكافل — مع تسجيل الصرف بالتاريخ وخصم تلقائي من إجمالي القرار أو عدد الأكياس، ونهاية النفقة تتحسب تلقائي بعد 5 شهور ونص، وإحصائية شهرية للأكياس مغسول/فلتر والمستفيدين بدون تكرار.

- الدومين: htuacc.mtayea.com (CNAME → GitHub Pages)
- مبني بملف واحد index.html + Firebase Realtime Database (مشروع sakrlab2026، عقدة htuacc/)
- الباسورد الافتراضي: mhmdayea1993 (يتغير من الإعدادات)

## الملفات
- index.html — التطبيق كامل
- sw.js — Service Worker (network-first، كاش hta-v2)
- version.json — رقم الإصدار (لازم يطابق var V جوه index.html)
- manifest.json + icon-192.png + icon-512.png — PWA
- CNAME — الدومين

## عند أي تعديل
1. عدّل index.html وغيّر `var V` لرقم جديد
2. حدّث version.json بنفس الرقم
3. ارفع الملفين على GitHub — الموقع بيتحدث تلقائي

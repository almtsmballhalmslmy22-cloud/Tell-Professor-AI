Tell Professor AI - ملفات المشروع
=================================

مهم:
هذه ملفات المشروع المصدرية الجاهزة للبناء، وليست ملفات EXE أو APK النهائية.
لا يمكن ضمان عمل Gemini قبل اختبار اتصال Google Apps Script. إذا ظهر CORS أو Failed to fetch، يلزم إعداد وسيط API مستضاف. لا تضع مفتاح Gemini داخل www/app.js أو أي ملف يوزع على الأجهزة.

تشغيل سريع على الكمبيوتر:
1) فك ضغط المجلد.
2) افتح CMD داخل المجلد.
3) نفّذ: npm install
4) نفّذ: npm start

إنشاء نسخة ويندوز المحمولة:
1) نفّذ: npm run win:portable
2) بعد نجاح البناء ستجد ملف EXE داخل مجلد release.
3) انسخ ملف EXE إلى الفلاشة. قد يحتاج Windows إلى السماح بتشغيل تطبيق غير موقّع.

إنشاء نسخة Android:
1) ثبّت Android Studio و Android SDK.
2) نفّذ: npm install
3) نفّذ: npx cap add android
4) نفّذ: npx cap sync android
5) نفّذ: npx cap open android
6) من Android Studio اختر Build > Build Bundle(s) / APK(s) > Build APK(s).
7) ملف APK يظهر عادة داخل android/app/build/outputs/apk/debug/

ملاحظات:
- الكمبيوتر المستهدف Windows 10 64-bit.
- Android APK يحتاج تثبيتًا على كل جهاز، مع السماح بتثبيت التطبيقات من مصدر موثوق.
- الاتصال بالإنترنت مطلوب لميزات Gemini.
- أدوات Vision وVoice وغيرها ظاهرة في الواجهة، لكن هذه النسخة الأولية لا تنفذ تحليل الصور أو الصوت بعد.
- لا تشارك رابط Apps Script أو أي مفاتيح خاصة في العلن إذا أضفت أسرارًا مستقبلًا.

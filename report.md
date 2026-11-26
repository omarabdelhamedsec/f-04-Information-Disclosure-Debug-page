# Information Disclosure on Debug Page

## الملخص والخطورة
* **الثغرة:** Information Disclosure (Exposed Debug Page / `phpinfo.php`)
* **الخطورة:** Medium to High (CVSS v3.1: `5.3`–`7.5` حسب حساسية المتغيرات المكشوفة)
* **المسار المتأثر:** `GET /cgi-bin/phpinfo.php`

## الاستكشاف (Reconnaissance) وإيه اللي حصل؟
أثناء فحص استجابات التطبيق وتتبع الكود المصدري لصفحات الموقع في `Burp Suite`، ظهر تعليق HTML بيحتوي على رابط لصفحة تصحيح أخطاء (`/cgi-bin/phpinfo.php`). الصفحة دي متاحة للعامة من غير أي صلاحيات وبتعرض إعدادات السيرفر ومتغيرات البيئة (`Environment Variables`)، واللي كان من ضمنها مفتاح سري حساس (`SECRET_KEY`).

## إثبات الثغرة (PoC)
1. بعد اكتشاف مسار صفحة التصحيح من خلال فحص كود الصفحة في `Burp Suite`، بعتّ طلب مباشر للمسار `/cgi-bin/phpinfo.php` وفتحت الصفحة في المتصفح، وظهر جدول `Environment` اللي كشف قيمة `SECRET_KEY`:

GET /cgi-bin/phpinfo.php HTTP/2
Host: <lab-id>.web-security-academy.net

<img width="1920" height="1080" alt="Screenshot 2026-11-26 193230" src="https://github.com/user-attachments/assets/21f519c7-ccd9-4dc3-83c0-ba64affa487b" />

2. سلمت قيمة الـ `SECRET_KEY` المستخرجة في صفحة اللاب واتحل اللاب بنجاح:
   <img width="1920" height="1080" alt="Screenshot 2026-11-26 193638" src="https://github.com/user-attachments/assets/c1202596-e3a6-42e5-a184-719ad385f73c" />



## التأثير
كشف صفحات التصحيح (`Debug Pages`) ومتغيرات البيئة بيسمح للمهاجم بالوصول لمفاتيح تشفير حساسة (`SECRET_KEY`)، بيانات اتصال قواعد البيانات، أو مسارات النظام الداخلية، واللي ممكن تُستخدم في تزوير الجلسات (`Session Forgery`) أو تنفيذ هجمات أخطر.

## الحل المقترح
* حذف أو تعطيل جميع صفحات التصحيح والاختبار (`phpinfo.php` أو ما شابهها) في بيئة الإنتاج (`Production Environment`) قبل النشر.
* منع الوصول للمسارات الإدارية أو الحساسة على مستوى السيرفر وتقييدها بـ Authentication وصلاحيات صارمة.
*

# إدارة السيارات والصيانة

## الطريقة الأولى: بناء APK دون تثبيت برامج (GitHub)
1. أنشئ حساباً على github.com ثم مستودعاً جديداً (New repository).
2. فك ضغط المشروع وارفع محتوياته (Add file ← Upload files).
3. تأكد من وجود الملف `.github/workflows/build.yml`. المجلدات التي تبدأ بنقطة قد لا تُرفع؛ عندها أنشئه من Add file ← Create new file بالاسم نفسه والصق محتواه.
4. افتح تبويب Actions وانتظر انتهاء APK، ثم نزّل `car-care-apk` من Artifacts.

## الطريقة الثانية: على جهازك
ثبّت Flutter وAndroid Studio، ثم نفّذ `flutter doctor`، وداخل مجلد المشروع:

    flutter create --platforms=android --project-name car_care .
    (احذف test/widget_test.dart)
    flutter pub get
    flutter test
    flutter run
    flutter build apk --release

الملف الناتج: build/app/outputs/flutter-apk/app-release.apk

## التثبيت
انقل APK إلى الهاتف، افتحه، واسمح بالتثبيت من هذا المصدر.

## الاستخدام
أضف سيارة، واضغط عليها في تبويب السيارات لاختيارها، ثم أضف التموين والصيانة بزر +.
للحذف في قوائم التموين والصيانة اضغط مطولاً. علامة ✓ تسجّل تغييراً جديداً.
معدل الاستهلاك يظهر بعد تعبئتين كاملتين للخزان.

## تنبيه قبل التحديث
نسخ GitHub تُوقَّع بمفتاح مؤقت، فقد يطلب التحديث حذف التطبيق أولاً.
خذ نسخة احتياطية (من القائمة العلوية) واحفظها قبل ذلك.

## لم يُنفَّذ بعد
الإشعارات، التقارير الشهرية والسنوية والرسوم البيانية، تصدير PDF وExcel.

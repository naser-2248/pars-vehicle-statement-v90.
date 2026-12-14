پروژه اندروید سامانه صورت‌وضعیت خودروی پارس - نسخه ۹۰

این پروژه سورس آماده باز شدن در Android Studio است و فایل HTML نسخه ۹۰ را به‌صورت محلی داخل assets قرار می‌دهد.

روش ساخت APK:
۱) Android Studio را نصب و اجرا کنید.
۲) پوشه ParsVehicleStatementV90 را با گزینه Open باز کنید.
۳) در صورت درخواست، Android SDK Platform 35 و Android Gradle Plugin/Gradle موردنیاز را نصب کنید.
۴) از منوی Build گزینه Build Bundle(s) / APK(s) و سپس Build APK(s) را انتخاب کنید.
۵) خروجی معمولاً در app/build/outputs/apk/debug/app-debug.apk قرار می‌گیرد.

شناسه برنامه: ir.damavand.parsvehicle
نسخه: 90.0 (versionCode 90)
حداقل اندروید: Android 6.0 (API 23)

توجه: این محیط فاقد Android SDK، Gradle و ابزارهای بسته‌بندی APK است و دسترسی شبکه نیز برای دریافت آن‌ها برقرار نیست؛ بنابراین APK در اینجا ساخته یا آزمایش نشده است. این بسته، پروژه ساخت APK است و خود فایل APK نیست.


ساخت خودکار APK با GitHub Actions (ویژه نسخه ۹۰)

۱) این ZIP را استخراج کنید.
۲) تمام محتویات پوشه pars_vehicle_statement_v90_android_project را در ریشه یک مخزن جدید GitHub بارگذاری کنید؛ خود پوشه والد را دوباره داخل مخزن قرار ندهید.
۳) پس از بارگذاری، در مخزن به زبانه Actions بروید.
۴) گردش‌کار Build Pars Vehicle APK را انتخاب کنید و روی Run workflow بزنید. اگر زبانه Actions نمایش داده نشد، از Settings مخزن، بخش Actions > General، اجازه اجرای Actions را فعال کنید.
۵) پس از پایان موفق اجرا، همان اجرای workflow را باز کنید و در پایین صفحه، بخش Artifacts، فایل ParsVehicle-v90-debug-apk را دانلود کنید.
۶) ZIP دانلودشده را در گوشی استخراج و فایل app-debug.apk را نصب کنید. ممکن است اندروید برای نصب از این منبع اجازه بخواهد.

با هر بار Push به شاخه main یا master نیز ساخت خودکار اجرا می‌شود.
این workflow نسخه debug می‌سازد؛ برای انتشار عمومی یا به‌روزرسانی نصب قبلی با امضای یکسان، باید بعداً نسخه release و کلید امضای اختصاصی تنظیم شود.

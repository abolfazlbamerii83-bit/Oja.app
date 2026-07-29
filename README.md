# اوجا — پکیج ساخت APK/AAB اندروید 🤖

این پوشه همه‌چیز لازم برای تبدیل اپلیکیشن وب «اوجا» به **فایل نصبی اندروید** (APK برای تست و AAB برای انتشار در کافه‌بازار/گوگل‌پلی) را دارد. هستهٔ اپ همان `index.html` تک‌فایلی است که با **Capacitor 7** داخل یک WebView نیتیو اجرا می‌شود.

## ساختار پوشه

```
oja-app/
├─ www/index.html        ← خودِ اپلیکیشن (نسخهٔ کامل اوجا)
├─ capacitor.config.json ← تنظیمات: شناسه، نام، اسپلش، استاتوس‌بار
├─ package.json          ← پکیج‌ها و اسکریپت‌ها
├─ resources/            ← آیکون 1024 + آداپتیو + اسپلش 2732 (طراحی‌شده برای اوجا)
├─ android/              ← پروژهٔ نیتیو اندروید (آماده برای Android Studio)
└─ .github/workflows/android.yml ← بیلد ابری خودکار APK/AAB
```

## ۳ راه برای ساخت APK

### راه ۱ — بیلد ابری با گیت‌هاب (بدون نصب هیچ‌چیز) ☁️
۱. محتوای این پوشه را در یک مخزن گیت‌هاب قرار بده و Push کن.
۲. برو به تب **Actions** → بیلد خودش شروع می‌شود.
۳. فایل `app-debug.apk` را از بخش **Artifacts** دانلود کن و روی گوشی نصب کن.
۴. برای نسخهٔ انتشار (AAB امضاشده)، سه Secret طبق کامنت‌های داخل `android.yml` بساز.

### راه ۲ — روی کامپیوتر خودت 💻
نیازمندی: **Node 20+** و **Android Studio** (به‌همراه Android SDK).

```bash
cd oja-app
npm install          # نصب پکیج‌ها
npx cap sync android # کپی آخرین نسخهٔ www داخل پروژهٔ اندروید
npx cap open android # باز شدن در Android Studio
```

بعد داخل Android Studio:
- **APK تست:** منوی Build → Build Bundle(s)/APK(s) → Build APK(s)
- **AAB انتشار:** منوی Build → Generate Signed Bundle/APK → ساخت keystore و خروجی AAB

### راه ۳ — خط فرمان (بدون باز کردن Android Studio)
```bash
cd oja-app/android
./gradlew assembleDebug     # خروجی: app/build/outputs/apk/debug/app-debug.apk
./gradlew bundleRelease     # خروجی: app/build/outputs/bundle/release/app-release.aab
```
(روی ویندوز به‌جای `./gradlew` بنویس `gradlew.bat`)

## امضای نسخهٔ انتشار (الزام بازار/گوگل‌پلی)
```bash
keytool -genkey -v -keystore oja-release.keystore -alias oja -keyalg RSA -keysize 2048 -validity 10000
```
سپس در `android/app/build.gradle` بلاک `signingConfigs` را فعال کن (نمونه‌اش داخل ورک‌فلوی گیت‌هاب هست).
⚠️ فایل keystore را جایی امن نگه دار؛ گمشدنش یعنی دیگر نمی‌توانی آپدیت بدهی.

## قبل از انتشار — چک‌لیست ✅
- [ ] **شناسهٔ بسته:** در `capacitor.config.json` مقدار `appId` را از `ir.oja.study` به دامنهٔ خودت تغییر بده (مثل `com.example.oja`)، بعد `android` را دوباره بساز یا applicationId را در `android/app/build.gradle` اصلاح کن.
- [ ] **شناسهٔ سروش:** در `www/index.html` متغیر `SOROUSH_ID = '@YOUR_ID'` را با شناسهٔ واقعی‌ات عوض کن.
- [ ] **نسخه:** در `android/app/build.gradle` مقدار `versionCode` (عدد صعودی) و `versionName` را برای هر انتشار زیاد کن.
- [ ] تست روی گوشی واقعی (API 24+ / اندروید ۷ به بالا پشتیبانی می‌شود).

## به‌روزرسانی محتوای اپ 🔄
وقتی `index.html` اصلی (داخل پوشهٔ `oja/`) را ویرایش کردی:
```bash
cp ../oja/index.html www/index.html
npx cap sync android
```
و نسخه را یکی بالا ببر و دوباره خروجی بگیر.

## طراحی آیکون و اسپلش 🎨
همهٔ آیکون‌ها/اسپلش‌ها در همهٔ تراکم‌های اندروید تولید شده‌اند. اگر خواستی عوضشان کنی، فایل‌های منبع را در `resources/` جایگزین کن و بزن:
```bash
npx capacitor-assets generate --android
```

## نکات فنی
- اپ کاملاً **آفلاین** است؛ هیچ سروری لازم ندارد و داده‌ها روی گوشی ذخیره می‌شوند.
- لینک‌های خارجی (مثل سروش) خودکار در مرورگر گوشی باز می‌شوند.
- پلاگین‌های استفاده‌شده: `@capacitor/splash-screen` و `@capacitor/status-bar` (رنگ‌بندی‌شده با گرادیانت برند اوجا).

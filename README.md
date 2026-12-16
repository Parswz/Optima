<div align="center">

<img src="optima-logo-light.svg#gh-light-mode-only" width="260" alt="Optima">
<img src="optima-logo-dark.svg#gh-dark-mode-only" width="260" alt="Optima">

# Optima

**بهینه‌ساز عکس، موزیک و ویدیو — کاملاً داخل مرورگر، بدون آپلود**

Shrink images, GIFs, music and video before you upload them. Everything runs locally in your browser.

</div>

![before/after](screenshots/02-desktop-before-after.png)

## ✨ امکانات

- **مقایسه‌ی قبل و بعد همیشه روی صفحه** — اسلایدر مقایسه، حالت «تفاوت» (نقشه‌ی حرارتی) و زوم ۱۰۰٪ / ۲۰۰٪
- **کنترل دستی** — کیفیت و اندازه رو خودت با اسلایدر تنظیم می‌کنی و نتیجه همون لحظه نشون داده می‌شه
- **گزینه‌ها بر اساس نوع فایل** — عکس، ویدیو و موزیک هرکدوم تنظیمات مخصوص خودشون رو دارن
- **گیف متحرک** — فریم‌به‌فریم بهینه می‌شه و حرکتش حفظ می‌شه (با گزینه‌ی نصف کردن فریم‌ها)
- **هر نوع فایلی رو قبول می‌کنه** — چیزی که قابل فشرده‌سازی نباشه بدون تغییر برمی‌گرده
- **دانلود عادی** — تکی یا «دانلود همه»، بدون ZIP
- **حریم خصوصی** — هیچ فایلی از دستگاهت خارج نمی‌شه، هیچ سروری وجود نداره
- **دو زبانه (فارسی و English)** با دکمه‌ی تغییر زبان بالای صفحه، تم روشن و تیره، مناسب موبایل و دسکتاپ
- فقط **یک فایل HTML** — بدون نصب، بدون وابستگی

| دسکتاپ (تیره) | موبایل | حالت تفاوت |
|---|---|---|
| ![](screenshots/03-desktop-dark.png) | <img src="screenshots/05-mobile.png" width="220"> | ![](screenshots/04-desktop-diff.png) |

## 🚀 استفاده

1. فایل [`index.html`](index.html) رو دانلود کن (Raw → ذخیره، یا Code → Download ZIP)
2. با مرورگر باز کنش (دوبار کلیک)
3. فایل‌ها رو بکش و رها کن، تنظیمات رو با اسلایدرها عوض کن و دانلود کن

نسخه‌ی آنلاین (GitHub Pages): `https://parswz.github.io/optima-/`

> برای فونت وزیرمتن اینترنت لازمه؛ بدون اینترنت هم کار می‌کنه ولی با فونت پیش‌فرض سیستم.

## 🧩 چه چیزی چطور فشرده می‌شه

| نوع | روش |
|---|---|
| عکس JPEG/PNG/WebP/… | بازکدگذاری با کیفیت دلخواه (JPEG یا WebP) + کوچک‌کردن ابعاد؛ اگه خروجی بزرگ‌تر شد فایل اصلی نگه داشته می‌شه |
| گیف متحرک | رمزگشایی با WebCodecs، پالت مشترک، ذخیره‌ی فقط بخش‌های تغییرکرده‌ی هر فریم |
| MP3 | پاک‌کردن تگ‌ها و کاور سنگین بدون دست‌زدن به صدا؛ یا بازکدگذاری با بیت‌ریت دلخواه |
| ویدیو و صدا | بازکدگذاری با `MediaRecorder` (WebM/Opus) در لحظه |
| بقیه فایل‌ها | بدون تغییر |

**محدودیت‌ها:** ویدیو و صدا به‌صورت بلادرنگ پردازش می‌شن (مدت پردازش ≈ طول فایل). PNG/WebP/AVIF متحرک دست‌نخورده می‌مونن. گیف نیاز به مرورگر مبتنی بر Chromium (Chrome، Edge، Brave…) داره.

## English

Optima is a single-file, client-side optimizer for images, animated GIFs, audio and video with a permanent before/after viewer, manual quality/size sliders per file type, and plain individual downloads (no ZIP). Open `index.html` in any modern browser. Nothing is uploaded anywhere.

## 📄 License

MIT © Parswz

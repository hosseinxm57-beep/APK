# ⚔️ Warfront — وارفرانت

<div dir="rtl">

بازی استراتژیک اندرویدی وارفرانت؛ بر پایه‌ی OpenFront، با گیم‌مودهای تاریخی و بازی چندنفره‌ی محلی بدون اینترنت.

</div>

Warfront is an Android real-time strategy game based on [OpenFront](https://github.com/openfrontio/OpenFrontIO), extended with historically accurate game modes and offline local multiplayer over Bluetooth and WiFi — no internet needed.

> 📱 **Android only** · Package: `com.hossein.xrmee_front` · Min Android: 6.0 (API 23)

## 👤 About the creator / درباره سازنده

<div dir="rtl">

**تیم BXR** یک تیم سه‌نفره است:

- **حسین ایکسارمی (Hossein xrmee)** — برنامه‌نویس کل پروژه
- **عضو ناشناس ۱** — ناشناس
- **عضو ناشناس ۲** — ناشناس

</div>

**Team BXR** is a 3-person team:

- **Hossein xrmee (حسین ایکسارمی)** — programmer of the whole project
- **Anonymous member 1** — anonymous
- **Anonymous member 2** — anonymous

## 📖 About the project / درباره پروژه

<div dir="rtl">

این پروژه حدود دو روز پیش (اواخر دسامبر ۲۰۲۶) شروع شد. اوپن‌فرونت یه سری چیزها رو نداشت، پس تیم BXR اون‌ها رو اضافه کرد و وارفرانت خودش رو ساخت.

چیزی که بیشتر از همه بهش افتخار می‌کنیم، شبیه بودن بازی به واقعیته؛ وارفرانت رو خیلی شبیه به واقعیت ساختیم.

</div>

This project started about two days ago (late December 2026). OpenFront was missing some things, so Team BXR added them and built its own Warfront.

What we are proudest of is the realism — we made Warfront very close to reality.

---

## ✨ Features / امکانات

### 🎮 Game modes / گیم‌مودها
- **OpenFront (main mode)** — the original mode, untouched.
- **WWI — جنگ جهانی اول** (1914, 56 controllers, era borders & flags)
- **WWII — جنگ جهانی دوم** (1941, 66 controllers)
- **Cold War (Duel) — جنگ سرد (دوئل)** (1985, USA vs USSR)
- **Achaemenid Empire — هخامنشی** (500 BCE, empire at its greatest extent)
- **Modern era — دوران مدرن** (present day, 258 controllers, 9 nuclear states, atomic bombs)

### 🗺️ Historical accuracy / دقت تاریخی
- Era-accurate borders, flags, country names and starting assets (troops, gold, cities, factories, ports, fleets).
- Pick your country on the era map, with a 5–10 second window to change your pick before the game starts.

### 🔫 Weapons / سلاح‌ها
- **12 weapon/item fields** in every era (expanded from 8), all filled.
- Exact era weapon names in Persian and English, with realistic scaled damage, cost and production time.
- Era-appropriate items only — no modern units in ancient modes. Artillery does not add population.

### 👥 Local multiplayer / چندنفره محلی
- Separate **«گیم‌مود چندنفره»** mode over **Bluetooth and WiFi**, fully offline.
- Host picks era/map/mode; max players defaults to the number of countries, with an option to allow more.
- In-game pairing, reconnect with backoff, latency-tolerant orders.

### 🌙 Interface / ظاهر
- Simple OpenFront-like GUI: one plain, soft background colour (no background picture behind text, light theme is not bright white), readable text, **dark / light / auto** theme.
- Complete settings: appearance, sound, graphics quality, labels, map sensitivity, vibration, alerts.
- Persian (فارسی) and English.

### 🔄 In-app updates / آپدیت داخل برنامه
- The app checks this repository's GitHub Releases and offers to download and install a newer APK when one is published.

---

## 📥 Install / نصب

<div dir="rtl">

۱. از بخش **Releases** همین ریپو، فایل APK آخرین نسخه را دانلود کنید.
۲. روی گوشی اندرویدی نصبش کنید (اگر پرسید، اجازه‌ی نصب از این منبع را بدهید).
۳. اگر نسخه‌ی قدیمی با امضای متفاوت نصب است، اول آن را حذف کنید، بعد نسخه‌ی جدید را نصب کنید.

</div>

1. Download the APK from this repo's **Releases** page.
2. Install it on your Android phone (allow "install from this source" if asked).
3. If an older build with a different signature is installed, uninstall it first.

---

## 🛠️ Build from source / ساخت از سورس

Prerequisites: Node.js 24, npm 12, JDK 21, Android SDK 35.

```bash
# Web/game bundle
npm run inst        # NOT npm install — uses npm ci --ignore-scripts
npm run build       # production web build

# Android APK (Gradle)
cd android-app
./gradlew assembleDebug
```

> ⚠️ Signing: `android-app/app/build.gradle` expects a private signing properties file (`~/.android/xrmee-front-signing.properties` or `$XRMEE_FRONT_SIGNING_PROPERTIES`). The keystore is **never** committed to this repo. Without the original key, a locally built APK will not update over an existing install — uninstall first.

---

## 📂 Project layout

| Path | What |
|---|---|
| `src/` | Game client + core (TypeScript) |
| `android-app/` | Android WebView wrapper, Bluetooth/WiFi local link, updater (Java) |
| `resources/` | Maps, flags, languages, era data |
| `tests/` | Unit tests |
| `docs/` | Extra documentation |

## 📜 License / مجوز

**Copyright © 2026 Team BXR. All rights reserved.**
Creator / سازنده: **Hossein xrmee (حسین ایکسارمی)** — programmer of the whole project. Team BXR is a 3-person team.

<div dir="rtl">

نام «Warfront / وارفرانت»، نام و نشان «Team BXR / تیم BXR»، لوگو و آیکون وارفرانت و محتوای اصلی تیم BXR متعلق به تیم BXR است و همه حقوقش محفوظ است. بدون اجازه‌ی کتبی تیم BXR کپی نکنید و به اسم خودتان منتشر نکنید.

</div>

The Warfront name, Team BXR name/mark, Warfront logo/icon and Team BXR's original Warfront content belong to Team BXR, all rights reserved. Do not copy them or publish them under your own name without written permission from Team BXR. See [COPYRIGHT.md](COPYRIGHT.md).

Based on OpenFront: OpenFront source code remains under **AGPL-3.0** (see [LICENSE](LICENSE)), OpenFront assets under **CC BY-SA 4.0** (see [LICENSE-ASSETS](LICENSE-ASSETS)). Copyright notices of OpenFront and contributors are preserved, and distributed APKs offer the corresponding source under the AGPL. The Team BXR notice above does not remove those licences.

## 🚀 Releases

- **v2.1** (latest) — Persian text fixed (correct RTL, readable, Vazirmatn font); colourful bigger era flags, old-era look with the year; hold an item for 5 seconds to see its explanation (name, damage and more); all ads removed completely (ad pictures and ad code deleted) and the game is lighter. / فارسی درست شد (راست‌به‌چپ و خوانا، فونت وزیرمتن)؛ پرچم‌های رنگی و بزرگ‌تر دوران‌ها با سال همان دوران؛ نگه داشتن ۵ ثانیه روی هر وسیله توضیحش را نشان می‌دهد؛ تبلیغات کامل حذف شدن و بازی سبک‌تر شد. Download: [Warfront-v2.1.apk](https://github.com/hosseinxm57-beep/APK/releases/download/v2.1/Warfront-v2.1.apk). Installs over older versions as an in-app update; old versions update directly to the latest.
- **v2.0** — simple clean GUI, Persian by default (changeable in Settings), more Settings options; Start Game opens game modes (WWI, WWII, Achaemenid, Modern era, جنگ سرد (دوئل)); tapping a mode opens the normal OpenFront settings with that mode's options; long-press a mode for 5 seconds for its explanation; map shows only era flags (no country names), accurate terrain (green/desert/snow) with blue water, pretty Vazirmatn Persian font. / ظاهر ساده و تمیز، فارسی پیش‌فرض، تنظیمات بیشتر؛ شروع بازی گیم‌مودها را باز می‌کند؛ نگه داشتن ۵ ثانیه توضیح می‌دهد؛ روی نقشه فقط پرچم دوران، زمین واقعی و آب آبی، فونت وزیرمتن. Download: [Warfront-v2.0.apk](https://github.com/hosseinxm57-beep/APK/releases/download/v2.0/Warfront-v2.0.apk). Installs over older versions as an in-app update; old versions update directly to the latest.
- **v1.9** — owner panel with blue tick; old versions (including v1.0) update directly to the latest version in-app. / پنل اونر با تیک آبی؛ نسخه‌های قدیمی (حتی ۱.۰) مستقیم به آخرین نسخه آپدیت می‌شن. Download: [Warfront-v1.9.apk](https://github.com/hosseinxm57-beep/APK/releases/download/v1.9/Warfront-v1.9.apk). Installs over v1.8/v1.7/v1.6/v1.5/v1.0 as an in-app update.
- **v1.8** — username change is free/local, no store prompt; audit fixes (multiplayer version check, rotation, Bluetooth/WiFi cap); © Team BXR copyright notice. / تغییر نام کاربری رایگان شد، دیگه فروشگاه نمی‌خواد؛ رفع باگ‌ها؛ اطلاعیه کپی‌رایت تیم BXR. Download: [Warfront-v1.8.apk](https://github.com/hosseinxm57-beep/APK/releases/download/v1.8/Warfront-v1.8.apk). Installs over v1.7/v1.6/v1.5/v1.0 as an in-app update.
- **v1.7** — simpler OpenFront-like GUI, background picture removed so text is easy to read, background is one plain soft colour (not too bright) in light and dark mode, stronger readable text, calmer buttons. Keeps v1.6 Check for Update + landscape buttons. / ظاهر ساده‌تر مثل OpenFront، عکس پس‌زمینه حذف شد تا نوشته‌ها خوانا بشن، پس‌زمینه ساده و ملایم و نه خیلی روشن، نوشته‌های خواناتر. دکمه چک آپدیت و افقی کردن نسخه ۱.۶ سر جاشه. Download: [Warfront-v1.7.apk](https://github.com/hosseinxm57-beep/APK/releases/download/v1.7/Warfront-v1.7.apk). Installs over v1.6/v1.5/v1.0 as an in-app update.
- **v1.6** — Settings shows current version with a Check for Update button, plus a big make-landscape (horizontal) button. / تنظیمات نسخه فعلی و دکمه چک کردن آپدیت و دکمه بزرگ افقی کردن بازی. Download: [Warfront-v1.6.apk](https://github.com/hosseinxm57-beep/APK/releases/download/v1.6/Warfront-v1.6.apk). Installs over v1.5/v1.0 as an in-app update.
- **v1.5** — simple OpenFront-style GUI, readable text, clean background, new icon, updates section, © Team BXR. Download: [Warfront-v1.5.apk](https://github.com/hosseinxm57-beep/APK/releases/download/v1.5/Warfront-v1.5.apk). Installs over v1.0; v1.0 shows it as an in-app update.
- **v1.0** — first Warfront release: historical eras, modern mode, 12 weapon fields, dark mode + full settings, separate Bluetooth/WiFi multiplayer mode, in-app GitHub update check.

---

<div align="center">

**© Team BXR — تیم BXR (تیم سه‌نفره / 3-person team)**  
**Hossein xrmee — حسین ایکسارمی (برنامه‌نویس کل پروژه / programmer of the whole project) + ۲ عضو ناشناس / 2 anonymous members**

</div>

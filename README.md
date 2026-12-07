# Tungi Dunyo (Night World) — Android o'yini

16:9 (landscape), to'liq ekran, birinchi shaxs ko'rinishidagi tungi dunyo: osmonda yulduzlar va Somon yo'li, to'lin oy, o'rmon, tepaliklar, oqib turgan daryo, uchqunlar (kuygichlar). Tanasiz — faqat siz "ko'zsiz" yurasiz.
Hammasi qurilmaning o'zida (internetsiz) yaratiladi. Tashqi kutubxona yo'q — toza WebGL.

## Boshqaruv
| Harakat | Qanday |
|---|---|
| Yurish | Ekranning **chap yarmini** bosib, barmoqni suring (joystik) |
| Yugurish | Joystikni oxirigacha suring |
| Atrofga qarash | **O'ng yarmida** barmoqni suring |
| Daryodan kechish | Daryo tubi sayoz, kechib o'tsa bo'ladi (sekinroq yuradi) |
| Ovoz | O'ng yuqoridagi 🔊 tugmasi |
| FPS | O'ng yuqoridagi `FPS` tugmasi |

Kompyuter brauzerida sinash uchun: `app/src/main/assets/index.html` ni oching — **WASD** yurish, sichqoncha bilan tortib qarash, **Shift** yugurish.

## GitHub orqali APK yig'ish (kompyuter shart emas)
1. GitHub'da yangi repozitoriy yarating (masalan `NightWorld`).
2. Shu papkadagi **hamma fayllarni** (yashirin `.github` papkasi bilan) repozitoriyga yuklang.
   Telefondan yoki brauzerdan "Add file → Upload files" ishlatsangiz `.github/workflows/build.yml` fayli ham borligiga ishonch hosil qiling.
   Terminal bilan:
   ```bash
   git init && git add . && git commit -m "Night World"
   git branch -M main
   git remote add origin https://github.com/<login>/NightWorld.git
   git push -u origin main
   ```
3. Repozitoriyda **Actions** bo'limiga kiring — "Build APK" avtomatik ishga tushadi (3–6 daqiqa).
4. APK'ni olish:
   - **Releases → Latest build → `NightWorld-debug.apk`** (telefondan to'g'ridan-to'g'ri yuklab olsa bo'ladi), yoki
   - Actions → tugagan ish → **Artifacts → NightWorld-APK**.
5. Telefonda APK'ni oching va "Noma'lum manbalardan o'rnatish"ga ruxsat bering.

> Qo'lda ishga tushirish: Actions → Build APK → **Run workflow**.

## Android Studio bilan
`File → Open` orqali shu papkani oching, "Run" bosing. (Gradle 8.7+, JDK 17.)

## Fayllar
- `app/src/main/assets/index.html` — sahifa, yuklanish ekrani, HUD
- `app/src/main/assets/game.js` — butun o'yin (relyef, daraxtlar, daryo, osmon shaderlari, ovoz, boshqaruv)
- `app/src/main/java/.../MainActivity.java` — to'liq ekran landscape WebView
- `.github/workflows/build.yml` — APK yig'uvchi

## Sozlash
`game.js` boshidagi qiymatlar:
- `MOON_EL`, `MOON_COL`, `FOG_DEN` — oy balandligi/rangi, tuman zichligi
- `trees.length < 2300` — daraxtlar soni; `n < 16000` — o't tuplari soni
- `SEED` — boshqa dunyo uchun raqamni o'zgartiring
O'yin FPS pasaysa, ekran aniqligini o'zi avtomatik kamaytiradi.

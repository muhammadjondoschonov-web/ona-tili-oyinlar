# Ona Tili Metod-Bank — GitHub Pages (Faqat 7 ta o'yin)

Ushbu papkada ma'lumotlar bazasisiz ishlaydigan **7 ta mustaqil HTML5 o'yin** jamlangan.

## GitHub Pages'ga chiqarish bo'yicha yo'riqnoma (3 daqiqa)

1. GitHub'da (`muhammadjondoschonov-web`) yangi **Public** repozitoriy yarating:
   - Nomi: **`ona-tili-oyinlar`**
   - *Initialize with README* ni belgilamang.
2. Kompyuteringizda PowerShell orqali shu papka ichida quyidagi buyruqlarni bajaring:
   ```powershell
   cd "d:\metod bank\github-pages-oyinlar"
   git init
   git branch -M main
   git add .
   git commit -m "7 ta ona tili HTML5 o'yinlari"
   git remote add origin https://github.com/muhammadjondoschonov-web/ona-tili-oyinlar.git
   git push -u origin main
   ```
3. GitHub'da **`ona-tili-oyinlar`** repozitoriyi ichida:
   - **Settings → Pages** bo'limiga kiring.
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` va `/ (root)` ni tanlab **Save** bosing.
4. 1–2 daqiqadan so'ng barcha o'yinlar doimiy `https://` manzilda ishga tushadi:
   - Bosh sahifa: `https://muhammadjondoschonov-web.github.io/ona-tili-oyinlar/`
   - `tom-ona-tili-ustasi.html`
   - `beauty-studio-ot.html`
   - `baliq-tutish.html`
   - `qushlar-parvozi.html`
   - `soz-ninja.html`
   - `maqol-blast.html`
   - `mehnatkash-dehqonlar.html`

> Agar boshqa repo nomi tanlasangiz, saytdagi «QR-kod» oynasida URL manzilini o'zgartirishingiz yoki `.env.local` ga `NEXT_PUBLIC_GAMES_PUBLIC_URL=...` qo'shishingiz mumkin.


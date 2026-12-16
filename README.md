# FinTrace

Universitet va boshqa tashkilotlar uchun moliyaviy boshqaruvning interaktiv hackathon prototipi.

## Muammo

Bitta bank hisobvarag‘iga kelgan mablag‘larning moliyaviy manbasini, ichki budjetlarga ajratilishini, xarajatlar bilan bog‘liqligini va qoldig‘ini izchil kuzatish zarur. FinTrace alohida bank hisobvaraqlarini talab qilmaydigan virtual fondlar va budjet nazoratini taklif qiladi.

## Funksiyalar

- Manbalar bo‘yicha daromad, ajratma, sarf va qoldiq.
- Bir yoki bir nechta manbadan moliyalashtirish, budjet limiti va rezerv nazorati.
- Xarajat talabnomasi, tekshiruv, tasdiqlash va to‘lovni qayd etish.
- Oyliklar, yotoqxona, soliqlar, ijara, kommunal va tadbirlar rejalari.
- Noma’lum tushumlar tahlili, izohlanadigan dalillar, noyob to‘lov kodi va aniqlashtirish so‘rovi.
- Bank CSV importi, takroriy tranzaksiya nazorati, audit, hisobotlar va what-if ssenariy.

## Ishga tushirish

Hech qanday npm paketi yoki server o‘rnatish talab qilinmaydi. `index.html` faylini brauzerda oching yoki loyiha papkasida statik server ishga tushiring:

```bash
python -m http.server 8000
```

So‘ng `http://localhost:8000` manziliga kiring.

GitHub Pages orqali namoyish qilish uchun repozitoriya sozlamalarida **Pages → Deploy from a branch → main → / (root)** ni tanlang.

### Sinovlar

Node.js o‘rnatilgan bo‘lsa:

```bash
node tests/fintrace.test.cjs
```

## Loyiha tuzilishi

```
index.html                  # Veb-ilova
assets/
  style.css                 # Interfeys dizayni
  engine.js                 # Moliyaviy hisob va tranzaksiyalar
  university.js             # Universitet moliyasi
  uni-ui.js                 # Universitet sahifalari
  source-analysis.js        # Noma’lum tushumlar tahlili
  source-ui.js              # Tushumlarni tekshirish interfeysi
  app.js                    # Navigatsiya, sahifalar va amallar
docs/
  taqdimot.md               # Hakamlar uchun demo ssenariysi
  FinTrace_taqdimot_qollanmasi.docx # Word qo‘llanma
tests/
  fintrace.test.cjs         # Moliyaviy nazorat sinovlari
```

## Muhim cheklovlar

Bu ishga tushadigan prototip; haqiqiy universitetning moliyaviy ma’lumotlari ishlatilmagan. Ma’lumotlar brauzer localStorage xotirasida saqlanadi. Bank API, tashqi sun’iy intellekt, haqiqiy autentifikatsiya va serverdagi rollar ulanmagan. Soliq stavkalari namuna. Dastur haqiqiy bank pul o‘tkazmalarini bajarmaydi. Ishlab chiqarish muhitida xavfsiz server va integratsiya, ma’lumotlar himoyasi hamda professional tekshiruv zarur.

## Namoyish

[Taqdimot qo‘llanmasi](docs/taqdimot.md)

[Word qo‘llanma](docs/FinTrace_taqdimot_qollanmasi.docx)

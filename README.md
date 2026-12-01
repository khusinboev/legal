# legal — loyihalar uchun huquqiy hujjatlar

Barcha loyihalarimning maxfiylik siyosatlari, foydalanish shartlari va ommaviy ofertalari shu yerda saqlanadi
va GitHub Pages orqali ochiq manzilda turadi: **https://khusinboev.github.io/legal/**

## Tuzilma
```
index.html                  barcha loyihalar roʻyxati
<loyiha>/index.html         loyiha sahifasi (hujjatlar roʻyxati)
<loyiha>/privacy/           maxfiylik siyosati: index.html (tilni avtomatik tanlaydi), uz.html, en.html, ru.html
<loyiha>/terms/             foydalanish shartlari (kerak boʻlsa)
<loyiha>/oferta/            ommaviy oferta (pullik xizmatlar uchun, kerak boʻlsa)
_template/                  yangi loyiha uchun namuna ({{...}} joylarini toʻldiring)
```

## Mavjud hujjatlar
| Loyiha | Hujjat | Manzil (Play Console / App Store'ga shu yoziladi) |
| --- | --- | --- |
| Soʻzana (`uz.sozana.game`) | Maxfiylik siyosati | https://khusinboev.github.io/legal/sozana/privacy/ |
| Lindro (`uz.lindro.app`) | Maxfiylik siyosati | https://khusinboev.github.io/legal/lindro/privacy/ |

## Yangi loyiha qoʻshish
1. `_template/` ni nusxalang: `cp -r _template <loyiha-nomi>` (nom: kichik lotin harflari, tire bilan).
2. Fayllardagi `{{DEVELOPER_NAME}}`, `{{CONTACT_EMAIL}}`, `{{PRIVACY_URL}}`, `{{EFFECTIVE_DATE}}` va loyiha matnini
   (ilova nomi, paket nomi, qaysi SDK'lar qanday maʼlumot yigʻishi) haqiqatga moslab tahrirlang.
   Namuna Soʻzana uchun yozilgan (AdMob, Play Billing, lokal saqlash) — boshqa loyihada SDK'lar boshqacha boʻlsa,
   tegishli boʻlimlarni albatta qayta yozing.
3. `index.html` dagi `<!-- PROJECTS:START -->` … `<!-- PROJECTS:END -->` orasiga loyiha kartasini qoʻshing
   va yuqoridagi jadvalga qator yozing.
4. `git add -A && git commit -m "<loyiha>: maxfiylik siyosati" && git push` — 1–2 daqiqada sayt yangilanadi.

## Muhim
- Hujjat oʻzgarsa, sahifadagi "kuchga kirish sanasi"ni yangilang; eski versiya git tarixida qoladi.
- Bu hujjatlar yuridik maslahat emas; pullik xizmat (oferta) uchun yurist bilan tekshirib oling.

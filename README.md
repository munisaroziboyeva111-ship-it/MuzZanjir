# MuzZanjir — Cold-Chain IoT & Raqamli Harorat Pasporti (MVP)

Ushbu loyiha **Vercel** platformasiga qo'shimcha sozlamalarsiz to'g'ridan-to'g'ri yuklash uchun tartiblangan statik MVP veb-saytdir.

## Loyiha tuzilmasi

```text
├── index.html          # Asosiy sahifa (Landing + Jonli Panel + Pasport + ROI)
├── css/
│   └── styles.css      # Brend uslubi va moslashuvchan dizayn stillari
├── js/
│   ├── data.js         # Demo IoT sensorlar va Raqamli Harorat Pasportlari
│   └── app.js          # Jonli grafik, simulyator, QR tekshirgich va ROI hisoblagich
├── assets/
│   ├── logo.png        # Optimizatsiya qilingan shaffof PNG logotip
│   ├── logo-full.png   # Yuqori aniqlikdagi (1024x1024) shaffof PNG logotip
│   └── favicon.svg     # Vektor favicon
├── vercel.json         # Vercel marshrutlash va xavfsizlik sarlavhalari
├── package.json        # Loyiha metama'lumotlari
└── README.md           # Joylash bo'yicha qo'llanma
```

## Vercel ga joylash (3 ta eng oson usul)

### 1-usul: GitHub orqali (Tavsiya etiladi)
1. Arxivni kompyuteringizda papkaga oching.
2. GitHub'da yangi repozitoriy yarating va barcha fayllarni yuklang.
3. [vercel.com](https://vercel.com) saytiga kiring → **Add New → Project** → repozitoriyni tanlang.
4. **Framework Preset:** `Other` (avtomatik aniqlanadi), **Build Command:** bo'sh qoldiring, **Output Directory:** `.` (nuqta) qoldiring.
5. **Deploy** tugmasini bosing — 20 soniyada saytingiz HTTPS havola bilan ishga tushadi.

### 2-usul: Vercel CLI orqali (Kompyuter terminalidan)
Arxiv ochilgan papkada terminalni ochib quyidagi buyruqni yozing:
```bash
npx vercel --prod
```

### 3-usul: Mahalliy tekshirish
```bash
npx serve .
```

---
**Loyiha asoschilari:** Ro'ziboyeva Munisa va Abdrimova Lobarxon

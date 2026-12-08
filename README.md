# Candela Azerbaijan — website mockup

Klikləmə ilə gəzilə bilən HTML mockup (AZ / RU / EN). Tək fayldır: `index.html`.

- Səhifələr: Ana səhifə, Haqqımızda, Cihazlar (+ detal), Klinikalar (+ detal), Üstünlüklər, Əlaqə
- Təmiz URL-lər (History API): `/az/cihazlar`, `/ru/oborudovanie`, `/en/devices/{slug}` — `vercel.json` bütün yolları `index.html`-ə yönləndirir. Lokal baxış üçün `npx serve -s .` istifadə edin (file:// ilə açanda routing işləmir)
- Klinika məlumatları, telefonlar və cihaz mətnləri **nümunədir** — real məlumatlarla əvəz olunmalıdır
- Xəritə stilizə olunmuş placeholder-dir; real saytda Google Maps API istifadə olunacaq

Final layihə: Next.js + Tailwind CSS, statik data, Vercel.

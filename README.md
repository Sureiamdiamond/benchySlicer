<p align="center"><img src="img/benchy-slicer-og.png" alt="Benchy Slicer" width="720"></p>

# Benchy Slicer

**A 3D-printing slicer that runs entirely in your browser.** Open an STL, 3MF or OBJ file, arrange it, slice it, and get print time, filament use, weight, price and Marlin G-code. Nothing is uploaded: there is no server, no PHP and no database.

**▶ Try it live: [parsabanitaba.ir/slicer](https://parsabanitaba.ir/slicer/)**

### Features

- Load **STL / 3MF / OBJ**, move, rotate and scale models on the bed
- Cura-like print settings and **printer profiles** (tuned for the Creality Ender-3 V3 SE, works with other Marlin printers)
- **Supports** (normal and tree), bed adhesion, base
- **Cut / split** models with connectors, crop
- **Layer preview** before printing
- **Price estimate** from filament weight and print time
- **G-code export**
- Persian and English UI

**Built with:** JavaScript · Three.js · HTML/CSS · Python build script

---

### فارسی

اسلایسر تحت وب برای [@BenchyPrint](https://www.instagram.com/benchyprint/): فایل STL / 3MF / OBJ را باز کنید، اسلایس کنید و زمان پرینت، مصرف فیلامنت، وزن، قیمت و فایل G-code (Marlin) را بگیرید. کل اسلایس داخل مرورگر کاربر انجام می‌شود و به سرور، PHP یا دیتابیس نیازی ندارد.


## نسخهٔ زنده (ریشهٔ مخزن)

`index.html`، `.htaccess`، `lib/`، `fonts/` و `img/` در ریشه همان نسخه‌ای هستند که روی [parsabanitaba.ir/slicer](https://parsabanitaba.ir/slicer/) منتشر شده است. ساخت از `src/` با `build.py` هنوز جدا از این نسخه است و خروجی آن در `web/` و `dist/` می‌نشیند.

Root files (`index.html`, `.htaccess`, `lib/`, `fonts/`, `img/`) are the copy deployed at parsabanitaba.ir/slicer. The `src/` + `build.py` pipeline is still separate from it.

## ساختار

| مسیر | توضیح |
|---|---|
| `src/` | سورس: `v2_head.html` (CSS)، `v2_body.html` (HTML)، `v2_js*.js` (منطق)، لوگوها |
| `build.py` | ساخت خروجی‌ها از روی `src/` |
| `web/` | نسخه آماده هاست (کتابخانه‌ها و فونت‌ها لوکال، بدون CDN) |
| `dist/benchy-slicer.html` | نسخه تک‌فایلی (کتابخانه‌ها از CDN) |
| `dist/benchy-slicer-web.zip` | زیپ پوشه `web/` برای آپلود در cPanel |
| `samples/` | فایل‌های نمونه برای تست |

## ساخت

```bash
python3 build.py
```

## نصب روی هاست (cPanel)

1. `dist/benchy-slicer-web.zip` را در File Manager داخل `public_html` (یا یک پوشه مثل `slicer`) آپلود کنید.
2. Extract کنید و مطمئن شوید `index.html` مستقیم داخل همان پوشه است.
3. «Show Hidden Files» را روشن کنید تا `.htaccess` را ببینید.

راهنمای کامل‌تر: `web/README-راهنمای-نصب.txt`

---

ساخته شده توسط [پارسا بنی‌طبا](https://parsabanitaba.ir)

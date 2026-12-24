# उधार खाता (UDHAAR-KHATA) — STATE

**Current version:** v2.0.2 (2026-12-24)
**Live:** GitHub Pages → `index.html` (APK: apk-factory WebView isi URL ko kholta hai)

## Version history
- **v2.0.2** (2026-12-24) — user request: phone ka logo ekdam perfect
  - Naya logo: silver mirror background + gold mirror bahi (₹, silai wali spine, laal bookmark, patte)
  - icon-512/192.png (any, gold rim) + icon-maskable-512/192.png (Android adaptive, poora bhara) manifest me; header aur PIN screen me bhi yahi logo; icon.svg hataya
  - apk-factory ab maskable icon ko poora adaptive layer bharta hai (feature-maskable-icon)
- **v2.0.1** (2026-12-24) — user report: "Contacts से चुनें" APK me nahi chala ("Contacts नहीं खुले")
  - APK me ab apk-factory ka native bridge `ANVContacts.pick()` → phone ki contact list khulti hai, naam + number (10 ank, +91 hata ke) bhar jaata hai. Koi VCF/CSV file nahi
  - Chrome me web Contact Picker; purane APK me sandesh "naya APK banao"
  - Button hamesha dikhta hai
  - PNG icons (icon-512.png, icon-192.png) manifest me, taaki APK Factory gold-silver icon le
- **v2.0.0** (2026-12-24) — user request: market wale udhaar khata apps (Khatabook, OkCredit jaise) ke kaam, ShopSathi wale rang (silver mirror + gold mirror)
  - Bolkar entry (mic) puri tarah hataya
  - Grahak + Supplier alag tab; har khate me "Aapne diye" (laal) / "Aapko mile" (hara), har entry ke baad baaki
  - Home: kul "Aapko milenge" / "Aapko dene hain", aaj ke diye/mile, search (naam/number), filter (sabhi / milenge / dene hain / vasooli tareekh / chukta), sort (haal ka / badi rakam / purana baaki / naam)
  - Entry: calculator (120+45), baat/saamaan, tareekh (purani bhi), bill photo (IndexedDB), entry badlo / hatao
  - Vasooli ki tareekh (kal, 3 din, 1 hafta, 15 din, 1 mahina ya koi bhi) + home par ⏰ banner
  - WhatsApp reminder, SMS, Call; entry ke baad "💬 bhejen" (grahak ko entry + baaki); sabko reminder list
  - Statement: WhatsApp text + file (print / PDF); Report: aaj / kal / hafta / mahina / pichhla mahina / sab / tareekh chuno, grahak/supplier, Excel (CSV) + report file
  - Settings: dukan naam, UPI ID (reminder me), backup file (photo ke saath) / restore (v1 backup bhi), 4 ank PIN lock (khud lagao), 7 din backup na lene par yaad
  - Data key udhaarKhata_v2; v1 (udhaarKhata_v1) pehli baar apne aap aata hai, v1 waise hi rehta hai
  - sw.js (offline, pehle internet se naya), manifest.json, icon.svg (gold-silver)
  - Local tareekh (pehle UTC thi), naam ka adha match hata (naya khata alag banta hai)
- **v1.1.0** (2026-12-24) — user request
  - App ke andar ka licence / Activate screen hataya (Device Code + Licence Key). Ab licence sirf APK Factory wale APK me (APK ka apna "License lagao")
  - App seedha main screen par khulta hai. Dukan ka naam pehli baar "Ankush Kirana" apne aap; ⚙ Settings se badal sakte hain
  - Header me version (v1.1.0) aur ⟳ Refresh button (naya version laata hai)
  - Purana data (localStorage `udhaarKhata_v1`) waise hi chalta hai
- **v1.0** (2026-07-09) — pehla version: udhaar diya/liya, payment mila, WhatsApp reminder, bulk reminder (7+ din), voice entry, JSON backup/restore, in-app licence

## Settings / data
- Data sirf phone me: localStorage `udhaarKhata_v2` (+ photos IndexedDB `uk_photos`), no cloud
- Backup: ⚙ → JSON download (photos bhi) / restore; v1 backup file bhi chalti hai
- Balance = diye − mile; >0 = aapko milenge, <0 = aapko dene hain

## Decisions
- Contacts ke liye naya APK zaroori (apk-factory feature-contacts-bridge / ANVContacts). Package com.ankushnewvision.udhaarkhata, same keystore → update par data bacha rehta hai
- Licence sirf APK Factory me (user, 24 Dec 2026). `ak-owner-tool.html` ab is app ke kaam ka nahi (purani in-app key banata tha) — user kahe to hatana

## Pending / known issues
- User apne extra badlav batayega (v2.0.0 ke baad)
- Cloud backup / do phone sync nahi (Firebase chahiye)
- Cashbook, stock, multiple business khate, QR code abhi nahi
- Asli phone par design aur WhatsApp/SMS/photo ki jaanch baaki

# उधार खाता (UDHAAR-KHATA) — STATE

**Current version:** v2.0.15 (2027-01-01)
**Live:** GitHub Pages → `index.html` (APK: apk-factory WebView isi URL ko kholta hai)

## Version history
- **v2.0.15** (2027-01-01) — user request: ek hi customer ke 2 number; WhatsApp message dono number par jaye
  - Account sheet me "2nd mobile number" (optional) + "📇 Pick 2nd number from Contacts" (add aur edit dono me). Naya field p.mobile2; purane customers me nahi hota, koi migration nahi
  - WhatsApp (reminder, auto receipt, statement, 📢 sabko reminder): pehle number par WhatsApp khulta hai; app par laut-te hi "💬 2nd number" card → Send / Skip (APK me 3 sec me apne-aap). Regular WhatsApp hi (DB.waApp)
  - Tick reminders queue: har customer ka 1st phir 2nd number, phir agla customer
  - SMS dono number par ek saath; Call par puchta hai kaunsa number; header, pending list, statement, CSV me dono number; search 2nd number se bhi
  - Sirf web badlav, APK wahi
- **v2.0.14** (2026-12-31) — user request: entry save hone ke baad bhi bill ka photo lene ka option
  - Khate me bina bill wali har entry par "📷 Add bill" chip (receipt ke paas) → "📷 Take photo" (seedha camera) / "🖼 From gallery" / Cancel; photo usi entry ke saath IndexedDB uk_photos me save, rakam ke neeche thumbnail aa jata hai
  - Poora bill kholne par "📷 Change" button (bill badalna); Remove pehle jaisa entry kholkar
  - Koi naya storage key/migration nahi, entry ki rakam/tareekh nahi badalti; sirf web, APK wahi (camera input pehle se APK me chalta hai)
- **v2.0.13** (2026-12-30) — user request: jis entry me bill upload kiya, uski rakam ke neeche bill dikhe; dabane par poora bill (grahak aur supplier dono); naya APK nahi, data na mite
  - Khate me photo wali entry ki rakam ke neeche chhoti bill photo (76×64, gold border) + "📷 Bill"; dabao → poora bill bada (scroll), photo ya "🔍 Zoom" dabao to bada/chhota, "✕ Close". Bina bill wali entry pehle jaisi. Purana chhota "📷 bill" chip hataya (photo ab rakam ke neeche)
  - Photo pehle jaisi IndexedDB uk_photos me (koi naya key/migration nahi); sirf web badlav, APK wahi
- **v2.0.12** (2026-12-30) — user request: WhatsApp par aane wali "Pending udhaar list" me har grahak alag square box me; naya APK nahi, data na mite
  - pendingListText: har grahak WhatsApp quote block (`> ` lines) me — naam (bold), 💰 rakam (bold), 📅 since + 📱 number; grahakon ke beech khali line, isliye har ek alag dibba; neeche 👥 Customers + 🧾 Total pending ka alag dibba. "List to my WhatsApp" aur roz 10 baje ki notification dono me
  - Sirf web badlav: APK wahi (Pages URL live), data (localStorage/IndexedDB) waise hi
- **v2.0.11** (2026-12-28) — user report (screenshot): entry screen par "📷 Take photo" / "🖼 From gallery" ka text button ke dibbe se bahar aa raha tha
  - Bill photo dibba ab upar label, neeche do barabar button (column); button ki height fix nahi (min 52px), text ek line me (nowrap, 15px; 340px se chhoti screen par 13px). 360px phone par jagah: button 150px, text+icon ~121px
  - APK v2.0.11 build 70 (apk-factory main, build 69 jaisa hi: roz 10 baje notification + picture rasid + pichhle sab)
- **v2.0.10** (2026-12-28) — user request: roz subah 10 baje baaki walon ki list apne WhatsApp par apne aap
  - Aam WhatsApp me bina Send dabaye message apne aap nahi ja sakta (sirf paid WhatsApp Business API, alag number) — user ne nazdeeki tareeka chuna ("हाँ, बना दो")
  - Naye APK (apk-factory ANVDaily + DailyAlarm) me roz tay samay (default 10:00) notification, app band ho tab bhi, phone restart ke baad bhi: "📋 N customers owe ₹X" + pehle 8 naam/rakam. Dabao (ya "💬 WhatsApp") → aam WhatsApp (⚙ wala app) me poori pending list apne number (DB.myMob) par bhari hui, bas Send. "📒 Open app" button bhi. Koi baaki na ho to notification nahi. Apna number na ho to dabane par app khulta hai
  - App har badlav ke 3 sec baad list phone ko deta hai (queueAutoSnap → dailySync), isliye notification hamesha taaza; WhatsApp text me purani tareekh nahi (pendingListText(true))
  - ⚙ "Morning pending list notification": on/off, samay, "🔔 Send test notification now"; on karne par notification permission poochta hai (Android 13+). DB.dailyOn (default on), DB.dailyTime '10:00'
  - Naya APK chahiye (build 69: ANVDaily + ANVShare + pichhle sab)
- **v2.0.9** (2026-12-28) — user request: har debit/credit par WhatsApp me sundar picture receipt (Udhar Khata Book jaisi), jama rakam hari, pending rakam gaadhe laal highlight me
  - Nayi entry Save karte hi (autoWA on) ab text ki jagah picture receipt banti hai (canvas → PNG 1080px): gold mirror header + logo + dukan naam, "जमा रसीद · Credit Receipt" (hara) / "उधार रसीद · Debit Receipt" (laal), naam, tareekh + samay, rakam, baat, pichhla baaki, aur neeche bada box "कुल बाकी (Pending)" gaadhe laal (#7A0000) highlight me; chukta / advance ho to hara box. UPI ID ho to receipt par. Supplier ke liye "भुगतान रसीद" / "माल / उधार रसीद", "हमारी तरफ़ बाकी"
  - Naye APK (apk-factory ANVShare) me picture seedha usi grahak ki WhatsApp chat me khulti hai (aam WhatsApp, ⚙ wala app), chhoti caption ke saath; aap sirf Send dabao. Chrome me share sheet. Purane APK me pehle jaisa text jaata hai (toast: "Picture needs the new APK")
  - Khate me har entry par "🧾 receipt": receipt dekho, phir 💬 WhatsApp (purani entry ki receipt bhi)
  - ⚙ "Send entry as picture receipt" (DB.waPic, default on; off = pehle jaisa text)
  - openWA/pickWA ab waApp(fn) se (picker ke baad picture ya text dono)
  - Naya APK chahiye picture ke liye (apk-factory feature-share-image → ANVShare + ShareProvider)
- **v2.0.8** (2026-12-24) — user request: entry ke saath seedha camera se bill photo
  - Entry screen par "📷 Take photo" (input capture="environment" → APK me seedha camera, pehli baar camera permission) aur "🖼 From gallery"; photo ke baad preview + "📷 Retake" / "🗑 Remove"
  - Photo entry (rakam) ke saath phone me (IndexedDB uk_photos) save, backup me bhi; 1280px JPEG 0.72 (bill padhne layak). Remove + Save se photo hat jaati hai
  - Khate me entry par "📷 bill" dabao to photo bada khulta hai (Close)
  - APK ka camera photo phone ki Pictures/<app naam> folder me bhi rehta hai (apk-factory openCamera)
  - Sirf web badlav, naya APK nahi chahiye
- **v2.0.7** (2026-12-24) — user request: har naam par golden square
  - Grahak/supplier list aur khate ke upar naam ka pehla akshar ab gol silver ki jagah gold mirror square (halki goli kone, gaadha gold border); har naam wali row par patla gold border
  - Sirf web badlav, naya APK nahi chahiye
- **v2.0.6** (2026-12-24) — user report: phone me 2 number (aam WhatsApp = main number, WhatsApp Business = doosra); app ke message galat number (Business) se ja rahe the
  - Ab default har WhatsApp message aam WhatsApp (`com.whatsapp`) se, intent package ke saath — Business ya chooser se nahi. Purana chuna hua (Business / Ask) ek baar `waFix1` se aam WhatsApp par; uske baad ⚙ "WhatsApp app" se jo chuno wahi (WhatsApp (regular) / WhatsApp Business / Ask me every time)
  - Sirf web badlav, naya APK nahi chahiye (intent purane APK me bhi chalta hai)
- **v2.0.5** (2026-12-24) — user requests
  - Nayi entry (You Gave / You Got) Save karte hi, grahak ka mobile ho to WhatsApp apne aap khulta hai (entry + baaki ka sandesh bhara, chuna hua WhatsApp app); aapko sirf WhatsApp ka Send dabana. Entry badalne par ya number na ho to nahi khulta. ⚙ "Open WhatsApp after every new entry" se band (DB.autoWA, default on)
  - Khate ke chaar bataan alag chamkdaar mirror rang: WhatsApp hara, SMS neela, Call narangi, Statement gold (icon safed gol me)
  - Sirf web badlav, naya APK nahi chahiye (build 67 wala hi)
- **v2.0.4** (2026-12-24) — user report: WhatsApp par hote hue bhi grahak ke liye WhatsApp "This person isn't on WhatsApp… Invite / SMS" dikhata hai (Golu Patil)
  - Saare WhatsApp bhejne (reminder, entry, statement, sabko reminder, apni pending list) ek hi jagah `openWA()`: number hamesha saaf karke 91 + 10 ank (+91, space, dash hata ke)
  - Phone me WhatsApp aur WhatsApp Business dono hon to poochta hai kis se bhejna (yaad rakhta hai, ⚙ "WhatsApp app" se badlo); ek hi ho to seedha wahi. Chuna hua app `intent://send?phone=91…#Intent;scheme=whatsapp;package=com.whatsapp(.w4b)` se khulta hai, app na mile to wa.me
  - Naye APK me apk-factory `ANVApps.has(pkg)` (manifest <queries> com.whatsapp, com.whatsapp.w4b) se pata chalta hai kaunsa app hai; purane APK / Chrome me ⚙ me app chuno to wahi khulta hai, warna wa.me pehle jaisa
  - Agar dono app me bhi "isn't on WhatsApp" aaye to app me saved number aur grahak ka WhatsApp number alag hai
  - user request: "📋 Pending list (who owes me)" sheet (home button / "You will get" box dabao): baaki wale grahak, badi rakam pehle, kab se, number, kul; naam dabao to khata
  - Din me pehli baar app khulte hi yahi pending list apne aap (localStorage uk_pend_day; PIN ho to unlock ke baad)
  - "📄 Pending PDF": A4 PDF (dukan naam, tareekh, page x/y, #, naam, mobile, kab se, rakam, kul) — canvas se JPEG page, khud ka chhota PDF writer (koi library/internet nahi, Hindi naam sahi). APK me ANVSaver se Downloads me `pending-udhaar-YYYY-MM-DD.pdf`, Chrome me download
  - Pending list me tick → "💬 Send reminder to ticked (N)": pehle ka WhatsApp khulta hai (sandesh bhara), aap Send dabakar wapas aate ho to agla apne aap 3 sec me khulta hai ("2 of 5"); "⏭ Ignore, next" (us grahak ko chhodo), "■ Stop all"; ant me "N sent, M skipped". APK wapas aana `window.onAnvResume/onAnvPause` (apk-factory) + visibilitychange se pakadta hai; Chrome me "Send now" dabana. WhatsApp ka Send har baar aapko hi dabana hai (normal WhatsApp me app khud nahi bhej sakta; uske liye WhatsApp Business API chahiye)
- **v2.0.3** (2026-12-24) — user requests (4 badlav ek saath)
  - Home par "📋 Send pending list to my WhatsApp": jin grahakon par udhaar baaki hai unki list (badi rakam pehle, kab se baaki, number) + kul grahak + kul baaki, apne WhatsApp number par (wa.me/91…). Pehli baar number poochta hai, ⚙ Settings me "My WhatsApp number" se badlo (DB.myMob)
  - Saare app options / labels / toasts English me (mahine, "Today / Yesterday / N days ago", report, CSV header bhi). Grahak ko jaane wale WhatsApp/SMS sandesh aur statement abhi Hindi me hi (user kahe to English)
  - Khate ke neeche button ulte: pehle "You Got ₹" (laal, got entry), phir "You Gave ₹" (hara, gave entry). Table: Date / Note | You Got | You Gave. Rang poore app me: gave = hara (--give #1E6B3A), got = laal (--get #B3261E). Hisaab (balance = gave − got) wahi
  - Auto backup har raat 12 baje: naye APK (apk-factory ANVBackup) me app har badlav ke 3 sec baad backup phone ko deta hai, phone raat 12 baje (app band ho tab bhi) `Download/UdhaarKhata/udhaar-khata-auto-YYYY-MM-DD.json` banata hai, aakhri 7 rakhta hai; phone restart ke baad bhi chalta hai. ⚙ me on/off + "Save auto backup now (test)" + aakhri auto backup ka samay. Purane APK / Chrome me: din me pehli baar app kholte hi backup file download (localStorage uk_autobk_day). File normal backup jaisi, "Restore data from backup file" se wapas aati hai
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
- Auto backup: DB.autoBk (default on); naye APK me Download/UdhaarKhata, 7 files; purane APK/Chrome me roz pehli baar kholne par download
- Apna WhatsApp number: DB.myMob (pending list yahin jaati hai)
- Balance = gave − got; >0 = You will get, <0 = You will give

## Decisions
- Contacts ke liye naya APK zaroori (apk-factory feature-contacts-bridge / ANVContacts). Package com.ankushnewvision.udhaarkhata, same keystore → update par data bacha rehta hai
- Licence sirf APK Factory me (user, 24 Dec 2026). `ak-owner-tool.html` ab is app ke kaam ka nahi (purani in-app key banata tha) — user kahe to hatana

## Pending / known issues
- Roz 10 baje notification asli phone par jaanch baaki (build 69)
- Grahak ko jaane wale sandesh (reminder, entry, statement) Hindi me — user kahe to English
- Auto backup asli phone par raat 12 baje jaanch baaki (APK v2.0.3)
- User apne extra badlav batayega (v2.0.0 ke baad)
- Cloud backup / do phone sync nahi (Firebase chahiye)
- Cashbook, stock, multiple business khate, QR code abhi nahi
- Asli phone par design aur WhatsApp/SMS/photo ki jaanch baaki
- v2.0.9 picture receipt: naye APK me WhatsApp seedha grahak ki chat me khulti hai ya contact chunna padta hai (jid extra WhatsApp ke version par nirbhar) — phone par jaanch baaki

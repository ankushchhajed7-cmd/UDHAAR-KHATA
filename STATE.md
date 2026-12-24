# उधार खाता (UDHAAR-KHATA) — STATE

**Current version:** v1.1.0 (2026-12-24)
**Live:** GitHub Pages → `index.html` (APK: apk-factory WebView isi URL ko kholta hai)

## Version history
- **v1.1.0** (2026-12-24) — user request
  - App ke andar ka licence / Activate screen hataya (Device Code + Licence Key). Ab licence sirf APK Factory wale APK me (APK ka apna "License lagao")
  - App seedha main screen par khulta hai. Dukan ka naam pehli baar "Ankush Kirana" apne aap; ⚙ Settings se badal sakte hain
  - Header me version (v1.1.0) aur ⟳ Refresh button (naya version laata hai)
  - Purana data (localStorage `udhaarKhata_v1`) waise hi chalta hai
- **v1.0** (2026-07-09) — pehla version: udhaar diya/liya, payment mila, WhatsApp reminder, bulk reminder (7+ din), voice entry, JSON backup/restore, in-app licence

## Settings / data
- Data sirf phone ke browser/WebView localStorage me: key `udhaarKhata_v1` (no cloud)
- Backup: ⚙ → JSON download / restore

## Decisions
- Licence sirf APK Factory me (user, 24 Dec 2026). `ak-owner-tool.html` ab is app ke kaam ka nahi (purani in-app key banata tha) — user kahe to hatana

## Pending / known issues (user ne abhi nahi kaha)
- Smart mic: "200 jama" bolne par "udhaar diya" khulta hai (jama pehchaan nahi)
- Naam ka adha match: naya "Ram" purane "Ramlal" me ja sakta hai
- Service worker nahi, manifest data: URL — install/offline kamzor
- Auto/cloud backup nahi
- today() UTC date leta hai (raat 12 se 5:30 AM IST pichhli tareekh)

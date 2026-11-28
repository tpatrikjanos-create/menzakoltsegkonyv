# A Menza – Költségkönyv

Kiadás- és bevételkövető app A Menzának. Egyetlen `index.html` fájl, Firebase Realtime Database és Authentication háttérrel.

- **Élő változat:** https://nagybanigastro.hu/menza/
- **Firebase projekt:** `a-menza-koltsegkonyv` (europe-west1)
- **Belépés:** felhasználónév + jelszó (a háttérben `felhasznalonev@kiadas.local`)

## Funkciók
- Kiadás (számlás / számla nélküli) és napi bevétel rögzítése, kategóriákkal
- Módosítási napló, törlés indoklással (a tétel nyoma megmarad)
- Kimutatás: kategóriák, havi profit, rögzítő és cég szerinti bontás
- PDF és Excel export
- Első belépéskor kötelező jelszócsere
- Kereső (Ctrl F), témák, telepíthető app (PWA)

## Feltöltés
A szerver `/menza/` mappájába ezek kerülnek: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`. A logó az `index.html`-be van építve, a `logo.svg` és `logo-mark.svg` csak forrásként van itt. A verziószám az `index.html` tetején, a `VER` változóban van, és a jobb alsó sarokban látszik.

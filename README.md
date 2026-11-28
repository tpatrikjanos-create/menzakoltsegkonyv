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

## Feltöltés
Az `index.html` és a `logo.png` kerül a szerver `/menza/` mappájába. A verziószám az `index.html` tetején, a `VER` változóban van, és a jobb alsó sarokban látszik.

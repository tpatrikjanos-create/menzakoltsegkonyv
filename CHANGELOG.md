# Változásnapló

## v2.0.0 – 2026-11-28
Új felület A Menza arculatával. Az adatszerkezet nem változott, a régi tételek ugyanúgy látszanak.

- A Menza logója SVG-ben (`logo.svg`, `logo-mark.svg`), színei, DM Serif Display + Inter betűk beágyazva (offline is megy)
- Rögzítés: köszöntés, napváltó, nagy összegmező ezres tagolással, Számlás kapcsoló, kategória-gombok; a mai tételek egy listában, a törölt tételek összecsukva
- Új kategóriák: Alapanyag, Ital, Csomagolóanyag (a régiek megmaradtak)
- Törlés: kötelező indoklás, utána visszavonás-értesítés (Ctrl Z is)
- Kimutatás: időszak-gombok, összesítő sor, „Mire ment el?” diagram, a további bontások lenyíló panelekben
- Napló: napokra csoportosítva, a bejegyzésre koppintva megnyílik a tétel
- Kereső és parancsmenü (Ctrl F / Ctrl K): tétel, cég, számlaszám, összeg és parancsok, ↑ ↓ Enter Esc
- Gyorsbillentyűk: N új kiadás, B új bevétel, T ugrás mára, 1–3 nézetek, Esc
- Témák: Világos, Fekete (OLED), Menza sötét, Türkiz, Papír, Rendszer szerint; üveghatás kikapcsolható; eszközönként mentve
- Asztali nézet oldalsávval, mobilon alsó menü; a telefon vissza gombja az appon belül navigál
- App telepítése: kártya a kezdőképernyőn (Android: egy gomb, iPhone: útmutató), manifest, ikonok, service worker
- Váz-betöltő, rajzolt SVG ikonok, 44 px-es érintési felületek, biztonsági margók, csökkentett mozgás támogatása

## v1.4.1 – 2026-11-28
Kiinduló verzió a repóban: az élesen futó app (nagybanigastro.hu/menza/) változatlan állapota.

- Kiadás és bevétel rögzítése, számlás / számla nélküli bontás, kategóriák
- „Üdvözöllek, Név!" köszöntés, nevek a felhasználónévből (`NEVEK` lista)
- Profit és profit % a bevétel arányában
- Módosítási napló, törlés indoklással
- Kimutatás grafikonokkal, PDF és Excel export
- Első belépéskor kötelező jelszócsere

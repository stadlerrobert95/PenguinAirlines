# Pingvin légitársaság – segéd (Android)

Játékvezető segéd a Pingvin légitársaság társasjátékhoz: időzítő, pontozás, körök, kooperatív mód, előzmények.

## APK letöltése
Minden feltöltés után a GitHub magától elkészíti az APK-t (Actions fül).
A kész fájl a **Releases** részben található: `PingvinLegitarsasag.apk`.

## Telepítés
1. Töltsd le az APK-t a telefonra.
2. Nyisd meg; ha kéri, engedélyezd az „ismeretlen forrásból” telepítést a böngészőnek.

## Frissítés
Az oldal kódja: `app/src/main/assets/index.html`. Ha ezt lecseréled és feltöltöd, új APK készül,
ami az előzőre ráfrissíthető (az előzmények megmaradnak).

## Állandó aláíró kulcs (ajánlott)
Titok nélkül minden build új, ideiglenes kulcsot kap, így egy új verzió csak az előző eltávolítása után telepíthető.
Állandó kulcshoz: Settings → Secrets and variables → Actions → két titok:
- `KEYSTORE_BASE64` – a .jks kulcsfájl base64-ben
- `KEYSTORE_PASSWORD` – a kulcs jelszava (alias: `pingvin`)

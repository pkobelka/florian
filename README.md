# Florián

PWA pro **mapu požárních hydrantů**. Sesterská appka k [AquaCtrl](https://github.com/pkobelka/aquactrl) – vše v jednom souboru `index.html` (inline CSS + JS + data + knihovna mapy), běží zdarma na GitHub Pages, bez serveru a bez buildu.

## Stav: verze 1.270 (21. 12. 2026)

- **799 požárních hydrantů** všech vlastníků v provozování VHOS, a.s. (svazky i jednotlivé obce), plus ostatní hydranty z GISu jako kandidáti.
- Přihlášení **e-mailovým odkazem** (bez hesla), pro svazky a obce i **společným účtem** (jméno + heslo); kdo se smí přihlásit a co uvidí, nastavuje správce v appce (Tým → Přístup).
- Tři režimy: **P** provoz (plná verze), **M** vlastník (jen svůj svazek / obec), **H** hasiči.
- Úkoly, poznámky, fotky a revize se ukládají do Firebase; základní data hydrantů jsou v `index.html`.
- Podrobnosti a historie změn: `FLORIAN.md`.

### Co umí
- Hydranty na mapě jako **symboly** (🔴 nadzemní / ⚫ podzemní) nad podkladem OpenStreetMap.
- **Shlukování** (clustering) – při oddálení se body slučují do kolečka s počtem, při přiblížení se rozpadají.
- **Vrstva pokrytí** – přepínač „Pokrytí 200 m" vykreslí kolem každého hydrantu kruh o poloměru 200 m (dle ČSN 73 0873). Překryv = pokryto, mezera = díra.
- **Vodojem** – ve vrstvě „🚰 Vodovod" je i vodojem (objem, počet komor, min./max. hladina). Z jeho
  max. hladiny a nadmořské výšky hydrantu se dopočítá **orientační statický tlak** (`p = Δh × 0,00981 MPa`);
  naměřená hodnota má vždy přednost, dopočet je jen doplněk a kontrola.
- **Karta hydrantu** (klik na bod): všechny údaje z tabulky, zvýrazněné hodnoty (průtok, tlaky), soulad s ČSN, **výřez mapy s kružnicí a okolními hydranty**, přidání fotografie (vyfotit / z galerie), **stažení (PDF přes tisk)** a **tisk (A4)**.

## Soubory
| soubor | účel |
|---|---|
| `index.html` | celá appka (mapa Leaflet + shlukování + data + karty + tisk) |
| `hydranty.json` | zdrojová data (799 požárních hydrantů) – jinak už jsou vložená v `index.html` |
| `kandidati.json` | ostatní hydranty z GISu (kandidáti na požární) |
| `vodojemy.json` | zdrojová data vodojemů (VDJ Staré Město) – vložená i v `index.html` jako `VODOJEMY` |
| `manifest.json` | PWA manifest |
| `sw.js` | service worker (scope `/florian/`) |
| `icon-*.png` | ikony (modrý hydrant – prozatímní, dle faviconu) |

## Vývoj
Data se generují z CSV skriptem (přepočet S‑JTSK→GPS, filtr vlastníka) a vkládají do `index.html`. Po každé změně zvedni `APP_VERSION` a `APP_UPDATED` v `index.html` a `CACHE` v `sw.js`.

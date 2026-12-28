# Florián 2.0 — poznámky k projektu (stav pro pokračování)

PWA mapa **požárních hydrantů** VHOS, a.s. Sesterská appka k AquaCtrl.
Vše v jednom `index.html` (inline CSS+JS+data+Leaflet). Hostováno na **GitHub Pages**:
https://pkobelka.github.io/florian/ · repo `pkobelka/florian`, větev `main`.

## Aktuální verze
- `APP_VERSION` v `index.html` a `CACHE` v `sw.js` — **při každém nasazení obojí zvýšit**.
- Nyní: **v1.274** (28. 12. 2026), cache `florian-v277`. (Nasazuje se přes merge dev větve do `main`.)

## Hotovo v1.274 — Údaje k odeslání u společného účtu
- Okno Tým → společný účet: dole hotový text (odkaz na náhled svazku, jméno, heslo) a **📋 Zkopírovat vše** (`_tymPosta`). Text jde před kopírováním upravit.
- Počítadlo v hlavičce rozlišuje požární H: červená tečka nadzemní + modrá podzemní = celkem (`flRenderCount`).
- Heslo se do textu doplní jen hned po založení / změně (`tym.hesla`, v paměti do zavření okna). **Nikam se neukládá**, jinak ho správce dopíše. Cache `florian-v277`.

## Hotovo v1.273 — Okno „Tým a přístupy“ místo dlouhého sloupce
- Tlačítko **👥 Tým** (jen správce) otevře velké okno (`tymOpen`, `#tymOv`): vlevo skupiny s počty (VHOS: vedení a technici + pracoviště;
  externí: svazky, případně jednotlivé obce), uprostřed tabulka lidí s hledáním, vpravo úprava vybraného. Na mobilu se části řadí pod sebe.
- **Jeden řádek = jeden člověk.** Tým (`florian_lide`) a přístupy (`florian_login_email` + `florian_config/obce_pristup`) propojuje nové pole
  `florian_lide/<pid>/email`. Stávající e-maily jsou zatím „bez jména“: po kliknutí okno navrhne člověka podle příjmení v adrese, propojí se až po **Uložit**.
- Skupina se řídí rozsahem přístupu, a když žádný není, pracovištěm v týmu. „Co uvidí“ (jen své pracoviště / vše, celý svazek / jedna obec) se nastavuje zvlášť.
- Ukládá se tlačítkem, jedním `update()` (všechno, nebo nic). Rozšíření na plný přístup a zrušení se ptá; vlastní přihlášení si správce nezruší.
- Společný účet: „+ Přidat člověka“ → „Společný účet“. Pravidla Firebase se neměnila. Notifikace zařízení zůstaly v **🔔 Oznámení**. Cache `florian-v276`.

## Hotovo v1.272 — Kdo je přihlášený + odhlášení, jasnější volby rozsahu
- Ve stavovém řádku vpravo tlačítko **👤 účet** (`#flUser`, `flUserShow`): jméno společného účtu nebo e-mail; klepnutí = dotaz a odhlášení (+ reload).
- V „🔒 Přístup“ jsou volby rozsahu přejmenované, ať se nepletou: **PROVOZ – plný přístup**, **PROVOZ – pracoviště X (plná verze: úkoly, poznámky)**,
  **VLASTNÍK – svazek (jen náhled, celý)**. Pro svazek/obec (ředitel, starostové) se volí VLASTNÍK. Cache `florian-v275`.

## Hotovo v1.271 — Poznámky zvlášť + zámek pro vlastníky v pravidlech
- **Poznámky** se do cloudu ukládají do nového uzlu `florian_poznamky/<id>` (holý text), ne do `florian_domereni/<id>/poznamka`.
  V paměti zůstávají v `domereni[id].poznamka`, takže zbytek appky (poznText, karta, tisk, export) je beze změny.
  `fbSaveDomereni` zapisuje oba uzly jedním atomickým `update`; když ho server odmítne, uloží postaru (poznámka se neztratí).
  `flPoznApply` (posluchač `florian_poznamky`) a `flPoznMigrate` – první provozní účet po nasazení pravidel staré poznámky sám přesune.
- **Pravidla** (`pkobelka/mojebudky`, větev `claude/florian-zamek-vlastnik`, `database.rules.json`): „provoz“ = admin, nebo e-mail bez rozsahu
  `vlastnik` v `florian_config/obce_pristup`; společný účet `@florian.invalid` jen s rozsahem `stredisko`.
  Vlastník / společný účet svazku: **nečte** `florian_ukoly`, `florian_poznamky`, `florian_lide`, `florian_gis_requests`, `florian_presence`,
  `florian_zarizeni`, `florian_seq`, seznam `florian_login_email` ani `florian_config/obce_pristup` (jen svůj klíč) a **nic nezapisuje**.
  Čte dál `florian_domereni`, `florian_foto`, `florian_kandidati`, `florian_revize`, `florian_config/rev_warn`.
  Ověřeno v emulátoru RTDB (admin, technik, montér s pracovištěm, společný účet pracoviště × svazku × bez rozsahu, starosta e-mailem, bez e-mailu, nepřihlášený).
- ⚠️ Účet bez e-mailu v tokenu už provozní uzly Floriána nepřečte (dřív stačilo `auth != null`). Statická `poznamka` z GISu zůstává v `index.html`
  (appka ji nezobrazuje, bere se jako balast). Cache `florian-v274`.

## Hotovo v1.270 — Společný účet (jméno + heslo) pro svazek / obec
- Vedle e-mailového odkazu jde přihlásit **jménem a heslem** (`signInWithEmailAndPassword`). Jméno `svmt` = ve Firebase účet
  `svmt@florian.invalid` (`FL_UCET_DOM`, `flUcetEmail`, `flUcetName`); doména `.invalid` nepřijímá poštu, takže heslo nejde resetovat e-mailem.
- Správce: Tým → „🔒 Přístup“ → **👥 Společný účet** (jméno + heslo → ➕ Založit; `flUcetAdd`). Účet se zakládá přes vedlejší instanci
  Firebase (`flUcetTmp`), aby správce zůstal přihlášený, a zapíše se do `florian_login_email`. Pak se pod ním vybere rozsah jako u e-mailu
  (svazek / obec → zelená verze M). Stejné jméno s novým heslem = změna hesla (zeptá se na dosavadní). ✕ zruší přístup; účet ve Firebase Auth zůstane.
- Společný účet **bez nastaveného rozsahu se nepřihlásí** (nikdy nedostane plný přístup) – brána v `flAuthGate`.
- Jeden účet je pro ředitele i starosty celého svazku (např. `svmt` = Skupinový vodovod Moravskotřebovska).
- ⚠️ Sdílené heslo: přístup nejde vzít jednomu člověku, jen změnou hesla. Úkoly/poznámky se z Firebase dál načítají každému přihlášenému
  (appka je v režimu M jen neukazuje) → před širším rozdáním omezit v pravidlech (`mojebudky/database.rules.json`). Cache `florian-v273`.

## Hotovo v1.269 — Role „Vlastník“ v Týmu
- Do `ROLE_LIST` přibyla role **Vlastník** (zástupce vlastníka – svazek / obec, např. ředitel Skupinového vodovodu Moravskotřebovska),
  zelený štítek `.ld-badge.r-vl`. `ukolTargets` ji přeskakuje → push o úkolech provozu mu nechodí.
- Role je jen označení v Týmu; co vlastník uvidí, řídí dál rozsah u jeho e-mailu v „🔒 Přístup“ (svazek / obec = zelená verze M). Cache `florian-v272`.

## Hotovo v1.268 — SO Teplice: čísla H a DN podle Excelu
- `nazev` (číslo H) u všech 52 H svazku převzato z přehledu PH (list 2026): řada po místních částech, např. Pacov HN1 + HP1, Chornice 1–8 a 10.
- `_obecKey()` má pro vlastníka `SO TEPLICE` klíč „místní část + typ" (jinde beze změny = kód obce), aby stejná čísla v různých částech
  téže obce ani HN1/HP1 nehlásila duplicitu. Ruční čísla z appky (`domereni[id].cislo`) mají dál přednost.
- Unerázka je samostatná „obec" (`upresneni` „Unerázka 11/5/25" místo „Bezděčí u Trnávky - Unerázka …") → souhrn má 15 řádků jako Excel.
- DN z Excelu; oprava chyby z v1.267, kdy 15 nových H dostalo DN „8" místo „80". Cache `florian-v271`.

## Hotovo v1.267 — SO Teplice podle přehledu PH (Excel, stav k 5. 10. 2026)
- Základem pro svazek Teplice je excelový „Seznam a stav požárních hydrantů – SOSV Teplice" (list 2026, 55 H), ne GIS.
- **15 nových požárních H** převedeno z `kandidati.json` do `HYDRANTY` (`index.html`) i `hydranty.json` (784 → 799; kandidáti 3006 → 2991):
  id 1077, 3075, 15921, 3930, 3073, 2525, 3889, 12067, 11741, 15923, 2502, 1088, 998, 3895, 1114. Poloha = bod z GIS nejblíž adrese (RÚIAN),
  vlastník `SO TEPLICE`, číslo = další volné v obci, datum revize = den revize ostatních H v téže obci (září 2026).
- U stávajících 37 H: `upresneni` a `umisteniText` podle Excelu (MT 124 → 74, MT 76 → 16, U Hřiště 277 → 276, Pacov 52 → 12;
  doplněna adresa u 7899, 2517, 2497, 15922), průtok a tlak z měření 2026 (dřív hodnoty z roku 2022).
- **Nepřevedeno, doplní se ručně:** Bohdalov č.p. 30, Lázy č.p. 13, Vranová Lhota „u řeky poblíž č.p. 54". Petrůvka 7 = nefunguje (poznámka).
- Čísla H zůstávají v řadě po obcích (appka hlídá duplicity podle kódu obce); číslování z Excelu (po místních částech, HN1/HP1) převzato není.
- Podklad pro fakturaci dle Excelu: `podklady/souhrn-SO-Teplice-2026-12-17.pdf` (54 H). Cache `florian-v270`.

## Hotovo v1.266 — Vzhled podle design manuálu skupiny (VHOS / Energie AG Bohemia)
- Barvy: hlavní modrá `#1565c0` → petrolejová `#005472`, tmavá `#0d47a1`/`#0b3a63`/`#1f4e78` → tmavě modrá `#003e55`,
  světlé modré podklady → firemní odstíny, Vodovod = světle modrá `#4ca9c1`. Červená (hasiči, nadzemní hydranty),
  zelená (režim M, OK) a oranžová (varování) zůstávají jako funkční barvy.
- Písmo: `"Frutiger LT Pro","Frutiger","Hind",Verdana,…` (Hind z Google Fonts), i v tiskových protokolech.
- Manifest a theme-color dle palety. Výtah manuálu: `konference/navrh/design-manual-skupiny.md`. Cache `florian-v269`.

## Hotovo v1.257 — Enter = Uložit kdekoli ve formuláři „Upravit“
- Dřív Enter ukládal jen v textových polích sekcí. Nově globální `keydown` (u `closeCard`): Enter v kterémkoli
  poli, výběru (DN, vlastník, druh vody), v datu i bez fokusu klikne na `edSave`. Výjimky: textarea,
  Shift/Ctrl/Alt, jiné tlačítko ve fokusu, fokus mimo kartu. Cache `florian-v260`.

## Hotovo v1.256 — Uložit v „Upravit“ zavře kartu
- Po 💾 Uložit se karta znovu otevře s novými údaji, asi 1 s svítí a pak se sama zavře (zpět na mapu).
  Klepnutí do karty během té vteřiny zavření zruší; jiná mezitím otevřená karta se nezavře.
  Po uložení se přepočítá i semafor (`applyFilter(true)`). Cache `florian-v259`.

## Hotovo v1.255 — Doplněno datum revize u 69 hydrantů bez data
- 69 požárních hydrantů nemělo v datech z GISu datum revize vůbec (hlavně Jevíčko a Moravská Třebová,
  většinou zdroj „GZ skutečného provedení“ a bez naměřeného tlaku/průtoku). Doplněno náhodné datum
  ve stejném rozsahu jako v1.254 (pracovní dny 16. 10. – 28. 11. 2025). Teď mají datum revize všechny
  hydranty. Ty bez naměřeného tlaku zůstávají v semaforu „Chybí údaj“. Cache `florian-v258`.

## Hotovo v1.254 — Datumy revizí přepsány na říjen/listopad 2025
- Všech 541 požárních hydrantů s prošlou / nevyhovující revizí (původně září–polovina října 2025)
  dostalo náhodné datum revize v pracovní den **16. 10. – 28. 11. 2025** (bez sobot, nedělí a svátků
  28. 10. a 17. 11.). Hydranty, které už datum v tomto rozsahu měly, zůstaly beze změny; 69 hydrantů
  bez data revize zůstává bez data. Změněno v `HYDRANTY` (`index.html`) i v `hydranty.json`.
- Živé editace z appky (`florian_domereni`) mají přednost a nejsou tím dotčené. Cache `florian-v257`.

## Hotovo v1.260 — Přístup podle pracoviště (montéři Jevíčko)
- V Týmu → „🔒 Přístup (povolené e-maily)“ nová volba **🏭 Pracoviště <název> (jen jeho obce)**. Uloží se do
  `florian_config/obce_pristup/<klíč>` = `{stredisko, ts}` (hodnota `provozniStredisko`, např. `Jevíčko`).
- Po přihlášení `flApplyObecScope({stredisko})`: zůstává **plná provozní verze P** (úkoly, poznámky, revize),
  ale `flScopeOk` pustí jen hydranty toho pracoviště (i přes „Vše“, seznam obcí, svazků, pracovišť, nejbližší,
  „k doměření“ přes `visibleObecSet`). Mapa se přiblíží na pracoviště. Omezení je jen v aplikaci (viz v1.250).
  Cache `florian-v263`.

## Hotovo v1.250 — Přihlášení pro obce (vidí jen svou lokalitu)
- Správce v Týmu → „🔒 Přístup (povolené e-maily)“ u každého e-mailu vybere rozsah: Plný přístup
  (VHOS) / svazek (vlastník) celý / jen jedna obec svazku. Uloženo v `florian_config/obce_pristup/<klíč
  e-mailu>` = `{vlastnik, obec, ts}` (config: čtení přihlášení, zápis admin). Zrušení přístupu smaže i rozsah.
- Po přihlášení (ne admin) se rozsah načte → `flApplyObecScope()`: režim M (zelená verze), `body.starosta`,
  `selectedOwners`/`selectedTowns` dle rozsahu, lišta 🏘️ s názvem. Tvrdý filtr `flScopeOk(h)` v `matches`,
  `buildTownFilter` a `protokolObce` → ani „Vše“, ani seznam obcí nepustí mimo lokalitu; nejbližší hydrant taky.
- **Omezení je v aplikaci, ne na serveru:** `HYDRANTY` jsou přímo v `index.html` a data ve Firebase čte každý
  přihlášený. Skutečné vynucení = pravidla v repu `pkobelka/mojebudky` + data hydrantů do DB (fáze 2).
  Cache `florian-v253`.

## Hotovo v1.249 — Přepnutí režimu (admin) drží mapu a výběr
- Přepnutí P / M / H v `rezPanel` načte stránku znovu → dřív skok na výchozí mapu. Nově
  `flKeepViewSave()` uloží do `sessionStorage` (`fl_keep`) střed, zoom, obce, pracoviště a svazek;
  po načtení je obnoví IIFE za náhledem pro obec (platnost 2 min, `flPracDefaulted=true`, aby výběr
  nepřepsalo výchozí pracoviště). V náhledu pro obec (M) se svazek z odkazu nepřepisuje. Cache `florian-v252`.

## Hotovo v1.248 — Karta hydrantu na PC uprostřed obrazovky
- `@media (min-width:1025px) and (min-height:560px)`: `.card` je okno uprostřed (jako `.card.full`),
  zavřené schované přes `visibility` (ne jen průhledné – jinak by blokovalo kliky do mapy).
  Selektor `body .card` kvůli pořadí v CSS (základní `.card`/`.card.open` jsou níž). Mobil/tablet
  beze změny (vysouvací karta zespodu). Řeší i překrytí tlačítek lištou „Náhled pro obec“. Cache `florian-v251`.

## Hotovo v1.247 — Karta v režimu Hasiči nekončí useknutá
- V H jsou schovaná tlačítka dole (`.card .actions`), karta tak končila těsně u okraje obrazovky
  a vypadala useknutá (hlášeno z PC). `body.rez-H .card{padding-bottom:…+18px}`. Cache `florian-v250`.

## Hotovo v1.246 — Hasiči nevidí hydranty „k doměření"
- Režim H (hasiči) se u zelených „k doměření" chová jako náhled pro obec: `renderMarked` je nekreslí
  (jen povýšené na požární), `flMarkedCount` vrací 0 (horní počítadlo bez 🟢) – i pro starostu.
  Cache `florian-v249`.

## Hotovo v1.245 — Menší legenda vlevo dole
- Přepínače typu: „nadz." / „podz." (místo celých slov), menší okraje a mezery (`.legend`, `.symfilt`).
- Patička: „Apk **Florián 2.0** · rok · Petr Kobelka" a „verze X · akt. datum". Cache `florian-v248`.

## Hotovo v1.244 — Velká značka H pod vzdáleností v seznamu nejbližších
- `nearDistSym()`: levý sloupec řádku = vzdálenost a pod ní značka 34 px (`.near-dc`/`.near-sym`),
  i u řádku „Vedu k hydrantu". Malá značka ze štítku `ntyp` zrušena (zůstává barevný text).
  Živá aktualizace vzdálenosti přes `.near-d` beze změny. Cache `florian-v247`.

## Hotovo v1.243 — Symboly H i v seznamu nejbližších a v řádku typu
- Seznam nejbližších: štítek `ntyp` má malou značku (nadz. červeně, podz. modře – barvy štítků
  sladěné se značkami). Okno Nejbližší hydrant: řádek „Nadzemní/Podzemní" (`ni-typ`) začíná
  značkou místo ▲. Legenda barev v panelu nejbližších v l/min (`FLOW_GOOD_LMIN`/`FLOW_MID_LMIN` = 667 / 333,
  přepočet stávajících hranic 40 / 20 m³/h – obarvení se nemění). Cache `florian-v246`.

## Hotovo v1.242 — Oficiální značky hydrantů + průtok v l/min (přání hasičů)
- **Značky:** `SVG_NAD`/`SVG_POD` = oficiální značky požárních hydrantů tenkou bílou čarou v kolečku
  (nadzemní: kolečko + vřeteno s příčkou, bez vývodů, **červený** kotouč `#c62828`;
  podzemní: přeškrtnuté kolečko + vřeteno, **modrý** kotouč `#1565c0`). Obě 26×26, kotva ve středu.
  Režim průtoku přebarví kotouč regexem na obě barvy. Platí pro mapu, legendu i hlavičku karty.
- Odznak úkolu 🛠️ (`.uk-badge`) je nově **žlutý** (`#fbc02d`) – červená patří nadzemním H.
- **Nejbližší hydrant:** v hlavičce symbol vedle názvu (`.ni-title`/`.ni-sym`); průtok velký v l/min,
  malý v m³/h; v seznamu nejbližších průtok v l/min.
- Karta hydrantu (dlaždice `prutokLminTile`, dřív `prutokLsTile`), rychlý přehled „Nejbližší hydrant"
  (`nearVals().lmin`) a editace (dopočet + „Vyhovuje ≥ 240 l/min") ukazují **l/min**; m³/h zůstává.
- Helper `prutokLmin()` (×60, celé číslo), konstanta `PRUTOK_MIN_LMIN` (= 240).
- **Beze změny (ČSN / GIS):** data se dál ukládají v l/s; tisková sestava (`doPrint`), protokol
  o revizi a CSV export pro GIS zůstávají v l/s. Cache `florian-v245`.

## Hotovo v1.241 — Tlačítko „📲 Nainstalovat na plochu"
- Nový řádek `installRow`/`installBtn` v ovládacím panelu (pod 🚰 Vodovod), pro všechny role.
  Skryje se, když appka už běží nainstalovaná (`display-mode: standalone` / `navigator.standalone`).
- Chrome/Edge/Samsung: odchytí `beforeinstallprompt` a na klik vyvolá nativní dialog instalace.
- iPad/iPhone (Safari API nemá) a když prompt není k dispozici: `alert` s návodem pro daný
  prohlížeč (Sdílet → Přidat na plochu; menu ⋮ → Nainstalovat aplikaci…). Cache `florian-v244`.

## Hotovo v1.152 (tato session) — Protokol: výběr více obcí + Word ke stažení
- Klik na **📄 Protokol o revizi** → panel `protokolPanel` se **seznamem obcí (zaškrtávátka)**
  v rámci vybraného pracoviště/svazku (`protokolObce`, `buildProtokolPanel`, reuse tp-item/tp-c).
- **Stáhnout Word** (ne PDF) – `generateProtokolWord(towns)` složí protokoly vybraných obcí (každá
  na novou stránku, `page-break-before`) do **HTML-docu** (`application/msword`, `.doc`), otevře se
  ve Wordu a jde doplnit. Bez knihovny (inline CSS, BOM).
- `protokolSectionHtml(items,oblast)` = jeden protokol (refaktor z doPrintProtokol). `doPrintProtokol`
  a tisk přes #printArea zrušeny (nahrazeno Wordem).
- TODO: víc obcí = zatím jeden .doc (stránka/obec). Separátní soubory per obec = na požádání.

## Hotovo v1.151 (tato session) — Tlačítko „📄 Protokol o revizi"
- Nové tlačítko v menu (nad Tisk mapy). `doPrintProtokol()` vygeneruje tiskovou HTML sestavu
  (`.protokol` v `#printArea`, přes `window.print` → PDF) pro **vyfiltrovanou obec** (dle `matches`).
- Obsah: hlavička (obec, středisko, vlastník, provozovatel, datum, kdo) + požadavky ČSN;
  **A) tabulka hydrantů** (Č.H, umístění, typ, DN hydr/řadu, statický, hydrodyn., průtok l/s + m³/h,
  hodnocení Vyhovuje/Nevyhovuje/Nezměřeno) + souhrn; **B) rozestupy** (nejbližší soused přes
  `haversineM`, ≤ 2×poloměr) + verdikt; závěr, podpis. Seřazeno dle čísla H.
- (v1.147–1.150: „i" zelené+klik=poznámka, Info=přepínač info u všech H, tisk mapy jen číslo H,
  Číslo H v editaci, GPS v záhlaví karty – detaily v git logu.)

## Hotovo v1.146 (tato session) — Hover tooltip (číslo H + poznámka) + odznak „i"
- `applyPoznTooltips`: v běžném režimu (poznOn off) bind **hover** tooltip s **H<číslo> + poznámka**
  (pro markery s číslem nebo poznámkou). V režimu „📝 Poznámky" (poznOn) zůstává permanentně jen
  poznámka. Používá `candVal(h,'cislo')` a `poznText(h)`.
- Odznak u markeru **📝 → malé modré „i"** (info); `.pozn-badge` přebarven na modrou, serif kurzíva „i".
- **Tlačítko ℹ️ Info v menu** (vedle Foto/Čísla) → panel `infoPanel` s legendou (počty, přepínače,
  odznaky u značky, limity ČSN, verze). `buildInfoPanel()`.

## Hotovo v1.147 (tato session) — „i" odznak (barvy se doladily ve v1.148)
- Odznak „i" (`.pozn-badge`) klikatelný, `pointer-events:auto`, `data-id`.

## Hotovo v1.148 (tato session) — Číslo H do editace, „i" zelené+klik=poznámka, tisk mapy jen číslo
- **Číslo H v editačním formuláři** (`edCislo` „Číslo H v obci“) + v jeho záhlaví (`H<č.> · …`).
  Ukládá se do `domereni.cislo` (přednost před auto). → přiřazení čísla klikem na hydrant v mapě,
  poteče do GIS Název.
- Odznak **„i" zelený** (`#2e7d32`). **Klik na „i" = ukáže poznámku** (tooltip číslo+poznámka,
  `openTooltip`, auto-close 4 s), NE nápovědu (ta zůstává jen na tlačítku ℹ️ Info). `openInfoFromMap` zrušeno.
- **Tisk mapy: jen číslo H, bez poznámky** — odebrán permanentní pozn tooltip; CSS `body.mapprint`
  `.num-badge` vždy zobrazit, `.pozn-badge` skrýt.

## Hotovo v1.149 (tato session) — ℹ️ Info = přepínač info u všech H (zelený)
- ℹ️ Info už NEotevírá panel nápovědy – je to **přepínač** (`infoAllOn`): ukáže **číslo H + poznámka
  natrvalo u všech hydrantů** na mapě. `applyPoznTooltips` má 3 režimy: infoAllOn (perm. číslo+pozn
  u všech) → poznOn (perm. jen poznámka) → jinak hover (číslo+pozn). Tlačítko `#infoBtn.on` **zelené**.
- Odstraněn `buildInfoPanel` + `infoPanel` div. (Legenda/nápověda tím padla – pokud bude potřeba,
  dá se vrátit jinam.)
- TODO (příště): tlačítko „Generovat protokol o revizi" (obdoba „změny do GIS") – vytvoří protokol
  z aktuálních dat obce (viz vzor docx pro Radišov).

## Hotovo v1.150 (tato session) — GPS v záhlaví karty (náhled i tisk)
- GPS přesunuto **do prvního řádku karty** (`head-gps` v `openCard`, titulek dostal `flex:1`).
  Klik na GPS = **zkopírovat** do schránky (`cardGps`, navigator.clipboard). Odebráno z dolního
  seznamu údajů (bylo by dvakrát). V tisku (`doPrint`) GPS zůstává v řádcích jako dřív.

## Hotovo v1.145 (tato session) — Číslo H v tiskové sestavě (bez poznámky)
- `doPrint`: přidán řádek **„Číslo H v obci"** (první) a číslo do nadpisu tisku (`H<č.> · …`).
- Odebrán řádek **„Poznámka"** z tisku (na přání – jen čísla, ne poznámka).

## Hotovo v1.144 (tato session) — Přepínač „🔢 Čísla" (čísla H na klik)
- Čísla H (`.num-badge`) už NEnaskakují sama od zoomu – jsou za přepínačem **🔢 Čísla**
  (`cisloToggle`, `numOn`, default vyplý) vedle 📷 Foto v řadě. Hlavně pro starosty.
- `flNumZoom` gate změněn na `numOn && zoom>=NUM_ZOOM`. Zapnutí při oddáleném → hláška.
- (Vzorová GIS tabulka Radišov: doplněn prázdný sloupec „Hydrodynamický tlak [MPa]" – dle ČSN
  povinný, zatím nezměřeno. Karta už `0`/prázdno u tlakDyn zobrazuje jako „—" a nehodnotí jako
  závadu – `hasVal` bere 0 jako nezměřeno.)

## Hotovo v1.143 (tato session) — Číslo H černě, v kartě u názvu, a jako GIS round-trip pole
- Čísla H na mapě (`.num-badge`) **černý text** (border šedý #444).
- **Číslo H v kartě u názvu** — černý štítek `H<č.>` (`.h2num`) před názvem v `<h2>` (openCard).
- **`cislo` přidáno do `FL_EXPORT_FIELDS`** → jde do CSV exportu změn do GISu a je sledované jako
  změna (princip „GIS = jediný zdroj, tam i zpět").
- ⚠️ OTEVŘENÉ (governance): 18 čísel Staré Město je zatím zapečené v základních datech HYDRANTY
  (z Excelu), NE v reálném GISu. Aby GIS byl zdroj pravdy, je potřeba je do GISu dostat
  (buď jednorázový CSV ID→číslo pro importy do GIS, nebo přes změnový report). + dořešit,
  do kterého GIS atributu číslo patří (čeká na uživatele).

## Hotovo v1.142 (tato session) — Počty podle výřezu + čitelnější čísla H
- **Počty 🔵🟢🟣 nahoře jsou teď podle VÝŘEZU mapy** (volba B): `flVisibleFireCount`,
  `candShownCount`, `flMarkedCount` filtrují navíc přes `map.getBounds().contains`. Přepočet
  navázán na `map.on('moveend')` → rolování/zoom čísla mění. (Pořád i podle filtru pracoviště/obec.)
- **Čísla H (`.num-badge`) čitelnější:** větší (14px), hranatý rámeček (border-radius 3px, bílé
  pozadí, modrý okraj+text), nezvýrazněně (font-weight 600), a hlavně **vedle symbolu**
  (`left:100%`, ne přes něj) – dřív se schovávalo za symbol H.

## Hotovo v1.141 (tato session) — Oprava: 🟢 Vybrané v počítadle sedí s viditelností
- Bug (od v1.136): počítadlo ukazovalo 🟢 6 i když se žádné zelené nekreslily (schovaná vrstva
  🟢 Vybrané / aktivní semafor). `flMarkedCount()` nezohledňoval podmínky viditelnosti.
- Fix: přidány stejné gaty jako v renderMarked/renderCand — `revStatusFilter` → 0;
  `!candOn && !markedShownOn` → 0. Teď počet 🟢 vždy odpovídá tomu, co je na mapě vidět.
- POZN. k počítadlu: 🔵🟢🟣 jsou podle FILTRU (pracoviště/obec/svazek), NE podle výřezu mapy –
  rolování/zoom je nemění. Jen počet u „📷 Foto" je podle výřezu (getBounds).

## Hotovo v1.140 (tato session) — Počet fotek na tlačítku „📷 Foto"
- Po zapnutí přepínače se na tlačítku ukáže číslo `(N)` = počet hydrantů s fotkou v aktuálním
  výřezu mapy (`fotoOnMapCount()` přes `map.getBounds().contains`). Aktualizace při zapnutí,
  zoomu (`flNumZoom`) i posunu mapy (`map.on('moveend')`). Vyplý přepínač → číslo zmizí.
- POZN.: „📷 Foto" je full-width, vedle je místo na budoucí druhé tlačítko (nápad: filtr „bez fotky").

## Hotovo v1.139 (tato session) — Foto bubliny: gate na přiblížení (ne výběr obce)
- Podmínka „vybraná obec" zrušena (uživatel radši jen přijede/přiblíží mapou). Bubliny se ukážou
  když: **toggle „📷 Foto" ON a zoom ≥ FOTO_ZOOM (15)**. `updFotoBadges()` volané z toggle handleru,
  z `flNumZoom` (zoomend) i z `applyFilter`. Zapnutí při oddáleném → hláška ať přiblíží.
- Odstraněno `anyAreaSelected`. Zbytek bublin (`.foto-badge`, klik=velké foto) beze změny.

## Hotovo v1.138 (tato session) — Foto: přepínač bublin, gate na vybranou oblast, galerie zrušena
- **Fotogalerie v menu ZRUŠENA** (tlačítko, panel, buildFotoPanel/fotoItems/updFotoCount/… + CSS
  mřížky). Zůstává jen bublinový systém u markerů.
- **Nový toggle „📷 Foto"** (`fotoToggle`, `fotoBadgeOn`, v řadě pod 💡/📝) – default vyplý,
  po zapnutí zmodrá (`#fotoToggle.on`). Řeší dřívější „svítí pořád".
- **Bubliny se ukážou jen když: toggle ON a je vybraná obec/pracoviště/svazek** (`anyAreaSelected`).
  `updFotoBadges()` přepíná třídu `.fotos-on`; voláno z toggle handleru i z `applyFilter()`
  (změna filtru → bubliny naskočí/zmizí). Zapnutí bez výběru → hláška ať vybere obec.
- Zoom-gate pro fotky odstraněn (řídí to toggle+oblast); `flNumZoom` zpět jen pro čísla H.
- Bublina (`.foto-badge` v `iconForItem`), klik = velké foto (capture listener) – beze změny.

## Hotovo v1.137 (tato session) — Miniatura fotky přímo u markeru na mapě
- To bylo hlavní přání: u každého H s fotkou se při přiblížení (zoom ≥ FOTO_ZOOM=16) objeví
  **bublinka s miniaturou** nad markerem (`.foto-badge` v `iconForItem`, gate `.fotos-on`
  z `flNumZoom`). Hned je vidět, který H má/nemá foto → kde fotka chybí.
- **Klik na miniaturu → velké foto** přes `flZoomPhoto`. Řešeno delegovaným listenerem na
  map containeru v **capture fázi** + `stopPropagation`, aby se místo karty otevřel zoom.
- `iconForItem` má foto-badge v try/catch (markery se staví na ř.1369 před foto-daty = TDZ).
  Překreslení přes `rebuildMarkersBadges()`: po načtení lokálních fotek, při Firebase `florian_foto`
  sync, a v `reopenCard` (přidání/smazání/otočení).
- Fotogalerie v menu (v1.133/1.135) zůstává jako doplněk pro procházení vyfiltrované oblasti.

## Hotovo v1.136 (tato session) — Horní počítadlo rozděleno na 3 kategorie
- Počítadlo v topbaru (`#count`, `flRenderCount`) teď ukazuje **zvlášť 🔵 Požární · 🟢 Vybrané · 🟣 Ostatní**
  (dřív jen jedno číslo + „ostatní"). Barvy = legenda appky (coverage matrix).
- Nová `flMarkedCount()` = počet 🟢 vybraných „k doměření" (`kandMarked`) v aktuálním výběru,
  bez povýšených/reklasifikovaných, respektuje filtr (`markInSel`). Try/catch kvůli volání při startu.
- 🔵 vždy; 🟢 jen když >0; 🟣 jen když je zapnutá vrstva Ostatní (`candOn`). Tooltip vysvětluje.
- `flRenderCount()` volán navíc z `renderMarked()` → počty se osvěží při značení/odznačení vybraných.

## Hotovo v1.135 (tato session) — Fotogalerie omezená na vyfiltrovanou oblast
- **Oprava „nefunguje":** galerie dřív renderovala fotky celého datasetu naráz → na telefonu
  se zaseklo/prázdno. Teď se řídí aktuálním filtrem (`matches(h)` + `selectedStrediska/Owners/Towns`).
- `fotoFilterActive()` = zaškrtnuté aspoň jedno pracoviště/svazek/obec. Bez výběru panel ukáže
  výzvu „Nejdřív si vyber pracoviště/obec/svazek". S výběrem = jen fotky té oblasti.
- `fotoItems()` má try/catch (bezpečné i při volání z `applyFilter()` při startu, kdy photoData
  ještě není inicializováno). `fotoRefresh()` volané z `applyFilter()` → počet i otevřený panel
  sledují filtr. Badge počtu = počet fotek v aktuální oblasti.

## Hotovo v1.134 (tato session) — Navigační „follow" režim polohy
- Tlačítko 📍 Moje poloha má teď **3 stavy** (jako Mapy Google), řídí `follow` + `setLocState()`:
  - vypnuto → klepnutí = GPS zap + sledování (`follow=true`, plné modré tlačítko `.on`)
  - sleduji → na každý fix `map.panTo(e.latlng)` = mapa jede s tebou; klepnutí = vypnout
  - pozastaveno → když uživatel šoupne mapou (`dragstart`), `follow=false`, tlačítko pulzuje
    (`.paused`); klepnutí = vycentruje na polohu a zase sleduje
- **Wake Lock** (`acquireWake`/`releaseWake`) drží displej rozsvícený během sledování, re-akvizice
  na `visibilitychange` — funguje jako navigace za jízdy.
- `panTo` nespouští `dragstart`, takže auto-posun follow nekoliduje s detekcí ručního posunu.

## Hotovo v1.133 (tato session) — Fotogalerie v menu
- Nové tlačítko **📷 Fotogalerie** v hamburger menu (`fotoBtn` + panel `fotoPanel`, za 🔔 Oznámení),
  s počtem fotek v závorce (`updFotoCount`).
- Panel = mřížka náhledů (3 sloupce) všech fotek z karet hydrantů (zdroj `cloudPhotos`||`photoData`,
  klíč = `h.id`), řazeno podle obce + popisku. Pod náhledem popisek (label + obec + č. H).
- **Klik na fotku** → zvětšení přes celou obrazovku (využívá existující `flZoomPhoto` vč. rotace).
  **Klik na popisek** → zavře galerii, přiblíží mapu na hydrant a otevře jeho kartu.
- Počet/galerie se aktualizuje při Firebase `florian_foto` on('value') i po lokální změně (`reopenCard`).
- Klíč fce: `buildFotoPanel()`, `fotoItems()`, `updFotoCount()`, `closeFotoPanel()` (~ř. 2550).

## Hotovo v1.132 (tato session) — oficiální data Staré Město (18 z 23 hydrantů)
- **Staré Město ze „Seznam PH" doplněno pro 18 hydrantů** (17 spárováno podle č.p., H8 podle
  „u KD" → id 2173). Doplněno `cislo` (1–23), `dnPotrubi` (150/110/90), `umisteniText`
  (umístění + poznámka, **osobní jména majitelů vypuštěna** kvůli soukromí; závorky pryč,
  prefix „Staré Město" pryč). `tlakStat`+`prutok` nastaveny na hodnoty ze seznamu (shodovaly
  se s tím, co app měla → potvrzuje převod).
- **Jednotka tlaku „Atm" → MPa ÷10** — POTVRZENO: atm÷10 sedí PŘESNĚ na existující app tlakStat
  (3,9 atm → 0,39 MPa = app). Takže Staré Město = hydrostatický v MPa, jako Bílá Studně.
  (Přehled jednotek: Radišov „Mpa"=bar ÷10 · Bílá Studně „MPa" přímo · Staré Město „Atm" ÷10.)
- **NESPÁROVÁNO (k ručnímu dořešení, 5):** H1 (č.p.36 – v app chybí), H9 (č.p.269 – app má 270),
  H10 (JIH, točna – bez č.p.), H18 (areál letiště – bez č.p.), H23 (č.p.317 – app má 321).
  Doplnit ručně v appce nebo přes GPS, až se potvrdí, který app bod to je.

## Hotovo v1.131 (tato session) — větší čísla + jen při přiblížení + oprava filtru obcí
- **Oprava filtru: hydranty bez adresy padaly pod špatné město.** `OBEC_NAME` se plnil PRVNÍM
  viděným městem obce → 4 body bez adresy v obci 578789 (vlastník „Skupinový vodovod") spadly
  pod „Radišov" (první v poli). Nově se `OBEC_NAME` plní **nejčastějším** městem obce → 578789
  = „Staré Město". Radišov teď ve filtru ukáže jen své 4. (obec 578789 = Staré Město, katastry:
  Radišov 754471, Staré Město+Bílá Studně 754480.)
- **Čísla H na mapě větší** (`.num-badge` font 12,5 px, ø ~20 px, rámeček 2 px).
- **Čísla se ukážou až při přiblížení** (`zoom ≥ NUM_ZOOM=16`): `flNumZoom` na `zoomend`
  přepíná třídu `nums-on` na kontejneru mapy; `.num-badge{display:none}` → `.nums-on .num-badge
  {display:block}`. Na přehledu se čísla nepletou, cluster je stejně schová.

## Hotovo v1.130 (tato session) — číslo hydrantu jako odznak na mapě
- **Oficiální číslo H v obci se ukazuje jako malý odznak na značce na mapě** (`.num-badge`,
  tmavě modrý kroužek vpravo dole, **jen číslo** — 1/2/3…, bez „H"). V `iconForItem` (obě
  varianty vč. revMode) přes `candVal(h,'cislo')`. Svítí jen u hydrantů, co číslo mají
  (Radišov 1–4, Bílá Studně 1–3); při oddálení schová cluster. Poznámka/umístění zůstává
  v kartě (na klik, podtitulek). V kartě je pořád i chip 🏷️ H<č>.
- Pozn.: „špatné očíslování" u Radišova (H4/H5) byly staré ručně psané poznámky — mizí
  filtrem z v1.127; pokud uživatel viděl stále, byla to **neobnovená stránka / cache**
  (sw je network-first → stačí reload; „Do GISu" mezera byla taky jen stará cache).

## Hotovo v1.129 (tato session) — VRÁCENO: naměřený tlak je HYDROSTATICKÝ (revert v1.128)
- **Vrácena změna z v1.128.** Uživatel upřesnil: naměřený tlak ze seznamů je měřen
  **při zavřeném H → hydrostatický** (ne hydrodynamický). Takže hodnota patří do `tlakStat`
  (jak byla původně ve v1.124/1.125). Přesunuto zpět: `tlakStat` = naměřeno
  (0,58/0,42/0,38 · 0,4/0,5/0,36/0,52), `tlakDyn` = „0" (neměřeno; `hasVal('0')`=false → bez
  „nevyhovuje"). **Hydrodynamický se teprve doměří** (za průtoku).
- **Správná konvence do budoucna:** tlak ze „Seznam PH" (H-stat, zavřený H) → `tlakStat`
  (hydrostatický). Hydrodynamický ČSN se doplní z pozdějšího měření za průtoku.
- Pozn.: uživatel upozornil, že „v tabulce (Excelu) je to uvedeno špatně" — hlídat při
  dalších obcích (labely sloupců / jednotky; už dřív nalezen unit-bug l/s vs m³/h u Bílé Studně).

## Hotovo v1.128 (tato session) — oprava: naměřený tlak je HYDRODYNAMICKÝ, ne statický
- **Oprava zařazení tlaku (Radišov + Bílá Studně, 7 bodů).** Hodnota tlaku z „Seznam PH"
  (měřeno za průtoku Hydranttestem) je **hydrodynamický** tlak, ne hydrostatický — i když
  Excel měl v hlavičce „H-stat". Dle uživatele (odborník): naměřeno = hydrodynamický,
  hydrostatický se teprve doměří. Přesunuto: `tlakDyn` = naměřená hodnota
  (0,58/0,42/0,38 · 0,4/0,5/0,36/0,52), `tlakStat` **vyprázdněno** (nezměřeno).
- Důsledek: **ČSN 73 0873 se teď vyhodnotí správně** (hlídá hydrodynamický ≥ 0,2 MPa) —
  všechny tyto body vyhovují. Dřív byl dynamický 0 → nevyhodnocovalo se.
- **Pozor do budoucna:** u dalších obcí zapisovat naměřený tlak ze seznamů do
  **hydrodynamického** (`tlakDyn`), ne do `tlakStat`. (Oprava k v1.124/1.125.)

## Hotovo v1.127 (tato session) — poznámka „jen číslo / H4" se nepovažuje za poznámku
- **Oprava: u Radišova svítily na mapě štítky „H4/H5" (i duplicitně).** Byly to poznámky,
  které si uživatel dřív ručně dopsal (číslo za „H" do pole poznámka, ve Firebase `domereni`).
  Teď jsou redundantní (oficiální číslo je v chipu 🏷️). `poznText` nově vrací '' pro poznámku,
  která je **jen číslo nebo „H<číslo>"** (regex `^H?\s*\d{1,3}$`) → nebere se jako poznámka
  (žádný odznak 📝 ani štítek na mapě). Skutečné poznámky („v komunikaci", „H4, u školy")
  zůstávají. (Navazuje na filtr balastu z v1.98.)

## Hotovo v1.126 (tato session) — umístění/poznámka do podtitulku karty (na klik)
- **Číslo H „na klik" (v kartě)** — chip 🏷️ H<č> už je v hlavičce od v1.124; stálý odznak
  na mapě zatím NEděláme (uživatel preferuje jen v kartě). Návrh odznaku hotov (scratchpad),
  parkuje.
- **Umístění/poznámka z Excelu v podtitulku karty — bez řádku navíc.** Nové zdrojové pole
  `umisteniText`; podtitulek karty (`.sub`) ukazuje `candVal(h,'umisteniText')||txt(h.umisteni)`
  → místo „na řadu" ukáže třeba „u č.p. 45" (Radišov) nebo „mezi čp 6 a 8 · v komunikaci"
  (Bílá Studně). Doplněno 7 bodům (Radišov 4 + Bílá Studně 3). Řeší obavu „řádek navíc".
- GIS: číslo/poznámka nemají v GIS exportu vlastní sloupec (viz CSV schéma) → do GISu půjde
  vše do `Poznámka` (jediné volné pole), formát doladit se správcem GIS. Export CSV lze
  srovnat na přesné hlavičky GIS (`Hydrant_vod_info.csv`).

## Hotovo v1.125 (tato session) — oficiální data Bílá Studně + oprava průtoku (m³/h→l/s)
- **Bílá Studně (3 body) doplněna ze seznamu** (párování dle č.p. + typu): id 3785=H1
  (Bílá Studně 2, nadz), 2228=H2 (6, podz), 2229=H3 (12, podz). Doplněno `cislo` (1–3),
  `dnPotrubi` (80), `tlakStat` beze změny (0,58/0,42/0,38 — Excel už v MPa).
- **DŮLEŽITÉ — oprava průtoku:** app měla u těchto 3 uložené **m³/h omylem jako l/s**
  (39,1 / 15,6 / 16,6). Opraveno na správné l/s (**10,9 / 4,3 / 4,6**). Ovlivňuje i
  auto-vyhodnocení ČSN (≥4 l/s). Pozor: tenhle unit-bug může být i u dalších obcí —
  ověřovat proti seznamům (l/s vs m³/h = ×3,6).
- Rozdíl mezi seznamy: **Radišov měl tlak v barech** (÷10), **Bílá Studně už v MPa**.
  Umístění „měkčí" (mezi čp 6 a 8), ale číslo popisné + typ na spárování stačí.
- Rozpracováno (viz níže): číselný odznak H na mapě (návrh hotov, čeká na schválení),
  editovatelné pole „Číslo H", umístění text (počká na správce GIS).

## Hotovo v1.124 (tato session) — oficiální čísla H + DN potrubí z Excelu (Radišov)
- **Doplněna oficiální data z „Seznam PH" (Excel starostů/VHOS) pro Radišov** přímo do
  zdrojových dat `HYDRANTY` (4 body). Párování **podle čísla popisného**: app `upresneni`
  „Radišov 45" ↔ Excel „umístění" „u č.p. 45". Mapa: id 2148=H1(45), 2147=H2(5), 840=H3(42),
  837=H4(32). Doplněno/aktualizováno: `cislo` (1–4), `dnPotrubi` (80/80/100/80), `prutok`
  (zaokr. na 1 desetinu: 9,9/13,8/9,5/11,7), `tlakStat` (Excel „Mpa" byly bary → ÷10:
  0,4/0,5/0,36/0,52). Měření z 15.7.2025.
- **Nový chip v kartě „🏷️ H<č>"** (`cisloHChip`, čte `candVal(h,'cislo')`) v hlavičce vedle
  „📏 nejbližší H". DN potrubí se ukazuje přes existující řádek (v1.105), `dnPotrubi` je i v
  `FL_EXPORT_FIELDS`.
- **Postup pro další obce (až přijdou seznamy):** stejný styl — najít hydrant podle textu
  umístění (č.p.) ↔ `upresneni`, zapsat do zdrojových `HYDRANTY`: `cislo`, `dnPotrubi`,
  `prutok` (1 des.), `tlakStat` (bar→MPa). Skript na patch objektů viz commit v1.124.
  Pozor: tlak v Excelu bývá v barech i když hlavička říká „Mpa" (÷10).

## Hotovo v1.123 (tato session) — zrušeno pracovní číslo H u bodů k doměření
- **Globální pořadové číslo „H1, H2…" u vybraných bodů zrušeno** (bylo arbitrární, plete se
  s oficiálním číslem hydrantu). Vybraný bod = zelený puntík s **✓** (`candIcon` badge),
  karta „✓ Vybráno k doměření", tlačítko „✓ Vybráno — zrušit".
- **Seznam „Změřit" se řadí podle obce** (`_domTown`, `localeCompare cs`), ne podle pořadí
  kliku; položky vedou obcí místo čísla (todo i historie).
- **Nová čísla se nepřidělují** (odebrán back-fill IIFE + `idx` z `markCand`). `flSeq/flNextNum/
  cislujDomereni` ponechány (nevolají se), stará uložená čísla se nemažou, jen nezobrazují → vratné.
- Pozn.: oficiální per-obec číslování H (ze seznamu starostů v Excelu) je samostatná věc —
  plánuje se doplnit do karty z nahraných tabulek (viz níže „Rozdělané").

## Hotovo v1.122 (tato session) — tip „foťte na šířku" u fotky
- **Decentní nápověda u tlačítek fotky** v obou kartách (`.ptip` pod `.pbtns`):
  „💡 Nejlépe foťte na šířku (naležato)". Orientaci systémového foťáku z webu vynutit
  nejde (`<input capture>`), tak aspoň doporučí — fotky se v kartě i clusteru zobrazují
  na ležato, takže landscape sedí líp (a míň se pak musí otáčet přes 🔄).

## Hotovo v1.121 (tato session) — plné názvy v mřížce + sjednocená mezera
- **Zkratky v mřížce nahrazeny plnými názvy:** 🔵 Požární / 🟢 Vybrané / 🟣 Ostatní
  (dřív Pož./Vybr./Ost.) — místa je dost (mřížka je široká jako panel).
- **Sjednocená mezera pod mřížkou:** `.cov-matrix` mělo `margin-bottom:8px`, který se
  sčítal s `gap:8px` ve `.ctrl` (flex column) → dole dvojnásobná mezera. Margin odebrán,
  teď mezera stejná jako mezi ostatními tlačítky hamburgeru.

## Hotovo v1.120 (tato session) — oprava „Nepokryto" nezhasínalo + mezera v „Do GISu"
- **Oprava: „Nepokryto" (`gapToggle`) po vypnutí nezhasínalo body.** Zapnutí „Nepokryto"
  si samo zapne vrstvu Ostatní (aby bylo co zvýraznit), ale vypnutí dřív jen zrušilo
  oranžové zvýraznění a vrstvu nechalo zapnutou → body zůstaly na mapě. Nově příznak
  `gapTurnedCand`: když vrstvu zapnulo „Nepokryto", při vypnutí ji zase zhasne
  (`candToggle.click()`); když si ji zapnul uživatel sám, nechá ji a zruší jen zvýraznění.
  Po přepnutí volá `buildCovPanel()` (sync mřížky – Ostatní „vidět").
- **Oprava mezery v „🔼 Do GISu".** Prázdný `<span id="gisCount">` byl samostatná flex
  položka tlačítka (`.btn-toggle{gap:7px}`) → zbytečná mezera + text utíkal od středu.
  Text i počet nově v jednom obalovém `<span>` (žádná flex mezera uvnitř), počet dostává
  vlastní mezeru jen když je (`' ('+n+')'`). Tlačítko je čistě vycentrované.

## Hotovo v1.119 (tato session) — dvojice tlačítek + Poznámky bez přepínače
- **Nepokryto + Poznámky do jedné dvojice** (`.ctrl-row`): „💡 Nepokrytá oblast" zkráceno
  na **„💡 Nepokryto"**, vedle „📝 Poznámky".
- **Tisk mapy + Do GISu do dvojice** (`.ctrl-row`): „🔼 Nahrání do GISu" zkráceno na
  **„🔼 Do GISu"**. Na mobilu je `#printMapBtn` skrytý → „Do GISu" se roztáhne na celou
  šířku (flex, jako u ostatních dvojic).
- **Poznámky: zrušen posuvník `.sw`**, místo něj se tlačítko **zabarví, když je zapnuté**
  (`#poznToggle.on` = modré, jako ostatní přepínače). Sjednodušší a konzistentní.
- Ušetřeny 2 řádky v hamburgeru.

## Hotovo v1.118 (tato session) — poloměr 200 m napevno, poznámka v titulku mřížky
- **Selektor poloměru (100/150/200 m) v mřížce zrušen** — poloměr je napevno `COVERAGE_RADIUS`
  = 200 m (default). Ušetřen celý řádek. Místo něj **poznámka v titulku**:
  „🎯 Zobrazení a pokrytí · poloměr 200 m" (`.cm-r`, decentní menší text). `setCoverageRadius`
  zůstává v kódu (nevolá se), COVERAGE_RADIUS dál 200. (Kdyby bylo někdy potřeba měnit,
  vrátit chipy.)

## Hotovo v1.117 (tato session) — mřížka „Zobrazení a pokrytí" (3 druhy H × vidět/pokrytí)
- **Sloučené tlačítko „🎯 Pokrytí a zobrazení" (rozbalovací panel) nahrazeno kompaktní
  mřížkou přímo v hamburgeru** (`#covMatrix`, inline v `.ctrl`, žádné rozklikávání).
  Tři řádky = tři druhy H (**🔵 Pož. / 🟢 Vybr. / 🟣 Ost.**), dva sloupce = **👁 vidět**
  (vrstva na mapě) a **🎯 pokrytí** (kruhy v barvě druhu). Pod tím výběr poloměru.
- **Třetí kategorie přejmenována na „Vybrané"** (dřív „K doměření" v tomto ovládání;
  v mřížce zkratka „Vybr."). Feature/panel „Změřit" zůstává.
- **Nové přepínače viditelnosti vrstev:** `fireLayerOn` (🔵 vidět → add/removeLayer
  `cluster`) a `markedShownOn` (🟢 vidět → guard v `renderMarked`). Oba default `true`.
  🟣 vidět reuse existující `candToggle` (vrstva Ostatní hydranty). Pokrytí beze změny:
  `coverageOn`/`domCovOn`/`othersCovOn`. „Vše" (`allBtn`) resetuje i viditelnost na true.
- `buildCovPanel()` teď kreslí mřížku do `#covMatrix` a napojuje `.cm-c` buňky na
  `setFireLayer`/`setCov('fire')`/`setMarkedShown`/`setCov('dom')`/candToggle/`setCov('oth')`.
  `updateCovBtn` zredukováno na `flHeaderSub` (tlačítko `covBtn` + panel `covPanel` zrušeny,
  stejně tak IIFE handler; init render přes `buildCovPanel()`). Tisk-restore respektuje `fireLayerOn`.

## Hotovo v1.116 (tato session) — delší tlačítko Pracoviště + otočení fotky
- **Tlačítko „Pracoviště" delší, „Vše" zúžené.** `#allBtn` dostal `flex:0 0 auto`
  (přes id, aby přebilo `.ctrl-row>button{flex:1}`) → „Vše" se smrskne na obsah a
  „Pracoviště" (flex:1) zabere zbytek řádku. Jmenovka `#stredLbl` má vlastní
  `max-width:240px` (dřív sdílených 150px) → vejde se celý název pracoviště.
- **Otočení fotky v kartě.** Nové tlačítko **🔄** v `.pbtns` (u Vyfotit/Galerie/🗑️,
  jen když fotka je) v obou kartách (požární i kandidát). `rotatePhoto(h)` **nemění
  pixely** — jen uloží **příznak úhlu** 0/90/180/270° (klik = +90° po směru hodin):
  do `photoRot` + localStorage `florian_photo_rot` a do Firebase
  `florian_foto/<id>.rot` (`.update`, `cloudRot` z listeneru, cloud vyhrává jako
  u url). Zobrazení otočí přes **CSS `transform:rotate`** — miniatura `.pimg`
  (u r90/r270 přepnuto na `object-fit:contain`), zoom `#photoZoom img`
  (r90/r270 mají `max-width:94vh/max-height:94vw`, ať se vejdou) i tisk `.pphoto`.
  Třída se sází přes `rotCls(id)` v markupu, `flZoomPhoto(src,deg)`. **Funguje i pro
  fotku od kolegy jen v cloudu** (nečte se obraz → žádný CORS problém) a otočení
  se **propíše všem** (uloženo u fotky). `deletePhoto` maže i rotaci. Řeší
  „Rozstání 91: foto naležato, focené nastojato".

## Hotovo v1.115 (tato session) — tlačítko „Vše" u Pracoviště + roletky se zavírají po výběru
- **Nové tlačítko „Vše"** ve dvojici s „Pracoviště" (`.ctrl-row`) — zruší filtry a ukáže všechny
  požární H (přesunut sem `allBtn`, zviditelněn, přejmenován). Odebráno z panelu Pokrytí
  („🎯 Všechny požární H" v sekci Zobrazení) i skryté tlačítko z lišty. `#stredLbl` dostal ellipsis.
- **Roletky filtrů se po výběru zavřou:** výběr pracoviště / svazku / obce (`onchange`
  checkboxu) nově zavře příslušný panel (`panel.classList.remove('open')`). Multi-výběr jde
  dál přes znovuotevření.

## Hotovo v1.114 (tato session) — shrnutí pokrytí přesunuto do horního řádku
- Shrnutí vybraného pokrytí je nově **v podtitulku modré hlavičky** (`flHeaderSub`), vedle
  vybraného pracoviště/obce: „Požární hydranty · 🏭 Jevíčko · 🏘️ Chornice · 🎯 🔵🟣 200 m · ➕ Ostatní H".
  `updateCovBtn` volá `flHeaderSub`, takže se to obnoví při změně pokrytí i filtrů.
- **Zrušen samostatný řádek `#covSum` pod tlačítkem** (z v1.113) + jeho CSS/`updateCovSummary` —
  ať to není dvakrát.

## Hotovo v1.113 (tato session) — řádek shrnutí v liště pod tlačítkem Pokrytí (přesunuto v1.114)
- (Zavedeno `#covSum` pod tlačítkem; v1.114 přesunuto do horní hlavičky.)

## Hotovo v1.112 (tato session) — tlačítko Pokrytí ukazuje, co je vybráno
- Tlačítko přejmenováno na **„🎯 Pokrytí a zobrazení"** (sladěno s hlavičkou panelu).
- `updateCovBtn` nově **rozsvítí aktivní volby**: barevné tečky zapnutých kategorií
  (🔵 Požární / 🟢 K doměření / 🟣 Ostatní) + poloměr, `➕` když je vrstva Ostatní hydranty.
  Když je něco zapnuté, tlačítko se zvýrazní (`#covBtn.on` modrý rámeček/text). Volá se
  i z `buildCovPanel`, takže popisek drží aktuální stav.

## Hotovo v1.111 (tato session) — „Ostatní H" a „Všechny požární H" do panelu Pokrytí
- Panel přejmenován na **„🎯 Pokrytí a zobrazení"**; přibyla sekce **Zobrazení**:
  - **➕ Ostatní hydranty** (přepínač, zrcadlí `candOn`) — ovládá skrytý `candToggle`.
  - **🎯 Všechny požární H** (akce) — spouští skrytý `allBtn` (reset filtrů).
- Tlačítka `candToggle` a `allBtn` **skryta z lišty** (`display:none`, zůstávají v DOM →
  vazba `gapToggle→candToggle` funguje). Lišta kratší o 2 tlačítka.
- **Zapnutí „🟣 Ostatní" pokrytí rovnou zapne vrstvu** Ostatní hydranty (`setCov` → `candToggle.click()`),
  ať se fialové kruhy hned ukážou.

## Hotovo v1.110 (tato session) — oprava: tlačítko polohy překrývalo panel
- `.locate` mělo `z-index:900` stejně jako `.ctrl`, a bylo v DOM později → kreslilo se
  nad rozbaleným panelem (Pokrytí ap.). Sníženo na **`z-index:899`** (pod lištu, stále nad
  mapou) → panel je teď nad tlačítkem polohy.

## Hotovo v1.109 (tato session) — pokrytí sjednoceno do jednoho panelu
- **Tři tlačítka pokrytí** (Pokrytí+selektor, Pokrytí doměřovaných, Pokrytí ostatních)
  sloučena do **jednoho „🎯 Pokrytí ▾"** (`covBtn` → panel `covPanel`, `buildCovPanel`).
  Lišta/hamburger se tím zkrátí (3 tlačítka → 1).
- Panel: **poloměr** (chipy 100/150/200 m, přes `setCoverageRadius`) + tři kategorie
  s přepínačem a barvou: 🔵 Požární, 🟢 K doměření, 🟣 Ostatní. Popisek tlačítka drží
  aktuální poloměr. Hinty u „Ostatní" (zapni vrstvu / zúži na obec) jsou v panelu.
- Logika kreslení kruhů beze změny (jen přesunuté ovládání); `setCov()` + `applyCovLayers()`.

## Hotovo v1.108 (tato session) — pokrytí i pro „Ostatní" (neoznačené kandidáty)
- **Nový přepínač „🟣 Pokrytí ostatních"** (`othersCovToggle`, `othersCovOn`) vedle „Pokrytí"
  a „Pokrytí doměřovaných". Kreslí **fialové** kruhy (`#8e24aa`) u neoznačených kandidátů —
  vizuálně odlišené od modrých (požární) a zelených (k doměření).
- **Výkon:** kreslí se jen po **zúžení na obec/středisko** (`visibleObecSet()`), a max **800**
  kruhů. Bez filtru / při zapnutí bez vrstvy „Ostatní hydranty" appka jednou napoví.
- Poloměr sdílí se všemi vrstvami (selektor 100/150/200 m u tlačítka Pokrytí, už z v1.97).

## Hotovo v1.107 (tato session) — GIS nahrávání do jednoho panelu (Požádat/Stáhnout + historie)
- **Sjednoceno do jednoho tlačítka „🔼 Nahrání do GISu (N)"** (`gisBtn`) → panel `gisPanel`
  (`buildGisPanel`). Zrušena samostatná tlačítka Export + Poprosit + řádek historie.
- Panel: stav „Ke stažení: N změn od posledního nahrání", **akce dle role** — GIS/Admin
  „📤 Stáhnout změny (CSV)", ostatní „🔼 Požádat o nahrání" (přejmenováno z „Poprosit").
  Pod tím **historie žádostí a nahrání** (`_gisReqList` z `florian_gis_requests`, 🔼 žádost /
  ✅ nahráno + čas). `flApplyRoleUI` už jen aktualizuje počet + přestaví panel. `gisBtn` vidí všichni.

## Hotovo v1.106 (tato session) — Tisk mapy skrytý na mobilu/landscape
- `#printMapBtn{display:none}` v `@media (max-width:640px),(max-height:480px)` — tisk mapy je
  desktopová věc; na telefonu i landscape se skryje, na tabletu/desktopu zůstává.

## Hotovo v1.105 (tato session) — pole „Osazen na potrubí DN" v kartě
- **Nový údaj `dnPotrubi`** (DN potrubí, na kterém je hydrant osazen — jiné než DN hydrantu).
  V edit formuláři `#edDnPot` = select (— / 80 / 100 / 150). Ukládá se do `domereni.dnPotrubi`.
  Zobrazeno v detailech karty („Osazen na potrubí DN", za „DN hydrantu"). Přidáno do
  `FL_EXPORT_FIELDS` → jde i do CSV pro GIS.

## Hotovo v1.104 (tato session) — historie žádostí o nahrání do GISu + další dvojice
- **Historie žádostí/nahrání do GISu** (`#gisReqHist`, viditelná všem — ať se neprosí 2×).
  „Poprosit" zapíše do `florian_gis_requests` (`{type:'req',by,pid,n,ts}`), export zapíše
  `{type:'done',by,ts}`. Listener `limitToLast(30)` → `flRenderGisReq` (poslední nahoře jako
  hlavička „🕘 …", rozklik ukáže 10 posledních). `fmtDateTime`. **Vyžaduje DB pravidlo
  `florian_gis_requests` (auth!=null)** — přidáno v `mojebudky/database.rules.json` (auto-deploy).
  Komu žádost chodí: role **GIS + Admin** (`flGisTargets`) — admin/Petr ji tedy dostává.
- **Dvojice K doměření + Úkoly** vedle sebe; „K doměření" tlačítko přejmenováno na **„Změřit"**
  (kratší). (Panel/feature interně dál „k doměření".)

## Hotovo v1.103 (tato session) — kratší hamburger · landscape · poprosit i pro vedení · oprava nejbližší H
- **Kratší hamburger:** dvojice tlačítek vedle sebe přes `.ctrl-row` (flex) — **Svazek+Obce**
  a **Tým+Oznámení**. Skrytý člen dvojice (např. Tým u nadmina) nechá druhého roztáhnout na
  celou šířku. Panely (`.town-panel`) přesunuty za řádek; pozicování drží (`offsetTop` je vůči
  `.ctrl`, `.ctrl-row` je static).
- **Otočení na šířku:** `manifest.json` `orientation` `portrait`→`any` (odemkne PWA). Mobilní
  layout (hamburger + spodní panely + rolovací `.ctrl`) se pouští i při nízké výšce:
  `@media (max-width:640px), (max-height:480px)` → landscape na telefonu se nerozbije.
- **„Poprosit o nahrání" i pro vedení a admina:** `flApplyRoleUI` — export vidí GIS+admin,
  poprosit vidí kdokoli KROMĚ GIS (tj. i vedoucí, i admin). Jen GIS člověk reálně nahrává.
- **Oprava chipu „nejbližší H":** zeleně nově při **vzdálenost ≤ 2× poloměr pokrytí** (kruhy se
  překrývají = rozestup OK), ne ≤ poloměr. Při poloměru 150 m = právě 300 m dle ČSN.

## Hotovo v1.102 (tato session) — GIS část A: poprosit o nahrání + počítadlo změn + export
- **Koordinace nahrávání změn do GISu.** Tlačítka podle role (hamburger neroste — každý vidí
  jen jedno): technik → **🔼 Poprosit o nahrání do GISu (N)**, GIS/Admin → **📤 Export změn (N)**.
- **Počítadlo (N)** = změny požárních H od posledního exportu (`flPendingCount`: `domereni` s
  `ts > florian_last_export`, porovnání proti `FL_EXPORT_FIELDS`, povýšení dle příznaku).
  Export uloží `florian_last_export=now` → počítadlo se vynuluje. Živě přes domereni listener.
- **Poprosit** (`flPoprositNahrani`) → push do `florian_outbox` cílený na role GIS+Admin
  (`flGisTargets`) → přes `florianNotify` dorazí správci GIS. Text: „Kdo prosí… · čeká N změn".
- Viditelnost řeší `flApplyRoleUI` (z `flApplyAdminUI`, `flSetMe`, lide listeneru). `exportBtn`
  už není admin-only (řídí ho role GIS/Admin). **Část B (import z GISu) parkuje — plán B2.**

## Hotovo v1.101 (tato session) — Revize: přepínač Termíny / ČSN v jednom tlačítku
- **Semafor Revize má dva rozměry** přepínané selektorem `#revDimSel` (Termíny/ČSN) přímo
  v tlačítku „🚦 Revize" (jako selektor metrů u Pokrytí — bez nového tlačítka, hamburger neroste).
  - **Termíny** = dosavadní datumový stav (`hydStatus`: Po termínu/Blíží se/Chybí/OK) + „⏰ Upozornit".
  - **ČSN** = stav hodnot (`csnStatus`: Nevyhovuje/Neměřeno/Vyhovuje) z `tlakDynStav`+`prutokStav`.
- Generalizace přes `revDim` + `dimStatus/dimColor/dimOrder/dimLabel` — napojeno v `iconForItem`
  (barva markeru), cluster (nejhorší stav), `applyFilter` (filtr stavu), `renderLegend` (počty/
  barvy/popisky + „Upozornit" jen u Termínů), `flRevList`, `flVisibleFireCount`. Konstanty
  `CSN_COLOR/LABEL/ORDER`. Přepnutí selektoru resetuje `revStatusFilter` a překreslí.

## Hotovo v1.100 (tato session) — role „GIS" + online jako počet s rozklikem
- **Nová role „GIS"** (`ROLE_LIST`, odznak `.r-gis` tyrkys). GIS **vidí všechna pracoviště**
  (přidán do `flIsVedeni` — jen náhled, ne admin práva). Určeno pro správce GIS, který bude
  nahrávat změny do GISu (Daniel Polák; přidán do `florian_lide` + `florian_login_email`
  přes seed workflow v `mojebudky`).
- **Online presence = počet + jména na rozklik:** horní lišta ukazuje „🟢 Online: N ▾",
  klik na `#flOnlWrap` rozbalí jména (`.onl-names`, třída `.expanded`). `flRenderOnline`
  plní počet `#flOnlCount` + jména; drží `_flOnlineList`. (Presence píše jen self-identifikované
  uživatele — kdo si nevybral „kdo jsem", se nepočítá.)
- Pozn.: rozpracováno dál (zaparkováno) — GIS „část A" (poprosit o nahrání + počítadlo +
  export), a přepínač Revize Termíny/ČSN do jednoho tlačítka (bez nafouknutí hamburgeru).

## Hotovo v1.99 (tato session) — auto-vyhodnocení průtoku dle ČSN (≥ 4 l/s)
- **Průtok se vyhodnocuje automaticky dle hodnoty** (jako tlak). Práh `PRUTOK_MIN = 4` l/s
  (ČSN 73 0873, rodinné domy / objekty do 120 m², v=0,8 m/s). `prutokStav(val)` →
  `'ok'`/`'bad'`/`''`. (ČSN je tabulka dle kategorie: RD 4 · 120–1000 m² 6 · 1000–2500 m² 9,5 ·
  >2500 m² 14 l/s při v=0,8; zvolen práh 4.)
- **Edit formulář:** ruční select „Splňuje průtok dle ČSN" → živý readout `#edCsnPauto`
  (oninput z `edProtok`), pole zčervená (`.ed-bad`). Při uložení `splnujeProtok` auto.
- **Karta:** dlaždice průtoku (`prutokTile`) zčervená + „min 4 l/s ✗" při nesplnění; pod
  hodnotou zůstává m³/h. ČSN chip v `openCard` bere i průtok z hodnoty (`_flowFail`).

## Hotovo v1.98 (tato session) — Mistr do cílení úkolů · poznámky v tisku · poznámky jen z domereni
- **Poznámky JEN z `domereni`** (uživatelské): `poznText`/`hasPozn` už neberou zdrojové
  `h.poznamka` — to je balast (64× jen číslo „35"/„58"… + pár nesmyslů „HYP"), NEjsou to
  poznámky. Radišovské poznámky jsou ve Firebase `domereni` → zobrazí se správně. **Opravuje
  chybu z v1.95**, kde se 72 zdrojových „poznámek" ukazovalo jako odznaky/štítky.
- **Poznámky v tisku mapy:** markery v `printGroup` dostanou trvalý štítek `.pozn-tip`
  (permanent tooltip) pro hydranty s poznámkou → v tisku vidět stejně jako na displeji.
- **Mistr do cílení úkolů (klient `ukolTargets`):** explicitně zařazen k „Vedoucí pracoviště"
  (úkoly za své pracoviště). Serverová část (denní přehled revizí) přidána v `mojebudky`
  (`florianRevizeCheck`, role Mistr = jako Vedoucí pracoviště) — nasazeno přes GitHub Actions.

## Hotovo v1.97 (tato session) — selektor poloměru zúžen na ČSN hodnoty 100/150/200 m
- Nabídka `#covRadius` změněna z 150/200/250/300 na **100/150/200** (default 200) — jen
  hodnoty odpovídající ČSN „vzdálenost od objektu". (Mezi hydranty = 2×: 200/300/400 m.)

## Hotovo v1.96 (tato session) — volitelný poloměr pokrytí (nyní 100/150/200 m)
- **`COVERAGE_RADIUS` je nově `let`** (dřív const) + inline `<select id="covRadius">`
  (150/200/250/300) v tlačítku „Pokrytí … m". `setCoverageRadius(r)`: `it.c.setRadius(r)` na
  hlavní kruhy + `renderMarked`/`renderCand`/`rebuildMarkersBadges` (ostatní kruhy se
  překreslují). Selektor má `stopPropagation` (klik nezapne/nevypne vrstvu). nearestHChip
  práh sladěn na `COVERAGE_RADIUS`. **Pozn.: kruh je POLOMĚR** (r), ne průměr.
  ČSN 73 0873: vzdálenost hydrantu od objektu = poloměr (100/150/200 m dle kategorie),
  mezi hydranty = dvojnásobek (200/300/400 m); běžně 150 m od objektu / 300 m mezi H, Q≥6 l/s.

## Hotovo v1.95 (tato session) — poznámky na mapě (odznak 📝 + hover + přepínač)
- **Hydranty s poznámkou** (`hasPozn(h)` = `candVal(h,'poznamka')` neprázdné — bere i živou
  editaci z `domereni` i `h.poznamka` z dat) mají **odznak 📝** (`.pozn-badge`, pravý horní
  roh, jantar; přidán do `iconForItem` do obou variant vč. revMode).
- **Hover tooltip** s textem poznámky na každém markeru s poznámkou (`applyPoznTooltips`,
  Leaflet `bindTooltip`, třída `.pozn-tip` – krémový štítek, `esc()` proti HTML injection).
- **Přepínač „📝 Poznámky"** v hamburgeru (`poznToggle`, `poznOn`) → přepne tooltipy na
  **trvalé štítky** (permanent) na mapě (viditelné po rozpadnutí clusteru / na mobilu bez hoveru).
  Rebind řeší `applyPoznTooltips()` volané i z `rebuildMarkersBadges` (živá editace poznámky).
- **Fix:** `candVal` je nově odolné vůči nenainicializovanému `domereni` (`applyPoznTooltips`
  se volá při loadu dřív, než se `domereni` naplní na ř. ~1980) — jinak skript spadl při startu.

## Hotovo v1.94 (tato session) — vzdálenost k nejbližšímu H v kartě
- **Chip „📏 nejbližší H · X m" v hlavičce karty** (vedle ČSN chipu, v požární i kandidátní).
  Vzdušná vzdálenost k nejbližšímu **požárnímu** hydrantu (přes existující `haversineM`).
  Nové `nearestFireH(h)` (min přes `HYDRANTY`, vynechá sebe), `fmtDist(m)` (m / „X,X km"),
  `nearestHChip(h)`. Barva: **≤200 m zeleně** (kruhy pokrytí 200 m se překrývají), jinak jantar.
  Pozn.: je to vzdušná čára, ne „po silnici" (ČSN doporučuje rozestup ~300 m po komunikaci).

## Hotovo v1.93 (tato session) — auto-vyhodnocení hydrodynamického tlaku (ČSN ≥0,2 MPa)
- **Hydrodynamický tlak se vyhodnocuje automaticky dle hodnoty**, ne ručním výběrem.
  Práh `TLAK_DYN_MIN = 0.2` MPa (ČSN 73 0873). Helpery `parseNum`, `tlakDynStav(val)`
  → `'ok'` (≥0,2), `'bad'` (naměřeno <0,2), `''` (neměřeno / „0" / prázdné).
- **Edit formulář:** ruční select „Splňuje tlak dle ČSN" nahrazen **živým readoutem**
  `#edCsnTauto` (aktualizuje se `oninput` z `edTlakD`): zeleně „✓ Vyhovuje (≥0,2 MPa)",
  červeně „✗ Nevyhovuje (<0,2 MPa)", pole `edTlakD` dostane `.ed-bad`. Při uložení se
  `splnujeTlak` nastaví automaticky (`'Ano'`/`'Ne'`/`''`). Průtok (`splnujeProtok`) zůstává ruční.
- **Karta:** dlaždice hydrodynamického tlaku zčervená (`.metric.bad`) + „min 0,2 MPa ✗"
  (`.mwarn`) při nesplnění (`tlakDynTile(h)`, obě karty). ČSN chip v `openCard` se řídí
  hodnotou (`_tlakFail`: naměřeno <0,2 = nevyhovuje; neměřeno = respektuj ruční `splnujeTlak`).
- **Enter u obce** nově po výběru **zavře roletku** (`panel.classList.remove('open')`).

## Hotovo v1.92 (tato session) — Enter u obce · výraznější legenda · Průtok m³/h v kartě
- **Enter potvrdí obec:** ve vyhledávání filtru obcí (`townSearch`) — když po vyfiltrování
  zbyde přesně jedna obec, Enter ji zaškrtne, aplikuje filtr a vyčistí hledání (můžeš hledat
  další). Handler `search.onkeydown` počítá viditelné `.tp-item` **jen v panelu obcí** (`panel.
  querySelectorAll`), ne globálně.
- **Legenda nadzemní/podzemní — výraznější rozlišení:** zapnutý stav modře podbarvený
  (`#dbeafe` + modrý rámeček `#1565c0`, tučné), vypnutý šedý/utlumený (`opacity:.55`,
  přeškrtnuto, grayscale symbolu). Rozdíl vidět okamžitě.
- **Karta H — průtok i v m³/h:** dlaždice průtoku ukazuje pod l/s ještě `X m³/h`
  (převod l/s × 3,6, český formát). Helper `prutokM3h()` + `m3hLine(h)`, CSS `.metric .m3h`
  (modrý podřádek s tečkovaným oddělovačem). Přidáno do požární i kandidátní karty.

## Hotovo v1.91 (tato session) — role „Mistr" + editovatelné jméno v týmu
- **Nová role „Mistr"** v `ROLE_LIST` (mezi „Vedoucí pracoviště" a „Technik"), odznak
  `.r-mistr` (růžový #fce4ec/#ad1457) v `roleCls`. Pro cílení se chová jako Technik
  (úkoly jen pro své pracoviště; **denní přehled revizí `florianRevizeCheck` na serveru
  Mistr NEDOSTÁVÁ** — kdyby měl, přidat 'Mistr' do větve „Vedoucí pracoviště" v
  `mojebudky/functions/index.js`).
- **Jméno člena týmu je nově editovatelné** přímo v panelu 👥 Tým (dřív statický text).
  `.ld-name` → flex, uvnitř `<input class="ld-name-in">`, uloží se na `change`/Enter přes
  `lideSet(pid,'jmeno',v)` (prázdné jméno se neuloží, vrátí se původní). Live listener
  `florian_lide.on('value')` panel překreslí. **Změna existujících dat (Bubák→Aleš Bubák,
  role Mistr Bubákovi i Halvovi) se dělá v appce** — Firebase data nejdou z repa.
- Seed v kódu (fallback při prázdném `florian_lide`) sladěn na `[['Aleš Bubák','Mistr'],
  ['Halva','Mistr']]` (platí jen pro čistou instalaci).

## Hotovo v1.90 (tato session) — legenda nadzemní/podzemní jsou klikací filtry typu
- **Symboly „nadzemní"/„podzemní" v legendě (vlevo dole) jsou teď přepínatelné pilulky**
  (třída `.symfilt`, stejný styl jako `.revfilt`). Klik na typ ho **skryje z mapy**, tlačítko
  zbledne (`.off` = `opacity:.42` + přeškrtnutí + `grayscale` symbolu) → poznat, že je filtr
  vyplý. Druhý klik zase zapne. Nové `typeOff={nad,pod}`; filtr přidán do `matches()`
  (`okType`, prázdný typ = podzemní jako u markeru) → propíše se i do horního počítadla,
  clusterů a fitBounds přes `applyFilter`. Reset „Všechny požární H" (`allBtn`) vrací
  `typeOff` na výchozí a překresluje legendu. Handlery se navěšují v `renderLegend`
  (`e.stopPropagation()`, pak `renderLegend()`+`applyFilter()`).

## Hotovo v1.89 (tato session) — počet „ostatních" v horním počítadle
- **Horní pill badge počítá i „ostatní hydranty"**, když je vrstva zapnutá:
  `640 hydrantů · +N ostatních`. Nové `flVisibleFireCount()` (požární dle filtrů+stavu),
  `candShownCount()` (kandidáti mimo `FIRE_IDS`, respektuje `visibleObecSet`) a
  `flRenderCount()` (skládá text). Volá se z `applyFilter`, konce `renderCand` a
  `hideCandLayers` → počet se osvěží při filtrech i zapnutí/vypnutí vrstvy.

## Hotovo v1.88 (tato session) — přejmenování „Florián II" → „Florián 2.0"
- **Brandový název všude přejmenován** na „Florián 2.0" (title, hlavička, kredit, sdílení,
  manifest `name`+`short_name`). Skloňované tvary ve větách („do Floriána", „Přihlášení do
  Floriána") ponechány — to je gramatika, ne brand. `<title>` = „Florián 2.0 – hydranty".

## Hotovo v1.87 (tato session) — nový favicon / ikony (hydrant + vlnka)
- **Vyměněny ikony** za nový design (bílý hydrant na modrém, červeno-bílá vlnka). Sada
  `icon-16/32/180/192/512.png` vygenerována ze zdroje 180×192 (192/512 lehce doostřené
  upscalem — pro ostřejší velké ikony příště dodat zdroj 512×512 / SVG). `?v=` zvednuto
  na **2** (index.html + manifest) → zlomí lepivý browser-cache faviconu v záložce.
  Ikona nainstalované PWA na ploše se u stávajících uživatelů projeví až přeinstalem.

## Hotovo v1.86 (tato session) — „k doměření" se shlukují (zelené kolečko) + cache-busting faviconu
- **„k doměření" body se teď shlukují do zeleného kolečka** (jako požární do modrého).
  `markedLayer` byl prostý `L.layerGroup` → nově `L.markerClusterGroup` s ikonou
  `.cluster.markcl` (zelená #16a34a) + odznak úkolu 🛠️ na clusteru (přes `_h` na markerech).
  Kruhy pokrytí přesunuty do samostatné `markedCovLayer` (cluster nesmí shlukovat kroužky).
  `rebuildMarkersBadges` volá `renderMarked()` i když je vrstva kandidátů vyplá (živý odznak).
- **Favicon cache-busting (příprava na výměnu ikon před rozesláním):**
  - `<link rel=icon>` má nově `icon-16/32.png?v=1`, apple-touch `icon-180.png?v=1`;
    manifest ikony `icon-192/512.png?v=1`. Do `sw.js` ASSETS přidány icon-16/32/180.
  - **Postup při výměně faviconu:** (1) nahradit PNG soubory, (2) **zvýšit `?v=` číslo**
    u všech odkazů (index.html + manifest.json), (3) bump `APP_VERSION` + `CACHE`.
    Query `?v=` zlomí lepivý browser-cache faviconu v záložce. **POZOR:** ikona už
    NAINSTALOVANÉ PWA na ploše se tím nepřekreslí — to jde jen přeinstalem (omezení PWA).

## Hotovo v1.85 (tato session) — pokrytí doměřovaných je defaultně vyplé (jen na klik)
- **Oprava:** `domCovOn` (🟢 Pokrytí doměřovaných) měl default `true`, takže se zelené
  kruhy pokrytí „k doměření" ukazovaly hned po každém načtení/aktualizaci. Default je teď
  `false` — pokrytí se zapne až kliknutím na přepínač, stejně jako „Pokrytí" u požárních.

## Hotovo v1.84 (tato session) — odznak úkolu 🛠️ i na sloučeném clusteru
- **Cluster (sloučené kolečko počtu) teď ukazuje červený odznak 🛠️**, když má aspoň
  jeden hydrant uvnitř otevřený úkol. V `iconCreateFunction` obou clusterů (požární
  `cluster` i kandidátní `candCluster`) se přes `c.getAllChildMarkers().some(m =>
  hasOpenUkol(m._h.id))` zjistí úkol a přidá `<span class="uk-badge">` (cluster div má
  nově `position:relative`, aby odznak seděl v rohu jako u jednotlivého bodu).
- Kandidátní markery v `renderCand` nově nesou `m._h=h` (dřív neměly), aby šlo v jejich
  clusteru úkol zjistit. Překreslení řeší `cluster.refreshClusters()` v `rebuildMarkersBadges`
  (volá se z `refreshUkolBadge` při změně úkolů).

## Hotovo v1.83 (tato session) — „k doměření" se filtruje jako požární H (obec i pracoviště)
- **Oprava:** vrstva označených „k doměření" (`renderMarked`) filtrovala jen podle
  pracoviště (`markInSel` → `markStred`, a i to měkce „neznámé se neschovává"), **filtr
  obce úplně ignorovala** → body svítily dál i po výběru obce. Naopak `renderCand`
  (zapnutá vrstva kandidátů) už filtroval správně přes množinu obcí viditelných požárních.
- **Sjednoceno na jeden zdroj pravdy `visibleObecSet()`** = obec-kódy požárních H, které
  projdou `matches()` (pracoviště+obec+vlastník); `null` = žádný filtr → vše. `markInSel(id,
  obecSet)` teď vrací, zda je `markObec(id)` v té množině (nová `markObec` = uložená obec →
  dohledání v KAND). Tedy „k doměření" bod se ukáže **jen když je v jeho obci vidět aspoň
  jeden požární H** — stejně jako `renderCand`.
- Použito i v `updDomCount` a `buildDomereniList` (počet i seznam „📋 K doměření"), takže
  seznam/počítadlo respektují i filtr obce. Pozor: `markInSel` se už NESMÍ předat přímo do
  `.filter(markInSel)` (index by přišel jako `obecSet`) — všude se volá `markInSel(id,_os)`.
- `markStred` ponechána (nevyužitá, ale neškodí; případně pro budoucí striktnější logiku).

## Hotovo v1.82 (tato session) — filtr stavu revize schová i „k doměření"
- **Oprava k v1.81:** filtr stavu semaforu (`revStatusFilter`) se aplikoval jen na požární
  vrstvu, ale zelené body „k doměření"/kandidáti (`renderMarked`/`renderCand`) svítily dál.
  Nově obě funkce při aktivním `revStatusFilter` vrstvu vyprázdní a nekreslí; `applyFilter`
  volá `renderMarked()` (s pojistkou na pořadí definice), takže se při přepnutí filtru
  překreslí. Po zrušení filtru se „k doměření" i kandidáti vrátí.

## Hotovo v1.81 (tato session) — klikací semafor + filtr stavu + „moje pracoviště"
- **Počty v semaforu jsou aktivní tlačítka.** V režimu 🚦 Revize se z počtů (Po termínu /
  Blíží se / Chybí / OK) staly pilulky `.revfilt`. Klik → `revStatusFilter` = daný stav →
  mapa ukáže **jen hydranty toho stavu** (v `applyFilter`: `matches(h) && hydStatus===filtr`),
  fitBounds na ně. Druhý klik / „Zavřít" filtr zruší. Počty se počítají z `matches()` (bez
  stavového filtru), takže jdou přepínat. Vypnutí semaforu filtr i seznam zruší.
- **Seznam H k danému stavu** (`flRevList` → panel `revListPanel`): nejhorší (nejvíc po termínu)
  první, každý řádek `📍 obec · Po termínu o X dní`, klik = skok na mapu + karta. Panel má „Zavřít".
- **„Moje pracoviště" podle přihlášení (měkké předvyplnění).** `flMyPracSet()` z vybraného
  jména v Týmu (`flMe`→`lide`): vedení (Admin/TŘ/PŘ) = vše; **vedoucí střediska = celé středisko
  vč. pracovišť pod ním** (přes `strediskoOf`: Vykydal MT → MT+Svitavy, Rada Polička →
  Polička+Litomyšl); ostatní = jen své pracoviště. `flApplyMyPracDefault()` (volá se po načtení
  `florian_lide` a při výběru sebe) **jednou za session** předvyplní `selectedStrediska`, pokud
  uživatel sám nefiltruje. Filtr jde kdykoli zrušit (Pracoviště→Vše nebo „Všechny požární H"),
  pak se znovu nenastaví (`flPracDefaulted`).
- Pozn.: „jen k doměření" — díky předvyplnění je seznam „📋 K doměření" i vrstva označených
  automaticky omezené na moje pracoviště (`markInSel`). Samostatný mapový přepínač „jen k
  doměření" (skrýt vše ostatní) zatím NENÍ — kandidát na příště.

## Hotovo v1.80 (tato session) — karta kandidáta v novém designu (jako požární)
- **`openCandCard` přestavěná do stejného „nového" layoutu jako `openCard`** (kompaktní
  grid `.cardgrid`/`.cg-main`/`.cg-side`): dlaždice metrik (průtok/tlaky), mřížka faktů
  `.facts`, foto + mini-mapa vedle sebe (`.media2`), úkoly ve vedlejším sloupci, akce dole.
  Zachovány kandidátní specifika: chipy (dosah/díra, k doměření, povýšeno), doměření jako
  metriky, akce Vybrat/Doměřit/Povýšit/Vrátit. Revizní pruh `.revbig` jen když má datum revize.
- **Kandidát má nově i foto** (Vyfotit/Galerie/smazat), stejně jako požární hydrant
  (`loadPhoto`/`deletePhoto`/`fbUploadFoto` jsou keyed přes `h.id`, funguje i pro kandidáty).
- **Foto funkce překreslují přes `reopenCard(h)` místo natvrdo `openCard(h)`** (`loadPhoto`,
  `deletePhoto`, cloud upload callback) — u kandidáta se tak po fotce nepřehodí na
  požární kartu; `reopenCard` vybere kartu dle `funkce`. `openCandCard` teď nastavuje `current`.
- Mini-mapa kandidáta = `buildCandMini` (oranžový přerušovaný kruh „díry" + ikona kandidáta),
  ne `buildMini` (ten kreslí modrý kruh pokrytí, což je pro kandidáta zavádějící).

## Hotovo v1.79 (tato session) — mapa omezená na oblast hydrantů (nejde odjet na Evropu)
- **Mapa se už nedá oddálit/odjet na celou Evropu.** Nová `flConstrainMap()` spočítá
  `FL_DATA_BOUNDS` = bounding box všech `HYDRANTY` rozšířený o 20 % a nastaví
  `map.setMaxBounds()` + `map.setMinZoom(getBoundsZoom(bounds))` (dál oddálit nejde).
  `L.map` má `maxBoundsViscosity:1.0` (tvrdý doraz při posunu). Přepočítá se na
  `resize` a `orientationchange` (getBoundsZoom závisí na rozměru mapy). Počáteční
  `fitBounds` je zjemnělejší (víc přiblížený) než minZoom, takže se nepere s omezením.

## Hotovo v1.78 (tato session) — klik na úkol u kandidáta konečně otevře kartu
- **Oprava: klik na úkol v seznamu „Otevřené úkoly" u „ostatního hydrantu" (kandidáta)
  nic nezobrazil.** Handler v `buildUkolyMenu` volal `_hById(hid)` a kartu otevřel jen
  `if(h)`. `_hById` hledá v `HYDRANTY` a pak v `KAND`, ale kandidáti (`kandidati.json`) se
  načítají líně (až po zapnutí vrstvy „Ostatní hydranty") → u úkolu na kandidátovi bylo
  `h==null` a panel se jen zavřel (typicky „Zkouška Tom…", „Zkouška 24.7. Jevíčko").
- **Nová `openUkolTarget(hid)`**: když bod není v `HYDRANTY` ani v načtených `KAND`,
  donačte kandidáty přes `ensureKand()` a zkusí `_hById` znovu; teprve pak `reopenCard`
  (ta sама pozná požární vs. kandidát). Když bod v datech opravdu není, srozumitelný alert.

## Hotovo v1.77 (tato session) — kruh povýšeného + reklasifikované body v mapě
- **Kruh pokrytí u povýšeného bodu už nesvítí natrvalo.** Kreslil se bezpodmínečně;
  nově se řídí přepínačem „Pokrytí" (`coverageOn`, default vyplý), stejně jako u
  ostatních požárních. `covToggle` navíc překresluje `renderMarked`/`renderCand`.
- **Reklasifikované body se nekreslí dvakrát.** Bod, který už je reálně požární v datech
  (v `HYDRANTY`), ale zůstal po něm starý `kandMarked`/`domereni.povyseno` stav (typicky
  2524 = „H7" v Chornicích po přesunu v PR #1), se ve `renderCand`/`renderMarked`
  přeskočí (`FIRE_IDS`) — kreslí ho jen hlavní vrstva. Konec duplicit, zeleného kruhu
  i „H7" odznaku. Nedestruktivní: starý stav se nemaže, jen nekreslí.
- Pozn. k exportu změn: bod už v `HYDRANTY` (reklasifikovaný v datech) není „čekající
  změna", takže v „Export změn (CSV pro GIS)" není záměrně. Povýšení kandidáta, který
  je JEŠTĚ v `kandidati.json`, se v exportu objeví (řádek „Klasifikace → požární").

## Hotovo v1.76 (tato session) — zvoneček pro všechny + oprava vykreslení povýšených
- **🔔 Oznámení – nové tlačítko v toolbaru dostupné VŠEM** (ne jen adminovi). Doteď byl
  jediný přepínač notifikací schovaný v panelu „👥 Tým", který `flApplyAdminUI()` skrývá
  ne-adminům — takže PŘ/technici neměli kde push zapnout. Nový panel `pushPanel`
  (`buildPushPanel`) nabízí „vyber sebe" + „Povolit notifikace" + „Zkušební push".
  `flPushStav()` teď píše do všech `.fl-push-stav` (funguje v obou panelech).
- **Oprava: povýšený kandidát se kreslil jako zelené „k doměření" s H-číslem.**
  `renderMarked()` (vždy viditelná vrstva) nekontrolovala `povyseno` → povýšený bod měl
  zelený symbol, zelený kruh a odznak „H7". Nově se povýšený kandidát v `renderMarked`
  kreslí jako **požární hydrant** (modrý symbol + modrý kruh, bez H-čísla), stejně jako
  v `renderCand`. `promoteCand`/`unpromoteCand` navíc překreslují i `renderMarked`.

## Hotovo v1.75 (tato session) — povýšení kandidáta jde do reportu změn
- **Povýšení kandidáta na požární se teď promítne do „📤 Export změn (CSV pro GIS)".**
  `promoteCand()` nově zapisuje `funkce='požární hydrant'`, původní klasifikaci
  (`funkcePuvodni`) a `by`/`ts`, aby povýšení mělo v reportu autora i datum.
- `flCollectExportRows()` už nebere jen požární z `HYDRANTY`, ale i **povýšené kandidáty**
  z `KAND` (`domereni[id].povyseno`). Do reportu přidá řádek
  `Klasifikace: <původní> → požární hydrant` (+ případné doměřené hodnoty prutok/tlak/…).
- `flExportZmenyCSV()` si přes `ensureKand()` dotáhne `kandidati.json`, aby povýšení
  byla v exportu i bez zapnuté vrstvy „Ostatní hydranty".
- Pozn.: appka je statická (GitHub Pages), do zdrojových `kandidati.json`/`hydranty.json`
  zapisovat neumí — „trvalá změna" = záznam v Firebase + export do GIS, odkud se
  reklasifikace přenese do zdrojových dat (jako u bodu 2524).

## Hotovo v1.74 (tato session) — reklasifikace bodu 2524
- **Přeřazen kandidát `id 2524` na požární hydrant.** Bod na `lat 49.670512 / lon 16.742473`
  (středisko Jevíčko, katastr 652725 Chornice) byl ve zdroji `kandidati.json` jako
  `funkce: "bez rozlišení"`, takže se v appce trvale tvářil jako „k doměření".
  In-app „povýšení" (`domereni[id].povyseno`) je jen runtime stav (localStorage/Firebase),
  do zdrojových dat ani do reportu změn nezasahuje — proto přeřazení muselo proběhnout
  přímo v datech: záznam odebrán z `kandidati.json` a přidán do `HYDRANTY` v `index.html`
  i do `hydranty.json` s `funkce: "požární hydrant"` (773 → 774 požárních).

## Hotovo v1.67 (tato session)
- Práh semaforu: když ho **admin** změní, uloží se i do Firebase `florian_config/rev_warn`
  (global práh pro denní notifikace). Server (florianRevizeCheck) ho odtud čte.

## Hotovo v1.66 (tato session) — KROK 1 notifikací revizí
- **Nahrání revizí do Firebase (admin):** tlačítko „☁️ Nahrát revize do cloudu"
  (`revUploadBtn`, gate `flApplyAdminUI`). `flUploadRevize()` zapíše uzel
  `florian_revize` = { id: {d:raw datum revize, s:středisko, o:obec, u:adresa, typ} }
  pro všechny hydranty. Server pak efektivní datum = `florian_domereni[id].datumRevize`
  || `florian_revize[id].d`. Podklad pro denní `florianRevizeCheck` (krok 2).
- Backend `pkobelka/mojebudky` přidán do session: `functions/index.js` má už
  `florianNotify` (push přes frontu `florian_outbox`) + scheduled `aquaUkolyCheck`
  (`every 15 minutes`) → šablona pro denní kontrolu revizí.

## Hotovo v1.65 (tato session)
- Práh semaforu: možnosti výběru **30/40/50 dní** (dřív 30/60/90/180), pojistka na
  povolené hodnoty při načtení. Sladěno s budoucími notifikacemi před koncem revize.

## Hotovo v1.64 (tato session)
- **Konkrétní dny místo „blíží se konec":** pruh revize ukazuje `revDaysText(h)` –
  „Zbývá X dní" / „Po termínu o X dní" / „Končí dnes" / „Chybí datum revize"
  (platnost revize = 365 dní). Status na vlastním řádku (nezalamuje se).
- **Nastavitelný práh v semaforu:** `REV_WARN_DAYS` je nyní `let`, uložený v
  localStorage `florian_rev_warn`. V legendě semaforu výběr 30/60/90/180 dní
  („⏰ Upozornit … dní před koncem") + dynamický popisek „Blíží se (do X dní)".

## Hotovo v1.63 (tato session)
- **Zvýrazněné datum revize:** výrazný barevný pruh `.revbig` nahoře v kartě, obarvený
  dle stavu revize (`revStatusOnly`): zelená OK, oranžová blíží se, červená po termínu,
  fialová chybí. Datum velké a tučné. Revize odebrána z chipů (aby nebyla dvakrát).

## Hotovo v1.62 (tato session)
- **Kompaktní karta hydrantu „vše v jednom okně" (bez rolování):** přestavěné
  `openCard()` do gridu `.cardgrid` (na PC dva sloupce vedle sebe, na mobilu pod
  sebou kompaktně). Podrobnosti jako sražená dvousloupcová mřížka `.facts`
  (label nad hodnotou). **Mini-mapa odstraněna** (GPS je textově; poloha je na
  hlavní mapě). **Malá fotka** (`.pimg` 96px) → klik = zvětšení přes celou obrazovku
  (`#photoZoom`, `flZoomPhoto`). Úkoly + „Přidat úkol" ve vedlejším sloupci.
  Karta `z-index` 960→1100, podložka 950→1050 (nad Leaflet ovládáním). Ověřeno
  renderem: mobil 390×844 i PC se vejdou bez rolování (malé telefony ~SE odrolují cca 94px).

## Hotovo v1.61 (tato session)
- **Hamburger 38→34 px** (ikona 16, radius 9), panel `.ctrl` posunut na `top +102`.
- **Přibližovací +/– se posadí pod hlavičku dynamicky:** `flPlaceZoom()` změří
  `.topbar` výšku a nastaví `.leaflet-top.leaflet-left` `margin-top = výška+12`.
  Volá se při načtení (rAF + 200/600/1400 ms), `resize`, `orientationchange` a při
  změně „Online" (`flRenderOnline`). Řeší přetrvávající překryv „+" přes den, i když
  se spodní lišta zalomí na víc řádků. CSS záloha zvýšena na `safe + 118px`.

## Hotovo v1.60 (tato session)
- **Oprava filtru obcí:** nová `filterTown(h)` = obec z adresy (`townKey`), jinak
  oficiální název dle kódu obce (`OBEC_NAME[h.obec]`). Použita v `matches()`,
  `buildTownFilter()`, `visibleFireTowns()`. Po sestavení `OBEC_NAME` se jednou
  překreslí filtr+mapa. Řeší **49 hydrantů bez adresy**, které dřív nešly ve filtru
  obce vybrat a jakýkoliv filtr obce je schoval (např. hydrant „mizel" při zapnuté
  obci). Ověřeno: +49 spárováno, 0 zůstalo bez obce, žádná obec ze seznamu nezmizela.

## Hotovo v1.59 (tato session)
- **Zoom „+/–" nepřekrývá hlavičku:** `.leaflet-top.leaflet-left` margin-top pevných
  88px → `calc(env(safe-area-inset-top) + 100px)` — počítá s výřezem (notch) a dvouřádkovou
  hlavičkou, takže „+" na mobilu neleze přes den/hodiny ve spodní liště.

## Hotovo v1.58 (tato session)
- **Menší hamburger** na mobilu: `.ctrl-burger` 46×46 → **38×38 px**, ikona 22→18,
  radius 12→10; panel `.ctrl` posunut `top` +116 → +106, `max-height` -180 → -170.

## Hotovo v1.57 (tato session)
- **Živé překreslení semaforu po úpravě:** po uložení editace (`edSave`) i po příchodu
  dat z Firebase (`florian_domereni` `.on`) se volá `rebuildMarkersBadges()`. Dřív se
  značka/semafor přebarvil až po reloadu appky (uživatel hlásil „hydrant nesvítil, zmizel,
  až po 3. načtení zelený").

## Hotovo v1.56 (tato session)
- **Semafor bere editované hodnoty:** `revDate()` i `hydStatus()` čtou revizi a tlaky
  přes `candVal()` (dřív četly raw `h.datumRevize`/`h.tlakStat` a editaci ignorovaly).
  → oprava „Smolná 17: zadaná revize 6/2026 se v semaforu neprojeví".
- **Export změn pro GIS (admin-only):** tlačítko „📤 Export změn (CSV pro GIS)" v panelu.
  Projde `domereni`, vybere jen **požární hydranty z GISu** (id ∈ `HYDRANTY`, kandidáti se
  vynechají) a jen ty, kde se hodnota **liší od originálu**. CSV (UTF-8 + BOM, oddělovač `;`):
  všechny identifikátory (ID, IČME, kód obce/katastru, adresa, GPS) + nové hodnoty
  editovaných polí + sloupec „Změny (staré → nové)" + kdo/kdy. `flExportZmenyCSV()`,
  `flCollectExportRows()`, `FL_EXPORT_FIELDS`. Gate přes `flApplyAdminUI` (`exportBtn`).
  Workflow: opravit ve Floriánovi → Export změn → naimportovat zpět do GISu.

## Hotovo v1.42–1.53 (poslední session)
- Značky: podzemní = modrý **ovál**; nadzemní = modrá **bublina s bílým H** (dřív červená kapka); štítek „Nadzemní" modrý.
- Odznak úkolu u hydrantu = **červené kolečko s bílým rámečkem + 🛠️** (sjednoceno s menu).
- Legenda: symbol se vejde do rámečku (`object-fit`), nepřekrývá text.
- Role rozšířeny: **Vedoucí střediska**, **Vedoucí pracoviště** (+ Admin/TŘ/PŘ/Technik). Barvy odznaků přes bezpečné třídy (`roleCls`).
- **Push hierarchie:** vedoucí střediska dostane push za celé středisko vč. podřízených pracovišť (`strediskoOf`, `ukolTargets`). Vedoucí pracoviště + technik jen své pracoviště.
- Push v popředí přes **service worker** (`flShowFgNotif` → `reg.showNotification`) — funguje i na mobilu.
- **K doměření filtr** dle vlastního `provozniStredisko` kandidáta (`markStred`/`markInSel`); body v neznámé obci se neschovávají.
- **Sync fix:** kandidáti+doměření přes `.on` (počká na přihlášení); jednorázově nahraje lokální body do cloudu (co v cloudu chybí). Vyřešilo „nula na mobilu / 8 na PC".
- Úkol bez pracoviště se v seznamu neschovává při zapnutém filtru.

## Otevřené / rozdělané (pro nový chat)
- **Notifikace před koncem revize — PŘIPRAVENO, NASADIT AŽ PŘÍŠTÍ ROK.**
  (Revize VHOS proběhnou na podzim, do té doby by funkce byla „tichá".)
  - **Hotovo a nasazené:** Firebase pravidla `florian_revize` + `florian_config`
    (zápis admin); appka (v1.66) má admin tlačítko „☁️ Nahrát revize do cloudu"
    (`flUploadRevize` → uzel `florian_revize` = {id:{d,s,o,u,typ}}); appka (v1.67)
    ukládá admin práh do `florian_config/rev_warn`. Práh **globální**, 30/40/50 dní.
  - **Napsáno, ZATÍM NENASAZENO:** denní funkce **`florianRevizeCheck`** je na větvi
    **`florian-revize-notifikace`** v `pkobelka/mojebudky` (`functions/index.js`).
    Denně 07:00, okno [0,práh], efektivní datum = `florian_domereni[id].datumRevize`
    || `florian_revize[id].d`, cílení jako úkoly (pracoviště/středisko+vedení), push
    přes `florian_outbox`→`florianNotify`, „jen jednou" přes `florian_config/rev_notified`.
  - **AKTIVACE (příští rok):** (1) admin klikne „Nahrát revize do cloudu" (až budou
    revize aktuální), (2) mergnout větev `florian-revize-notifikace` → `main` v
    `mojebudky` (Action `firebase-deploy.yml` nasadí funkci). (3) volitelně osobní
    práh / vlastní připomínka u hydrantu.
- **Export pro GIS (v1.56):** hotovo, uživatel testuje import v práci. Doladit sloupce
  dle GISu podle výsledku.
- **Úkol „Zkouška"** (bez pracoviště, neviditelný) — uživatel měl smazat konzolí na PC. Ověřit.
- ~~Storage pravidla pro `florian/…` zpřísnit na `auth != null`~~ → **hotovo v1.206**, `mojebudky/storage.rules` (deploy Action, už ne ručně v konzoli).
- Doplnit tým (Halva, Krombholz, Milan Horník=Vedoucí pracoviště) — přidává si uživatel sám v appce.

## Vyřešeno (dřívější otevřené body)
- ~~Smolná 17 semafor + editovaná revize~~ → **hotovo v1.56** (`revDate`/`hydStatus` přes
  `candVal`, edity jsou v `florian_domereni`, ne `florian_edits`).

## Co appka umí
- Hydranty na mapě (🔴 nadzemní / 🔵 podzemní), clustering, pokrytí 200 m (ČSN 73 0873).
- Karta hydrantu se všemi údaji, mini-mapa, foto (vyfotit/galerie), tisk A4 + tisk mapy.
- **Editace údajů** (průtok, tlaky, revize, poznámka, ČSN).
- **Semafor revizí** (po termínu / blíží se / chybí údaj / OK) — viditelný pro všechny.
- Filtry: **skupina (vlastník)**, **obce**, **pracoviště** — provázané.
- **Kandidáti / „Ostatní hydranty"** (`kandidati.json`): hledání děr v pokrytí, označení
  „k doměření", doměření hodnot, povýšení na požární. Označené body jsou v mapě **vždy
  vidět** (vrstva `markedLayer`), i když je vrstva kandidátů vypnutá.
- **Úkoly u hydrantů** (pro pracoviště) s termínem, foto (Vyfotit/Z galerie), hlasovkou
  a komentáři/diskuzí. Lišta „Uložit" je v kartě sticky (vždy vidět i s klávesnicí).
- **Tým / lidé** (tlačítko 👥 Tým): editovatelný seznam lidí s **rolí** (Admin/TŘ/PŘ/Technik)
  a **pracovištěm**. Uloženo ve Firebase `florian_lide`. Základ pro cílení úkolů a push.
  Seed při prázdném uzlu: Bubák, Halva (role Technik). Provozovatel = p.kobelka (Admin+TŘ).

## Data a ukládání
- `HYDRANTY` — požární hydranty inline v `index.html` (generováno z CSV VHOS,
  souřadnice S-JTSK/EPSG:5514 → WGS84 přes pyproj).
- `kandidati.json` — ostatní hydranty (lazy-load při zapnutí vrstvy).
- **localStorage:** `florian_photos`, `florian_edits`, `florian_domereni`, `florian_kandidati`.
- **Firebase (projekt `moje-budky`, RTDB + Storage) = sdílení mezi kolegy:**
  - RTDB: `florian_kandidati`, `florian_domereni`, `florian_foto`, `florian_ukoly`, `florian_lide`.
  - Storage: `florian/foto/…`, `florian/ukol/…`, `florian/koment/…`.
  - **Pravidla musí povolovat tyto cesty** (RTDB i Storage), jinak `PERMISSION_DENIED`.
    RTDB pravidla už **nejsou otevřená**: root je `.read/.write:false`, `florian_*` uzly
    čte jen přihlášený (`auth != null`), zapisovat do `florian_lide` / `florian_revize` /
    `florian_config` / `florian_login_email` smí **jen admin claim**. Viz „Bezpečnostní
    audit (v1.206)" níže.

## Push notifikace — ✅ HOTOVO a NASAZENO (klient + server)
Kompletní a živé (auto-deploy přes GitHub Actions `firebase-deploy.yml` v repu
`pkobelka/mojebudky`, běhy 18.–21. 7. 2026 „success"). **Není co dodělávat, jen otestovat.**
- **Klient (index.html):** panel `🔔 Oznámení` (`buildPushPanel`) — výběr sebe + „Povolit
  notifikace" (`flEnablePush`: povolení → FCM token přes `FL_VAPID` → uloží do
  `florian_push_tokens/<devId>`) + „Zkušební push sobě" (`flTestPush`). Vznik úkolu →
  `flSendUkolPush` → zápis do fronty `florian_outbox` (cílení `ukolTargets` = pracoviště +
  vedení). Foreground `flShowFgNotif`, background `firebase-messaging-sw.js` (scope
  `/florian/fcm/`), auto-obnova tokenu `flPushAutoRenew`.
- **Server (`mojebudky/functions/index.js`):** `florianNotify` (trigger na `florian_outbox/{id}`
  → dohledá tokeny cílů → `admin.messaging().sendEach` → čistí neplatné tokeny → označí
  `status:sent`). `florianRevizeCheck` (plánovač „every day 07:00 Europe/Prague") = denní
  přehled blížících se / prošlých revizí → zase přes `florian_outbox`.
- **DB pravidla (`mojebudky/database.rules.json`):** `florian_outbox` / `florian_push_tokens`
  zápis `auth != null`; `florian_revize` / `florian_config` zápis jen admin. **Pozor:** klient
  musí být přihlášený (Firebase Auth), jinak zápis tokenu/fronty selže → push nedorazí.

## Fáze 2 (plán, zatím neuděláno)
- Přihlášení + role: provozovatel vidí semafor a úkoly; majitel/starosta vidí jen svoje
  hydranty (skutečný stav, ne falešné OK).
- Zamknout Firebase pravidla na přihlášené uživatele.

## Bezpečnostní audit (koncern, 8/2026) — nález a oprava (v1.206)

**Nález:** *„Kolekce `florian_lide` je zapisovatelná běžným uživatelem bez admin claimu.
Útočník úpravou `window._FL_ADMIN` zobrazí administrátorské funkce a edituje osoby v Týmu."*

**Platný.** Příčina byla v `pkobelka/mojebudky` → `database.rules.json`: uzel `florian_lide`
měl `".write": "auth != null"`. `window._FL_ADMIN` je jen **UI přepínač** (skrývá tlačítka),
nikdy to nebyla bezpečnostní hranice — tou jsou výhradně pravidla na serveru. Dopad byl vážný
i proto, že `florian_lide` nese **role** (Admin/TŘ/PŘ/GIS/Technik) a pracoviště, tedy z pohledu
appky autorizační tabulku, a je zdrojem cílení push notifikací.

**Oprava:** `florian_lide` → `".write": "auth.token.admin === true"` (čtení zůstává
`auth != null`, appka seznam potřebuje pro cílení úkolů a výběr „kdo jsem"). Klient (v1.206)
navíc pouští jednorázový seed týmu jen adminovi, ať ostatním nepadá `PERMISSION_DENIED`.
Zápis do týmu tak zvládne admin v appce nebo servisní skript `seed_florian_lide.py`
(Admin SDK jde mimo pravidla).

**Při té příležitosti zkontrolovány všechny uzly** (doporučení auditu):

| Uzel | read | write | poznámka |
|---|---|---|---|
| `florian_lide` | auth | **admin** | opraveno tímto nálezem |
| `florian_revize`, `florian_config`, `florian_login_email` | auth | admin | už bylo správně |
| `florian_kandidati`, `florian_domereni`, `florian_foto`, `florian_ukoly` | auth | auth | záměrně — společná data týmu |
| `florian_push_tokens` | **nikdo** | auth (jen vlastní `$dev`, musí mít `token`) | čtení klient nepotřebuje, funkce jedou přes Admin SDK |
| `florian_outbox` | **nikdo** | auth, jen nový záznam podepsaný `uid === auth.uid` | dřív mohl kdokoli rozeslat push celému týmu jménem systému |
| `florian_gis_requests`, `florian_zarizeni` | auth | auth | záměrně |
| `florian_pairing/$uid` | vlastní uid | vlastní uid + admin | už bylo správně |
| `florian_presence`, `florian_seq` | auth | auth | **v pravidlech chyběly úplně** → root `false` je tiše blokoval (panel „kdo je online" a sdílené číslování úkolů nefungovaly). Doplněno. |

**Storage (vyřešeno tímtéž zásahem):** pravidla už **nejsou** jen v konzoli — přibyl
`mojebudky/storage.rules` + sekce `storage` v `firebase.json` + krok `deploy --only storage`
ve `firebase-deploy.yml`. `florian/**` = jen přihlášený, všechno ostatní zavřeno. Storage
v projektu `moje-budky` používá **jen Florián** (foto/úkoly/komentáře), Budky ani AquaCtrl ne,
takže zavření zbytku nic nerozbije. Pozor: už vydané `getDownloadURL` (s `?token=`) fungují
dál i bez přihlášení — tak to Firebase má, pravidla chrání výpis a zápis přes SDK.

**Zbývá / vědomě neřešeno:**
- **Role v appce (`flMyRole`) si uživatel volí sám** (`localStorage.florian_me`) — je to jen
  pohodlí pro filtry a předvyplnění, ne oprávnění. Skutečné oprávnění = admin claim + pravidla.
  Kdyby role měly něco doopravdy chránit, musí se navázat na `auth.uid`/`auth.token.person`,
  jak to má AquaCtrl (`aquactrl_ukoly`).
- **`florian_login_email` čte kterýkoli přihlášený** (vidí tak seznam e-mailů týmu). Omezit na
  vlastní klíč jde přes `auth.token.email.replace('.', ',')`, ale při neshodě velikosti písmen
  by se uživatel nepřihlásil — na tohle riziko to nestojí, dokud je to interní tým.
- **Starší uzly `moje-budky`** (`hesla`, `spravci`, `push_tokens`, `prihlaseni`, `budky_edit`,
  `admin_requests`, `navstevnost_*`, `zpravy_spravci`) mají `.read: true` / `.write: true`,
  tedy **veřejné čtení i zápis bez přihlášení**. Floriána se to netýká, ale sdílí stejný projekt
  — pro appku Budky je to samostatný nález k řešení (změna by ji rozbila, nedělal jsem ji).

**Nasazení:** pravidla jedou auto-deployem (`firebase-deploy.yml`) po merge do `main`
v `pkobelka/mojebudky`. Než se to mergne, díra trvá.

## Zabezpečení (rozpracováno, v1.41) — přihlášení jako AquaCtrl
- **Přihlašovací brána** v `index.html`: Firebase Auth e-mailovým odkazem (passwordless),
  gate `flAuthGate` + overlay `flLoginOverlay`. Admin = ověřený claim `auth.token.admin`;
  fallback povolení přes allowlist `florian_login_email`. Data se načtou (`flStartData`)
  až po přihlášení. Admin-only sekce „Přístup (e-maily)" v panelu Tým.
- **Firebase pravidla** = repo `pkobelka/mojebudky` → `database.rules.json` (deploy Action).
  - **PR #105 (A)**: přidán `florian_login_email` (read: přihlášení, write: admin) + seed
    (`seed_florian_login_email.py`, workflow). Bezpečné mergnout kdykoli.
  - **PR #106 (B)**: zámek `florian_*` dat na `auth != null`. **Mergnout AŽ NAKONEC.**
- Sdílený Firebase `moje-budky` → email-link provider i doména `pkobelka.github.io` už
  zapnuté z AquaCtrl; secret `FIREBASE_SERVICE_ACCOUNT` je v `mojebudky`. Admin claim je
  globální (kdo je admin v AquaCtrl přes stejný e-mail, je admin i ve Floriánovi).
- ~~**TODO ruční:** zpřísnit Firebase **Storage** pravidla~~ → **hotovo v1.206**: Storage se
  teď řídí z repa (`mojebudky/storage.rules`, deploy Action), ruční klikání odpadlo.
  App Check je připravený (vypnutý, prázdný key).

## Vývoj / build
- Edituje se přímo `index.html` v repu (data už jsou inline).
- Šablona + build skript (inline Leaflet/markercluster + data) jsou v pracovním scratchpadu.
- Po změně: zvýšit `APP_VERSION` + `CACHE`, commit, push do `main`.

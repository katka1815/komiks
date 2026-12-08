# Rozhodnutí a historie změn

Nejnovější nahoře. Ke každé změně: co, proč a co zůstává otevřené.

## 2026-12-08: Kresba se při přibližování hýbe s papírem (`komiks-v15`)

- Katka: při přiblížení prsty se zvětšoval jen papír a čáry se k němu „docvakly“ až po puštění.
- Příčina: během gesta se plátno `base` jen posouvá a zvětšuje přes CSS `transform`, ale chyběl
  `transform-origin: 0 0`. Výchozí střed plátna posunul kresbu jinam než papír, dokud se nepřekreslila.
- Oprava: `transform-origin: 0 0` u `#stage canvas` (style.css). Výpočet posunu v `applyView` počítá se
  zvětšením od levého horního rohu plátna, takže teď kresba sedí na papíře i během gesta.
- Proč ne ostré překreslování při každém pohybu prstů: plná stránka se kreslí desítky až stovky ms
  (s tlakem asi 350 ms), gesto by se trhalo. Proto zůstává rychlé zvětšení hotového obrázku a ostré
  překreslení 120 ms po zastavení nebo po puštění prstů.
- Ověřeno jen výpočtem, ne na iPadu. Během gesta je kresba chvíli lehce rozmazaná, to je záměr.

## 2026-12-07: Tlak Pencilu, přehled stránek, panely, kapátko, zrcadlení, duplikace, průhledné pero (`komiks-v14`)

- Katka vybrala z návrhu funkcí všechno kromě bublin, elipsy a vkládání obrázků.
- **Tlak Pencilu** (vypínač u Pera, výchozí zapnuto): `q` = násobek tloušťky pro každý bod, 0,3 + 1,4 × tlak.
  Psaní tlak nemá (rukopis má zůstat stejnoměrný). Prst a myš tlak nemají.
  - První verze kreslila obrys jako sjednocení koleček a lichoběžníků v jednom `fill()`. Na plné stránce to trvalo
    3 s místo 4 ms. Teď se tah kreslí po úsecích s podobnou tloušťkou jako obyčejné čáry, přibližně 3× pomaleji
    než bez tlaku (měřeno s vynuceným dokreslením na GPU: 120 ms proti 350 ms na 400 dlouhých tazích).
  - Katce jsem předem slíbila asi dvojnásobek, skutečnost je zhruba trojnásobek.
  - Průhledný tah s tlakem jde přes `scratch` (jinak by se úseky ztmavily), a to je asi 10× pomalejší.
    Proto průhledné pero tlak nezapisuje.
- **Průhledné pero:** posuvník Průhlednost u Pera, Psaní, Čáry a Obdélníku. Náhled při kreslení je
  průhledný přes CSS `opacity` plátna `live`, objekt dostane `op` až po zvednutí pera.
- **Přehled stránek:** ťuknutí na „2 / 5“. Náhledy, přechod na stránku a šipky pro posun stránky.
  Posun je jeden krok Zpět. Táhnout náhledy appka neumí, na iPadu jsou šipky spolehlivější.
- **Panely na stránku** (u Obdélníku): šest rozvržení s okrajem 10 mm a mezerou 5 mm. Vznikají obyčejné
  obdélníky, aby šly dál upravovat, bez nového typu objektu.
- **Kapátko:** barva pixelu z plátna `base`, smíchaná s bílým papírem (gumou vymazaná místa jsou průhledná).
- **Zrcadlení výběru** (⇆ ⇅): body se převrátí kolem středu rámečku. Výplni se převrátí maska (nové PNG)
  a úhel změní znaménko. Text zůstane čitelný, převrátí se jen jeho umístění.
- **Duplikovat výběr:** kopie o 5 mm vpravo dolů, hned vybraná.
- **Oprava:** od v13 (průhlednost výběru) spadlo otevření dalšího projektu, když v předchozím zůstal výběr
  (`selBtns` četl neexistující objekt). `openProject` teď výběr ruší.
- **Oprava:** kousky po gumě a otočený obdélník ztrácely průhlednost (`op`). Teď ji drží.
- Import zálohy teď kontroluje i `q` a `op`.
- Postranní lišta: sloupce mřížky jsou `minmax(0, 1fr)`, jinak posuvník roztahoval lištu.

## 2026-12-07: Barva a průhlednost výběru (`komiks-v13`)

- Když je ve Výběru něco vybrané, klepnutí na barvu přebarví všechno vybrané, včetně textu a kyblíku.
  U kyblíku se přebarví jeho maska (PNG), protože barva je zapečená v obrázku.
- Posuvník **Průhlednost** (0–90 %) ukládá k objektu `op` (krytí 0–1, chybí = plné). Uplatní se při
  kreslení i v exportu, protože obojí jde přes `drawObj`.
- Posuvník a vlastní barva mění výběr živě. Do historie jde jen jeden krok, až se pustí.
- Průhlednost je jen pro vybrané věci. Pero s průhledností appka nemá, o to Katka nežádala.

## 2026-12-07: Kopírovat, vyjmout a vložit výběr (`komiks-v12`)

- Katka potřebovala přesunout půlku strany 3 na stranu 4. Nástroj Výběr má teď v liště tlačítka
  **Kopírovat**, **Vyjmout** a **Vložit**.
- Vložená kresba je na stejném místě jako v originále a zůstane vybraná, takže ji jde hned posunout.
- Schránka je jen v paměti appky. Platí i mezi projekty, ale zavření appky ji smaže. Systémová schránka
  se nepoužívá. Vyjmutí a vložení jsou dva samostatné kroky zpět.
- Commit `b02f3b5` (v11) vyšel až 6. 12. Mřížka a Psaní ležely od 29. 11. necommitnuté, proto je Katka v appce neviděla.

## 2026-11-29: Mřížka na psaní (`komiks-v11`)

- Katka chtěla mřížku s nastavitelnou šířkou sloupců a řádků, aby psala podobně velkým písmem.
- Je to SVG pod plátny, ne kresba: nejde do exportu, náhledů ani záloh a guma s kyblíkem ji nevidí.
  CSS pozadí nešlo použít, prohlížeče zaokrouhlují dlaždice na pixely a linky by při zoomu ujížděly.
- Barva mřížky se dá vybrat (systémový výběr barvy), aby se nepletla s kresbou.
- Nastavení je společné pro všechny projekty. Přichytávání k mřížce a její posun appka nemá.

## 2026-11-29: Nástroj Psaní (`komiks-v11`)

- Katka: kreslení dobře následuje tahy, písmo je kostrbaté. Pero zůstalo beze změny, přibylo **Psaní**.
- **Příčina v testu:** souřadnice zaokrouhlené na celé pixely a řídké body rychlého psaní. U řídkých bodů
  vyhlazení pera nedělalo nic, protože v jeho okně není žádný další bod.
- Kostrbatost vymyšlených tvarů velkých jako 5mm písmo proti peru: smyčky 2,3 až 2,9× menší, oblouky
  asi 1,7× menší, ostré „vvv“ 1,2 až 1,4× menší. Průměrná odchylka od ideální čáry vychází podobně
  (nejvýš o 0,03 px horší), u řídkých smyček je skoro třikrát menší.
- Nastavení síly appka nemá, dají se změnit `WRITE_SIGMA` a `WRITE_CORNER`.
- Zůstává otevřené: skutečný rukopis na iPadu.

## 2026-11-29: Čára vidět hned při kreslení, rychlejší kreslení a ukládání (`komiks-v10`)

Katka na iPadu viděla čáru až po zvednutí Pencilu a appka se zasekávala. Měřeno v Chromu se 4× zpomaleným
procesorem, 1500 tahů na stránce, 10 stran:

- **Rozdělaný tah** se při každém pohybu celý znovu vyhlazoval a kreslil (5 až 23 ms na pohyb, s délkou
  tahu rostlo). Teď se dokreslí jen nový kousek (asi 1 ms). Náhled je proto nevyhlazený, po zvednutí se
  čára posune asi o 1 px.
- **Po zvednutí** se překreslovala celá stránka. Teď se nový tah jen přidá (běžné písmeno 2 až 5 ms).
- **Zvednutí dlaně** volalo `fit()`, který smazal rozdělanou čáru. Teď samotná dlaň nic nedělá
  a změna velikosti počká na konec tahu.
- **Ukládání** kopírovalo celý komiks 0,4 s po každém tahu a na 3,3 s zablokovalo kreslení. Body se teď
  ukládají zabalené po stránkách (0,37 s) a až po 1,5 s klidu. Samostatné uložení každé stránky by bylo
  rychlejší, ale chtělo by převod databáze. Cena: při pádu appky se může ztratit až 1,5 s práce.
- **Starší verze appky nové záznamy nepřečte**, návrat na v9 by tedy chtěl převod nebo obnovu ze zálohy.
  Formát zálohy `.json` se nezměnil.
- Zoom prsty a tažení výběru už nepřekreslují celou stránku při každém pohybu.

Zůstává otevřené: neověřeno na skutečném iPadu. Guma a Zpět pořád překreslují celou stránku.

## 2026-11-24: Posun jen dvěma prsty, Výběr místo Posunu, ostré obraty (`komiks-v9`)

- **Jen dva prsty hýbou stránkou.** Se zapnutým „Jen Pencil“ dřív posouval i jeden prst,
  takže položená ruka posunula plátno. Teď se jeden prst ignoruje. Zůstává riziko, že dlaň
  iPad nahlásí jako dva dotyky, to se ukáže až na zařízení.
- **Výběr** nahradil Posun. Ťuknutí na tah ho vybere a dá se hned táhnout, takže dřívější
  posouvání funguje jedním pohybem jako předtím. Laso vybere objekty s aspoň polovinou bodů
  uvnitř. Je to jednoduchá a předvídatelná hranice, vybírání po pixelech by bylo mnohem
  víc kódu.
- Změna velikosti je jen rovnoměrná (bez deformace). Kolem protějšího rohu, protože tak se
  to chová v běžných kreslicích programech. Otáčí se kolem středu rámečku.
- **Otáčení textu a výplní** přidalo k objektu úhel `a`. Text se upravuje v neotočeném poli
  a úhel se mu po úpravě zachová. Otočený obdélník se změní na `poly`, protože obdélník
  je uložený jen dvěma rohy.
- Výběr nemá vlastní mazání, Katka o něj nežádala. Maže se gumou „Celé tahy“.
- **Vyhlazení se zastaví v obratech.** Katka vybarvuje čárami tam a zpátky a vyhlazení
  zakulacovalo a zkracovalo špičky. Teď se tah v obratu (180° ± 10°) rozdělí a vyhlazuje
  se jen mezi obraty. Měřeno: dřív špička ustoupila o 0,37 mm, teď zůstane přesně na místě.
  Menší úhly (třeba 90°) se dál nepatrně zakulatí, podle zadání.
- Chyba nalezená v testu: u přesného obratu o 180° měly všechny body kolem špičky stejný
  úhel a vybral se první z nich, ne špička. Opraveno: špičkou je bod obratu nejdál od jeho
  začátku.

## 2026-11-24: Jemné vyhlazení tahů a kyblík (`komiks-v8`)

- **Vyhlazení:** Katka chtěla jen velmi jemné, aby se vyrovnalo chvění Pencilu. Je to
  Gaussův průměr podél tahu se šířkou 1,2 CSS px (v mm podle zoomu při kreslení), takže při
  každém zoomu vyhladí stejně málo. Konce zůstávají přesně na místě. Kostrbatost klesne
  asi na třetinu a tah se posune nejvýš o 0,17 mm. Nastavení síly vyhlazení appka nemá,
  Katka o něj nežádala.
- K hranatosti přispíval i pevný krok záznamu 0,15 mm, který byl při zoomu 8× vidět jako
  zuby. Body se teď zaznamenávají po půl pixelu obrazovky.
- **Kyblík:** výplň je rastrová maska (PNG v `m`). Vektorový obrys výplně (trasování
  hranice včetně děr) by byl mnohem víc kódu a výsledek pod čarou vypadá stejně.
  Rozlišení 6 px/mm drží masky malé (jednotky kB) a výplň A4 trvá asi 150 ms.
- Výplně jsou vždycky pod čarami a textem, takže jejich okraj čáry zakryjí. Hranice se
  počítá bez ostatních výplní, takže přebarvení vloží novou výplň nad starou.
- Ikona kyblíku je vlastní SVG. Emoji 🪣 se na Windows nezobrazí a na starších iOS taky ne.

## 2026-11-23: Plynulá tloušťka pera a gumy od 0,1 mm (`komiks-v7`)

- Místo čtyř pevných velikostí je teď posuvník s tlačítky − a + a číslem v mm. Pero, čára
  a obdélník jdou od 0,1 do 10 mm, guma od 0,1 do 40 mm. Velikosti textu zůstaly jako
  tlačítka.
- 0,1 mm je zhruba 1 pixel exportu ve 200 DPI (0,127 mm). Tloušťka je pořád v mm, ne
  v pixelech obrazovky, aby kresba seděla při každém zoomu i v exportu.
- Posuvník je logaritmický, takže tenké velikosti zabírají většinu jeho délky.
  Tloušťky si appka pamatuje v `localStorage`.
- Puntík ukazuje skutečnou tloušťku při aktuálním zoomu, nejméně ale 2 px, aby byl vidět.
- Tenká guma by se starým výpočtem (kroky podle šířky gumy) dělila velmi pomalu. Proto:
  - dotyk se počítá úsečka proti úsečce,
  - jemné vzorkování je jen v okolí gumy,
  - kousky se zjednoduší (Douglas–Peucker). Bez toho měla čára po 0,1mm gumě přes
    2000 bodů, teď má 2.
- Guma tenčí než čára čáru nerozdělí, ale dá na ni ořez. Rozdělení by tam nechalo dva
  kulaté konce vedle sebe a čára by vypadala přiškrcená.
- Dokument (`touch-action`) blokoval posun prstem na posuvníku, proto je `input`
  vyjmutý z blokování.

## 2026-11-23: Heslo u každého souboru zvlášť (`komiks-v6`)

- Při „Do schránky“ se appka zeptá na heslo k tomu jednomu souboru. Prázdné pole znamená
  soubor bez hesla. Společné heslo schránky (tajemství `HESLO`) je zrušené.
- Seznam na noťasu je teď vidět bez hesla, zamčené soubory mají 🔒 a před stažením chtějí
  svoje heslo. Názvy zamčených souborů jsou v seznamu vidět. Katka bere, že soubor tam je
  jen hodinu a nikdo ho nenajde.
- Ukládá se jen SHA-256 otisk hesla s klíčem souboru.
- Nahrávání je bez společného hesla otevřené. Proti zaplnění je strop 50 souborů najednou.
  Horší než chybová hláška „schránka je plná“ to být nemůže, free plán se sám nezpoplatní.

## 2026-11-23: Schránka pro přenos do noťasu (`komiks-v5`)

- V Exportu přibylo u každého formátu tlačítko „Do schránky“. Soubor se nahraje do
  Workeru `komiks-schranka` a na noťasu se do hodiny stáhne z
  komiks-schranka.kackaodkazyapoznamky.workers.dev.
- **Proč vlastní Worker a ne služba typu tmpfiles nebo litterbox:** soubory zůstanou na
  Katčině účtu, je tam heslo, a cizí služby obvykle nepovolují nahrávání přímo z jiné
  webové stránky (CORS). Cloudflare free plán a KV se automatickým mazáním po hodině
  (`expirationTtl`) stojí nula a nic se nehromadí.
- **Proč KV a ne R2:** R2 by bylo okamžitě konzistentní, ale jeho zapnutí chce platební
  kartu. KV na free plánu stačí, cenou je zpoždění seznamu až o minutu.
- Heslo i hodina dohromady: Katka navrhla jedno nebo druhé, obojí stojí stejně málo kódu.
- Přetažení souboru z webu rovnou do složky Firefox neumí, proto se soubor stahuje
  kliknutím.
- Původní zadání chtělo appku bez backendu. Schránka je nepovinná, zbytek appky dál
  funguje bez ní i offline.

## 2026-11-22: Guma rozděluje tvary (`komiks-v4`)

- Guma „Část“ teď čáru, tah perem nebo obdélník rozdělí na kousky (`poly`). Vygumovaný
  úsek zmizí a nic navíc se neukládá.
- **Proč:** Katka bude gumovat často. Pixelové ořezy z verze 3 se hromadily a každý objekt
  s ořezem se kreslí přes pomocnou vrstvu, takže by se stránka časem zpomalovala.
- Pixelový ořez (`x`) zůstává jen tam, kde rozdělení nejde. Jde o text a o místa, kde guma
  čáru jen škrtne po okraji (čára by se musela zúžit, ne přerušit).
- Konce kousků se zkrátí o půl tloušťky čáry. Bez toho kulatý konec zasahoval do mezery
  a u 2,8mm čáry byla mezera po 5mm gumě jen asi 2,6 mm.
- Starší projekty (verze 2 i 3) se při otevření jednou převedou (`upgradePage`, `v: 4`).
- Chyba nalezená při testu: `through ||= full[j++]` po prvním `true` přestal zvyšovat `j`,
  takže převod starého projektu skončil v nekonečné smyčce. Opraveno před nasazením.

## 2026-11-22: Vygumované místo patří objektu (`komiks-v3`)

- Ve verzi 2 byl tah gumy samostatný objekt na stránce. Když se pak objekt posunul, díra
  zůstala na původním místě a na novém místě se objevila vygumovaná část.
- Oprava: tah gumy se uložil do `x` každého zasaženého objektu a posouvá se s ním.
  Rychlý tah gumy má body daleko od sebe, proto se kontroluje celá dráha gumy
  (`touches_`), ne jen body.
- Ve verzi 4 to nahradilo rozdělování, ořez zůstal jen jako záloha.

## 2026-11-22: Guma po částech a zoom prsty (`komiks-v2`)

- Guma má dva režimy: „Část“ s tloušťkou 2, 5, 10 nebo 20 mm a „Celé tahy“ (původní
  chování). Režim se pamatuje v `localStorage`.
- Zoom a posun dvěma prsty. Se zapnutým „Jen Pencil“ posouvá i jeden prst. Rozsah zoomu
  je od celé stránky do 8×. Bod pod prsty zůstává na místě.
- **Proč plátno přes celou plochu a ne CSS zoom:** CSS zvětšení by kresbu rozmazalo
  a plátno velikosti zvětšené stránky by přesáhlo limit iOS (16,7 Mpx). Proto se při zoomu
  všechno znovu vykreslí z vektorů do plátna o velikosti obrazovky.
- Plátno už není úplně zamčené, jak chtělo původní zadání. Prohlížeč pořád nezoomuje celou
  stránku, zoom řídí appka sama (`touch-action: none`, `gesturestart` je zablokovaný).

## 2026-11-22: První verze (`komiks-v1`)

- Statický web bez build kroku a bez knihoven, GitHub Pages, data v IndexedDB.
  `navigator.storage.persist()` při startu.
- **Kresba jako objekty v mm**, ne jako pixely. Sedí při každé velikosti obrazovky
  i v exportu.
- **Neměnné objekty:** zpět/znovu jsou jen mělké kopie polí stránek. Je to levné
  a pokrývá to všechny akce včetně stránek.
- **Vlastní PDF writer místo jsPDF:** asi 40 řádků a žádný vendorovaný soubor. JPEG
  obrázky zůstávají jako Bloby, takže export 20 a víc stran nedrží všechno v paměti.
  Test: 25 stran A4 za 3,8 s, 1,3 MB.
- **Export v 200 DPI** se snížením DPI nad 15 Mpx a s uvolněním každého plátna hned po
  použití. Spolehlivost exportu je hlavní důvod, proč appka existuje.
- **Sdílení:** `navigator.share` se volá hned po přípravě souboru. Když iOS odmítne kvůli
  prošlému gestu, appka ukáže tlačítko „Sdílet soubor“ pro další klepnutí.
- **Service worker** kešuje všechny soubory, cache je verzovaná přes `VERSION`. Nová verze
  se načte až na seznamu projektů, nikdy uprostřed kreslení.
- Horní lišta zůstává v jednom řádku i na výšku (iPad mini 744 px), zkracuje se jen název.
- Text se kreslí v desetinásobné velikosti a zmenší se, protože Safari malá písma na plátně
  kreslí nepěkně.
- Vynechané: štětce, bubliny, vrstvy, otáčení. Zadání je nechtělo.

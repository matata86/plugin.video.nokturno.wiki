# Zdroje a nastavení

Všechna nastavení jsou v místní nabídce doplňku **Nokturno → Nastavení** (podržet/pravé tlačítko na doplňku v Kodi, nebo tlačítko nastavení přímo v hlavním menu doplňku). Kategorie vlevo, položky dané kategorie vpravo:

![Kategorie nastavení](images/nastaveni-seznam-streamu.png)

Doplněk má **osm nezávislých zdrojů streamů** (WebShare, Sosáč, Luna, HellSpy, Sledujteto, FastShare, CZtor, Přehraj.to) plus vlastní úložiště a k tomu **databázi filmů/seriálů** pro katalog a metadata (TMDB/Luna/Sosáč/Cinemeta). Klidně zapni jen jeden zdroj, víc, nebo všechny — navzájem se nijak neruší, jen se jejich výsledky sloučí do jednoho seznamu streamů. Jádrem doplňku je vlastní úložiště (viz níže) — zdroje popsané v téhle sekci jsou volitelné doplňkové vyhledávače třetích stran, viz [Právní upozornění](Home#právní-upozornění).

## Vlastní úložiště

Až tři složky s vlastními soubory na WebDAV (NAS, Nextcloud, server) — soubory se objeví u titulů mezi streamy jako první a v hlavním menu je **Moje úložiště**. Nic se do úložiště nezapisuje, doplněk soubory jen čte. Nastavení, pojmenování souborů a řešení problémů jsou podrobně na stránce [Vlastní úložiště](Vlastni-uloziste).

## Luna: Absolute Cinema

**Luna je nejsilnější a nejpohodlnější zdroj** — pokud ji máš k dispozici, stojí za to ji preferovat.

### Co to je

Luna je samostatný server, který si provozuješ ve vlastní síti (typicky jako doplněk Home Assistantu, odtud "Absolute Cinema" — viz repozitář [ha-addons](https://github.com/matata86/ha-addons)). Nokturno se k ní připojuje po síti stejně, jako by to dělal Stremio klient — bere si z ní jak katalogy, tak konkrétní streamy.

Luna samotná vychází z addonu pro Stremio, který streamuje zašifrovaný obsah z WebShare — **podrobný popis, jak to celé funguje a k čemu addon slouží (mimo Nokturno, přímo ve Stremiu), je na oficiálním vlákně na stremio.cz:** [Luna: Absolute Cinema — addon pro přehrávání šifrovaného obsahu z WebShare](https://stremio.cz/d/47-luna-absolute-cinema-addon-pro-prehravani-sifrovaneho-obsahu-z-webshare). Stojí za přečtení, i když Lunu používáš jen přes Nokturno — vysvětluje princip (proč se WebShare přehrává přes vlastní server, a ne napřímo) a řeší i obecné dotazy k provozu addonu.

### Co dává navíc oproti ostatním zdrojům

- **Katalogy TMDB** — Trendy, Populární, Podle roku, Podle žánru a další — bez nutnosti vlastního TMDB klíče (Luna ho má zabudovaný).
- **Kvalita a jazyky poznané předem** — Luna umí u nalezených streamů (převážně z WebShare) rozpoznat kvalitu, jazyk zvuku a počet kanálů ještě předtím, než doplněk cokoli stahuje — díky tomu je výběr streamu rychlejší a přesnější.
- **Metadata** — pokud v Nastavení → Vlastní databáze filmů a seriálů nemáš vyplněný vlastní TMDB klíč, je Luna hlavním zdrojem popisů, obsazení a plakátů (v tomhle případě má přednost i před veřejným katalogem Sosáče a Cinemetou). Zadáš-li vlastní TMDB klíč, přednost dostane on (viz sekce [Vlastní databáze](#vlastní-databáze-filmů-a-seriálů-tmdb) níže) — Luna pak zůstává zdrojem **streamů**, ne popisů.

### Jak Lunu zapojit

> Podrobný návod se všemi obrazovkami a vysvětlením chybových hlášek je na stránce **[Nastavení Luny krok za krokem](Nastaveni-Luny)**.

![Nastavení Luny](images/luna-kodi-nastaveni.png)

1. **Používat Lunu** — hlavní přepínač.
2. **Adresa serveru Luna** (`http://IP:7126`) — adresa a port, na kterém Luna v tvé síti běží (typicky adresa Home Assistantu s doplňkem Luna).
3. **Adresa doplňku nebo token ze setu** — viz postup níže.
4. **Hledat i fulltextem na WebShare (Luna: Search, pomalejší)** — nepovinné: Luna umí kromě katalogů poslat i fulltextový dotaz přímo na WebShare; zapnutím se najde víc souborů, ale hledání trvá o něco déle.

**Najít Lunu v síti** — tlačítko v kategorii Luna projde domácí síť (trvá pár vteřin) a adresu serveru vyplní samo. **Ověřit nastavení Luny** řekne konkrétně, na čem to stojí: server neodpovídá, chybí token, Luna token nepřijala, nebo v ní není vyplněný účet WebShare. Ověření se zeptá rovnou na adresu (předvyplněná je uložená), takže není nutné nastavení nejdřív ukládat. Když to nevyjde, nabídne odeslání logu. Celá instalační adresa vložená do pole s tokenem se sama rozdělí na adresu a token.

Bez běžícího serveru Luna v dosahu se zdroj chová, jako by byl vypnutý — žádná chyba, doplněk prostě přeskočí na další zdroj v pořadí.

### Odkud vzít adresu/token — setup stránka Luny

Otevři v prohlížeči setup stránku Luny (`http://IP-Luny:7126/setup`) a přihlas WebShare. Setup je průvodce o třech krocích:

**1. Vyberte přehrávač** — kam se mají doplňky nainstalovat (Stremio/Nuvio). Pro Nokturno zajímá jen odkaz **Ruční instalace — vygenerovat odkazy bez přihlášení** dole.

![Vyberte přehrávač](images/luna-setup-vyberte-prehravac.png)

**2. Konfigurace** — priority jazyka zvuku/titulků, zobrazení vlajek, skóre shody u streamů a přepínače Vyhledávání obsahu/Katalog/Nahradit Cinemeta — promítne se přímo do toho, co Luna Nokturnu vrací.

![Konfigurace Luny](images/luna-setup-konfigurace.png)

**3. Ruční instalace** — tři adresy: **Luna: Metadata**, **Luna: Absolute Cinema**, **Luna: Search**. **Je jedno, kterou z nich zkopíruješ** — všechny tři vedou na stejný server se stejným tokenem, liší se jen tím, na kterou část protokolu ukazují. Doplněk si z vložené adresy sám vytáhne jen token (`e1.…`) a adresu serveru; zbytek cesty ho nezajímá. Doporučení: vezmi prostřední, **"Luna: Absolute Cinema"** — tlačítko **Kopírovat** — a vlož ji celou do pole *Adresa doplňku nebo token ze setu* výše.

![Ruční instalace](images/luna-setup-rucni-instalace.png)

Podrobný popis celého addonu Luna (binárka, architektury, provoz i mimo Home Assistant) je ve [wiki `ha-addons`](https://github.com/matata86/ha-addons/wiki/Luna).

## WebShare (přímo)

![Nastavení WebShare](images/nastaveni-webshare.png)

Hledání a přehrávání souborů přímo přes [WebShare](https://webshare.cz) API, bez nutnosti mít puštěnou Lunu. Nejde o duplicitu s Lunou — Luna posílá jeden dotaz, tenhle zdroj hledá ve víc variantách (s rokem, bez roku, podle originálního názvu), takže dohledá i soubory, které by jinak zůstaly nespárované.

- **WebShare uživatel / e-mail**, **WebShare heslo** — přihlašovací údaje k WebShare účtu. Heslo může být buď obyčejné heslo, nebo rovnou 40znakový "salted hash", jaký používá i oficiální WebShare doplněk pro Stremio (pokud ho odjinud už máš, funguje beze změny).
- **Hledat přímo na WebShare (bez serveru Luna)** — přepínač, jestli se tenhle zdroj má vůbec používat.
- **Řazení výsledků** — Relevance / Nejnovější / Nejlépe hodnocené / Podle velikosti.
- **Stav předplatného WebShare** — informativní řádek, kolik dní VIP předplatného zbývá.
- **Upozornit tolik dní před koncem** (0 = jen v den vypršení) — kolik dní předem doplněk začne hlásit blížící se konec předplatného; pak upozorňuje každý den až do vypršení.

## Sosáč

![Nastavení Sosáče](images/nastaveni-sosac.png)

Katalogy a hledání jdou z **veřejných JSON exportů** `tv.sosac.to` (žádný účet, žádné přihlašování k Sosáči samotnému) — funguje úplně stejně jako oficiální Kodi doplněk Sosáče. Samotné **streamy** se pak pouští přes **Streamuj.tv**, k čemuž je potřeba účet:

- **Zapnout Sosáč** (katalogy z tv.sosac.to, streamy ze Streamuj.tv).
- **Streamuj.tv uživatelské jméno / heslo** — přihlašovací údaje k přehrávači Sosáče.
- **Dohledat streamy titulu i v druhém zdroji** — když je vedle Sosáče zapnutý i jiný zdroj (typicky Luna), tahle volba spustí souběžně i dohledání na Sosáči, takže se v jednom seznamu sejdou streamy z obou.

Bez vyplněných údajů ke Streamuj.tv katalog a hledání pořád fungují (viz [vlastní databáze](#vlastní-databáze-filmů-a-seriálů-tmdb) — Sosáč je jedním ze zdrojů metadat), jen nepůjde nic přehrát z tohohle konkrétního zdroje.

## HellSpy

![Nastavení HellSpy](images/nastaveni-hellspy.png)

Fulltextové hledání přímo na [HellSpy](https://hellspy.to) a přehrávání originálních nahraných souborů (ne překódovaných). Rozhraní je veřejné, **žádný účet není potřeba** — jen přepínač **U titulů hledat i na HellSpy**.

Když HellSpy odpoví chybou HTTP 429 (omezil tvoji adresu), doplněk ho na **10 minut úplně přeskočí** — další dotazy by blokaci jen prodlužovaly. Ve stavu zdrojů se to ukáže jako „HellSpy dočasně odmítá dotazy“.

Protože jde o čisté fulltextové hledání podle slov v názvu souboru, může se výjimečně stát, že se nabídne soubor s podobným, ale ve skutečnosti jiným názvem (typický příklad: hledaný titul "Pět švestek" a soubor s idiomem "Seber si svých pět švestek" v názvu). Doplněk tohle většinou sám odfiltruje — pokud přesto něco chybí nebo je nabídnutý soubor jinam, než čekáš, viz [Řešení problémů](Reseni-problemu).

## Sledujteto

*Od verze 3.0.0.*

Hledání a přehrávání na [Sledujteto.cz](https://www.sledujteto.cz) přes jejich rozhraní pro aplikace — stejné, jaké používá jejich oficiální doplněk pro Kodi. Na rozdíl od HellSpy je všechno za přihlášením:

- **U titulů hledat i na Sledujteto** — přepínač zdroje.
- **Sledujteto — e-mail**, **Sledujteto — heslo** — údaje, kterými se přihlašuješ na web. Heslo se posílá jen při přihlášení; doplněk si pak drží token a po jeho vypršení se přihlásí znovu sám.
- **Premium** — hledání funguje s jakýmkoli účtem, **přehrát jde jen s Premium**. Bez něj se streamy ze Sledujteto v seznamu ukážou, ale Sledujteto k nim odkaz nevydá. Jestli je Premium aktivní, ukáže *Nastavení → Pokročilé → Otestovat zdroje*.

K souborům posílá Sledujteto rovnou rozlišení, počet kanálů a kodek zvuku, takže doplněk nemusí číst hlavičku souboru jako u WebShare nebo HellSpy. Jazyk jednotlivých stop Sledujteto neříká — ten se bere z názvu souboru. Ze souborů se stejně jako u ostatních fulltextových zdrojů berou jen ty, které k titulu opravdu patří (název, rok, díl).

Podle podmínek Sledujteto nesmí jeden účet používat lidé z různých domácností.

## FastShare

*Od verze 5.1.0.*

Hledání a přehrávání na [FastShare.cz](https://fastshare.cz) přes stejné rozhraní, jaké používá jejich oficiální doplněk pro Kodi.

- **U titulů hledat i na FastShare** — přepínač zdroje.
- **FastShare — uživatel**, **FastShare — heslo** — údaje, kterými se přihlašuješ na web. **Hledá se i bez účtu**, přihlášení je potřeba až k přehrání.
- **Kredit, nebo neomezené stahování** — přehrání se odečítá z kreditu **podle přenesených dat** (co se opravdu stáhne, ne celý soubor naráz). S neomezeným stahováním se nic neodečítá. Kolik kreditu zbývá, ukáže *Nastavení → Pokročilé → Otestovat zdroje*.

Rozlišení a stopáž posílá FastShare rovnou ve výsledcích hledání. **Zvukové stopy** (jazyk, kanály, kodek) se čtou z hlavičky souboru **jen s neomezeným stahováním** — na kredit by to u každého titulu stálo desítky MB, takže se jazyk bere jen odhadem z názvu souboru (`~CZ`).

## CZtor

*Od verze 6.0.0.*

Placený katalog [cztor.com](https://cztor.com), jehož soubory leží na giganthost.com. Streamy mají zvuk, titulky a rozlišení rovnou z jejich API, takže se nemusí číst hlavičky souborů.

- **Nastavení → CZtor → Spárovat PINem** — na TV se ukáže PIN, který zadáš na `cztor.com/activate`. **Heslo se do doplňku nezadává** a doplněk ho nikdy nevidí.
- **Stav účtu** ukáže typ předplatného a dokdy platí; **Odhlásit** párování zruší.
- Párování je vázané na zařízení, proto se při [přenosu nastavení](Instalace#přenos-nastavení-do-dalšího-kodi) nekopíruje — na dalším Kodi spáruješ znovu.

## Přehraj.to

*Od verze 7.0.0.*

Hledání a přehrávání na [prehraj.to](https://prehraj.to). Je to **jiná služba než Sledujteto** — má vlastní účty, Premium na jednom na druhém neplatí, a proto má v nastavení vlastní kategorii **Přehraj.to**.

- **Používat Přehraj.to** — přepínač zdroje, po aktualizaci je rovnou zapnutý.
- **E-mail**, **Heslo** — nepovinné. **Bez účtu** je vidět jen první strana výsledků (32 souborů) a hraje se překódovaný soubor v 1080p. **S účtem Premium** přibude stránkování a hraje se původní soubor včetně 4K.
- Rozlišení a zvuk server ve výpisu neposílá, doplněk je dočte z hlavičky souboru. **Velikost** se u streamu ukáže jen s účtem, protože patří původnímu souboru (bez účtu by lhala).
- **Omezení dotazů (HTTP 429):** server hlídá počet dotazů z jedné adresy. Doplněk proto na Přehraj.to dotazuje po jednom s odstupem (od 7.0.2) a po první odmítnuté odpovědi zdroj na **10 minut úplně přeskočí**. *Stav zdrojů* i *Otestovat zdroje* to ukážou.
- Stahování z Přehraj.to funguje od 7.0.3.

## Titulky z OpenSubtitles

*Od verze 6.4.0.*

U titulů, ke kterým zdroje nemají české ani slovenské titulky (u více než třetiny titulů), doplněk titulky dohledá na opensubtitles.com. Hledá se podle IMDb id a u seriálu podle sezóny a dílu, takže se nepřichytí titulky k jinému dílu. Stáhne se vždy nejvýš jeden soubor, a až při přehrání.

- Funguje **bez účtu — 5 titulků denně**. S vlastním účtem (*Nastavení → OpenSubtitles*, nepovinné) je to **20 stažení denně**.
- Tlačítko **Vyzkoušet OpenSubtitles** ukáže, jestli zdroj funguje a kolik stažení dnes zbývá.
- Pořadí titulků ze všech zdrojů se řídí preferovaným jazykem v Přehrávání (čeština, pak slovenština, nebo obráceně). Titulky z WebShare se k dílu seriálu přiřadí jen tehdy, když číslo dílu sedí i v názvu souboru.

## Vlastní databáze filmů a seriálů (TMDB)

![Nastavení vlastní databáze](images/nastaveni-tmdb.png)

Katalog ("Filmy"/"Seriály" v hlavním menu) a hledání titulů fungují **vždy**, i bez jediného nastaveného zdroje výše — díky řetězci zdrojů metadat:

1. **TMDB** (vlastní klíč) — má-li uživatel vlastní zdarma klíč, má přednost **i před Lunou**: umí česky i to, co Luna neřekne (popis, obsazení, žánry), a to i u úplně čerstvých titulů.
2. **Luna** — bez TMDB klíče, je-li dostupná.
3. **Veřejný katalog Sosáče** — bez TMDB i Luny, bez účtu; české tituly a žánry, ale bez popisu.
4. **Cinemeta** — poslední záchrana, funguje vždy, ale jen anglicky.

Každý krok se zkusí, jen když ten předchozí nic nevrátil (nebo zrovna nefunguje) — takže i výpadek TMDB nebo Luny se automaticky doplní dalším zdrojem v pořadí, ne že by se hledání úplně zastavilo.

**Jediné pole:** API klíč TMDB. Vlastní klíč je zadarmo — návod je přímo v nápovědě u tohoto nastavení (dole v dialogu), ve zkratce:

1. Registrace na [themoviedb.org](https://www.themoviedb.org).
2. Ikona profilu → **Nastavení → API** (v levém menu).
3. **Request an API Key → Developer** → krátký formulář (jako název aplikace stačí "Nokturno").
4. Zkopírovat **"API Key (v3 auth)"** — pozor, ne tu delší "API Read Access Token".
5. Vložit do pole API klíč TMDB.

Tenhle klíč je čistě tvůj — doplněk je veřejný a nemá (a nesmí mít) jeden sdílený klíč pro všechny instalace, takže si každý zadává vlastní, stejně jako u WebShare nebo Streamuj.tv účtu.

## Přehrávání

![Nastavení přehrávání](images/nastaveni-prehravani.png)

Jak se ze všech nalezených streamů vybírá a řadí ten "nejlepší":

- **Výběr streamu** — od 5.2.14 se stream vybírá **vždy v dialogu na dva řádky** (klik na titul ve výpisu, Přehrát v detailu, widget i TMDb Helper), ne ve složce. Podrobně v [Používání](Pouzivani#výběr-streamu-v-dialogu).
- **Preferovaný jazyk zvuku** — čeština, slovenština, angličtina nebo **maďarština** (od 5.5.0). Podle něj se streamy řadí (jazyk je hlavní klíč řazení) a na začátku přehrávání se přepne zvuk; když zvuk v preferovaném jazyce není, zapnou se titulky (čeština ↔ slovenština náhradou), u dabingu se vypnou.
- **Preferovat prostorový zvuk (5.1 a víc)**.
- **Skrýt SD streamy**.
- **Max. datový tok** (Mb/s, 0 = bez omezení) — tlačítko **Změřit rychlost a nastavit datový tok** rovnou změří rychlost připojení a nastaví limit s rezervou; skutečná dovolená velikost souboru se pak dopočítá podle stopáže konkrétního otevřeného titulu, ne podle jednoho pevného čísla GB pro všechno.
- **Sloučit stejné verze streamů** — stejná kvalita, zvuk, titulky a velikost (do 10 %) se ukážou jako jeden řádek s počtem kopií (`×3`); když jedna nejde přehrát, zkusí se další.
- **Řazení streamů** — Nejlepší kvalita první / podle zdroje / apod.

## Výběr streamu

*Nastavení → Výběr streamu.* Co se u každého streamu v dialogu ukazuje — velikost, délka, zdroj, název souboru, titulky, datový tok — a **v jakém pořadí**, si nastavíš sám (nejpohodlněji šipkami přes *Nastavit z mobilu*). Kvalita je obrázek vlevo. Jazyk a kvalita se ukazují vždy; vlnovka před jazykem nebo kvalitou (`~CZ`) znamená odhad z názvu souboru, bez vlnovky je údaj potvrzený zdrojem nebo přečtený z hlavičky souboru. Tlačítko **Nastavit z mobilu** je i přímo v této kategorii.

## Stahování

![Nastavení stahování](images/nastaveni-stahovani.png)

**Složka pro stahování** — kam se ukládají soubory stažené z kontextového menu titulu (**Stáhnout**) nebo u streamu. Přerušené stahování (výpadek sítě, restart Kodi, vypnutý box) **naváže tam, kde skončilo**; rozdělaný soubor zůstane ležet a *Zkusit znovu* na něj naváže, zrušené stahování po sobě uklidí. Stahují se i streamy z CZtoru.

## Trakt.tv, Synchronizace, Statistiky

- **Trakt.tv** — propojení účtu (device code), scrobble sledování, historie zhlédnutého.
- **Synchronizace** (od 6.6.0 bez Home Assistanta) — viz [níž](#synchronizace-mezi-kodi).
- **Statistiky** — anonymní, čistě agregovaná telemetrie (žádné přihlašovací údaje, žádná IP, žádný obsah hledání) — jde kdykoli vypnout jedním přepínačem. Vedle toho se **hlášení o pádech** (neočekávaná chyba v kódu doplňku, ne výpadek zdroje) posílá automaticky, s vymazanými adresami, tokeny, hesly a jmény v cestách, nejvýš 5× denně; vypíná se v Nastavení → Statistiky (*Posílat hlášení o chybách*). Podrobný popis, co přesně se posílá, je v [README repozitáře](https://github.com/matata86/plugin.video.nokturno#anonymn%C3%AD-statistiky).

## Synchronizace mezi Kodi

**Nastavení → Synchronizace.** Zhlédnuto, rozkoukanost, Můj seznam a historie hledání se sdílí mezi všemi tvými Kodi.

- **Středisko synchronizace** — *Dashboard Nokturna* (výchozí, funguje kdekoli, nepotřebuje Home Assistant), nebo *Home Assistant* (Kodi v domácí síti se připojí přímo přes adresu a klíč z integrace).
- **Založit skupinu / Připojit se ke skupině / Odejít ze skupiny** — první Kodi skupinu založí a ukáže kód `NKT-XXXX-XXXX-XXXX-XXXX`, ostatní se připojí jeho opsáním. Odejití nic nesmaže; kód zůstává ostatním zařízením, odebrané zařízení se dá odříznout jen založením nové skupiny.
- **Co se synchronizuje** — zvlášť zapínatelné: zhlédnuto a rozkoukanost, Můj seznam, historie hledání. Volitelně (výchozí vypnuté) i **nastavení doplňku** (jazyk, řazení streamů, zapnuté zdroje) a **účty ke zdrojům** — ta jdou zašifrovaná, ale kdo má kód skupiny, přečte je, takže kód patří jen tvým zařízením. Složka pro stahování a Trakt/CZtor se nesdílí nikdy.
- **Soukromí** — dashboard drží jen zapečetená data, která sám nepřečte; kód je klíč a ze zařízení neodchází.
- **Home Assistant** je dalším členem skupiny: kód zadáš i v nastavení integrace ([wiki integrace](https://github.com/matata86/nokturno-ha/wiki/Nastaveni)).

Jednorázově překopírovat nastavení na další Kodi umí i [Přenos nastavení](Instalace#přenos-nastavení-do-dalšího-kodi).

## Pokročilé, Info

- **Pokročilé** — Průvodce prvním nastavením, Vymazat cache API, Otestovat zdroje, Přidat Nokturno do TMDb Helperu, Zkontrolovat aktualizace doplňků a úplně dole **Odeslat log Kodi**: pošle po potvrzení posledních ~500 KB `kodi.log` na server, ať jde nahlášený problém rozklíčovat i bez ručního posílání logu — viz [Řešení problémů](Reseni-problemu#nic-z-tohohle-nepomohlo--jak-nahlásit-chybu). Funguje i s vypnutými statistikami výše. Odeslaný log **nenese tokeny, hesla, e-maily ani IP** (čistí se stejně jako hlášení o pádech).
- **Zprávy z dashboardu** — provozovatel může uživatelům poslat zprávu (nebo jen jednomu, kdo poslal log); ukáže se jako posouvatelné okno, které nezastaví přehrávání ani službu na pozadí.
- **Info** — odkaz na web rodiny Nokturno (`nokturno.stream`), kde je i **[Stremio doplněk](https://github.com/matata86/nokturno-stremio)** a **[integrace pro Home Assistant](https://github.com/matata86/nokturno-ha)**, a kudy podpořit vývoj.

## Předpoklady shrnutě

| Zdroj | Co dává | Co potřebuje |
|---|---|---|
| **Vlastní úložiště** | tvoje soubory z NAS/Nextcloudu/serveru, vždy první mezi streamy | adresa WebDAV složky, případně jméno a heslo |
| **Luna** | TMDB katalogy, streamy s rozpoznanou kvalitou/jazykem, metadata | běžící server Luna v LAN |
| **WebShare přímo** | hledání a přehrávání souborů z WebShare | účet WebShare |
| **Sosáč** | katalogy (populární, nové, žánry), CZ dabing/titulky | účet Streamuj.tv (katalogy jsou veřejné bez účtu) |
| **HellSpy** | fulltextové hledání originálních souborů | nic, veřejné rozhraní |
| **Sledujteto** | fulltextové hledání a přehrávání, rozlišení a zvuk přímo z API | účet Sledujteto, k přehrání Premium |
| **FastShare** | fulltextové hledání a přehrávání, rozlišení z API, zvuk jen s neomezeným stahováním | hledání nic, k přehrání účet s kreditem nebo neomezeným stahováním |
| **CZtor** | fulltext i podle IMDb id, zvuk, titulky a rozlišení rovnou z API | předplatné cztor.com, párování PINem |
| **Přehraj.to** | fulltextové hledání a přehrávání, rozlišení a zvuk z hlavičky souboru | nic; účet Přehraj.to (Premium) přidá další strany a původní soubor |
| **OpenSubtitles** (titulky) | české/slovenské titulky, když je zdroje nemají | nic (5 za den), vlastní účet 20 za den |
| **Vlastní databáze (TMDB)** | katalog a hledání titulů i bez výše uvedeného | nic — funguje i bez klíče (horší popisy), s klíčem má přednost i před Lunou |

Pokračuj na [Používání](Pouzivani).

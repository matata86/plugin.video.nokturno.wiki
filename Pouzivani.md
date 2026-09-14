# Používání

## Hlavní menu

![Hlavní menu](images/hlavni-menu.png)

- **Pokračovat ve sledování** — rozkoukané filmy a další díly rozkoukaných seriálů.
- **Hledat** — jedno hledání napříč všemi zapnutými zdroji, pro filmy i seriály zároveň.
- **Filmy** / **Seriály** — katalogy (TMDB přes Lunu, nebo vlastní databáze — viz [Zdroje a nastavení](Zdroje-a-nastaveni)).
- **Sosáč – filmy** a další katalogové položky podle toho, co máš zapnuté.

## Hledání

Otevře se pole pro dotaz a pod ním **historie posledních 10 hledání** — klepnutím na starší dotaz se hledání spustí znovu:

![Historie hledání](images/hledani-historie.png)

Během hledání karta ukazuje procenta postupu (dotazy na jednotlivé zdroje běží souběžně). Rok v dotazu funguje jako filtr — `Pět švestek 2026` vrátí jen film z toho roku; číslo, které je součástí názvu (`Blade Runner 2049`), se jako rok nebere.

Výsledek: pokud hledání najde jak filmy, tak seriály, nabídnou se obě kategorie zvlášť. Stejný titul nalezený z víc zdrojů se v seznamu objeví jen jednou — zdroj je vidět až u konkrétního streamu.

![Výsledky hledání](images/hledani-vysledky.png)

U každé položky je plakát, rok, procentuální hodnocení a délka (podle stopáže vlevo dole "Končí v…" u rozkoukaného přehrávání).

## Výběr streamu: seznam, nebo dialog

Co se stane po výběru filmu nebo dílu, řídí **Nastavení → Přehrávání → Výběr streamu**:

- **Přehrát nejlepší kvalitu automaticky** — rovnou se pustí nejlepší stream podle řazení a preferencí.
- **Vybrat ze seznamu streamů** (výchozí) — **ve výpisu Nokturna** klik otevře [seznam streamů](#seznam-streamů) jako složku. **Z widgetu na domovské obrazovce, z detailu filmu nebo z TMDb Helperu** se do složky přejít nedá, proto se nabídne **dialog** se stejnými řádky streamů.
- **Zeptat se v dialogu** — dialog vždy, odkudkoli.

V dialogu jsou nad streamy stejné volby jako v seznamu: **Filtr streamů (n/N)**, **Zrušit filtr** a **Použít poslední filtr** (poslední filtr se sdílí se seznamem). Kontextové menu filmu a dílu nabízí vždy druhou cestu: ve výpisu Nokturna **Vybrat stream a přehrát** (dialog), ve widgetu **Seznam streamů** (složka s filtrem a uvolněným fulltextem).

## Přehrát z detailu filmu (TMDb Helper, Arctic Fuse)

Skiny jako **Arctic Fuse** ukazují detail filmu nebo dílu přes doplněk **TMDb Helper**. Aby jeho tlačítko **Přehrát** spustilo Nokturno, stačí jednou **Nastavení doplňku → Pokročilé → Přidat Nokturno do TMDb Helperu** — doplněk uloží player do TMDb Helperu a nabídne ho jako výchozí přehrávač (jinak se TMDb Helper při každém přehrání zeptá, kterým playerem). Přehrát pak podle IMDb id (u dílu seriál + sezóna a díl) načte streamy a nabídne dialog s filtrem. Nokturno player po aktualizacích drží aktuální samo.

Filmy a díly z **widgetů Nokturna** se z detailu přehrají i bez TMDb Helperu. V detailu otevřeném **přímo ve výpisu Nokturna** tlačítko Přehrát nic nepustí (položka je tam složka se streamy) — použij kontextové menu **Vybrat stream a přehrát**.

## Seznam streamů

Po výběru titulu (nebo epizody u seriálu) doplněk souběžně prohledá všechny zapnuté zdroje a poskládá jeden seřazený seznam:

![Seznam streamů](images/seznam-streamu.png)

Co znamenají barvy a značky:

- **Barva kvality** — 4K (červená), Full HD/FHD (zelená), HD (modrá), SD (šedá).
- **`[EN 5.1]`, `[CZ 5.1]`, …** — jazyk zvuku a počet kanálů; barevně (zeleně) jsou zvýrazněné CZ/SK. Vlnovka před jazykem nebo kvalitou (`~CZ`, `~4K`) znamená, že jde o odhad z názvu souboru, ne o potvrzený údaj.
- **Velikost, délka, datový tok** — šedě.
- **Barevný štítek zdroje** (WebShare, HellSpy, Sledujteto, FastShare, Sosáč, Luna) — odkud stream je.
- **`Tit.: CZ`** — dostupné titulky.

Klepnutím na stream se přehraje; místní nabídka (podržet) na streamu nabídne i **Stáhnout**. Kdy se místo seznamu ukáže dialog, popisuje [Výběr streamu](#výběr-streamu-seznam-nebo-dialog).

### Filtr streamů

Nad seznamem je řádek **Filtr streamů (N)** — otevře dialog s výběrem podle kvality, jazyka zvuku, počtu kanálů (5.1 a víc), kodeku, titulků i zdroje. Nabízí vždy jen možnosti, které se v aktuálním seznamu skutečně vyskytují, s počtem v závorce. Když by zvolený filtr nenechal nic, doplněk to ohlásí a radši ukáže všechny streamy, než prázdný seznam.

### Když se nenajde nic (nebo se najde málo)

Dole v seznamu streamů (i když je prázdný) je tlačítko **Zkusit uvolněný fulltext (WebShare, HellSpy, Sledujteto, FastShare)** — spustí uvolněnější hledání, které najde i soubory s neobvyklým názvem, jaké běžný přísný filtr odmítne jako "podobný, ale jiný titul". Takové výsledky mají u sebe oranžovou značku **`?`** — je to neověřená shoda, posouzení názvu souboru nech na sobě. Víc v [Řešení problémů](Reseni-problemu).

## Pokračovat ve sledování a sledované seriály

- **Pokračovat ve sledování** v hlavním menu ukazuje rozkoukané filmy i další nezhlédnutý díl seriálů, které sleduješ.
- U seriálu jde zapnout **sledování** (ikona oka) — Kodi pak sám hlídá nové díly a v seznamu epizod označí `»` první nezhlédnutý díl navazující na poslední zhlédnutý.
- **Zapamatovaný stream u seriálu** — jakmile si u seriálu jednou vybereš konkrétní kombinaci zdroj/kvalita/jazyk, další díly se rovnou pustí stejně, bez ptaní (dokud u dílu ta kombinace chybí — pak se znovu zeptá).

## Stahování

Tlačítko/položka **Stáhnout** u streamu i u souboru z WebShare/HellSpy stáhne soubor na pozadí do složky nastavené v [Stahování](Zdroje-a-nastaveni#stahování). Průběh stahování běží přes službu doplňku, takže nezávisí na tom, jestli zrovna prohlížíš menu doplňku.

## Trakt.tv a synchronizace mezi zařízeními

- Propojení s **Trakt.tv** (device code) umožňuje scrobble sledování a čtení historie/watchlistu.
- **Synchronizace** mezi víc Kodi (typicky TV a set-top box) běží přes [integraci Nokturno pro Home Assistant](https://github.com/matata86/nokturno-ha) — sdílí se zhlédnuto, rozkoukaná pozice a "Můj seznam". Nastavení viz [Zdroje a nastavení](Zdroje-a-nastaveni#trakttv-synchronizace-statistiky).

## Otestovat zdroje a zkontrolovat aktualizace

V **Nastavení → Pokročilé** je tlačítko **Otestovat zdroje**, které ověří Lunu, Sosáč i přihlášení k WebShare naráz a řekne, co konkrétně nefunguje — užitečné dřív, než čekat na prázdný seznam streamů u konkrétního titulu. Vedle je **Zkontrolovat aktualizace doplňků** — nová verze se nabídne hned, ne až při denní kontrole Kodi.

Pokračuj na [Řešení problémů](Reseni-problemu), pokud něco nefunguje podle očekávání.

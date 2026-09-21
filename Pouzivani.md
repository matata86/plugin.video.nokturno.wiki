# Používání

## Hlavní menu

![Hlavní menu](images/hlavni-menu.png)

- **Stav zdrojů** — řádek úplně nahoře, ukáže se **jen když je co řešit**: kolik dní zbývá z předplatného WebShare, že HellSpy dočasně odmítá dotazy, že Luna neodpovídá, že účet nemá Premium, CZtor není spárovaný nebo Přehraj.to dočasně omezilo dotazy. Klik otevře výpis s řádkem pro každý zdroj a každý řádek vede rovnou tam, kde se to spraví.
- **Pokračovat ve sledování** — rozkoukané filmy a další díly rozkoukaných seriálů (další díl se nabízí, až když už vyšel).
- **Hledat** — jedno hledání napříč všemi zapnutými zdroji, pro filmy i seriály zároveň.
- **Filmy** / **Seriály** — katalogy (TMDB přes Lunu, nebo vlastní databáze — viz [Zdroje a nastavení](Zdroje-a-nastaveni)).
- **Sosáč – filmy** a další katalogové položky podle toho, co máš zapnuté.
- **Moje úložiště** — procházení tvých souborů, viz [Vlastní úložiště](Vlastni-uloziste).
- **TV program** — česká a slovenská televize (48 stanic) spárovaná s databází filmů: volby **Den**, **Stanice** a **Typ**, dnes skončené pořady se skryjí (přepínač *Skončené pořady*), historie 30 dní. Pořad vede rovnou na streamy titulu.
- **Katalogy z dashboardu** — provozovatel může do menu přidat vlastní katalogy (třeba sezónní kolekce, např. Vánoční filmy jen od prosince do ledna), i s **podsložkami** (Vánoce → Komedie, Rodinné).

### Filmy a Seriály

Kromě katalogů (Nejsledovanější tento týden z anonymních statistik, Populární na TMDB, Nově přidané s CZ dabingem/titulky…) mají obě menu:

- **Pro Tebe** — doporučení podle toho, co jsi dokoukal naposledy; u každého titulu je napsáno „Protože jsi viděl …“. Počítá se z historie ve tvém Kodi, nikam se neposílá, co koukáš.
- **Náhodný film** / **Náhodný seriál** — vylosuje titul v žánru, který obvykle koukáš, a jedním kliknutím jsi u výběru streamu. Nabízí jen tituly s tvým preferovaným jazykem ve zvuku nebo v titulcích (u češtiny i slovenské titulky).

## Hledání

Otevře se pole pro dotaz a pod ním **historie posledních 10 hledání** — klepnutím na starší dotaz se hledání spustí znovu:

![Historie hledání](images/hledani-historie.png)

Během hledání karta ukazuje procenta postupu (dotazy na jednotlivé zdroje běží souběžně). Rok v dotazu funguje jako filtr — `Pět švestek 2026` vrátí jen film z toho roku; číslo, které je součástí názvu (`Blade Runner 2049`), se jako rok nebere.

Výsledek: pokud hledání najde jak filmy, tak seriály, nabídnou se obě kategorie zvlášť. Stejný titul nalezený z víc zdrojů se v seznamu objeví jen jednou — zdroj je vidět až u konkrétního streamu.

![Výsledky hledání](images/hledani-vysledky.png)

U každé položky je plakát, rok, procentuální hodnocení a délka (podle stopáže vlevo dole "Končí v…" u rozkoukaného přehrávání).

## Výběr streamu v dialogu

Od verze 5.2.14 se stream vybírá **vždy v dialogu na dva řádky**, odkudkoli — kliknutím na titul ve výpisu, z Přehrát v detailu, z widgetu i z TMDb Helperu. Nahoře je kvalita (obrázek), jazyk a velikost, pod tím rozlišení a kodek, zvukové stopy, datový tok, délka, titulky a zdroj. Co se ukazuje a v jakém pořadí, nastavíš v *Nastavení → Výběr streamu*. Streamy se načítají jen s ukazatelem v rohu obrazovky (**Streamy: N · Meta: x/y**), takže nic neblokuje.

V dialogu jsou nahoře **Filtr streamů (n/N)**, **Zrušit filtr** a **Použít poslední filtr**. **Stejné verze souboru** (kvalita, zvuk, titulky, velikost do 10 %) jsou sloučené do jednoho řádku s počtem kopií (`×3`), když jedna nejde přehrát, zkusí se další; poslední položka **Zobrazit všechny streamy** je rozbalí. U seriálu je zapamatovaný stream předvybraný. Zdroj, který neodpoví do 20 sekund, seznam nezdržuje — bere se, co došlo, opozdilec doběhne na pozadí.

**Kontextové menu** filmu a dílu nabízí **Vybrat stream** (dialog i u rozkoukaného titulu, který by jinak hrál rovnou), **Stáhnout** (stejný dialog, vybraný stream se stáhne místo přehrání) a **Podobné tituly**.

## Přehrát z detailu filmu (TMDb Helper, Arctic Fuse)

Skiny jako **Arctic Fuse** ukazují detail filmu nebo dílu přes doplněk **TMDb Helper**. Aby jeho tlačítko **Přehrát** spustilo Nokturno, stačí jednou **Nastavení doplňku → Pokročilé → Přidat Nokturno do TMDb Helperu** — doplněk uloží player do TMDb Helperu a nabídne ho jako výchozí přehrávač (jinak se TMDb Helper při každém přehrání zeptá, kterým playerem). Přehrát pak podle IMDb id (u dílu seriál + sezóna a díl) načte streamy a nabídne dialog s filtrem. Nokturno player po aktualizacích drží aktuální samo.

Přehrát funguje i **ve výpisu Nokturna** a ve widgetech: titul je tam od verze 5.2.7~beta20 položka, ne složka — klik otevře dialog výběru streamu a Přehrát (ze skinu, TMDb Helperu i tlačítkem Play na ovladači) ho spustí stejně.

## Co je v seznamu streamů

Po výběru titulu (nebo epizody u seriálu) doplněk souběžně prohledá všechny zapnuté zdroje a poskládá jeden seřazený seznam (v dialogu, viz výš). Zdroj titulků a jazyk se řídí preferencí v Přehrávání:

![Seznam streamů](images/seznam-streamu.png)

Co znamenají barvy a značky:

- **Barva kvality** — 4K (červená), Full HD/FHD (zelená), HD (modrá), SD (šedá).
- **`[EN 5.1]`, `[CZ 5.1]`, …** — jazyk zvuku a počet kanálů; barevně (zeleně) jsou zvýrazněné CZ/SK. Vlnovka před jazykem nebo kvalitou (`~CZ`, `~4K`) znamená, že jde o odhad z názvu souboru, ne o potvrzený údaj.
- **Velikost, délka, datový tok** — šedě.
- **Barevný štítek zdroje** (WebShare, HellSpy, Sledujteto, FastShare, CZtor, Přehraj.to, Sosáč, Luna) — odkud stream je.
- **`Tit.: CZ`** — dostupné titulky (když je zdroje nemají, doplní se z [OpenSubtitles](Zdroje-a-nastaveni#titulky-z-opensubtitles)).
- **`×3`** — počet stejných kopií sloučených do jednoho řádku.

Klepnutím na stream se přehraje. Podrobně o dialogu viz [Výběr streamu](#výběr-streamu-v-dialogu).

### Filtr streamů

Nad seznamem je řádek **Filtr streamů (N)** — otevře dialog s výběrem podle kvality, jazyka zvuku, počtu kanálů (5.1 a víc), kodeku, titulků i zdroje. Nabízí vždy jen možnosti, které se v aktuálním seznamu skutečně vyskytují, s počtem v závorce. Když by zvolený filtr nenechal nic, doplněk to ohlásí a radši ukáže všechny streamy, než prázdný seznam.

### Když se nenajde nic (nebo se najde málo)

Dole v seznamu streamů (i když je prázdný) je tlačítko **Zkusit uvolněný fulltext (WebShare, HellSpy, Sledujteto, FastShare)** — spustí uvolněnější hledání, které najde i soubory s neobvyklým názvem, jaké běžný přísný filtr odmítne jako "podobný, ale jiný titul". Takové výsledky mají u sebe oranžovou značku **`?`** — je to neověřená shoda, posouzení názvu souboru nech na sobě. Víc v [Řešení problémů](Reseni-problemu).

## Pokračovat ve sledování a sledované seriály

- **Pokračovat ve sledování** v hlavním menu ukazuje rozkoukané filmy i další nezhlédnutý díl seriálů, které sleduješ.
- U seriálu jde zapnout **sledování** (ikona oka) — Kodi pak sám hlídá nové díly a v seznamu epizod označí `»` první nezhlédnutý díl navazující na poslední zhlédnutý.
- **Zapamatovaný stream u seriálu** — jakmile si u seriálu jednou vybereš konkrétní kombinaci zdroj/kvalita/jazyk, další díly se rovnou pustí stejně, bez ptaní (dokud u dílu ta kombinace chybí — pak se znovu zeptá).

## Stahování

Položka **Stáhnout** v kontextovém menu titulu (vybereš stream v dialogu) i u souboru z WebShare/HellSpy/CZtor/Přehraj.to stáhne soubor na pozadí do složky nastavené v [Stahování](Zdroje-a-nastaveni#stahování). Průběh stahování běží přes službu doplňku, takže nezávisí na tom, jestli zrovna prohlížíš menu doplňku. Přerušené stahování po výpadku nebo restartu naváže tam, kde skončilo.

## Trakt.tv a synchronizace mezi zařízeními

- Propojení s **Trakt.tv** (device code) umožňuje scrobble sledování a čtení historie/watchlistu.
- **Synchronizace** mezi víc Kodi (od 6.6.0) běží **bez Home Assistanta** — viz [Synchronizace mezi Kodi](#synchronizace-mezi-kodi) níž. Sdílí se zhlédnuto, rozkoukaná pozice, „Můj seznam“ a historie hledání; nastavení a přihlášení ke zdrojům volitelně. Podrobnosti a nastavení v [Zdroje a nastavení](Zdroje-a-nastaveni#synchronizace-mezi-kodi).
- **Označit jako zhlédnuté** z kontextového menu skinu funguje u filmů a dílů Nokturna a promítne se do Nokturna, Traktu i synchronizace.

## Synchronizace mezi Kodi

Máš Kodi na TV, v telefonu a v set-top boxu? Zhlédnuté díly, rozkoukanou pozici a „Můj seznam“ můžou sdílet **všechna dohromady**:

1. Na prvním Kodi: **Nastavení → Synchronizace**, zapni ji, jako středisko nech *Dashboard Nokturna* a zvol **Založit skupinu**. Ukáže se kód `NKT-XXXX-XXXX-XXXX-XXXX` — opiš ho.
2. Na dalších Kodi: stejné nastavení, **Připojit se ke skupině** a zadej kód.
3. Hotovo. Synchronizace běží na pozadí; ručně jde spustit přes **Synchronizovat teď** v menu.

Data jsou zašifrovaná klíčem z kódu skupiny a server je nepřečte. Home Assistant může být dalším členem skupiny — kód zadáš i v nastavení integrace.

## Otestovat zdroje a zkontrolovat aktualizace

V **Nastavení → Pokročilé** je tlačítko **Otestovat zdroje**, které ověří všechny zapnuté zdroje (i klíč TMDB) naráz a řekne, co konkrétně nefunguje — užitečné dřív, než čekat na prázdný seznam streamů u konkrétního titulu. Vedle je **Zkontrolovat aktualizace doplňků** — nová verze se nabídne hned, ne až při denní kontrole Kodi.

Pokračuj na [Řešení problémů](Reseni-problemu), pokud něco nefunguje podle očekávání.

# Nokturno – wiki

Návod k video doplňku **Nokturno** pro Kodi. Nokturno je především přehrávač **vlastního úložiště** – tvých souborů na NAS, v Nextcloudu nebo na serveru s WebDAV. Volitelně umí hledat filmy a seriály i u osmi vyhledávačů třetích stran, které si zapneš se svým účtem. Katalog, plakáty a popisy si doplněk skládá sám, takže funguje i bez jediného nastaveného zdroje.

## Stránky

- **[Instalace](Instalace)** – repozitář, aktualizace, beta verze, souhlas s podmínkami a průvodce prvním nastavením
- **[Vlastní úložiště](Vlastni-uloziste)** – tvoje soubory mezi streamy a v menu Moje úložiště; jak úložiště nastavit a pojmenovat soubory
- **[Zdroje a účty](Zdroje-a-ucty)** – co který volitelný zdroj dělá, co potřebuje a jak si ho zapnout (WebShare, Přehraj.to, Sosáč, HellSpy, Sledujteto, FastShare / Sdilej.cz, CZtor, Luna, OpenSubtitles, TMDB, Trakt.tv)
- **[Nastavení Luny krok za krokem](Nastaveni-Luny)** – Luna na TV boxu, počítači nebo v Home Assistantu, token a význam chybových hlášek
- **[Nastavení](Nastaveni)** – ostatní kategorie nastavení: přehrávání, výběr streamu, stahování, statistiky, pokročilé
- **[Používání](Pouzivani)** – hlavní menu, hledání, vlastní katalogy, výběr streamu v dialogu, Koncerty, TV program, stahování
- **[Hlídané](Hlidane)** – hlídání nových dílů a titulů, které zatím nikde nejsou
- **[Synchronizace a přenos](Synchronizace)** – zhlédnuté, Můj seznam a Hlídané na všech tvých Kodi, přenos nastavení do dalšího Kodi
- **[SyncWatch](SyncWatch)** – společné sledování jednoho filmu na víc zařízeních
- **[Řešení problémů](Reseni-problemu)** – rozcestník do [nápovědy Nokturna](https://matata86.github.io/nokturno-napoveda/)

## V kostce

Nokturno rozlišuje dvě věci, které se snadno pletou:

1. **Odkud je titul (metadata)** – název, plakát, popis, obsazení, katalogy Filmy a Seriály. O ně se stará **databáze filmů**: TMDB (s vlastním klíčem), Luna, veřejný katalog Sosáče a Cinemeta, v tomto pořadí. Každá další se zkusí, jen když předchozí nic nevrátila.
2. **Odkud se titul přehraje (stream)** – samotný video soubor. O ten se starají **zdroje streamů**: vlastní úložiště a volitelně WebShare, Přehraj.to, Sosáč, HellSpy, Sledujteto, FastShare, CZtor a Luna.

Katalog a hledání proto fungují **i bez jediného účtu**. K přehrání ale potřebuješ aspoň jeden zdroj streamů.

## Právní upozornění

Nokturno je především **přehrávač a správce vlastního úložiště** – obsahu, který si nahraješ a zpřístupníš (např. přes WebDAV). Vyhledávače třetích stran (WebShare, Sosáč, HellSpy, Sledujteto, FastShare, Přehraj.to, CZtor, Luna, OpenSubtitles) jsou jen volitelná doplňková služba. Doplněk sám žádný obsah nehostuje ani nešíří. Plný text je v doplňku (*Nastavení → Podmínky použití → Zobrazit podmínky*) a na <https://nokturno.stream/terms>.

## Pomoc

Návody k nejčastějším problémům jsou v **[nápovědě Nokturna](https://matata86.github.io/nokturno-napoveda/)**. Když nepomůže, zeptej se:

1. **[Facebooková skupina Nokturno](https://www.facebook.com/groups/nokturno)** – první místo, kde se ptát. Odpovídáme tam my i ostatní uživatelé.
2. [Fórum xbmc-kodi.cz](https://www.xbmc-kodi.cz/prispevek-nokturno-webshare-sosac-hellspy-sledujteto-a-vlastni-uloziste-%E2%80%93-kodi-i-stremio)
3. [GitHub Issues](https://github.com/matata86/plugin.video.nokturno/issues) – jen pro chyby v kódu doplňku, ne pro dotazy k nastavení.

Když něco nefunguje, pošli nám z doplňku log (*Nastavení → Pokročilé → Odeslat log Kodi*) a napiš do skupiny, co se stalo.

## Co je nového

Novinky každé verze ukazuje doplněk sám (položka **Novinky ve verzi** v hlavním menu, nebo *Informace o doplňku → Novinky*). Seznam vydání je v sekci [Releases](https://github.com/matata86/plugin.video.nokturno/releases).

## Odkazy

- Instalační adresa (přidat jako zdroj v Kodi): `https://nokturno.stream/repo/`
- Repozitář: <https://github.com/matata86/plugin.video.nokturno>
- Nokturno pro Home Assistant: <https://github.com/matata86/nokturno-ha>
- Nokturno pro Stremio (i Nuvio): <https://github.com/matata86/nokturno-stremio>

---

☕ **Podpoř projekt:** [Ko-fi](https://ko-fi.com/matata86) · [PayPal](https://paypal.me/matata86) · Bitcoin `bc1qhjwt8xxmuym0xsd50yfpvjph00386uz73gqwlc`

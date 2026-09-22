# Nokturno — wiki

Podrobný návod k video doplňku **Nokturno** pro Kodi. Doplněk je především přehrávač **vlastního úložiště** (WebDAV/NAS) a volitelně hledá filmy a seriály i napříč osmi doplňkovými zdroji streamů z internetu; k tomu si doplňuje vlastní databázi filmů/seriálů (katalog, popisy, plakáty), takže funguje i bez jediného nastaveného zdroje.

![Hlavní menu](images/hlavni-menu.png)

## Stránky

- **[Instalace](Instalace)** — jak doplněk dostat do Kodi, aktualizace, návrat na starší verzi
- **[Vlastní úložiště](Vlastni-uloziste)** — tvoje soubory z NAS, Nextcloudu nebo serveru (WebDAV) mezi streamy a v menu Moje úložiště; jak nastavit a pojmenovat soubory
- **[Zdroje a nastavení](Zdroje-a-nastaveni)** — vlastní úložiště a podrobně o volitelných WebShare, Sosáči, Luně, HellSpy, Sledujteto, FastShare, CZtoru, Přehraj.to, titulcích z OpenSubtitles a vlastní databázi (TMDB) — co který zdroj dělá, co potřebuje a jak si ho zapnout; nastavení z mobilu a přenos nastavení do dalšího Kodi
- **[Používání](Pouzivani)** — menu (Pro Tebe, Náhodný film, TV program, stav zdrojů), hledání, výběr streamu v dialogu, Přehrát z detailu filmu, podobné tituly, stahování, sledování seriálů, synchronizace mezi zařízeními (i bez Home Assistanta)
- **[Řešení problémů](Reseni-problemu)** — časté dotazy a jak si poradit, když něco nefunguje nebo doplněk nabídne špatný výsledek

## V kostce

Nokturno rozlišuje dvě různé věci, které se snadno pletou:

1. **Odkud je titul (metadata)** — název, plakát, popis, obsazení, katalog "Filmy"/"Seriály". O tohle se stará **databáze filmů**: TMDB (vlastní klíč) → Luna → veřejný katalog Sosáče → Cinemeta, v tomhle pořadí, každý se zkusí, jen když předchozí nic nevrátil.
2. **Odkud se titul přehraje (stream)** — samotný video soubor. O tohle se starají **zdroje streamů**: WebShare, Sosáč, Luna, HellSpy, Sledujteto, FastShare, CZtor a Přehraj.to (plus vlastní úložiště) — nezávisle na tom, který z nich poskytl metadata.

Díky tomu doplněk **funguje i bez jediného účtu** — katalog a hledání běží vždy (viz [Zdroje a nastavení](Zdroje-a-nastaveni)), skutečné přehrání ale samozřejmě potřebuje aspoň jeden zdroj streamů.

## Právní upozornění

Nokturno je především **přehrávač a správce vlastního úložiště** — obsah, který si sám nahraješ a zpřístupníš (např. přes WebDAV). Vyhledávače třetích stran (WebShare, Sosáč, HellSpy, Sledujteto, FastShare, Přehraj.to, CZtor, Luna, OpenSubtitles) jsou jen volitelná doplňková služba. Doplněk sám žádný obsah nehostuje. Plný text je v doplňku (*Nastavení → Info → Právní upozornění*) i na webu <https://nokturno.tailf0014.ts.net/terms>.

## Aktuální verze

Wiki popisuje řadu **6.x** (aktuálně 6.6). Co je v které verzi nové, je v Informacích o doplňku v Kodi (*Novinky*) a v sekci [Releases](https://github.com/matata86/plugin.video.nokturno/releases).

## Odkazy

- Repozitář: <https://github.com/matata86/plugin.video.nokturno>
- Instalační adresa (přidat jako zdroj v Kodi): `https://nokturno.tailf0014.ts.net/repo/`
- Protějšek pro Home Assistant: <https://github.com/matata86/nokturno-ha>
- Protějšek pro Stremio (i Nuvio): <https://github.com/matata86/nokturno-stremio>

---

☕ **Podpoř autora:** [Ko-fi](https://ko-fi.com/matata86) · [PayPal](https://paypal.me/matata86) · Bitcoin `bc1qhjwt8xxmuym0xsd50yfpvjph00386uz73gqwlc`

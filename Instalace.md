# Instalace

Doplněk běží na Kodi 20 Nexus a novějším, testováno na Kodi 21 Omega (Android TV, CoreELEC).

## 1. Povolit neznámé zdroje

**Nastavení → Systém → Doplňky → Neznámé zdroje** — zapnout. Bez toho Kodi odmítne nainstalovat cokoli mimo oficiální repozitář Kodi.

## 2. Doporučený způsob — přes repozitář (automatické aktualizace)

Přímo v Kodi, bez počítače nebo prohlížeče (funguje i na TV a set-top boxech bez klávesnice):

1. **Nastavení → Správce souborů → Přidat zdroj**, jako adresu zadej
   `https://nokturno.tailf0014.ts.net/repo/` a pojmenuj ji třeba `Nokturno`.
2. **Doplňky → Instalovat ze souboru ZIP → Nokturno → repository.nokturno → repository.nokturno.zip**.
3. **Doplňky → Instalovat z repozitáře → Nokturno repozitář → Video doplňky → Nokturno → Instalovat**.

Odtud už Kodi nové verze stahuje samo (podle nastavení aktualizací je buď rovnou nainstaluje, nebo jen nabídne). Kontrola nových verzí běží jednou denně; hned si ji vyžádáš přes místní nabídku (podržet/pravé tlačítko) na **Nokturno repozitář → Zkontrolovat aktualizace**.

Alternativa: ZIP repozitáře stáhnout v prohlížeči (`repository.nokturno.zip`) a přenést do zařízení s Kodi USB/sítí, pak pokračovat od kroku 2.

### Aktualizace hned, ne až za den

Kodi kontroluje repozitáře jednou denně. Když víš o nové verzi, **Nastavení doplňku → Pokročilé → Zkontrolovat aktualizace doplňků** vyžádá kontrolu okamžitě (totéž jako místní nabídka na repozitáři).

### Beta verze

Novinky dřív, ale můžou obsahovat chyby: **Doplňky → Instalovat z repozitáře → Nokturno repozitář → Repozitáře doplňků → Nokturno repozitář (beta) → Instalovat**. Kodi pak nabízí stabilní verze i bety a vždy nainstaluje tu nejnovější; po vydání stabilní verze se beta sama nahradí stabilní. Zpět jen na stabilní verze: beta repozitář odinstaluj a v Informacích o doplňku vyber poslední stabilní verzi.

## 3. Ruční instalace bez repozitáře (bez automatických aktualizací)

Stáhni konkrétní verzi `plugin.video.nokturno-x.y.z.zip` ze sekce [Releases](https://github.com/matata86/plugin.video.nokturno/releases), pak v Kodi **Doplňky → Instalovat ze souboru ZIP**. Nové verze si budeš muset stahovat a instalovat sám.

## Návrat na starší verzi

Místní nabídka (podržet/pravé tlačítko) na doplňku **Nokturno → Informace → Verze** — repozitář nabízí i historii předchozích vydání.

## Průvodce prvním nastavením

Hned po instalaci, při prvním otevření doplňku, se sám nabídne **průvodce nastavením** — série jednoduchých otázek (WebShare? Sosáč? Luna? HellSpy? Sledujteto? FastShare? TMDB klíč? změřit rychlost internetu? a je-li nainstalovaný TMDb Helper, i nastavit Nokturno jako přehrávač pro Přehrát v detailu filmu), na které stačí odpovídat ano/ne a případně vyplnit přihlašovací údaje. Kdykoli jde přeskočit tlačítkem **Přeskočit** hned na úvodní obrazovce.

Pokud doplněk aktualizuješ ze starší verze a máš už něco nastavené, průvodce se sám nenabídne (pozná to podle už zapnutého zdroje) — nebude tě tedy zbytečně obtěžovat. Kdykoli si ho ale můžeš pustit ručně: **Nastavení → Pokročilé → Průvodce nastavením**.

## Co dál

Po instalaci doplněk sám nabídne katalog a hledání i bez jakéhokoli nastavení (viz [Zdroje a nastavení](Zdroje-a-nastaveni) — sekce Vlastní databáze). Pro skutečné přehrání ale potřebuješ zapnout aspoň jeden zdroj streamů — pokračuj na [Zdroje a nastavení](Zdroje-a-nastaveni).

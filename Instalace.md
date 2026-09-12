# Instalace

Doplněk běží na Kodi 19+ (Python 3), testováno na Kodi 21 Omega a CoreELEC.

## 1. Povolit neznámé zdroje

**Nastavení → Systém → Doplňky → Neznámé zdroje** — zapnout. Bez toho Kodi odmítne nainstalovat cokoli mimo oficiální repozitář Kodi.

## 2. Doporučený způsob — přes repozitář (automatické aktualizace)

Přímo v Kodi, bez počítače nebo prohlížeče (funguje i na TV a set-top boxech bez klávesnice):

1. **Nastavení → Správce souborů → Přidat zdroj**, jako adresu zadej
   `https://nokturno.full-net.cz/repo/` a pojmenuj ji třeba `Nokturno`.
2. **Doplňky → Instalovat ze souboru ZIP → Nokturno → repository.nokturno → repository.nokturno.zip**.
3. **Doplňky → Instalovat z repozitáře → Nokturno repozitář → Video doplňky → Nokturno → Instalovat**.

Odtud už Kodi nové verze stahuje samo (podle nastavení aktualizací je buď rovnou nainstaluje, nebo jen nabídne). Kontrola nových verzí běží jednou denně; hned si ji vyžádáš přes místní nabídku (podržet/pravé tlačítko) na **Nokturno repozitář → Zkontrolovat aktualizace**.

Alternativa: ZIP repozitáře stáhnout v prohlížeči (`repository.nokturno.zip`) a přenést do zařízení s Kodi USB/sítí, pak pokračovat od kroku 2.

## 3. Ruční instalace bez repozitáře (bez automatických aktualizací)

Stáhni konkrétní verzi `plugin.video.nokturno-x.y.z.zip` ze sekce [Releases](https://github.com/matata86/plugin.video.nokturno/releases), pak v Kodi **Doplňky → Instalovat ze souboru ZIP**. Nové verze si budeš muset stahovat a instalovat sám.

## Návrat na starší verzi

Místní nabídka (podržet/pravé tlačítko) na doplňku **Nokturno → Informace → Verze** — repozitář nabízí i historii předchozích vydání.

## Co dál

Po instalaci doplněk sám nabídne katalog a hledání i bez jakéhokoli nastavení (viz [Zdroje a nastavení](Zdroje-a-nastaveni) — sekce Vlastní databáze). Pro skutečné přehrání ale potřebuješ zapnout aspoň jeden zdroj streamů — pokračuj na [Zdroje a nastavení](Zdroje-a-nastaveni).

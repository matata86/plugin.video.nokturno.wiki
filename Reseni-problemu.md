# Řešení problémů

Návody k nejčastějším problémům jsou v **[nápovědě Nokturna](https://matata86.github.io/nokturno-napoveda/)**. Tady najdeš odkaz ke každému problému. Když nic nepomůže, napiš do [facebookové skupiny Nokturno](https://www.facebook.com/groups/nokturno).

První pomoc: řádek nahoře v hlavním menu se jménem zdroje a problémem, třeba „Luna: server neodpovídá“ (ukáže se, jen když je co řešit), a *Nastavení → Pokročilé → Ověřit zdroje* (ve starších verzích Otestovat zdroje).

## V menu je řádek „Stav zdrojů“

Co která hláška znamená a jak zdroj zprovoznit: [V menu svítí „Stav zdrojů“](https://matata86.github.io/nokturno-napoveda/cs/stav-zdroju).

## Vyskočilo hlášení, že nějaký zdroj neodpověděl

Doplněk nefunkční zdroj přeskočí a nabídne streamy z ostatních. Co dělat dál: [V menu svítí „Stav zdrojů“](https://matata86.github.io/nokturno-napoveda/cs/stav-zdroju).

## Některý zdroj neodpovídá

Výpadek, špatné heslo nebo vypršelé předplatné: [V menu svítí „Stav zdrojů“](https://matata86.github.io/nokturno-napoveda/cs/stav-zdroju).

## Luna se nepřipojuje

Podle hlášky: [Luna: „server neodpovídá“](https://matata86.github.io/nokturno-napoveda/cs/luna-neodpovida) nebo [Luna: „běží, ale chybí token“](https://matata86.github.io/nokturno-napoveda/cs/luna-token). Celé nastavení je na stránce [Nastavení Luny krok za krokem](Nastaveni-Luny).

## WebShare/Streamuj hlásí problém s přihlášením

Jak opravit jméno, heslo nebo uložený hash: [Zdroj hlásí „nesedí jméno nebo heslo“](https://matata86.github.io/nokturno-napoveda/cs/prihlaseni).

## Nabídnutý stream je úplně jiný film/seriál, než jsem hledal

Proč se to stane a co s tím: [Nejde najít žádný film](https://matata86.github.io/nokturno-napoveda/cs/zadny-stream).

## Katalog "Filmy"/"Seriály" a hledání nefungují vůbec

Katalog funguje i bez jediného účtu, takže jde nejspíš o síť: [Nejde najít žádný film](https://matata86.github.io/nokturno-napoveda/cs/zadny-stream).

## Jednu nebo více položek se nepodařilo přehrát

Film se najde, ale nepustí se: [Film se najde, ale nejde přehrát](https://matata86.github.io/nokturno-napoveda/cs/nejde-prehrat).

## Streamy ze Sledujteto se ukážou, ale nejdou přehrát

Přehrávání ze Sledujteto potřebuje Premium: [Film se najde, ale nejde přehrát](https://matata86.github.io/nokturno-napoveda/cs/nejde-prehrat) a [Účet bez Premium, bez VIP, došel kredit](https://matata86.github.io/nokturno-napoveda/cs/premium-a-kredit).

## Streamy z FastShare nejdou přehrát nebo nemají zvuk

Kredit, účet ze Sdilej.cz a zvukové stopy: [Film se najde, ale nejde přehrát](https://matata86.github.io/nokturno-napoveda/cs/nejde-prehrat) a [Účet bez Premium, bez VIP, došel kredit](https://matata86.github.io/nokturno-napoveda/cs/premium-a-kredit).

## U streamu chybí jazyk zvuku, vidím jen `[EAC3 5.1]` bez kódu jazyka

Jazyk zvukové stopy se čte z hlavičky souboru. Když ho ten, kdo soubor nahrál, nevyplnil (typicky u originální anglické stopy), stopa se ukáže jen s počtem kanálů — nezahazuje se, často je to ta nejkvalitnější.

Streamy dál v seznamu, u kterých chybí údaje o zvuku, doplněk ještě nečetl. Kolik streamů se čte, nastavíš volbou *Zjišťovat zvuk ze souboru (kolik streamů)* v [Přehrávání](Nastaveni#přehrávání).

## Seznam streamů ukazuje jen název filmu pod sebou

Streamy se vybírají v dialogu na dva řádky, ne ve výpisu. Když ho skin kreslí oříznutě, uprav v *Nastavení → Výběr streamu* pořadí údajů, viz [Nastavení](Nastaveni#výběr-streamu).

## Popisy filmů/seriálů jsou jen anglicky

Titul popsala až poslední databáze v pořadí, Cinemeta, která umí jen anglicky. Přidej si zdarma vlastní [klíč TMDB](Zdroje-a-ucty#tmdb-api) — s ním budou popisy, žánry i herci česky.

## Genre/žánry vypadají divně nebo anglicky, i když je jinde všechno česky

Stejná příčina jako u anglických popisů: pomůže vlastní [klíč TMDB](Zdroje-a-ucty#tmdb-api). Starý uložený výsledek smaže *Nastavení → Pokročilé → Vymazat cache (katalogy, hledání, streamy)* (ve starších verzích Vymazat cache API).

## Přehrát v detailu filmu nic nepustí

Detail filmu ve skinech jako Arctic Fuse ukazuje doplněk **TMDb Helper**, který přehrává přes vlastní přehrávače. Jednou spusť *Nastavení → Pokročilé → Přidat Nokturno do TMDb Helperu (Přehrát v detailu filmu)* a potvrď Nokturno jako výchozí přehrávač. Viz [Používání](Pouzivani#přehrát-z-detailu-filmu-tmdb-helper).

## Z widgetu nebo TMDb Helperu vyskočil jen oznámení, ne dialog

Dialogy „zdroj neodpověděl“ a „hledat pod jiným názvem“ se ukážou jen po kliku ve výpisu Nokturna. Z widgetu, karty Home Assistantu a TMDb Helperu by dialog blokoval i vypínání Kodi, proto tam přijde jen oznámení.

## HellSpy: HTTP 429 — přeskočeno

HellSpy neodmítá jednotlivé dotazy, ale celou síť, ze které přicházejí — typicky VPN, mobilní data nebo sdílenou adresu poskytovatele. Doplněk ho pak 10 minut přeskočí, ostatní zdroje fungují dál. Čekání obvykle nepomůže: vypni VPN nebo zkus jinou síť.

## Přehraj.to: HTTP 429 nebo chybí výsledky

Bez účtu Přehraj.to omezuje počet dotazů z jedné adresy a ukazuje jen první stranu výsledků. Po odmítnuté odpovědi doplněk zdroj 10 minut přeskočí. S účtem Premium se omezení netýká, přibudou další strany výsledků a hraje se původní soubor. Některá hledání server vrací prázdná; doplněk zkouší víc variant názvu.

## CZtor: nejde spárovat nebo přehrát

Párování je v *Nastavení → Zdroje a účty → CZtor → Spárovat PINem* (PIN zadáš na `cztor.com/activate`), heslo se do doplňku nezadává. Po přenosu nastavení z jiného Kodi je potřeba spárovat znovu. Platnost předplatného ukáže **Stav účtu**.

## Titulky chybí nebo patří k jinému dílu

Doplněk zkouší titulky ze zdroje, z WebShare a pak z [OpenSubtitles](Zdroje-a-ucty#opensubtitles) (5 denně bez účtu, 20 s účtem). Titulky z WebShare se k dílu přiřadí, jen když číslo dílu sedí i v názvu souboru. Kdy se titulky zapnou, řídí volba *Titulky* v [Přehrávání](Nastaveni#přehrávání).

## Stahování se přerušilo

Stahování po výpadku sítě, restartu Kodi nebo vypnutí boxu naváže tam, kde skončilo; u položky s chybou dej v menu **Stažené** místní nabídku → **Zkusit znovu**. Do síťové složky (`smb://`) se nenavazuje, stahování začne znovu.

## Synchronizace mezi Kodi nefunguje

- **Tlačítka pro skupinu jsou šedá** — zkontroluj, že je synchronizace zapnutá a *Středisko synchronizace* je *Dashboard Nokturna*.
- **Skupina nepřijímá nová zařízení** — připojení je otevřené jen 30 minut. Na prvním Kodi zvol znovu **Založit skupinu / otevřít připojení**: u existující skupiny tím otevře připojení na dalších 30 minut, kód zůstane.
- Středisko musí být na všech zařízeních stejné. Kód má tvar `NKT-XXXX-XXXX-XXXX-XXXX`; písmena I, L, O a U v něm nejsou.
- Změna se projeví do několika minut. Hned ji pošle **Synchronizovat teď**.

Podrobně na stránce [Synchronizace a přenos](Synchronizace).

## Po aktualizaci se něco chová divně / staré chování přetrvává

Jak zjistit verzi a co udělat po aktualizaci: [Jak zjistit verzi a aktualizovat](https://matata86.github.io/nokturno-napoveda/cs/aktualizace).

## Chci novou verzi hned

Jak aktualizaci vynutit hned: [Jak zjistit verzi a aktualizovat](https://matata86.github.io/nokturno-napoveda/cs/aktualizace).

## Nic z tohohle nepomohlo — jak nahlásit chybu

Jak nám poslat log a najít ID instalace: [Jak poslat log](https://matata86.github.io/nokturno-napoveda/cs/poslat-log). Kam psát: [Kde hledat pomoc](https://matata86.github.io/nokturno-napoveda/cs/kde-hledat-pomoc).

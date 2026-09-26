# Řešení problémů

## Vyskočilo hlášení, že nějaký zdroj neodpověděl

To je záměr, ne chyba — doplněk hlídá, jestli se všechny zapnuté zdroje podařilo úspěšně dotázat, a pokud ne, řekne přesně který (např. "WebShare: přihlášení selhalo" nebo "Luna: server neodpovídá"). U hledání jde o blokující dialog s tlačítkem OK, ne o mizící upozornění, ať si toho určitě všimneš.

**Po potvrzení OK doplněk pokračuje normálně** — výsledky ze zbylých, funkčních zdrojů se zobrazí v seznamu beze změny. Nejčastější příčiny:

- vypršelé nebo změněné heslo k WebShare/Streamuj.tv,
- vypršelé VIP předplatné WebShare,
- Luna zrovna neběží nebo je nedostupná v síti,
- výpadek internetu nebo dočasný výpadek daného zdroje.

Zkontroluj příslušné přihlašovací údaje v [Zdroje a nastavení](Zdroje-a-nastaveni), případně použij tlačítko **Otestovat zdroje** (Nastavení → Pokročilé) pro rychlé ověření všech najednou.

## U streamu chybí jazyk zvuku, vidím jen `[EAC3 5.1]` bez kódu jazyka

Není to chyba doplňku. Jazyk zvukové stopy se čte přímo z hlavičky video souboru (přečte se jen malý úvodní kousek souboru, ne celý). Pokud nahrávač u dané stopy jazyk v souboru vůbec nevyplnil (typicky originální/anglická stopa), stopa se **nezahazuje** — zobrazí se aspoň s počtem kanálů, bez jazyka, protože jde často zrovna o tu nejkvalitnější stopu v souboru a bylo by škoda ji schovat.

Stejně tak úplně poslední položka v seznamu bez jakéhokoli údaje o zvuku/kvalitě může být soubor, na který se ještě nedostalo čtení hlavičky (limit najednou čtených souborů je v nastavení **Audio probe**) — ne že by u něj něco selhalo.

## Nabídnutý stream je úplně jiný film/seriál, než jsem hledal

Fulltextové zdroje (WebShare, HellSpy, Sledujteto, FastShare) hledají čistě podle slov v názvu souboru — nemají žádnou skutečnou databázi, která by věděla, "co ten soubor je". Doplněk si sám hlídá, aby název souboru odpovídal hledanému titulu (slova musí být v názvu souboru pohromadě, skoro na začátku), ale u titulů, jejichž název je zároveň běžnou frází (například český idiom, který mimochodem obsahuje stejná dvě slova jako hledaný film), se může výjimečně stát, že se přesto něco protáhne.

Pokud se ti tohle stane a chceš to nahlásit nebo prověřit, napiš na [Issues](https://github.com/matata86/plugin.video.nokturno/issues) přesný název hledaného titulu a název souboru, který se nabídl.

Naopak: pokud doplněk naopak **nic nenajde**, i když víš, že soubor na WebShare/HellSpy existuje, zkus tlačítko **Zkusit uvolněný fulltext (WebShare, HellSpy, Sledujteto, FastShare)** dole v seznamu streamů — pustí uvolněnější hledání a označí výsledky značkou `?` jako neověřené, ale rozhodně je uvidíš.

## Katalog "Filmy"/"Seriály" a hledání nefungují vůbec

To nastane jen tehdy, když je zapnutý výhradně jeden nefunkční zdroj a zároveň chybí vlastní TMDB klíč i internetové připojení. Za normálních okolností katalog a hledání fungují i úplně bez nastavení díky vlastní databázi (TMDB/Luna/Sosáč/Cinemeta — viz [Zdroje a nastavení](Zdroje-a-nastaveni)). Pokud i tak nic nefunguje, zkus tlačítko **Otestovat zdroje** v Nastavení → Pokročilé.

## Popisy filmů/seriálů jsou jen anglicky

Znamená to, že se dostal ke slovu poslední článek řetězce metadat — **Cinemeta** — protože ani TMDB klíč, ani Luna, ani veřejný katalog Sosáče titul neznaly (nebo nebyly nastavené). Řešení: přidej si zdarma vlastní [TMDB klíč](Zdroje-a-nastaveni#vlastní-databáze-filmů-a-seriálů-tmdb) — s ním budou popisy, žánry i obsazení česky, ať už máš Lunu, nebo ne.

## Genre/žánry vypadají divně nebo anglicky, i když je jinde všechno česky

Může se stát u titulů poskládaných ze Sosáče (ten dodá jen syrové/anglické tagy) — jakmile ale doplněk stejný titul najde i v lepším zdroji metadat (Luna/TMDB/Cinemeta), přepíše žánry tím lepším. Pokud přetrvává, zkus **Vymazat cache API** (viz níže) — může jít o starší uložený výsledek.

## Po aktualizaci se něco chová divně / staré chování přetrvává

Cache API (uložené odpovědi zdrojů) se **automaticky vymaže při každé aktualizaci verze doplňku** — nemělo by to tedy nastat. Pokud přesto ano, dá se vymazat i ručně: místní nabídka na doplňku → **Vymazat cache API**, nebo přímo v nastavení tlačítkem stejného názvu.

## WebShare/Streamuj hlásí problém s přihlášením

- U WebShare hesla lze použít buď obyčejné heslo, nebo 40znakový "salted hash" (stejný formát jako u WebShare doplňku pro Stremio) — obojí funguje.
- Zkontroluj **Stav předplatného WebShare** v nastavení — vypršené VIP předplatné streamování omezuje.
- Streamuj.tv (přehrávač Sosáče) je samostatný účet, ne totéž jako WebShare — ověř, že jsou vyplněné oba, pokud chceš mít oba zdroje funkční.

## Luna se nepřipojuje

Celý postup a význam všech hlášek (například „Luna běží, ale chybí token“) je na stránce **[Nastavení Luny krok za krokem](Nastaveni-Luny)**.

První pomoc: **Nastavení → Luna → Najít Lunu v síti** (najde server a vyplní adresu) a **Ověřit nastavení Luny** (řekne konkrétně, na čem to stojí — server neodpovídá, chybí token, token nepřijala, nebo v Luně není vyplněný účet WebShare). Nefunguje-li to, nabídne odeslání logu. Dřív hlásilo „Ověřit zdroje“ u Luny zeleně i neplatný token; teď se ptá rovnou na streamy.

- Ověř, že adresa serveru (`http://IP:7126`) odpovídá tomu, kde Luna doopravdy běží (typicky IP adresa Home Assistantu, ne Kodi zařízení).
- Adresa doplňku/token se získává na setup stránce Luny (`http://IP-Luny:7126/setup`) — zkopíruj **celou** vygenerovanou adresu (tvaru `.../e1.XXXX/manifest.json`), ne jen kus.
- Bez dosažitelné Luny se doplněk chová, jako by byl tenhle zdroj vypnutý — žádná chybová hláška, jen se přeskočí na další zdroj v pořadí.

## Přehrát v detailu filmu nic nepustí

- **Detail z TMDb Helperu** (Arctic Fuse a další skiny): TMDb Helper přehrává přes „playery". Jednou spusť **Nastavení doplňku → Pokročilé → Přidat Nokturno do TMDb Helperu** a potvrď Nokturno jako výchozí přehrávač. Viz [Používání](Pouzivani#přehrát-z-detailu-filmu-tmdb-helper-arctic-fuse).
- Ve výpisu Nokturna i ve widgetech Přehrát od 5.2.7 funguje a otevře dialog výběru streamu. Zrušení dialogu tlačítkem Zpět Kodi hlásí jako neúspěšné přehrání — to je jeho hláška, nejde ji potlačit.

## Seznam streamů ukazuje jen název filmu pod sebou

Opraveno ve verzi 4.0. Některá zobrazení skinu (např. *Seznam Flixart* v Arctic Fuse) kreslí v řádku název titulu místo popisku streamu; od 4.0 nese každý řádek jako název i popis streamu. Pokud je popisek oříznutý, přepni v seznamu streamů zobrazení na *Seznam základní* nebo *Seznam média* (skin si ho pro Nokturno zapamatuje).

## Jednu nebo více položek se nepodařilo přehrát

Hláška od Kodi znamená, že přehrání skončilo bez streamu — typicky zrušený výběr streamu, nebo stream, který zdroj zrovna nevydal. Zkus jiný stream ze seznamu; když se to opakuje u všech, ověř účty tlačítkem **Otestovat zdroje**.

## Chci novou verzi hned

**Nastavení doplňku → Pokročilé → Zkontrolovat aktualizace doplňků** — Kodi zkontroluje repozitáře okamžitě. Beta verze viz [Instalace](Instalace#beta-verze).

## Z widgetu nebo TMDb Helperu vyskočil jen oznámení, ne dialog

Dialog „zdroj neodpověděl“ a „hledat pod jiným názvem“ se ukáže jen po kliku ve výpisu Nokturna. Z widgetu, karty Home Assistantu a TMDb Helperu by dialog blokoval i vypínání Kodi, proto tam přijde jen oznámení.

## Nic z tohohle nepomohlo — jak nahlásit chybu

Nahlas to prosím na [Issues](https://github.com/matata86/plugin.video.nokturno/issues) — napiš verzi doplňku (Nastavení → Informace), co jsi zapnutý za zdroj/zdroje a přesně co se stalo.

Neočekávané chyby v kódu doplňku se navíc hlásí automaticky (hlášení o pádech, vypnutelné v Nastavení → Statistiky). K tomu je od verze 5.2.0 dobré poslat i **log** — v **Nastavení → Pokročilé** (úplně dole) je tlačítko **Odeslat log Kodi**. Po potvrzení pošle posledních ~500 KB souboru `kodi.log` na server, ať jde problém rozklíčovat i bez ručního hledání a posílání logu ručně přes Samba. Funguje i s vypnutými statistikami. Do issue napiš i **čas**, kdy jsi log odeslal (nebo kdy problém nastal) — usnadní to párování.

## Streamy ze Sledujteto se ukážou, ale nejdou přehrát

Přehrávání ze Sledujteto vyžaduje účet **Premium** — bez něj Sledujteto odkaz na soubor nevydá a doplněk ohlásí *Sledujteto: přehrávání vyžaduje Premium účet*. Jestli je Premium aktivní, ukáže *Nastavení → Pokročilé → Otestovat zdroje*. Když test hlásí chybu přihlášení, zkontroluj e-mail a heslo v kategorii *Sledujteto*.

## Streamy z FastShare nejdou přehrát nebo nemají zvuk

- **Na přehrání nestačí kredit** — doplněk ohlásí *FastShare: na soubor … nestačí kredit*. Dobij kredit, nebo vyber menší soubor. Zbývající kredit ukáže *Nastavení → Pokročilé → Otestovat zdroje*.
- **Chyba přihlášení** — zkontroluj jméno a heslo v kategorii *FastShare*. Hledání funguje i bez účtu, takže streamy se ukážou i se špatným heslem.
- **U streamů chybí kanály a kodek zvuku** — to je záměr u účtu na kredit: čtení hlavičky souboru by kredit ukrajovalo. Zvuk se zjišťuje jen s neomezeným stahováním, jinak je jazyk jen odhadem z názvu (`~CZ`).

## HellSpy: HTTP 429 — přeskočeno

HellSpy omezil tvoji adresu (typicky sdílená IP, mobilní síť). Doplněk ho po první takové chybě na **10 minut úplně přeskočí**, ať omezení neprodlužuje. Ostatní zdroje fungují dál; za chvíli to zkus znovu. Aktuální stav ukáže řádek **Stav zdrojů** v menu.

## Přehraj.to: HTTP 429 nebo chybí výsledky

Server Přehraj.to omezuje počet dotazů z jedné adresy (typicky sdílená IP nebo mobilní síť). Doplněk po první odmítnuté odpovědi zdroj na **10 minut přeskočí**; ostatní zdroje fungují dál. Od 7.0.2 se dotazuje po jednom s odstupem, takže omezení naráží mnohem méně. Bez účtu je vidět jen první strana výsledků — pro víc a pro původní soubor je potřeba účet s Premium (*Nastavení → Přehraj.to*). Některá hledání server vrací prázdná (vada jejich indexu); doplněk zkouší víc variant názvu.

## CZtor: nejde spárovat nebo přehrát

Párování jde přes **Nastavení → CZtor → Spárovat PINem** (PIN zadáš na `cztor.com/activate`); heslo se do doplňku nezadává. Po načtení nastavení z jiného Kodi je potřeba spárovat znovu, párování se nepřenáší. Platnost účtu ukáže *Stav účtu*.

## Titulky chybí nebo patří k jinému dílu

Doplněk zkouší titulky ze zdrojů a pak z [OpenSubtitles](Zdroje-a-nastaveni#titulky-z-opensubtitles) (5 za den bez účtu, 20 s vlastním). Od 5.2.34 se titulky z WebShare k dílu seriálu přiřadí jen tehdy, když číslo dílu sedí i v názvu souboru. Jazyk a pořadí se řídí preferencí v Přehrávání.

## Stahování se přerušilo

Od 6.2.3 naváže po výpadku sítě, restartu Kodi nebo vypnutí boxu tam, kde skončilo — u nedokončené položky dej **Zkusit znovu**. Hotové stahování jde v kontextovém menu **Smazat** (smaže soubor z disku).

## Synchronizace mezi Kodi nefunguje

- **Skupina nepřijímá nová zařízení** — otevři připojení na prvním Kodi (*Nastavení → Synchronizace*) a zkus to znovu.
- Zkontroluj, že je synchronizace **zapnutá přepínačem** (ne jen vyplněný kód) a že *Středisko synchronizace* je na obou zařízeních stejné.
- Kód má tvar `NKT-XXXX-XXXX-XXXX-XXXX` (čtyři čtveřice); písmena I, L, O a U v něm nejsou.
- Změna se projeví do několika minut, ne okamžitě; ručně **Synchronizovat teď** v menu.

## V menu je řádek „Stav zdrojů“

To je záměr — ukáže se jen když je co řešit (končící předplatné, Luna neodpovídá, HellSpy odmítá dotazy, účet bez Premium). Klik vede rovnou tam, kde se to spraví.

Na mobilu s Androidem může stav chvíli hlásit „neodpovídá“ ze zařízení, které bylo na pozadí bez sítě — po otevření menu se sám obnoví (od 6.6.2); tlačítko **Otestovat zdroje** ho přepíše hned.

## Některý zdroj neodpovídá

Když jeden zdroj selže (vypnutý server Luny, výpadek WebShare, špatné heslo), doplněk ho přeskočí, ukáže upozornění typu *Luna neodpovídá — přeskočeno* a nabídne streamy z ostatních zdrojů.


# Zálohy a nouzový výdej z online dat

Pro správce při nouzovém převzetí výdeje. Ověřeno staticky podle zdrojové verze 227; úplnost konkrétní serverové zálohy nebyla ověřena.

## Nejdříve důsledky

Aplikace před vstupem do **Zálohy** upozorňuje na nevratné smazání místních dat a ztrátu možnosti běžně odbavovat zákazníky z dosavadní místní evidence. Samotné nahrazení dat provádí po výběru zařízení a úspěšném načtení zálohy. Už vstup do této části proto považujte za nouzový postup, nikoli za bezpečný prohlížeč historie.

Použijte připravené náhradní zařízení bez vlastní rozpracované šatny a postup dohodnutý s vedoucím. Online záloha zahrnuje jen data, která se skutečně odeslala. Nemusí zachycovat poslední operace před výpadkem.

## Načtení zálohy

1. Připojte náhradní zařízení k internetu a použijte správný účet.
2. Na úvodní obrazovce otevřete **Zálohy**.
3. Přečtěte upozornění na ztrátu místních dat. Pokud na tomto zařízení potřebujete zachovat živou evidenci, zvolte **Zrušit**.
4. V přehledu zařízení zkontrolujte název a **Poslední aktualizace**. Nespoléhejte jen na podobný název terminálu.
5. Vyberte správné zdrojové zařízení. Aplikace stáhne jeho dostupnou zálohu a při úspěchu přejde do výdeje v režimu zálohy.
6. Než začnete vydávat věci, porovnejte několik známých karet a pozic se skutečným stavem. Zvlášť prověřte transakce po uvedeném čase aktualizace.

Pokud aplikace hlásí, že nebylo odesláno žádné účtovací období nebo že zálohu nelze uložit, obnova není dokončená. Nepokračujte s předpokladem, že máte správná data.

## Skupiny a opakovaně použité karty

Ve 227 jsou opravy obnovení skupinových karet, zavazadel a výběru novějšího účtu opakovaně použité karty. To však neopraví údaje, které server již uložil neúplně. Při kontrole zdrojů bylo doloženo známé zkrácení společného zápisu skupinových karet na serveru na 50 znaků. Skupina s delšími kódy tak může mít v záloze neúplné údaje.

Proto před nouzovým výdejem ověřte každou dostupnou kartu skupiny i zavazadla. Chybějící kartu nenahrazujte odhadem vazby k jiné osobě. Úplná obnova všech skupin není tímto návodem garantována.

## Ukončení nouzového režimu

Nepřepínejte mezi zálohou a běžným provozem pokusně. Návrat přes úvodní ON/OFF v režimu zálohy spouští odstranění importovaných dat. Postup návratu, vypořádání výdejů a opětovné zahájení běžné směny musí řídit správce. Obnova není obousměrná synchronizace dvou pokladen.

Související: [historie bez obnovy](10-uzaverka-a-historie.md), [výdej](06-vydej.md), [online data](11-propojeni-a-online-data.md).

[Zpět na rozcestník](README.md)

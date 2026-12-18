# e-šatna 227 a 225 – verze a dostupnost postupů

Kontrola 18. 12. 2026. Hlavní návod popisuje zdrojovou 227. Standardní 225 byla porovnána podle zdrojů při zvýšení na 225 (0aa1e0cd) a historie změn do 227. Zákaznická sestavení stejného čísla mohou obsahovat další změny; číslo samo nepotvrzuje jejich přesný obsah.

| Oblast | Srovnávaná standardní 225 | Zdrojová 227 |
|---|---|---|
| Základní příjem položka → karta | Ano | Ano |
| Výdej nejvýše čtyř karet | Ano | Ano |
| Obecný libovolný částečný výdej jedné běžné karty | Není aktivní obecný výběrový režim | Není aktivní obecný výběrový režim |
| Skupina na jedné řádkové pozici podržením | Tento dialog chybí | 1–4 bundy, 0–4 zavazadla, karta pro každou bundu |
| Výběr skupinových zavazadel | Tento skupinový tok chybí | Ano; s poslední bundou všechna zbývající zavazadla |
| GP tom / KB Tap on Mobile | Poskytovatelé jsou ve zdrojích | Poskytovatelé jsou ve zdrojích |
| Rychlé odbavení | Přepínač je ve zdrojích; viditelnost Odchodu se v následných změnách upravovala | Odchod skrytý při rychlém odbavení |
| LAN protokol | Verze 1 | Verze 2; nesoulad je odmítnut |
| Nativní tisk NB80 a nový panel stavu | Není součástí tohoto standardního základu | Je součástí zdrojů |
| Volba měny | Položka v nastavení existuje | Skrytá, výchozí CZK |
| Uzávěrka a CSV historie | Ano | Ano |
| Obnova skupinových karet | Nový skupinový formát není součástí tohoto základu | Doplněna včetně oprav; zůstává omezení úplnosti serverových dat |

## Více bund na jednu pozici: 227 oproti 225

Ve **verzi 227** podržte volnou pozici v řádkovém menu, vyberte 1–4 bundy a načtěte vlastní kartu pro každou bundu. [Podrobný postup „Jak uložit více bund na jednu pozici“](05-skupiny.md). Dostupnost tohoto dialogu je ověřena ve zdrojovém kódu 227. Ve srovnávaném standardním základu **225** tento dialog chybí; u speciálního sestavení se řiďte jeho konkrétními vlastnostmi.

## Co znamená „ověřeno podle zdrojů“

Potvrzuje existenci a logiku funkce v prohlédnutém kódu. Nepotvrzuje instalaci u zákazníka ani fyzický test tiskárny, platební služby nebo serveru. Standardní 226 není v tomto vydání samostatně kompletně zdokumentovaná; nelze jí automaticky přisoudit všechny změny 227.

Speciální 225-HANDY-NB80 sestavení mají vlastní vývojovou historii. Jejich tisk a skupinové funkce se nesmějí zaměňovat s vlastnostmi standardní 225. Pokud zákazník hlásí 225, zeptejte se na celý název a na podobu obrazovky.

[Zpět na rozcestník](README.md)

# Rozsah kontroly tohoto vydání

Stav 18. 12. 2026: sepsáno 15 kapitol, rozcestník a přehled verzí. Jde o dokončený textový podklad kroku 2 se statickou kontrolou, nikoli o certifikaci celého provozu.

## Provedeno

- Kontrola pojmenování podle českých textů a skutečného zapojení obrazovek 227.
- Kontrola příjmu, skupinového dialogu, výdeje, platebních výsledků, tisku, uzávěrky, historie a importu.
- Cílené srovnání standardní 225 a 227; oddělení speciálních sestavení.
- Kontrola místních odkazů a obsahu balíčku. Soukromý zdrojový kód, databáze a přístupové údaje nejsou součástí nápovědy.

## Provozní ověření, která zůstávají otevřená

| Scénář | Co musí ověřit zkouška | Stav |
|---|---|---|
| Reálný terminál a čtečka | Viditelnost a ovládání na konkrétním modelu včetně kamery a hlasu | Neprovedeno |
| Skupina 3 bund a 2 zavazadel | Postupný výdej, výběr zavazadel, uvolnění pozice | Logika zkontrolována, fyzická zkouška neprovedena |
| Platby GP tom / KB | Úspěch, zamítnutí, zrušení a návrat na konkrétním zařízení | Integrace přečtena, skutečné transakce neprovedeny |
| Tisk 227 | Čitelnost a stav při papíru, krytu, opakování tisku | Zdrojově ověřeno, tisk neproveden |
| LAN 227 ↔ 227 | Výdej, skupiny, ztracená odpověď a uvolnění pozice | Protokol ověřen, síťová zkouška neprovedena |
| Uzávěrka se zbývajícími věcmi | Dopad na evidenci a následný výdej | Důsledky v kódu popsány; nepovažovat za ověřený provozní postup |
| CSV | Otevření a další předání v zákazníkově aplikaci | Mechanismus ověřen, konkrétní prohlížeč nezkoušen |
| Online záloha | Aktuálnost dat, dlouhé kódy skupin, znovupoužité karty | Známá omezení popsána, serverový test neproveden |
| EET | Použitelnost konkrétního produkčního vydání a služeb | Nepotvrzeno, jen technická orientace |

Zkoušky s příjmem, platbami, uzávěrkou a obnovou provádějte na vyhrazených testovacích datech a zařízení. Chybějící provozní ověření nesmí být při odpovědi zákazníkovi prezentováno jako hotové.

Webová administrace nebyla předmětem této etapy. Refundace dokončené platby a oprava dokončeného účtu nemají v prohlédnutém běžném rozhraní ověřený univerzální postup.

[Zpět na rozcestník](README.md)

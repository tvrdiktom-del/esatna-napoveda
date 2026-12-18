# Propojení zařízení a online data

Pro správce a obsluhu LAN výdeje. Podle zdrojové verze 227; srovnávaná 225 používá jinou verzi LAN protokolu. Skutečná síť provozovny nebyla při přípravě návodu zkoušena.

## Místní propojení LAN

Hlavní zařízení drží evidenci a provádí zápisy výdeje. Připojené zařízení se na ni dotazuje přes místní síť. To je jiná funkce než odesílání účtů na internet.

1. Připojte oba terminály do stejné vzájemně dostupné místní sítě.
2. V **Nastavení → Systém** povolte **Síťové propojení**.
3. Na hlavním terminálu zvolte **Hlavní pokladna** a zkontrolujte jeho zobrazenou IP adresu a port.
4. Na výdejním terminálu zvolte **Mobilní zařízení** a vyplňte IP adresu a port hlavního terminálu.
5. Použijte **Připojit** a ověřte stav spojení.
6. Před ostrým provozem ověřte na testovacích datech načtení karty i potvrzení výdeje a uvolnění pozice na hlavním zařízení.

Samotná ikona připojení k Wi-Fi nedokládá, že se terminály navzájem vidí. Adresa hlavního terminálu se může po změně sítě změnit.

## Kompatibilita 225 a 227

Srovnávaná standardní 225 používá protokol 1, zatímco 227 používá protokol 2 pro skupinové údaje. Ve 227 se při odlišné verzi protokolu vrací nekompatibilita. Pro propojení těchto zařízení proto nepočítejte s libovolnou kombinací verzí; správce musí sjednotit kompatibilní sestavení na obou koncích.

Při nekompatibilitě nepomůže jen opakované připojování. Při nedostupnosti naopak nejprve zkontrolujte hlavní zařízení, síť, IP adresu a port.

## Internet a online záznamy

Aplikace odesílá účty a uzávěrky do online evidence a při neúspěchu používá úlohy pro opakované odeslání. Lokální potvrzení operace samo nedokládá, že již existuje aktuální online záloha.

Po výpadku obnovte připojení a ověřte stáří dostupných online dat. Neodinstalovávejte aplikaci a nemažte její data kvůli problému synchronizace. Internet potřebují také služby jako přihlášení, ověření licence, stažení aktualizace a načtení online zálohy; konkrétní platební aplikace má vlastní požadavky.

Tento návod nepokrývá správu webové administrace ani neslibuje neomezený provoz bez internetu. Při nejasném výsledku LAN výdeje postupujte podle [výdeje](06-vydej.md) a neopakujte jiné operace naslepo.

Související: [zálohy](12-zalohy-a-obnova.md), [aktualizace](13-aktualizace.md).

[Zpět na rozcestník](README.md)

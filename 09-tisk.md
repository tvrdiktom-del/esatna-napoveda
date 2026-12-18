# Tisk účtenky, připojení a chyby tiskárny

Pro obsluhu a správce. Ověřeno podle zdrojového toku 227. Podpora vestavěné tiskárny NB80 a její stavový panel jsou změny proti srovnávané standardní 225. Fyzický tisk 227 je nutné ověřit na používaném zařízení.

## Nastavení dokladů

V **Nastavení → Účtenka a tisk** zkontrolujte provozovnu, společnost, adresu, IČO a přepínače jejich zobrazení. Pokud používáte logo, vyberte obrázek; aplikace omezuje stranu obrázku na 255 pixelů a větší obrázek zmenší. Nastavení se ukládá při opuštění obrazovky.

## Jak vytisknout účtenku

1. Dokončete příjem a případnou slevu; vyřešte platbu.
2. Na hlavní provozní obrazovce použijte tlačítko s ikonou účtenky pro poslední transakci.
3. Zkontrolujte, že jde o požadovaného zákazníka. Tlačítko poslední transakce nepoužívejte pro starší účet po obsloužení dalších zákazníků.
4. Zkontrolujte skutečný papír: čitelnost, položky a částku.

Hlášení o potvrzení příjmu ve 227 není automatický tisk účtenky. Při hlášení **Zatím nebyla provedena žádná transakce** není k dispozici účet pro tuto tiskovou akci.

Samostatné historické texty „Kopie“, „Vrácenka“ nebo „Tisknout šatní lístek“ ve zdrojích nedokládají, že jsou všechny tyto volby dostupné v aktuálním provozním menu. Tento návod proto neslibuje neověřenou cestu k dotisku libovolného starého lístku. Pro starší konkrétní doklad použijte podporu; uzávěrku lze znovu vytisknout z historie.

## Vestavěná a externí tiskárna

Vestavěnou tiskárnu NB80 není třeba párovat jako externí Bluetooth zařízení. V **Účtenka a tisk** zkontrolujte stav tiskárny. Aktuální panel nemá samostatné tlačítko testovacího tisku.

Pokud vaše sestavení používá externí Bluetooth tiskárnu a nabízí **Připojit tiskárnu**, zapněte tiskárnu a Bluetooth, vyhledejte správné zařízení a připojte je. Přesné párování, podporovaný model a dostupnost této nabídky jsou závislé na zařízení a nejsou fyzicky ověřené pro všechny varianty 227.

Tisk uzávěrky je ve zdrojové 227 připraven pro větve NB80 a PT. Podporu tisku uzávěrky na jiné externí tiskárně z tohoto kódu nelze potvrdit; ověřte konkrétní sestavení a model před provozem.

## Význam stavů

- **Připravena k tisku:** tiskárna hlásí připravenost, nikoli již vytištěný doklad.
- **Tisk odeslán, zkontrolujte vytištěný lístek:** ověřte papír; odeslání není důkaz dokončení tisku.
- **Došel papír / otevřený kryt:** doplňte papír nebo zavřete kryt, poté ověřte stav.
- **Přehřátá / baterie je na tisk příliš vybitá:** nechte tiskárnu vychladnout nebo nabijte zařízení.
- **Fronta tisku je plná:** vyčkejte; nezadávejte další opakované tisky.
- **Tisk nebyl dokončen:** před opakováním zkontrolujte, zda nevznikl celý nebo částečný lístek.
- **Tisková služba není kompatibilní / nebyla nalezena tiskárna:** připravte model a verzi pro podporu; samotné zapnutí Bluetooth to nemusí řešit.

Chyba tisku sama neruší účet ani platbu. Nevytvářejte znovu příjem jen kvůli chybějícímu papíru.

Související: [uzávěrka](10-uzaverka-a-historie.md), [potíže](14-reseni-potizi.md).

[Zpět na rozcestník](README.md)

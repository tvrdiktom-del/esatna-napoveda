# Nastavení provozu, cen a pozic

Pro správce před zahájením provozu. Ověřeno podle zdrojové verze 227. Do chráněného nastavení použijte administrační heslo přidělené provozovnou.

## Cena bundy a zavazadla

1. Otevřete **Nastavení → Položky a ceny**.
2. Vyberte **Bunda** nebo **Zavazadlo**.
3. Zkontrolujte daňové pole a zvolte cenovou kategorii. Zadejte cenu pro vybranou kategorii; základní kategorii nezaměňte za slevovou.
4. Potvrďte dialog. Stejně nastavte druhou položku.
5. Dialog znovu otevřete a zkontrolujte uložené hodnoty.

Výsledek: aplikace má definovanou položku i cenu. Zprávy **Bunda není definovaná** a **Zavazadlo není definované** řešte tímto nastavením. Daňové údaje vyplňuje správce podle podkladů provozovny; tento návod neurčuje správnou sazbu.

Ve zdrojové verzi 227 je volba měny skrytá a aplikace používá výchozí CZK. Návod proto neodkazuje na neexistující tlačítko změny měny.

## Kapacita řádkového menu

1. Se zvoleným **Řádkovým menu** otevřete **Nastavení → Kapacita šatny**.
2. Vyberte pole kapacity šatny a zadejte počet pozic odpovídající skutečnému uspořádání.
3. Vyplňte kapacitu zavazadel.
4. Potvrďte tlačítkem OK a po návratu zkontrolujte nabídku pozic.

V tomto menu je kapacita šatny počtem pozic; skupina ve 227 může na jedné pozici obsahovat více bund. Úprava kapacity nesmí být náhradou výdeje již uložených věcí. Položka Kapacita šatny se v aktuálním nastavení zobrazuje pro řádkové menu; jiným režimům nepodsouvejte stejnou cestu.

## Blokované pozice

1. Otevřete **Nastavení → Systém → Blokované pozice → Upravit**.
2. Ve formuláři vyberte typ **Šatna** nebo **Zavazadlo**.
3. Pro jednu pozici vyplňte **Od**; pro souvislý rozsah vyplňte také **Do**.
4. Použijte **Přidat** a zkontrolujte seznam.

Začátek musí být alespoň 1, konec nesmí předcházet začátku a rozsahy se nesmějí překrývat. Aplikace může odmítnout rozsah přesahující povolené maximum. Blokace brání přidělování pozic novým věcem; neoznačuje existující věci jako vydané.

## Údaje provozovny a přístup obsluhy

V **Nastavení → Účtenka a tisk** vyplňte název provozovny, společnost, adresu, IČO a případný komentář. U polí zkontrolujte také přepínač zobrazování na dokladu. Uložení probíhá při opuštění této obrazovky.

V **Nastavení → Systém** lze nastavit **Heslo pro obsluhu**, které aplikace kontroluje při vstupu do uzávěrky. Nejde o totéž heslo jako přihlášení uživatelského účtu nebo administrační heslo.

Související: [slevy a obchod](08-slevy-a-prodej.md), [tisk](09-tisk.md), [režimy](02-rezimy-a-orientace.md).

[Zpět na rozcestník](README.md)

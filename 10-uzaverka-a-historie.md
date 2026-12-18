# Uzávěrka, historie a export CSV

Pro odpovědnou obsluhu. Potvrzovací tok a účinky ověřeny ve zdrojích 227; základní uzavření období a historie také ve 225. Chování s nevyzvednutými věcmi nebylo fyzicky odzkoušeno.

## Před uzávěrkou

Dokončete příjmy i nejasné platby a zkontrolujte skutečné věci v šatně. Uzávěrka je nevratné uzavření účtovacího období, založení nového období a reset číslování a obsazení řádkových pozic. Není to pouze tisk průběžného součtu.

Pokud jsou v šatně nevyzvednuté věci, uzávěrku bez vyřešení jejich evidence s vedoucím nepotvrzujte. Návod neslibuje bezpečné pokračování běžného výdeje starých věcí po resetu pozic.

## Provedení uzávěrky

1. Na provozní obrazovce vyberte **Uzávěrka**.
2. Pokud je nastavené heslo pro obsluhu, zadejte je.
3. Na otázku **Provést uzávěrku?** zvolte **Ano**, chcete-li pokračovat ke kontrole.
4. Přečtěte seznam **Položky v šatně**. Počkejte na jeho načtení. Prázdná šatna je označena **Šatna je prázdná**.
5. Přečtěte upozornění **Uzavření tržby je nevratný proces. Opravdu chcete pokračovat?**
6. Pokud seznam nebo stav nesouhlasí, zvolte **Ne**. Jestliže je období připravené k uzavření, potvrďte **Ano**.
7. Zkontrolujte výsledek a tisk uzávěrky. Při chybě papíru ověřte uzavřené období v historii; neprovádějte další uzávěrku jen kvůli dotisku.

Výsledek: předchozí období je uzavřené a další provoz zapisuje do nového. Aplikace zároveň naplánuje odeslání uzávěrky do online evidence; okamžité dokončení odeslání závisí na spojení.

## Historie a opakovaný tisk

1. Otevřete **Nastavení → Historie transakcí**.
2. Najděte správné období podle času a částek. Přehled rozlišuje celkem, hotově a kartou.
3. Klepnutím na období otevřete účty a poté jejich detail.
4. Pro opakovaný tisk souhrnu použijte u požadovaného období **Tisk uzávěrky**.

Opakovaný tisk z historie nezakládá nové účtovací období. Celková tržba není nutně shodná s hotovostí v pokladně; porovnávejte hotovostní část a skutečně potvrzené karetní platby.

## Export CSV

1. U správného období v historii zvolte **Export CSV**.
2. Aplikace vytvoří soubor a požádá Android o jeho otevření v aplikaci podporující CSV.
3. Ověřte obsah v otevřené aplikaci. Další uložení či odeslání závisí na této aplikaci.

Export sám automaticky neposílá e-mail a nezaručuje nabídku sdílení. Při hlášení **Není nainstalovaná žádná aplikace pro otevření CSV souboru** zajistí správce vhodný prohlížeč. Při **Nepodařilo se vygenerovat CSV soubor** zaznamenejte období a verzi pro podporu.

Související: [platby](07-platby-a-opravy.md), [online data](11-propojeni-a-online-data.md).

[Zpět na rozcestník](README.md)

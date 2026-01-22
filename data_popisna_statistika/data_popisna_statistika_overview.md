# Data a popisna statistika

## Uvod a motivace
Popisna statistika je zakladni jazyk pro praci s daty. Umoznuje shrnout velke mnozstvi hodnot do prehlednych ukazatelu a rychle zjistit, co data rikaji. V praxi se setkame s tabulkami prodeju, logy ze systemu, mericimi protokoly nebo odpovedmi z dotazniku. Bez popisu by byly tyto soubory jen chaos. Popisna statistika nam proto pomaha videt typickou hodnotu, rozptyl a vztahy mezi velicinami. Jde o prvni krok pred modelovanim nebo testovanim hypotez. Prakticka poznamka: U zkouzky zduvodni, ze bez popisu dat nevis, zda data vubec davaji smysl a co z nich lze vyvodit.

## Data, jednotka a promenna
Data jsou zaznamy o realnem svete. Kazdy radek v tabulce popisuje jednotku pozorovani, napr. studenta, produkt nebo transakci. Sloupec pak odpovida promenne, tedy vlastnosti, ktera se meri. Pozorovani je konkretni hodnota promenne u jednotky. Napriklad promenna je "vek" a pozorovani je "21". Toto rozliseni je dulezite, protoze statistiky pocitame z pozorovani, ale interpretujeme je na urovni jednotek. Bez jasne definice jednotky se popisna statistika snadno stane zavadnejsi. Prakticka poznamka: Vysvetli, ze pred kazdym vypoctem je nutne rici, co je jednotka a co je promenna.

## Typy dat a merici skaly
Ne vsechna data se chovaji stejne. Kvalitativni data popisuji kategorie, kvantitativni data popisuji cisla. Kvalitativni data delime na nominalni (bez poradi) a ordinalni (s poradi). Kvantitativni data mohou byt intervalova nebo pomerova. Intervalova data maji smysluplne rozdily, ale nulovy bod je arbitrarni, pomerova data maji nultou hodnotu s realnym vyznamem. Tyto skaly urcuji, ktere statistiky smime pouzit. Prumer dava smysl u intervalovych a pomerovych dat, median je vhodny i pro ordinalni data, a u nominalnich dat mluvime hlavne o cetnostech a modusu. Prakticka poznamka: Uved, ze prumer nelze pocitat z kategorii, ale modus ano.

## Zakladni soubor a vyberovy soubor
Zakladni soubor je celek, o kterem chceme vyvozovat zavery. Vyberovy soubor je cast, kterou skutecne pozorujeme. V realnych situacich zpravidla nemame data o celku, a proto musime vychazet z vyberu. O to vice zalezi na reprezentativnosti. Pokud vyber nereprezentuje zakladni soubor, budou i popisne statistiky zkreslene. Napriklad kdyz zkoumame prumerny vek obyvatel, ale vybereme jen studenty, vysledek nebude realisticky. Prakticka poznamka: Vysvetli rozdil mezi zakladnim a vyberovym souborem na jednoduchem prikladu populace a vzorku.

## Zpusoby vyberu a zdroje zkresleni
Vyber muze byt nahodny, stratifikovany, systematicky nebo zamerne vybrany. Nahodny vyber je nejcistsi, ale v praxi je obtizny. Stratifikovany vyber zajisti zastoupeni podskupin, systematicky vyber je jednoduchy, ale muze zachytit periodu. Zamerne vybery jsou rychle, ale casto zavadeji systematicke zkresleni. Zkresleni muze vzniknout i neodpovedi (non-response), merici chybou nebo chybami pri zapisu. Popisna statistika se s tim musi vyrovnat a priznat omezeni. Prakticka poznamka: Uved, ze sebelepsi prumer je bezcenny, pokud vyber neni reprezentativni.

## Prace s daty a jejich cisteni
Pred vypoctem statistik je potreba data zkontrolovat. Chyby vznikaji pri sberu, prenosu nebo rucnim zadavani. Cisteni zahrnuje detekci a opravu chyb, odstraneni duplicit a kontrolu chybejicich hodnot. Odlehle hodnoty jsou dalsi problem, protoze mohou posunout prumer. Nekdy je odstranime, jindy je nechame, ale musime vedet proc. Cisteni neni jen technicky krok, ale rozhodnuti, ktera ovlivni vysledky. Prakticka poznamka: Zdrazni, ze kvalita dat urcuje kvalitu cele analyzy.

## Organizace a struktura dat
Data se obvykle ukladaji do tabulek, kde radky odpovidaji jednotkam a sloupce promenym. Tento format umoznuje vypocet statistik i vizualizaci. Dulezite je jednotne kodovani, spravne typy dat a jasne nazvy promennych. U slozitejsich datasetu musime spojovat tabulky podle klice, a tim se zvysuje riziko chyb. I popisna statistika tedy vyzaduje spravnou datovou strukturu. Prakticka poznamka: Zmin, ze spatne slouceni tabulek muze zmenit pocty jednotek a tim zkazit statistiky.

## Rozdeleni cetnosti pro numericka data
Rozdeleni cetnosti ukazuje, jak casto se hodnoty vyskytuji. Nejdrive vytvarime absolutni cetnosti a nasledne relativni cetnosti, ktere jsou vhodne pro srovnani mezi soubory. Histogram je nejpouzivanejsi graf, ktery deli data do trid a zobrazuje jejich cetnosti. Z histogramu pozname symetrii, skosenost nebo vice vrcholu. Rozdeleni cetnosti je zakladni obraz dat, bez ktereho nema smysl pocitat slozitejsi ukazatele. Prakticka poznamka: Uved, ze histogram je rychla kontrola, zda data vypadaji prirozene nebo maji anomalii.

## Rozdeleni cetnosti u kategorii
U kvalitativnich dat nema smysl delit hodnoty do trid jako u histogramu. Misto toho tvorime tabulky cetnosti a pouzivame sloupcove grafy. Dulezite je pracovat s relativnimi cetnostmi, protoze umoznuji srovnani mezi soubory ruzne velikosti. Pokud je kategorii mnoho, je vhodne je seradit nebo seskupit do "ostatnich". U ordinalnich kategorii muzeme pouzit kumulativni cetnosti, protoze poradi ma smysl. Prakticka poznamka: Zdrazni, ze u kategorii je nejdulezitejsi podil, ne absolutni pocet.

## Kumulativni rozdeleni a percentily
Kumulativni cetnost ukazuje, kolik hodnot lezi pod urcitou hranici. Je to uzitecne pro vypocet percentilu, ktere rozdeluji data na casti stejne velikosti. Napriklad 90. percentil rika, ze 90 % hodnot je mensich nebo rovnych dane hodnote. Percentily se casto pouzivaji v praxi, napr. pri hodnoceni vykonu nebo rizika. Kumulativni rozdeleni je take zaklad pro odhad medianu a kvartilu. Prakticka poznamka: Uved, ze percentily jsou srozumitelne pro laiky a dobre vysvetluji polohu v rozdeleni.

## Charakteristiky polohy
Charakteristiky polohy rika, kde se data typicky nachazeji. Prumer bere v uvahu vsechny hodnoty, ale je citlivy na extremy. Median je prostredni hodnota a je odolnejsi. Modus je nejcastejsi hodnota a funguje i pro nominalni data. Kvartily a percentily poskytuji detailnejsi pohled na rozdeleni. Volba polohove charakteristiky zalezi na typu dat a tvaru rozdeleni. Prakticka poznamka: Pri skosenych datech je casto lepsi median nez prumer.

## Charakteristiky variability
Variabilita meri rozptyl hodnot kolem polohy. Rozsah je rozdil mezi maximem a minimem, ale je citlivy na extremy. Rozptyl meri prumerne kvadraticke odchylky od prumeru a smerodatna odchylka je jeho odmocnina. Interkvartilove rozpati (IQR) je robustni alternativa. Variacni koeficient je relativni ukazatel, ktery umoznuje srovnat variabilitu u ruznych promennych. Bez informace o variabilite je prumer malo vypovidajici. Prakticka poznamka: Uved, ze dve skupiny mohou mit stejny prumer, ale uplne jinou variabilitu.

## Tvar rozdeleni a skosenost
Tvar rozdeleni popisuje, jak jsou hodnoty rozlozeny. Skosenost ukazuje, zda je rozdeleni natazene k vysokym nebo nizkym hodnotam. Spicatost popisuje, zda jsou data soustredena v uzkem pruhu nebo rozprostrena. Tyto ukazatele ovlivnuji volbu polohovych a variacnich statistik. U silne skosenych dat muze prumer klamat. Prakticka poznamka: Zmin, ze skosenost je signal, ze data mohou potrebovat transformaci.

## Normalni rozdeleni jako reference
Normalni rozdeleni se v popisu pouziva jako reference, protoze mnoho prirodnich jevu se mu priblizuje. Pokud je rozdeleni priblizne normalni, prumer a median jsou podobne a smerodatna odchylka dobre popisuje rozptyl. Z pravidla 68-95-99 lze odvodit, kolik hodnot lezi v urcitych intervalech. Nejde ale o univerzalni pravdu, pouze o orientacni model. Prakticka poznamka: Uved, ze normalni rozdeleni je pomucka pro interpretaci, ne povinnost.

## Robustni statistiky a odolnost
Robustni statistiky jsou odolne vuci odlehlym hodnotam. Median, IQR nebo trimmed mean se nemeni tolik jako prumer a rozptyl. V praxi se casto uvadi oba typy statistik, aby bylo jasne, jak citliva je interpretace. Robustni statistiky jsou uzitecne pri automatizovanem reportingu, kde nelze kazdy dataset rucne zkontrolovat. Prakticka poznamka: Zdrazni, ze robustni statistiky jsou pojistka proti zkresleni.

## Vztah dvou velicin: kovariance a korelace
Kdyz sledujeme dve promenne, zajima nas, zda spolu souvisi. Kovariance meri spolecny pohyb hodnot, ale zavisi na jednotkach. Korelace kovarianci normalizuje do intervalu -1 az 1, a tak lze porovnavat ruzne promenne. Korelace meri silu linearniho vztahu, ale nerika nic o kauzalite. Nelinearni vztahy mohou byt silne i pri male korelaci. Prakticka poznamka: Pri zkouzce rekni, ze korelace neznaci kauzalitu.

## Regrese jako popis vztahu
Regrese se snazi najit funkci, ktera popise vztah mezi velicinami. Nejjednodussi je linearni regrese, kde hledame primku minimalizujici soucet ctvercu odchylek. Regrese je uzitecna pro popis trendu a pro hrubou predikci, ale vyzaduje kontrolu rezidui. V popisne statistice ji pouzivame hlavne jako shrnuti vztahu. Prakticka poznamka: Uved, ze regresni primka je popis trendu, ne dukaz priciny.

## Vizualizace a graficke nastroje
Popisna statistika je silna, kdyz ji doprovazi grafy. Histogram a boxplot ukazuji rozdeleni, scatter plot ukazuje vztah dvou velicin. Sloupcove grafy se hodi pro kategorie. Grafy casto odhali anomalii, kterou cisla zakryji. Na druhou stranu spatne zvoleny graf muze klamat. Prakticka poznamka: Rekni, ze kazda tabulka by mela mit odpovidajici graf, pokud to jde.

## Popisne srovnani skupin
Casto porovnavame dve nebo vice skupin, napriklad vysledky podle oboru nebo regionu. Popisna statistika zde spocte polohove a variacni ukazatele pro kazdou skupinu a porovna je. Boxploty nebo sloupcove grafy s chybovymi useckami umoznuji rychle srovnani. Je dulezite uvadet velikost skupin, protoze male vzorky jsou nestabilni. Prakticka poznamka: Zmin, ze popisne srovnani je predstupen testovani, ne dukaz rozdilu.

## Popisna statistika pro casove rady
U casovych rad ma poradi hodnot smysl. Popisna statistika se proto soustredi na trend, sezonnost a vykyvy. Klouzave prumery pomahaji vyhladit sum. Kumulativni soucty ukazuji dlouhodoby vyvoj. Rozdeleni cetnosti je stale uzitecne, ale nesmi se ignorovat casova struktura. Prakticka poznamka: Uved, ze prumer casove rady bez znalosti trendu muze byt zavadejici.

## Chybejici hodnoty, kodovani a transformace
Chybejici hodnoty vznikaji neodpovedi nebo chybou senzoru. Lze je vynechat, ale muze to zavest zkresleni. Alternativou je imputace prumerem, medianem nebo regresnim odhadem. Kvalitativni data se koduji do cisel, nejbezpecneji one-hot kodovanim. Transformace a skalovani hodnot pomahaji u silne skosenych dat a pri porovnani promennych s ruznym rozsahem. Prakticka poznamka: Zdrazni, ze kazda uprava dat musi byt popsana, jinak jsou statistiky neporovnatelne.

## Metadata a reprodukovatelnost popisu
Popisna statistika neni jen vypocet, ale i dokumentace kontextu. Je treba uvest zdroj dat, cas sberu, definici promennych a provedene transformace. Bez metadat je obtizne interpretovat prumer nebo rozptyl. Reprodukovatelnost znamena, ze jiny clovek umi stejne statistiky znovu spocitat. Prakticka poznamka: Zmin, ze metadatovy popis chrani pred chybnou interpretaci a je zakladem pro audit.

## Interpretace a omezeni
Popisna statistika shrnuje data, ale nevysvetluje priciny. Korelace muze byt nahodna, prumer muze byt ovlivnen odlehlymi hodnotami a rozdeleni muze byt multimodalni. Proto je nutne kombinovat vice ukazatelu a mit na pameti omezeni vyberu. Popis je start, ne konec analyzy. Prakticka poznamka: Rekni, ze popisna statistika je o prehledu, ne o dokazech.

## Prakticky priklad analyzy
Predstavme si dataset s vysledky studentu. Nejdrive urcime jednotku a promenne. Opravime chyby, napr. skore mimo povoleny rozsah. Vytvorime histogram skore, spocitame prumer, median a smerodatnou odchylku. Porovname skupiny podle oboru pomoci boxplotu. Nakonec prozkoumame vztah mezi poctem hodin pripravy a skore korelaci a regresi. Tento postup ukazuje, jak popisna statistika vede od surovych dat k interpretaci. Prakticka poznamka: U zkouzky staci jeden jednoduchy priklad, ale ukaz celou logiku postupu.

## Odlehle hodnoty a detekce outlieru
Odlehle hodnoty mohou vzniknout chybou nebo mohou byt realnym, ale vzacnym jevem. V popisne statistice je dulezite tyto hodnoty identifikovat a rozhodnout, jak s nimi nalozit. Jednoduchou metodou je pouzit pravidlo IQR, kdy hodnoty mimo interval [Q1 - 1.5 * IQR, Q3 + 1.5 * IQR] oznacime jako outliery. Dalsi moznosti jsou z-skore nebo vizualni kontrola v boxplotu. Dulezite je, ze odstraneni outlieru muze zmenit prumer i rozptyl, a proto musi byt zdurvodneno. Nekdy je naopak vhodne outliery ponechat a popisovat je oddelene. Prakticka poznamka: Zdrazni, ze outlier neni automaticky chyba, ale signal, ze data mohou mit vice rezimu nebo specificky jev.

## Miry polohy v praxi a interpretace
Prumer je casto prvni cislo, ktere se uvadi, ale jeho interpretace zavisi na rozdeleni. Pokud jsou data symetricka, prumer a median jsou podobne a prumer je vhodny. U skosenych rozdeleni je prumer posunut smerem k extremum a median je lepsi ukazatel typicke hodnoty. Modus ma smysl hlavne u kategorii, kde rika nejcastejsi tridu. U ordinalnich dat je bezpecne pracovat s medianem a kvartily. Pri komunikaci vysledku je dulezite rici, proc byla zvolena dana mira polohy. Prakticka poznamka: Uved, ze vyber ukazatele polohy je interpretacni rozhodnuti, ne jen mechanicky vypocet.

## Miry variability v praxi a rizika
Rozptyl a smerodatna odchylka jsou nejcastejsi ukazatele variability, ale jsou citlive na extremy. Proto je vhodne doplnit je o robustni ukazatele, jako je IQR. Variacni koeficient je uzitecny pri srovnani promennych s ruznym meritkem, napriklad cenu v korunach a dobu v hodinach. U malych vzorku mohou byt odhady variability nestabilni, a proto je dobre uvadet velikost vyberu. Variabilita je klicova i pro prakticka rozhodnuti, protoze urcuje spolehlivost prumeru. Prakticka poznamka: Zdrazni, ze stejny prumer bez informace o variabilite muze vest k chybnym zaverum.

## Popisne statistiky pro procenta a pomery
V mnoha aplikacich pracujeme s podily a procenty, napr. podil uspesnych zadosti nebo podil vadnych kusu. Procenta jsou vlastne pomerove ukazatele, a proto je treba davat pozor na velikost zakladu. Podil 50 % z 10 pripadu a 50 % ze 1000 pripadu ma jinou vypovidaci hodnotu. V popisne statistice se proto u procent uvadi i absolutni pocet. Podily lze popisovat i pomoci standardni odchylky pro binomicke rozdeleni, ale v zakladnim popisu staci uvest podil a jeho zaklad. Prakticka poznamka: Uved, ze procenta bez uvedeni velikosti vzorku jsou zavadejici.

## Dvourozmerne tabulky a kontingence
Kdyz mame dve kvalitativni promenne, pouzivame kontingencni tabulky. Ty ukazuji, jak jsou kombinace kategorii zastoupeny. Lze z nich pocitat relativni cetnosti po radcich nebo sloupcich a vizualizovat je jako mozaikove grafy. Kontingencni tabulky jsou zakladem pro analyzu vztahu mezi kategorickymi promennymi a pripravuji pudu pro test nezavislosti. I v popisne statistice nam davaji obraz o tom, zda je vztah vyrazny. Prakticka poznamka: Zmin, ze bez kontingencni tabulky je tezke pochopit vztah dvou kategorii.

## Role popisne statistiky v rozhodovani
Popisna statistika je casto prvni podklad pro rozhodnuti. V business praxi se podle ni nastavuje cenova strategie, sleduje vykonnost nebo kvalita. V akademii slouzi jako prehled pred testovanim hypotez. Dulezite je, ze popisne statistiky musi byt srozumitelne a spravne interpretovane, jinak vedou k chybam. Proto se casto kombinuji s vizualizaci a slovnim komentarem. Prakticka poznamka: Uved, ze i jednoduchy prumer muze ovlivnit rozhodnuti, a proto musi byt podlozen spravnym kontextem.

## Prace s jednotkami a prevody
Promenne mohou byt vyjadreny v ruznych jednotkach, napr. metry, kilometry, hodiny nebo minuty. Pri popisu dat je nutne jednotky sjednotit, jinak jsou statistiky neporovnatelne. Prevody jednotek mohou zmenit rozsah, ale nemeni tvar rozdeleni. Dulezite je uvadet jednotky u kazde statistiky, aby bylo jasne, co cislo znamena. U pomerovych dat ma jednotka zasadni vyznam, protoze ovlivnuje interpretaci prumeru i rozptylu. Prakticka poznamka: Zmin, ze statisicky ukazatel bez jednotky je neuplny a muze byt spatne interpretovan.

## Agregace a skupinove souhrny
V praxi casto agregujeme data, napr. prumer za mesic nebo soucet prodeju za region. Agregace meni granularitu a muze skryt variabilitu. Proto je dulezite vedet, na jake urovni se statistiky pocitaji. Skupinove souhrny se casto delaji pomoci agregacnich funkci, jako je prumer, median, minimum nebo maximum. U agregaci je vhodne zachovat i velikost skupiny, aby bylo jasne, kolik jednotek se v souhrnu skryva. Prakticka poznamka: Uved, ze agregace zjednodusuje interpretaci, ale muze skryt rozdily uvnitr skupin.

## Indexy a kompozitni ukazatele
Nekdy potrebujeme shrnout vice promennych do jednoho indexu, napr. index kvality, rizika nebo spokojenosti. Tyto kompozitni ukazatele jsou uzitecne, ale mohou zakryt detaily. Konstrukce indexu vyzaduje rozhodnuti o vahach a normalizaci, aby se promenne daly porovnat. V popisne statistice je vhodne uvest, z jakych slozek se index sklada a jak byl vypocitan. Prakticka poznamka: Zdrazni, ze index je jen zkratka a mel by byt doplnen puvodnimi promennymi.

## Zdroje nejistoty v popisnem popisu
Popisna statistika se muze tvarit presne, ale nese nejistotu. Zdroj nejistoty je hlavne vyberovy soubor, merici chyba a cisteni dat. Pokud neznas postup sberu dat, muzes interpretovat prumer prilis optimisticky. I popisna statistika by tedy mela uvadet kontext a mozna omezeni. V praxi se to resi poznamkami, odkazy na zdroj a uvedenim velikosti vzorku. Prakticka poznamka: Uved, ze transparentnost je soucast popisne statistiky stejne jako samotny vypocet.

## Normalizace a standardizace v praxi
Normalizace prevadi hodnoty do pevneho intervalu, nejcasteji 0 az 1. Standardizace naopak prevadi data na prumer 0 a smerodatnou odchylku 1. Tyto transformace jsou uzitecne, kdyz potrebujeme srovnat promenne s ruznymi jednotkami nebo rozsahy. V popisne statistice je dulezite vedet, ze po transformaci se meni interpretace hodnot, ale zachovava se tvar rozdeleni. Normalizace je vhodna pro graficke srovnani, standardizace pro porovnani odchylek. Prakticka poznamka: Uved, ze pri komunikaci vysledku musis rict, jestli jsou hodnoty v puvodnim nebo transformovanem meritku.

## Kontrola konzistence dat
Konzistence dat znamena, ze hodnoty odpovidaji definicim a pravidlum. Napriklad datum narozeni musi byt driv nez datum prijeti, nebo pocet kusu nemuze byt zaporny. Tyto kontroly jsou dulezite uz v popisne statistice, protoze odhaluji systematicke chyby. Konzistence se kontroluje pomoci logickych pravidel a jednoduchych souhrnnych statistik, napr. minimum a maximum. Pokud konzistence neplati, popisne statistiky mohou byt zavadejici. Prakticka poznamka: Zmin, ze kontrola konzistence je rychly test kvality dat a casto odhali chyby, ktere by jinak zustaly skryte.

## Komunikace vysledku a srozumitelnost
Popisna statistika ma smysl jen tehdy, kdyz ji dokazeme srozumitelne vysvetlit. To znamena volit ukazatele, ktere odpovidaji publiku. Pro analytiky jsou uzitecne rozptyl a korelace, pro manazery casto staci prumer a trend. Dulezite je uvadet jednotky, velikost vzorku a slovni interpretaci. Grafy by mely byt jednoduche a bez zavadejicich meritkovych os. Srozumitelna komunikace vysledku je soucasti popisne statistiky, protoze bez ni se cisla snadno pouziji spatne. Prakticka poznamka: Uved, ze dobra komunikace je stejne dulezita jako spravny vypocet, protoze ovlivnuje rozhodovani.

## Kontrola rozsahu a formatu
Jednoducha kontrola rozsahu hodnot casto odhali chyby hned na zacatku. Pokud je vek zaporny nebo datum v budoucnosti, je to zjevna chyba. Stejne tak formaty, napr. cisla ulozena jako text, mohou zpusobit problem pri vypoctu prumeru. Kontrola rozsahu se dela pomoci minima, maxima a seznamu unikatnich hodnot. V popisne statistice jde o rychly filtr, ktery zvysi spolehlivost vsech dalsich ukazatelu. Prakticka poznamka: Uved, ze kontrola rozsahu je levny krok s velkym prinosom.

## Shrnuti
Popisna statistika zacina definici dat, jednotek a promennych. Nasleduje rozliseni zakladniho a vyberoveho souboru, cisteni dat a tvorba rozdeleni cetnosti. Charakteristiky polohy a variability popisuji tvar dat, vztah dvou velicin popisuje korelace a regrese. Grafy doplnuji cisla a odhaluji anomalii. Pokud si z tematu odneses jen jednu vec, pak to, ze bez popisu dat nejsou dalsi zavery duveryhodne a ze kazdy ukazatel musi mit kontext. Cele tema je o schopnosti rychle shrnout realitu do cisel, ktera lze spravne vylozit. To je zaklad pro dalsi analyzu. Prakticka poznamka: Pokud ukazes, ze rozumis procesu od sberu po interpretaci, dokazujes praktickou pripravenost.

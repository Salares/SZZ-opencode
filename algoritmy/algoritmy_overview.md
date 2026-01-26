# Algoritmy

## Uvod a motivace
Algoritmus je presne definovany postup, ktery z daneho vstupu vytvori vystup a vzdy skonci. V informatice je to zakladni nastroj pro reseni problemu, navrh programu i analyzu efektivity. Kromě spravnosti je dulezita i slozitost algoritmu, tedy kolik casu a pameti spotrebuje. Tento okruh se zameruje na vlastnosti algoritmu, navrh a zapis, trideni, vyhledavani, rekurzi a implementaci algoritmu v knihovnach. Prakticka poznamka: U zkousky zdurazni, ze algoritmus musi byt jednoznacny a konecny.

## Zakladni vlastnosti algoritmu
Algoritmus musi byt konecny, jednoznacny a mit jasne definovane vstupy a vystupy. Konecnost znamena, ze po konecnem poctu kroku skonci. Jednoznacnost znamena, ze kazdy krok je presne urcen a nevede k ruznym interpretacim. Hromadnost (obecnost) rika, ze algoritmus resi celou tridu problemu, ne jeden konkretni pripad. Spravnost algoritmu se dokazuje napriklad pomoci invariantů. Prakticka poznamka: Uved jednoduche priklady vlastnosti na bubble sortu.

## Navrh a zapis algoritmu
Navrh algoritmu zacina dekompozici problemu na mensi casti. Pouzivaji se techniky jako rozdel a panuj, dynamicke programovani nebo greedy pristup. Zapis algoritmu muze byt slovni popis, pseudokod, diagram toku nebo formalni jazyk. Dulezite je, aby zapis byl jednoznacny a srozumitelny. V praxi se vyuzivaji knihovni implementace, ale je treba rozumet jejich chovani. Prakticka poznamka: Zmin, ze pseudokod je standard pro komunikaci algoritmu.

## Trideni a jeho vlastnosti
Algoritmy trideni se lisi slozitosti, stabilitou a pametovymi pozadavky. Jednoduche algoritmy jako bubble sort, insertion sort nebo selection sort maji slozitost O(n^2) a jsou vhodne pro mala data. Efektivni algoritmy jako merge sort, quick sort a heap sort maji O(n log n). Stabilita znamena, ze algoritmus zachova poradi prvku se stejnym klicem. Prakticka poznamka: Vysvetli rozdil mezi stabilnim a nestabilnim trideni.

## Porovnani tridicich algoritmu
Insertion sort je efektivni pro mala nebo temer serazena data, protoze jeho slozitost se blizi O(n). Merge sort je stabilni a vhodny pro velka data nebo externi trideni, ale potrebuje dodatecnou pamet. Quick sort ma v praxi velmi dobry vykon, ale v nejhorsim pripade O(n^2); spravny vyber pivotu tento problem zmírňuje. Heap sort ma garantovane O(n log n) a nepotrebuje mnoho pameti, ale je nestabilni. Prakticka poznamka: Uved, kde se hodí pouzit merge sort vs quick sort.

## Vyhledavani
Vyhledavani je dalsi klicova oblast. Linearni vyhledavani prochazi vsechny prvky a ma slozitost O(n), nevyzaduje serazeni. Binární vyhledavani pracuje jen nad serazenymi daty a ma O(log n). Hashovani poskytuje prumernou slozitost O(1), ale je zalezne na kvalite hash funkce a reseni kolizi. Prakticka poznamka: Zdůrazni, že binární vyhledavani vyzaduje serazeni.

## Rekurzivni algoritmy
Rekurze je technika, kdy algoritmus vola sam sebe na mensim problemu. Musi mit zakladni pripad, ktery rekurzi ukonci. Typickymi priklady jsou vypocet faktorialu, Fibonacciho posloupnosti nebo prace se stromy. Rekurze je prehledna, ale muze byt pomalejsi kvuli zasobniku volani a riziku preteceni. Tail rekurze muze byt optimalizovana kompilatorem. Prakticka poznamka: Ukaz rozdil mezi rekurzi a iteraci na jednoduchem prikladu.

## Vhodnost algoritmu v praxi
Volba algoritmu zavisi na velikosti dat, dostupne pameti a pozadavku na stabilitu. Pro mala data se casto vyplati jednoduche algoritmy kvuli male rezii. Pro velka data jsou nutne efektivni algoritmy. Pro opakovane vyhledavani v serazenych datech je vhodne binarni vyhledavani, zatimco pro rychle dotazy na dynamickych datech se hodi hash tabulky. Prakticka poznamka: Uved, ze teorie slozitosti musi byt doplnena praktickymi faktory.

## Algoritmy v knihovnach
Moderni jazyky poskytují algoritmy v knihovnach. Casto jsou implementovany jako instancni metody na kolekcich (napr. list.sort()) nebo jako staticke metody (Arrays.sort()). Knihovni algoritmy byvaji optimalizovane, napr. Python pouziva Timsort, Java pro objekty merge sort a pro primitiva dual-pivot quick sort. Knihovny obvykle umoznuji definovat comparator nebo key funkci. Prakticka poznamka: Zmin, ze knihovni trideni je optimalizovane, ale treba znat jeho vlastnosti.

## Shrnuti
Algoritmy jsou zaklad informatiky a musi byt konecne, jednoznacne a mit jasny vstup i vystup. Navrh algoritmu vyuziva ruzne strategie, zapis je nejcasteji v pseudokodu. Tridici algoritmy se lisi slozitosti a stabilitou; volba zalezi na velikosti a povaze dat. Vyhledavani lze provadet linearne, binarne nebo pomocí hashovani. Rekurze je silny nastroj, ale vyzaduje zakladni pripad a muze byt pametove narocna. Knihovni implementace nabizeji optimalizovane algoritmy dostupne jako instancni nebo staticke metody. Prakticka poznamka: U zkousky uveď priklady algoritmu trideni a vyhledavani s jejich vhodnym pouzitim.

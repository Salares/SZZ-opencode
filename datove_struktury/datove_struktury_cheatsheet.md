# Datove struktury a jejich aplikace - cheatsheet

## Zakladni pojmy a cile
- Datova struktura: konkretni zpusob usporadani dat v pameti, aby podporovala operace jako vlozeni, odebrani, vyhledani a pruchod.
- Abstraktni datovy typ (ADT): popisuje rozhrani a chovani bez detailu implementace.
- Casova slozitost: O(1), O(log n), O(n), O(n log n) a O(n^2); sledujeme nejhorsi i amortizovany pripad.
- Pametova slozitost: velikost dat, pomocna pamet, overhead pointeru, fragmentace.
- Lokalita v pameti: souvisle ulozene struktury (pole) vyuzivaji cache lepe nez rozptylene struktury.
- Staticka vs dynamicka alokace: pevna velikost vs pridelovani za behu.
- Mutovatelnost a persistentni struktury: zda operace meni puvodni data.
Prakticka poznamka: U zkousky zacni definici ADT a hned uved, jak volba struktury ovlivni slozitost a lokalitu v pameti.

## Pole
- Souvisly blok pameti, pristup pres index v O(1).
- Vkladani a mazani uprostred O(n), append O(1) amortizovane u dynamickeho pole.
- Varianta: dynamicke pole (vector) s realokaci a zvetsovanim kapacity.
- Vhodne pro nahodny pristup a prohledavani sekvencnich dat.
Prakticka poznamka: Vysvetli rozdil mezi statickym polem a dynamickym polem na prikladu seznamu studentu.

## Spojove seznamy
- Uzly propojene pointery, pristup po jednom kroku.
- Vkladani a mazani po znamem uzlu O(1), vyhledani O(n).
- Jednosmerny, obousmerny, kruhovy seznam.
- Nizsi lokalita pameti, ale snadna modifikace struktury.
Prakticka poznamka: Uved, ze spojove seznamy jsou vhodne pro casto menene sekvence bez nahodneho pristupu.

## Tabulky (hash)
- Hash tabulka mapuje klic na index v poli pres hash funkci.
- Pristup v O(1) prumerne, ale O(n) v nejhorsim pripade.
- Konflikty: retezove seznamy (chaining) nebo otevrene adresovani.
- Nutnost rehashing pri rustu, faktor zaplneni.
Prakticka poznamka: Uved, ze tabulka je idealni pro mapovani id->objekt v aplikacich.

## Stromy
- Hierarchicka struktura uzlu, koren, listy, hrany.
- Binarni vyhledavaci strom: prumerne O(log n) pro vyhledani, nejhorsi O(n).
- Vyvazene stromy: AVL, Red-Black pro stabilni slozitost.
- Halda (heap) pro prioritni fronty, B/B+ strom pro databazove indexy.
Prakticka poznamka: Uved, ze vyvazene stromy drzi operace v O(log n) i pri nepriznivych vstupech.

## Prohledavani a prace s daty
- Zakladni operace: insert, delete, update, lookup, traversal.
- Prohledavani v poli: linearni O(n), binarni O(log n) pro serazene pole.
- Prochazeni stromu: DFS (pre/in/post order), BFS.
- Filtrace a agregace: vyber podmnozin, soucty, minima, maxima.
Prakticka poznamka: Zdrazni, ze volba prohledavani zavisi na tom, zda data jsou serazena nebo stromove strukturovana.

## Volba struktury a kompromisy
- Rychly pristup vs rychle vkladani: pole vs spojove seznamy.
- Poradi dat: stromy udrzi serazeni, hash tabulky ne.
- Pamet: pointery zvysuji overhead, ale umoznuji flexibilitu.
- Paralelni pristup: lock-free fronty, zmenu koherence cache.
Prakticka poznamka: Povez, ze kompromisy cas vs pamet se projevi v realnych aplikacich (napr. mobilni zarizeni).

## Aplikace v operacnich systemech
- Fronty procesu: ready queue, prioritni fronta (heap).
- Tabulka procesu: pole struktur nebo hash tabulka.
- Souborove systemy: B-stromy, inode tabulky, bitmapy bloku.
- Sprava pameti: seznam volnych bloku, buddy allocator.
Prakticka poznamka: Ukaz, ze OS pouziva datove struktury kvuli predviditelne slozitosti v realnem case.

## Aplikace v databazich
- Indexy: B+ strom, hash index.
- Buffer cache: LRU cache (hash + spojovy seznam).
- Join algoritmy: hash join, sort-merge join (vyzaduje serazene struktury).
Prakticka poznamka: Uved, ze dobre navrzene indexy dramaticky zrychluji dotazy.

## Aplikace v pocitacove grafice
- Scene graph: stromova reprezentace sceny.
- Priestorove struktury: quadtree, octree, BVH pro zrychleni kolizi.
- Mesh topologie: adjacency seznamy, half-edge struktury.
Prakticka poznamka: V grafice je volba struktury klicova pro rychle vykresleni a detekci kolizi.

## Implementace v OOP
- Objektove orientovany pristup: zapouzdreni dat a operaci do trid s jasnym rozhranim.
- Trida zapouzdruje data a operace, rozhrani definuje ADT.
- Generika/sablony pro typovou bezpecnost.
- Iteratory pro jednotne prochazeni.
- Osetreni invariantu (napr. vyvazeni stromu).
Prakticka poznamka: Zdrazni, ze objektove rozhrani umoznuje vymenit implementaci bez zmeny klienta.

## Implementace v knihovnach trid
- C++ STL: vector, list, deque, map, unordered_map.
- Java Collections: ArrayList, LinkedList, HashMap, TreeMap.
- Slozitosti jsou garantovane dokumentaci knihoven.
Prakticka poznamka: Uved, ze pri praktickem vyvoji se casto pouzivaji standardni knihovny misto vlastni implementace.

## Prakticky priklad vlastniho vyuziti
- LRU cache: hash tabulka pro rychle vyhledani + spojovy seznam pro poradi.
- Vkladani a presun na zacatek seznamu O(1), odstraneni nejstarsiho O(1).
- Pouziti: cache v databazi nebo v prohlizeci.
Prakticka poznamka: Tento priklad demonstruje, jak kombinace dvou struktur dava lepsi vlastnosti nez kazda zvlast.

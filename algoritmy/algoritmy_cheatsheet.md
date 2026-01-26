# Algoritmy - cheatsheet

## Zakladni vlastnosti algoritmu
- Konecnost: algoritmus musi skoncit.
- Jednoznacnost: kazdy krok je presne definovan.
- Vstup a vystup: jasne dane vstupy i vystupy.
- Hromadnost: resi tridu problemu, ne jeden pripad.
Prakticka poznamka: Uved priklad algoritmu s jasnym vstupem/vystupem.

## Navrh a zapis algoritmu
- Zapis: slovni, pseudokod, diagram, formalni jazyk.
- Navrh: dekompozice, rekurze, modularita.
- Spravnost: dokaz invariantu, testovani.
Prakticka poznamka: Zmin, ze zapis ma byt jednoznacny.

## Trideni - prehled
- Jednoduche: bubble, insertion, selection (O(n^2)).
- Efektivni: merge, quick, heap (O(n log n)).
- Stabilni vs nestabilni.
Prakticka poznamka: Vhodnost zalezi na velikosti a vlastnostech dat.

## Vyhledavani
- Linearni vyhledavani: O(n), bez pozadavku.
- Binární vyhledavani: O(log n), vyzaduje serazene pole.
- Hashovani: prumer O(1), kolize.
Prakticka poznamka: Binární vyhledavani vyzaduje serazeni.

## Rekurze
- Zakladni pripad a rekurentni krok.
- Zasobnik volani, riziko preteceni.
- Tail rekurze vs netail.
Prakticka poznamka: Rekurze zjednodusi definice stromu.

## Algoritmy trideni - vhodne pouziti
- Insertion sort: mala data, temer serazena.
- Merge sort: stabilni, externi trideni.
- Quick sort: rychly v praxi, nestabilni.
- Heap sort: garantovane O(n log n), nestabilni.
Prakticka poznamka: Quick sort ma nejlepsi prumerny vykon.

## Algoritmy vyhledavani - vhodne pouziti
- Linearni: mala data, nevyzadujici serazeni.
- Binární: serazene pole, rychle dotazy.
- Hash: rychle dotazy, pamet navic.
Prakticka poznamka: Hashovani je rychle, ale potrebuje hash funkci.

## Implementace v knihovnach
- Instancni metody: zavolani na objektu (list.sort()).
- Tridni/staticke metody: bez instance (Arrays.sort()).
- Genericke algoritmy: comparator, key funkce.
Prakticka poznamka: Knihovny casto pouzivaji optimalizovane varianty.

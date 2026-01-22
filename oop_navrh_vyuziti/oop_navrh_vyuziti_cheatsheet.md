# Navrh a vyuziti objektove orientovaneho pristupu - cheatsheet

## UML a diagramy
- UML = standard pro vizualni popis systemu.
- Diagram trid: tridy, atributy, metody, vztahy.
- Dalsi diagramy: use case, sekvencni, komponent, deployment.
Prakticka poznamka: U zkousky popis minimalne diagram trid a sekvencni diagram.

## Diagram trid (class diagram)
- Vztahy: asociace, agregace, kompozice, dedicnost, zavislost.
- Multiplicity: 1, 0..1, 1..*, *.
- Viditelnost: + public, - private, # protected.
Prakticka poznamka: Ukaz, jak se v diagramu zobrazi dedicnost a kompozice.

## Kompozice vs agregace
- Kompozice = silne vlastnictvi, cast bez celku neexistuje.
- Agregace = slabe vlastnictvi, cast muze zit samostatne.
- Oboji je vztah HAS-A.
Prakticka poznamka: Auto-kompozice Motor, agregace Ridic.

## Navrhove vzory a jejich pouziti
- Singleton: jedina instance, globalni pristup.
- Tovarna (factory): tvorba objektu bez vazby na konkretni tridu.
- Adapter: preklad rozhrani mezi nekompatibilnimi tridami.
- Strategie: vymenitelne algoritmy.
- Observer: notifikace mnoha posluchacu.
- Prepravka (wrapper): obaleni objektu pro rozsireni chovani.
Prakticka poznamka: Uved jeden prakticky scenar pro kazdy vzor.

## Polymorfismus
- Schopnost pouzit jeden typ rozhrani pro vice implementaci.
- Realizace: dedicnost, rozhrani, dynamicke vazani.
- Polymorfni objekt: instance potomka pouzita pres typ predka.
Prakticka poznamka: Uved priklad List rozhrani a ArrayList/LinkedList.

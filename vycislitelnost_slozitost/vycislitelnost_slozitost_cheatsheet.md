# Vycislitelnost a slozitost - cheatsheet

## Zakladni pojmy
- Vycislitelnost: co lze vypocitat algoritmem na vhodnem vypocetnim modelu.
- Problem: presne zadani s instancemi a pozadovanou odpovedi (casto ano/ne).
- Rozhodnutelnost: existuje algoritmus, ktery pro kazdou instanci problem zastavi a vrati odpoved.
- Castecna rozhodnutelnost: algoritmus zastavi pro ano-instance, ale muze bezet navzdy pro ne-instance.
- Nerozhodnutelne problemy: neexistuje algoritmus, ktery by rozhodoval vsechny instance.
Prakticka poznamka: Na zacatku zkouky vymez problem jako rozhodovaci problem a spoj ho s pojmem vycislitelnost.

## Problemy a jazyky
- Rozhodovaci problem lze chapat jako jazyk nad abecedou, kde prijate retezce jsou ano-instance.
- Jazyk je mnozina retezcu; vycislitelnost jazyka odpovida existenci TS, ktery jazyk rozhoduje.
Prakticka poznamka: Prevedeni problemu na jazyk usnadni pouziti redukci a dokazovani.

## Vypocetni modely
- Vypocetni modely: Turinguv stroj (TS) a RAM model jsou standardni formalizace algoritmu.
- Turinguv stroj (TS): paskova pamet, hlava, stav, prechodova funkce.
- RAM: instrukcni model s nahodnym pristupem do pameti, blize realnemu pocitaci.
Prakticka poznamka: Zdrazni, ze ruzne vypocetni modely jsou ekvivalentni v tom, co je vycislitelne.

## Determinismus a nedeterminismus
- Deterministicke TS: v kazde konfiguraci presne jedna dalsi moznost.
- Nedeterministicke TS: muze si vybrat z vice kroku; akceptuje, pokud existuje alespon jedna cesta.
- Nedeterminismus meni casovou slozitost, ale nemeni vycislitelnost.
Prakticka poznamka: Pripomen, ze nedeterministicky TS je model pro popis tridy NP.

## Nerozhodnutelnost a redukce
- Klasicky priklad: problem zastaveni (halting problem) je nerozhodnutelny.
- Redukce prevadi instance problemu A na problem B, cimz prenasime nerozhodnutelnost.
Prakticka poznamka: Uved, ze redukce jsou hlavni nastroj dokazovani nerozhodnutelnych problemu.

## Casova a prostorova slozitost
- Casova slozitost: pocet kroku jako funkce velikosti vstupu (Big-O).
- Prostorova slozitost: potrebna pamet (paska, registr) jako funkce velikosti vstupu.
- Nejhorsi, prumerna, amortizovana slozitost.
Prakticka poznamka: V praxi rozhoduje nejhorsi pripad u real-time a bezpecnostnich uloh.

## Tridy slozitosti
- P: problemy resitelne deterministicky v polynomialnim case.
- NP: problemy, jejichz reseni lze overit v polynomialnim case.
- NP-uplne: nejtezsi problemy v NP; kazdy NP problem se na ne polynomialne redukuje.
- NP-tazke: mohou byt mimo NP, ale jsou minimalne tak tezke jako NP-uplne.
Prakticka poznamka: Uved SAT jako kanonicky NP-uplny problem.

## P-NP problem
- P-NP problem se pta, zda P = NP.
- Prakticky dopad: jestli vsechny rychle overitelne problemy lze i rychle resit.
- Otevreny problem s velkymi dopady na kryptografii a optimalizaci.
Prakticka poznamka: Zdrazni, ze stav P vs NP urcuje hranice algoritmickeho navrhu.

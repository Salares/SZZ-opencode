# Prirodou inspirovane metody strojoveho uceni - cheatsheet

## Prehled
- Dve hlavni vetve: evolucni algoritmy a neuronove site.
- Cile: optimalizace, aproximace, klasifikace, hledani struktury.
- Kombinace: neuroevoluce, neuro-fuzzy.
Prakticka poznamka: Vyber jednu technologii a ukaz jeji pouziti.

## Evolucni algoritmy - zakladni pojmy
- Genotyp: kodovani reseni (chromozom).
- Fenotyp: konkretni reseni po dekodovani.
- Populace: mnozina jedincu.
- Fitness: kvalita jedince podle cilove funkce.
- Selekce: vyber jedincu pro reprodukci.
- Krizeni: kombinace genomu rodicu.
- Mutace: nahodna zmena genu.
- Elitismus: zachovani nejlepsich jedincu.
- Diversita: rozmanitost populace.
Prakticka poznamka: Genotyp je reprezentace, fenotyp je vysledek.

## Evolucni algoritmy - princip
- Inicializace populace.
- Opakovani: ohodnoceni fitness, selekce, krizeni, mutace, nahrazeni.
- Ukonceni: limit iteraci nebo zadana kvalita.
- Parametry: velikost populace, pravdepodobnost mutace.
Prakticka poznamka: Evoluce hleda globalni optimum bez gradientu.

## Evolucni algoritmy - typy
- Geneticky algoritmus (GA).
- Evolucni strategie (ES).
- Geneticke programovani (GP).
- CMA-ES: adaptivni evolucni strategie.
Prakticka poznamka: GA je nejbeznejsi v praxi.

## Prakticky priklad EA
- Optimalizace parametru regulatoru.
- Cestovani obchodniho cestujiciho.
- Vyber priznaku pro klasifikaci.
- Planovani tras v logistice.
Prakticka poznamka: EA umi resit kombinatoricke ulohy.

## Neuronove site - zakladni pojmy
- Formalni neuron: vaha, soucet, aktivace.
- Vnitrni potencial: suma vahovanych vstupu.
- Bias: posun prahu aktivace.
- Prenosove funkce: sigmoid, tanh, ReLU.
- Inicializace vah: Xavier, He.
Prakticka poznamka: Neuron implementuje nelinearni transformaci.

## Topologie siti
- Vstupni, skryte, vystupni vrstvy.
- Vektor vah a spoju.
- Plne propojene site, konvolucni, rekurentni.
- LSTM/GRU: sekvencni site.
Prakticka poznamka: Topologie urcuje schopnost aproximace.

## Adaptacni algoritmy
- Trenovaci mnozina: vstupy + vystupy.
- Uceni s ucitelem: cilove vystupy zadany.
- Uceni bez ucitele: hleda strukturu bez oznaceni.
- Zpetne sireni chyby (backprop): gradientni uceni.
- Optimalizatory: SGD, Adam.
Prakticka poznamka: Uceni s ucitelem minimalizuje chybu.

## Prakticky priklad NS
- Klasifikace obrazu.
- Predikce poptavky.
- Detekce anomalie.
- Rozpoznavani reci.
Prakticka poznamka: Uved konkretni aplikaci z praxe.

## Srovnani EA vs NS
- EA: globalni prohledavani, pomalejsi, bez gradientu.
- NS: uci se z dat, vyzaduje gradient, citliva na data.
- Kombinace: neuroevoluce (EA pro optimalizaci site).
- EA vhodne pro diskretni optimalizaci, NS pro data-driven ulohy.
Prakticka poznamka: Vyber technologii a popis pouziti.

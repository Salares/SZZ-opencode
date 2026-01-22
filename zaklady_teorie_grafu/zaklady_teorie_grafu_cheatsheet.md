# Zaklady teorie grafu - cheatsheet

## Zakladni pojmy
- Graf: mnozina vrcholu a hran.
- Neorientovany vs orientovany graf.
- Jednoduchy graf, multigraf, smycka.
Prakticka poznamka: Zacni definici grafu a rozdilem mezi orientovanym a neorientovanym.

## Reprezentace grafu
- Matice sousednosti: n x n matice s hranami.
- Seznam sousedu: pro kazdy vrchol seznam hran.
- Matice incidence: vrchol-hrana.
Prakticka poznamka: Uved, ze seznam sousedu je pametove vyhodny pro ridke grafy.

## Klasifikace a typy grafu
- Souvisly graf, komponenty souvislosti.
- Strom, les, kruh, cesta.
- Bipartitni graf, kompletni graf.
- Regularni graf.
Prakticka poznamka: Strom = souvisly graf bez cyklu.

## Skore grafu
- Stupen vrcholu (deg), vstupni/vystupni stupen u orientovaneho grafu.
- Skore grafu = posloupnost stupnu.
- Soucet stupnu = 2|E| (handshake lemma).
Prakticka poznamka: Skore pomaha rychle overit vlastnosti grafu.

## Podgrafy
- Podgraf: vybrany podmnozina vrcholu a hran.
- Indukovany podgraf: vsechny hrany mezi vybranymi vrcholy.
- Castecny podgraf: jen nektere hrany.
Prakticka poznamka: Podgrafy se pouzivaji pri lokalni analyze struktury grafu.

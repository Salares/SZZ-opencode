# Syntakticka analyza bezkontextovych jazyku - cheatsheet

## Zakladni pojmy
- Bezkontextova gramatika (CFG): G = (N, T, P, S).
- Bezkontextovy jazyk (CFL): jazyk generovany CFG.
- Syntakticka analyza: overeni, zda retezec patri do jazyka, a tvorba stromu.
- Jednoznacnost gramatiky: jeden parse tree pro retezec.
- Parse tree vs AST: plna vs zjednodusena struktura.
Prakticka poznamka: Syntax analyza navazuje na lexikalni analyzu.

## LL gramatiky a jazyky
- LL(k): shora dolu, zleva doprava, leva derivace s k symboly nahledu.
- LL(1): parsovani s jednim symbolem nahledu.
- Nutne vlastnosti: bez leve rekurze, faktorizace.
- Prediktivni analyza: tabulka M[A, a].
- LL(1) podminka: disjunktni FIRST, a pokud epsilon, neprekryva se s FOLLOW.
Prakticka poznamka: LL je jednodussi, ale mene vyjadrova.

## LR gramatiky a jazyky
- LR(k): zdola nahoru, zleva doprava, prava derivace v opacnem poradi.
- LR(0), SLR(1), LALR(1), LR(1): varianty podle informaci o nahledu.
- Posuny a redukce v tabulce ACTION/GOTO.
- LR polozka: A -> alpha . beta.
- Uzavreni (closure) a goto pro konstrukci stavu.
Prakticka poznamka: LR analyzatory zvladaji sirsi tridu gramatik.

## FIRST a FOLLOW
- FIRST(X): terminaly, kterymi muze zacit retezec odvozeny z X.
- FOLLOW(A): terminaly, ktere mohou nasledovat za neterminalem A.
- FIRST pro epsilon: pokud X =>* epsilon, pak epsilon je v FIRST(X).
- FOLLOW startovaciho symbolu obsahuje znak konce vstupu $.
Prakticka poznamka: FIRST/FOLLOW se pouziji pro LL tabulky.

## Metoda rozkladovych tabulek (table-driven parsing)
- Prediktivni LL analyza: tabulka pro neterminal vs nahled.
- Tabulka se plni pomoci FIRST/FOLLOW.
- Konflikt v tabulce => gramatika neni LL(1).
- Parser pouziva zasobnik a tabulku jako ridici automat.
Prakticka poznamka: Tabulka urcuje jednoznacny dalsi krok.

## Konstrukce LL tabulky
- Pro pravidlo A -> alpha:
  - Pro kazde a v FIRST(alpha) vloz pravidlo do M[A, a].
  - Pokud epsilon v FIRST(alpha), vloz pravidlo do M[A, b] pro b v FOLLOW(A).
- Vice pravidel v jedne bunce = konflikt.
Prakticka poznamka: Konflikt znamena potrebu faktorizace.

## LR tabulky (ACTION/GOTO)
- ACTION: shift, reduce, accept, error.
- GOTO: prechody na stavy pro neterminaly.
- Konflikty: shift/reduce, reduce/reduce.
- SLR pouziva FOLLOW pro redukce, LR(1) pouziva lookahead.
Prakticka poznamka: Konflikt znamena, ze gramatika neni LR dane tridy.

## Leva rekurze a faktorizace
- Leva rekurze: A -> A alpha | beta, nevyhovuje LL.
- Odstraneni leve rekurze: A -> beta A', A' -> alpha A' | epsilon.
- Leva faktorizace: A -> alpha beta1 | alpha beta2.
- Epsilon pravidla: pro volitelne casti gramatiky.
Prakticka poznamka: Uprav gramatiku pred LL analyzou.

## Vlastnosti LL a LR jazyku
- Kazdy LL(1) jazyk je LR(1), ne naopak.
- LR gramatiky mohou byt leve rekurzivni.
- LR analyza je robustni pro realne programovaci jazyky.
- LL analyza je vhodna pro rucni parsery, LR pro generatory.
Prakticka poznamka: Uved, ze LL je podtrida LR.

## Stromy a derivace
- Leva derivace: expanduje nejlevejsi neterminal.
- Prava derivace: expanduje nejpravejsi neterminal.
- Parse tree a derivacni strom.
- AST: zjednoduseny strom pro semantiku.
Prakticka poznamka: LL odpovida leve derivaci, LR prave.

## Priklad LL(1) konfliktu
- A -> aB | aC vede k konfliktu na nahledu 'a'.
- Reseni: leva faktorizace A -> aA', A' -> B | C.
- Konflikt znamena nejednoznacnou volbu pravidla.
Prakticka poznamka: Konflikty jsou v tabulce videt okamzite.

## Priklad LR konfliktu
- Shift/reduce: ambiguity v precedence.
- Reduce/reduce: nejednoznacnost pravidel.
- Reseni: precedence a asociativita operatoru.
- Alternativa: uprava gramatiky.
Prakticka poznamka: LR konflikt casto resi precedencni pravidla.

## Chybova obnova
- Panic mode: preskoceni tokenu do synchronizacniho bodu.
- Error token: specialni pravidlo v LR.
- FOLLOW mnozina jako synchronizace.
Prakticka poznamka: Chybova obnova zlepsuje uzivatelske hlasky.

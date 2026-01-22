# Zaklady kombinatoriky - cheatsheet

## Zakladni pojmy
- Kombinatorika: pocitani poctu moznosti a usporadani.
- Souctove pravidlo: kdyz se volby vylucuji, pocty se scitaji.
- Soucinove pravidlo: kdyz se volby skladaji, pocty se nasobi.
- Faktorial: n! = 1 * 2 * ... * n.
Prakticka poznamka: Zacni pravidly souctu a soucinu, bez nich nejdou odvodit vzorce.

## Permutace
- Permutace n prvku: n! (usporadani vsech prvku).
- Permutace s opakovanim: n! / (n1! n2! ...).
Prakticka poznamka: Permutace pouzij, kdyz zalezi na poradi a beres vse.

## Variace
- Variace bez opakovani: V(n, k) = n! / (n - k)!
- Variace s opakovanim: n^k.
Prakticka poznamka: Variace je volba k prvku v urcitem poradi.

## Kombinace
- Kombinace bez opakovani: C(n, k) = n! / (k! (n - k)!).
- Kombinace s opakovanim: C(n + k - 1, k).
Prakticka poznamka: Kombinace pouzij, kdyz poradi nehraje roli.

## Binomicka cisla
- Binomicka cisla: C(n, k) jako koeficienty v (a + b)^n.
- Pascaluv trojuhelnik: rekurence C(n, k) = C(n-1, k-1) + C(n-1, k).
- Binomicka veta: (a + b)^n = sum_{k=0}^n C(n, k) a^{n-k} b^k.
Prakticka poznamka: Uved spojeni kombinaci a binomicke vety.

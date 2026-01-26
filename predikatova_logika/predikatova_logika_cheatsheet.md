# Predikatova logika - cheatsheet

## Zakladni pojmy
- Predikatova logika: rozsireni vyrokove logiky o predikaty a kvantifikatory.
- Predikat: tvrzeni o prvcich domeny, napr. P(x).
- Term: promenna, konstanta, nebo funkce aplikovana na termy.
- Domeny (univerzum): mnozina objektu, nad kterymi kvantifikujeme.
- Signatura: mnozina symbolu jazyka (predikaty, funkce, konstanty).
- Arity: pocet argumentu predikatu nebo funkce.
Prakticka poznamka: Predikatova logika popisuje vztahy mezi objekty.

## Syntaxe
- Abeceda: promenne, konstanty, funkce, predikaty, spojky, kvantifikatory.
- Atomicka formule: P(t1, ..., tn) nebo rovnost t1 = t2.
- Slozena formule: spojky AND, OR, NOT, IMPL, EQUIV + kvantifikatory.
- Dobre utvorena formule (WFF): splnuje pravidla tvorby.
- Scope: dosah kvantifikatoru ve formule.
Prakticka poznamka: Syntaxe urcuje, co je dobre utvorena formula (WFF).

## Semantika
- Interpretace: prirazeni domeny + vyznamu konstantam, funkcim a predikatum.
- Ohodnoceni promennych: prirazuje promenne prvkum domeny.
- Pravdivost formule: urcena vzhledem k interpretaci a ohodnoceni.
- Model: interpretace, kde je formule pravdiva.
- Rovnost: specialni predikat pro identitu.
Prakticka poznamka: Bez interpretace nema formule vyznam.

## Kvantifikatory
- Vseobecny kvantifikator (FORALL): tvrdi, ze formule plati pro vsechny prvky domeny.
- Existencni kvantifikator (EXISTS): tvrdi, ze plati pro alespon jeden prvek.
- Vazba promennych: kvantifikator promennou vaze, mimo dosah je volna.
- Negace kvantifikatoru: NOT FORALL x F == EXISTS x NOT F.
- Poradi kvantifikatoru: meni vyznam.
Prakticka poznamka: Poradi kvantifikatoru meni vyznam.

## Volne a vazane promenne
- Volna promenna: neni v dosahu kvantifikatoru.
- Uzavrena (sentence): formule bez volnych promennych.
- Substituce: dosazeni termu za volne promenne bez zachyceni.
- Alpha-konverze: prejmenovani vazanych promennych.
- Zachyceni promenne: nechtene vazani pri substituci.
Prakticka poznamka: Platnost se definuje pro uzavrene formule.

## Splnitelnost a platnost
- Splnitelna formule: existuje interpretace, kde je pravdiva.
- Platna formule: pravdiva ve vsech interpretacich.
- Logicka duslednost: A |= B, pokud v kazdem modelu A plati i B.
- Kontradikce: neni splnitelna v zadnem modelu.
- Ekvivalence: A <=> B, stejne modely.
Prakticka poznamka: Splnitelnost je slabsi nez platnost.

## Dedukce
- Dedukce: syntakticky dokaz pomoci pravidel.
- Pravidla: generalizace, instanciace, modus ponens, rezoluce.
- Soundness: dokazatelne formule jsou platne.
- Completeness: platne formule jsou dokazatelne.
- Hilbertuv system, natural deduction, sekventni kalkul.
- Dulezite pravidlo: univerzalni instanciace.
Prakticka poznamka: Dedukce pracuje se syntaxi, semantika rika pravdu.

## Normalni formy a prenex
- Prenexni tvar: vsechny kvantifikatory na zacatku.
- Skolemizace: odstraneni existencnich kvantifikatoru zavedenim funkci.
- CNF pro predikatovou logiku: klauzule s literaly.
- NNF: negace jen pred atomy.
- Standardizace promennych: prejmenovani pro unikatnost.
Prakticka poznamka: Rezoluce potrebuje prenex + CNF.

## Rezoluce v predikatove logice
- Unifikace: hledani substituce, ktera sjednoti literaly.
- Rezolucni krok: z klauzuli s opacnymi literaly po unifikaci.
- Dulezite pro dokaz nesplnitelnosti.
- MGU: nejvseobecnejsi unifikator.
- Hornovy klauzule: specialni trida pro Prolog.
Prakticka poznamka: Rozdil oproti vyrokove logice je unifikace.

## Priklad kvantifikatoru
- FORALL x EXISTS y P(x, y) != EXISTS y FORALL x P(x, y).
- FORALL x P(x) -> P(a) je univerzalni instanciace.
- EXISTS x P(x) neni platne, ale muze byt splnitelne.
Prakticka poznamka: Ukaz, ze zmena poradi kvantifikatoru meni vyznam.

## Omezeni a vyuziti
- Predikatova logika je vyjadrove silnejsi nez vyrokova.
- Neplatnost/platnost nejsou obecne rozhodnutelne (prvniho radu).
- Vyuziti: specifikace, verifikace, databaze (relacni kalkul).
- Semirozhodnutelnost: dokaz lze najit jen pro platne formule.
- Fragmenty: Datalog, monadicka logika.
Prakticka poznamka: Dulezite rozlisit decidabilitu vyrokove a predikatove logiky.

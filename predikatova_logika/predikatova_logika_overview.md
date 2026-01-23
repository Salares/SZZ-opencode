# Predikatova logika

## Uvod a motivace
Predikatova logika rozsiruje vyrokovou logiku o moznost mluvit o objektech a vztazich mezi nimi. Zatimco vyrokova logika umi jen tvrdit, ze nejake vyroky jsou pravdive nebo nepravdive, predikatova logika dovoluje vyjadrit, ze "pro kazdeho cloveka plati, ze ma rodice" nebo ze "existuje student, ktery absolvoval kurz". Prave kvantifikatory a predikaty davaji jazyku silu, ktera je nutna pro formalni specifikace, matematicke dukazy i popis databazovych vztahu. Prakticka poznamka: Predikatova logika je prvni krok k logickemu modelovani realnych vztahu.

## Jazyk predikatove logiky
Jazyk se sklada z termu, predikatu, logickych spojek a kvantifikatoru. Termy oznacuji objekty domeny a mohou byt promenne (x, y), konstanty (a, b) nebo funkce aplikovane na termy (f(x)). Predikaty jsou symboly, ktere vyjadruji vlastnost nebo vztah, napr. P(x) jako "x je student" nebo R(x, y) jako "x zna y". Logicke spojky (NOT, AND, OR, IMPL, EQUIV) fungují stejne jako ve vyrokove logice, ale aplikujeme je na formule s kvantifikatory. Prakticka poznamka: Rozlisuj term (objekt) a predikat (vlastnost/vztah).

## Syntaxe a dobre utvorene formule
Syntaxe urcuje, jak z termu a predikatu vytvorit dobre utvorene formule (WFF). Atomicka formule vznikne aplikaci predikatu na termy, napr. P(f(a), x), nebo rovnosti t1 = t2. Slozitejsi formule se stavi ze spojek a kvantifikatoru. Kvantifikatory vazuji promenne a jejich dosah (scope) urcuje, ve ktere casti formule je promenna vazana. Spravne urceni scope je klicove pro vyznam. Prakticka poznamka: Chybny scope je nejcastejsi zdroj chyb u zkousky.

## Semantika, interpretace a model
Semantika predikatove logiky zavisi na interpretaci. Interpretace urcuje domenu (mnozinu objektu), prirazeni konstantam (konkretni objekty), funkcim (konkretni zobrazeni) a predikatum (relace nad domenou). Ohodnoceni promennych prirazuje promenne prvkum domeny. Pravdivost formule se posuzuje vzhledem k interpretaci a ohodnoceni. Model je interpretace, ve ktere je formula pravdiva. Prakticka poznamka: Bez interpretace je formule jen symbolicky zapis bez pravdivosti.

## Kvantifikatory a jejich vyznam
Vseobecny kvantifikator FORALL x tvrdi, ze formule plati pro vsechny prvky domeny. Existencni kvantifikator EXISTS x tvrdi, ze existuje alespon jeden prvek domeny, pro ktery formula plati. Poradi kvantifikatoru ma zasadni vliv na vyznam. Napriklad FORALL x EXISTS y P(x, y) znamena, ze pro kazdy x existuje nejake y (zavisle na x), zatimco EXISTS y FORALL x P(x, y) tvrdi existenci jednoho y, ktere funguje pro vsechny x. Prakticka poznamka: Uved priklad z realneho sveta, napr. "kazdy student ma konzultanta" vs. "existuje konzultant pro vsechny".

## Volne a vazane promenne, uzavrene formule
Promenna je vazana, pokud je v dosahu kvantifikatoru. Promenna je volna, pokud neni kvantifikatorem vazana. Uzavrena formule (sentence) nema volne promenne a je to prave takova formule, u ktere se bez dalsiho kontextu ptame na platnost nebo splnitelnost. Volne promenne se pri vyhodnoceni musi ohodnotit zvlast. Substituce je proces, kdy nahradime volnou promennou termem, ale musime se vyhnout zachyceni promenne. Prakticka poznamka: Platnost a splnitelnost se definuji pro uzavrene formule.

## Logicke vlastnosti: splnitelnost a platnost
Formule je splnitelna, pokud existuje interpretace, ve ktere je pravdiva. Je platna, pokud je pravdiva ve vsech interpretacich. To je mnohem silnejsi nez splnitelnost. Logicky dusledek A |= B znamena, ze v kazdem modelu, kde plati A, plati i B. Rozdil mezi splnitelnosti a platnosti je u predikatove logiky velmi dulezity, protoze mnoho tvrzeni je splnitelnych, ale ne platnych. Prakticka poznamka: Uved, ze platnost je "vsechny interpretace", splnitelnost "aspon jedna".

## Dedukce a dokazovani
Dedukce je syntakticky proces odvozovani formuli pomoci inferencnich pravidel. Z vyrokove logiky prebirame modus ponens a rezoluci, k tomu pridavame pravidla pro kvantifikatory, jako je univerzalni generalizace a instanciace. Spravnost (soundness) znamena, ze z dedukce nikdy nedostaneme nepravdivou formuli. Uplnost (completeness) rika, ze kazda platna formule je dokazatelna. Predikatova logika prvniho radu je zvlastni tim, ze i kdyz je uplna, neexistuje obecna rozhodovaci procedura pro platnost. Prakticka poznamka: Vysvetli, ze dedukce je syntakticka, semantika rozhoduje o pravde.

## Normalni formy a prenexni tvar
Pro automatizovane dokazovani se formule prevadi do standardnich tvaru. Prenexni forma posouva vsechny kvantifikatory na zacatek formule, pred tzv. matrix. Nasleduje skolemizace, ktera odstrani existencni kvantifikatory a nahradi je Skolemovymi funkcemi nebo konstantami. Potom se matrix prevadi do CNF (konjunktivni normalni formy). Tento postup je zakladem rezolucni metody. Prakticka poznamka: Skolemizace zachovava splnitelnost, ne nutne ekvivalenci.

## Rezoluce a unifikace
Rezoluce v predikatove logice pracuje s klauzulemi v CNF, ale na rozdil od vyrokove logiky potrebuje unifikaci. Unifikace hleda substituci, ktera sjednoti literaly tak, aby se mohly zrusit. Po unifikaci lze provest rezolucni krok a ziskat novou klauzuli. Rezoluce se typicky pouziva jako dukaz nesplnitelnosti: pokud z klauzuli odvodime prazdnou klauzuli, dosli jsme ke sporu. Prakticka poznamka: Uved, ze unifikace je jadro automatizovanych dokazovacu v prvnim radu.

## Rozhodnutelnost a omezeni
Vyrokova logika je rozhodnutelna, ale predikatova logika prvniho radu obecne rozhodnutelna neni. To znamena, ze neexistuje algoritmus, ktery by pro kazdou formuli rozhodl, zda je platna. Existuji vsak rozhodnutelne fragmenty, napr. monadicka logika bez funkcniho symbolu nebo logika s omezenou domenou. V praxi se proto pouzivaji heuristiky, semanticke tabule a rezolucni strategie. Prakticka poznamka: Zdrazni rozdil v rozhodnutelnosti mezi vyrokovou a predikatovou logikou.

## Prakticke pouziti
Predikatova logika se pouziva v formalnich specifikacich, verifikaci software i v databazich. Relacni databaze jsou prirozene popsatelne jako predikaty a dotazy jako logicke formule. V oblasti umele inteligence se pouziva pro reprezentaci znalosti a odvozovani. V programovani se logicke jazyky jako Prolog opiraji o predikatovou logiku a rezoluci. Prakticka poznamka: Uved realny priklad, napr. formulaci integrity v databazi.

## Kratky priklad
Uvedme domenu studentu a kurzu. Predikat Student(x) rika, ze x je student, Kurz(y) ze y je kurz, a Navstevuje(x, y) ze x navstevuje y. Tvrzeni "Kazdy student navstevuje nejaky kurz" zapiseme jako FORALL x (Student(x) -> EXISTS y (Kurz(y) AND Navstevuje(x, y))). Tento zapis nelze vyjadrit ve vyrokove logice bez ztraty obecnosti. Prakticka poznamka: Tento priklad ukazuje silu kvantifikatoru.

## Shrnuti
Predikatova logika rozsiruje vyrokovou logiku o predikaty a kvantifikatory, takze umoznuje vyjadrit vztahy mezi objekty. Syntaxe urcuje dobre utvorene formule, semantika je dana interpretaci a ohodnocenim promennych. Kvantifikatory FORALL a EXISTS dramaticky meni vyznam formuli a jejich poradi je kriticke. Splnitelnost znamena existenci modelu, platnost znamena pravdu ve vsech interpretacich. Dedukce a inferencni pravidla poskytuji syntaktickou cestu k dokazum, zatimco semantika rika, kdy je tvrzeni skutecne pravdive. Pro automatizaci se pouziva prenexni tvar, skolemizace a rezoluce s unifikaci. Predikatova logika je vyjadrove silna, ale obecne nerozhodnutelna, proto se v praxi pracuje s omezenymi fragmenty a heuristikami. Je zakladnim nastrojem pro formalni specifikace, verifikaci a databazove dotazy a je klicovym krokem mezi vyrokovou logikou a pokrocilejsimi logickymi systemy. Prakticka poznamka: U zkousky zdurazni rozdil proti vyrokove logice a vyznam kvantifikatoru.

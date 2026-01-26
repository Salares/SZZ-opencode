# Syntakticka analyza bezkontextovych jazyku

## Uvod a motivace
Syntakticka analyza (parsing) je faze prekladu, ktera overuje, zda vstupni retezec patri do bezkontextoveho jazyka, a vytvari jeho syntaktickou strukturu. Navazuje na lexikalni analyzu a predchazi semanticke analyze. V praxi urcuje, zda je program syntakticky spravny, a vytvari strom, se kterym muze dalsi cast prekladace pracovat. Pro bezkontextove jazyky se pouzivaji dva zakladni pristupy: shora dolu (LL) a zdola nahoru (LR). Prakticka poznamka: U zkousky vzdy zmin, ze parser tvori strom nebo strukturu pravidel.

## Misto syntakticke analyzy v prekladu
V prekladaci se syntakticka analyza typicky nachazi mezi lexikalni analyzou a semantickou analyzou. Lexer prevede vstup na posloupnost tokenu, parser z nich vytvori hierarchickou strukturu a semanticka analyza pak kontroluje vyznam (napr. typy). Parser tedy nepracuje s jednotlivymi znaky, ale se symboly jazyka. Dulezite je, ze parser overuje pouze syntax, ne semantiku, takze "x = y +" je zachyceno uz na syntaxi, ale "x = true + 1" az na semantice. V praxi parser rozhoduje o tom, jak se bude dale generovat kod a jak se budou vyhodnocovat vyrazy. Prakticka poznamka: Uved, ze parser pracuje s tokeny a vytvari parse tree nebo AST.

## Bezkontextove gramatiky a jazyky
Bezkontextova gramatika (CFG) je ctverice (N, T, P, S), kde N je mnozina neterminalu, T terminalu, P produkci a S startovaci symbol. Jazyk generovany gramatikou obsahuje vsechny retezce terminalu, ktere lze odvodit ze startovaciho symbolu. Syntakticka analyza je problem zpetneho rozpoznani: k danemu retezci chceme najit derivaci a strom. Prakticka poznamka: Uved, ze gramatika je formalni specifikace syntaxe jazyka.

## Analyza a jednoznacnost gramatiky
Bezkontextova gramatika muze byt nejednoznacna, pokud pro stejny retezec existuje vice derivacnich stromu. To je problem zejmena u vyrazu s operatory, kde muze vzniknout ruzna asociativita. Jednoznacnost je zadouci, protoze parser pak produkuje jednoznacny strom. Pokud je gramatika nejednoznacna, casto se upravuje pomoci precedence a asociativity, nebo se pouzije omezeny podjazyk. U LL a LR parseru se nejednoznacnost projevuje konflikty v tabulkach. Prakticka poznamka: Konflikt v tabulce je prakticky signal nejednoznacnosti.

## Vzory navrhu gramatik
Pri navrhu gramatiky se casto pouziva rozdeleni na neterminaly pro jednotlive urovne precedence. Napriklad vyrazy se deli na Expr, Term a Factor, aby byla precedence operatoru zakodovana do gramatiky. Dalsim vzorem je explicitni neterminal pro opakovani, napr. List -> Item ListTail, ListTail -> Item ListTail | epsilon. Tento styl je vhodny pro LL parsery, protoze eliminuje levou rekurzi a pripravuje gramatiku pro prediktivni analyzu. V praxi se snazime navrhnout gramatiku tak, aby byla jednoznacna a snadno parsovatelna. Prakticka poznamka: Rozdeleni na Expr/Term/Factor je standardni vzor pro vyrazy.

## Syntakticky strom a derivace
Derivace je postupna aplikace produkci. Leva derivace vzdy expanduje nejlevejsi neterminal, prava derivace nejpravejsi. Parse tree (derivacni strom) zobrazuje strukturu vnoreni neterminalu. LL analyza odpovida leve derivaci, LR analyza odpovida prave derivaci, ale konstruuje ji v opacnem poradi. Stromy jsou dulezite pro dalsi faze prekladu, jako je semanticka analyza nebo generovani kodu. Prakticka poznamka: Zdrazni rozdil mezi derivaci a stromem.

## Parse tree vs AST
Parse tree presne odpovida gramatice a obsahuje vsechny neterminaly i terminaly. V praxi se casto zjednodusuje na abstraktni syntakticky strom (AST), ktery vynechava pomocne neterminaly a zavorky. AST je vhodnejsi pro dalsi zpracovani, napr. optimalizaci nebo generovani kodu. Parser muze bud primo generovat AST, nebo nejdriv parse tree a pak ho transformovat. Rozliseni je dulezite, protoze parse tree slouzi k overeni syntaxe, zatimco AST slouzi k semantice. Prakticka poznamka: Uved, ze AST je "cistena" forma parse tree.

## Gramatiky s epsilon pravidly
Epsilon pravidla jsou potreba pro volitelne casti jazyka, napriklad volitelne parametry nebo prazdne seznamy. Zpusobuji ale komplikace ve vypoctu FIRST/FOLLOW a pri tvorbe tabulek. Pri LL analyze je treba peclive sledovat, kdy epsilon vstupuje do FIRST a kdy se pak pouzije FOLLOW. U LR analyzy epsilon pravidla znamenaji redukce bez spotrebovani vstupu. Spravne zachazeni s epsilon je tedy klucove pro korektni parser. Prakticka poznamka: Epsilon pravidla jsou nejcastejsi zdroj chyb ve vypoctu FIRST/FOLLOW.

## LL analyza: shora dolu
LL parser postupuje od startovaciho symbolu smerem k vstupu. Nazev LL(k) znamena, ze se analyzuje zleva doprava a pro volbu pravidla se pouzije k symbolu nahledu. Nejcastsi je LL(1), kde staci jeden symbol. LL parser musi mit gramatiku bez leve rekurze a casto je nutna leva faktorizace. Prediktivni analyza pouziva tabulku, ktera na zaklade aktualniho neterminalu a vstupniho symbolu urci, ktere pravidlo se ma pouzit. Prakticka poznamka: LL parser umi predvidat dalsi pravidlo bez backtrackingu.

## LL(1) podminky a konstrukce
LL(1) gramatika musi splnit podminku, ze pro kazdy neterminal jsou FIRST mnoziny jednotlivych alternativ disjunktni a pokud se muze odvodit epsilon, FIRST a FOLLOW se nesmi prekryvat. To zajistuje, ze parser umi jednoznacne vybrat pravidlo podle jednoho symbolu nahledu. Pokud se podminka porusi, vznikne konflikt v tabulce. V praxi se konflikt resi levou faktorizaci nebo zmenou gramatiky. LL(1) je nejcastejsi, protoze se da snadno implementovat rekurzivnim sestupem. Prakticka poznamka: LL(1) = jednoznacna volba podle jednoho tokenu.

## FIRST a FOLLOW mnoziny
Pro konstrukci LL tabulek potrebujeme FIRST a FOLLOW mnoziny. FIRST(X) obsahuje terminaly, kterymi muze zacit retezec odvozeny z X. Pokud X muze odvodit epsilon, pak epsilon patri do FIRST(X). FOLLOW(A) obsahuje terminaly, ktere mohou bezprostredne nasledovat za neterminalem A v nejake derivaci. Tyto mnoziny pomahaji jednoznacne rozhodnout, ktere pravidlo aplikovat. Prakticka poznamka: Spravny vypocet FIRST/FOLLOW je zaklad LL(1) parseru.

## Vypocet FIRST a FOLLOW krok za krokem
FIRST se vypocita iterativne: pokud A -> a alpha, pak a patri do FIRST(A); pokud A -> B alpha, pak FIRST(B) je podmnozina FIRST(A) a pokud B muze odvodit epsilon, pokracuje se na dalsi symbol. FOLLOW se vypocita tak, ze pro kazde pravidlo A -> alpha B beta vlozime FIRST(beta) bez epsilon do FOLLOW(B), a pokud beta muze odvodit epsilon nebo je prazdne, pridame FOLLOW(A). Tento algoritmus se opakuje, dokud se mnoziny nemeni. Je to mechanicky postup, ktery se casto testuje u zkousky. Prakticka poznamka: Vypocet FIRST/FOLLOW je iterativni fixpoint.

## Algoritmus pro LL tabulku
Po vypoctu FIRST a FOLLOW se tabulka plni pravidly. Pro kazde pravidlo A -> alpha vlozime do M[A, a] toto pravidlo pro kazde a v FIRST(alpha) bez epsilon. Pokud epsilon je ve FIRST(alpha), vlozime pravidlo do M[A, b] pro kazde b ve FOLLOW(A). Pokud do jedne bunky spadne vice pravidel, gramatika neni LL(1). V praxi se tabulka casto reprezentuje jako asociativni mapa, aby se dala rychle generovat. Prakticka poznamka: Konflikt v tabulce znamena poruseni LL(1) podminek.

## Metoda rozkladovych tabulek
Tabulkova prediktivni analyza pouziva matici M[A, a], kde A je neterminal a a je terminal (nebo koncovy symbol). Pro kazde pravidlo A -> alpha se do tabulky zapisuji pozice podle FIRST(alpha); pokud alpha muze byt epsilon, pouzije se FOLLOW(A). Parser pak drzi zasobnik neterminalu a postupne je expanduje podle tabulky. Pokud v tabulce dojde ke konfliktu, gramatika neni LL(1). Prakticka poznamka: Konflikt v tabulce znamena nejednoznacnost pro LL(1).

## Rekurzivni sestup
Rekurzivni sestup je rucni implementace LL parseru, kde kazdy neterminal odpovida jedne procedure. Procedura precte vstup, zavola dalsi procedury pro neterminaly a kontroluje terminaly. Pokud je gramatika LL(1), parser muze rozhodovat podle jednoho nahledu. Rekurzivni sestup je jednoduchy, ale nefunguje pro gramatiky s levou rekurzi. V praxi je vhodny pro jednodussi jazyky a vyuku. Prakticka poznamka: Rekurzivni sestup je prakticka LL implementace.

## Prediktivni analyza a tabulka v behu
V tabulkove prediktivni analyze drzi parser zasobnik neterminalu a terminalu, ktery na zacatku obsahuje startovaci symbol. V kazdem kroku se porovnava vrchol zasobniku s aktualnim tokenem. Pokud je na vrcholu neterminal, parser se podiva do tabulky M[A, a] a nahradi neterminal pravou stranou pravidla. Pokud je na vrcholu terminal, musi se shodovat s tokenem, jinak je to syntakticka chyba. Tento algoritmus je deterministicky a snadno se implementuje v generatoru parseru. Prakticka poznamka: Tabulka rika, co dat na zasobnik, kdyz vidis neterminal a token.

## LR analyza: zdola nahoru
LR parser postupuje od vstupu k startovacimu symbolu. Oproti LL analyzuje zleva doprava, ale konstruuje prave derivace v opacnem poradi. Pouziva zasobnik a tabulky ACTION a GOTO. V kazdem kroku parser rozhoduje, zda provede posun (shift), redukci (reduce), prijeti (accept), nebo chybu. LR analyza zvladne sirsi tridu gramatik, vcetne leve rekurze, a je zakladem prumyslovych parseru. Prakticka poznamka: LR je robustni, ale slozitejsi na konstrukci.

## Stavovy automat LR
LR parsery se konstruuji pomoci automatu nad mnozinou LR polozek. Polozka je produkce s teckou, ktera rika, kde se parser nachazi. Prechody automatu odpovidaji posunu tecky pres symbol. Vysledkem je deterministicky automat, ze ktereho se generuji tabulky ACTION a GOTO. To je duvod, proc je LR analyza slozitejsi, ale dokaze zachytit sirsi tridu gramatik. Prakticka poznamka: LR tabulka je zhusteny popis automatu.

## LR polozky a uzavreni
LR polozka ma tvar A -> alpha . beta. Pokud je tecka pred neterminalem, je treba do stavu pridat polozky vsech pravidel pro tento neterminal, to se nazyva uzavreni (closure). Prechod do dalsiho stavu se provadi operaci goto, kdy se tecka posune pres symbol. Tento mechanismus je formalnim zakladem generovani tabulek. V LR(1) polozkach se navic sleduje lookahead, ktery zjemnuje rozhodovani o redukci. Prakticka poznamka: Uzavreni pridava vse, co muze parser na danem miste ocekavat.

## Konstrukce ACTION a GOTO
Tabulka ACTION obsahuje rozhodnuti pro terminaly: shift do stavu, reduce pravidlem, accept nebo error. Tabulka GOTO obsahuje prechody pro neterminaly. Pokud je v nejakem stavu LR polozka A -> alpha . a beta, pridame shift pro terminal a. Pokud je polozka A -> alpha . a s a terminal a, pridame reduce pro lookahead (v LR(1) podle lookaheadu, v SLR podle FOLLOW). Startovaci polozka s teckou na konci vede k accept. Prakticka poznamka: ACTION odpovida terminalum, GOTO neterminalum.

## Typy LR analyzatoru
LR analyzatory se lisi podle toho, kolik nahledu pouzivaji a jak vytvari tabulky. LR(0) nepouziva nahled, SLR(1) pouziva FOLLOW mnoziny, LALR(1) spojuje stavy LR(1) s podobnym jadrem a LR(1) je nejpresnejsi, ale nejvetsi. V praxi se casto pouziva LALR(1), protoze poskytuje dobry kompromis mezi velikosti tabulek a silou analyzy. Prakticka poznamka: Uved, ze LR(1) zahrnuje LALR(1), SLR(1) a LR(0).

## Rozdily SLR vs LALR vs LR
SLR(1) pouziva FOLLOW mnoziny pro rozhodovani o redukci, coz je hrubejsi odhad a muze generovat konflikty. LR(1) pouziva specificky lookahead pro kazdou polozku, proto je presnejsi, ale tabulky jsou velke. LALR(1) spojuje stavy s totoznym jadrem a snizuje velikost tabulek, ale muze zavest konflikty, ktere LR(1) nema. V praxi mnoho programovacich jazyku lze popsat LALR(1), proto se pouziva v nastrojich jako yacc nebo bison. Prakticka poznamka: LALR(1) je kompromis mezi velikosti a silou.

## Konflikty v LR tabulkach
V LR tabulkach mohou nastat konflikty shift/reduce nebo reduce/reduce. Shift/reduce konflikt znamena, ze parser nevi, zda posunout symbol nebo redukovat pravidlo. Reduce/reduce konflikt znamena, ze lze redukovat dvema ruznymi pravidly. Konflikty casto odpovidaji nejednoznacne gramatice nebo potrebam precedence a asociativity. V praxi se resi upravou gramatiky nebo doplnenim precedence pravidel. Prakticka poznamka: Konflikty jsou kladny indikator, ze gramatika neni pro danou LR tridu.

## Precedence a asociativita
Priklad konfliktu je vyrazova gramatika s operatory + a * bez precedence. Parser pak nevi, zda redukovat nebo posunout. V praxi se precedence operatoru zadava bud v gramatice (pomoci neterminalu pro urovne priority) nebo pomoci deklaraci precedence v generatorech parseru. Asociativita rika, zda se operatory vyhodnocuji zleva nebo zprava. Spravne nastavena precedence odstrani konflikty a zajisti spravny parse tree. Prakticka poznamka: Precedence je standardni reseni shift/reduce konfliktu.

## Chybova obnova
Parser by mel umet nejen detekovat chybu, ale take v ni pokracovat, aby zobrazil vice chyb naraz. V LL analyze se pouziva tzv. panic mode, kdy parser preskakuje tokeny az do bodu synchronizace, casto podle FOLLOW mnozin. V LR analyze se pouzivaji specialni pravidla pro error token nebo vyhazovani symbolu ze zasobniku. Chybova obnova je dulezita pro uzivatelskou praxi v prekladacich a IDE. Prakticka poznamka: FOLLOW mnozina je casto pouzita jako synchronizacni mnozina.

## Casova slozitost parseru
Deterministicke LL a LR parsery pracuji v linearnim case v delce vstupu, pokud je gramatika vhodna. To je dulezity rozdil oproti obecnym algoritmum pro CFG, jako je CYK nebo Earley, ktere maji vyssi slozitost, ale umi parsovat libovolne CFG. V praxi se tedy parsery pro programovaci jazyky navrhuji tak, aby spadaly do LL nebo LR trid. Prakticka poznamka: Linearni slozitost je hlavni duvod, proc se LL/LR pouziva v praxi.

## Upraveni gramatiky pro LL
LL analyza vyzaduje odstranit levou rekurzi a provest levou faktorizaci. Leva rekurze ma tvar A -> A alpha | beta a znemoznuje shora dolu analyzu. Odstranuje se zavednim pomocneho neterminalu A'. Leva faktorizace pomaha, kdyz vice pravidel sdili stejny prefix. Tato uprava zjednodusi rozhodovani v tabulce. Prakticka poznamka: Zmin, ze LR analyza leve rekurzi toleruje, LL nikoli.

## Odstraneni leve rekurze na prikladu
U gramatiky E -> E + T | T odstranime levou rekurzi takto: E -> T E' a E' -> + T E' | epsilon. Tato transformace zachovava jazyk, ale meni tvar stromu. Je to standardni krok pred LL analyzou. Dulezite je, aby se zachovala asociativita, pokud je to pozadovano. Prakticka poznamka: Vysledny neterminal E' shrnuje opakovani.

## Vlastnosti LL a LR jazyku
LL jazyky jsou podmnozinou LR jazyku, tedy kazdy LL(1) jazyk je i LR(1), ale ne naopak. LR gramatiky umi popsat vice realnych jazyku programovani. LL analyza je jednodussi na implementaci a pochopeni, zatimco LR analyza je robustnejsi a presnejsi. Z hlediska praktickeho pouziti jsou LL parsery casto generovany pro jednodussi jazyky, LR parsery pro slozitejsi. Prakticka poznamka: Uved, ze LL je vhodne pro rucni parsery, LR pro generatory.

## Vztah ke komplikovanym jazykum
V realnych programovacich jazycich se casto pouziva kombinace pristupu. Napriklad vyrazy lze parsovat LR metodou, zatimco vyssi struktury lze parsovat LL. Existuji i parsery s moznosti backtrackingu (PEG), ktere resi nektere limity LL/LR, ale za cenu jinych vlastnosti. To ukazuje, ze volba parseru je kompromis mezi vyjadrovaci silou, jednoduchosti implementace a vykonem. Prakticka poznamka: Uved, ze parser je navrhovy kompromis.

## Specialni algoritmy pro CFG
Pokud gramatika neni LL ani LR, lze stale pouzit obecne algoritmy. CYK algoritmus pracuje nad gramatikami v Chomskym normalnim tvaru a ma slozitost O(n^3). Earley parser umi zpracovat libovolne CFG a casto je rychlejsi v praxi, i kdyz v nejhorsim pripade je take kubicky. Tyto algoritmy se pouzivaji spis v teoretickych nebo specialnich jazycich, ne v klasickych prekladacich. Prakticka poznamka: CYK/Earley jsou obecne, ale pomalejsi.

## LL vs LR v praxi
LL analyza je casto pouzivana pro rucni parsery, kde je vyhoda jednoduchosti a citelnosti kodu. LR analyza se vyuziva v generatorech parseru a v industrialnich prekladacich, protoze zvlada vice konstrukci jazyka. Z hlediska vykonu jsou oba pristupy linearni v delce vstupu, pokud je gramatika vhodna. Rozdil je v priprave: LL vyzaduje upravu gramatiky, LR vyzaduje konstrukci automatu a tabulek. Prakticka poznamka: LL je jednodussi na implementaci, LR je silnejsi.

## Kratky priklad LL(1)
Predstavme si gramatiku S -> aA, A -> b | c. FIRST(A) = {b, c}, FOLLOW(A) obsahuje znak konce vstupu. V LL tabulce je pro neterminal A a nahled b jednoznacne pravidlo A -> b, pro c pravidlo A -> c. Parser tak bez backtrackingu rozpozna retezce "ab" nebo "ac". Prakticka poznamka: Jednoznacnost v tabulce je znakem LL(1).

## Priklad konstrukce LL tabulky
U gramatiky S -> aA, A -> b | epsilon mame FIRST(A) = {b, epsilon} a FOLLOW(A) = {$}. Do tabulky M[A, b] vlozime pravidlo A -> b, a protoze epsilon je v FIRST(A), vlozime A -> epsilon i do M[A, $]. Parser pak pri vstupu "a" a konci vstupu spravne zvoli epsilon. Tento priklad ukazuje, jak FOLLOW ovlivnuje tabulku. Prakticka poznamka: Epsilon pravidla vyplnuji tabulku podle FOLLOW.

## Priklad konfliktu v LL tabulce
U gramatiky S -> aA | aB se do bunky M[S, a] snazi vlozit dve pravidla. To znamena, ze parser pri nahledu "a" nevi, zda rozvijet A nebo B. Leva faktorizace to resi tak, ze se spolecny prefix vycte: S -> aS' a S' -> A | B. Po transformaci je tabulka jednoznacna. Tento priklad ukazuje, proc je faktorizace nutna. Prakticka poznamka: Konflikt v LL tabulce = dve pravidla v jedne bunce.

## Kratky priklad LR
U gramatiky E -> E + T | T, T -> id, je LL analyza problematicka kvuli leve rekurzi, ale LR analyza funguje prirozene. Parser bude posouvat symboly a redukovat podle pravidel, cimz postupne sestavi vyrazovy strom s levou asociativitou. Konflikty lze resit definici precedence a asociativity operatoru. Prakticka poznamka: Tento priklad ukazuje, proc se LR hodi pro vyrazy.

## Priklad LR redukci
Pro vstup "id + id" LR parser postupuje tak, ze posune id, zredukuje T -> id, pak zredukuje E -> T, posune +, posune id, zredukuje T -> id, a nakonec zredukuje E -> E + T. Tato sekvence odpovida prave derivaci v opacnem poradi. Na zasobniku se tak postupne sklada struktura vyrazu. Prakticka poznamka: LR redukuje od listu stromu k jeho koreni.

## Prakticka aplikace v nastrojich
V praxi se LL parsery objevuji v generatoru ANTLR, kde se casto pouziva LL(*) strategie s nekolika tokeny nahledu. LR parsery jsou typicke pro yacc a bison, ktere generuji LALR(1) tabulky. V realnych projektech je volba parseru spojena s pozadavky na jednoduchost, rozsiritelnost a podporu chybovych hlasek. Nastroje obvykle nabizeji deklarace precedence, aby se resily typicke konflikty u vyrazu. Prakticka poznamka: Uved konkretni nastroj, pokud se te na to nekdo zepta.

## Caste chyby u zkousky
Studenti casto zapominaji, ze LL parser nemuze mit levou rekurzi, nebo si pletou definici FIRST a FOLLOW. Dalsi chybou je zamenovani parseru a lexeru. U LR parseru byva problem rozlisit shift/reduce a reduce/reduce konflikt. Dulezite je umet vysvetlit, co konflikt znamena a jak se resi. U zkousky pomaha kratky priklad gramatiky s konfliktem a jeho odstraneni. Prakticka poznamka: Ukaz konflikt a reseni je casty pozadavek u zkousky.

## Shrnuti
Syntakticka analyza bezkontextovych jazyku overuje, zda retezec patri do jazyka, a vytvari strukturu parse tree. LL analyza je shora dolu, vyzaduje gramatiku bez leve rekurze a pouziva FIRST/FOLLOW mnoziny a prediktivni tabulky. LR analyza je zdola nahoru, pouziva ACTION/GOTO tabulky a zvlada sirsi tridu gramatik. Konflikty v tabulkach signalizuji nejednoznacnosti nebo potrebu upravy gramatiky. LL jazyky tvori podmnozinu LR jazyku, takze LR analyzatory jsou obecne silnejsi. Klicove pojmy jsou leve/prave derivace, FIRST a FOLLOW, metoda rozkladovych tabulek a vlastnosti LL a LR jazyku. Prakticka poznamka: U zkousky ukaz rozdil LL vs LR a vysvetli, jak se tvori tabulky.

## Kratke shrnuti pro zkousku
Pokud mas malo casu, zapamatuj si tento minimalni ramec: CFG definuje jazyk, parser overuje syntaxi a vytvari strom. LL analyza je shora dolu s FIRST/FOLLOW a tabulkou, potrebuje gramatiku bez leve rekurze. LR analyza je zdola nahoru s ACTION/GOTO tabulkami, zvlada vice gramatik, ale je slozitejsi. Konflikty signalizuji nejednoznacnost a resi se upravou gramatiky nebo precedence. Prakticka poznamka: Tento ramec staci na rychlou orientaci.

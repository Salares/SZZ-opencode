# Vyrokova logika

## Uvod a motivace
Vyrokova logika je zaklad formalniho mysleni. Popisuje, jak z pravdivych tvrzeni odvozovat dalsi tvrzeni a jak rozhodnout, zda je vyrok vzdy pravdivy. V informatice je zakladem pro navrh obvodu, verifikaci software a formalni dokazy. Je to nejjednodussi logicky system, ale uz na nem lze vysvetlit principy syntaxe, semantiky a dokazovani. Prakticka poznamka: U zkouzky zmin, ze vyrokova logika je formalni jazyk pro pravdu a nepravdu.

## Vyroky a propozicni promenne
Vyrok je tvrzeni, ktere je bud pravdive, nebo nepravdive. Propozicni promenne (p, q, r) zastupuji atomicke vyroky. Z nich se pomoci spojek skladaji slozitejsi formule. Vyrokova logika nezkouma vnitrni strukturu vyroku, pouze pracuje s jejich pravdivostnimi hodnotami. Prakticka poznamka: Uved, ze vyrokova logika je "plochy" model bez predikatu a kvantifikatoru.

## Syntaxe a dobre utvorene formule
Syntaxe urcuje, jak lze z promennych a spojek vytvorit dobre utvorene formule. Definujeme abecedu symbolu a pravidla tvorby. Napriklad, pokud je p formula, pak je i negace NOT p formula, a pokud jsou p a q formule, pak je (p AND q) formula. Syntaxe je ciste symbolicka a nezajima se o pravdivost. Prakticka poznamka: Uved, ze syntaxe rika, co je spravne napsana formula, ne co je pravdive.

## Logicke spojky
Zakladni spojky jsou negace (NOT), konjunkce (AND), disjunkce (OR), implikace (->) a ekvivalence (<->). Tyto spojky maji definovanou pravdivostni funkci. Implikace je false jen tehdy, kdyz je predpoklad pravda a zaver nepravda. Ekvivalence je pravdiva, kdyz maji obe strany stejnou hodnotu. Prakticka poznamka: Zdrazni, ze implikace neni totez jako kauzalita, ale formalni spojka.

## Semantika a ohodnoceni
Semantika prirazuje promennym pravdivostni hodnoty. Ohodnoceni je funkce, ktera kazde promenne priradi pravda nebo nepravda. Hodnota slozite formule se vypocita podle pravdivostnich tabulek spojek. Tim dostaneme formalni vyznam formule. Prakticka poznamka: Uved, ze semantika je "interpretace" formule v konkretnim ohodnoceni.

## Pravdivostni tabulky
Pravdivostni tabulka ukazuje hodnotu formule pro vsechna ohodnoceni. Pro n promennych ma tabulka 2^n radku. Tabulky se pouzivaji pro overeni platnosti, splnitelnosti a ekvivalence. Je to mechanicka, ale spolehliva metoda. Prakticka poznamka: Zmin, ze tabulky jsou vhodne pro male formule, ale rychle rostou.

## Logicke zakonitosti a ekvivalence
Mnoho formuli lze upravovat pomoci ekvivalencnich zakonu, jako jsou De Morganovy zakony, distributivita a idempotence. Ekvivalence znamena, ze dve formule maji stejnou pravdivostni tabulku. Tyto zakony jsou klicove pro prevod do normalnich forem. Prakticka poznamka: Uved, ze ekvivalence umoznuje prepis formule bez zmeny vyznamu.

## Negacni normalni forma
Negacni normalni forma (NNF) je tvar, kde negace stoji pouze pred atomickymi promennymi. K dosazeni NNF pouzijeme De Morganovy zakony a eliminaci implikace a ekvivalence. NNF je vychozi bod pro dalsi normalni formy. Prakticka poznamka: Zmin, ze NNF je prvni krok pri systematicke uprave formule.

## Disjunktivni normalni forma (DNF)
DNF je disjunkce konjunkci literalu. Kazda konjunkce odpovida jedne kombinaci, kde je formula pravdiva. DNF lze sestrojit z pravdivostni tabulky jako soucet vsech pravdivych radku. Je uzitecna pro splnitelnost. Prakticka poznamka: Uved, ze DNF je prirozena forma pro popis mnoziny splnujicich ohodnoceni.

## Konjunktivni normalni forma (CNF)
CNF je konjunkce disjunkci literalu. CNF lze ziskat z tabulky jako soucin vsech nepravdivych radku. CNF je zaklad pro SAT solvery a pro algoritmy splnitelnosti. Prakticka poznamka: Zmin, ze CNF je standardni vstup pro algoritmy SAT.

## Splnitelnost
Formula je splnitelna, pokud existuje ohodnoceni, kde je pravdiva. Pokud zadne ohodnoceni neexistuje, jde o kontradikci. Splnitelnost je klicova v informatice, protoze mnoho problemu lze prevest na SAT. Prakticka poznamka: Uved, ze splnitelnost rika, zda existuje aspon jedno reseni.

## Platnost a tautologie
Formula je platna, pokud je pravdiva pro vsechna ohodnoceni. Platna formula se nazyva tautologie. Opakem je kontradikce, ktera je vzdy nepravdiva. Platnost lze overit pravdivostni tabulkou nebo pomoci dokazovacich pravidel. Prakticka poznamka: Zmin, ze platnost je silnejsi vlastnost nez splnitelnost.

## Logicke dusledky
Vyrok B je logicky dusledek vyroku A, pokud pro kazde ohodnoceni, kde je A pravdivy, je pravdivy i B. To je formalni vztah mezi formulami. Logicky dusledek se znaci A |= B. Prakticka poznamka: Uved, ze logicky dusledek je semanticky pojem.

## Dedukce a inferencni pravidla
Dedukce je syntakticky proces odvozovani formule z jinych formuli. Klasicke pravidlo je modus ponens: z p a (p -> q) plyne q. Dalsi pravidla jsou modus tollens, substituce a rezoluce. Dedukce je formalni dokaz, ktery lze kontrolovat mechanicky. Prakticka poznamka: Zmin, ze dedukce je syntakticka, ne semanticka.

## Spravnost a uplnost
Logicky system je spravny (sound), pokud vse, co lze dokazat, je platne. Je uplny (complete), pokud kazda platna formula je dokazatelna. Vyrokova logika je jak spravna, tak uplna. To je dulezite pro automatizovane dokazovani. Prakticka poznamka: Uved, ze soundness a completeness spojuji syntaxi a semantiku.

## Vyrokova logika a obvody
Vyrokove formule se pouzivaji k navrhu logickych obvodu. AND, OR, NOT odpovidaji hradlum. CNF a DNF jsou prirozene pro implementaci logiky. Splnitelnost odpovida existenci vstupu, ktery aktivuje obvod. Prakticka poznamka: Zmin, ze logika a digitalni obvody jsou dve strany jednoho formalismu.

## Prakticky priklad prevodu
Predstavme si formuli (p -> q) AND NOT q. Nejdrive odstranime implikaci: (NOT p OR q) AND NOT q. Pak lze videt, ze je ekvivalentni NOT p AND NOT q. Tento postup ukazuje praci s ekvivalencemi a normalnimi formami. Prakticka poznamka: Uved kratky priklad prevodu, aby bylo jasne, ze umis s formuli pracovat.

## Literaly a klauzule
Literal je promenna nebo jeji negace. Klauzule je disjunkce literalu. CNF je pak konjunkce klauzuli. Tyto pojmy jsou dulezite pro SAT a rezoluci. Pokud mluvis o CNF, mluvis vlastne o soustave klauzuli, ktere musi byt vsechny splnene. Prakticka poznamka: Uved, ze klauzule je zakladni jednotka pro SAT solvery.

## Priorita spojek a zavorky
Spojky maji urcenou prioritu: negace ma nejvyssi, pak konjunkce, pak disjunkce, potom implikace a ekvivalence. Zavorky tuto prioritu prebiji. Spravna interpretace priority je dulezita pro jednoznacnost formule. V praxi je vhodne zavorkovat explicitne, aby nevznikla nejasnost. Prakticka poznamka: Zmin, ze pri odvozovani je lepsi psat zavorky i kdyz nejsou nutne.

## Dualita v logice
Princip duality rika, ze kdyz zamenime AND a OR a zaroven pravdu a nepravdu, dostaneme dualni vyrok. Mnoho logickych zakonu ma dualni podobu. Dualita pomaha rychle odvozovat nove identity. Prakticka poznamka: Uved, ze dualita je mentalni nastroj pro rychle prepisy.

## Ekvivalencni zakony detailne
Mezi zakladni zakony patri komutativita, asociativita, distributivita, idempotence a absorpce. Tyto zakony umoznuji prepis formuli a jejich zjednoduseni. De Morganovy zakony popisuji vztah mezi negaci a spojkami. Prakticka poznamka: Uved, ze distributivita je klicova pro prevod do CNF a DNF.

## Prevod do CNF krok za krokem
Standardni postup prevodu do CNF zahrnuje odstraneni implikace, posun negaci dovnitr (NNF), a pote distributivitu OR pres AND. Tento postup je mechanicky, ale muze exponencialne zvetsit formuli. V praxi se proto pouziva Tseitinova transformace, ktera zavadi pomocne promenne a zachova velikost. Prakticka poznamka: Zmin, ze Tseitinova transformace zachova splnitelnost a je vhodna pro SAT.

## Rezoluce
Rezoluce je dedukcni pravidlo pouzivane pro CNF. Z klauzuli (A OR p) a (B OR NOT p) lze odvodit (A OR B). Rezoluce se pouziva pro dokaz neplatnosti nebo nesplnitelnosti. Je to zaklad mnoha automatizovanych dokazovacu. Prakticka poznamka: Uved, ze rezoluce pracuje nad klauzulemi a hleda konflikt.

## SAT problem
SAT je problem rozhodnout, zda je formula splnitelna. Je to prvni NP-uplny problem a klicovy pro slozitost. V praxi se SAT pouziva pro verifikaci a planovani. CNF je standardni vstup pro SAT solvery. Prakticka poznamka: Zmin, ze SAT se resi efektivne pro mnoho realnych instanci, i kdyz je NP-uplny.

## Modely a mnozina modelu
Model formule je ohodnoceni, ktere ji splnuje. Mnozina modelu urcuje, kdy je formula pravdiva. DNF lze chapat jako popis mnoziny modelu, CNF jako popis omezeni. Tento pohled je uzitecny pro pochopeni splnitelnosti. Prakticka poznamka: Uved, ze model je konkretni ohodnoceni, ne abstraktni tvrzeni.

## Semanticke tabule
Semanticke tabule (tableaux) jsou metoda dokazovani platnosti nebo splnitelnosti. Rozkladame formuli podle spojek na vetve ohodnoceni. Pokud kazda vetev vede ke sporu, formula je platna. Tato metoda je intuitivni a propojuje syntaxi se semantikou. Prakticka poznamka: Zmin, ze tabule jsou alternativou k rezoluci pro dokaz neplatnosti.

## Logika a programovani
Vyrokova logika popisuje podminky v programech. If, while a assert lze chapat jako formule. Normalni formy pomahaji pri optimalizaci podminek a pri testovani. V verifikaci se kontroluje, zda jsou podminky konzistentni a splnitelne. Prakticka poznamka: Uved, ze logika je formalni zaklad pro podminky v kodu.

## Logika a obvody detailne
V digitalnich obvodech odpovida vyrokova logika spojeni hradel. DNF odpovida souctu soucinu, CNF soucinu souctu. Minimalizace logiky vede k jednodussim obvodum. Karnaughovy mapy jsou graficka metoda pro zjednoduseni. Prakticka poznamka: Zmin, ze zjednoduseni formule znamena mene hradel a mensi zpozdeni.

## Prakticke omezeni a zameny pojmu
Studenti casto zamenuji splnitelnost a platnost, nebo pletou implikaci s ekvivalenci. Dalsi chyby vznikaji pri praci s negaci a s hranicemi priority spojek. Pri zkousce je dobre tyto rozdily explicitne zduraznit. Prakticka poznamka: Uved, ze platnost je "pro vsechna ohodnoceni", splnitelnost jen "pro nejake".

## Tautologie, kontradikce a kontingence
Tautologie je formula pravdiva ve vsech ohodnocenich, kontradikce je nepravdiva ve vsech ohodnocenich. Kontingence je formula, ktera je pravdiva v nekterych ohodnocenich a nepravdiva v jinych. Tyto tri kategorie jsou zakladnim rozdelenim formuli. Poznani kategorie pomaha pri argumentaci a pri dokazovani. Prakticka poznamka: Zmin, ze kontradikce znamena, ze formula je nesplnitelna.

## Implikace a ekvivalence jako prepis
Implikaci lze prepsat jako NOT p OR q, ekvivalenci jako (p -> q) AND (q -> p). Tento prepis je zaklad pro prevod do normalnich forem. Implikace je formalni operator a nema casovy nebo kauzalni vyznam. Prakticka poznamka: Uved, ze implikaci lze vzdy nahradit disjunkci s negaci.

## Pravdivostni tabulky v dukazu
Pravdivostni tabulky jsou mechanicky zpusob, jak overit platnost nebo ekvivalenci. Pro n promennych je treba 2^n radku. To je vypocetne narocne, ale pro male formule je to nejjistejsi metoda. V praxi se tabulky pouzivaji pri vyuce a kontrole. Prakticka poznamka: Zmin, ze tabulka je univerzalni, ale rychle roste s poctem promennych.

## Rozhodovaci procedury
Vyrokova logika ma rozhodovaci procedury, ktere vzdy skonci. Patri sem pravdivostni tabulky, rezoluce, DPLL a SAT solvery. To znamena, ze platnost a splnitelnost jsou rozhodnutelne. V praxi se pouzivaji efektivnejsi algoritmy nez tabulky. Prakticka poznamka: Uved, ze vyrokova logika je rozhodnutelna, na rozdil od nekterych vyssich logik.

## Velikost normalnich forem
Prevody do CNF nebo DNF mohou zvetsit formuli exponencialne. To je dulezite pri automatizaci, proto se pouzivaji transformace, ktere zachovaji velikost, napr. Tseitin. CNF je standard pro SAT, DNF je vhodna pro enumeraci modelu. Prakticka poznamka: Zmin, ze prevod do DNF muze byt velmi velky a v praxi se nedela pro velke formule.

## Logicke zjednodusovani
Zjednodusovani formule pomaha pri dedukci i pri implementaci obvodu. Pouzivaji se zakony idempotence, absorpce a distributivity. Cilem je snizit pocet literalu a spojek. V praxi to vede k mensim obvodum a rychlejsim vyhodnocenim. Prakticka poznamka: Uved, ze zjednoduseni je mechanicke, ale vyzaduje peclivost.

## Dualni formy a normalizace
Kazda formula ma dualni podobu, kde se prohazuji AND a OR. Dualita pomaha pochopit vztah mezi CNF a DNF. Normalizace je proces, jak prevest formuli do standardniho tvaru. Tyto koncepty zjednodusuji dalsi zpracovani. Prakticka poznamka: Zmin, ze dualita je formalni symetrie, ne nova logika.

## Syntakticky vs semanticky pohled
Syntakticky pohled se soustredi na symboly a pravidla odvozovani, semanticky pohled na pravdivost v modelu. Dedukce je syntakticka, logicky dusledek je semanticky. Oba pohledy se spojuji v soundness a completeness. Prakticka poznamka: Uved, ze dokaz je syntakticky objekt, ale jeho spravnost je semanticka.

## Logika a constraint solving
Vyrokova logika je zaklad pro constraint solving, kde popisujeme omezeni jako formule. SAT solver pak hleda ohodnoceni, ktere omezeni splni. Tento pristup se pouziva v planovani, konfiguraci a verifikaci. Prakticka poznamka: Zmin, ze logika je prakticky nastroj pro reseni kombinatorickych uloh.

## Semanticky dusledek na prikladu
Uvedme formuli p AND (p -> q). Z teto formule plyne q, protoze v kazdem ohodnoceni, kde je predpoklad pravdivy, musi byt pravdivy i zaver. To je semanticky dusledek. Syntakticky jej dokazeme modus ponens. Tento priklad ukazuje, jak se semanticky a syntakticky pohled spojuji. Prakticka poznamka: Uved, ze semanticky dusledek lze overit tabulkou, dedukce je rychlejsi.

## Rezolucni dokaz na prikladu
Prokazme nesplnitelnost formule (p) AND (NOT p OR q) AND (NOT q). Klauzule jsou {p}, {NOT p, q}, {NOT q}. Rezoluci {p} s {NOT p, q} ziskame {q}. Rezoluci {q} s {NOT q} ziskame prazdnou klauzuli, tedy spor. To znamena, ze formule je nesplnitelna. Prakticka poznamka: Uved, ze prazdna klauzule v rezoluci znamena nesplnitelnost.

## CNF a DNF v obvodech
DNF odpovida souctu soucinu, CNF soucinu souctu. V obvodech to znamena ruzne struktury hradel. DNF vede k paralelnim AND blokum a nasledne OR, CNF naopak. Volba tvaru ovlivnuje pocet hradel a hloubku obvodu. Prakticka poznamka: Zmin, ze zjednoduseni formule znamena mene hradel a rychlejsi obvod.

## Ekvivalence overena tabulkou
Ekvivalenci dvou formuli lze overit pravdivostni tabulkou. Pokud maji stejne hodnoty ve vsech radcich, jsou ekvivalentni. Napriklad p -> q je ekvivalentni NOT p OR q. Tento postup je mechanicky, ale spolehlivy. Prakticka poznamka: Uved, ze tabulka je jistota, ale pouzitelna jen pro male formule.

## Slozitost SAT
SAT je NP-uplny problem, ale v praxi se resi efektivne pro mnoho instanci. To je duvod, proc se vyrokova logika pouziva v prumyslovych nastrojich. Slozitost roste s poctem promennych, ale chytre heuristiky dramaticky zlepsuji vykon. Prakticka poznamka: Zmin, ze NP-uplnost neznamena, ze je SAT vzdy neresitelny.

## Historie a aplikace
Vyrokova logika vznikla v 19. stoleti a stala se zakladem formalni logiky. V informatice se pouziva v navrhu obvodu, v programovani (podminky), ve verifikaci a v databazich. Je to zakladni nastroj formalniho modelovani. Prakticka poznamka: Uved, ze vyrokova logika je historicky zaklad formalni informatiky.

## Funkcni uplnost
Spojkovy system je funkcne uplny, pokud z nej lze vyjadrit vsechny pravdivostni funkce. Napriklad spojka NAND nebo NOR je funkcne uplna. To znamena, ze vsechny ostatni spojky lze vyjadrit pouze pomoci jedne spojky. V praxi to je dulezite pro navrh obvodu. Prakticka poznamka: Zmin, ze funkcni uplnost vysvetluje, proc lze postavit obvod jen z NAND.

## Minimalizace formuli
Minimalizace logickych formuli znamena snizit pocet spojek nebo literalu. Pouzivaji se ekvivalencni zakony, Karnaughovy mapy nebo algoritmy jako Quine-McCluskey. Minimalizace je dulezita pro optimalizaci obvodu a rychlost vyhodnoceni. Prakticka poznamka: Uved, ze minimalizace znamena mene hradel a mensi zpozdeni.

## Dukaz sporem
Dukaz sporem v logice znamena, ze predpokladame negaci tvrzeni a odvodime kontradikci. Pokud se dostaneme ke sporu, puvodni tvrzeni je platne. V vyrokove logice se to casto realizuje jako dokaz nesplnitelnosti CNF. Prakticka poznamka: Zmin, ze dukaz sporem je semanticky silny a snadno se formalizuje rezoluci.

## Logika v reprezentaci znalosti
Vyrokova logika se pouziva pro popis jednoduchych znalostnich bazi. Fakta jsou formule a inference je dedukce. V praxi je ale vyrokova logika omezena, protoze neobsahuje kvantifikatory, nicmene pro male systemy je uzitecna. Prakticka poznamka: Uved, ze vyrokova logika je zaklad, ale slozite vztahy vyzaduji predikatovou logiku.

## De Morganovy zakony v praxi
De Morganovy zakony rikai, ze negace konjunkce je disjunkce negaci, a negace disjunkce je konjunkce negaci. Tyto zakony jsou klicove pro posun negace dovnitr formule. V praxi se pouzivaji pri prevodu do NNF a CNF. Bez nich by nebylo mozne normalni formy systematicky konstruovat. Prakticka poznamka: Zmin, ze De Morgan je standardni pravidlo pro praci s negaci.

## DPLL a search
DPLL je klasicky algoritmus pro SAT. Pouziva backtracking, jednotkove klauzule a ciste literaly. Je to prakticky zaklad modernich SAT solveru. Algoritmus ukazuje, ze i kdyz je SAT teoreticky tezky, prakticky lze resit mnoho instanci. Prakticka poznamka: Uved, ze DPLL kombinuje logicke pravidla a prohledavani.

## Priklad zjednoduseni formule
Uvedme formuli (p AND q) OR (p AND NOT q). Pomoci distributivity ji prepiseme na p AND (q OR NOT q), a protoze (q OR NOT q) je tautologie, dostaneme p. Tento priklad ukazuje, jak ekvivalencni zakony vedou k minimalizaci. Prakticka poznamka: Zmin, ze zjednoduseni casto odhali, ze cast formule je tautologie.

## Rezoluce vs DPLL
Rezoluce je ciste logicke pravidlo, ktere pracuje s klauzulemi. DPLL je algorithmic approach, ktery kombinuje logicka pravidla s backtrackingem. Rezoluce se hodi pro dokaz neplatnosti, DPLL pro nalezeni modelu. Oba pristupy jsou zaklad modernich solveru. Prakticka poznamka: Uved, ze rezoluce hleda spor, zatimco DPLL hleda konkretni ohodnoceni.

## Logika a constraint programming
Constraint programming formuluje problem jako sadu omezeni. V jednoduchych pripadech jsou omezeni propozicni formule. SAT solver pak hleda model, ktery omezeni splni. Tento pristup se pouziva v rozvrhu, konfiguraci a planovani. Ukazuje, ze vyrokova logika je nejen teoreticka, ale i prakticky nastroj. Prakticka poznamka: Zmin, ze logicke omezeni lze prevadet na SAT a resit automaticky.

## Logika a matematicka rigoroznost
Vyrokova logika uci presnemu mysleni. Definuje jasna pravidla a zabranuje nejednoznacnostem, ktere se v beznem jazyce objevuji. To je dulezite v informatice, kde potrebujeme presne specifikace a formalni dokaz. Logika ukazuje, jak z malych pravidel vznikne silny system. Prakticka poznamka: Uved, ze formalni jazyk odstranuje nejasnosti a usnadnuje automatizaci.

## Shrnuti
Vyrokova logika formalizuje pravdivost tvrzeni pomoci syntaxe a semantiky. Normalni formy CNF a DNF umoznuji systematicke zpracovani, splnitelnost a platnost jsou zakladni vlastnosti formuli. Dedukce poskytuje syntaktickou cestu k odvozovani, zatimco semantika kontroluje pravdivost. V praxi se vyrokova logika pouziva jako most mezi jazykem a algoritmy. Pokud umis formulovat problem jako logickou formuli, muzes ho analyzovat pomoci SAT nebo rezoluce. Dulezite je take rozlisit, kdy je formula platna, kdy pouze splnitelna a kdy je kontradikce. Tyto rozdily rozhoduji o tom, zda ma problem reseni a zda je reseni jednoznacne. Kdyz ovladas ekvivalencni zakony a normalni formy, muzes formule zjednodusit a usetrit vypocet. To je dulezite ve verifikaci, kde i mala chyba v logice muze znamenat chybny zaver. Vyrokova logika je tedy nejen teorie, ale prakticky nastroj pro kontrolu spravnosti. V praxi se vyplati pamatovat na rozdil mezi syntaktickym dokazem a semantickym vyznamem. Pokud dokazujes, musis pracovat s pravidly, ale spravnost overuje semantika. Tato vazba je jadrem soundness a completeness. Kdyz ji pochopis, snadneji vysvetlis, proc dedukce odpovida pravdivosti. Navic se vyrokova logika casto pouziva jako prvni krok k predikatove logice a teorii dokazovani, proto je dulezite ji ovladat bez mezer. Pri zkousce pomaha uvedeni jednoducheho prikladu, kde ukazes prevod do CNF a pouzijes modus ponens. To potvrdi, ze rozumis jak syntaxi, tak semantice a odvozovani v praxi i v teorii a umis to jasne vysvetlit. Prakticka poznamka: Pokud umis vysvetlit rozdil mezi splnitelnosti a platnosti a prevest formuli do CNF, mas jadro tematu.

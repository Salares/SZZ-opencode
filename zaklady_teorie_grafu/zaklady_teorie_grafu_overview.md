# Zaklady teorie grafu

## Uvod a motivace
Teorie grafu popisuje vztahy mezi objekty pomoci vrcholu a hran. Je to univerzalni jazyk pro sitove problemy, a proto se pouziva v informatice, doprave, biologii i sociologii. Kdyz mame objekty a vazby, grafy nam umozni tyto vazby formalne uchopit. V praxi to muze byt sit pocitacu, mapa silnic nebo propojeni mezi lidmi. Dulezite je, ze grafy umoznuji analyzovat strukturu, hledat cesty a popisovat vlastnosti site. Prakticka poznamka: U zkouzky zdurazni, ze graf je model vztahu, ne jen geometricky obrazek.

## Definice grafu
Graf G = (V, E) se sklada z mnoziny vrcholu V a mnoziny hran E. Hrana spojuje dva vrcholy a muze byt orientovana nebo neorientovana. V teorii grafu je dulezite rozlisit, zda hrana muze byt smycka (vrchol spojen sam se sebou) a zda mohou existovat vice hrany mezi stejnymi vrcholy. Tato definice je zakladni a umoznuje presne definovat dalsi pojmy. Prakticka poznamka: Uved, ze volba typu grafu (jednoduchy, multigraf) ovlivnuje interpretaci vsech dalsich vlastnosti.

## Orientovane a neorientovane grafy
V neorientovanem grafu hrany nemaji smer a vazba je obousmerna. V orientovanem grafu (digrafu) maji hrany smer a vztah je jednostranny. To je dulezite napriklad v sitich, kde jedna cesta je povolena jen jednim smerem. U orientovaneho grafu rozlisujeme vstupni a vystupni stupen vrcholu. Volba orientace ma dopad na definici cest a cyklu. Prakticka poznamka: Uved, ze orientovany graf je prirozeny pro zavislosti a precedence.

## Jednoduchy graf, multigraf a pseudograf
Jednoduchy graf nema smycky ani vice hran mezi stejnymi vrcholy. Multigraf umoznuje vice hran, ale obvykle bez smycek. Pseudograf dovoluje i smycky. Tyto rozdily jsou dulezite pro modelovani, napr. v doprave muzeme mit vice silnic mezi stejnymi mesty, coz je multigraf. Smycky se hodi napriklad pri modelovani internich vazeb. Prakticka poznamka: Uved, ze jednoduchy graf je nejcastejsi ve vyuce, ale multigraf je blizsi realite.

## Reprezentace grafu
Grafy lze reprezentovat vice zpusoby. Matice sousednosti je n x n matice, kde prvek urcuje, zda mezi vrcholy existuje hrana. Je vhodna pro huste grafy a rychle testy existence hrany. Seznam sousedu uklada pro kazdy vrchol seznam hran, coz je pametove vyhodne pro ridke grafy. Matice incidence popisuje vztah vrchol-hrana a je uzitecna v teorii. V praxi se casteji pouzivaji seznamy, protoze skutecne site jsou casto ridke. Prakticka poznamka: Uved, ze volba reprezentace ovlivnuje slozitost algoritmu.

## Souvislost a komponenty
Graf je souvisly, pokud existuje cesta mezi kazdou dvojici vrcholu. Pokud ne, graf se rozpadne na komponenty souvislosti. Komponenty jsou maximalni souvisle podgrafy. V orientovanych grafech rozlisujeme silnou a slabou souvislost. Souvislost je klicova pro analzu site, protoze rika, zda jsou vsechny uzly propojene. Prakticka poznamka: Uved, ze v neorientovanem grafu souvislost zjistis pomoci DFS nebo BFS.

## Cesty, kruhy a cykly
Cesta je posloupnost hran, ktera spojuje dva vrcholy. Delka cesty je pocet hran. Kruhy a cykly jsou cesty, ktere zacinaji a konci ve stejnem vrcholu. Cyklus bez opakovani vrcholu je zakladni struktura, ktera urcuje, zda graf je strom nebo ne. V orientovanem grafu rozlisujeme orientovane cykly. Prakticka poznamka: Zmin, ze cykly jsou klicove pro detekci chyb v zaleznostech.

## Stromy a lesy
Strom je souvisly graf bez cyklu. Ma n-1 hran, pokud ma n vrcholu. Stromy se pouzivaji v hierarchickych strukturach, napr. souborove systemy. Les je mnozina stromu, tedy graf bez cyklu, ale nemusi byt souvisly. Stromy maji mnoho uzitecnych vlastnosti, napr. existuje prave jedna cesta mezi kazdou dvojici vrcholu. Prakticka poznamka: Uved, ze vlastnost n-1 hran je rychla kontrola, zda graf muze byt strom.

## Klasifikace podle stupne a regularity
Stupen vrcholu je pocet hran, ktere s nim sousedi. Graf je k-regularni, pokud ma kazdy vrchol stupen k. Regularita je dulezita v sitich, kde se snazime o rovnomernou zatez. U orientovaneho grafu rozlisujeme vstupni a vystupni stupen. Stupen je take zakladni informace pro analyzu skore grafu. Prakticka poznamka: Uved, ze regularni graf ma symetrickou strukturu a casto se snadno analyzuje.

## Typy grafu: cesta, kruh, kompletni graf
Klasicke typy grafu jsou cesta (path), kruh (cycle) a kompletni graf. Cesta je graf, kde vrcholy jsou spojeny do linie. Kruh je cesta, kde se konce spoji. Kompletni graf K_n ma hranu mezi kazdou dvojici vrcholu. Tyto grafy slouzi jako zakladni priklady a referencni struktury. Prakticka poznamka: Uved, ze kompletni graf ma n(n-1)/2 hran, coz ukazuje, jak rychle roste hustota.

## Bipartitni grafy
Bipartitni grafy maji vrcholy rozdelene do dvou disjunktnich mnozin a hrany vedou jen mezi nimi. Typickym prikladem je prirazeni studentu ke kurzu nebo pracovnich pozic. Bipartitni grafy nemaji lichy cyklus, coz je jejich charakteristicka vlastnost. V praxi se u nich resi problem parovani. Prakticka poznamka: Zmin, ze test bipartitnosti lze provest dvoubarevnym BFS.

## Skore grafu a handshake lemma
Skore grafu je posloupnost stupnu vsech vrcholu. Dulezita vlastnost je, ze soucet stupnu je 2|E| v neorientovanem grafu (handshake lemma). V orientovanem grafu je soucet vstupnich stupnu rovny souctu vystupnich stupnu. Skore grafu slouzi k rychlym kontrolam, napr. zda je graf mozny. Prakticka poznamka: Uved, ze handshake lemma je rychla kontrola spravnosti poctu hran.

## Grafovatelnost stupnove posloupnosti
Ne kazda posloupnost cisel muze byt skorem grafu. Existuji kriteria, jako je Erdos-Gallai nebo Havel-Hakimi, ktera urcuji, zda je posloupnost grafovatelna. I kdyz je to pokrocilejsi tema, ukazuje, ze skore grafu neni libovolne. Prakticka poznamka: Uved, ze kazdy graf ma skore, ale ne kazde skore ma graf.

## Podgrafy a indukovane podgrafy
Podgraf je graf, ktery vznikne vyberem podmnoziny vrcholu a hran. Indukovany podgraf obsahuje vsechny hrany mezi vybranymi vrcholy. Castecny podgraf naopak muze obsahovat jen nektere hrany. Podgrafy se pouzivaji pri analyzach lokalnich vlastnosti a pri hledani specifickych struktur, jako jsou kliky nebo cesty. Prakticka poznamka: Uved, ze indukovany podgraf je prirozena volba, kdyz vybiras jen vrcholy.

## Podgrafy v praxi
V realnych sitich casto analyzujeme jen cast grafu, napriklad podsit v pocitacove siti. Podgrafy umoznuji soustredit se na relevantni cast bez ztraty formalniho ramce. V biologii se analyzuji podgrafy proteinovych siti, v sociologii komunity. Prakticka poznamka: Zmin, ze podgrafy jsou nastroj pro lokalni analyzu bez ztraty struktury.

## Reprezentace a slozitost algoritmu
Volba reprezentace ovlivnuje slozitost BFS, DFS, hledani hran i pametove naroky. Matice sousednosti ma O(n^2) pamet, ale O(1) dotaz na hranu. Seznam sousedu ma O(n + m) pamet a je vyhodny pro ridke grafy. V praxi se volba dela podle hustoty grafu a typu operaci. Prakticka poznamka: Uved, ze pro ridke grafy je seznam sousedu standardni volba.

## Prakticky priklad grafu
Uvedme graf mest a silnic. Vrcholy jsou mesta, hrany jsou silnice. Pokud jsou silnice jednosmerne, graf je orientovany. Skore grafu udava pocet silnic vedoucich z mesta. Podgraf muze reprezentovat jeden region. Tento priklad ukazuje, jak grafy zjednodusuji realne problemy. Prakticka poznamka: Ukaz, ze grafy umoznuji formalni analyzu tras a dostupnosti.

## Vztah k algoritmum
Grafova struktura vede k algoritmum jako DFS, BFS, hledani nejkratsi cesty nebo detekce cyklu. I kdyz nejsou v zakladnim seznamu, ukazuji, proc se grafy studuji. Bez grafove teorie by nebylo mozne analyzovat site nebo optimalizovat trasy. Prakticka poznamka: Zmin, ze grafy jsou zakladni model pro mnoho algoritmu v informatice.

## Hustota grafu
Hustota grafu rika, jak blizko je graf k kompletni strukture. Pro neorientovany graf s n vrcholy je maximalni pocet hran n(n-1)/2. Hustota je pomer skutecnych hran k tomuto maximu. Ridke grafy maji malo hran, huste grafy jich maji mnoho. Hustota ovlivnuje volbu reprezentace i slozitost algoritmu. Napriklad seznam sousedu je vhodny pro ridke grafy, matice sousednosti pro huste. Prakticka poznamka: Uved, ze hustota je hlavni kriterium pro volbu datove struktury grafu.

## Matice sousednosti detailne
Matice sousednosti je ciselna matice, kde prvek a_ij udava, zda existuje hrana mezi vrcholy i a j. U orientovaneho grafu neni matice nutne symetricka. Vyhodou je O(1) test existence hrany a jednoducha implementace, nevyhodou je pamet O(n^2). Matice sousednosti se hodi pro male nebo huste grafy a pro algoritmy vyzadujici rychle dotazy. Prakticka poznamka: Uved, ze u velkych ridkych grafu je matice sousednosti neefektivni.

## Seznam sousedu detailne
Seznam sousedu uklada pro kazdy vrchol seznam hran nebo sousednich vrcholu. Pametova slozitost je O(n + m), kde m je pocet hran. Tento pristup je vhodny pro ridke grafy a pro algoritmy jako DFS a BFS. Vyhodou je, ze muzeme rychle iterovat pres sousedy, nevyhodou je pomalejsi test existence konkretni hrany. Prakticka poznamka: Uved, ze seznam sousedu je standardni struktura pro grafove algoritmy v praxi.

## Matice incidence
Matice incidence ma radky jako vrcholy a sloupce jako hrany. Prvek urcuje, zda hrana incidentuje s vrcholem. U orientovaneho grafu se casto pouziva +1 a -1 podle smeru. Matice incidence je uzitecna v teoretickych ulohach a v linearnich metodach. V praxi se pouziva mene, ale pomaha pri formalnim popisu grafu. Prakticka poznamka: Zmin, ze matice incidence je vhodna pro algebraicke metody, ale ne pro beznou implementaci.

## Isomorfismus grafu
Dva grafy jsou izomorfni, pokud existuje prebijeni jejich vrcholu, ktere zachova hrany. Isomorfismus rika, ze grafy jsou strukturalne stejne, i kdyz jsou nakreslene jinak. V praxi to znamena, ze nezalezi na konkretni popisne, ale na vztazich. Problem isomorfismu je netrivialni a nema jednoduche reseni pro velke grafy. Prakticka poznamka: Uved, ze stejne skore grafu nezarucuje izomorfismus, ale je to prvni kontrola.

## Planarni grafy
Planarni grafy lze nakreslit do roviny bez krizeni hran. Planarita je dulezita v navrhu obvodu nebo map. Klasicke planarni grafy jsou strom a kruh, naopak kompletni graf K_5 je neplanarni. Existuji teoremy, ktere planarnost charakterizuji, ale v zaklade staci znat definici a priklad. Prakticka poznamka: Zmin, ze planarni grafy maji omezeni na pocet hran vzhledem k poctu vrcholu.

## Eulerovske grafy
Eulerovska cesta prochazi vsemi hranami prave jednou. Eulerovska kruznice je uzavrena varianta. U neorientovaneho grafu existuje Eulerovska kruznice, pokud jsou vsechny stupne sude a graf je souvisly. Tento pojem ukazuje spojeni mezi skore grafu a vlastnostmi cest. Prakticka poznamka: Uved, ze Eulerovske grafy resi problem "pojedu kazdou ulici prave jednou".

## Hamiltonovske grafy
Hamiltonovska cesta prochazi vsemi vrcholy prave jednou. Hamiltonovska kruznice je uzavrena varianta. Na rozdil od Eulerovskych grafu neexistuje jednoduche kriterium, kdy graf obsahuje Hamiltonovskou kruznici. V praxi je hledani Hamiltonovske cesty obtizne a souvisi s NP-uplnymi problemy. Prakticka poznamka: Zmin, ze Hamiltonovske problemy jsou obtiznejsi nez Eulerovske.

## Mosty a klouby
Most je hrana, jejimz odstraneni se graf rozpoji. Kloub je vrchol, jehoz odstraneni zvysi pocet komponent. Tyto prvky jsou dulezite pro analyzu spolehlivosti site, protoze ukazuji zranitelna mista. V praxi se pouzivaji pri navrhu redundance. Prakticka poznamka: Uved, ze mosty a klouby odhaluji body selhani v sitich.

## Grafove minor a podgrafy
Podgraf zachovava podmnozinu hran a vrcholu, zatimco minor vznika i kontrakci hran. I kdyz minor neni v zakladnim seznamu, pomaha pochopit hierarchii grafovych struktur. Podgrafy jsou prirozenejsi v prakticke analyze, minor se objevuje v teoretickych vetach. Prakticka poznamka: Uved, ze podgraf je jednodussi pojem, ale minor ukazuje hlubsi strukturu.

## Orientovane grafy detailne
U orientovaneho grafu ma kazda hrana smer. Pro vrchol definujeme vstupni stupen (pocet hran do vrcholu) a vystupni stupen (pocet hran z vrcholu). Tyto hodnoty se pouzivaji pri analyze toku, zavislosti a precedence. Orientovane grafy jsou prirozenym modelem pro precedence v algoritmech, kde jedna uloh musi predchazet druhou. Prakticka poznamka: Zmin, ze soucet vstupnich stupnu se rovna poctu hran a stejne plati pro vystupni stupne.

## Stupnova posloupnost a grafovatelnost
Stupnova posloupnost je skore grafu usporadane napr. sestupne. Ne kazda posloupnost je realizovatelna jako skore grafu. Algoritmus Havel-Hakimi postupne zkracuje posloupnost a overuje, zda lze sestrojit graf. To ukazuje, ze skore neni jen libovolna sada cisel. V praxi se to hodi pri generovani grafu se zadanymi stupni, napr. v simulacich socialnich siti. Prakticka poznamka: Uved, ze test grafovatelnosti je uzitecny, kdyz navrhujes sit s danou stupnovou distribuci.

## Vzdalenost a prumer grafu
Vzdalenost mezi vrcholy je delka nejkratsi cesty. Prumer grafu je maximalni vzdalenost mezi libovolnymi vrcholy. Tyto pojmy pomahaji popsat, jak "daleko" jsou uzly v siti. V sociologii se prumer grafu vztahuje k pojmu "maleho sveta". V informatice se vzdalenost pouziva pri navrhu routingu. Prakticka poznamka: Uved, ze vzdalenost je zakladem pro algoritmy nejkratsich cest.

## Bipartitni grafy a parovani
Bipartitni grafy casto slouzi k uloham prirazeni. Parovani je mnozina hran bez spolecnych vrcholu, ktera reprezentuje pary. Maximalni parovani rika, kolik prirazeni je mozne. I kdyz je to pokrocile, ukazuje to, proc jsou bipartitni grafy prakticky. V praxi to muze byt prirazeni studentu k projektum nebo pracovnich ukolu k lidem. Prakticka poznamka: Zmin, ze bipartitni grafy jsou prirozene pro prirazovaci problemy.

## Regularni grafy a symetrie
Regularni grafy maji stejny stupen u vsech vrcholu. Takove grafy jsou symetricke a casto slouzi jako model rovnomerne zateze v siti. Kompletni graf je specialni pripad regularniho grafu. Regularita zjednodusuje analyzu, protoze lokalni vlastnosti jsou vsude stejne. Prakticka poznamka: Uved, ze regularni grafy se hodne pouzivaji v teorii, protoze jsou matematicky ciste.

## Grafove vzdalenosti a centralita
Centralita vrcholu meri jeho vyznam v siti. Jednoducha centralita je stupen, ale existuji i centrality zalozene na vzdalenosti. Tyto pojmy se pouzivaji pri analyzach socialnich siti nebo pri hledani klicovych uzlu. I kdyz je to pokrocile, ukazuje to aplikace stupne a cest. Prakticka poznamka: Zmin, ze stupen je nejjednodussi centralita a casta v praxi.

## Grafy v realnych sitich
Grafy modeluji pocitacove site, dopravni mapy, elektricke obvody i vztahy v databazich. Reprezentace jako graf umoznuje hledat cesty, analyzovat spolehlivost a optimalizovat toky. V informatice je graf zaklad pro vyhledavace, recommendation systemy i analyzu zavislosti balicku. Prakticka poznamka: Uved, ze graf je univerzalni model, proto se s nim setka skoro kazdy obor.

## Barveni grafu
Barveni grafu prirazuje barvy vrcholum tak, aby sousedni vrcholy nemely stejnou barvu. Minimalni pocet barev se nazyva chromaticke cislo. I kdyz jde o pokrocilejsi pojem, je uzitecny pro planovani rozvrhu nebo pri prirazovani zdroju. Barveni ukazuje, jak grafove vlastnosti vedou k optimalizacnim uloham. Prakticka poznamka: Uved, ze barveni grafu odpovida problemu rozvrhu, kde dve sousedni polozky nesmi byt ve stejnem casu.

## Kliky a nezavisle mnoziny
Klika je podgraf, ve kterem je kazdy vrchol spojen s kazdym. Nezavisla mnozina je naopak mnozina vrcholu bez vzajemnych hran. Tyto pojmy ukazuji extremy grafove struktury. V praxi se klika pouziva pri hledani silne propojenych skupin, nezavisla mnozina pri vyberu nekoliznich uzlu. Prakticka poznamka: Zmin, ze hledani maximalni kliky je tezky problem a ukazuje slozitost grafovych uloh.

## Hrany jako vazby v databazich
V databazovem modelovani se graf pouziva pro popis vztahu mezi entitami. Vrcholy mohou byt entity a hrany vztahy mezi nimi. Grafovy pohled je obzvlast dulezity v graph databazich, kde se dotazy vyjadruji jako prochazeni grafu. I v klasickych relacnich databazich se vztahy daji chapat jako graf. Prakticka poznamka: Uved, ze grafy pomahaji vysvetlit, proc jsou joiny vlastne hledani cest mezi entitami.

## Vzory podgrafu a vyhledavani
V realnych sitich casto hledame specificke podgrafy, napriklad hvezdu, cestu nebo kruh. Tyto vzory odpovidaji urcitym funkcim, napr. hub uzlu nebo zpetnym vazbam. Vyhledavani podgrafu je uzitecne, ale muze byt vypocetne narocne. I v zakladni teorii grafu je dobre rozumet pojmu vzor a podgraf. Prakticka poznamka: Zmin, ze hledani podgrafu je prirozeny krok po definici podgrafu a ukazuje prakticke aplikace.

## Prochazeni grafu
Prochazeni grafu je zakladni operace, kdy navstivime vsechny vrcholy a hrany. Nejbeznejsi jsou DFS a BFS. DFS jde do hloubky a hodi se pro hledani cyklu, BFS jde do sirky a umoznuje zjistit nejkratsi cesty v neohodnocenem grafu. I kdyz se to casto probira v algoritmech, je dobre vedet, ze prochazeni souvisi se souvislosti a komponentami. Prakticka poznamka: Uved, ze BFS najde nejkratsi cestu podle poctu hran.

## Skore grafu v praxi
Skore grafu neni jen teoreticky pojem. Ve skutecnych sitich ukazuje, kolik vazeb ma kazdy uzel, a tim i jeho potencialni vyznam. V socialnich sitich je to pocet kontaktu, v pocitacovych sitich pocet spojeni. Handshake lemma rika, ze soucet stupnu je dvojnasobek poctu hran, coz slouzi jako kontrola dat. Prakticka poznamka: Zmin, ze skore grafu je rychly prehled o rozlozeni vazeb v siti.

## Indukovane podgrafy a lokalni struktura
Indukovany podgraf vznikne tak, ze vybereme sadu vrcholu a zachovame vsechny hrany mezi nimi. Tento typ podgrafu zachovava lokalni strukturu a pouziva se pri analyzach komunit. Castecny podgraf je flexibilnejsi, ale muze ztratit informaci o vztazich. Rozdil mezi nimi je dulezity, kdyz chceme analyzovat lokalni vazby bez zkresleni. Prakticka poznamka: Uved, ze indukovany podgraf je standardni volba pri analyzach podmnozin vrcholu.

## Grafy v logistice a planovani
V logistice se grafy pouzivaji pro modelovani dopravnich tras, skladu a preprav. Vrcholy mohou byt lokality, hrany cestovni spoje. Grafovy model umoznuje hledat nejkratsi nebo nejlevnejsi cestu, analyzovat dostupnost a planovat trasy. I kdyz optimalizacni algoritmy nejsou soucasti zakladu, grafovy pohled je zakladnim predpokladem. Prakticka poznamka: Uved, ze grafy v logistice vedou k problemu nejkratsi cesty.

## Klasifikace hran
Hrany mohou byt vazene nebo nevazene, a to ovlivnuje zpusob analyzy. Vaha muze znamenat vzdalenost, cenu nebo kapacitu. V orientovanem grafu rozlisujeme smer, v neorientovanem je hrana obousmerna. Dalsi klasifikace jsou mosty nebo hrany v cyklu. Tato rozliseni pomahaji pri analyzach spolehlivosti a optimalizace. Prakticka poznamka: Zmin, ze volba vah na hranach urcuje, jaky typ algoritmu musime pouzit.

## Shrnuti
Zaklady teorie grafu zahrnuji definici grafu, reprezentaci, klasifikaci a analyzu stupnu. Typy grafu jako strom, kruh nebo bipartitni graf slouzi jako zakladni stavebni bloky. Skore grafu a podgrafy poskytuji nastroje pro analyzu struktury. Grafova teorie dava jednotny jazyk pro vztahy v sitich, proto je uzitecna v informatice i mimo ni. Dulezite je, ze volba reprezentace a znalost vlastnosti stupnu zjednodusuje analyzu a navrh algoritmu. Pokud si pamatujes definici stromu, bipartitniho grafu a rozdil mezi podgrafem a indukovanym podgrafem, pokryjes vetsinu zakladnich uloh. Tyto pojmy jsou zakladem pro dalsi algoritmy, jako jsou nejkratsi cesty, parovani nebo planovani. V praxi se vyplati myslet na to, ze grafy mohou byt velke a ridke, a proto je interpretace stupnu a komponent prvnim krokem pred jakoukoli optimalizaci. I jednoduchy grafovy model muze odhalit slabiny site, pokud sledujeme mosty, klouby a hustotu, a tim usnadnit rozhodovani o redundanci nebo rozsireni. Takovy pohled je casto uzitecny uz pri prvnim navrhu systemu. Proto se zakladni pojmy vyplati ovladat, protoze i mala zmena v topologii muze zmenit souvislost, prumer nebo pocet cest. Tyto intuice jsou dulezite pro praxi i zkouskove odpovedi a pomahaji rychle vysvetlit vlastnosti grafu zakladu. Prakticka poznamka: Pokud rozumis pojmum vrchol, hrana, stupen a podgraf, mas pevny zaklad pro dalsi grafove temata.

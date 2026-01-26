# Prirodou inspirovane metody strojoveho uceni

## Uvod a motivace
Prirodou inspirovane metody strojoveho uceni cerpaji inspiraci z biologickych procesu, jako je evoluce a fungovani nervove soustavy. Pouzivaji se tam, kde jsou klasicke algoritmy neefektivni nebo obtizne aplikovatelne, napriklad u nelinearnich optimalizacich uloh, problemu bez gradientu nebo v ulohach rozpoznavani vzoru. V tomto tematu se obvykle probiraji evolucni algoritmy a neuronove site. Prakticka poznamka: U zkousky se soustred na jednu technologii a popis jeji aplikaci.

## Koncept biologicke inspirace
Prirodou inspirovane pristupy vychazeji z toho, ze priroda vyresila mnoho optimalizacnich uloh adaptaci. Evoluce poskytuje mechanismus globalniho prohledavani prostoru reseni, nervovy system zase ukazuje, jak se lze ucit ze zkusenosti. V informatice se tyto principy formalizuji do algoritmu, ktere jsou robustni vuci sumu a casto poskytuji dobre priblizne reseni. Tyto metody spadaji do oblasti softcomputingu, kde je cil spolehlive chovani, ne nutne presna matematicka optimalita. Prakticka poznamka: Biologicka inspirace je o adaptaci a robustnosti.

## Historie a vyvoj
Evolucni algoritmy se vyvijely od 60. let, kdy se objevily geneticke algoritmy a evolucni strategie. Neuronove site zaznamenaly prvni vlnu s perceptronem, druhou vlnu s backpropagation a soucasny boom s hlubokymi sitemi. Tyto historicke milniky ukazuji, ze prirodou inspirovane metody se vyvijeji podle vypocetnich moznosti. Dnes se obe vetve pouzivaji v prumyslu a vyzkumu, a casto se kombinuji. Prakticka poznamka: Zmin perceptron, backprop a hluboke site jako tri etapy.

## Evolucni algoritmy: zakladni princip
Evolucni algoritmy (EA) napodobuji prirodni vyber. Reseni se koduje jako genotyp, ktery po dekodovani dava fenotyp. Populace jedincu se opakovane vyhodnocuje pomoci fitness funkce, vybiraji se nejlepsi jedinci a pomoci krizeni a mutace se vytvareji novi potomci. Cilem je postupne zlepsovat kvalitu reseni. EA jsou robustni, protoze pracuji s populaci a dokazou prohledat velky prostor reseni. Prakticka poznamka: Genotyp je kodovani, fenotyp je skutecne reseni problemu.

## Reprezentace reseni
Reprezentace reseni je klicova. Nejjednodussi je binarni retezec, ale pouzivaji se i realne vektory, permutace (napr. pro TSP) nebo stromy (pro geneticke programovani). Vhodna reprezentace urcuje, jak budou fungovat krizeni a mutace a zda budou generovane jedince validni. Napriklad u permutaci musime pouzit specialni krizeni, aby nevznikly duplicity. Prakticka poznamka: Bez vhodne reprezentace EA selhava.

## Kodovani a dekodovani
Genotyp je kodovana forma, fenotyp je skutecne reseni. Pokud je kodovani zbytecne slozite, muze to algoritmus zpomalit. Naopak prilis jednoduche kodovani muze omezit vyjadrovaci silu. Dulezite je, aby kodovani umoznovalo lokalni zmeny v genotypu, ktere vedou k rozumnym zmenam ve fenotypu. V praxi se casto pouziva realne kodovani pro optimalizaci parametru. Prakticka poznamka: Dobry genotyp ma smysluplne lokalni zmeny.

## Fitness funkce a penalizace
Fitness funkce definuje, co je pro algoritmus dobre reseni. V realnych ulohach casto existuji omezeni (constraints), ktera je nutne respektovat. To se resi penalizacemi, kdy se reseni porusujici omezeni zhorsuje ve fitness. Alternativou je oprava jedincu nebo specialni reprezentace, ktera produkuje pouze platna reseni. Volba fitness funkce je nejdulezitejsi cast navrhu EA, protoze urcuje smer hledani. Prakticka poznamka: Spatne zvolena fitness vede ke spatnym resenim.

## Zakladni pojmy evolucnich algoritmu
Mezi klicove pojmy patri genotyp, fenotyp, populace, fitness, selekce, krizeni a mutace. Genotyp je casto binarni retezec, vektor realnych cisel nebo slozitejsi struktura. Fitness je cilova funkce, ktera urcuje kvalitu jedince. Selekce vybira jedince podle fitness, krizeni kombinuje jejich genetickou informaci a mutace pridava nahodne zmeny, aby se zachovala diverzita. Prakticka poznamka: Dulezity je kompromis mezi vyuzitim nejlepsich jedincu a zachovanim diverzity.

## Selekcni mechanizmy
Existuje nekolik typu selekce. Ruleta vybira jedince proporcionalne k fitness, turnajova selekce vybere nejlepsiho z nahodneho podvzorku, rank selekce pracuje s poradi a omezuje tlak na vyber. Prilis silny selekcni tlak vede k rychle konvergenci, ale hrozi ztrata diverzity. Prilis slaby tlak zase vede k pomalemu hledani. Prakticka poznamka: Turnajova selekce je v praxi casto pouzivana.

## Krizeni a mutace podrobne
Krizeni kombinuje geny dvou rodicu, napriklad jednobodove, dvoubodove nebo uniformni krizeni. U realne kodovani se pouziva aritmeticke krizeni, u permutaci specialni operatory jako PMX. Mutace nahodne meni geny, aby se zachovala diverzita a algoritmus neuvizl v lokalnim minimu. Prilis vysoka mutace zpusobuje nahodny pruzkum, prilis nizka ztratu diverzity. Prakticka poznamka: Mutace je pojistka proti lokalnim minimum.

## Prubeh evolucniho algoritmu
Typicky prubeh EA zahrnuje inicializaci populace, vyhodnoceni fitness, vyber rodicu, krizeni, mutaci a nahrazeni populace. Proces se opakuje do dosazeni zadane kvality nebo maxima iteraci. Parametry jako velikost populace, pravdepodobnost mutace nebo typ selekce silne ovlivnuji vysledek. Prakticka poznamka: Parametry EA se casto ladi empiricky.

## Elitismus a nahrazovani
Elitismus zajistuje, ze nejlepsi jedinci jsou preneseni do dalsi generace, aby se neztratilo dosazene optimum. Nahrazovani muze byt generacni (cela populace se nahradi) nebo steady-state (meni se jen cast). Volba strategie ovlivnuje rychlost konvergence i diverzitu. Prakticka poznamka: Elitismus zrychluje konvergenci, ale muze snizit diverzitu.

## Parametry a ladeni EA
Mezi klicove parametry patri velikost populace, pravdepodobnost krizeni a mutace, typ selekce a zastavovaci kriterium. V praxi se parametry ladi empiricky nebo pomoci metody experimentu (grid search, metaoptimalizace). Parametry se lisi podle typu ulohy, napr. u velkych kombinatorickych uloh potrebujeme vetsi populaci. Ladeni je casove narocne, ale muze vyrazne zlepsit kvalitu reseni. Prakticka poznamka: Neexistuje univerzalni nastaveni parametru.

## Typy evolucnich algoritmu
Nejznamejsi je geneticky algoritmus (GA). Evolucni strategie (ES) pracuji s realnymi parametry a adaptivnimi kroky mutace. Geneticke programovani (GP) evolvuje struktury programu nebo stromu vyrazu. Rozdily jsou hlavne v reprezentaci a operatorech. Prakticka poznamka: GA je nejjednodussi a nejcasteji popisovany typ.

## Adaptivni parametry
V modernich EA se pouzivaji adaptivni parametry, napriklad samo-adaptivni mutacni kroky v ES. To znamena, ze parametry evoluce se sami vyviji spolu s resenim. Tato adaptace casto zlepsuje stabilitu a rychlost konvergence, protoze parametry se prisposobi aktualni fazi hledani. Prakticka poznamka: Adaptivni mutace je typicka pro evolucni strategie.

## Paralelni evoluce
EA se dobre paralelizuji, protoze vyhodnoceni jedincu lze delat nezavisle. Existuji modely jako ostrovni (island) model, kde vice populaci evolvuje oddelene a obcas si vymenuje jedince. To zlepsuje diverzitu a zrychluje vypocet. Paralelizace je casta v prumyslu, kde je vyhodnoceni fitness drahe. Prakticka poznamka: Ostrovni model kombinuje diverzitu a rychlost.

## Prakticke pouziti evolucnich algoritmu
EA se vyuzivaji v optimalizaci, napr. ladeni parametru regulatoru, planovani tras, optimalizaci rozvrhu nebo vyberu priznaku pro klasifikaci. Jsou vhodne pro problem, kde je prostor reseni slozity, nelinearni nebo diskretni. Diky globalnimu prohledavani umi uniknout lokalnim minimum. Prakticka poznamka: Uved konkretni ulohu, kde klasicky gradient nefunguje.

## Vyhody a nevyhody EA
Vyhodou EA je globalni prohledavani bez potreby gradientu a schopnost resit diskretni ulohy. Nevhodou je vypocetni narocnost, protoze vyhodnoceni populace muze byt drahe. Dalsim problemem je ladeni parametru. V praxi se EA vyplati tam, kde je vyhodnoceni reseni relativne levne a kde neexistuje efektivni deterministicky algoritmus. Prakticka poznamka: EA jsou kompromis mezi kvalitou reseni a vypocetnim casem.

## Modelovani fitness na prikladu
Pokud optimalizujeme parametry regulatoru, fitness muze byt kombinace prekmitu, ustalovaci doby a energie. Tyto slozky lze spojit vahami. Pokud optimalizujeme trasu, fitness je delka cesty plus penalizace za poruseni omezeni. Tato konstrukce ukazuje, ze fitness neni jen jeden ukazatel, ale muze byt vic kriterii. Prakticka poznamka: Fitness muze byt vicerozmerna a je nutne ji sloucit.

## Evolucni strategie a CMA-ES
Evolucni strategie pracuji s realnymi parametry a mutacni kroky. Pokrocila varianta CMA-ES adaptuje kovariancni matici a dokaze efektivne hledat optimum i v tezkych funkcich. CMA-ES je standard v kontinualni optimalizaci. Tyto metody jsou casto efektivnejsi nez klasicky GA pro realne parametry. Prakticka poznamka: CMA-ES je prakticky standard pro realnou optimalizaci.

## Neuronove site: zakladni pojmy
Neuronova sit napodobuje strukturu biologickeho nervoveho systemu. Zkladni prvek je formalni neuron, ktery pocita vazeny soucet vstupu, prida bias a aplikuje prenosovou funkci. Vnitrni potencial je suma vahovanych vstupu. Prenosove funkce jako sigmoid, tanh nebo ReLU davaji siti nelinearitu. Neuronove site se skladaji z vrstev a spoju s vahami. Prakticka poznamka: Bez nelinearity by sit byla jen linearni model.

## Perceptron a jeho limity
Perceptron je nejjednodussi neuronova sit s jednou vrstvou vah. Umi klasifikovat linearne separovatelne problemy, ale selhava na XOR. Tento limit historicky vedl k poklesu zajmu o NN v 70. letech, dokud nebyla objevena metoda backpropagation pro vice vrstev. Prakticka poznamka: XOR je klasicky priklad limitu perceptronu.

## Matematicky model neuronu
Formalni neuron vypocita v = sum(w_i * x_i) + b, kde b je bias. Potom aplikuje aktivacni funkci f(v), napr. sigmoid, tanh nebo ReLU. Aktivacni funkce urcuje nelinearitu a ovlivnuje uceni. ReLU je dnes nejcastejsi v hlubokych sitich, protoze zjednodusuje gradientni uceni. Sigmoid se pouziva v binarni klasifikaci, tanh v symetrickych modelech. Prakticka poznamka: Aktivacni funkce urcuje tvar nelinearity.

## Inicializace vah a stabilita
Spravna inicializace vah je dulezita pro stabilni uceni. Prilis male vahy vedou k mizicim gradientum, prilis velke k explodujicim. Moderni inicializace (Xavier, He) zohlednuji pocet vstupu a vystupu neuronu. Spolu s vhodnou aktivacni funkci to zajistuje stabilni start uceni. Prakticka poznamka: Spatna inicializace muze znicit uceni.

## Topologie neuronovych siti
Nejjednodussi jsou feedforward site s jednou nebo vice skrytymi vrstvami. Pro specificke ulohy existuji konvolucni site (CNN) pro obraz, rekurentni site (RNN) pro sekvence a mnohe dalsi. Topologie urcuje, jak se informace siri a jakou slozitost mohou site modelovat. Prakticka poznamka: Vice vrstev znamena vyssi kapacitu, ale i riziko preuceni.

## CNN a RNN v praxi
Konvolucni site pouzivaji filtry, ktere detekuji lokalni rysy obrazu a sdili vahy napric vstupem. To zlepsuje efektivitu a snizuje pocet parametru. Rekurentni site zase pridavaji zpetnou vazbu a uchovavaji stav, cimz umi zpracovavat sekvence. V praxi se dnes casto pouzivaji i moderni varianty jako LSTM nebo GRU, ktere lepe pracuji s dlouhodobymi zavislostmi. Prakticka poznamka: CNN jsou standard pro obraz, RNN pro sekvence.

## Zpracovani sekvenci a casovych rad
RNN a jejich varianty (LSTM, GRU) se pouzivaji pro predikci casovych rad, preklad a rozpoznavani reci. Uchovavaji skryty stav, ktery shrnuje minulost. To je vyhoda oproti klasickym feedforward sitim. V praxi se dnes casto pouzivaji i transformery, ale RNN zustavaji dulezite pro pochopeni sekvencniho uceni. Prakticka poznamka: Sekvencni data vyzaduji pamet na minulost.

## Adaptacni algoritmy a uceni
Uceni s ucitelem pouziva trenovaci mnozinu, kde jsou zadane vstupy i cilove vystupy. Cilem je minimalizovat chybu pomoci algoritmu zpetneho sireni (backpropagation) a gradientni optimalizace. Uceni bez ucitele hleda strukturu v datech bez oznaceni, napriklad shlukovani nebo samoorganizaci. Trenovaci mnozina, validace a test jsou zakladni pojmy pro prakticke uceni. Prakticka poznamka: Uceni s ucitelem je nejcastejsi v klasifikaci.

## Optimalizatory
Gradientni sestup ma mnoho variant: SGD, Adam, RMSProp nebo Adagrad. Rozdil je v tom, jak se adaptuje ucici rychlost. Adam je dnes nejcastejsi, protoze kombinuje moment i adaptaci kroku. Volba optimalizatoru ovlivnuje rychlost konvergence a stabilitu. Prakticka poznamka: Adam je defaultni volba pro hluboke site.

## Metriky a evaluace
Modely se hodnoti podle metrik odpovidajicich uloze: accuracy, precision, recall a F1 pro klasifikaci, MSE nebo MAE pro regresi. Pro nevyvazene dataset y je dulezite sledovat precision/recall. Evaluace je nutna pro porovnani modelu a pro ladeni hyperparametru. Prakticka poznamka: Jedna metrika nestaci, je treba volit podle ulohy.

## Zpetne sireni chyby detailne
Backpropagation vypocita gradient chyby vzhledem k vaham pomoci retezoveho pravidla. Vaha se aktualizuje ve smeru zaporneho gradientu, casto s ucicim koeficientem. Zpetne sireni vyzaduje diferencovatelne aktivacni funkce a je zakladem uceni hlubokych siti. Pro stabilitu se pouziva regularizace, dropout a batch normalizace. Prakticka poznamka: Backprop je matematicky zaklad uceni neuronovych siti.

## Regularizace a generalizace
Regularizace zahrnuje L2 penalizaci vah, dropout, data augmentation nebo early stopping. Tyto techniky brani preuceni a zlepsuji generalizaci. V praxi se kombinuji, aby se dosahlo stabilniho vykonu. Dulezite je oddelit trenovaci a testovaci data. Prakticka poznamka: Regularizace je nutna pro spolehlive modely.

## Prakticke pouziti neuronovych siti
Neuronove site se pouzivaji v rozpoznavani obrazu, zpracovani jazyka, predikcich casovych rad i detekci anomalii. Napriklad CNN umi rozpoznat objekty v obraze, RNN predpovidaji dalsi slovo ve vete. V praxi je uspesnost zavisla na kvalite dat a spravne topologii. Prakticka poznamka: Uved konkretni aplikaci, napr. klasifikace fotografii.

## Overfitting a generalizace
Site s velkou kapacitou mohou snadno preucit trenovaci data. Overfitting se resi regularizaci, dropoutem, early stoppingem a vhodnym rozdelenim dat na trenovaci a testovaci. Generalizace je schopnost modelu fungovat na novych datech. V praxi se proto sleduje validacni chyba a pouzivaji se metriky jako accuracy nebo F1. Prakticka poznamka: Bez validace nelze posoudit kvalitu site.

## Uceni bez ucitele a samoorganizace
Uceni bez ucitele zahrnuje shlukovani a samoorganizacni mapy (SOM). Tyto metody hledaji strukturu v datech bez oznaceni. Jsou uzitecne pro predzpracovani nebo vizualizaci. V praxi se kombinuji s uceni s ucitelem, napr. k inicializaci vah. Prakticka poznamka: Uceni bez ucitele je o strukture, ne o predikci.

## Srovnani evolucnich algoritmu a neuronovych siti
Evolucni algoritmy jsou globalni prohledavani bez gradientu, vhodne pro diskretni a nelinearni optimalizaci. Neuronove site jsou modely ucene z dat, obvykle vyzaduji gradient a velke mnozstvi dat. V praxi lze technologie kombinovat, napr. neuroevoluci, kde EA optimalizuji strukturu nebo vahy neuronove site. Prakticka poznamka: Vyzdvihni, ze oba pristupy maji jiny typ problemu.

## Neuroevoluce
Neuroevoluce pouziva evolucni algoritmy k optimalizaci vah nebo topologie neuronove site. Je uzitecna, kdyz je uceni gradientem obtizne nebo kdyz chceme hledat architekturu automaticky. Prikladem je metoda NEAT, ktera evolucne pridava neurony a spoje. Neuroevoluce se pouziva v posilovanem uceni a v robotice. Prakticka poznamka: Neuroevoluce spojuje globalni prohledavani s modely NN.

## Evoluce architektur
Krome NEAT existuji pristupy jako geneticke programovani architektur nebo neuroevoluce s vahami. Dnes se vyviji i neural architecture search (NAS), ktera automaticky navrhuje struktury siti. To ukazuje, ze evoluce lze pouzit nejen na vahy, ale i na samotny design. Prakticka poznamka: NAS je moderni varianta evolucniho navrhu architektur.

## Hybridni pristupy
Prirodou inspirovane metody se casto kombinuji. Napriklad EA muze optimalizovat hyperparametry neuronove site, zatimco NN uci vahy gradientem. Fuzzy logika se kombinuje s NN v neuro-fuzzy systemech. Tyto hybridni pristupy zlepsuji vykon, ale zvysuji slozitost systemu. Prakticka poznamka: Hybridni pristupy jsou caste v praxi.

## Prakticky kompromis
Volba mezi EA, NN a hybridy zalezi na typu problemu, velikosti dat a dostupnych zdroju. EA jsou vhodne pro malo dat a slozite prohledavani, NN pro velke datasety s jasnymi cilovymi vystupy. Hybridni pristupy kombinuji silne stranky, ale jsou slozitejsi na ladeni. Prakticka poznamka: V praxi rozhoduje dostupnost dat a vypocetni kapacita.

## Kratky priklad aplikace
Predstavme si optimalizaci parametru regulatoru. Genotyp koduje parametry, fitness je kvalita regulace (napr. minimalni prekmit). Evolucni algoritmus postupne zlepsuje parametry bez potreby gradientu. Naopak neuronova sit by se ucila z dat vstup-vystup, kdy by se ucila regulacni politiku. Tento priklad ukazuje rozdil mezi optimalizaci parametru a ucenim modelu. Prakticka poznamka: Ukaz rozdil v tom, co je trenovaci data a co fitness.

## Priklad aplikace neuronove site
V klasifikaci obrazu je vstupem matice pixelu a vystupem pravdepodobnosti trid. CNN nejprve extrahuje rysy, pak je klasifikuje plne propojenou vrstvou. Trenovani vyzaduje velkou trenovaci mnozinu s popisky. Vysledkem je model, ktery dokaze rozpoznat objekty na novych snimcich. Prakticka poznamka: CNN je standardni technologie pro obrazove ulohy.

## Prakticka aplikace EA v planovani
V logistice se EA pouzivaji pro planovani tras vozidel. Genotyp muze byt permutace zastavek, fitness je celkova vzdalenost a penalizace za zpozdeni. Krizeni musi respektovat permutacni strukturu. EA zde poskytuje dobre priblizne reseni, kdy klasicky algoritmus by byl prilis pomaly. Prakticka poznamka: TSP je klasicka ukazka EA.

## Prakticke limity a etika
Pri pouziti NN nebo EA v praxi je dulezite resit vypocetni naklady, energetickou narocnost a dostupnost dat. U NN je problem interpretovatelnost, u EA vysledky mohou byt nepredvidatelne. V praxi se proto hodnoti i eticke dopady, napriklad u automatickeho rozhodovani. Prakticka poznamka: Technicka kvalita neni jedine kriterium, dulezite jsou i dopady.

## Budoucnost a trendy
V oblasti prirodou inspirovanych metod se rozviji automaticky navrh architektur, meta-uceni a kombinace s reinforcement learning. Evoluce se pouziva pro hyperparametry, NN se propojuji s logickymi pravidly pro vysvetlitelnost. Trendem je kombinovat interpretovatelnost a vykon. Prakticka poznamka: Trendem je kombinace metod, ne izolovane pouziti.

## Kratky prubeh EA na prikladu
Predstavme si populaci 10 jedincu, kazdy koduje parametry regulatoru. Nejprve spocitame fitness kazdeho jedince podle kvality regulace. Vybereme rodice turnajovou selekci, provedeme krizeni a mutaci a vytvorime novou generaci. Po nekolika generacich se fitness stabilizuje a dostaneme parametry s minimalnim prekmiten. Tento priklad ukazuje, jak se evoluce iterativne zlepsuje. Prakticka poznamka: Ukaz cyklus selekce, krizeni, mutace.

## Shrnuti
Prirodou inspirovane metody strojoveho uceni zahrnuji evolucni algoritmy a neuronove site. Evolucni algoritmy pracuji s populaci reseni a pomoci selekce, krizeni a mutace hledaji optimum bez gradientu. Neuronove site se skladaji z formalnich neuronu, vrstev a vah a uci se z dat pomoci adaptacnich algoritmu. Uceni s ucitelem vyzaduje oznacena data, uceni bez ucitele hleda strukturu bez oznaceni. Oba pristupy maji odlisne silne stranky a lze je kombinovat. Prakticka poznamka: U zkousky popis pojmy (genotyp, fenotyp, fitness, neuron, bias, prenosova funkce) a uved priklad pouziti.

## Kratke shrnuti pro zkousku
Pro rychle opakovani si pamatuj: EA pouzivaji populaci a operatory selekce, krizeni a mutace, NN pouzivaji neurony, vahy a gradientni uceni. EA jsou vhodne pro diskretni optimalizaci bez gradientu, NN pro uceni z dat. Oba pristupy lze kombinovat neuroevoluci. Prakticka poznamka: U zkousky uved konkretni priklad z kazde oblasti.

## Doporuceny zpusob vysvetleni
Pokud potrebujes rychle a jasne vysvetlit tema, zvol jednu EA ulohu (napr. TSP) a jednu NN ulohu (napr. klasifikace obrazu). Pak vysvetli rozdil mezi optimalizaci bez gradientu a ucenim z dat. Tento pristup pokryje vsechny klicove pojmy a ukaze, ze rozumis rozdilum. Prakticka poznamka: Jeden konkretni priklad je casto lepsi nez obecne definice.

## Shrnuti
Prirodou inspirovane metody strojoveho uceni zahrnuji evolucni algoritmy a neuronove site. Evolucni algoritmy pracuji s populaci reseni a pomoci selekce, krizeni a mutace hledaji optimum bez gradientu. Neuronove site se skladaji z formalnich neuronu, vrstev a vah a uci se z dat pomoci adaptacnich algoritmu. Uceni s ucitelem vyzaduje oznacena data, uceni bez ucitele hleda strukturu bez oznaceni. Oba pristupy maji odlisne silne stranky a lze je kombinovat. Prakticka poznamka: U zkousky popis pojmy (genotyp, fenotyp, fitness, neuron, bias, prenosova funkce) a uved priklad pouziti.

## Kratke shrnuti pro zkousku
Pro rychle opakovani si pamatuj: EA pouzivaji populaci a operatory selekce, krizeni a mutace, NN pouzivaji neurony, vahy a gradientni uceni. EA jsou vhodne pro diskretni optimalizaci bez gradientu, NN pro uceni z dat. Oba pristupy lze kombinovat neuroevoluci. Prakticka poznamka: U zkousky uved konkretni priklad z kazde oblasti.

## Doporuceny postup vysvetleni
Pokud mas omezeny cas, zvol jednoduchy priklad. Napr. vysvetli GA na optimalizaci parametru a NN na klasifikaci obrazu. Zmin pojmy genotyp, fitness, krizeni, mutace, neuron, bias, prenosova funkce a gradient. Tim pokryjes vetsi cast otazky a ukazes, ze rozumis rozdilu mezi optimalizaci a ucenim. Prakticka poznamka: Kratky konkretni priklad casto staci.

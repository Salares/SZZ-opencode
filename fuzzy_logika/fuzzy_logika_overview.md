# Fuzzy logika

## Uvod a motivace
Fuzzy logika vznikla jako odpoved na situace, kdy klasicka dvouhodnotova logika nedokaze zachytit mlhave pojmy jako "teply", "rychly" nebo "dostatek". V realnem svete jsou hranice mezi pojmy plynule, a proto potrebujeme formalismus, ktery umozni vyjadrit stupen pravdivosti. Fuzzy logika nahrazuje hodnoty true/false hodnotami z intervalu <0,1> a poskytuje nastroje pro praci s jazykovymi pravidly. Prakticka poznamka: Zdrazni, ze fuzzy logika pracuje s mlhavosti, ne s nahodnosti.

## Klasicka vs fuzzy logika
Klasicka logika pracuje s binarnimi hodnotami pravda/nepravda, a proto vyzaduje ostre hranice. Fuzzy logika uvadi plynuly stupen pravdivosti, ktery vyjadruje miru naplneni pojmu. Napriklad tvrzeni "teplota je vysoka" muze mit hodnotu 0.2, 0.7 nebo 1.0 podle funkce prislusnosti. To neznaci, ze pravdivost je nejista, ale ze pojem je neostry. Tento posun je klicovy pro systemy, ktere pracuji s realnymi daty a jazyky. Prakticka poznamka: Fuzzy logika modeluje neostrost, ne nahodnost.

## Historie a kontext
Zakladni koncept fuzzy mnozin zavedl Lotfi Zadeh v roce 1965. Jeho motivaci bylo formalizovat pojmy, ktere se v lidskem jazyce pouzivaji bez ostrych hranic. V 70. a 80. letech se fuzzy logika rozsirila do regulace a automatizace, kde se ukazalo, ze jednoducha pravidla mohou nahradit slozite matematicke modely. V Evrope a Japonsku se fuzzy regulace stala soucasti spotrebni elektroniky, napr. v prackach a klimatizacich. Tento historicky kontext pomaha pochopit, proc je fuzzy logika vnimana jako pragmaticky pristup. Prakticka poznamka: Zadeh je klicove jmeno spjate s fuzzy logikou.

## Fuzzy mnoziny a stupen prislusnosti
Zakladem fuzzy logiky je fuzzy mnozina, ktera je popsana funkcni prislusnosti mu: U -> <0,1>. Ta rika, do jake miry prvek patri do mnoziny. Napriklad teplota 25 stupnu muze mit prislusnost 0.7 k pojmu "teply". Tim dostavame plynuly prechod mezi pojmy, misto ostrych hranic. Prakticka poznamka: Fuzzy mnozina neni pravdepodobnost, ale mira kompatibility s pojmem.

## Vlastnosti fuzzy mnozin
Fuzzy mnoziny maji podobne vlastnosti jako klasicke, ale s plynulym clenstvim. Dulezite pojmy jsou podpurny rez (support), jadro (core) s mu = 1 a hranice (boundary) mezi 0 a 1. Alfa-rez prevadi fuzzy mnozinu na klasickou, pokud potrebujeme ostrou interpretaci. Normalizace zajistuje, ze maximum funkce je 1, jinak bychom mohli interpretovat miry prislusnosti chybne. Prakticka poznamka: Uved, ze jadro fuzzy mnoziny obsahuje prvky s plnou prislusnosti.

## Fuzzy relace a kompozice
Krome fuzzy mnozin existuji i fuzzy relace, ktere popisuji vztahy mezi prvky dvou univerz. Relace ma funkcni prislusnost mu(x, y) a umoznuje modelovat pojmy jako "podobny" nebo "blizky". Relace lze skladat pomoci max-min nebo max-prod kompozice, coz je zaklad pro fuzzy inferenci typu "fuzzy pravidlo jako relace". V systemech se relace objevuje pri mapovani vstupu na vystup. Prakticka poznamka: Fuzzy relace rozsiruje fuzzy mnozinu na dvojice prvku.

## Fuzzy implikace
Fuzzy implikace urcuje, jak se prevadi pravdivost antecedentu do pravdivosti konsekventu. V praxi se casto pouziva Mamdaniho implikace (min) nebo Larsenova implikace (soucin). Volba implikace ovlivnuje, jak "ostre" bude orezani vystupni mnoziny. Pokud je implikace prilis priradujici, muze vystup ztratit jemnost. Proto je dulezite znat rozdil mezi implikacemi. Prakticka poznamka: Mamdani (min) je nejjednodussi, Larsen (soucin) je jemnejsi.

## Jazykove promenne a lingvisticke termy
Jazykova promenna je promenna, jejiz hodnoty jsou lingvisticke termy. Napriklad promenna "teplota" muze nabyt hodnot "studena", "vlazna", "tepla". Kazdy term je popsan funkcni prislusnosti nad univerzem diskurzu. Lingvisticke termy lze modifikovat operatory jako "velmi" nebo "malo", ktere meni tvar prislusnosti. Prakticka poznamka: Jazykove promenne propojuji experta a matematicky model.

## Jazykove modifikatory a kompozice
Lingvisticke modifikatory (hedges) jako "velmi", "spise" nebo "malo" meni funkci prislusnosti matematickymi operacemi, typicky umocnenim nebo odmocnenim. Napriklad "velmi teply" lze modelovat jako mu^2, cimz se prislusnost snizi pro stredni hodnoty a zvysi pro krajni. Naopak "malo teply" lze modelovat odmocnenim, ktere prislusnost rozsiruje. Modifikatory umoznuji jemnejsi popis, aniz bychom museli zavadet nove zakladni termy. Prakticka poznamka: Modifikatory zvetsuji vyjadrovaci silu jazyka.

## Funkce prislusnosti a jejich tvary
Volba tvaru funkce prislusnosti ovlivnuje chovani systemu. Casto se pouzivaji trojuhelnikove nebo trapezove funkce pro jednoduchost, gaussovy pro hladke prechody nebo sigmoidni pro prahove chovani. Normalizace zajistuje, ze maximum funkce je 1. Alfa-rezy se pouzivaji k analyzam a prevodu na ostrou mnozinu. Prakticka poznamka: Tvar funkce urcuje citlivost a hladkost reakce.

## Navrh funkci prislusnosti
Funkce prislusnosti lze navrhovat expertnim odhadem nebo z dat. V praxi se zacina jednoduchymi tvary (trojuhelnik, trapez) a parametry se doladuji empiricky. Pokud mame data, lze pouzit uci se pristup, napr. optimalizaci parametru minimalizaci chyby. Dulezite je, aby termy pokryvaly cele univerzum diskurzu a aby se prekryvaly tak, aby inference byla plynula. Prakticka poznamka: Dobre navrzene funkce prislusnosti jsou klic k dobre regulaci.

## Operace s fuzzy mnozinami
Fuzzy logika rozsiruje klasicke operace AND/OR/NOT na hodnoty z intervalu <0,1>. Konjunkce se typicky definuje pomoci t-normy (napr. minimum nebo soucin), disjunkce pomoci t-konormy (napr. maximum nebo algebraicky soucet). Negace se casto definuje jako 1 - a. Volba t-normy ovlivnuje konzervativnost systemu. Prakticka poznamka: Operace jsou analogie logickych spojek, ale s plynulymi hodnotami.

## T-normy a t-konormy
T-norma musi splnovat vlastnosti komutativita, asociativita, monotonnost a neutralni prvek 1. Casto se pouziva minimum nebo algebraicky soucin. T-konorma (s-norma) je dualni operace s neutralnim prvkem 0, napr. maximum nebo algebraicky soucet. Ruzne volby t-norem vedou k ruznemu chovani inference: minimum je konzervativni, soucin je "prizpusobivejsi" a tresta nizke hodnoty vice. Prakticka poznamka: Volba t-normy ovlivnuje citlivost pravidel.

## Agregace a kompozice pravidel
Pri agregaci se spojuji vystupy vice pravidel do jedne fuzzy mnoziny. Nejbeznejsi je maximum, ale pouziva se i soucet nebo prumer, pokud chceme zohlednit prispevek vsech pravidel. Kompozice pravidel se u fuzzy relaci provadi pomoci max-min kompozice. Volba agregace ovlivnuje, zda dominantni pravidlo prehlusi ostatni, nebo zda se vystupy budou "scitat". Prakticka poznamka: Agregace urcuje, jak se kombinuji pravidla v znalostni bazi.

## Fuzzy pravidla a znalostni baza
Fuzzy pravidla maji tvar IF (predpoklad) THEN (zaver). Predpoklad kombinuje lingvisticke termy a spojky, zaver urcuje vystupni fuzzy mnozinu. Mnozina pravidel tvori znalostni bazi, ktera reprezentuje expertni znalosti. Napriklad: IF teplota je vysoka AND tlak je nizky THEN ventil je hodne otevreny. Prakticka poznamka: Kvalita systemu stoji na kvalite pravidel.

## Konstrukce pravidel
Pravidla vznikaji bud z expertni znalosti, nebo z dat. Pokud je system maly, pravidla se typicky sestavuji manualne. U slozitejsich systemu se pravidla daji naucit automaticky pomoci algoritmu fuzzy uceni nebo neuro-fuzzy pristupu. Dulezite je zachovat konzistenci pravidel a pokryt vsechny relevantni situace. Konfliktni pravidla se resi agregaci nebo vahovanim. Prakticka poznamka: Pravidla by mela pokryvat cele spektrum vstupu.

## Vahovani pravidel
V nekterych systemech se pravidlum prirazuji vahy, ktere vyjadruji jejich spolehlivost nebo prioritu. Vaha se nasobi s aktivaci pravidla a ovlivnuje jeho prispevek k vystupu. To umoznuje kombinovat znalosti vice expertu nebo preferovat dulezitejsi pravidla. V praxi se vahy ladi empiricky nebo ucenim. Prakticka poznamka: Vahovani resi konflikty mezi pravidly.

## Fuzzifikace a inference
Fuzzifikace prevadi crisp vstupy na stupne prislusnosti ke kazdemu lingvistickemu termu. Nasledne se vyhodnoti predpoklady pravidel pomoci t-norm, cimz ziskame aktivaci pravidla. Vystupni fuzzy mnozina se ziska aplikaci implikace (napr. orezanim). Vice pravidel se spoji agregaci (napr. maximum). Tento proces se nazyva fuzzy inference. Prakticka poznamka: Fuzzy inference spojuje pravidla do jednoho fuzzy vystupu.

## Inference krok za krokem
Typicky fuzzy system ma vice vstupu a jeden vystup. Nejprve se pro kazdy vstup vypocita prislusnost ke vsem termum. Potom se vyhodnoti antecedenty pravidel, casto pomoci minima. Nasleduje implikace, ktera "oreze" vystupni fuzzy mnozinu podle aktivace pravidla. Nakonec se vsechny vystupy agreguji a defuzzifikuji. Tento postup je u Mamdaniho metody, ale podobne kroky se objevuji i u Sugeno pristupu. Prakticka poznamka: Vsechny kroky jsou mechanicke a daji se ilustrovat grafem.

## Vizualizace inference
Inference se casto vysvetluje graficky: fuzzy mnoziny na vstupu se prekryvaji s realnou hodnotou a z toho vyplyne aktivace pravidel. Tyto aktivace pak "orezavaji" vystupni mnoziny, ktere se nakonec spoji. Graficky pohled je velmi uzitecny, protoze ukazuje, proc se vystup meni plynule. Pro uceni je dobre nakreslit dva termy a ukazat, jak se jejich prislusnosti kombinuji. Prakticka poznamka: Grafy jsou nejlepsi pro intuici fuzzifikace a defuzzifikace.

## Sugeno vs Mamdani na prikladu
Predstavme si pravidlo IF teplota je vysoka THEN vystup = 0.8. V Mamdaniho pristupu by zaver byl fuzzy mnozina, ktera se orezava a agreguje. V Sugenove metode je zaver casto linearni funkce, napr. vystup = 0.5 * teplota + 2. Vysledny vystup se pak ziska vahovanym prumerem aktivaci. Sugeno metoda je vhodna, pokud chceme snadno analyzovat a optimalizovat system, Mamdani je vhodny pro interpretaci a vysvetleni. Prakticka poznamka: Sugeno je numericky efektivnejsi, Mamdani je vice "lingvisticky".

## Mamdaniho metoda
Mamdaniho inference je nejpouzivanejsi metoda v regulacnich ulohach. Postupuje v krocich: fuzzifikace, vyhodnoceni pravidel, implikace (typicky min), agregace (typicky max) a defuzzifikace. Vystupem je fuzzy mnozina, ktera se nakonec prevede na ostre cislo. Mamdaniho metoda je intuitivni a snadno se vysvetluje, proto je oblibena v praxi. Prakticka poznamka: Zdrazni, ze Mamdani je standard pro fuzzy regulaci.

## Sugeno a Tsukamoto
Sugeno metoda se lisi tim, ze vystup pravidla neni fuzzy mnozina, ale funkce vstupu (casto linearni). Vystup se pak ziska jako vazeny prumer. Tsukamoto metoda pouziva monotonni vystupni funkce a kazde pravidlo dava crisp hodnotu. Tyto metody jsou castejsi v automatizaci, kde je potreba analyticky jednodussi vystup. Mamdani je intuitivnejsi, Sugeno je lepsi pro optimalizaci a adaptivni uceni. Prakticka poznamka: Sugeno dava jednodussi defuzzifikaci.

## Srovnani metod inference
Mamdani je interpretovatelny, ale vyzaduje defuzzifikaci. Sugeno je numericky efektivni a snadno se optimalizuje, ale jeho vystupni pravidla nejsou tak intuitivni. Tsukamoto je mezikrok, kdy kazde pravidlo vraci crisp hodnotu. Volba metody zavisi na tom, zda je dulezite vysvetlovat pravidla nebo spis optimalizovat vykon. Prakticka poznamka: Pro vysvetleni je Mamdani nejjednodussi.

## Defuzzifikace
Defuzzifikace prevadi fuzzy vystup na crisp hodnotu. Nejbeznejsi je metoda teziste (centroid), ktera vypocita stred plochy pod agregovanou funkcni prislusnosti. Dalsi metody jsou bisektor, mean of maxima a largest of maxima. Volba metody ovlivnuje stabilitu a plynulost vystupu. Prakticka poznamka: Centroid dava nejhlads i vysledky, ale je vypocetne narocnejsi.

## Volba metody defuzzifikace
Centroid je nejpouzivanejsi, ale je vypocetne narocnejsi. Metody zalozene na maximech jsou rychle, ale mohou byt skokove a mene stabilni. Bisektor je kompromis, ale muze byt citlivy na tvar vystupu. V praxi se volba odvozuje od pozadavku na rychlost a hladkost. U systemu s real-time regulaci muze byt vhodne zvolit jednodussi metodu. Prakticka poznamka: Volba defuzzifikace ovlivni stabilitu regulatoru.

## Stabilita a citlivost fuzzy systemu
Fuzzy regulator by mel byt stabilni a nemel by oscilovat. Stabilitu ovlivnuje tvar funkci prislusnosti, hustota pravidel a volba defuzzifikace. Prilis strme funkce nebo nekonzistentni pravidla mohou zpusobit oscilace. Pri navrhu se proto provadi simulace a ladeni. Dulezite je i pokryti vstupniho prostoru, aby pro kazdy vstup existovalo alespon jedno pravidlo. Prakticka poznamka: Stabilita se casto testuje simulaci na realnych datech.

## Robustnost a interpretovatelnost
Jednou z vyhod fuzzy logiky je interpretovatelnost, protoze pravidla jsou v lidskem jazyce. To je rozdil oproti cernym skrinkam, jako jsou hluboke site. Na druhe strane je fuzzy system citlivy na volbu termu a pravidel. Robustnost lze zvysit prekryvem termu a vhodnym vahovanim. V praxi je kompromis mezi interpretovatelnosti a vykonem, zejmena kdyz system ucime z dat. Prakticka poznamka: Fuzzy system je vysvetlitelny, ale vyzaduje peclivy navrh.

## Fuzzy logika vs pravdepodobnost
Fuzzy logika neni nahodnost. Pravdepodobnost vyjadruje nejistotu, zda je tvrzeni pravdive, kdezto fuzzy logika vyjadruje neostrost pojmu. Tvrzeni "teplota je vysoka" muze mit pravdivost 0.7 i pri jistote, ze teplota je 25 stupnu. Rozliseni techto konceptu je casta zkouskova otazka. Prakticka poznamka: Zdrazni rozdil mezi neostrosti a nejistotou.

## Pravdepodobnost vs neostrost na prikladu
Kdyz rekneme "s pravdepodobnosti 0.7 bude zitra prset", jde o nahodnost a nejistotu. Kdyz rekneme "teplota je vysoka s prislusnosti 0.7", jde o neostrost pojmu "vysoka". Tyto pojmy se v praxi kombinuji, ale nemely by se zamenovat. Fuzzy logika muze byt kombinovana s pravdepodobnosti v neuro-fuzzy nebo fuzzy-bayesovskych modelech. Prakticka poznamka: Pravdepodobnost je o nevedomosti, fuzzy o neostrosti.

## Fuzzy vs pravdepodobnostni inference
V pravdepodobnostni inference kombinujeme pravdepodobnosti podle Bayesova vzorce a pracujeme s nahodnymi jevy. Fuzzy inference kombinuje pravdivostni hodnoty podle t-norem a t-konorem. Pokud potrebujeme modelovat jak neostrost, tak nejistotu, lze pouzit fuzzy pravdepodobnost nebo pravdepodobnostni fuzzy systemy. V praktickych projektech je dulezite rozlisit, zda nejistota pochazi z nedostatku informaci, nebo z neostrosti pojmu. Prakticka poznamka: Fuzzy a pravdepodobnost jsou komplementarni koncepty, ne konkurence.

## Matematicka interpretace
Fuzzy logika se da chapat jako obecnejsi logika, kde pravdivostni hodnoty tvori mnozinu <0,1> a spojky jsou zobecneny operatory. To umoznuje zavest algebraicky pohled na inference a analyzovat vlastnosti systemu. Napriklad volba t-normy ovlivnuje, zda je inference idempotentni nebo jak rychle klesa pravdivost. Tento formalni pohled je dulezity pro pochopeni vlastnosti fuzzy systemu a jejich stability. Prakticka poznamka: Fuzzy logika je formalni system s vlastni algebrou.

## Prakticke pouziti
Fuzzy logika se uplatnuje v regulaci, kde nahradi slozite matematicke modely jednoduchymi pravidly. Prikladem jsou pracky, klimatizace, automobile regulace nebo rozhodovaci systemy. V umele inteligenci se pouziva pro systemy s neurcitymi vstupy, kde klasicke prahove metody selhavaji. Prakticka poznamka: Uved konkretni aplikaci, napr. regulaci rychlosti ventilatoru.

## Priklad fuzzy regulatoru
Predstavme si regulator ventilatoru s vstupy teplota a vlhkost. Vstupni termy mohou byt "nizka", "stredni", "vysoka". Pravidla mohou znit: IF teplota je vysoka AND vlhkost je vysoka THEN rychlost je vysoka. Po fuzzifikaci vstupu se vypocita aktivace pravidel, agreguje se vystup a defuzzifikuje se rychlost. Takovy regulator se chova plynuleji nez klasicky prahovy regulator. Prakticka poznamka: Tento priklad ukazuje, jak fuzzy pravidla kopiruji lidske rozhodovani.

## Navrh fuzzy regulatoru
Navrh fuzzy regulatoru zacina volbou vstupnich a vystupnich promenych a definici jejich termu. Nasleduje volba tvaru funkci prislusnosti a sestaveni pravidel. Potom se provede testovani a ladeni parametru. Cilem je dosahnout stabilniho a hladkeho chovani. V praxi se fuzzy regulator kombinuje s klasickymi metodami, napr. PID, kdy fuzzy logika upravuje parametry regulatoru. Prakticka poznamka: Ladeni pravidel je casto iterativni proces.

## Neuro-fuzzy pristupy
Neuro-fuzzy systemy kombinuji neuronove site a fuzzy logiku. Fuzzy pravidla poskytuji interpretovatelnost, zatimco neuronove site umoznuji uceni parametru z dat. Typickym pristupem je ANFIS, kde se uceni provadi gradientne a upravuji se parametry funkci prislusnosti. Neuro-fuzzy systemy se pouzivaji, kdyz chceme zachovat interpretovatelnost, ale zaroven potrebujeme adaptaci. Prakticka poznamka: Neuro-fuzzy je kompromis mezi interpretovatelnosti a ucenim z dat.

## Hodnoceni a testovani fuzzy systemu
Po navrhu fuzzy systemu je nutne overit, jak se chova na testovacich datech. Sleduje se, zda vystup odpovida ocekavanim, jak system reaguje na hranicni vstupy a zda je stabilni. V praxi se meri i robustnost na sum a citlivost na parametry. Testovani casto odhali potrebu upravit funkce prislusnosti nebo pravidla. Prakticka poznamka: Validace systemu je stejne dulezita jako jeho navrh.

## Caste chyby a nedorozumeni
Mezi nejcastejsi chyby patri zamenovani fuzzy pravdivosti za pravdepodobnost. Dalsi problem je prilis malo termu, kdy system nereaguje plynule, nebo naopak prilis mnoho termu, kdy se znalostni baza stane neprehlednou. Chyby vznikaji i pri volbe funkce prislusnosti, kdy se termy malo prekryvaji a inference je trhana. U zkousky se casto ptaji na rozdil mezi fuzzy logikou a pravdepodobnosti, nebo na kroky Mamdaniho inference. Prakticka poznamka: Jednoznacne oddel neostrost od nejistoty.

## Fuzzy logika v rozhodovani
Fuzzy logika se uplatnuje i v rozhodovacich systemech, kde se hodnoti vice kriterii. Napriklad vyber dodavatele muze zahrnovat cenu, kvalitu a rychlost. Fuzzy pravidla pak umi kombinovat tyto faktory a dat vysledne hodnoceni. V takovych pripadech se fuzzy logika chova jako multikriterialni agregace. V praxi se takove systemy pouzivaji v rizeni projektu, finance nebo diagnostice. Prakticka poznamka: Fuzzy rozhodovani je prirozeny doplnek fuzzy regulace.

## Fuzzy logika v diagnostice
V diagnostickych systemech se fuzzy pravidla pouzivaji k vyhodnoceni stavu na zaklade symptomu. Napriklad "vysoka teplota" a "stredni tlak" mohou vest k pravidlu "pravdepodobne prehreti" s urcitou mirou. Tento pristup je vhodny tam, kde se symptomy prekryvaji a nelze stanovovat ostre hranice. Fuzzy diagnostika se objevuje v prumyslu i v medicine. Prakticka poznamka: Diagnostika je typicka aplikace fuzzy inference.

## Vazba na softcomputing
Fuzzy logika je soucasti softcomputingu spolu s neuronovymi sitemi a evolucnimi algoritmy. V softcomputingu se prijima, ze presne modely nejsou vzdy nutne, pokud system umi produkovat dobre priblizne reseni. Fuzzy logika k tomu prispiva interpretovatelnymi pravidly a hladkym chovanim. Kombinace fuzzy a neuronovych siti (neuro-fuzzy) je typickym prikladem. Prakticka poznamka: Softcomputing klade duraz na prakticke reseni misto matematicke presnosti.

## Rozsireni fuzzy logiky
Existuji i rozsireni fuzzy logiky, napriklad intervalove fuzzy mnoziny, kde prislusnost neni jedno cislo, ale interval. Dalsim smerem jsou typu-2 fuzzy systemy, ktere modeluji nejistotu v samotne prislusnosti. Tato rozsireni jsou pouzivana v systemech s vysokou nejistotou nebo s nekvalitnimi daty. Jsou slozitejsi, ale mohou byt robustnejsi. Prakticka poznamka: Intervalove fuzzy mnoziny resi nejistotu v parametrech.

## Kratky priklad kompletniho vypoctu
Uvedme jednoduchy system s jednim vstupem teplota a vystupem rychlost. Termy pro teplotu jsou "nizka" a "vysoka" s prislusnostmi mu_nizka(20)=0.8 a mu_vysoka(20)=0.2. Pravidla: IF teplota je nizka THEN rychlost je nizka, IF teplota je vysoka THEN rychlost je vysoka. Po fuzzifikaci dostaneme aktivace 0.8 a 0.2, vystupni mnoziny se orezou a agreguji. Defuzzifikace centroidem da vystup nekde mezi nizkou a stredni rychlosti. Tento priklad ukazuje mechanicky postup a plynuly vysledek. Prakticka poznamka: Ciselny priklad pomaha u zkousky demonstrovat inference.

## Intuice pro rychle vysvetleni
Pokud potrebujes rychle vysvetlit fuzzy logiku, zacni pojmem fuzzy mnozina a funkce prislusnosti. Pak ukaz jednoduchy priklad: "teplota je vysoka" ma hodnotu 0.7 a z toho plyne stredni rychlost ventilatoru. Nakonec zmin kroky inference a defuzzifikace. Tato kratka intuice casto staci pro zkousku a pomaha propojit pojmy s praxi. Prakticka poznamka: Kratky priklad s teplotou a ventilatorem je nejcastejsi.

## Shrnuti
Fuzzy logika rozsiruje klasickou logiku o plynule hodnoty pravdivosti a umoznuje formalne pracovat s mlhavymi pojmy. Zakladem jsou fuzzy mnoziny a funkce prislusnosti, ktere urcuji, do jake miry prvek patri do pojmu. Jazykove promenne a fuzzy pravidla formuji znalostni bazi, na kterou se aplikuje inference. Mamdaniho metoda je standardni postup pro fuzzifikaci, vyhodnoceni pravidel, agregaci a defuzzifikaci. Rozdil od pravdepodobnosti je v tom, ze fuzzy logika resi neostrost, ne nejistotu. V praxi se fuzzy logika pouziva v regulaci a rozhodovacich systemech, kde umoznuje prelozit expertni znalost do matematickeho modelu. Prakticka poznamka: U zkousky zdurazni definici fuzzy mnoziny, operace a proces Mamdaniho inference.

## Kratke shrnuti pro zkousku
Pro rychle opakovani si pamatuj: fuzzy mnozina je dana funkcni prislusnosti, jazykove promenne maji termy jako "teply" a pravidla IF-THEN popisuji expertni znalost. Inference se sklada z fuzzifikace, vyhodnoceni pravidel, agregace a defuzzifikace. Mamdani je nejcastejsi metoda, Sugeno pouziva funkce. Fuzzy logika neni pravdepodobnost, ale neostrost pojmu. Prakticka poznamka: Zkouska casto chce vysvetlit rozdil fuzzy vs pravdepodobnost.

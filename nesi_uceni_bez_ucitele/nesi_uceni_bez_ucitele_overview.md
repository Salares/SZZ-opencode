# Uceni bez ucitele: Kohonenovy samoorganizacni mapy a ART

## Uvod do uceni bez ucitele
Uceni bez ucitele je pristup, kdy model dostava pouze vstupy a sam hleda strukturu nebo vzory v datech. Na rozdil od uceni s ucitelem nemame cilove vystupy, a proto je cilem obvykle shlukovani, redukce dimenze nebo objeveni latentnich struktur. Uceni bez ucitele je klicove v situacich, kdy nemame anotovana data, ale potrebujeme porozumet datovemu prostoru. Typickymi priklady jsou segmentace zakazniku, analyza obrazovych rysu nebo detekce anomalii. V teto otazce se soustredime na dve klasicke technologie: Kohonenovy samoorganizacni mapy a adaptivni rezonancni teorii (ART). Prakticka poznamka: u zkousky je vhodne vysvetlit, ze uceni bez ucitele je o objevovani struktury, ne o predikci cilove hodnoty.

## Rozdil mezi ucenim s ucitelem a bez ucitele
Uceni s ucitelem vyzaduje cilove vystupy a optimalizuje chybu, zatimco uceni bez ucitele optimalizuje podobnost a strukturu. V uceni bez ucitele neexistuje jednoznacna ztrata, a proto je dulezite volit vhodne metriky a interpretaci. Napriklad u shlukovani posuzujeme, zda jsou shluky kompaktni a oddelene. Tento rozdil ovlivnuje i adaptacni algoritmy. Kohonenovy mapy pracuji s topologii a ART resi problem stability a plasticity, ale ani jeden neoptimalizuje chybu ve smyslu supervised learning. Prakticka poznamka: u zkousky zduraznete, ze uceni bez ucitele vyzaduje interpretaci vysledku, protoze neexistuje cilovy vystup.

## Typicke ulohy uceni bez ucitele
Uceni bez ucitele zahrnuje shlukovani, redukci dimenze a odhalovani latentnich faktoru. Shlukovani hledá skupiny podobnych objektu, redukce dimenze zjednodusuje data pri zachovani informaci a odhalovani latentnich faktoru hledá skryte vlastnosti, ktere vysvetluji variabilitu. Kohonenovy samoorganizacni mapy lze pouzit jak pro shlukovani, tak pro vizualizaci v nizsi dimenzi. ART je naopak zamereny na stabilni tvorbu kategorii. V praxi se tyto metody pouzivaji jako prvni krok v analyzach, kdy potrebujeme pochopit strukturu dat. Prakticka poznamka: u zkousky je dobre uvest priklad segmentace zakazniku jako typicke ulohy uceni bez ucitele.

## Priprava dat a volba metriky podobnosti
Kvalita uceni bez ucitele zavisi na tom, jak jsou data pripravena. Nejprve je nutne odstranit chybejici hodnoty, sjednotit skaly a zvazit, ktere promenne jsou skutecne relevantni. Metrika podobnosti urcuje, co znamena byt si podobny. Eukleidovska vzdalenost je vhodna pro numericka data, ale pro binarni data je vhodnejsi Jaccard nebo Hamming. V ART se podobnost meri pomoci shody mezi vstupem a kategorii. Volba metriky muze zmenit tvar shluku, a proto by mela odpovidat realne interpretaci problemu. V praxi se casto testuje vice metrik a vyhodnocuje se, ktera vede k lepe interpretovatelnym shlukum. Prakticka poznamka: u zkousky zminte, ze metrika podobnosti je rozhodujici, protoze bez cilovych vystupu nemame jine voditko.

## Zakladni princip Kohonenovych map
Kohonenovy samoorganizacni mapy (SOM) jsou site, ktere mapuji vysokorozmerna data na nizkorozmernou mrizku, obvykle 2D. Kazdy neuron v mrizce ma vektor vah stejne dimenze jako vstup. Pri uceni se pro kazdy vstup najde nejblizsi neuron (best matching unit, BMU) a ten se spolu se svymi sousedy posune smerem ke vstupu. Tim se vytvari topologicka mapa, kde podobne vstupy lezi blizko sebe. Kohonenovy mapy tak propojuji shlukovani a vizualizaci. Prakticka poznamka: u zkousky je vhodne vysvetlit, ze SOM zachovava topologii, tedy vztahy podobnosti mezi vstupy.

## Architektura SOM a mrizka neuronu
SOM se sklada z mrizky neuronu, ktera muze byt ctvercova nebo hexagonalni. Kazdy neuron obsahuje vektor vah a tyto vahy se postupne adaptuji. Rozmer mrizky urcuje, jak detailni mapu dostaneme. Male mrizky vytvari hrube shluky, velke mrizky umoznuji jemnejsi rozliseni, ale vyzaduji vice dat. Inicializace vah muze byt nahodna nebo zalozena na PCA. Dulezite je, ze struktura mrizky je pevna a uceni pouze meni vahy. Prakticka poznamka: u zkousky zminte, ze volba velikosti mrizky ovlivnuje granularity vyslednych shluku.

## Metrika vzdalenosti a vyber BMU
Kohonenovy mapy pouzivaji metriku vzdalenosti mezi vstupem a vahami neuronu, casto eukleidovskou. Nejblizsi neuron se naziva BMU a jeho index urcuje, kde se vstup zobrazi na mape. Vyber BMU je kriticky, protoze na nem stoji celý adaptacni krok. Pokud je metrika spatne zvolena, mapa nebude odrazet skutecnou podobnost dat. V praxi se nekdy pouzivaji i jine metriky, napriklad kosinusova. Prakticka poznamka: u zkousky je vhodne zminit, ze volba metriky urcuje, co znamena podobnost v SOM.

## Aktualizace vah a funkce sousedstvi
Po vyberu BMU se vahy BMU a jeho sousedu posunou smerem ke vstupu. Aktualizace se ridí learning rate a funkcí sousedstvi, ktera urcuje, jak silne se meni sousedni neurony. Funkce sousedstvi obvykle klesa s vzdalenosti v mrizce a s casem uceni. Na zacatku uceni je oblast sousedstvi velka, aby se mapa zorganizovala globalne, pozdeji se zmensuje pro jemne doladeni. Tento proces je dulezity pro zachovani topologie. Prakticka poznamka: u zkousky je uzitecne zduraznit, ze postupne zmensovani sousedstvi je analogie k hrubemu a jemnemu uceni.

## Topologicke zachovani a vizualizace
Hlavni vyhodou Kohonenovych map je topologicke zachovani, tedy to, ze podobne vstupy jsou umisteny blizko sebe. To umoznuje vizualizovat vysoke dimenze v nizkem prostoru. Krome samotne mapy se casto pouziva U-matrix, ktera zobrazuje vzdalenosti mezi sousednimi neurony a odhaluje hranice shluku. V praxi je vizualizace SOM velmi uzitecna pro pruzkum dat. Interpretace mapy vsak vyzaduje domenovou znalost. Prakticka poznamka: u zkousky zminte, ze SOM funguje i jako vizualni nastroj pro cloveka.

## Parametry uceni SOM
Klicove parametry SOM jsou velikost mrizky, learning rate, funkce sousedstvi a pocet epoch. Nespravne nastaveni vede k mapam, ktere nejsou stabilni nebo nejsou dobre organizovane. V praxi se parametry casto ladí empiricky. Dulezite je zajistit, aby uceni probihalo dostatecne dlouho, ale ne tak dlouho, aby se mapa preucila na sum. Pokud je learning rate prilis vysoka, vaha osciluje, pokud prilis nizka, uceni se zastavi. Prakticka poznamka: u zkousky je dobre zminit, ze SOM vyzaduje ladeni parametru podobne jako uceni s ucitelem.

## Normalizace vstupu pro SOM
Kohonenovy mapy jsou citlive na skaly vstupnich promennych, proto je normalizace vstupu nezbytna. Pokud jedna promenna ma mnohem vetsi rozsah nez druha, ovlivni vzdalenost a BMU bude vybirat neurony podle dominantni promenne. Standardizace na nulovy prumer a jednotkovy rozptyl nebo min-max scaling pomaha zajistit, ze vsechny promenne prispivaji rovnomerne. Normalizace je dulezita i pro ART, protoze vigilance parameter zavisi na podobnosti vstupu s kategorii. V praxi je vhodne testovat, jak se zmeni mapa po normalizaci. Prakticka poznamka: u zkousky zminte, ze bez normalizace muze SOM vyrazne zkreslit shluky.

## Inicializace vah a stabilita mapy
Inicializace vah ovlivnuje, jak rychle se SOM zorganizuje. Nahodna inicializace je jednoducha, ale muze vyzadovat vice epoch pro stabilizaci. Inicializace zalozena na PCA nebo na nahodnych vzorcich z dat urychluje konvergenci a zlepsuje topologicke zachovani. U ART inicializace vah ovlivnuje prvotni tvorbu kategorii, protoze pocatecni vahy urcuji, jak snadno dojde k rezonanci. V praxi je vhodne zkontrolovat, zda mapy pri ruznych inicializacich vedou k podobnym shlukum, jinak muzeme mit nestabilni vysledek. Prakticka poznamka: u zkousky je dobre zminit, ze inicializace vah je dulezita zejmena u malych datovych souboru.

## SOM a vztah ke shlukovacim metodam
SOM je casto porovnavana s k-means shlukovanim. Oba pristupy hledeji prototypy, ale SOM navic zachovava topologii a ma strukturovanou mrizku. K-means vraci pouze centroids, zatimco SOM navraci mape, kterou lze vizualizovat. Pokud nam jde jen o shluky, k-means je jednodussi, ale pokud chceme vizualizaci a zachovani vztahu, SOM je vhodnejsi. V praxi se SOM pouziva jako nastroj pro exploraci, zatimco k-means je casto pouzivan pro automatizovane shlukovani. Prakticka poznamka: u zkousky lze uvest, ze SOM je neparametricka a pruzkumná metoda s vizualnim vystupem.

## U-matrix a komponentni mapy
Krome samotne mapy se u SOM pouziva U-matrix, ktera zobrazuje vzdalenosti mezi sousednimi neurony. Velke vzdalenosti na U-matrix casto odpovidaji hranicim shluku. Komponentni mapy naopak zobrazuji hodnoty jednotlivych promennych napric mrizkou. Tyto vizualizace pomahaji pochopit, co shluky znamenaji a jak se promenne rozkladaji v prostoru mapy. V praxi se U-matrix pouziva jako prvni krok pro interpretaci shluku. Prakticka poznamka: u zkousky je dobre zminit, ze U-matrix umoznuje videt hranice shluku bez explicitniho shlukovani.

## Matematicky zapis aktualizace vah v SOM
Aktualizace vah v SOM se casto zapisuje jako w_i(t+1) = w_i(t) + alpha(t) * h_{bi}(t) * (x - w_i(t)). Zde w_i je vaha neuronu, x je vstup, alpha je learning rate a h_{bi} je funkce sousedstvi mezi BMU a neuronem i. Tento zapis ukazuje, ze vahy se posouvaji smerem ke vstupu, ale s intenzitou zavisle na vzdalenosti v mrizce. Funkce sousedstvi je casto gaussovska a postupne se zuzuje. Matematiky zapis pomaha pochopit, ze SOM je forma adaptivniho mapovani podobna k-means, ale s topologickou vazbou. Prakticka poznamka: u zkousky je vhodne ukazat tuto rovnici a vysvetlit, co znamena kazdy clen.

## Topologicka kontinuita a sousednost
SOM zachovava topologii, protoze sousedni neurony se uci podobne. Pokud vstup aktivuje urcity neuron, jeho sousede se take posunou, a tim vznikaji hladke prechody na mape. Tento princip zarucuje, ze podobne vzory jsou blizko sebe, zatimco odlisne vzory jsou daleko. Topologicka kontinuita je dulezita pri vizualizaci, protoze umoznuje interpretovat mapu jako prostor podobnosti. Pokud se funkce sousedstvi zanedba, mapa se zhrouti na shluky bez topologie. Prakticka poznamka: u zkousky je uzitecne zduraznit, ze topologicke zachovani je hlavni rozdil oproti jednoduchemu shlukovani.

## SOM versus PCA a redukce dimenze
SOM je casto porovnavana s PCA, protoze obe metody redukuji dimenzi. PCA je linearni metoda, ktera maximalizuje rozptyl, zatimco SOM je nelinearni a zachovava topologii. PCA je vhodna pro rychly prehled, ale nezachycuje nelinearni struktury. SOM je vypoctove narocnejsi, ale poskytuje bohatsi vizualni vystup. V praxi se PCA pouziva jako predzpracovani pro SOM, aby se snizil rozmer vstupu a zrychlilo uceni. Prakticka poznamka: u zkousky lze uvest, ze SOM je nelinearni alternativa pro redukci dimenze oproti PCA.

## Kombinace uceni bez ucitele a s ucitelem
Uceni bez ucitele se casto kombinuje s ucenim s ucitelem. Napriklad SOM muze slouzit jako predzpracovani, ktere vytvori shluky nebo snizi dimenzi, a potom se pouzije klasifikator na vystupu. ART muze tvorit kategorie, ktere se nasledne oznaci a pouziji v supervised uceni. Tento pristup pomaha, kdyz nemame dostatek oznacenych dat, ale chceme vyuzit strukturu dat. V praxi se takovy hybridni pristup pouziva v obrazu a textu. Prakticka poznamka: u zkousky je vhodne zminit, ze uceni bez ucitele muze slouzit jako feature extraction pro uceni s ucitelem.

## Detail stability-plasticity dilema
Stability-plasticity dilema rika, ze uceni musi byt dostatecne plasticke, aby prijimalo nove informace, ale dostatecne stabilni, aby nezapominalo stare znalosti. V uceni bez ucitele je to kriticke, protoze data mohou prichazet postupne a neexistuje explicitni cil. ART resi tento problem pomoci vigilance parametru a resetu, ktery zabrani zmenam existujicich kategorii, pokud nejsou dostatecne podobne. Tento koncept je dulezity i mimo ART, protoze ukazuje, proc nektere modely trpi catastrophic forgetting. Prakticka poznamka: u zkousky je uzitecne zminit, ze stability-plasticity je klíčový problem v online uceni.

## Varianty ART a Fuzzy ART
ART ma vice variant podle typu dat. ART1 je urcena pro binarni data, ART2 pro realna data a Fuzzy ART kombinuje ART s fuzzy logikou. Fuzzy ART pouziva fuzzy AND operaci a je vhodna pro spojite vstupy. Varianty se lisi i v tom, jak se pocita podobnost a jak se aktualizuji vahy. V praxi se Fuzzy ART casto pouziva, protoze zvlada realna data bez slozite transformace. Prakticka poznamka: u zkousky lze zminit, ze ART ma vice variant podle typu vstupu.

## Online uceni a prace s datovym tokem
Uceni bez ucitele se casto pouziva v online scenarich, kde data prichazeji postupne. SOM lze trenovat inkrementalne, ale je treba sledovat, zda nedochazi k posunu mapy, ktery narusi interpretaci. ART je navrzena prave pro online uceni, protoze umoznuje pridavat nove kategorie bez preucovani cele site. V praxi se to hodi pri detekci anomalii nebo pri analyzach uzivatelskeho chovani v case. Prakticka poznamka: u zkousky je dobre uvest, ze ART je vhodna pro dynamicka data, protoze podporuje stabilni uceni.

## Caste chyby a interpretacni pasty
V uceni bez ucitele je snadne udelat chybu pri interpretaci shluku. Nekdy shluky vzniknou jen kvuli nevhodne normalizaci nebo spatne zvolene metrike vzdalenosti. U SOM muze prilis mala mrizka skryt strukturu, prilis velka zase vytvori umely sum. U ART muze vysoka vigilance vytvořit prilis mnoho kategorii, ktere nejsou interpretovatelne. Proto je dulezite kombinovat metriky kvality s domenovou znalosti. Prakticka poznamka: u zkousky zminte, ze interpretace shluku je kriticka a vyzaduje kontext.

## Prakticke pouziti Kohonenovych map
Kohonenovy mapy se pouzivaji pro segmentaci zakazniku, analyzu obrazovych rysu, bioinformatiku nebo analyzu textu. V praxi se SOM pouziva jako nastroj pro pruzkum dat pred tim, nez se pouziji supervised modely. Napriklad v marketingu lze pomocí SOM identifikovat skupiny zakazniku s podobnym chovanim. V obrazovem zpracovani lze SOM pouzit k vizualizaci rysu nebo k redukci dimenze. Prakticka poznamka: u zkousky je vhodne uvest aspon jednu konkretní aplikaci, aby bylo zrejme, proc jsou Kohonenovy mapy uzitecne.

## Uvod do adaptivni rezonancni teorie (ART)
Adaptivni rezonancni teorie resi problem stability-plasticity, tedy jak se naucit nove vzory bez zapomenuti starych. ART vytvari kategorie tak, aby byly stabilni, ale zaroven umoznovaly uceni novych vzoru. V uceni bez ucitele je to klicovy problem, protoze data prichazeji postupne a model musi reagovat na novinky. ART se sklada z vrstev F1 a F2 a z orientacniho subsystemu, ktery rozhoduje, zda vstup odpovida existujici kategorii. Prakticka poznamka: u zkousky zduraznete, ze ART bylo navrzeno jako reseni stability-plasticity dilema.

## Architektura ART: vrstvy F1 a F2
V ART jsou vstupy zpracovany ve vrstve F1, kde se vytvari reprezentace. Vrstva F2 obsahuje kategorie, ktere soutězi o to, ktera nejlepe odpovida vstupu. Pokud vyhrana kategorie splnuje kriterium podobnosti, dochazi k rezonanci a vahy se upravi. Pokud ne, aktivuje se reset a hledá se nova kategorie. Tento mechanizmus umoznuje dynamickou tvorbu kategorii. Prakticka poznamka: u zkousky je dobre popsat, ze ART je kombinace souteze a kontroly podobnosti.

## Vigilance parameter a rezonance
Vigilance parameter urcuje, jak prísne musi byt vstup podobny existujici kategorii. Nizka vigilance vede k tomu, ze se data sdruzuji do mensiho poctu kategorii, vysoka vigilance naopak vytvari mnoho jemnych kategorii. Tento parametr tak urcuje granularity shluku. Pokud vstup nesplni vigilance, dojde k resetu a hledani nove kategorie. Rezonance nastane, kdyz je podoba dostatecna, a pak se vahy aktualizuji. Prakticka poznamka: u zkousky zminte, ze vigilance parameter je jednim z nejdulezitejsich parametru ART.

## Ladeni vigilance parametru
Volba vigilance parametru je citliva, protoze ovlivnuje pocet kategorii i stabilitu. Pokud je vigilance prilis nizka, kategorie budou prilis siroke a ztrati se detailni struktura dat. Pokud je naopak prilis vysoka, model vytvori mnoho kategorii, ktere mohou byt tezko interpretovatelne a mohou preucit na sum. V praxi se vigilance ladi iterativne, casto s pomocí metrik kvality shluku a domenove znalosti. Nektere implementace umoznuji adaptivni vigilance, kdy se parametr meni podle potreby. Prakticka poznamka: u zkousky je vhodne zminit, ze vigilance je analogie k nastaveni prahu podobnosti v shlukovani.

## Interpretace kategorii v ART
V ART vznikaji kategorie, ktere je treba interpretovat. Protoze ART neni supervised, musime kategorie popsat na zaklade obsahu dat. V praxi to znamena prozkoumat, jake vstupy do kategorie nejcasteji patri, a priradit jim popis. Pokud se ART pouziva pro detekci anomalii, kategorie s malo vzorky mohou odpovidat vyjimecnym situacim. Interpretace je proto klíčova pro prakticke pouziti. Dobra interpretace vyzaduje kombinaci statistickych ukazatelu a domenove znalosti. Prakticka poznamka: u zkousky je uzitecne rict, ze ART tvori kategorie, ale jejich vyznam musi dodat analytik.

## Uceni v ART a stabilita-plasticita
Uceni v ART je navrzeno tak, aby bylo stabilni. Kdyz dojde k rezonanci, vahy se aktualizuji smerem k nove reprezentaci. Zmena je ale kontrolovana tak, aby se neztratily predchozi znalosti. Tím se resi problem plasticity a stability. V praxi to znamena, ze ART muze postupne ucit nove kategorie, ale nemeni vyrazne stare kategorie. Tento pristup je vyhodny v online scenarich, kde data prichazeji postupne. Prakticka poznamka: u zkousky je vhodne vysvetlit, ze ART se snazi udrzet rovnovahu mezi ucenim noveho a zachovanim stareho.

## Porovnani SOM a ART
Kohonenovy mapy a ART maji odlisny cil. SOM vytvari topologickou mapu a klade duraz na vizualizaci a zachovani sousednosti, zatimco ART se zameruje na stabilni tvorbu kategorii. SOM pracuje s pevnou mrizkou, ART vytvari kategorie dynamicky podle vigilance parametru. V praxi se SOM pouziva pro pruzkum dat a vizualizaci, ART pro online shlukovani a adaptivni klasifikaci. Oba pristupy jsou neparametricke a unsupervised, ale jejich interpretace se lisi. Prakticka poznamka: u zkousky je dobre uvest jeden rozdil v tom, jak se shluky tvori.

## Hodnoceni vysledku uceni bez ucitele
Protoze uceni bez ucitele nema cilove vystupy, je hodnoceni vysledku obtiznejsi. Pouzivaji se metriky jako silhouette, Davies-Bouldin nebo Calinski-Harabasz, ktere meri kompaktnost a separaci shluku. U SOM se hodnoti i topologicka chyba, tedy jak dobre mapa zachovava sousednost. U ART se hodnoti stabilita kategorii a jejich interpretovatelnost. V praxi je casto nejdulezitejsi kvalitativni interpretace shluku. Prakticka poznamka: u zkousky zminte, ze evaluace uceni bez ucitele je kombinace metrik a lidske interpretace.

## Prakticky workflow uceni bez ucitele
Workflow zacina pripravenim dat a vyberem metriky vzdalenosti. Potom zvolime metodu, napriklad Kohonenovy mapy nebo ART, a nastavime parametry. Nasleduje trenovani a vizualizace vysledku. V praxi je potreba iterovat mezi parametry a interpretaci, protoze neexistuje jednoznacna optimalni volba. Kvalita vysledku se hodnoti kombinaci metrik a domenoveho poznani. Prakticka poznamka: u zkousky je dobre zduraznit, ze uceni bez ucitele je iterativni a interpretativni proces.

Workflow by mel zahrnovat i ulozeni mapy nebo kategorii, aby bylo mozne vysledek znovu analyzovat a porovnat s budoucimi daty. Tento krok je dulezity v praxi, kde se data meni v case. Prakticka poznamka: u zkousky lze dodat, ze reprodukovatelnost je dulezita i u neparametrickych metod.

## Aplikace a shrnuti
Uceni bez ucitele je vyuzivano v segmentaci trhu, bioinformatice, detekci anomalii a analyzach obrazovych dat. Kohonenovy samoorganizacni mapy prinaseji prehlednou vizualizaci a topologicke zachovani, ART zase stabilni adaptivni kategorizaci. Oba pristupy ukazuji, jak lze organizovat data bez ciloveho vystupu. Pochopeni techto metod je dulezite pro praxi, protoze mnoho realnych dat neni oznaceno. Prakticka poznamka: v zaveru je vhodne shrnout, ze uceni bez ucitele je o hledani struktury, ne o predikci.

V modernich projektech se uceni bez ucitele casto kombinuje s vizualnimi analytickymi nastroji, aby bylo mozne vysledky vysvetlit lidem mimo datovy tym. To je dulezite pri rozhodovani, kdy shluky musi mit obchodni nebo vedecky smysl. Spravne pojmenovani shluku a popis jejich charakteristik je proto stejne dulezite jako samotny algoritmus. Prakticka poznamka: u zkousky lze zminit, ze uceni bez ucitele vyzaduje aktivni interpretaci, jinak je vysledek nepouzitelny.
Tyto vysledky podporuji konkretni rozhodovani v praxi.

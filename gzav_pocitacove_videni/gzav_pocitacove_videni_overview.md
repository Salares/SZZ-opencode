# Zaklady pocitacoveho videni a moderni aplikace

## Uvod do pocitacoveho videni
Pocitacove videni je obor, ktery se snazi umoznit pocitacum porozumet obrazu a videu. Zakladni ulohy zahrnuji detekci hran, filtrovani obrazu, matematickou morfologii, segmentaci a nasledne strojove uceni pro rozpoznavani objektu. Cilem je prelozit obrazove data do informaci, ktere lze vyuzit pri rozhodovani. Moderni aplikace zahrnuji autonomni rizeni, medicinskou diagnostiku a bezpecnostni systemy. V tomto tematu je dulezite videt, jak na sebe navazuji klasicke techniky zpracovani obrazu a moderni metody strojoveho uceni. Prakticka poznamka: u zkousky je vhodne zminit, ze pocitacove videni je kombinace signaloveho zpracovani a strojoveho uceni.

## Reprezentace obrazu a pixel
Digitalni obraz lze chapat jako matici pixelu, kde kazdy pixel ma hodnotu intenzity nebo barvy. U sedotonoveho obrazu je hodnota typicky 0 az 255, u barevneho obrazu mame tri kanaly. Reprezentace obrazu urcuje, jak se s nim bude pracovat. V praxi se casto pouzivaji i jine barevne prostory, jako je HSV nebo Lab, ktere lepe odpovidaji vnimani. Prevod mezi prostory je zakladni krok, pokud chceme zduraznit konkretni vlastnost, napr. jas. Prakticka poznamka: u zkousky je vhodne zminit, ze zmena barevneho prostoru muze zjednodusit segmentaci.

## Barevne prostory a vnimani barvy
Barevne prostory popisuji, jak jsou barvy reprezentovany. RGB je technicky standard pro zobrazeni, ale neni optimalni pro analyzu. HSV oddeluje jas a odstin, Lab je perceptualne uniformni. Pokud chceme segmentovat objekty podle barvy, casto je lepsi prevest obraz do HSV a pracovat s odstinem. Barevne prostory jsou dulezite i pro korekci osvetleni, protoze umoznuji oddelit jas od barevne informace. V praxi se pouziva i YCbCr v kompresi a video standardech. Prakticka poznamka: u zkousky zminte, ze volba barevneho prostoru muze zmenit stabilitu detekce hran i segmentace.

## Predzpracovani a normalizace
Predzpracovani zahrnuje normalizaci hodnot, odstraneni sumu a pripadne zmenu velikosti. Normalizace usnadnuje porovnani obrazku a zlepsuje stabilitu algoritmu. U videni je dulezite odstranit artefakty, ktere by mohly ovlivnit detekci hran nebo segmentaci. V praxi se casto pouziva histogram equalization, ktera zlepsi kontrast. Predzpracovani je tedy prvnim krokem, ktery pripravuje data pro dalsi operace. Prakticka poznamka: u zkousky je dobre uvest, ze bez normalizace mohou byt vysledky detekce hran nestabilni.

## Histogramy a prahovani
Histogram obrazu popisuje rozlozeni intenzit a pomaha rozhodnout, jak nastavit prahovani. Globalni prahovani pouziva jeden prah pro cely obraz, adaptivni prahovani pocita prah lokalne podle okolí. To je uzitecne pri nerovnomernem osvetleni. Histogram equalization je metoda, ktera rozlozi intenzity rovnomerne a zvysi kontrast. V praxi se histogramy pouzivaji i pro korekci expozice a detekci prepaleni. Prahovani je zakladni segmentacni metoda, ale selhava, pokud jsou objekty a pozadi podobne. Prakticka poznamka: u zkousky vysvetlete, jak histogram pomaha zvolit prah pro segmentaci.

## Konvoluce jako zaklad filtrovani obrazu
Filtrovani obrazu je zalozeno na konvoluci, kdy se pres obraz posouva kernel a vypocita se nova hodnota pixelu. Kernel urcuje, zda dochazi k rozmazani nebo ostreni. Low-pass filtry potlacuji sum a vyhlazuji obraz, high-pass filtry naopak zvyraznuji detaily. Konvoluce je zakladni operace, ze ktere vychazi mnoho pokrocilych algoritmu. Porozumeni konvoluci je klicove pro pochopeni, proc filtry funguji. Prakticka poznamka: u zkousky je vhodne ukazat maly kernel a popsat, jak se aplikuje na obraz.

## Filtrovani obrazu a odstraneni sumu
Filtrovani obrazu slouzi k odstraneni sumu a k vyhlazeni. Typicke filtry jsou prumerovaci filtr, Gaussuv filtr a medianovy filtr. Gaussuv filtr je oblibeny, protoze zachovava globalni strukturu a potlaci sum, zatimco medianovy filtr je vhodny pro impulsni sum. Volba filtru zavisi na typu sumu a na tom, zda chceme zachovat hrany. V praxi se casto kombinuje vice filtru, aby se dosahlo dobre rovnovahy mezi vyhlazenim a zachovanim detailu. Prakticka poznamka: u zkousky zminte, ze medianovy filtr je vhodny pro salt-and-pepper sum.

## Modely sumu a denoising
Sum v obraze muze byt gaussovsky, impulsni nebo speckle. Rozpoznani typu sumu pomaha zvolit spravny filtr. Gaussuv sum se casto odstranuje Gaussovym filtrem nebo bilateralnim filtrem, impulsni sum je lepe odstranitelny medianem. Bilateralni filtr zachovava hrany, protoze kombinuje vzdalenost v prostoru a rozdil intenzity. V praxi se u modernich metod pouziva i denoising zalozeny na strojovem uceni, ale klasicke filtry jsou stale zakladni. Prakticka poznamka: u zkousky je vhodne zminit, ze potlaceni sumu ovlivnuje detekci hran i segmentaci.

## Ostreni a high-pass filtry
Ostreni obrazu zvysuje kontrast na hranach a zvyraznuje detaily. Pouziva se Laplaceuv filtr nebo unsharp masking. High-pass filtry odstraní nizkofrekvencni slozky a ponechaji rychle zmeny intenzity. Ostreni je uzitecne pred detekci hran, protoze zvysuje vyraznost prechodů. Nicmene prilis silne ostreni muze zesilit sum. Prakticka poznamka: u zkousky je dobre zminit, ze ostreni muze zhorsit vysledek, pokud je obraz prilis zasumeny.

## Textura a Gabor filtry
Textura popisuje opakujici se vzory a je dulezita pro rozpoznavani povrchu nebo materialu. Gabor filtry jsou oblibene, protoze reaguji na urcite frekvence a orientace. Kombinace vice Gabor filtru vytvari popis textury, ktery lze pouzit v klasifikaci. Texturove rysy doplnuji detekci hran, protoze hrany zachycuji hranice, zatimco textura popisuje vnitrni strukturu. Prakticka poznamka: u zkousky zminte, ze Gabor filtry jsou analogii vizualnich receptoru v lidskem oku.

## Detekce hran jako zakladni uloh
Detekce hran je proces hledani prudkych zmen intenzity v obrazu. Hrany casto odpovidaji hranicim objektu, a proto jsou klicove pro segmentaci. Klasicke operatory jsou Sobel, Prewitt a Canny. Sobel vypocita gradient v osach x a y, Canny pridava potlaceni sumu a hystereticke prahovani. Volba algoritmu zavisi na pozadavku na presnost a rychlost. Prakticka poznamka: u zkousky je vhodne zduraznit, ze detekce hran je citliva na sum a vyzaduje predzpracovani.

## Gradient, magnitude a smer
Detekce hran se opira o gradient intenzity, ktery popisuje rychlost zmeny. Gradient ma velikost (magnitude) a smer. Velikost gradientu urcuje silu hrany, smer ukazuje orientaci hrany. V praxi se gradient pouziva i pro extrakci rysu, napriklad v HOG descriptoru. Porozumeni gradientu je dulezite pro pochopeni, proc jsou hrany detekovany tam, kde dochazi ke zmenam jasu. Prakticka poznamka: u zkousky je dobre vysvetlit, ze prahovani gradientu urcuje, ktere hrany jsou zachyceny.

## Matematicka morfologie: zakladni operace
Matematicka morfologie pracuje s tvarem objektu v obrazu. Zakladni operace jsou eroze a dilatace, ktere pouzivaji strukturni prvek. Eroze zmensuje objekty, dilatace je zvetsuje. Kombinace eroze a dilatace vytvari otevirani a zavirani, ktere odstranuji sum a zaplnuji mezery. Morfologie je uzitecna pri praci s binarnimi obrazy a segmentaci. Prakticka poznamka: u zkousky je vhodne ukazat, jak eroze odstrani male body sumu.

## Otevirani a zavirani v praxi
Otevirani (eroze + dilatace) odstranuje male objekty a vyhlazuje hranice. Zavirani (dilatace + eroze) naopak zaplnuje male diry a spojuje blizke objekty. Tyto operace jsou dulezite pro pripravu obrazku pred detekci objektu. V praxi se pouzivaji napriklad pri analyzach bunek, kde je nutne odstranit artefakty. Spravne zvoleny strukturni prvek urcuje, jaky tvar bude zachovan. Prakticka poznamka: u zkousky zminte, ze otevirani a zavirani jsou kombinace eroze a dilatace s jasnym praktickym efektem.

## Segmentace obrazu
Segmentace rozdeluje obraz na regiony, ktere odpovidaji objektum nebo jejich castem. Zakladni metody jsou prahovani, region growing a clustering. Prahovani je jednoduche, ale funguje jen pri dobre kontrastu. Region growing zacina z bodu a roste podle podobnosti. Clustering, jako k-means, prirazujeme pixely do shluku podle barvy nebo textury. Segmentace je klíčova pro dalsi kroky, jako je rozpoznani objektu. Prakticka poznamka: u zkousky je vhodne zminit, ze segmentace je casto nejtěžsi krok v pipeline.

## Feature extraction a popis rysu
Feature extraction prevadi obraz na sadu rysu, ktere lze pouzit v klasifikaci. Klasicke rysy jsou hrany, rohy (Harris), SIFT, SURF a HOG. Tyto rysy popisuji lokalni strukturu obrazu a jsou robustni vuci zmene meritka nebo osvetleni. V praxi se rysy pouzivaji pro rozpoznavani objektu nebo sledovani. Moderni strojove uceni casto nahradilo rucni rysy automaticky ucenymi reprezentacemi, ale klasicke rysy jsou stale dulezite pro pochopeni historie oboru. Prakticka poznamka: u zkousky je dobre uvest, ze rysy jsou most mezi zpracovanim obrazu a strojovym ucenim.

## Detekce rohu a lokalni keypointy
Rohy jsou body, kde se meni smer hrany, a proto jsou stabilni pro shodu mezi obrazky. Harrisuv detektor je klasicka metoda, ktera meri zmenu intenzity ve dvou smerech. Keypointy slouzi k registraci obrazku, sledovani a rozpoznavani objektu. V praxi se keypointy kombinuji s deskriptory, jako je SIFT, ktery vytvari vektor popisujici lokalni okoli. Tato kombinace umoznuje porovnavat obrazky i pri zmene meritka a rotace. Prakticka poznamka: u zkousky zminte, ze detekce rohu je zakladni krok pro spojovani obrazku do panoramat.

## Geometricke transformace a registrace
Obraz lze transformovat pomoci rotace, translace, skaly nebo perspektivy. Tyto transformace jsou dulezite pri zarovnani obrazku (registraci) nebo pri korekci deformaci. V praxi se pouziva homografie pro prevod mezi rovinami. Geometricke transformace se casto kombinuji s detekci hran a rysu. Spravna registrace je zakladni v medicinskem zobrazovani nebo pri skladani panoramat. Prakticka poznamka: u zkousky zminte, ze registrace obrazu vyzaduje nalezeni odpovidajicich bodu.

## Kalibrace kamery a 3D videni
Kalibrace kamery urcuje vztah mezi 3D prostorem a 2D obrazem. Pomoci kalibrace zjistime vnitrni parametry, jako je ohniskova vzdalenost, a vnejsi parametry, ktere popisuji pozici kamery. To je dulezite pro rekonstruovani 3D sceny nebo pro mereni vzdalenosti. Stereo videni pouziva dve kamery a triangulaci, aby odhadlo hloubku. V praxi se kalibrace pouziva v robotice a autonomnim rizeni. Prakticka poznamka: u zkousky je dobre zminit, ze bez kalibrace nelze spravne odhadnout hloubku.

## Korekce distorze a opticke vady
Realne kamery produkuji zkresleni, jako je soudkova nebo poduskovita distorze. Tyto vady ovlivnuji detekci hran a presnost mereni. Pomoci kalibracnich vzoru, napr. sachovnice, lze odhadnout koeficienty distorze a obraz opravit. Korekce je dulezita pro 3D rekonstrukci i pro presne mereni. V praxi se korekce provadi jako predzpracovani, aby dalsi algoritmy pracovaly s idealizovanym obrazem. Prakticka poznamka: u zkousky zminte, ze korekce distorze je nutna pro presne geometricke ulohy.

## Optical flow a analyza pohybu
Optical flow popisuje pohyb pixelu mezi snimky. Pouziva se pro sledovani objektu, detekci pohybu nebo stabilizaci videa. Klasicke metody, jako Lucas-Kanade nebo Horn-Schunck, predpokladaji hladky pohyb a konzistenci jasu. V praxi je optical flow narocny, protoze sum a okluze mohou ztizit odhad. Přesto je to zakladni koncept pro video analyzu. Prakticka poznamka: u zkousky zminte, ze optical flow je klicovy pro pochopeni pohybu v obraze.

## Sledovani objektu a video analyza
Sledovani objektu navazuje na detekci a optical flow. Cilem je sledovat polohu objektu v case, napriklad pri monitoringu nebo sportovni analyze. Klasicke metody pouzivaji Kalmanuv filtr nebo particle filter, moderni metody pouzivaji deep learning. Video analyza zahrnuje i detekci udalosti, jako je vstup osoby do zony. Prakticka poznamka: u zkousky je vhodne uvest, ze sledovani objektu vyzaduje kombinaci detekce, optickeho toku a filtrovani.

## Prace s videem a casova kontinuita
Video analyza pracuje s posloupnosti snimku, kde se uplatnuje casova kontinuita. To umoznuje vyhlazeni detekci v case a snizeni falosnych poplachu. Casova kontinuita je zaklad pro metody, jako je background subtraction, ktere oddeluji pohybujici se objekty od statickeho pozadi. V praxi je nutne resit kompromis mezi rychlosti zpracovani a presnosti, zejmena pri real-time aplikacich. Prakticka poznamka: u zkousky je vhodne zminit, ze video analyza pridava casovy rozmer, ktery lze vyuzit pro stabilnejsi detekci.

## Strojove uceni v pocitacovem videni
Strojove uceni prineslo do videni schopnost rozpoznavat komplexni objekty. Klasicke pristupy pouzivaji rysy a klasifikatory jako SVM nebo random forest. Moderni pristupy pouzivaji hluboke neuronove site, ktere se uci reprezentace automaticky. Strojove uceni je dnes jadrem modernich aplikaci, od rozpoznavani obliceju po autonomni rizeni. Bez spravneho predzpracovani obrazu ale i hluboke modely mohou selhat. Prakticka poznamka: u zkousky je dobre zminit, ze strojove uceni navazuje na klasicke metody a potrebuje kvalitni data.

## Klasicke versus hluboke pristupy
Klasicke metody pocitacoveho videni pouzivaji rucne navrzene rysy a jednoduche klasifikatory. Hluboke site naopak uci rysy automaticky, ale vyzaduji velke mnozstvi dat. Klasicke metody jsou casto lepe interpretovatelne a rychlejsi, ale mohou selhat u slozitych uloh. Hluboke metody dosahuji state-of-the-art vysledku, ale jejich trenovani je narocne. V praxi se casto kombinuji, napr. klasicka detekce hran pred deep learningem. Prakticka poznamka: u zkousky zminte, ze volba mezi klasickym a hlubokym pristupem zalezi na datove a vypocetni dostupnosti.

## Real-time zpracovani a hardware
Mnoho aplikaci pocitacoveho videni musi bezet v realnem case, napriklad autonomni vozidla nebo prumyslove linky. To klade naroky na optimalizaci algoritmu a na hardware. GPU a specializovane akceleratory zrychluji konvolucni operace, ale i klasicke filtry mohou byt optimalizovany. V praxi se casto pouzivaji zjednodusene modely nebo priblizne vypocty, aby se dosahlo pozadovane rychlosti. Real-time zpracovani je kompromis mezi presnosti a rychlosti, ktery musi byt explicitne definovan. Prakticka poznamka: u zkousky je vhodne zmínit, ze real-time aplikace vyzaduji optimalizaci a kompromisy.

## Invariance a robustnost
Systemy pocitacoveho videni musi byt robustni vuci zmene meritka, rotace a osvetleni. Klasicke rysy jako SIFT byly navrzene tak, aby byly invariantni vuci meritku a rotaci. U hlubokych siti se invariance casto dosahuje augmentaci dat a poolingem. Robustnost je dulezita i v praxi, kde se objekty objevují v ruznych podminkach. Pokud model neni robustni, muze detekce selhat pri male zmene perspektivy. Prakticka poznamka: u zkousky je dobre zminit, ze robustnost je klicova pro realne nasazeni, a ze se dosahuje kombinaci rysu, augmentace a architektury modelu.

## Bezpecnost, soukromi a etika
Moderni aplikace pocitacoveho videni pracuji s citlivymi daty, napr. obliceji nebo zdravotnickymi snimky. To prinasi otazky soukromi a etiky. Je nutne zajistit, aby data byla spravne anonymizovana a aby modely nebyly zneuzitelne. V bezpecnostnich systemech muze spatna detekce znamenat velke nasledky. Proto se ve videni casto pouzivaji kontrolni mechanismy a vysvetlitelnost. Prakticka poznamka: u zkousky je dobre zminit, ze etika je soucasti moderni praxe pocitacoveho videni.

## Konvolucni neuronove site (CNN)
CNN jsou specializovane site pro obrazova data. Pouzivaji konvolucni vrstvy, pooling a plne propojene vrstvy. Konvolucni vrstvy se uci filtry podobne klasickym filtrum, ale optimalne pro danou ulohu. Pooling zmensuje rozmer a zvysuje invarianci. CNN jsou dnes standardem pro klasifikaci, detekci i segmentaci. Prakticka poznamka: u zkousky je vhodne rict, ze CNN jsou inspiraci klasickymi filtry, ale uci se je automaticky.

## Trening, data a augmentace
Strojove uceni v pocitacovem videni potrebuje velke mnozstvi dat. Pokud data chybi, pouziva se data augmentation, tedy umele zvetseni trenovaci mnoziny pomoci rotace, ořezu nebo zmeny jasu. Dulezite je take rozdeleni dat na trenovaci, validacni a testovaci sadu. Bez toho nelze vyhodnotit generalizaci. Prakticka poznamka: u zkousky je dobre zminit, ze augmentace je prakticky nastroj pro zlepseni vykonu pri malem datasetu.

## Datove sady, anotace a kvalita
Kvalita modelu v pocitacovem videni zavisi na kvalite anotaci. U klasifikace potrebujeme spravne labely, u detekce objektu presne bounding boxy, u segmentace pixelove masky. Chybne anotace vedou k modelum, ktere se uci nespravne vzory. V praxi je nutne zavest kontrolu kvality a konzistenci anotaci. Pokud je dataset maly, casto se pouziva transfer learning z velkych datasetu jako ImageNet. Prakticka poznamka: u zkousky zduraznete, ze bez kvalitnich anotaci ani nejlepsi model nefunguje.

## Osvetleni, stiny a fotometricka invariance
Osvetleni ovlivnuje detekci hran, segmentaci i klasifikaci. Stiny mohou vytvaret falešne hrany a zmenit barvu objektu. Proto se pouzivaji metody fotometricke invariance, napriklad normalizace jasu nebo pracovani v barevnych prostorech, kde je jas oddelen. V praxi se pouzivaji i algoritmy pro odhad osvetleni a korekci. U robustnich modelu se tento problem resi datovou augmentaci, aby model videl ruzne podminky. Prakticka poznamka: u zkousky zminte, ze zmeny osvetleni jsou jednim z hlavních problemu realneho videni.

## Format obrazku a komprese
Obrazove formaty jako JPEG, PNG nebo TIFF ovlivnuji kvalitu a velikost dat. JPEG pouziva ztratovou kompresi a muze zavest artefakty, ktere ovlivni detekci hran. PNG je bezztratovy, ale vetsi. V praxi je dulezite vedet, ze komprese ovlivnuje kvalitu dat a tedy i uceni. Pro medicinske snimky se casto pouzivaji bezztratove formaty, aby se zachovala presnost. Prakticka poznamka: u zkousky je vhodne zminit, ze komprese muze zhorsit presnost detekce hran.

## Generalizace a domain shift
Modely ucene na jednom datasetu casto selhavaji na novych datech, pokud se lisi distribuce, osvetleni nebo styl. Tento problem se nazyva domain shift. V praxi se resi adaptaci domeny, fine-tuningem nebo robustni augmentaci. U klasickych metod se domain shift projevi mene, ale u deep learningu je to casty problem. Dulezite je testovat model na datech, ktera odpovidaji realnemu nasazeni. Prakticka poznamka: u zkousky zduraznete, ze generalizace je nejvetsi vyzva u modelu pocitacoveho videni.

## Interpretace a vysvetlitelnost modelu
V modernich aplikacich se casto vyzaduje vysvetlitelnost, zejmena v medicinskem nebo bezpecnostnim kontextu. Metody jako saliency mapy nebo Grad-CAM ukazuji, ktere casti obrazu ovlivnily rozhodnuti modelu. To pomaha odhalit, zda model reaguje na relevantni rysy nebo na sum. V praxi je vysvetlitelnost dulezita pro duveru uzivatelu a pro splneni regulaci. Prakticka poznamka: u zkousky je dobre zminit, ze vysvetlitelnost je spojena s realnym nasazenim modelu.

## Vyhodnoceni a metriky
V pocitacovem videni se pouzivaji ruzne metriky podle ulohy. Pro klasifikaci je to presnost, pro detekci objektu mAP, pro segmentaci IoU. Spravne metriky jsou dulezite pro porovnani modelu a pro vyhodnoceni praktickeho prinosu. V praxi se metriky kombinuji s vizualni kontrolou. Prakticka poznamka: u zkousky je vhodne uvest, ze metriky se lisi podle ulohy a nelze pouzit jednu univerzalni.

## Moderni aplikace pocitacoveho videni
Moderni aplikace zahrnuji autonomni vozidla, rozpoznavani obliceju, kontrolu kvality ve vyrobe a medicinskou diagnostiku. V autonomnim rizeni je dulezite detekovat objekty a pruhy, v medicíne identifikovat abnormality na snimcich. Bezpecnostni systemy pouzivaji detekci osob a sledovani. Tyto aplikace spojuji klasicke zpracovani obrazu s pokrocilym strojovym ucenim. Prakticka poznamka: u zkousky uveďte aspon jednu moderni aplikaci, aby bylo jasne, proc je obor relevantni.

V prumyslu se pocitacove videni pouziva i pro kontrolu povrchovych vad, kde se kombinuje detekce hran a segmentace. V logistice pomaha pri automatizovanem trideni zasilek a cteni kodu. Tyto priklady ukazuji, ze obor je prakticky a ma prímý dopad na efektivitu. Prakticka poznamka: u zkousky lze dodat, ze aplikace sahaji od spotrebitelskych produktu po kritickou infrastrukturu.

## Prakticky pipeline a shrnuti
Typicka pipeline zahrnuje predzpracovani, filtrovani obrazu, detekci hran, segmentaci, extrakci rysu a nasledne klasifikaci. Matematicka morfologie pomaha zlepsit segmentaci, detekce hran vymezuje objekty a strojove uceni poskytuje inteligentni interpretaci. Pocitacove videni je tedy souhrn metod, ktere navazuji na sebe. Prakticka poznamka: v zaveru je vhodne zduraznit, ze uspesne reseni zalezi na kombinaci klasickych i modernich metod.
V praxi se pipeline upravuje podle dat a pozadovane presnosti, casto formou iteraci. Spravne zvolene kroky mohou vyrazne snizit naroky na strojove uceni. Prakticka poznamka: u zkousky je dobre rict, ze pipeline neni pevna, ale prizpusobuje se uloze.

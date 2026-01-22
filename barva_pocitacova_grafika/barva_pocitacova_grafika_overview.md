# Barva v pocitacove grafice

## Uvod a motivace
Barva je jeden z nejdulezitejsich prvku pocitacove grafiky, protoze primo ovlivnuje vnimani sceny, citelnost informaci i estetiku. V grafice nejde jen o fyziku svetla, ale i o to, jak barvy vnima lidske oko a mozek. Formalizace vnimani barev propojuje fyziku svetla s perceptualnimi modely a metrikami. Proto musime spojit fyzikalni a perceptualni pohled. Spravne zachazeni s barvou je klicove pro verne zobrazeni, konzistentni tisk i dobre uzivatelske rozhrani. Prakticka poznamka: U zkouzky udelej rozdil mezi fyzikalnim svetlem a vjemem barvy.

## Svetlo a spektrum
Fyzikalne je barva dana spektralnim rozlozenim elektromagnetickeho zareni ve viditelnem pasmu. Ruzne vlnove delky odpovidaji ruznym barevnym vjemum. Bile svetlo je smes mnoha vlnovych delek, zatimco monochromaticke svetlo je uzke spektrum. V grafice obvykle nepocitame cele spektrum, ale pouzivame zjednoduseny tristimulus model, ktery popisuje barvu tremi hodnotami. Prakticka poznamka: Uved, ze graficke systemy pracuji s tristimulus popisem, ne s kompletnim spektrem.

## Achromaticke svetlo a sedy rozsah
Achromaticke svetlo nema dominantni vlnovou delku a vnimame ho jako sedou skalu od cerne po bilou. V praxi se achromaticke barvy popisuji jasem nebo luminanci. Tyto barvy nejsou "bez barvy", ale bez barevneho tonu. V grafice hraje sedy rozsah dulezitou roli pro kontrast a kompozici. Prakticka poznamka: Uved, ze achromaticke barvy se popisuji jednou slozkou, napriklad jasem.

## Barevne vjemy a lidske oko
Lidske oko obsahuje tri typy cipku citlivych na ruzne oblasti spektra. Tyto cipky vytvari tristimulus vnimani, na kterem stoji RGB model. Vedle toho existuji tycinky, ktere jsou citlive na intenzitu svetla a ovlivnuji vnimani ve tme. Barevne vjemy jsou vysledek zpracovani v mozku, ne primy zaznam svetla. Prakticka poznamka: Zmin, ze vnimani barvy zavisi na pozorovateli, ne jen na fyzice.

## Ton, sytost a jas
Perceptualni popis barvy casto pouziva tri slozky: ton (hue), sytost (saturation) a jas (value/lightness). Ton urcuje, zda barvu vnimame jako cervenou nebo modrou. Sytost rika, jak silna je barva v porovnani se sedou. Jas popisuje svetlost. Tento popis je blizky lidske intuici a pouziva se v editorech. Prakticka poznamka: Uved, ze HSL/HSV jsou perceptualnejsi nez RGB, ale nejsou fyzikalne linearni.

## Additivni michani
Additivni michani barvy pracuje se svetlem. Kdyz se scitaji svetelne zdroje, intenzity se pridavaji. Primarni additivni barvy jsou cervena, zelena a modra (RGB). Jejich kombinaci dostaneme bilou. Displeje a projektory pouzivaji additivni michani. Prakticka poznamka: Uved, ze RGB je vhodne pro obrazovky, protoze pracuje se svetlem.

## Subtraktivni michani
Subtraktivni michani pracuje s barvivy, ktera pohlcuji cast spektra. Primarni subtraktivni barvy jsou cyan, magenta a yellow, v praxi doplnene o cernou (CMYK). Kdyz se barviva michaji, absorbuji vice svetla a vysledek tmavne. Tiskove procesy jsou subtraktivni. Prakticka poznamka: Uved, ze CMYK je model tisku, ne zobrazeni na monitoru.

## RGB model
RGB model popisuje barvu tremi slozkami odpovidajicimi citlivosti cipku. Hodnoty RGB jsou obvykle v rozsahu 0-1 nebo 0-255. RGB je jednoduchy a efektivni pro vykreslovani, ale neni perceptualne rovnomerny. Dve barvy se stejnym rozdilem v RGB nemusi vypadat stejne odlisne. Prakticka poznamka: Zmin, ze RGB je technicky model pro zobrazovani, ne pro presne porovnani vjemu.

## HSV a HSL modely
HSV a HSL transformuji RGB do slozek ton, sytost a jas nebo svetlost. Tyto modely se pouzivaji pri editaci, protoze umoznuji menit barvu bez vlivu na jas. Nejsou vsak linearni a neni v nich snadne pocitat prumer barvy. Prakticka poznamka: Uved, ze HSV/HSL jsou uzitecne pro uzivatelske rozhrani a umelecke nastaveni.

## CMYK model
CMYK je tiskovy model zalozeny na subtraktivnim michani. Hodnoty vyjadruji mnozstvi barviva. Pouziva se tam, kde se barva vytvari absorpci svetla. Prevod z RGB do CMYK je nelinearni a zavisi na tiskovem profilu. Prakticka poznamka: Zmin, ze prevod RGB -> CMYK vyzaduje profil a nelze ho delat bez kontextu.

## CIE XYZ a CIE Lab
CIE XYZ je standardni model zalozeny na lidskem vnimani, definovany CIE. Jeho slozky nejsou primarni barvy, ale matematicky zaklad pro prevody. CIE Lab je perceptualne rovnomernejsi, takze rozdil v hodnotach odpovida lepe rozdilu vjemu. Tyto modely se pouzivaji v color managementu. Prakticka poznamka: Uved, ze CIE Lab se hodi pro porovnavani barev, protoze je blizky vjemu.

## Luminance a jas
Luminance je fyzikalni velicina popisujici intenzitu svetla vnimanou okem. V grafice se casto pocita jako vazeny soucet RGB slozek. Jas v modelu HSL/HSV je perceptualni slozka. Spravne zachazeni s luminanci je dulezite pro kontrast a citenost. Prakticka poznamka: Zmin, ze luminance neni totez co jednoduchy prumer RGB.

## Gamma korekce
Displeje nemaji linearni odezvu na vstupni hodnoty. Gamma korekce upravuje data tak, aby odpovidala vnimani. Bez gamma korekce by byly tmave oblasti prilis tmave a barvy by se nechovaly realisticky. Graficke pipeline obvykle pracuje s linearni barvou, ale zobrazeni vyzaduje gamma korekci. Prakticka poznamka: Uved, ze gamma je dulezita pro spravne mixovani svetla.

## White point a adaptace
White point urcuje, jaky odstin je povazovan za bily. Lidske oko se adaptuje na osvetleni a "posouva" bily bod. V grafice je dulezite definovat white point pro konzistentni zobrazeni a prevody mezi zarizenimi. Prakticka poznamka: Zmin, ze bez definice white point nemuzeme korektne porovnat barvy z ruznych zarizeni.

## Metamerismus
Metamerismus je jev, kdy ruzne spektralni rozlozeni vytvori stejny barevny vjem. To znamena, ze dve barvy mohou vypadat stejne pod jednim osvetlenim, ale jinak pod jinym. V praxi to komplikuje prevody mezi displejem a tiskem. Prakticka poznamka: Uved, ze metamerismus vysvetluje, proc barva vypada jinak pod ruznym svetlem.

## Barevne rozdily a Delta E
Pro presne porovnani barev se pouziva metrika Delta E v CIE Lab prostoru. Delta E udava, jak velky je vnimany rozdil. To je uzitecne v tisku a kontrole kvality. RGB rozdil tento vnimany rozdil neodrazi. Prakticka poznamka: Zmin, ze pro presne porovnani barvy je lepsi CIE Lab nez RGB.

## Color management
Color management zajistuje konzistentni barvy mezi zarizenimi. Pouziva profily (ICC), ktere popisuji chovani displeje nebo tiskarny. Prevody mezi prostory se delaji pres CIE XYZ. Bez color managementu jsou barvy nepredvidatelne. Prakticka poznamka: Uved, ze color management je nezbytny pro profesni grafiku a tisk.

## Linearni a nelinearni barevne prostory
Mnoho barevnych prostoru je nelinearnich, napr. sRGB pouziva gamma krivku. To je vyhodne pro ukladani obrazu, ale nevhodne pro fyzikalni vypocty. Pri spravnem michani svetla je potreba pracovat v linearni barve. Pokud michame barvy v nelinearnim prostoru, vysledek bude prilis tmavy nebo svetly. V praxi se proto obraz nejdrive prevede do linearniho prostoru, provede se michani a potom se znovu zakoduje do sRGB. Prakticka poznamka: Zmin, ze spravne fyzikalni michani vyzaduje linearni barvy.

## Spektralni rendering vs RGB
RGB je zjednoduseni, ktere nepopisuje cele spektrum. Spektralni rendering pracuje s celou spektralni krivkou a umoznuje realisticke efekty, jako je dispersion nebo spravne podani metamerismu. Na druhou stranu je vypocetne narocny. V realnem casu se proto nejcasteji pouziva RGB, ale pro offline rendering a presny tisk se nekdy pouziva spektralni pristup. Prakticka poznamka: Uved, ze spektralni rendering je presnejsi, ale drahy.

## Osvetleni a materialy
V grafice barva zavisi nejen na materialu, ale i na osvetleni. Difuzni a spekularni slozka svetla meni vnem barvy. Material s vysokym leskem muze vypadat svetlejsi, protoze odrazi vice svetla. Barevne zdroje osvetleni mohou posunout celkovy vjem sceny. To vysvetluje, proc se barva objektu meni pri ruznych svetelnych podminkach. Prakticka poznamka: Zmin, ze barva objektu v renderu je kombinace materialu a svetla.

## White balance a adaptace kamery
Fotoaparaty a virtualni kamery pouzivaji white balance pro vyrovnani barevne teploty svetla. Pokud je osvetleni teple nebo studene, kamera se snazi posunout bily bod tak, aby bila vypadala neutralne. V grafice se podobny efekt pouziva pri color gradingu. Spravne nastaveni white balance je nutne pro konzistenci barev. Prakticka poznamka: Uved, ze white balance je technicka analogie adaptace lidskeho oka.

## Barevna slepota a pristupnost
Caste poruchy barvocitu, jako je deuteranopie, meni vnimani cervene a zelene. V UI a grafice je proto nutne nepouzivat barvu jako jediny nosic informace. Dulezity je kontrast, tvar a text. Existuji simulatory barvocitu, ktere pomahaji overit, zda je design citelny pro vsechny. Prakticka poznamka: Zmin, ze pristupnost vyzaduje kombinaci barvy a tvaru, ne jen barvu.

## Perceptualni uniformita a CIE Luv
Perceptualni uniformita znamena, ze stejny rozdil v hodnotach odpovida stejnemu vnemovemu rozdilu. CIE Lab a CIE Luv byly navrzeny prave s timto cilem. V praxi se tyto prostory pouzivaji pro mereni rozdilu barev a pro optimalizaci gradientu. RGB ani HSV nejsou uniformni, proto v nich mohou vznikat necekane skoky v jasu nebo sytosti. Prakticka poznamka: Uved, ze CIE Lab je vhodnejsi pro merene rozdily nez RGB.

## Prevody mezi barevnymi prostory
Prevody mezi RGB, HSV a CIE prostory nejsou jen algebraicke, ale zavisi na white pointu a profilu zarizeni. Pri prevodu do CMYK se navic zohlednuje tiskovy proces. Proto se v praxi pouzivaji ICC profily a standardni prevodni funkce. Spatny prevod muze zmenit ton nebo saturaci. Prakticka poznamka: Uved, ze prevody nejsou univerzalni a musi respektovat profil zarizeni.

## Dithering a banding
Pri omezenem poctu odstinu mohou vznikat viditelne prechody (banding). Dithering pridava jemny sum, aby tyto prechody zakryl. Pouziva se v obrazovkach s nizkou bitovou hloubkou a v kompresi. V grafice je to prakticky problem, protoze lidske oko je citlive na neprirozene prechody. Prakticka poznamka: Zmin, ze dithering je trik, jak maskovat omezenou bitovou hloubku.

## Historie a standardy
Standardy jako sRGB, Adobe RGB a DCI-P3 vznikly kvuli konzistenci barev napric zarizenimi. sRGB je nejpouzivanejsi webovy standard, Adobe RGB ma sirsi gamut pro tisk a DCI-P3 se pouziva v kinematografii. Znalost standardu je dulezita pro spravne nastaveni workflow. Prakticka poznamka: Uved, ze sRGB je default pro web, ale pro tisk se casto pouziva Adobe RGB.

## Gamut a gamut mapping
Gamut je rozsah barev, ktere dokaze zarizeni zobrazit nebo vytisknout. Displeje maji jiny gamut nez tisk, a proto se pri prevodu musi resit gamut mapping. To znamena, ze barvy mimo gamut se komprimuji nebo posunou tak, aby byly v zobrazitelnem rozsahu. Gamut mapping je kompromis mezi vernosti a zachovanim kontrastu. V praxi se pouzivaji ruzne strategie, napriklad zachovani relativniho kontrastu nebo zachovani saturace. Prakticka poznamka: Zmin, ze barvy mimo gamut nelze zobrazit a musi se mapovat.

## Svetelna teplota a vnimani
Svetelna teplota popisuje barvu svetelneho zdroje a meri se v kelvinech. Teple svetlo ma nizsi teplotu a posun do cervene, studene svetlo ma vyssi teplotu a posun do modre. Lidske oko se na osvetleni adaptuje, ale v grafice musime tuto adaptaci simulovat. V praxi to ovlivnuje white balance i celkovy ton sceny. Prakticka poznamka: Uved, ze stejna barva objektu vypada jinak pri ruzne teplote svetla.

## Tone mapping a kontrast
V realnem svete je rozsah jasu obrovsky, ale displeje maji omezeny dynamicky rozsah. Tone mapping prevadi vysoky rozsah na nizsi tak, aby obraz zustal citelny. Pouziva se v HDR renderingu a ve fotografii. Zvoleny tone mapping ovlivnuje kontrast i vnimani barev. Prakticka poznamka: Zmin, ze tone mapping je nutny pro realisticke HDR zobrazeni.

## Video a barevne prostory YCbCr
Video systemy casto nepouzivaji RGB, ale YCbCr nebo YUV, kde Y reprezentuje luminanci a Cb/Cr barevne slozky. Tento pristup umoznuje efektivni kompresi, protoze lidske oko je citlivejsi na luminanci nez na chrominanci. Barevne sub-sampling (napr. 4:2:0) je bezny v kompresi videa. Prakticka poznamka: Uved, ze YCbCr oddeluje jas a barvu kvuli kompresi.

## Barevne prostory v kompresi
Kompresni algoritmy (JPEG, video kodeky) pracuji s barevnymi prostory, ktere jsou vhodne pro odstraneni redundantnich informaci. Transformace do YCbCr a potlaceni chrominance minimalizuje vizualni dopad komprese. To ukazuje, jak je barva propojena s percepci a signal processingem. Prakticka poznamka: Zmin, ze komprese vyuziva nizsi citlivost oka na barevne detaily.

## Osvetleni a globalni osvetleni
V renderingu barva objektu zavisi na primem i neprimem osvetleni. Globalni osvetleni zpusobuje barevne odrazy, tzv. color bleeding, kdy se barva jedne plochy odrazi na druhou. Tento efekt je dulezity pro realismus, ale je narocny na vypocet. V realnem case se casto aproximuje. Prakticka poznamka: Uved, ze color bleeding ukazuje, proc je svetlo a barva nelinearne propojene.

## Workflow a color grading
V produkci obrazu se casto pouziva color grading, tedy uprava tonu, sytosti a kontrastu pro dosazeni zadane atmosfery. Workflow obvykle zahrnuje linearni rendering, prevod do display prostoru a finalni grading. Barvy se upravuji s ohledem na gamut a white point. Prakticka poznamka: Zmin, ze color grading je systematicka uprava barvy, ne nahodne posouvani slajdru.

## Kontrast a kontext vnimani
Lidske vnimani barvy zalezi na okoli. Stejna barva muze vypadat jinak na tmavem a na svetlem pozadi. Tento jev se nazyva simultanni kontrast. V grafice to znamena, ze volba pozadi ovlivni vnimani objektu. Proto se barevne palety testuji v kontextu, ne izolovane. Prakticka poznamka: Uved, ze barva se nevnima izolovane, ale vzdy ve vztahu k okoli.

## Barevna konstantnost
Barevna konstantnost je schopnost mozku udrzet vnimani barvy objektu i pri ruznem osvetleni. Bez toho by bile triko vypadalo modre ve stinu a zlute na slunci. V grafice tento efekt simulujeme pomoci adaptace white pointu a korekci. Barevna konstantnost vysvetluje, proc je dulezite definovat osvetleni sceny. Prakticka poznamka: Zmin, ze barevna konstantnost je duvod, proc je white balance klicova.

## Mereni a kalibrace
Pro presne barvy se pouzivaji kolorimetry a spektrometry. Tyto pristroje meri spektralni rozlozeni a pomahaji vytvorit profil zarizeni. Kalibrace monitoru zajistuje, ze barvy odpovidaji standardu, napr. sRGB. Bez kalibrace mohou dva monitory zobrazovat stejnou hodnotu jinak. Prakticka poznamka: Uved, ze kalibrace je nezbytna pro profesni praci s barvou.

## Odrazivost materialu
Barva objektu zavisi na spektralni odrazivosti materialu. Dva objekty mohou mit stejny RGB kod v texture, ale pod jinym osvetlenim se chovaji jinak. V renderingu se proto pouzivaji materialove modely, ktere popisuji odraz a absorpci. Prakticka poznamka: Zmin, ze material a svetlo jsou nerozdelitelne pro vysledny vjem barvy.

## Prakticke chyby a clipping
Pri praci s barvami se casto stava, ze hodnoty presahnou povoleny rozsah a dojde ke clippingu. To se projevi ztratou detailu v jase nebo saturaci. Prehnana saturace muze zhorsit citenost a unavit oko. Spravne workflow zahrnuje kontrolu histogramu a praci v linearni barve. Prakticka poznamka: Uved, ze clipping je technicky problem, ktery ma vizualni dusledky.

## Bitova hloubka a kvantizace
Bitova hloubka urcuje, kolik odstinu muze kanal reprezentovat. 8 bitu na kanal daje 256 urovni, 10 bitu dava 1024 urovni. Nizka bitova hloubka muze vytvaret viditelne pruhy a ztratu jemnych prechodu. Vyssi bitova hloubka je dulezita pro profesionalni grafiku a HDR. Prakticka poznamka: Uved, ze bitova hloubka urcuje, jak jemne muzeme reprezentovat prechody barvy.

## Sum a kvantizacni chyby
Pri prevodu barev do omezeneho poctu hodnot vznika kvantizacni chyba. Ta se muze projevit jako sum nebo banding. Dithering je metoda, jak tuto chybu maskovat pridanim jemneho sumu. V praxi je to vyhodny kompromis, protoze sum je mene rusive nez ostre prechody. Prakticka poznamka: Zmin, ze dither nahrazuje systematickou chybu nahodnym sumem.

## Palety a barevne harmonie
Designeri casto pracuji s barevnymi paletami a harmonii. Analogicke barvy na barevnem kruhu pusobi klidne, komplementarni barvy vytvari kontrast. V UI se pouzivaji primarni a sekundarni barvy pro hierarchii informaci. Barevna harmonie je umeni i technika, protoze musi respektovat vnimani i technicka omezeni. Prakticka poznamka: Uved, ze spravne zvolena paleta zlepsuje citelnost i estetiku.

## Barva v texturach a stinovani
V renderingu se barva objektu sklada z textury, materialu a osvetleni. Textura poskytuje zakladni barvu, ale stinovani ji meni podle svetla a uhlu pohledu. Pokud pracujeme v nelinearnim prostoru, mohou vznikat chyby v intenzite. Proto se textury casto uchovavaji ve sRGB a pro vypocet se linearizuji. Prakticka poznamka: Zmin, ze textury nejsou konecna barva, ale vstup do osvetlovaciho modelu.

## Prakticky workflow v grafice
Typicky workflow pro barvu zahrnuje ziskani dat, linearizaci, rendering v linearni barve a nasledne color grading. Pri tisku se navic pouziva prevod do CMYK s profilem tiskarny. V UI se casto testuje kontrast a pristupnost. Tento proces ukazuje, ze barva je systematicka disciplina, ne nahodne ladeni. Prakticka poznamka: Uved, ze konzistentni workflow je nutny pro reprodukovatelne barvy.

## Barva v tisku a proofing
Tisk ma mensi gamut nez monitor, proto se barvy pri prevodu meni. Proofing je proces, kdy se na monitoru simuluje tiskovy vystup, aby bylo jasne, jak budou barvy vypadat. Dulezite je mit spravne profily papir a tiskarny. Bez toho muze byt tisk prilis tmavy nebo mit posunute tony. Prakticka poznamka: Zmin, ze proofing je klicovy pro kontrolu barev pred tiskem.

## Barva v UI a komunikaci
V uzivatelskych rozhranim barva signalizuje stav, prioritu a akci. Dulezity je kontrast a citenost, zvlaste pro uzivatele s poruchou barvocitu. Spravne barvy pomahaji orientaci, spatne barvy vytvari chaos. V praxi se kombinuje barva s ikonou nebo textem, aby informace nebyla jen barevna. Prakticka poznamka: Zmin, ze kontrast a citenost jsou dulezitejsi nez estetika.

## Shrnuti
Barva v pocitacove grafice je spojeni fyziky, matematiky a lidskeho vnimani. Achromaticke svetlo a barevne vjemy ukazuji rozdil mezi objektivnim svetlem a subjektivnim vjemem. Additivni a subtraktivni michani vysvetluje rozdil mezi displejem a tiskem. Barevne modely RGB, HSV a CIE Lab slouzi ruznym ucelum a nelze je zamenovat. V praxi se vyplati pamatovat na linearni praci, gamma korekci a volbu white pointu, protoze tyto volby ovlivni vsechny dalsi operace. Spravny model barev urcuje, zda budou prechody plynule, zda bude kontrast citelny a zda barvy odpovidaji tisku. Color management, profily a gamut mapping tvori most mezi tvorbou a vystupem. Pokud je ignorujeme, muzem dostat systematicke chyby, ktere nejdou vyresit jen ladenim. Proto se barva musi resit jako proces, ne jako jednorazove nastaveni. V aplikacich s uzivatelskym rozhranim je dulezita i pristupnost a konzistence, aby barvy neklamaly. Celkove je barva interdisciplinarni tema mezi fyzikou, psychologii a softwarem. Achromaticke svetlo a barevne vjemy pripominaji, ze barva je subjektivni. Perceptualni prostory jako CIE Lab nam pomahaji merit rozdily, ale stale je potreba myslet na kontext a adaptaci oka. V grafice se vyplati testovat barvy v realnych podminkach: na ruznych zarizenich, pri ruznem osvetleni a s ohledem na barvocit. Tento pristup minimalizuje prekvapeni pri tisku nebo projekci. Pokud k tomu pridame znalost additivniho a subtraktivniho michani, mame kompletni obraz toho, proc se stejne RGB hodnoty mohou v ruznych prostredich chovat odlisne. To je duvod, proc se pri profesionalni grafice pouziva systematicky postup a kontrola barev. Bez toho je vystup nekonzistentni a casto vyzaduje opakovane opravy, coz zatezuje workflow a snizuje kvalitu vysledku. Prakticka poznamka: Pokud umis vysvetlit rozdil mezi RGB a CMYK a vysvetlit, proc je CIE Lab perceptualne rovnomerny, mas zaklad tematu.

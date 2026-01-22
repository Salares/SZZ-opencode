# Zpracovani rastroveho obrazu

## Uvod a motivace
Rastrovy obraz je zakladni forma digitalni grafiky. Je tvoreny matici pixelu, kde kazdy pixel nese informaci o barve nebo jasu. Zpracovani rastroveho obrazu se tyka uprav, analyzy a generovani takovych matic. V praxi se s tim setkame ve fotografii, zdravotnictvi, vizualizaci i v realnem case grafice. Pro pochopeni algoritmu rasterizace a vyplnovani je nutne rozumet tomu, jak je obraz reprezentovan. Prakticka poznamka: U zkouzky uved, ze raster je diskretni reprezentace spojiteho obrazu.

## Raster versus vektor
Raster popisuje obraz pixely, zatimco vektor popisuje objekty matematicky. Raster je vhodny pro fotografie, vektor pro ostrou grafiku a logo. Rasterizace je proces, kdy se vektorova krivka prevedne na pixely. To je dulezite u usecek, elips a polygonu. Prakticka poznamka: Zmin, ze rasterizace je prevod spojiteho tvaru na diskretni matici.

## Pixel a rozliseni
Pixel je nejmensi prvek obrazu. Rozliseni udava pocet pixelu v sirce a vysce. Vyssi rozliseni znamena vice detailu, ale vyssi naroky na pamet a vypocet. Pri zpracovani obrazu je dulezite pracovat s vhodnym rozlisenim pro danou ulohu. Prakticka poznamka: Uved, ze kvalita detailu roste s rozlisenim, ale roste i vypocetni cena.

## Vzorkovani a kvantizace
Vzorkovani prevadi spojity signal na diskretni, kvantizace pak prevadi spojite hodnoty na konecny pocet urovni. To vede k omezeni, jako je banding nebo aliasing. Spravne nastaveni vzorkovani a bitove hloubky ovlivnuje kvalitu obrazu. Prakticka poznamka: Zmin, ze aliasing je dusledek nedostatecneho vzorkovani.

## Zakladni ulohy zpracovani obrazu
Mezi zakladni ulohy patri filtracni operace, odstraneni sumu, zvyrazneni hran, prahovani a segmentace. Tyto ulohy se resi pomoci konvoluce, morfologickych operaci nebo jednoduchych bodovych transformaci. V praxi slouzi jako predzpracovani pro dalsi analyzu. Prakticka poznamka: Uved, ze filtracni operace jsou nejcastejsi krok pri zpracovani obrazu.

## Konvoluce a filtry
Konvoluce je zakladni nastroj pro lokalni filtry. Pouziva se maska (kernel), ktera se posouva po obraze a vypocita novou hodnotu pixelu jako vazeny soucet. Filtry mohou byt vyhlazovaci (napr. prumerovani) nebo ostre (napr. Laplace). Konvoluce je vypocetne narocna, ale velmi univerzalni. Prakticka poznamka: Zmin, ze jadro filtru urcuje charakter upravy.

## Detekce hran
Hranove filtry (Sobel, Prewitt) zvyraznuji oblasti s velkou zmenou jasu. Detekce hran je dulezita pro segmentaci a rozpoznavani objektu. V praxi se pouziva jako krok pred vyplnovanim nebo analyzou tvaru. Prakticka poznamka: Uved, ze hranove filtry pracuji s gradientem obrazu.

## Rasterizace obecne
Rasterizace prevadi geometricky objekt na sadu pixelu. U usecek a elips je cil vybrat pixely, ktere nejlepe aproximuji idealni krivku. Efektivni rasterizace minimalizuje vypocetni naklady a zaroven zachovava vizualni kvalitu. Prakticka poznamka: Zmin, ze rasterizace je klicova v realnem case grafice.

## DDA algoritmus pro usecku
DDA (digital differential analyzer) vypocita postupne body usecky pomoci realnych inkrementu. Vychozi bod se inkrementuje o delta x a delta y v kazdem kroku a vysledek se zaokrouhli na pixel. Je jednoduchy, ale pouziva realna cisla, proto je pomalejsi. Prakticka poznamka: Uved, ze DDA je konceptualne jednoduchy, ale ne tak rychly jako Bresenham.

## Bresenhamuv algoritmus usecky
Bresenhamuv algoritmus je efektivni rasterizace usecky zalozena na celociselne aritmetice. Misto realnych inkrementu pouziva rozhodovaci promenou, ktera urcuje, zda se ma pixel posunout i ve vertikalnim smeru. Tento algoritmus je rychly a stabilni, proto se pouziva v knihovnach. Prakticka poznamka: Zmin, ze Bresenham minimalizuje vypocty a vyuziva jen celociselne operace.

## Anti-aliasing usecky
Pri rasterizaci vznikaji zubate hrany (aliasing). Anti-aliasing je technika, jak tyto hrany zjemnit, napr. rozostrenim nebo vahovanim okolnich pixelu. V praxi se pouziva Wuuv algoritmus nebo supersampling. Prakticka poznamka: Uved, ze anti-aliasing zlepsuje vizualni kvalitu za cenu vyssiho vypoctu.

## Rasterizace elipsy
Elipsa ma symetrii ve ctyrech kvadrantech, coz se vyuziva pro rychlou rasterizaci. Algoritmus midpoint pouziva rozhodovaci funkci, ktera urci, zda dalsi pixel lezi vpravo nebo diagonalne. Postup se deli na dve oblasti podle sklonu krivky. Prakticka poznamka: Zmin, ze symetrie elipsy snizuje pocet vypoctu na ctvrinu.

## Midpoint algoritmus elipsy
Midpoint algoritmus pracuje s implicitni rovnici elipsy a inkrementalni aktualizaci rozhodovaci hodnoty. V kazdem kroku se vybere pixel, ktery je bliz idealni krivce. Algoritmus je analogicky k Bresenhamovu algoritmu, ale pro elipsu. Prakticka poznamka: Uved, ze midpoint algoritmus je standardni metoda pro elipsy v rastru.

## Vyplnovaci algoritmy
Vyplnovani oblasti je dulezite pro vykreslovani polygonu a uzavrenych tvaru. Cilem je nastavit hodnotu pixelu uvnitr oblasti. Existuji ruzne strategie, ktere se lisi rychlosti a pametovou narocnosti. Prakticka poznamka: Uved, ze vyplnovani je casto soucast rasterizace polygonu.

## Flood fill
Flood fill zacina v seminkovem pixelu a siri se do sousedu, dokud nenarazi na hranici. Lze ho implementovat rekurzivne nebo iterativne se zasobnikem. Rekurzivni verze muze preteci zasobnik, proto se casto pouziva iterativni. Prakticka poznamka: Zmin, ze flood fill je intuitivni, ale muze byt pametove narocny.

## Scanline fill
Scanline fill prochazi obraz po radcich a vyplnuje intervaly mezi hranami polygonu. Nejdrive se spocitaji pruseciky hran s radkem, potom se vyplni pary pruseciku. Tento algoritmus je rychly pro velke oblasti a pouziva se v rasterizaci polygonu. Prakticka poznamka: Uved, ze scanline fill je efektivni, protoze pracuje po radcich.

## Edge fill a paritni pravidlo
Edge fill pouziva pravidlo parity: pri prechodu radkem se prepina stav "uvnitr/venku" pri kazdem pruseciku s hranou. To umoznuje spravne vyplnit i slozite tvary. Je dulezite resit specialni pripady, jako jsou vrcholy, aby se pruseciky nezdvojily. Prakticka poznamka: Zmin, ze spravna implementace paritniho pravidla je klicova pro korektni vypln.

## Prakticke aspekty implementace
Pri implementaci rasterizace musime resit zaokrouhlovani, hranicni podminky a vykon. Dulezite je, aby algoritmy byly stabilni pro vsechny sklony usecky nebo tvary elipsy. V praxi se pouziva pevna aritmetika a predpocitane tabulky. Prakticka poznamka: Uved, ze implementacni detaily mohou rozhodnout o kvalite vykresleni.

## Aplikace v praxi
Rasterizace a vyplnovani jsou zakladem pro GUI, hry, CAD a tisk. I kdyz se dnes casto pouziva GPU, zakladni algoritmy zustavaji stejne. Porozumeni temto algoritmum pomaha pri ladeni vykonu a kvality. Prakticka poznamka: Zmin, ze znalost rasterizace pomaha i pri debugovani grafickych problemu.

## Interpolace a resampling
Pri zmene meritka obrazu musime resit, jak vypocitat nove pixely. Nejjednodussi je nearest neighbor, ale ta vytvari zubatost. Bilinearni interpolace kombinuje ctyri sousedni pixely a dava hladsi vysledek. Bicubic interpolace pouziva vice sousedu a je vhodna pro kvalitni zvetseni. Resampling je spojeny s aliasingem, proto se casto kombinuje s low-pass filtrem. Prakticka poznamka: Uved, ze volba interpolace ovlivnuje ostrost a aliasing.

## Geometricke transformace
Zpracovani rastroveho obrazu casto zahrnuje posun, rotaci a zmenu meritka. Tyto transformace se implementuji pres prevod souradnic a resampling. Rotace vyzaduje interpolaci, protoze pixelova mrizka se neprekryva. V praxi se pouzivaji transformacni matice a homogenni souradnice. Prakticka poznamka: Zmin, ze transformace jsou kombinaci geometrie a interpolace.

## Morfologicke operace
Morfologicke operace pracuji s tvarem objektu v binarnim obrazu. Eroze zmensuje objekty, dilatace je zvetsuje. Otevirani a zavirani kombinuji oba kroky a odstranuji sum nebo vyplnuji dira. Tyto operace se pouzivaji v segmentaci a analyze tvaru. Prakticka poznamka: Uved, ze morfologicke operace pracuji s konvolucnim oknem jako se strukturou.

## Histogram a vyrovnani
Histogram popisuje rozdeleni jasu nebo barvy v obraze. Vyrovnani histogramu zlepsuje kontrast tim, ze roztahne rozdeleni hodnot. Pouziva se pri zlepseni obrazu a jako predzpracovani. V praxi je to jednoduchy, ale ucinny nastroj. Prakticka poznamka: Zmin, ze histogram pomaha pochopit globalni jasovou strukturu obrazu.

## Sum a odsumovani
Digitalni obraz je zatizen sumem z senzoru nebo komprese. Sumu se zbavujeme vyhlazovacimi filtry, napr. gaussovym nebo medianovym. Medianovy filtr je vhodny pro impulsni sum, gaussovsky pro gaussovsky sum. Odsumovani je kompromis mezi odstraneni sumu a zachovanim detailu. Prakticka poznamka: Uved, ze medianovy filtr zachovava hrany lepe nez prumerovani.

## Segmentace a prahovani
Segmentace rozdeluje obraz na oblasti s podobnymi vlastnostmi. Nejjednodussi je prahovani, kde pixely pod hranici jsou cerne a nad hranici bile. Adaptivni prahovani bere v uvahu lokalni osvetleni. Segmentace je zakladem pro rozpoznavani objektu. Prakticka poznamka: Zmin, ze prahovani je rychle, ale citlive na osvetleni.

## Subpixel precision
Nektere algoritmy pracuji se subpixelovou presnosti, aby dosahly lepsi kvality. To znamena, ze pocitame pozici objektu mezi pixely. Subpixelove metody jsou dulezite v rasterizaci a anti-aliasingu. V praxi to zlepsuje hladkost hran. Prakticka poznamka: Uved, ze subpixelova presnost je trik pro lepsi kvalitu bez zvyseni rozliseni.

## Vyplnovani polygonu v pipeline
V moderni graficke pipeline se vyplnovani polygonu provadi hardwarove. Shader pipeline pracuje s trojuhelniky, ktere se rasterizuji a vyplnuji. Pochopeni scanline pristupu pomaha porozumet tomu, co GPU dela v pozadi. Prakticka poznamka: Zmin, ze trojuhelniky jsou zakladni rasterizacni primitiva v GPU.

## Formaty obrazu a bitova hloubka
Rastrovy obraz lze ukladat v ruznych formatech a bitovych hloubkach. Vyssi bitova hloubka umoznuje jemnejsi prechody, ale zvysuje velikost souboru. Komprese muze byt ztratova nebo bezztratova. Volba formatu ovlivnuje kvalitu a velikost. Prakticka poznamka: Uved, ze ztratova komprese je vhodna pro fotografie, ne pro technicke obrazky.

## Optimalizace a pamet
Zpracovani obrazu je vypocetne narocne, proto se pouzivaji optimalizace. Dulezita je lokalita v pameti a prace po radcich. SIMD instrukce a GPU akcelerace umoznuji zrychlit konvoluce a rasterizaci. Prakticka poznamka: Zmin, ze pametove pristupy jsou casto dulezitejsi nez samotne aritmeticke operace.

## Prakticky priklad
Predstavme si, ze chceme vykreslit vyplneny kruh do rastroveho obrazu. Nejprve rasterizujeme obvod pomoci algoritmu elipsy nebo kruhu, pak pouzijeme scanline fill pro vyplneni vnitrku. Pokud chceme hladke hrany, pridame anti-aliasing. Tento priklad ukazuje, jak se kombinuji zakladni algoritmy do jednoho reseni. Prakticka poznamka: Uved, ze slozitejsi tvary se skladaji z jednoduchych rasterizacnich kroku.

## Aliasing a Nyquist
Aliasing vznika, kdyz vzorkujeme signal s nedostatecnou frekvenci. V obraze se to projevi jako zubate hrany nebo moare. Nyquistovo kriterium rika, ze vzorkovani musi byt alespon dvakrat vyssi nez nejvyssi frekvence signalu. V praxi to znamena, ze pred zmensenim obrazu je potreba low-pass filtr. Prakticka poznamka: Zmin, ze aliasing je hlavni duvod, proc se pouziva anti-aliasing.

## Anti-aliasing detailne
Anti-aliasing zjemnuje hrany tim, ze priradi okolnim pixelum mezihodnoty jasu. Supersampling vykresli obraz ve vyssim rozliseni a pak ho zmensi, coz je kvalitni, ale drahe. Multi-sampling kombinuje vyhody. Wuuv algoritmus pro usecky pocita intenzity na zaklade vzdalenosti od idealni krivky. Prakticka poznamka: Uved, ze anti-aliasing je kompromis mezi kvalitou a vykonem.

## Konvoluce a vypocetni cena
Konvolucni filtry jsou lokalni, ale jejich slozitost roste s velikosti jadra. Naive konvoluce ma slozitost O(n * k^2), kde k je velikost jadra. Optimalizace pouzivaji separabilni filtry nebo FFT. V praxi se filtry casto provadi na GPU. Prakticka poznamka: Zmin, ze separabilni filtr snizi slozitost z k^2 na 2k.

## Barevne kanaly a alpha
Rastrovy obraz muze mit vice kanalu: RGB a alpha kanal pro pruhlednost. Alpha urcuje, jak se pixel sklada s pozadim. Spravne zpracovani alpha kanalu je dulezite pro kompozici. V praxi se pouziva premultiplied alpha, aby se predeslo artefaktum. Prakticka poznamka: Uved, ze alpha kanal je soucast obrazu a musi se filtrovat opatrne.

## Histogramove operace
Histogram lze pouzit nejen pro vyrovnani, ale i pro kontrastni stretching nebo adaptivni vyrovnani (CLAHE). Tyto metody zlepsuji detaily v tmavych oblastech. Na druhou stranu mohou zvyraznit sum. Prakticka poznamka: Zmin, ze histogramove metody jsou globalni a mohou mit necekane lokalni dusledky.

## Flood fill a hranicni pripady
Flood fill potrebuje jasnou definici hranice. Pokud hranice neni uzavrena, algoritmus muze vyplnit cely obraz. Proto se casto kontroluje barva hranice nebo maska. Iterativni verze s frontou je bezpecnejsi nez rekurze. Prakticka poznamka: Uved, ze flood fill je citlivy na netesnosti hranice.

## CPU vs GPU zpracovani
CPU zpracovani je flexibilni, ale pomale pro velke obrazy. GPU zpracovani je paralelni a hodi se pro filtry a rasterizaci. V praxi se casto kombinuji oba pristupy, napr. CPU pro logiku a GPU pro masivni operace. Prakticka poznamka: Zmin, ze GPU je optimalni pro operace, ktere lze provest nezavisle na kazdem pixelu.

## Robustnost a numerika
Algoritmy rasterizace musi byt robustni pro vsechny sklony usecky a presahy. Chyby v zaokrouhlovani mohou zpusobit mezery nebo duplikovane pixely. Proto se pouzivaji celociselne algoritmy a testy hranic. Prakticka poznamka: Uved, ze spravne osetreni hranic je dulezite pro vizualni kvalitu.

## Oktanty a symetrie u usecky
Bresenhamuv algoritmus se casto implementuje s ohledem na osm oktantu, protoze sklon usecky muze byt v ruznych smerovych kvadrantech. Algoritmus obvykle pracuje se zakladnim oktantem a ostatni se resi zmenou znamene nebo prohozenim osi. To zjednodusuje kod a zarucuje, ze usecka bude spojita. Prakticka poznamka: Uved, ze symetrie usecky umoznuje pouzit jeden algoritmus pro vsechny sklony.

## Detail rasterizace elipsy
Pri rasterizaci elipsy je dulezite rozdelit krivku do dvou oblasti podle sklonu. V prvni oblasti se posouvame hlavne v ose x, ve druhe v ose y. Rozhodovaci funkce se aktualizuje inkrementalne, podobne jako u Bresenhamova algoritmu. Spravne osetreni prechodu mezi oblastmi je klicove pro plynuly tvar. Prakticka poznamka: Zmin, ze elipsa vyuziva symetrii ctyr kvadrantu.

## Masky a logicke operace
Masky jsou binarni obrazy, ktere urcuji, kde se ma provest operace. Pouzivaji se pri segmentaci, vyplnovani nebo kompozici. Logicke operace AND, OR, XOR umoznuji kombinovat masky. V praxi jsou masky zakladem pro nastroje jako selection v editorech. Prakticka poznamka: Uved, ze maska je jednoduchy, ale velmi silny koncept pro lokalni zpracovani.

## Typy sumu
Sum v obraze muze byt gaussovsky, impulsni nebo speckle. Kazdy typ vyzaduje jiny filtr. Gaussovsky sum se potlacuje vyhlazenim, impulsni sum medianem. Poznani typu sumu je dulezite pro spravny vyber filtru. Prakticka poznamka: Zmin, ze filtr musi odpovidat typu sumu, jinak ztratis detail.

## Pametove usporadani obrazu
Raster je ulozen v pameti jako posloupnost radku. Lokalita pameti je dulezita pro vykon, proto se casto prochazi po radcich. Pri zpracovani v oknech (konvoluce) je vyhodne pouzivat cache a prepocty. Prakticka poznamka: Uved, ze pametova lokalita muze zrychlit i jednoduchy filtr.

## Kompozice a alfa blending
Kdyz skladame dve vrstvy, pouziva se alfa blending. Vzorec kombinuje barvy podle alfa kanalu. Spravne zachazeni s alfa kanalem je dulezite pri vyplnovani a kompozici. V praxi se casto pouziva premultiplied alpha. Prakticka poznamka: Zmin, ze blending je zakladem pro transparentni vykreslovani.

## Souradnicovy system a stred pixelu
Pri rasterizaci je treba definovat, kde lezi stred pixelu. Casto se predpoklada, ze pixel pokryva oblast [x, x+1) a stred je v x+0.5. Tato konvence ovlivnuje zaokrouhlovani v algoritmech. Nespravna volba muze vest k posunum o jeden pixel. Prakticka poznamka: Uved, ze presna definice stredu pixelu je dulezita pro konzistentni rasterizaci.

## Hrany v scanline fill
Scanline fill musi spravne zpracovat vrcholy polygonu, aby se pruseciky nezdvojily. Obvykle se pouziva pravidlo, ze horni vrchol se pocita a dolni ne, nebo naopak. To zabrani chybnemu vyplnovani u sdilenych hran. Spravne osetreni hranic je dulezite zejmena u slozitych polygonu. Prakticka poznamka: Zmin, ze spatne osetrene vrcholy zpusobuji pruhy nebo dira ve vyplni.

## Vykon flood fill
Flood fill muze byt pomaly, pokud oblast obsahuje mnoho pixelu. Rekurzivni verze muze preteci zasobnik, proto se casto pouziva iterativni s frontou nebo zasobnikem. Existuji optimalizace, jako je vyplnovani po segmentech, ktere snizuji pocet operaci. Prakticka poznamka: Uved, ze flood fill je jednoduchy, ale bez optimalizace muze byt neefektivni.

## Barevne prostory v rasteru
Rastrovy obraz muze byt ulozen v RGB, ale i v YCbCr nebo s alpha kanalem. Volba prostoru ovlivnuje zpracovani, napr. filtraci jasu vs barvy. V kompresi se casto oddeluje luminance a chrominance. Prakticka poznamka: Zmin, ze volba barevneho prostoru ovlivnuje, jaky filtr je vhodny.

## Optimalizace rasterizace
Rasterizace v realnem case vyzaduje minimalni pocet operaci. Proto se pouzivaji inkrementalni algoritmy, predpocitane konstanty a bitove operace. Dulezite je omezit vetveni a vyuzit symetrii. V praxi se casto rasterizuje jen v okne, aby se omezilo kresleni mimo obraz. Prakticka poznamka: Uved, ze optimalizace rasterizace je o minimalizaci operaci na pixel.

## Resampling pri transformaci
Pri rotaci a zmene meritka potrebujeme resampling. Pokud obraz zmensujeme, je treba odstranit vysoke frekvence, jinak vznikne aliasing. Pokud zvetsujeme, je treba doplnit nove hodnoty interpolaci. Kvalita resamplingu ovlivni ostrost a hladkost. Prakticka poznamka: Zmin, ze resampling je kombinace geometrie a filtrace.

## Rasterizacni pipeline
V modernich GPU se rasterizace provadi v pipeline. Geometricke primitiva se prevadi na fragmenty, ktere odpovidaji pixelum. Fragment shader pak urci barvu. Vyplnovani polygonu je tedy hardwarove urychlene, ale zakladni principy jsou shodne se scanline pristupem. Prakticka poznamka: Uved, ze pochopeni pipeline pomaha spojit teorii s praxi.

## Kvalita obrazu a metriky
Kvalitu rastroveho obrazu lze hodnotit subjektivne i objektivne. Objektivni metriky zahrnuji MSE nebo PSNR, ktere porovnavaji referencni a zpracovany obraz. Subjektivni vjem ale muze byt jiny, proto se nekdy pouzivaji perceptualni metriky. V praxi se kvalita posuzuje podle toho, zda obraz splnuje cil, napriklad citenost nebo vernost. Prakticka poznamka: Uved, ze metriky jsou uzitecne, ale nenahrazuji lidsky vjem.

## Detekce hran v praxi
Detekce hran je zaklad pro segmentaci a sledovani objektu. Krome jednoduchych filtru existuje Cannyho algoritmus, ktery kombinuje vyhlazeni, gradient a prahovani. Nastaveni prahu ovlivnuje, kolik hran detekujeme. Prilis nizky prah vede k sumu, prilis vysoky k vynechani detailu. Prakticka poznamka: Zmin, ze detekce hran je citliva na sum a vyzaduje predzpracovani.

## Shrnuti
Zpracovani rastroveho obrazu zahrnuje jak obecne operace (filtrace, detekce hran), tak specificke algoritmy rasterizace. Usecka se rasterizuje pomoci DDA nebo Bresenhamova algoritmu, elipsa pomoci midpoint algoritmu. Vyplnovaci algoritmy, jako flood fill a scanline, resi zaplneni oblasti. V praxi se tyto algoritmy kombinuji do pipeline: nejdrive predzpracovani, pak rasterizace, a nakonec vypln a kompozice. Pokud zvolis spravny algoritmus, usetris vykon i pamet. Zakladni rozdil mezi DDA a Bresenhamem ilustruje, proc je celociselna aritmetika vyhodna. Stejne tak rozdil mezi flood fill a scanline ukazuje, jak se meni vykon podle tvaru oblasti. Dulezite je taky rozumet, jak vzorkovani a resampling ovlivnuji aliasing. Kdyz to spojime, dostaneme uplny obraz toho, jak rastrova grafika funguje od geometrie po finalni pixely. Tento prehled je uzitecny nejen pro implementaci, ale i pro diagnostiku problemu, kdy hrany zubati nebo vypln nefunguje. Pokud dokazes vysvetlit, proc k tomu dochazi, ukazes opravdove porozumeni. V realnych aplikacich se navic hlida bitova hloubka, barevne prostory a rychlost prenosu dat. To znamena, ze algoritmy nejsou izolovane, ale soucast celeho systemu. Znalost zakladnich principu ti umozni spravne volit parametry, napr. velikost jadra filtru nebo citlivost prahu. Tato rozhodnuti pak primo ovlivni kvalitu vystupu. Proto je uzitecne rozumet jak matematice, tak implementacnim detailum, aby vysledny obraz byl stabilni a predvidatelny. To je dulezite v realtime grafice i v offline zpracovani, kde se kontroluje kazdy pixel a rozhoduje se o kvalite vystupu. Prakticka poznamka: Pokud umis vysvetlit rozdil mezi DDA a Bresenhamem a popsat scanline fill, mas jadro tematu.

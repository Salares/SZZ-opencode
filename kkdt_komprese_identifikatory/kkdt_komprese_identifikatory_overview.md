# KKDT - komprese a identifikatory

## Uvod a motivace
Komprese dat a identifikatory jsou dve prakticke oblasti kodovani, ktere maji prime dopady na ukladani, prenos a spolehlivost informaci. Komprese se snazi zmensit velikost dat, zatimco identifikatory umoznuji jednoznacne oznaceni objektu a kontrolu chyb. V tomto tematu se setkavame jak s bezztatovou kompresi, ktera umoznuje presnou obnovu dat, tak se ztratovou, kde je cast informace zahozena ve prospech vetsi usporne. Identifikatory jako IBAN, ISBN nebo cisla platebnich karet obsahuji kontrolni mechanismy pro odhaleni chyb. Prakticka poznamka: U zkousky vzdy rozlis bezztatovou a ztratovou kompresi.

## Zakladni pojmy kodovani
Komprese i identifikatory vychazeji z teorie informace, kde se pracuje s pojmy entropie a redundance. Entropie udava minimalni mozny prumerny pocet bitu na symbol, pokud zdroj produkuje symboly s urcitymi pravdepodobnostmi. Redundance vyjadruje nadbytecnost, kterou lze kompresi odstranit. U identifikatoru je redundance naopak zadouci, protoze kontrolni cislice pridava nadbytek pro detekci chyb. Tato dualita je dulezita pro pochopeni, ze kodovani muze slouzit jak k usporam, tak ke zvyseni spolehlivosti. Prakticka poznamka: Komprese redukuje redundanci, identifikatory ji pridavaji.

## Bezztatova komprese
Bezztatova komprese zachovava vsechna data a po dekompresi dostaneme presne puvodni soubor. Je nutna pro texty, zdrojove kody, databaze nebo archivaci. Typickymi priklady jsou RLE, LZW, Huffmanovo kodovani a aritmeticka komprese. U bezztatove komprese se casto mluvi o kompresnim pomeru (puvodni/komprimovana velikost) a kompresnim faktoru (komprimovana/puvodni). Prakticka poznamka: Kompresni pomer > 1 znamena usporu.

## Kompresni pomer a faktor
Kompresni pomer je puvodni velikost delena komprimovanou velikosti. Cim je vyssi, tim lepsi komprese. Kompresni faktor je opacny pomer a vyjadruje, jak velka cast puvodnich dat zustala. Pri porovnavani algoritmu je dulezite uvadet oba pojmy, protoze v praxi se casto pletou. Pri ztratove kompresi se krome pomeru sleduje i kvalita (PSNR, SSIM). Prakticka poznamka: Pomer > 1 znamena usporu, faktor < 1 znamena usporu.

## Ztratova komprese
Ztratova komprese zamerne zahazuje informace, ktere jsou pro cloveka mene dulezite, napr. detaily v obraze nebo zvuku. Vysledkem je mensi velikost, ale nepresna rekonstrukce. Typickym prikladem je JPEG, kde se obraz nejprve transformuje (DCT), pote kvantizuje a nakonec bezztatove koduje. Ztratova komprese je vhodna tam, kde je lidske vnimani tolerantni k chybam. Prakticka poznamka: Uved, ze ztratova komprese je nevratna.

## Psycho-vnimani a ztratova komprese
Ztratova komprese je zalozena na tom, ze lidske smysly nevnimaji vsechny detaily stejne. U obrazu je oko citlivejsi na jasove slozky nez na barevne. U zvuku je lidsky sluch citlivejsi na urcite frekvence. To se vyuziva v kodecich jako JPEG nebo MP3, kde se zachovava vnimana kvalita, ale odstranji se detaily, ktere jsou mene viditelne. Prakticka poznamka: Ztratova komprese je kompromis mezi velikosti a kvalitou.

## RLE
Run-Length Encoding koduje posloupnosti stejnych symbolu jako delka + hodnota. Je velmi jednoducha a rychla, ale vyhodi se jen tehdy, kdy data obsahuji dlouhe behy stejnych hodnot. Typicke pouziti je u jednoduchych bitmap nebo skenovanych obrazku. Prakticka poznamka: Uved, ze pro nahodna data je RLE nevhodne.

## RLE na prikladu
Retezec AAAABBBCC se zakoduje jako (A,4)(B,3)(C,2). Pokud ale data nevykazuji behy, komprese se zhorsuje. Proto se RLE kombinuje s jinymi metodami nebo se pouziva jen u specifickych dat (napr. fax, bitmapy). Prakticka poznamka: RLE je vhodne pro data s velkou redundanci.

## LZW
LZW je slovnikova komprese, ktera postupne buduje slovnik opakujicich se retezcu a misto nich uklada jen jejich indexy. Nepotrebuje predem znamy slovnik, protoze ho vytvari za behu. Je bezztatova a velmi pouzivana pro text nebo jednoduchou grafiku. Prakticka poznamka: LZW je vhodna pro data s opakovanim vzoru.

## Slovnikove metody
Do slovnikovych metod patri i LZ77 a LZ78, ktere pracuji s posuvnym oknem nebo s explicitnim slovnikem. LZW je jejich zjednodusena a velmi popularni varianta. Slovnikove metody se casto pouzivaji v archivech (ZIP, GIF). Umoznuji efektivni kodovani opakujicich se vzoru bez znalosti pravdepodobnosti symbolu. Prakticka poznamka: LZW nepotrebuje predem znamy slovnik.

## LZ77 vs LZ78
LZ77 pracuje s posuvnym oknem a uklada odkazy na predchozi podretezce. LZ78 buduje slovnik postupne a uklada indexy. LZW je optimalizovana verze LZ78. Tyto metody jsou zakladem mnoha beznych kompresnich formatu. Prakticka poznamka: LZ77 je typicky zakladem ZIP, LZW zase GIF.

## Huffmanovo a Shannon-Fanovo kodovani
Huffmanovo kodovani vytvari prefixovy kod s minimalni prumernou delkou kodovych slov, zalozeny na pravdepodobnostech symbolu. Shannon-Fanovo kodovani pouziva podobny princip, ale je jednodussi a casto mene optimalni. Oba pristupy vytvareji prefixove kody, ktere jsou jednoznacne dekodovatelne. Prakticka poznamka: Huffman je optimalni pro symbol po symbolu, Shannon-Fano neni vzdy optimalni.

## Prefixove kody a entropie
Prefixovy kod je jednoznacne dekodovatelny bez oddelovacu. Huffman poskytuje kod, ktery se blizi entropii zdroje. Pokud je entropie 2.2 bitu na symbol, prumerna delka Huffman kodu bude blizka 2.2. To ukazuje, ze komprese je o priblizeni se teoreticke hranici. Prakticka poznamka: Entropie je dolni hranice prumerne delky kodu.

## Huffman na prikladu
Pokud mame symboly s pravdepodobnostmi 0.5, 0.25, 0.25, Huffman vytvori kody o delkach 1,2,2. Prumerna delka je 1.5 bitu, coz je blizko entropii 1.5. Tento priklad ukazuje, ze Huffman je optimalni v ramci prefixovych kodu. Prakticka poznamka: Huffman minimalizuje prumernou delku kodu.

## Shannon-Fano na prikladu
Shannon-Fano kodovani deli symboly do dvou skupin s priblizne stejnou pravdepodobnosti a rekurzivne prirazuje bity. U symbolu s pravdepodobnostmi 0.5, 0.25, 0.25 muze dat stejne delky kodu jako Huffman, ale u jinych rozdeleni je obvykle o neco horsi. Tento priklad ukazuje, ze Shannon-Fano neni optimalni, ale je jednodussi na rucni konstrukci. Prakticka poznamka: Shannon-Fano je heuristicky, Huffman optimalni.

## Aritmeticka komprese
Aritmeticka komprese koduje cely retezec jako interval v <0,1> podle pravdepodobnosti symbolu. Dokaze dosahovat lepsiho kompresniho pomeru nez Huffman, zejmena kdyz jsou pravdepodobnosti jemne odstupnovane. Je ale slozitejsi na implementaci a vyzaduje peclive osetreni presnosti. Prakticka poznamka: Aritmeticka komprese je silna u dlouhych retezcu s jemnou statistikou.

## Porovnani Huffman vs aritmeticka
Huffman koduje symbol po symbolu, aritmeticka komprese koduje cely retezec najednou. Pokud jsou pravdepodobnosti symbolu velmi nerovnomerne, aritmeticka komprese ma vyhodu, protoze neni omezena celociselnymi delkami kodu. Huffman je vsak jednodussi a rychlejsi. V praxi se oba pristupy pouzivaji podle pozadavku na rychlost a pomer. Prakticka poznamka: Aritmeticka komprese je ucinejsi, Huffman je jednodussi.

## Statisticke modely
Aritmeticka komprese obvykle potrebuje model pravdepodobnosti symbolu, ktery muze byt staticky (predem dany) nebo adaptivni (upravuje se podle dat). Spravny model je klicovy pro vysledny pomer. Huffman na rozdil od toho pracuje se symboly jednotlive, ale take vyzaduje odhad pravdepodobnosti. Prakticka poznamka: Komprese je tak dobra, jak dobry je model.

## Kompresni pipeline v praxi
V praxi se komprese sklada z vice kroku. Napriklad u textu se data nejprve transformuji (napr. Burrows-Wheeler), pak se aplikuje RLE a nakonec Huffman. U obrazu se pouzije transformace, kvantizace a entropicke kodovani. To ukazuje, ze realne kodeky nejsou jeden algoritmus, ale cele pipeline. Prakticka poznamka: Komprese je casto kombinace vice metod.

## Burrows-Wheeler a BWT
Burrows-Wheelerova transformace reorganizuje znaky tak, aby vznikly dlouhe behy, ktere se pak dobre komprimuji RLE a Huffmanem. Sama o sobe neni komprese, ale priprava dat. Pouziva se v bzip2 a ukazuje, ze predzpracovani muze dramaticky zlepsit pomer. Prakticka poznamka: BWT zlepsuje kompresi, protoze vytvari behy.

## Adaptivni kodovani
Adaptivni kodovani meni model za behu, jak se meni statistika dat. To je vyhodne pro data s nestacionarnim chovanim. U Huffmanova kodovani to znamena, ze strom se muze aktualizovat, u aritmeticke komprese se meni intervaly. Adaptivni metody jsou slozitejsi, ale casto poskytuji lepsi pomer. Prakticka poznamka: Adaptivni kodovani se hodi pro streamovana data.

## JPEG
JPEG kombinuje ztratovou transformacni kompresi s bezztatovym kodovanim. Obraz se rozdeli do bloku, aplikuje se DCT, koeficienty se kvantizuji a pak se Huffmanove koduji. Ztrata kvality se projevuje blokovymi artefakty pri vysokych stupnich komprese. JPEG je vhodny pro fotografie, ale nevhodny pro ostre hrany a text. Prakticka poznamka: Uved, ze kvantizace je hlavni zdroj ztraty.

## Transformacni kodovani
Transformacni kodovani prevadi data do frekvencni oblasti, kde lze efektivne odstranit mene dulezite slozky. DCT v JPEG je klasicky priklad. U zvuku se pouziva MDCT, u videa kombinace prostorovych a casovych transformaci. Tento princip je zakladem modernich kodeku. Prakticka poznamka: Transformace oddeli dulezite a mene dulezite slozky.

## Komprese videa v kostce
Video kombinuje kompresi obrazu a vyuziti casove redundance. Kodeky jako H.264 pouzivaji blokovou predikci mezi snimky, DCT/transformaci a kvantizaci. To drasticky snizuje velikost, ale vyzaduje slozite dekodery. Tento priklad ukazuje, jak se stejne principy aplikuji ve vice dimenzich. Prakticka poznamka: Video vyuziva redundanci v case i prostoru.

## Bitrate a kvalita
U komprese zvuku a videa se casto mluvi o bitrate, tedy poctu bitu za sekundu. Vyssi bitrate obvykle znamena vyssi kvalitu a vetsi velikost. Pri streamingu se bitrate adaptivne meni podle pripojeni. Tato metrika je dulezita pro prakticke nasazeni komprese. Prakticka poznamka: Bitrate je prakticky ukazatel kvality pro multimedia.

## MP3 a zvukova komprese
MP3 pouziva psychoakusticky model a MDCT transformaci. Odstranuje frekvence, ktere jsou maskovany silnejsimi slozkami. Vysledkem je mensi soubor s relativne malou ztratou vnimane kvality. MP3 ukazuje, ze ztratova komprese neni jen pro obraz, ale i pro zvuk. Prakticka poznamka: Psychoakustika urcuje, co muzeme zahodit.

## Lossless vs lossy v praxi
V praxi se rozhoduje podle pozadavku na kvalitu. Pro archivaci fotografii se pouziva bezztratovy PNG nebo RAW, pro web ztratovy JPEG. Pro hudbu lze pouzit MP3 pro distribuci, ale FLAC pro archivaci. Tento kompromis je dulezity i u streamingu. Prakticka poznamka: Volba komprese zavisi na pouziti.

## Bezztratove kodeky pro zvuk
Pro zvuk se pouzivaji i bezztratove kodeky jako FLAC nebo ALAC. Ty zachovavaji kvalitu, ale pomer komprese je mensi nez u MP3. V praxi se pouzivaji pro archivaci hudby nebo profesionni produkci. Tento priklad ukazuje, ze volba komprese zavisi na potrebe kvality. Prakticka poznamka: FLAC je standard pro bezztratovy zvuk.

## PCX
PCX je historicky obrazovy format, ktery pouziva RLE. Je to bezztatovy format s jednoduchou strukturou, vhodny pro grafiku s velkymi oblastmi stejne barvy. Dnes je spis historicky, ale dobre ilustruje principy RLE. Prakticka poznamka: Uved, ze PCX je priklad aplikace RLE.

## Identifikatory a kontrolni cislice
Identifikator je unikatni retezec, ktery oznacuje objekt nebo entitu. Aby bylo mozne odhalit chyby pri prepisu, obsahuji identifikatory kontrolni cislice. Ty se pocitaji z ostatnich cislic pomoci modulu, napr. Luhnuv algoritmus pro platebni karty nebo Mod 11 u nekterych registru. Kontrolni cislice umoznuje detekovat prehozeni cislic nebo jednocislicovou chybu. Prakticka poznamka: Uved, ze kontrolni cislice je nastroj proti lidskym chybam.

## Vyhody a limity kontrolnich cislic
Kontrolni cislice umi detekovat chyby, ale ne kazdou. Luhn detekuje vsechny jednocislicove chyby a vetsinu transpozic, ale ne vse. Mod 11 je silnejsi, ale muze mit mene intuitivni kontrolni znak. Dulezite je vedet, ze kontrolni cislice nezabranuji umyslnemu podvodu, jen nahodnym chybam. Prakticka poznamka: Kontrolni cislice nejsou kryptografie.

## Struktura identifikatoru
Identifikatory casto nesou strukturu: prefixy pro zemi, organizaci, typ produktu nebo cislo serie. To umoznuje orientaci a rozdeleni prostoru identifikatoru. Zaroven to ale muze zvysit riziko chyb, proto se pridavaji kontrolni cislice. Spravna struktura identifikatoru tedy kombinuje informacni obsah a kontrolu. Prakticka poznamka: Identifikator neni jen nahodne cislo, ale kodovana struktura.

## Jednoznacnost a prostor identifikatoru
Pri navrhu identifikatoru je nutne zajistit dostatecne velky prostor hodnot, aby nedochazelo ke kolizim. Zaroven musi byt identifikator citelny a snadno zpracovatelny. Proto se pouzivaji pevne delky a kontrolni znaky. Prakticka poznamka: Identifikator musi byt jednoznacny a kontrolovatelny.

## Detekce a korekce chyb
Kontrolni cislice typicky detekuji jednocislicovou chybu a cast transpozic. Nejsou to opravne kody, ale detekcni. Pokud je potreba i oprava chyb, pouzivaji se kody jako Hamming, ale u identifikatoru to neni nutne. Kontrolni mechanizmy jsou navrzeny tak, aby byly jednoduche na kontrolu. Prakticka poznamka: Identifikatory detekuji chyby, ne je opravuji.

## Priklady identifikatoru
IBAN obsahuje kod zeme, kontrolni cislice a cislo uctu, slouzi pro bezpecny mezinarodni prevod. ISBN identifikuje knihy a ma kontrolni cislici na zaklade modulu 10 nebo 11. Cisla platebnich karet pouzivaji Luhnuv algoritmus, ktery rychle overi spravnost. Tyto priklady ukazuji, jak se v praxi vyuzivaji kodovaci principy. Prakticka poznamka: Uved princip vypoctu kontrolni cislice u jednoho prikladu.

## Mod 11 a ISBN
ISBN-10 pouziva modul 11, kde kontrolni cislice muze byt i X (hodnota 10). Vypocet spociva v nasobeni cislic vahami 10 az 1 a kontrole delitelnosti 11. Tento mechanismus je efektivni pro detekci jednocislicovych chyb i transpozic. Prakticka poznamka: ISBN-10 umoznuje kontrolni znak X.

## Luhnuv algoritmus krok za krokem
U cisel karet se postupuje z prava, kazda druha cislice se zdvoji, pokud je vysledek > 9, odecte se 9. Pak se vsechny cislice sectou a kontrolni cislice se zvoli tak, aby soucet byl delitelny 10. Tento postup je snadny na implementaci a rychle odhali chybu prepisu. Prakticka poznamka: Luhn kontroluje delitelnost souctu 10.

## IBAN a struktura
IBAN ma fixni delku podle zeme a obsahuje kod zeme, kontrolni cislice a zakladni cislo uctu. Kontrola se dela prevedenim na cislo a modulo 97. Tento mechanismus je robustni pro mezinarodni prevody. Prakticka poznamka: IBAN kontroluje modulo 97.

## ISBN-13 a EAN
ISBN-13 pouziva mechanismus podobny EAN, kde se cislice nasobi stridave vahami 1 a 3. Tento format nahradil ISBN-10 v mnoha zemich. Kontrolni cislice opet slouzi k detekci chyb pri prepisu. Prakticka poznamka: ISBN-13 je kompatibilni s EAN.

## Shrnuti
Komprese a identifikatory jsou prakticke aplikace kodovani. Bezztatova komprese zachovava data a je vhodna pro texty a databaze, ztratova komprese setri misto na ukor detailu a je vhodna pro obraz a zvuk. RLE, LZW, Huffman a aritmeticka komprese jsou typicke bezztatove metody, zatimco JPEG je klasicky ztratovy format. Identifikatory jako IBAN, ISBN nebo cisla karet obsahuji kontrolni cislice pro detekci chyb. Prakticka poznamka: U zkousky zdurazni rozdil bezztatova vs ztratova a uved alespon jeden identifikator s kontrolou.

## Kratke shrnuti pro zkousku
Zapamatuj si: bezztatove metody (RLE, LZW, Huffman, aritmeticka) zachovaji data, ztratove (JPEG) setri misto za cenu kvality. Kompresni pomer je puvodni/komprimovana, faktor opacne. Identifikatory pouzivaji kontrolni cislice (Luhn, Mod 11) pro detekci chyb. Prakticka poznamka: Uved jeden algoritmus komprese a jeden identifikator.

## Caste chyby u zkousky
Studenti si casto pletou kompresni pomer a faktor, nebo zamenuji bezztatove a ztratove metody. U identifikatoru se casto zapomina, ze kontrolni cislice slouzi pouze k detekci chyb, ne k jejich oprave. Dulezite je umet ukazat aspon jeden algoritmus vypoctu kontrolni cislice a srovnat Huffman vs Shannon-Fano. Prakticka poznamka: Vysvetli rozdil mezi detekci a opravou chyb.

## Typicke srovnani algoritmu
U zkousky se casto chce srovnani: Huffman vs Shannon-Fano (optimalita), LZW vs RLE (slovnik vs behy), JPEG vs PNG (ztratove vs beztratove). Je dobre mit pripraveno jedno srovnani a uvest, kdy je algoritmus vhodny. Prakticka poznamka: Srovnani je casty pozadavek otazky.

## Caste chyby u zkousky
Studenti si casto pletou kompresni pomer a faktor, nebo zamenuji beztratove a ztratove metody. U identifikatoru se casto zapomina, ze kontrolni cislice slouzi pouze k detekci chyb, ne k jejich oprave. Dulezite je umet ukazat aspon jeden algoritmus vypoctu kontrolni cislice a srovnat Huffman vs Shannon-Fano. Prakticka poznamka: Vysvetli rozdil mezi detekci a opravou chyb.

## Shrnuti
Komprese a identifikatory jsou prakticke aplikace kodovani. Bezztatova komprese zachovava data a je vhodna pro texty a databaze, ztratova komprese setri misto na ukor detailu a je vhodna pro obraz a zvuk. RLE, LZW, Huffman a aritmeticka komprese jsou typicke bezztatove metody, zatimco JPEG je klasicky ztratovy format. Identifikatory jako IBAN, ISBN nebo cisla karet obsahuji kontrolni cislice pro detekci chyb. Prakticka poznamka: U zkousky zdurazni rozdil bezztatova vs ztratova a uved alespon jeden identifikator s kontrolou.

## Kratke shrnuti pro zkousku
Zapamatuj si: bezztatove metody (RLE, LZW, Huffman, aritmeticka) zachovaji data, ztratove (JPEG) setri misto za cenu kvality. Kompresni pomer je puvodni/komprimovana, faktor opacne. Identifikatory pouzivaji kontrolni cislice (Luhn, Mod 11) pro detekci chyb. Prakticka poznamka: Uved jeden algoritmus komprese a jeden identifikator.

## Doporuceny zpusob vysvetleni
Pro rychlou odpoved u zkousky zvol jednu beztratovou metodu (Huffman), jednu ztratovou (JPEG) a jeden identifikator (IBAN nebo cislo karty). Vysvetli kompresni pomer, zdroj ztraty a kontrolni cislici. Tato struktura je prehledna a pokryje vsechny casti otazky. Prakticka poznamka: Tri priklady pokryji cele tema.

## Prakticky priklad komprese textu
U textu s mnoha opakovanymi slovy muze LZW ziskat vysoky pomer, protoze slovnik rychle zachyti casto se opakujici retezce. Huffman pak zkrati nejcastejsi symboly. Naopak u nahodneho textu bude komprese slaba, protoze entropie je vysoka. Tento priklad ukazuje, ze komprese zalezi na charakteru dat. Prakticka poznamka: Cim vyssi redundance, tim lepsi komprese.

## Shrnuti
Komprese a identifikatory jsou prakticke aplikace kodovani. Beztratova komprese zachovava data a je vhodna pro texty a databaze, ztratova komprese setri misto na ukor detailu a je vhodna pro obraz a zvuk. RLE, LZW, Huffman a aritmeticka komprese jsou typicke beztratove metody, zatimco JPEG je klasicky ztratovy format. Identifikatory jako IBAN, ISBN nebo cisla karet obsahuji kontrolni cislice pro detekci chyb. Prakticka poznamka: U zkousky zdurazni rozdil beztratova vs ztratova a uved alespon jeden identifikator s kontrolou.

## Kratke shrnuti pro zkousku
Zapamatuj si: beztratove metody (RLE, LZW, Huffman, aritmeticka) zachovaji data, ztratove (JPEG) setri misto za cenu kvality. Kompresni pomer je puvodni/komprimovana, faktor opacne. Identifikatory pouzivaji kontrolni cislice (Luhn, Mod 11) pro detekci chyb. Prakticka poznamka: Uved jeden algoritmus komprese a jeden identifikator.

## Shrnuti
Komprese a identifikatory jsou prakticke aplikace kodovani. Beztratova komprese zachovava data a je vhodna pro texty a databaze, ztratova komprese setri misto na ukor detailu a je vhodna pro obraz a zvuk. RLE, LZW, Huffman a aritmeticka komprese jsou typicke beztratove metody, zatimco JPEG je klasicky ztratovy format. Identifikatory jako IBAN, ISBN nebo cisla karet obsahuji kontrolni cislice pro detekci chyb. Prakticka poznamka: U zkousky zdurazni rozdil beztratova vs ztratova a uved alespon jeden identifikator s kontrolou.

## Shrnuti
Komprese a identifikatory jsou prakticke aplikace kodovani. Beztratova komprese zachovava data a je vhodna pro texty a databaze, ztratova komprese setri misto na ukor detailu a je vhodna pro obraz a zvuk. RLE, LZW, Huffman a aritmeticka komprese jsou typicke beztratove metody, zatimco JPEG je klasicky ztratovy format. Identifikatory jako IBAN, ISBN nebo cisla karet obsahuji kontrolni cislice pro detekci chyb. Prakticka poznamka: U zkousky zdurazni rozdil beztratova vs ztratova a uved alespon jeden identifikator s kontrolou.

## Doporuceny zpusob vysvetleni
Pro rychlou odpoved u zkousky zvol jednu beztratovou metodu (Huffman), jednu ztratovou (JPEG) a jeden identifikator (IBAN nebo cislo karty). Vysvetli kompresni pomer, zdroj ztraty a kontrolni cislici. Tato struktura je prehledna a pokryje vsechny casti otazky. Prakticka poznamka: Tri priklady pokryji cele tema.

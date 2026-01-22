# Informace a jeji kodovani

## Uvod do problematiky informace
Informace je zakladni pojem teorie prenosu a zpracovani dat. V tomto tematu se ukazuje, jak se informace meri, jak se spravuje a jak se koduje tak, aby byl prenos efektivni a spolehlivy. Sprava informace zahrnuje ziskani, ukladani, ochranu a prenos. Bez formalniho popisu by nebylo mozne navrhnout kompresi ani bezpecnostni kody.

V ramci zkouskove otazky je vhodne ukazat, ze kodovani ma dve hlavni vetve: kompresni kodovani (nejkratsi kody) a bezpecnostni kodovani (detekce a oprava chyb). Obe vetve vyuzivaji pojmy entropie, redundance a kod. Prakticka poznamka: u zkousky je vhodne v uvodu vysvetlit, ze optimalni kodovani zavisi na cilove aplikaci.

## Informace a sprava informace
Informace je obsah sdeleni nezavisly na konkretnim zapisu. Mera informace se nejcasteji udava v bitech, kde jeden bit odpovida rozhodnuti mezi dvema stejne pravdepodobnymi moznostmi. Sprava informace v praxi znamena zajistit, aby byla informace spravne ziskana, ulozena a prenesena bez ztraty vyznamu. To zahrnuje i rizeni zivotniho cyklu dat.

Sprava informace se promita do navrhu systemu, protoze bez dobre spravy nelze dosahnout spolehliveho kodovani. Napriklad pokud ztracime data uz pri sberu, kompresni kod nepomuze. Prakticka poznamka: zminte, ze sprava informace zahrnuje i rozhodnuti, kde se data ukladaji a jak se zabezpecuji.

## Entropie a redundance
Entropie popisuje prumernou informacni hodnotu zdroje. Pro diskretni zdroj plati H(X) = -sum p(x) log2 p(x). Pokud je rozdeleni rovnomerne, entropie je maximalni. Redundance popisuje nadbytecnost, tedy rozdil mezi maximalni a skutecnou informacni hodnotou. Redundance je uzitecna, protoze umoznuje detekovat chyby.

V praxi entropie ukazuje, jak efektivne lze zdroj komprimovat. Pokud je entropie nizka, lze pouzit kratke kody. Pokud je entropie vysoka, je komprese omezena. Prakticka poznamka: u zkousky je vhodne ukazat jednoduchy priklad, kdy zdroj s prevahou jednoho symbolu ma nizkou entropii.

## Kod, kodove slovo, prefixovy kod
Kod je pravidlo, ktere prirazeni symbolu a posloupnosti symbolu na kodova slova. Kodove slovo je konkretni bitova posloupnost. Prefixovy kod je takovy kod, kde zadne kodove slovo neni prefixem jineho, coz umoznuje jednoznacne dekodovani bez oddelovacu.

Prefixova vlastnost je klicova pro praktickou dekompresi, protoze dekoder muze cist bity zleva doprava a poznat konec slova. Prakticka poznamka: u zkousky vysvetlete, proc je prefixovy kod dulezity pro jednoznacne dekodovani.

## Blokovy kod a jeho role
Blokovy kod mapuje blok symbolu na blok bitu pevne delky. Typickym prikladem jsou linearni kody, kde je blokova delka n a pocet informacnich bitu k. Blokovy kod se snadno analyzuje a implementuje, ale muze byt mene flexibilni nez prefixovy kod.

Blokove kody jsou vhodne pro bezpecnostni kodovani, protoze struktura bloku umoznuje matematicke vlastnosti, jako je vypocet syndromu. Prakticka poznamka: zminte, ze blokovy kod je zaklad pro detekci a opravu chyb.

## Pravdepodobnostni model zdroje a abeceda
Pred navrhem kompresniho kodu je nutne definovat abecedu symbolu a jejich pravdepodobnosti. Pravdepodobnostni model zdroje muze byt ziskan z historickych dat nebo odhadnut z domain knowledge. Pokud model zdroje neodpovida realite, kompresni kod nebude optimalni. Z tohoto duvodu je casto potreba model prubezne aktualizovat.

V praxi se symboly definuji podle kontextu, napriklad znaky v textu, hodnoty pixelu nebo stavove udalosti v logu. Prakticka poznamka: u zkousky je vhodne zminit, ze volba abecedy ovlivnuje jak entropii, tak delku kodu.

## Prefixove stromy a dekodovani
Prefixove kody se casto reprezentuji jako binarni stromy, kde listy odpovidaji symbolum. Dekodovani je pak pruchod stromem podle prijatych bitu. Tento postup je jednoduchy na implementaci a efektivni pro streaming.

Prakticka implementace musi resit i to, jak se strom uklada nebo prenasi. Neni-li strom sdilen mezi kodovac a dekoderem, musi byt ulozen jako metadata. Prakticka poznamka: zminte, ze Huffmanovy kody casto ukladaji strom na zacatku souboru.

## Paritni kontrola a CRC
Nejjednodussi bezpecnostni kod je paritni bit, ktery dokaze detekovat jednu chybu v bloku. Pro silnejsi detekci se pouziva CRC, ktere pracuje s polynomy a dokaze odhalit vice chyb. CRC se casto pouziva v sitovych protokolech, kde je prioritou detekce a opakovani prenosu.

Paritni kontrola je vhodna pro jednoduche aplikace, ale neni dostatecna pro kriticke systemy. Prakticka poznamka: u zkousky je dobre rict, ze CRC je detekcni kod, nikoli opravny.

## Kombinace komprese a korekce
V realnych systemech se komprese a bezpecnostni kodovani kombinuji. Nejprve se data komprimuji, aby se odstranila redundance, a potom se pridava kontrolni redundance pro ochranu proti chybam. Tento postup se nazyva kaskadni kodovani a vyuziva se v telekomunikacich i ulozistich.

Kombinace je nutna, protoze komprese sama o sobe zlepsuje efektivitu, ale zhorsuje odolnost proti chybam. Prakticka poznamka: u zkousky vysvetlete, proc se bezpecnostni kod pridava az po kompresi.

## Volba kodu podle kanalu
Volba kodu zalezi na vlastnostech kanalu a na pozadavcich aplikace. Pro kanaly s nizkou chybovosti staci jednoduchy kod, pro kanaly s vyssim sumem je nutne pouzit silnejsi opravne kody. Dulezita je i latence, protoze slozitejsi kody zvysuji zpozdeni.

V praxi se volba kodu testuje na simulovanem kanalu a porovnava se pomer chyb a propustnost. Prakticka poznamka: u zkousky je vhodne zminit, ze kodovani je kompromis mezi spolehlivosti, latenci a slozitosti.

## Smysl a vyuziti nejkratsich kodu
Nejkratsi kody minimalizuji prumernou delku kodoveho slova. Smysl spociva v tom, ze prenos nebo ulozeni dat je levnejsi. Nejkratsi kody se pouzivaji v kompresi, kde se caste symboly koduji kratsimi slovy. To navazuje na pojmy entropie a pravdepodobnosti.

V praxi je dulezite, aby nejkratsi kod byl zaroven prefixovy, jinak by dekodovani bylo slozite. Prakticka poznamka: ukazte, ze nejkratsi kod je vhodny pro bezztratovou kompresi, ale neresi chyby v kanalu.

## Priklad komprese na malem zdroji
Predstavme si zdroj se tremi symboly A, B, C a pravdepodobnostmi 0.6, 0.3 a 0.1. Nejkratsi kod priradi nejcastejsimu symbolu A kratke slovo, napr. 0, symbolu B slovo 10 a symbolu C slovo 11. Prumerna delka kodu je pak 0.6 * 1 + 0.3 * 2 + 0.1 * 2 = 1.4 bitu na symbol, coz je blizko entropii zdroje.

Tento priklad ukazuje, ze nejkratsi kod je zalozen na pravdepodobnostech, nikoli na poradi symbolu. Pokud by se pravdepodobnosti zmenily, bylo by treba kod prebudovat. Prakticka poznamka: u zkousky se hodi ukazat, jak se zmeni kod, pokud se zmeni pravdepodobnosti.

## Kanonicky Huffman a ukladani kodu
Kanonicky Huffmanovy kod je varianta, ktera zachovava delky kodovych slov, ale priradi je v kanonickem poradi. Vyhodou je jednodussi ulozeni kodu, protoze staci ulozit delky slov a dekoder si zbytek dopocte. To je prakticke ve formatech, kde je treba usetrit misto.

Kanonicky kod se pouziva napr. v kompresi obrazu a textu, kde je ulozeni stromu prilis narocne. Prakticka poznamka: uvedte, ze kanonicky Huffman zjednodusuje implementaci a zrychluje dekodovani.

## Huffmanovo kodovani
Huffmanovo kodovani je metoda pro konstrukci optimalniho prefixoveho kodu. Postup spociva ve spojovani nejmene pravdepodobnych symbolu do stromu a prirazeni bitu podle vetvi. Vysledny kod minimalizuje prumernou delku kodu pro dane pravdepodobnosti.

Huffmanovo kodovani se pouziva v mnoha kompresnich formatech. Jeho vyhodou je optimalita a jednoducha konstrukce. Prakticka poznamka: u zkousky je vhodne ukazat jednoduchy strom a prirazeni kodovych slov.

## Shannon-Fanovo kodovani
Shannon-Fanovo kodovani je historicky starsi metoda. Symboly se seradi podle pravdepodobnosti a rozdeluji se do dvou skupin s co nejvyrovnanejsim souctem. Tato metoda je jednodussi, ale nemusi byt optimalni jako Huffmanovo kodovani.

Shannon-Fanovo kodovani ukazuje, jak lze vytvorit prefixovy kod bez sloziteho stromu. Prakticka poznamka: zduraznete rozdil v optimalite a uvedte, kdy je Huffmanovo kodovani vyhodnejsi.

## Kraft-McMillan a prumerna delka kodu
Prefixove kody musi splnovat Kraft-McMillanovu nerovnost, ktera rika, ze soucet 2^{-l_i} nesmi prekrocit 1. Tato podminka je zaklad pro to, aby kod byl jednoznacne dekodovatelny. V praxi se s ni pracuje pri navrhu stromu kodu a pri odhadu minimalni prumerne delky kodu.

Prumerna delka kodu je soucet pravdepodobnosti a delky kodoveho slova. Huffmanovo kodovani minimalizuje tuto hodnotu. Prakticka poznamka: u zkousky je vhodne vysvetlit, ze nejkratsi kod je ten, ktery se priblizuje entropii zdroje.

## Kodova rychlost a blokova delka
Kodova rychlost vyjadruje pomer informacnich bitu k celkove delce kodu. U blokovych kodu se zapisuje jako k/n. Vyssi kodova rychlost znamena mensi redundanci, ale take mensi schopnost opravovat chyby. V praxi se tedy hleda kompromis mezi spolehlivosti a efektivitou.

Blokova delka ovlivnuje slozitost kodovani i dekodovani. Delsi bloky mohou zlepsit detekci chyb, ale zhorsuji latenci. Prakticka poznamka: uvedte priklad, kdy kratky blokovy kod dava smysl pro real-time prenos.

## Chybovy kanal a strategie kodovani
Prenosovy kanal muze zpusobit chyby typu bit flip nebo ztratu bitu. Strategie kodovani se rozhoduje, zda je lepsi chyby detekovat a znovu poslat data, nebo je rovnou opravovat. Pro real-time komunikaci je casto vyhodnejsi oprava, zatimco pro archivaci muze stacit detekce.

Spravna volba kodu zavisi na vlastnostech kanalu. Pokud je kanal relativne spolehlivy, muze stacit jednodussi kod s nizkou redundanci. Prakticka poznamka: u zkousky je vhodne ukazat, ze kodovani je kompromis mezi spolehlivosti a efektivitou.

## Redundance a propustnost v praxi
Redundance se projevi v propustnosti. Pokud pridame mnoho paritnich bitu, klesa mnozstvi uzitecnych dat, ktera se prenasi za jednotku casu. V praxi se proto pocita s tim, ze kod s vyssi opravnou schopnosti snizi propustnost, ale zvysi spolehlivost.

Pri navrhu systemu se casto stanovuje cilova chybovost a na zaklade toho se zvoli vhodny pomer redundance. Prakticka poznamka: u zkousky lze uvest, ze navrh kodu je ekonomicky kompromis mezi cenou prenosu a cenou chyby.

## Minimalni vzdalenost a geometrija kodu
Minimalni vzdalenost kodu lze interpretovat geometricky jako vzdalenost mezi body v Hammingove prostoru. Kazde kodove slovo predstavuje bod, kolem ktereho se definuje koule s polomerem t. Pokud se koule neprekryvaji, je mozne chyby opravovat. Pokud se prekryvaji, dekoder muze vybrat spatne kodove slovo.

Tato geometricka interpretace pomaha pochopit, proc perfektni kod vyplnuje prostor bez prebytku. V praxi se tato predstava vyuziva pri navrhu kodu, aby se optimalne rozmistily kodove slova. Prakticka poznamka: u zkousky zminte, ze vzdalenost kodu urcuje, jak velke "koule" lze pouzit pro opravu.

## Pametove a vypocetni naklady kodovani
Kodovani ma i prakticke naklady. Kompresni kodovani vyzaduje tabulku kodu, kterou je nutne ulozit, a dekoder musi byt schopen rychle vyhledat kodove slovo. U bezpecnostnich kodu roste narok na vypocet pri kodovani i dekodovani, protoze se pracuje s maticemi a syndromy.

V praxi se volba kodu bere i podle toho, zda system bezi na omezenem hardwaru. Male senzory mohou mit omezenou pamet a vykon, proto se pouzivaji jednodussi kody. Prakticka poznamka: u zkousky zminte, ze implementacni slozitost je stejne dulezita jako teoreticka optimalita.

Prakticky dopad je videt i u ulozeni kodovych tabulek. Pokud se tabulka uklada ke kazdemu souboru, roste velikost metadat. Proto se u nekterych formatu pouzivaji pevne tabulky nebo kanonicke kody. Prakticka poznamka: u zkousky vysvetlete, proc velikost metadat ovlivnuje efektivitu komprese.

U malych vestavenych systemu se casto voli fixni kodove tabulky, aby nebylo nutne skladovat strom. Tento pristup je mene optimalni, ale setri pamet i cas. Prakticka poznamka: u zkousky zminte, ze fixni tabulka je kompromis mezi jednoduchosti a optimalitou.

## Priklad detekce chyby bez opravy
Jednoduchym prikladem detekcniho kodu je paritni kontrola, ktera pouze zjisti, zda doslo k chybe. Pokud se chyba detekuje, data se posilaji znovu. Tento pristup je vhodny, pokud kanal umoznuje opakovani prenosu a latence neni kriticka.

V praxi se detekcni kody pouzivaji ve spojeni s protokoly, ktere umi retransmisi. Prakticka poznamka: u zkousky je vhodne zminit rozdil mezi detekci a opravou a kdy se ktera strategie pouziva.

Nevyhodou retransmise je, ze zvysuje zatez kanalu, zejmena pri vysokem poctu chyb. Proto se volba mezi detekci a opravou musi ridit realnou chybovosti a pozadovanou latenci. Prakticka poznamka: u zkousky zminte, ze retransmise je vhodna hlavne tam, kde neni casovy tlak.
V praxi se retransmise kombinuje s casovymi limity, aby se zabranilo nekonecnemu cekani na spravne slovo.
Takova opatreni se pouzivaji v protokolech, kde je prenos drahy a je nutne drzet pevnou latenci.
Z toho vyplyva, ze volba kodu je i otazkou provozni politiky.

## Porovnani s bezpecnostnimi kody
Kompresni kody, jako Huffmanovo kodovani, snizuji redundanci. Bezpecnostni kody naopak redundanci zvysuji, aby bylo mozne detekovat a opravovat chyby. Linearni kody a Hammingovy kody jsou typicke priklady bezpecnostnich kodu.

Smysl bezpecnostnich kodu je v tom, ze prenosovy kanal je nespolehlivy. Redundance je tedy cena za spolehlivost. Prakticka poznamka: u zkousky je dobre vysvetlit, ze komprese a bezpecnostni kodovani maji opacny cil, ale mohou se kombinovat.

## Linearni kody a jejich vlastnosti
Linearni kod je mnozina kodovych slov, ktera je uzavrena na soucet modulo 2. Z toho plyne, ze kombinace dvou kodovych slov opet vytvori kodove slovo. Vlastnosti kodu se popisuji parametry n, k a d. Tato struktura umoznuje efektivni analyzu.

Linearni kody se casto vyuzivaji pro detekci chyb, protoze maji jednoduche matematicke vlastnosti. Prakticka poznamka: uvedte, ze linearni kody jsou zakladem pro Hammingovy kody.

## Generujici matice a systematicky kod
Generujici matice G popisuje, jak se z k informacnich bitu vytvori kodove slovo delky n. Pokud je kod systematicky, informacni bity jsou primo obsazeny v kodovem slovu a zbytek tvori paritni bity. Systematicky kod je jednodussi pro interpretaci.

V praxi je generujici matice zaklad pro kodovani, zatimco kontrolni matice se pouziva pro dekodovani. Prakticka poznamka: na zkousce uvest vztah medzi G a H pomaha ukazat pochopeni.

## Kontrolni matice a syndrom
Kontrolni matice H slouzi k detekci chyb. Pro prijate slovo v se spocita syndrom s = H * v^T. Pokud je syndrom nulovy, slovo je pravdepodobne bez chyby. Pokud je nenulovy, urcuje pozici chyby v jednoduchych kodech.

Syndrom je prakticky nastroj, protoze dekoder muze rychle rozhodnout o oprave. Prakticka poznamka: uvedte, ze syndrom neodhali vsechny chyby, pokud je minimalni vzdalenost mala.

## Hammingova vzdalenost a minimalni vzdalenost
Hammingova vzdalenost je pocet pozic, ve kterych se dve kodova slova lisi. Minimalni vzdalenost kodu dmin urcuje, kolik chyb lze detekovat a opravovat. Plati, ze detekce t chyb vyzaduje dmin >= t+1 a oprava t chyb vyzaduje dmin >= 2t+1.

Tento vztah je klicovy pro navrh kodu. Prakticka poznamka: u zkousky je vhodne uvest jednoduchy priklad s dmin = 3 a vysvetlit, ze umoznuje opravu jedne chyby.

## Perfektni kod a informacni pomer kodu
Perfektni kod je takovy kod, ktery vyuziva kodovy prostor tak, ze kazde mozne prijate slovo spada do jedne koule s polomerem t. To znamena, ze kod je optimalni vzhledem k oprave chyb. Informacni pomer kodu k/n udava, kolik uzitecne informace se prenasi oproti celkove delce.

Perfektni kod je spis teoreticky ideal, ale Hammingovy kody se mu v nekterych pripadech blizi. Prakticka poznamka: uvedte, ze vyssi informacni pomer znamena mensi redundanci.

## Hammingovy kody
Hammingovy kody jsou linearni kody, ktere umoznuji opravu jedne chyby v kodovem slovu. Typickym prikladem je (7,4) kod, kde jsou 4 informacni bity a 3 paritni bity. Dalsim prikladem je (15,11) kod. Hammingovy kody jsou systematicke a maji minimalni vzdalenost 3.

Hammingovy kody jsou pouzitelne v praxi, protoze maji jednoduchy dekoder zalozeny na syndromu. Prakticka poznamka: u zkousky je vhodne popsat, jak se urci pozice chyby z bitu syndromu.

## Prakticky postup dekodovani Hammingova kodu
Pri dekodovani Hammingova kodu se nejprve spocita syndrom z prijateho slova. Syndrom odpovida binarnimu indexu chybneho bitu. Pokud je syndrom nulovy, slovo se povazuje za spravne. Pokud je nenulovy, dekoder provede preklopeni odpovidajiciho bitu a ziska opraveny kod.

V praxi je tento postup velmi rychly, protoze vyzaduje jen par XOR operaci. Dekodovani lze snadno implementovat v hardwaru i v softwaru. Prakticka poznamka: na zkousce je vhodne ukazat, jak syndrom ukazuje pozici chyby v kodu (7,4).

## Odolnost kodu a volba parametru
Volba parametru kodu je kompromis mezi redundanci a spolehlivosti. Pokud zvysime minimalni vzdalenost dmin, roste schopnost opravovat chyby, ale klesa informacni pomer kodu. V praxi se parametry voli podle toho, jak casto dochazi k chybam a jak vysoka je cena preneseneho bitu.

Odolnost kodu lze zlepsit zvysenim bloku, ale tim roste latence. Prakticka poznamka: u zkousky zminte, ze volba parametru se obvykle opira o analyzu kanalu a pozadavku aplikace.

## Vyhody Hammingovych kodu oproti jinym linearni kodum
Vyhody Hammingovych kodu spocivaji v jednoduchosti a dobrem informacnim pomeru. Pro male bloky nabizeji efektivni opravu jedne chyby bez velke redundance. Oproti slozitejsim kodum jsou snadno implementovatelne v hardwaru.

Jejich omezenim je, ze neopravuji vice chyb najednou, ale pro mnohe aplikace je to dostatecne. Prakticka poznamka: uvedte, ze Hammingovy kody jsou vhodne pro pameti a jednoduche komunikacni kanaly.

## Priklad Hammingova kodu na bitove urovni
U Hammingova kodu (7,4) se k ctyrem informacnim bitum pridaji tri paritni bity. Paritni bity kontroluji ruzne kombinace pozic, aby bylo mozne urcit chybu. Pokud prijde slovo s chybou, syndrom ukaze index bitu, ktery se ma opravit. Tento priklad je vhodny pro demonstraci principu na tabulce.

V praxi je tento postup velmi prehledny, protoze lze jednoduse ukazat, ktere bity parita hlida. Prakticka poznamka: u zkousky se hodi ukazat, jak paritni bity pokryvaji pozice 1,2,4 podle binarniho indexu.

## Implementace linearniho kodu v praxi
Implementace linearniho kodu v praxi vyzaduje efektivni praci s maticemi. V softwaru se pouzivaji bitove operace, v hardwaru se realizuji XOR brany. Dulezite je zvolit takovou reprezentaci, aby kodovani bylo rychle i pri dlouhych blocich.

Pro jednoduchost se casto pouzivaji systematicke kody, protoze informacni bity jsou viditelne. Prakticka poznamka: zminte, ze implementace linearniho kodu je primy prepis matematicke definice do bitovych operaci.

## Odhad chybovosti a empiricke testy
Pri navrhu kodu se casto dela simulace chyboveho kanalu. Odhad chybovosti ukazuje, kolik chyb zustane po aplikaci kodu. Tyto testy se provadeji na velkem vzorku dat a porovnava se pomer chyb pred a po kodovani.

Empiricke testy jsou dulezite, protoze realny kanal se muze chovat jinak nez model. Prakticka poznamka: u zkousky zminte, ze overeni kodu v simulaci pomaha pri volbe parametru.

## Prakticke aplikace kodovani
Kodovani informace se pouziva v kompresnich formatech, v datovych ulozistich a v telekomunikacnich kanalech. Huffmanovo kodovani najdeme v kompresi obrazu, zatimco Hammingovy kody se pouzivaji v pametech a v jednoduchych prenosovych systemech. Kombinace komprese a bezpecnostniho kodu je bezna ve skutecnych systemech.

Znalost kodovani je tedy zakladni pro navrh spolehlive komunikace. Prakticka poznamka: u zkousky je vhodne uvest jednu aplikaci komprese a jednu aplikaci detekce chyb.

## Shrnuti
Tema informace a jeji kodovani propojuje teorii entropie, nejkratsich kodu a bezpecnostnich kodu. Huffmanovo kodovani a Shannon-Fanovo kodovani ukazuji, jak minimalizovat prumernou delku kodu. Linearni kody a Hammingovy kody ukazuji, jak pridat redundanci pro detekci a opravu chyb. Vysledkem je schopnost navrhovat efektivni a spolehlive systemy.

Prakticka poznamka: v zaveru je dobre ukazat, ze obe vetve kodovani se doplnuji a v praxi se casto kombinuji.

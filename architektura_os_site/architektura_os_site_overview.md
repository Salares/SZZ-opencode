# Architektura operacnich systemu a pocitacovych siti

## Uvod do architektury operacnich systemu
Operacni system je vrstva mezi hardwarem a aplikacemi, ktera spravuje zdroje a poskytuje standardizovane sluzby. Architektura OS urcuje, jak jsou tyto sluzby implementovany a jak se system chova v ruznych situacich. Dulezite je, ze OS musi resit soubezny pristup k procesoru, pameti, souborum a sitim. Architektura tak zahrnuje kernel, user space, system call rozhrani a ovladace. Soucasti architektury je i to, jak OS komunikuje s pocitacovou siti, protoze dnesni systemy jsou z principu propojene. Spravna architektura je kompromisem mezi vykonem, bezpecnosti a modularitou. Prakticka poznamka: U zkousky zmin, ze OS je spravce zdroju a poskytovatel sluzeb.

## Typy operacnich systemu
Operacni systemy lze klasifikovat podle pouziti a vlastnosti. Jednoucelove OS jsou urcene pro jednoduché ulohy, zatimco viceucelove OS podporuji vice uzivatelu a procesy. Batch systemy zpracovavaji ulohy davkove bez interakce, time-sharing OS poskytuje interaktivni prostredi s rychlym prepinanim uloh. Real-time OS garantuje casove odezvy a pouziva se v prumyslu a embedded zarizenich. Dalsi kategorie jsou serverove OS optimalizovane pro dostupnost, mobilni OS pro energetickou efektivitu a distribuovane OS pro koordinaci vice uzlu. Kazdy typ OS klade jine naroky na architekturu. Prakticka poznamka: Uved, ze real-time OS preferuje predviditelnost pred maximalnim vykonem.

## Vazba operacnich systemu na pocitacove site
Moderni operacni systemy jsou pevne spojeny se sitemi. Sitove sluzby jako DNS, DHCP, SSH nebo SMB jsou soucasti OS nebo jeho standardnich baliku. OS poskytuje sitove API (sockets), aby aplikace mohly komunikovat. Serverove OS jsou optimalizovane pro sitovou propustnost, paralelni spojeni a bezpecnost. Klientske OS naopak resi snadnou konfiguraci a bezpecne pripojeni. Vazba na site ovlivnuje i spravu uzivatelu, autentizaci a sdileni souboru. Bez sitove podpory by moderni OS nemohl fungovat v enterprise prostredi. Prakticka poznamka: Zmin, ze OS poskytuje abstrakci siti pres socket rozhrani.

## Hierarchicka struktura OS
OS je obvykle rozdelen na vrstvy. Na spodu je hardware, nad nim kernel, ktery spravuje procesy, pamet a IO. Nad kernelem je system call rozhrani, ktere slouzi jako API pro aplikace. User space obsahuje aplikace, shell, utility a knihovny. Tato hierarchie oddeluje privilegovany kod od uzivatelskeho, aby se zajistila bezpecnost. V modernich OS se casto pouziva i HAL (hardware abstraction layer), ktery poskytuje jednotne rozhrani pro ruzne platformy. Hierarchicka struktura pomaha s modularitou, ale muze mit rezii. Prakticka poznamka: Uved, ze oddeleni kernel a user space chrani system pred chybami aplikaci.

## Monoliticky kernel a mikrokernel
Monoliticky kernel obsahuje vetsinu sluzeb OS v jadre, jako jsou ovladace, souborove systemy a planovac. To prinasi vysoky vykon, ale zmensuje izolaci chyb. Mikrokernel naopak presouva mnohe sluzby do user space a kernel nechava minimalni (planovac, IPC, pamet). To zlepsuje izolaci a modularitu, ale muze snizit vykon kvuli castemu prepinani. V praxi Linux pouziva monoliticky kernel, zatimco napr. Minix nebo QNX pouzivaji mikrokernel. Hybridni pristup kombinuje oba sveta. Prakticka poznamka: Zmin, ze monoliticky kernel je rychly, ale mene izolovany.

## System calls a API
System call je mechanizmus, kterym aplikace pozada kernel o sluzbu. Typicke system calls jsou open, read, write, fork, exec nebo socket. System call predstavuje hranici mezi user space a kernel space. Tato hranice je dulezita pro bezpecnost, protoze kernel kontroluje, zda ma proces pravo na pozadovanou operaci. V praxi jsou system calls zabaleny do knihoven (napr. libc), aby byly snadneji pouzitelne. Pochopeni system calls je dulezite pro ladeni a optimalizaci, protoze ukazuji, kdy aplikace vstupuje do kernelu. Prakticka poznamka: Uved, ze kazdy system call znamena prechod do privilegovaneho rezimu.

## Sprava procesu jako jadro OS
Proces je spusteny program s vlastnim adresnim prostorem a zdroji. OS musi procesy vytvaret, planovat, prepinat a ukoncovat. Kazdy proces ma PCB (process control block), kde jsou ulozeny informace o stavu, registrech a prioritach. Sprava procesu je klicova pro multitasking, protoze OS musi rozhodnout, ktery proces dostane CPU. Scheduler pouziva algoritmy jako round-robin, priority scheduling nebo multilevel queue. Zpusob spravy procesu ovlivnuje odezvu systemu i throughput. Prakticka poznamka: Uved, ze PCB uklada kontext procesu pro prepinani.

## Planovani v real-time a time-sharing
Planovani v real-time OS ma jiny cil nez v beznem time-sharing systemu. Real-time OS musi garantovat, ze ulohy splni deadline, proto pouziva algoritmy jako rate monotonic nebo earliest deadline first. Time-sharing OS naopak optimalizuje pro spravedlivost a odezvu uzivatele. To vede k pouziti time slice a dynamickych priorit. Rozdil v planovani ovlivnuje architekturu kernelu a moznost preemptivniho prepinani. V real-time systemech je dulezite minimalizovat jitter a latenci planovace. Prakticka poznamka: Uved, ze real-time planovani preferuje predviditelnost pred maximalnim vyuzitim CPU.

## Multitasking a planovani
Multitasking znamena, ze OS rychle prepiná mezi procesy a vytvari dojem paralelniho behu. Prepinani se provadi ulozenim kontextu aktualniho procesu a nactenim kontextu noveho. Casove kvantum urcuje, jak dlouho proces bezi. Kratke kvantum zlepsuje odezvu, ale zvysuje rezii. Planovaci algoritmus rozhoduje, kteremu procesu prideli CPU, a musi vyvazit spravedlnost a vykon. V realnych OS se pouzivaji slozite politiky, ktere zohlednuji prioritu a interaktivitu. Prakticka poznamka: Zmin, ze prepinani kontextu je draha operace.

## Vlakna a multithreading
Vlakno (thread) je lehci jednotka vykonavani uvnitr procesu. Sdili adresni prostor a zdroje procesu, ale ma vlastni zasobnik a registry. Multithreading umoznuje paralelni beh uvnitr jedne aplikace, zlepsuje odezvu a vyuziti vicejader. Nevýhodou je potreba synchronizace, aby nedochazelo k race conditions. OS musi planovat vlakna podobne jako procesy, ale prepinani vlaken je levnejsi. V praxi se pouzivaji vlakna pro IO operace, GUI nebo paralelni vypocty. Prakticka poznamka: Uved, ze vlakna sdili pamet, proto vyzaduji synchronizaci.

## Synchronizace a konkurence
Multithreading prinasi problemy s konkurenci, jako jsou deadlock, starvation nebo race condition. OS poskytuje synchronizacni primitiva jako mutexy, semafory, monitory a condition variables. Spravne pouziti synchronizace je klicove pro spravne chovani aplikace. Prilis mnoho zamku muze snizit vykon, prilis malo vede k chybam. V praxi se casto pouziva lock-free struktury nebo message passing, aby se snizila blokace. Sprava konkurence je dulezita soucast architektury OS i aplikaci. Prakticka poznamka: Uved, ze deadlock vznikne, kdyz vlakna cekaji cyklicky na zamek.

## Sprava pameti jako zaklad vykonu
OS musi spravovat pamet, aby procesy mohly efektivne pracovat. Zpusoby alokace zahrnuji souvislou alokaci, segmentaci a strankovani. Souvisla alokace je jednoducha, ale vede k fragmentaci. Segmentace rozdeluje pamet podle logickych casti, ale komplikuje spravu. Strankovani (paging) rozdeluje pamet na pevne bloky (pages) a eliminuje externi fragmentaci. Virtualni pamet umoznuje, aby procesy videly souvisly adresni prostor, i kdyz fyzicka pamet je omezená. Tato abstrakce je klicova pro moderni OS. Prakticka poznamka: Zmin, ze paging je standardni mechanismus v modernich OS.

## IO subsystem a ovladace
Vedle CPU a pameti musi OS spravovat vstupne-vystupni operace. IO subsystem resi komunikaci s disky, sitovymi kartami, klavesnicemi i tiskarnami. Ovladace (drivers) jsou specializovane moduly, ktere prekladaji obecne pozadavky OS na konkretni prikazy hardwaru. IO operace mohou byt blokujici nebo neblokujici, OS proto pouziva bufferovani a interrupty. Dulezita je i sprava front IO pozadavku, protoze diskove a sitove operace jsou pomale. Spravna architektura IO subsystému je klicova pro vykon. Prakticka poznamka: Uved, ze ovladace bezí v kernelu a jsou citlivym bodem stability.

## Virtualni pamet a preklad adres
Virtualni pamet poskytuje kazdemu procesu vlastni adresni prostor. Preklad virtualni adresy na fyzickou provadi MMU pomocí page tables. TLB (translation lookaside buffer) zrychluje tento preklad. Pokud stranka neni v pameti, nastane page fault a OS ji nacte z disku (swap). Tento mechanismus umoznuje spoustet programy vetsi nez fyzicka pamet, ale za cenu latence. Virtualni pamet take zlepsuje izolaci procesu, protoze proces nemuze pristupovat k pameti jineho procesu. Prakticka poznamka: Uved, ze page fault je normalni, ale prilis casta vede k thrashingu.

## Struktura adresniho prostoru procesu
Adresni prostor procesu se obvykle deli na segment kodu (text), segment dat, heap a stack. Segment kodu obsahuje spustitelny program, segment dat obsahuje globalni a staticke promenne. Heap slouzi pro dynamickou alokaci, zatimco stack pro volani funkci a lokalni promenne. Stack roste smerem dolu, heap smerem nahoru, a mezi nimi je volny prostor. OS musi zajistit, aby se heap a stack nesrazily. Struktura adresniho prostoru ovlivnuje, jak se program chova a kde jsou umisteny dynamicke promenne. Prakticka poznamka: Uved, ze lokalni promenne jsou na stacku, dynamicke na heapu.

## Dynamicke promenne a jejich zivotni cyklus
Dynamicke promenne se alokuji na heapu pomoci malloc/new a uvolnuji pomocí free/delete. Zivotnost je ridena programem, na rozdil od lokalnich promennych na stacku, ktere zanika pri opusteni funkce. Pokud program neodstrani dynamicky alokovanou pamet, dojde k memory leak. V jazycich s garbage collectorem se uvolnovani provadi automaticky, ale stale je nutne dbat na reference. Dynamicke promenne jsou uzitecne pro struktury s dlouhou zivotnosti nebo neznámou velikosti. Prakticka poznamka: Uved, ze spatna sprava heapu je castou pricinou padu programu.

## Ochrana pameti a izolace
OS musi chranit pamet procesu pred neautorizovanym pristupem. To se resi kombinaci virtualni pameti a privilege levels. Procesy v user space nemaji pristup k pameti kernelu. Poruseni ochrany se projevi jako segmentation fault. Ochrana pameti je klicova pro bezpecnost, protoze zabranuje aplikacim ovlivnit jine procesy. V praxi to znamena, ze chyby jedne aplikace by nemely zpusobit pád celeho OS. Prakticka poznamka: Zmin, ze izolace procesu je duvod, proc aplikace nemuze primo cist pamet jine aplikace.

## Souborove systemy jako sprava dat
Souborovy system urcuje, jak jsou data ulozena na disku a jak se k nim pristupuje. Klíčove pojmy jsou soubor, adresar, metadata a prava. OS poskytuje abstrakci souboru, aby aplikace nemusely resit fyzickou strukturu disku. Souborove systemy museji resit rychly pristup, spolehlivost a obnovu po padu. K tomu slouzi journaling, ktery zaznamenava zmeny pred jejich potvrzenim. Souborove systemy jsou soucasti kernelu a ovlivnuji vykon celeho systemu. Prakticka poznamka: Uved, ze souborovy system je abstrakce nad bloky disku.

## Cache a vykon souboroveho systemu
Souborove systemy se opiraji o cache, aby zrychlily pristup k datům. OS drzi cast dat v RAM, aby se minimalizovalo cteni z disku. To zrychluje opakovane pristupy, ale vyzaduje spravny algoritmus vyrazovani (napr. LRU). Cache musi byt konzistentni s diskem, proto se pouziva write-back nebo write-through strategie. Write-back zlepsuje vykon, ale hrozi ztrata dat pri vypadku, proto se kombinuje s journalingem. Spravna konfigurace cache ovlivnuje vykon databazi a souborovych serveru. Prakticka poznamka: Zmin, ze velka cache neznamena automaticky rychlejsi system, pokud je spatne nastavena.

## Virtualizace a kontejnery
Virtualizace je dalsi vrstva v architekture OS, ktera umoznuje provozovat vice systemu na jednom hardwaru. Hypervisor spravuje virtualni stroje a izoluje jejich zdroje. Vedle toho existuji kontejnery, ktere sdili kernel, ale izolují user space. Virtualizace ovlivnuje spravu procesu, pameti i IO, protoze pridava dalši vrstvu abstrakce. V praxi se virtualizace pouziva v cloudovych prostredich pro konsolidaci serveru, zatimco kontejnery jsou oblibene pro rychle nasazeni aplikaci. Prakticka poznamka: Uved, ze kontejnery sdili kernel, proto jsou lehci nez virtualni stroje.

## Sprava uzivatelu a autentizace
OS musi spravovat uzivatele a jejich prava, aby zajistil bezpecnost. Uzivatel je identifikovan loginem a ma prirazene skupiny. Prava urcuji, kdo muze cist, zapisovat a spoustet soubory. Autentizace muze byt lokalni (hesla) nebo centralizovana (LDAP, Active Directory). Sprava uzivatelu je dulezita i pro audit a sledovani aktivit. V praxi systemy pouzivaji sudo nebo UAC pro docasne zvyseni prav. Spravne nastaveni prav je zakladni bezpecnostni mechanizmus. Prakticka poznamka: Zmin, ze bez spravy uzivatelu by kazdy proces mel plna prava.

## Monitoring a logovani
OS poskytuje mechanizmy pro sledovani stavu systemu, jako jsou logy, metriky a alerty. Logy zaznamenavaji chyby, prihlášeni a systemove udalosti. Metriky zahrnuji vyuziti CPU, pameti a diskoveho IO. Monitoring je kriticky pro serverove OS, kde je potreba rychle odhalit problemy. V praxi se pouzivaji centralizovane logovaci systemy a observability nastroje. Monitoring pomaha pri ladeni vykonu i bezpecnostnich incidentu. Prakticka poznamka: Uved, ze bez logu je diagnostika padu OS velmi obtizna.

## Sitovy stack v operacnim systemu
OS implementuje sitovy stack, ktery zahrnuje TCP/IP protokoly, spravu socketu a ovladace sitovych karet. Sitovy stack je soucasti kernelu a musi byt optimalizovan pro propustnost i latenci. Zpracovava prichozí pakety, mapuje je na sockety a predava aplikacim. OS take resi fronty, bufferování a ochranu proti zahlceni. Sitovy stack je dulezity pro serverove OS, kde se zpracovavaji tisice spojeni. Pochopeni stacku pomaha pri ladeni problemu, jako jsou ztraty paketu nebo pomale spojeni. Prakticka poznamka: Uved, ze sitovy stack je most mezi aplikacemi a sitovou kartou.

## Energeticka sprava a vykon
Moderni OS musi resit energetickou efektivitu, zejmena u mobilnich a notebooku. Energeticka sprava zahrnuje uspavani jader, snizeni frekvence CPU (DVFS) a vypinani neaktivnich zarizeni. OS musi vyvazit vykon a spotrebu, aby prodlouzil vydrz baterie. Na serverech se naopak casto preferuje maximalni vykon. Energeticka politika je tedy zavisla na typu OS. V praxi je dulezite, ze energeticke stavy mohou ovlivnit latenci, proto real-time systemy casto omezuji uspavani. Prakticka poznamka: Zmin, ze uspavani CPU muze zvysit latenci probuzeni.

## Aktualizace a sprava zranitelnosti
OS potrebuje pravidelne aktualizace, aby opravoval chyby a bezpecnostni zranitelnosti. Aktualizace mohou zahrnovat kernel, ovladace i systemove knihovny. Sprava aktualizaci je kriticka v serverovych systemech, kde je potreba minimalizovat downtime. Proto se pouzivaji mechanizmy jako live patching nebo rolling updates. Bezpecnostni aktualizace jsou spojeny s architekturou, protoze slabina v kernelu muze ohrozit cely system. Prakticka poznamka: Uved, ze odkladani aktualizaci zvyšuje riziko zneuziti zranitelnosti.

## Zalohovani a obnova dat
Zalohovani je dulezita soucast spravy systemu, protoze chrani pred ztratou dat. OS poskytuje nastroje pro snapshoty, inkrementalni zalohy a obnovu. Souborove systemy jako Btrfs nebo ZFS nabizeji snapshoty na urovni systemu. V praxi se zalohy kombinuji s off-site ulozistemi a testovanim obnovy. Architektura OS musi podporovat konzistentni zalohy, zejmena u databazi a virtualnich stroju. Prakticka poznamka: Zmin, ze zalohy jsou uzitecne pouze tehdy, pokud je lze obnovit.

## Sitove souborove systemy
V podnikove praxi se casto pouzivaji sitove souborove systemy, ktere umoznuji sdilet data mezi uzly. Prikladem je NFS v Unix svetu nebo SMB/CIFS ve Windows prostredi. Sitove souborove systemy prinaseji dalsi vrstvu abstrakce a vyzaduji synchronizaci, cache a spravu prav napric siti. Latence site ovlivnuje vykon, proto se pouzivaji mechanismy jako client-side cache. OS musi resit, jak se chovat pri vypadku spojeni a jak zarucit konzistenci dat. Sitove FS tak propojuje architekturu OS s architekturou pocitacovych siti. Prakticka poznamka: Uved, ze sitovy souborovy system zavisi na spolehlivosti site.

## Uctovani zdroju a kvoty
OS musi sledovat spotrebu zdroju, aby mohl udrzet spravedlivy provoz. Kvoty na disk brani jednomu uzivateli zaplnit cele uloziste. Uctovani CPU casu pomaha pri sprave serveru a u cloudu. OS tak vede statistiky o procesech, pameti a IO. Tyto informace se pouzivaji pro monitoring i pro fakturaci. V praxi se kvoty nastavují na oddily nebo uzivatele a jsou dulezite v sdilenych prostredich. Uctovani zdroju je tedy soucast architektury OS, i kdyz neni videt na prvni pohled. Prakticka poznamka: Zmin, ze kvoty pomahaji udrzet system stabilni v multiuživatelskem prostredi.

## Distribuovane a clusterove systemy
Nektere operacni systemy nebo jejich rozsireni jsou navrzeny pro provoz v clusteru. To znamena, ze OS musi spolupracovat napric uzly, sdilet uloziste a koordinovat procesy. Prikladem jsou clusterove souborove systemy nebo load balancery, ktere rozdeluji zatez. Distribuovane systemy kladou naroky na sitovou komunikaci, synchronizaci casu a spravu selhani uzlu. OS musi poskytovat nastroje pro failover a replikaci. V praxi se setkame s tim, ze clusterove funkce jsou casto realizovany na urovni middleware, ale OS musi poskytnout spolehlive zaklady. Prakticka poznamka: Uved, ze clusterove systemy kladou dulezitost na dostupnost a redundanci.

## Boot proces a inicializace OS
Pri startu pocitace prechazi rizeni z firmware (BIOS/UEFI) na zavadac a nasledne na kernel. Kernel inicializuje ovladace, pamet a planovac a spousti init system nebo service manager (napr. systemd ve Linuxu). Inicializace zahrnuje nacteni souboroveho systemu, nastaveni sitovych sluzeb a spušteni základnich daemonu. Boot proces je dulezity pro stabilitu, protoze chyby v ovladacich nebo konfiguraci mohou system zastavit pred plnym startem. V praxi je boot sekvence i bezpecnostni bod, kde se resi zabezpecene bootovani a overeni integrity. Prakticka poznamka: Zmin, ze init system urcuje poradi sluzeb pri startu.

## Souborove systemy ve Windows
Windows historicky pouzival FAT, ale moderni systemy pouzivaji NTFS. NTFS podporuje prava (ACL), journaling a velke soubory. FAT32 je jednodussi a kompatibilni, ale ma omezeni velikosti souboru. NTFS navic podporuje funkce jako komprese a sifrovani. Windows OS je navrzen tak, aby byl uzivatelsky prijatelny, ale souborovy system je robustni a vhodny pro serverove scenare. Prakticka poznamka: Uved, ze NTFS je standardni souborovy system pro moderni Windows.

## Souborove systemy v Linuxu
Linux podporuje mnoho souborovych systemu, nejbeznejsi je ext4. Ext4 podporuje journaling, velke soubory a efektivni spravu inodu. Další systemy jako XFS jsou optimalizovane pro velke soubory, Btrfs poskytuje snapshoty a kontrolu integrity. Linux oddeluje metadata do inodu, ktere drzi informace o souborech a ukazatele na data bloky. Linuxovy pristup je flexibilni a umoznuje volbu podle potreby. Prakticka poznamka: Uved, ze inode neobsahuje jmeno souboru, to je v adresari.

## Porovnani Windows a Linux souborovych systemu
NTFS a ext4 se lisí v detailu, ale oba podporuji prava a journaling. NTFS ma propracovane ACL a integraci s Windows security, ext4 ma jednoduchsi model prav a vlastnictvi. Linuxove systemy casto nabizeji vice volby, zatimco Windows se drzi jednoho standardu. V praxi se rozhoduje podle kompatibility a spravy. Z hlediska uzivatele jsou rozdily skryte, ale pro administratory jsou dulezite. Prakticka poznamka: Uved, ze volba souboroveho systemu ovlivnuje obnovu po padu.

## Sprava zdroju a bezpecnost
Architektura OS zahrnuje i spravu uzivatelu, prav a bezpecnostni politiku. OS musí kontrolovat pristup k souborum, zarizenim a sitim. Bezpecnost se resi pres ACL, uzivatelske skupiny a privilegia. Sitove sluzby vyzaduji autentizaci a logovani. V praxi je bezpecnost spojena s architekturou, protoze urcuje, kde jsou hranice mezi privilegovanymi a neprivilegovanymi castmi. Prakticka poznamka: Zmin, ze bezpecnostni model OS chrani system pred chybami uzivatelu i aplikaci.

## Shrnutí architektury OS a siti
Architektura operacnich systemu zahrnuje typy OS, jejich vazbu na site, hierarchickou strukturu a spravu procesu, pameti a souboru. Multitasking a multithreading umoznuji soubezny beh, ale vyzaduji synchronizaci. Sprava pameti resi alokaci, paging a virtualni pamet, pricemz dynamicke promenne se ukladaji na heap. Souborove systemy jako NTFS a ext4 zajištuji spolehlive ulozeni dat. OS je tak komplexni system, ktery musi vyvazit vykon, bezpecnost a stabilitu. Znalost architektury pomaha pri sprave serveru, ladeni problemu i pri navrhu aplikaci. V praxi to znamena lepsi rozhodovani o konfiguraci a planovani kapacit. Spravne zvolene nastaveni snižuje riziko vypadku a zrychluje obnovu. Je to klicove. Prakticka poznamka: Uzavri tema tim, ze architektura OS urcuje, jak spolehlivy a vykonny system je.

# Navrh site a TCP/IP vrstva

## Uvod a zadani
Zadani je navrhnout malou LAN se 6 pocitaci a pripojit ji k internetu. To znamena vytvorit adresni plan, rozhodnout o linkove a fyzicke vrstve, zvolit protokoly a popsat zakladni zabezpeceni. V malem prostredi se typicky pouziva kombinace routeru, switche a pripadne bezdratoveho pristupoveho bodu. Prakticka poznamka: U zkousky popisuj krok za krokem od adresace po zabezpeceni.

## Adresni plan IPv4
Pro 6 hostu potrebujeme alespon 6 adres plus adresu brany a rezervu. Minimalni sit, ktera to pokryje, je /28 (16 adres, 14 pouzitelnych). Vhodny priklad je 192.168.10.0/28, kde 192.168.10.1 je default gateway a 192.168.10.2-192.168.10.7 jsou hosti. /29 by poskytlo jen 6 pouzitelnych adres, ale neobsahuje rezervu pro branu a dalsi sluzby. Prakticka poznamka: Uved, ze IPv4 prostor je omezeny a proto se pouziva NAT.

## IPv4 vs IPv6 adresace
IPv4 ma 32 bitu a zapisuje se teckovanou desitkovou notaci. Kvuli omezenemu prostoru se pouziva NAT a privatni rozsahy. IPv6 ma 128 bitu, zapisuje se hexadecimalne, podporuje autokonfiguraci (SLAAC) a nema broadcast, misto toho pouziva multicast. IPv6 zjednodusuje adresaci, ale v praxi se casto pouziva dual stack, kdy oba protokoly bezi paralelne. Prakticka poznamka: Zmin, ze IPv6 resi nedostatek adres.

## Struktura IPv4 a IPv6 paketu
IPv4 hlavicka ma minimalne 20 bajtu a obsahuje checksum, identifikator a pole pro fragmentaci. IPv6 hlavicka ma 40 bajtu, je jednodussi, nema checksum a fragmentace se provadi jen na koncovych uzlech. IPv6 pouziva extension headers pro pokrocile funkce. Fragmentace v IPv4 muze nastat na routerech, zatimco IPv6 vyzaduje, aby koncovy host poslal spravne velke pakety. Prakticka poznamka: Uved, ze IPv6 ma jednodussi hlavicku a rychlejsi zpracovani.

## Dual stack a fragmentace
Dual stack znamena, ze zarizeni podporuje IPv4 i IPv6 soucasne. To je dnes bezny pristup pri prechodu na IPv6. Fragmentace je proces deleni velkych IP paketu; u IPv4 ji mohou delat routery, u IPv6 pouze odesilatel. V praxi to znamena, ze IPv6 je citlivejsi na spravne nastaveni MTU a pouziva Path MTU Discovery. Prakticka poznamka: Zmin, ze IPv6 zjednodusuje routing na ukor koncovych hostu.

## Linkova vrstva
Na linkove vrstve se rozhoduje mezi Ethernetem (IEEE 802.3) a bezdratovou WLAN (IEEE 802.11). Ethernet je stabilni, rychly a spolehlivy, vhodny pro stacionarni hosty. WLAN je flexibilni a umoznuje mobilitu, ale sdili medium a je citlivejsi na ruseni. Pro malou LAN se casto pouziva kombinace: switch pro drat a access point pro bezdrat. Prakticka poznamka: Uved, ze Ethernet ma full duplex a WLAN sdilene medium.

## Fyzicka vrstva a prenosova media
Nejbeznejsi je kroucena dvojlinka (Cat5e/Cat6), ktera je levna a podporuje do 1 Gbps na 100 m. Pro delsi vzdalenosti se pouziva opticke vlakno, ktere ma nizsi utlum a vysokou odolnost proti ruseni. Bezdratove prenosy vyuzivaji radiove pasmo 2.4 GHz a 5 GHz. Pro malou kancelar je nejpraktictejsi kroucena dvojlinka a pripadne WLAN. Prakticka poznamka: Zmin, ze optika je vhodna pro pateřni spoje.

## Zabezpeceni a dostupnost
Zakladni zabezpeceni male site zahrnuje router s NAT, stavovy firewall a pravidla pro pristup. NAT skryva vnitrni adresy a omezuje dosah utoku. Firewall filtruje provoz a muze blokovat nezadouci sluzby. Switchy mohou podporovat VLAN pro segmentaci a omezit rozsah broadcastu. Pro dostupnost se pouziva UPS pro napajeni a kvalitni sitovy prvek. Prakticka poznamka: Zakladni sada je router s firewall + switch + AP.

## Shrnutí
Navrh site pro 6 pocitacu vyzaduje adresni plan, volbu protokolu a infrastruktury. Minimalni IPv4 sit je /28, IPv6 nabizi vetsi prostor a autokonfiguraci. IPv4 a IPv6 se lisi velikosti hlavicky a fragmentaci, proto se casto pouziva dual stack. Na linkove vrstve je standardem Ethernet a WLAN, na fyzicke vrstve kroucena dvojlinka nebo optika. Zabezpeceni resi NAT, firewall a vhodna segmentace. Prakticka poznamka: U zkousky zmin plan adresace, volbu media a zakladni bezpecnost.

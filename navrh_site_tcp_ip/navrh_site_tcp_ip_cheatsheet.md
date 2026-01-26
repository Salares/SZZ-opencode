# Navrh site a TCP/IP - cheatsheet

## Scenar
- Mala LAN se 6 PC + pripojeni k internetu.
- Cile: adresni plan, protokoly, media, zabezpeceni.
Prakticka poznamka: Uved, ze jde o male SOHO prostredi.

## IPv4 adresni plan
- 6 hostu + brana + rezerva => minimalne /28 (16 adres).
- Priklad: 192.168.10.0/28 (hosty .1-.14, brana .1).
- IPv4 vs IPv6: 32 vs 128 bitu, zapis, autokonfigurace.
Prakticka poznamka: /29 nestaci kvuli brane a rezerve.

## IPv4 vs IPv6
- IPv4: NAT bezny, DHCP, broadcast.
- IPv6: velky prostor, SLAAC, multicast, bez broadcastu.
- Dual stack: paralelni provoz IPv4 a IPv6.
Prakticka poznamka: IPv6 zjednodusuje adresaci.

## Struktura paketu
- IPv4: 20 B hlavicka, checksum, fragmentace.
- IPv6: 40 B hlavicka, bez checksumu, extension headers.
- Fragmentace: IPv4 v routeru, IPv6 jen na koncovem hostu.
Prakticka poznamka: IPv6 ma jednodussi hlavicku.

## Linkova vrstva
- Ethernet (IEEE 802.3): drat, stabilni, full duplex.
- WLAN (IEEE 802.11): bezdrat, sdilene medium.
- Vyber: Ethernet pro spolehlivost, WLAN pro mobilitu.
Prakticka poznamka: V praxi kombinace switch + AP.

## Fyzicka vrstva
- Kroucena dvojlinka (Cat5e/Cat6): levna, do 100 m.
- Optika: dlouhe vzdalenosti, odolna.
- WLAN: bezdrat, citlive na ruseni.
Prakticka poznamka: Pro 6 PC obvykle Cat6.

## Zabezpeceni a dostupnost
- NAT: skryva vnitni adresy.
- Firewall: filtruje provoz, stavovy.
- Router: spojuje site, default gateway.
- Switch: L2 prepinani, VLAN.
- Dostupnost: UPS, redundantni switch.
Prakticka poznamka: Zaklad je router s firewallem.

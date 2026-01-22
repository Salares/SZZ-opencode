# Sitovy model TCP/IP, sitova architektura, aplikacni a transportni vrstva - cheatsheet

## Zakladni pozadavky na sitovou architekturu
- Interoperabilita: ruzna zarizeni musi komunikovat stejnymi pravidly.
- Modularita: vrstvy oddeluji odpovednosti a umoznuji vymenu protokolu.
- Skalovatelnost: sit musi rust bez kolapsu (adresace, smerovani).
- Spolehlivost a dostupnost: detekce chyb, redundance, obnovy spojeni.
- Bezpecnost: autenticita, integrita, duvernost.
- Parametry kvality: latence, propustnost, jitter, ztraty.
Prakticka poznamka: U zkousky vyjmenuj aspon 4 parametry (latence, propustnost, spolehlivost, dostupnost).

## TCP/IP model a vrstvy
- 4 vrstvy: linkova, internet, transportni, aplikacni.
- Komunikace mezi vrstvami pres rozhrani (napr. socket API).
- Zapouzdreni: data -> segment -> paket -> ramec.
Prakticka poznamka: Nakresli retezec zapouzdreni a pojmenuj hlavicky.

## Srovnani TCP/IP a ISO/OSI
- OSI ma 7 vrstev, TCP/IP slucuje session+presentation do aplikacni.
- TCP/IP je prakticky pouzivany standard, OSI je referencni model.
- Vyhody TCP/IP: jednoduchost, realne protokoly. Nevýhody: mene formalni oddeleni.
Prakticka poznamka: Zdrazni, ze OSI je model pro vysvetleni, TCP/IP je realna implementace.

## Protokoly pro vrstvy ISO/OSI (priklady)
- Fyzicka: Ethernet (PHY), Wi-Fi (802.11 PHY).
- Linkova: Ethernet (MAC), PPP, VLAN (802.1Q).
- Sitova: IP, ICMP, ARP.
- Transportni: TCP, UDP, QUIC.
- Aplikacni: HTTP/HTTPS, SSH, DNS, DHCP, SMTP, POP3.
Prakticka poznamka: Zmin, ze jeden protokol muze zasahovat do vice vrstev (napr. TLS).

## Aplikacni vrstva - klicove protokoly
- HTTP/HTTPS: request/response, stateless, URL, metody GET/POST.
- SSH: bezpecny vzdaleny pristup, tunely.
- DHCP: dynamicka konfigurace IP, lease, DORA.
- DNS: preklad jmen na IP, hierarchie, caching.
Prakticka poznamka: Uved, ze aplikacni protokoly bez TCP/UDP neexistuji.

## DNS detailne
- RR (resource records): A, AAAA, CNAME, MX, NS, TXT, SRV.
- Resolver, rekurze, iterace, TTL.
- Bezpecnost: DNSSEC, ochrana proti cache poisoning.
Prakticka poznamka: Vysvetli rozdil mezi autoritativnim a rekurzivnim serverem.

## Elektronicka posta
- SMTP: odesilani mezi servery, port 25/587, relaying.
- POP3/IMAP: vyzvednuti posty uzivatelem.
- MIME: priloha a typy obsahu.
- S/MIME: sifrovani a podpisy e-mailu.
Prakticka poznamka: Uved cestu emailu od klienta k serveru a zpet.

## Transportni vrstva
- TCP: spolehlivost, potvrzovani prijmu (ACK), poradi segmentu, retransmise.
- UDP: nespolehlive, bez spojeni, nizka latence.
- QUIC: bezi nad UDP, kombinuje TLS a transport.
- Flow control a congestion control (okna, slow start).
Prakticka poznamka: Zdrazni, ze TCP garantuje poradi, UDP ne.

## Spolehlivost a potvrzovani
- Sekvencni cisla, ACK, timeouty.
- Ztraty resene retransmisi, kontrola chyb checksum.
- Sliding window pro efektivni prenos.
Prakticka poznamka: Uved, ze potvrzovani zvysuje spolehlivost, ale i latenci.

# Bezpecnost IT infrastruktury

## Uvod a vyznam
Bezpecnost IT infrastruktury se zabývá ochranou dat, zarizeni a komunikace. Cilem je zajistit duvernost, integritu a dostupnost (CIA). Bezpecnost neni jednorazovy krok, ale soubor procesů, politik a technologii. V tomto okruhu se resi bezpecna prace s ICT, zabezpecena komunikace a ochrana site. Prakticka poznamka: Zdůrazni, že bezpecnost je kontinuální proces.

## Bezpecna prace s ICT a princip AAA
Bezpecna prace s ICT zahrnuje spravne zachazeni se zarizenimi, daty a pristupy. Princip AAA predstavuje autentizaci (overeni identity), autorizaci (prideleni opravneni) a audit/accounting (zaznam cinnosti). Dulezite je pouzivat silna hesla, vícefaktorovou autentizaci, aktualizace a spravne nastavene pristupy. Ochrana dat zahrnuje sifrovani, zalohovani a kontrolu pristupu. Prakticka poznamka: Uved, ze AAA resi kdo, co muze a co udelal.

## Zranitelnosti HW a SW
Zranitelnosti vznikaji v hardwaru i softwaru a mohou byt zneuzity utocnikem. Sprava zranitelnosti zahrnuje monitorovani CVE, pravidelne aktualizace a patch management. Dulezite je provadet hardening systemu, minimalizovat nainstalovane sluzby a pouzivat princip nejmensich prav. Tato opatreni snižuji utocny povrch. Prakticka poznamka: Uved, že aktualizace je zakladni obrana.

## Symetricka a asymetricka kryptografie
Symetricka kryptografie pouziva stejny tajny klic pro sifrovani i desifrovani (napr. AES). Je rychla a vhodna pro velke objemy dat, ale problemem je distribuce klice. Asymetricka kryptografie pouziva par klicu (verejny a soukromy), napr. RSA nebo ECC. Umoznuje bezpecnou vymenu klice a digitalni podpis, ale je pomalejsi. Prakticka poznamka: Zmin, ze asymetrie resi distribuci klice.

## Hybridni kryptosystem a TLS
Hybridni kryptosystem kombinuje oba pristupy: asymetricky se domluvi symetricky klic, kterym se pak sifruje komunikace. Typickym prikladem je TLS, ktery chrani webovou komunikaci. TLS pouziva certifikaty a PKI k overeni identity serveru. Vysledkem je duverna a integrovana komunikace. Prakticka poznamka: TLS je standard pro HTTPS.

## PKI, certifikaty a podpis
PKI (Public Key Infrastructure) zajišťuje spravu certifikatu a duveryhodnost verejnych klicu. Certifikat propojuje verejny klic s identitou a je podepsan certifikacni autoritou. Digitalni podpis zajišťuje integritu a nepopiratelnost. V praxi se PKI pouziva v TLS, S/MIME nebo v elektronickych podpisech. Prakticka poznamka: Certifikat = verejny klic + identita + podpis CA.

## S/MIME a PGP
S/MIME je standard pro sifrovani a podepisovani emailu, zalozeny na certifikatech. PGP (OpenPGP) pouziva web of trust a je rozsireny v komunitnich resenich. Oba pristupy resi duvernost a integritu emailu, ale lisi se spravou klicu. Prakticka poznamka: Uved rozdil CA vs web of trust.

## Zabezpeceni site a infrastruktury
Firewall filtruje provoz na zaklade pravidel a muze byt stavovy. IDS (Intrusion Detection System) monitoruje sit a hleda podezrele aktivity, IPS (Intrusion Prevention System) umí utoky aktivne blokovat. Segmentace site (napr. VLAN) omezuje sireni utoku. Spravne nastaveni routeru a firewallu je zaklad. Prakticka poznamka: IDS hlasi, IPS zasahuje.

## Monitoring a logovani
SNMP se pouziva pro spravu sitovych zarizeni, ale musi byt zabezpecen (SNMPv3). NetFlow analyzuje toky dat a pomaha odhalovat anomálie. SIEM systemy sbiraji logy z mnoha zdrojů a koreluji je, aby odhalily incidenty. Monitoring je nezbytny pro vcasnou reakci na utok. Prakticka poznamka: Bez logu neni mozne incident vysetrit.

## Sniffing a obrana
Sniffing je odposlech sitoveho provozu. V nezasifrovane siti může utocnik zachytit hesla nebo citliva data. Obrana spočívá v sifrovani (TLS, VPN), segmentaci a pouziti zabezpecenych protokolu. V bezdratovych siti je dulezite WPA2/WPA3. Prakticka poznamka: Zmin, ze sifrovani chrani i na neduvernych sitich.

## Shrnuti
Bezpecnost IT infrastruktury zahrnuje ochranu dat, zarizeni a komunikace. Zakladem jsou principy CIA a AAA, spravna sprava zranitelnosti a aktualizace. Symetricka a asymetricka kryptografie se kombinuji v hybridnich systemech, jako je TLS. PKI zajistuje duveryhodnost klicu, S/MIME a PGP zabezpecuji email. Sitova bezpecnost se opira o firewall, IDS/IPS, segmentaci a monitoring (SNMP, NetFlow, SIEM). Prakticka poznamka: U zkousky uved priklady technologií a jejich roli.

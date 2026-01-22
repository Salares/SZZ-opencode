# Informace a jeji kodovani

## Zakladni pojmy
- Informace: obsah sdeleni, mereny v bitech.
- Sprava informace: zpracovani, prenos, ukladani a ochrana informace.
- Entropie: H(X) = -sum p(x) * log2 p(x).
- Redundance: R = 1 - H/Hmax, vyjadruje nadbytecnost.

## Kod, prefixovy kod, blokovy kod
- Kod: pravidla pro mapovani symbolu na kodova slova.
- Prefixovy kod: zadne kodove slovo neni prefixem jineho.
- Blokovy kod: koduje se blok symbolu na blok bitu.

## Smysl a vyuziti nejkratsich kodu
- Minimalizace prumerne delky kodu.
- Vhodne pro kompresi a efektivni prenos.

## Huffmanovo kodovani vs Shannon-Fanovo kodovani
- Huffman: optimalni prefixovy kod pro dane pravdepodobnosti.
- Shannon-Fano: jednodussi, casto neoptimalni.
- Bezpecnostni kody: linearni kody a Hammingovy kody pro detekci/opravu chyb.

## Hammingova vzdalenost a minimalni vzdalenost
- Hammingova vzdalenost: pocet pozic, kde se kodova slova lisi.
- Minimalni vzdalenost kodu dmin.
- Detekce t chyb: dmin >= t+1.
- Oprava t chyb: dmin >= 2t+1.

## Perfektni kod a informacni pomer kodu
- Perfektni kod: vyuziva kodovy prostor beze zbytku pro danou opravu chyb.
- Informacni pomer kodu: k/n (pocet informacnich bitu / delka kodu).

## Linearni kody
- Linearni kod: uzavreny na soucet mod 2.
- Generujici matice G: generuje kodova slova.
- Kontrolni matice H: kontrola chyb.
- Syndrom: s = H * v^T urci chybu.
- Systematicky kod: informacni bity jsou primo v kodovem slovu.
- Vlastnosti kodu: delka n, dimenze k, vzdalenost d.

## Hammingovy kody
- (7,4) kod, (15,11) kod, jedna opravovana chyba.
- Vyhody: jednoducha implementace, dobry pomer k/n.
- Smysl pouziti: oproti jinym linearnim kodum efektivni pro male bloky.

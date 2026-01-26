# KKDT - komprese a identifikatory - cheatsheet

## Bezztatova vs ztratova komprese
- Bezztatova: presna obnova dat (text, databaze).
- Ztratova: ztrata detailu, vnimatelne nevyrazna (obraz, zvuk).
- Kompresni pomer: puvodni_velikost / komprimovana_velikost.
- Kompresni faktor: komprimovana_velikost / puvodni_velikost.
- Entropie a redundance: limit komprese.
Prakticka poznamka: Bezztatova je pro data, ztratova pro multimedia.

## Kategorie komprese
- Bezztatove: RLE, LZW, Huffman, aritmeticka.
- Ztratove: JPEG, transformacni kodovani.
- Multimedialni: MP3, H.264.
Prakticka poznamka: Volba zavisi na tolerance k chybam.

## RLE
- Run-Length Encoding: koduje delky behu stejnych symbolu.
- Vhodne pro data s dlouhymi sekvencemi stejnych hodnot.
- Nevhodne pro nahodna data.
- Priklad: AAAA -> (A,4).
Prakticka poznamka: Jednoduche a rychle, ale limitovane.

## LZW
- Slovnikova komprese, buduje slovnik retezcu.
- Typicke pro text a grafiku.
- Nevystupuje explicitne strom, ale indexy slovniku.
- LZ77/LZ78 jako pribuzne metody.
Prakticka poznamka: LZW je bezztatove a univerzalni.

## Huffmanovo kodovani
- Prefixovy kod s minimalni prumernou delkou.
- Vaze symboly podle pravdepodobnosti.
- Strom Huffman urcuje kodova slova.
- Blizi se entropii zdroje.
Prakticka poznamka: Huffman minimalizuje prumernou delku kodu.

## Shannon-Fanovo kodovani
- Prefixovy kod zalozeny na rozdeleni podle pravdepodobnosti.
- Neni optimalni jako Huffman.
- Jednodussi konstrukce.
- Heuristicke rozdeleni symbolu.
Prakticka poznamka: Pouzij pro srovnani s Huffmanem.

## Aritmeticka komprese
- Koduje cely retezec jako interval.
- Vyssi ucinnost nez Huffman u nekterych dat.
- Narocnejsi implementace.
- Vhodna pro jemne rozdeleni pravdepodobnosti.
Prakticka poznamka: Vhodne pro jemne rozdily pravdepodobnosti.

## JPEG (ztratova)
- Transformace DCT, kvantizace, Huffman kod.
- Vhodne pro fotografie.
- Kompresni artefakty pri vysokem pomeru.
- Nevhodne pro text a ostre hrany.
Prakticka poznamka: JPEG ztraci detaily, ktere oko nevnima.

## PCX
- Format s RLE kompresi.
- Bezztatovy, vhodny pro jednoduche obrazky.
- Historicky format pro grafiku.
Prakticka poznamka: Dnes historicky format.

## Identifikatory
- Identifikator: unikatni retezec pro objekt (IBAN, ISBN, karty).
- Obsahuje kontrolni cislice pro detekci chyb.
- Overeni pomoci modulu (Luhn, Mod 11).
- Neni to kryptograficka ochrana.
Prakticka poznamka: Kontrolni cislice detekuje preklepy.

## Priklady identifikatoru
- IBAN: kod zeme, kontrola, ucet.
- ISBN: identifikace knihy, kontrolni cislice.
- Cislo karty: Luhnuv algoritmus.
- ISBN-13: vahy 1 a 3, modulo 10.
Prakticka poznamka: Uved princip vypoctu kontrolni cislice.

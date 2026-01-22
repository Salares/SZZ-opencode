# Zpracovani rastroveho obrazu - cheatsheet

## Zakladni pojmy
- Rastrovy obraz: matici pixelu s hodnotami jasu nebo barvy.
- Pixel: nejmensi prvek obrazu.
- Vzorkovani a kvantizace: prevod spojiteho signalu na diskretni obraz.
Prakticka poznamka: Uved, ze raster = diskretni maticovy obraz.

## Zakladni ulohy
- Filtrace: vyhlazeni, zvyrazneni hran, konvoluce.
- Transformace: posun, rotace, zmena meritka.
- Segmentace a prahovani.
Prakticka poznamka: Zpracovani rastroveho obrazu casto zacina filtraci.

## Rasterizace usecky
- DDA algoritmus: inkrementalni vypocet s realnymi hodnotami.
- Bresenham: inkrementalni algoritmus s celociselnymi operacemi.
Prakticka poznamka: Bresenham je rychly a vhodny pro implementaci.

## Rasterizace elipsy
- Midpoint algoritmus elipsy: symetrie kvadrantu.
- Vypocet rozhodovaci funkce pro dalsi pixel.
Prakticka poznamka: Vyuzij symetrii elipsy pro urychleni.

## Vyplnovaci algoritmy
- Flood fill: zaplni oblast od seminka.
- Scanline fill: prochazi radky a vyplnuje intervaly.
- Edge fill: vypln podle hranic polygonu.
Prakticka poznamka: Scanline je rychlejsi pro velke oblasti.

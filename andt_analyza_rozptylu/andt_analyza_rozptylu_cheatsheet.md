# Analyza rozptylu a vztah dvou velicin

## Zakladni pojmy a cile
- Analyza rozptylu (ANOVA): porovnani prumeru mezi skupinami pomoci rozptylu.
- Vztah dvou velicin: popisuje se korelace a regrese.
- Rozptyl a variabilita: zdroj informace o rozdilech mezi skupinami.

## Rozklad souctu ctvercu
- Rozklad souctu ctvercu: SST = SSB + SSW.
- SST (celkem): soucet ctvercu odchylek od celkoveho prumeru.
- SSB (mezi skupinami): rozdily mezi skupinovymi prumery.
- SSW (uvnitr skupin): variabilita uvnitr skupin.
- MSB = SSB / dfB, MSW = SSW / dfW.

## Jednoduche trideni (one-way ANOVA)
- Jednoduche trideni: jeden faktor, vice skupin.
- Testova statistika F = MSB / MSW.
- dfB = k - 1, dfW = n - k.
- Nulova hypoteza: vsechny skupiny maji stejny prumer.

## Mnohonasobna porovnani
- Mnohonasobna porovnani: post-hoc testy po ANOVA.
- Tukey HSD, Bonferroni, Scheffe.
- Kontrola chyby I. druhu pri vice testech.

## Predpoklady ANOVA
- Normalita rezidui.
- Homoskedasticita (rovnost rozptylu).
- Nezavislost pozorovani.

## Korelace
- Korelace: sila a smer vztahu dvou velicin.
- Pearsonuv koeficient r (linearni vztah).
- Spearmanuv koeficient (poradi, nelinearni vztah).

## Regrese
- Linearni regrese: y = b0 + b1 x + e.
- Metoda nejmensich ctvercu: minimalizace souctu ctvercu rezidui.
- Koeficient determinace R^2.
- Diagnostika: rezidua, outliers, heteroskedasticita.

## Interpretace vysledku
- p-hodnota a hladina vyznamnosti.
- Interval spolehlivosti pro prumery a koeficienty.
- Efekt velikosti (eta^2) pro analyzu rozptylu.

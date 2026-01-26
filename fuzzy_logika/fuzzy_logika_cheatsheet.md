# Fuzzy logika - cheatsheet

## Zakladni pojmy
- Fuzzy logika: logika s stupnem pravdivosti v intervalu <0,1>.
- Fuzzy mnozina: mnozina s funkcni prislusnosti mu: U -> <0,1>.
- Stupen prislusnosti: mira, jak prvek patri do fuzzy mnoziny.
- Jadro fuzzy mnoziny: prvky s mu = 1.
- Support: prvky s mu > 0.
Prakticka poznamka: Fuzzy logika modeluje mlhave pojmy typu "teply".

## Jazykove promenne
- Jazykova promenna: promenna s hodnotami jako lingvisticke termy.
- Termy: napr. teply, studeny, velmi teply.
- Univerzum diskurzu: mnozina hodnot, napr. teplota 0-100.
- Modifikator: "velmi", "spise", "malo".
Prakticka poznamka: Jazykove promenne spojuji jazyk a cisla.

## Funkce prislusnosti
- Tvary: trojuhelnikova, trapezova, gaussova, sigmoid.
- Normalizace: max(mu) = 1.
- Alfa-rez: mnozina prvku s mu >= alfa.
- Parametrizace: posun a sirka termu.
Prakticka poznamka: Volba tvaru urcuje citlivost systemu.

## Operace s fuzzy mnozinami
- Prunik (AND): t-norma, typicky min(a,b) nebo a*b.
- Sjednoceni (OR): t-konorma, typicky max(a,b) nebo a+b-a*b.
- Negace: 1 - a (standardni komplement).
- T-norma vlastnosti: komutativita, asociativita, neutralni prvek 1.
- T-konorma vlastnosti: neutralni prvek 0.
Prakticka poznamka: Operace jsou analogie vyrokove logiky.

## Fuzzy pravidla
- Tvar: IF (predpoklad) THEN (zaver).
- Predpoklad: kombinace jazykovych termu.
- Zaver: vystupni term.
- Vaha pravidla: snizeni nebo zvyseni vlivu pravidla.
Prakticka poznamka: Pravidla zachycuji znalost experta.

## Fuzzy inference
- Fuzzifikace: prevod crisp vstupu na stupne prislusnosti.
- Vyhodnoceni pravidel: aplikace t-norem na antecedent.
- Agregace: spojeni vysledku pravidel.
- Implikace: orezani nebo nasobeni vystupu.
Prakticka poznamka: Inference prevadi jazykova pravidla na fuzzy vystup.

## Mamdaniho metoda
- 1) Fuzzifikace vstupu.
- 2) Vyhodnoceni pravidel (min/prod).
- 3) Impikace: orezani vystupni fuzzy mnoziny.
- 4) Agregace vystupu (max/sum).
- 5) Defuzzifikace na crisp hodnotu.
- Alternativa: Sugeno, Tsukamoto.
Prakticka poznamka: Mamdani je nejpouzivanejsi pro regulaci.

## Defuzzifikace
- Centroid (teziste): prumer podle plochy.
- Bisektor: deli plochu na dve stejna casti.
- Mean of maxima: prumer maxima.
- Largest of maxima: nejvetsi hodnota s max mu.
- Volba metody ovlivnuje stabilitu.
Prakticka poznamka: Centroid dava hladke vysledky.

## Vlastnosti a omezeni
- Fuzzy logika je vyjadrove silna pro mlhave pojmy.
- Neni totez co pravdepodobnost.
- Navrh systemu vyzaduje pravidla a ladeni.
- Moze byt kombinovana s neuronovymi sitemi (neuro-fuzzy).
Prakticka poznamka: Dulezite je mit smysluplnou znalostni bazi.

# Uceni s ucitelem a adaptacni algoritmy

## Zakladni pojmy
- Uceni s ucitelem: model se uci z trenovaci mnoziny (vstup, cilovy vystup).
- Adaptacni algoritmus: uprava vah podle chyby.
- Chyba: rozdil mezi vystupem site a cilovou hodnotou.

## Perceptron
- Perceptron: linearni klasifikator s krokovou aktivaci.
- Perceptron learning rule: w = w + eta * (t - y) * x.
- Funguje jen pro linearne separabilni data.

## Adaline
- Adaline: linearni jednotka s LMS (least mean squares).
- Delta rule: aktualizace vah podle gradientu chyby.
- Aktivacni funkce linearni, uceni podle prumerne kvadraticke chyby.

## Madaline
- Madaline: kombinace vice jednotek Adaline.
- Vystup dle pravidla majority nebo minimalni chyby.
- Uceni zalozene na uprave vah jednotlivych jednotek.

## Vicevrstva neuronova sit
- Vicevrstva neuronova sit (MLP) s nelinearnimi aktivacemi.
- Backpropagation: propagace chyby zpet, gradient descent.
- Skryte vrstvy umoznuji nelinearni rozhodovaci hranice.

## Prakticke pojmy
- Vaha, bias, uceni, epocha, validace.
- Overfitting a regularizace.

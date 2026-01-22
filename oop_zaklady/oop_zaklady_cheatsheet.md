# Zaklady objektove orientovaneho programovani - cheatsheet

## Objektove orientovane paradigma
- Program je model sveta slozeny z objektu, ktere nesou data i chovani.
- Zakladni principy: zapouzdreni, abstrakce, dedicnost, polymorfismus.
- Objekt komunikuje pres zpravy/metody, skryva vnitrni stav.
Prakticka poznamka: U zkousky zacni rozdilem mezi procedurou a objektem.

## Zakladni pojmy
- Trida: sablona pro objekty, definuje atributy a metody.
- Objekt: instance tridy s vlastnim stavem.
- Stav vs chovani: data vs metody.
- Identita objektu: dva objekty mohou mit stejny stav, ale jinou identitu.
- Koncept a jev: koncept je abstraktni typ, jev je konkretni udalost v systemu.
Prakticka poznamka: Uved jednoduchy priklad (Trida Auto, objekty konkretni auta).

## Prinosy OOP
- Stabilita navrhu: zmeny se lokalizuji do trid.
- Znovupouzitelnost: tridy, rozhrani, knihovny.
- Modularita: objektove hranice, testovatelnost.
- Realny model: mapovani domeny na objekty.
Prakticka poznamka: Zmin, ze OOP podporuje udrzbu, ne jen rychly vyvoj.

## Dedicnost
- Vztah IS-A, potomek dedi atributy a metody predka.
- Umouzni sdileni kodu, ale zvysuje provazanost.
- Riziko: krehka hierarchie, LSP poruseni.
- Prakticke pouziti: dedeni pro typove hierarchie (Utvar -> Kruh).
Prakticka poznamka: Uved priklad Dedicnost: Zamestnanec -> Manazer.

## Skladani objektu (kompozice)
- Vztah HAS-A, objekt obsahuje jiny objekt.
- Vetsi flexibilita, mensi provazanost.
- Casto preferovano pred dedicnosti.
- Prakticke pouziti: Auto ma Motor a Navigaci.
Prakticka poznamka: Auto ma Motor, ne dedi Motor.

## Knihovna trid, rozhrani, implementace
- Rozhrani: kontrakt metod bez implementace.
- Implementace: konkretni kod, muze byt vymenen.
- Knihovny trid: opakovane pouzitelne komponenty (kolekce, IO).
- Prakticke pouziti: List rozhrani vs ArrayList implementace.
Prakticka poznamka: Uved priklad List rozhrani a ArrayList implementace.

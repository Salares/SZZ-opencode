# Teorie formálních jazyků a automatů – cheat sheet

## Základní rámec

- Formální jazyk: množina slov nad abecedou Σ.
- Slovo: konečná posloupnost symbolů z Σ.
- Gramatika G = (N, Σ, P, S): neterminály, terminály, produkce, start.
- Automat: výpočetní model se stavovým prostorem a přechody.
- Praktická intuice: jazyk popisuje povolené vstupy, automat je „stroj“, který je rozpoznává.

## Konečné automaty a regulární jazyky

- DFA: (Q, Σ, δ, q0, F), deterministická přechodová funkce δ: Q × Σ → Q.
- NFA: δ: Q × (Σ ∪ {ε}) → P(Q), může mít ε-přechody.
- Ekvivalence: NFA lze převést na DFA (powerset konstrukce).
- Regulární jazyky: množiny rozpoznatelné konečnými automaty.
- Regulární výrazy: třetí ekvivalentní formalismus (Kleeneho hvězda).
- Uzávěrové vlastnosti: sjednocení, průnik, doplněk, zřetězení, Kleeneho uzávěr, homomorfismus.
- Pumping lemma (regulární): existuje délka p, pro každé slovo |w| ≥ p lze w rozdělit na xyz s opakováním y.
- Minimalizace DFA: ekvivalence stavů, Myhill–Nerodeho relace.
- Praktická intuice: tokenizace, regexy, validace formátů, síťové protokoly.

## Bezkontextové gramatiky a jazyky

- CFG: produkce tvaru A → α, kde A ∈ N, α ∈ (N ∪ Σ)*.
- CFL: jazyky generované bezkontextovými gramatikami.
- Derivace: S ⇒* w, sentenční forma, levá/pravá derivace.
- Strom derivace: struktura syntaktické analýzy.
- Ambiguita: více různých stromů derivace pro stejné slovo.
- Normalizace: Chomského normální forma (CNF), Greibachova norma (GNF).
- Uzávěrové vlastnosti: uzavřeno na sjednocení, zřetězení, Kleene, průnik s regulárním; neuzavřeno na průnik CFL.
- Pumping lemma (CFL): rozklad w = uvxyz s opakováním v, x.
- Praktická intuice: syntaxe programovacích jazyků, výrazy, závorky.

## Zásobníkové automaty

- PDA: (Q, Σ, Γ, δ, q0, Z0, F), Γ je zásobníková abeceda.
- Přechody závisí na stavu, vstupním symbolu a vrcholu zásobníku.
- Přijímání: konečný stav nebo prázdný zásobník.
- ND-PDA: odpovídá CFL; DPDA rozpoznává jen podtřídu.
- Typické jazyky: {a^n b^n} nebo správně uzávorkované řetězce.
- Praktická intuice: parsery, vyhodnocování výrazů, kontrola vnoření.

## Chomského hierarchie

- Typ 3 (regulární): pravidla A → aB | a, automaty: DFA/NFA.
- Typ 2 (bezkontextové): pravidla A → α, automaty: PDA.
- Typ 1 (kontextově závislé): αAβ → αγβ, automaty: LBA.
- Typ 0 (neomezené): obecné přepisovací systémy, automaty: Turingův stroj.
- Inkluze: regulární ⊂ bezkontextové ⊂ kontextově závislé ⊂ rekurzivně vyčíslitelné.
- Praktická intuice: čím vyšší typ, tím větší vyjadřovací síla a složitost.

## Srovnání a typické otázky

- Regulární vs. bezkontextové: paměť bez zásobníku vs. s jedním zásobníkem.
- Rozpoznávání: DFA/NFA vs. PDA.
- Typické důkazy: pumping lemma, uzávěrové vlastnosti, redukce.
- Praktická intuice: zvolte nejjednodušší třídu, která jazyk zvládne.

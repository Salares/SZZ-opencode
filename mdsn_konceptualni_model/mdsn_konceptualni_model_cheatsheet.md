# Charakteristika konceptuálního modelu a metodika modelování rolí objektů - Cheat Sheet

## Konceptuální model (schéma)
- Konceptuální model (schéma) popisuje význam dat z pohledu domény, nezávisle na databázi.
- Cílem je společný jazyk mezi analytikem, vývojářem a uživatelem.
- Zaměřuje se na pojmy, vztahy a pravidla, ne na implementační detaily.
- Praktická intuice: dobré schéma je srozumitelné i bez znalosti databází.

## Metodika modelování rolí objektů (ORM)
- Metodika modelování rolí objektů staví na faktech, rolích a verbalizaci.
- Sémantická stabilita: model je odolný vůči změnám pojmů a implementace.
- Validace pomocí vzorku dat: kontrola modelu na konkrétních instancích.
- Validace pomocí verbalizace: ověření pravidel pomocí přirozeného jazyka.
- Praktická intuice: pokud lze model jednoznačně přečíst nahlas, je stabilnější.

## Typy faktů
- Unární fakt: vlastnost jedné entity, např. „Kurz je povinný“.
- Binární fakt: vztah dvou entit, např. „Student navštěvuje kurz“.
- Ternární fakt: vztah tří entit, např. „Učitel vyučuje kurz v semestru“.
- Praktická intuice: čím vyšší arita, tím více je potřeba hlídat význam rolí.

## Model bez atributů (attribute free model)
- Model bez atributů (attribute free model) popisuje informace jako fakta, ne jako atributy.
- Výhody: vyšší sémantická přesnost, lepší rozšiřitelnost, jednodušší validace.
- Nevýhody: větší počet faktů, vyšší náročnost na čitelnost a modelování.
- Praktická intuice: atributy jsou pohodlné, ale fakta jsou stabilnější.

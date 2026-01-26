# Databazove modelovani - cheatsheet

## Urovne abstrakce
- Konceptualni model: ER diagram, business pohled.
- Datovy model: relacni, objektove-relacni, objektovy.
- Logicky vs fyzicky navrh: schema vs ulozeni.
Prakticka poznamka: Konceptualni model je nezavisly na DBMS.

## Relacni model
- Relace = tabulka, atribut = sloupec, n-tice = radek.
- Primarni klic, cizi klic.
- Normalizace: 1NF, 2NF, 3NF.
Prakticka poznamka: Normalizace omezuje redundanci.

## Objektove-relacni a objektovy model
- Objektove-relacni: relacni jadro + typy, kolekce.
- Objektovy: tridy, objekty, dedeni.
- Pouziti: slozite struktury, multimédia.
Prakticka poznamka: ORDBMS rozsiruje SQL typy.

## Nastroje modelovani
- ERD nastroje (Visual Paradigm, ERwin, dbdiagram).
- CASE nastroje pro navrh schemat.
- Reverse engineering z existujici DB.
Prakticka poznamka: Nastroje hlidaji vazby a klice.

## Optimalizace schematu
- Normalizace vs denormalizace.
- Indexy, pohledy, materializovane pohledy.
- Analyza dotazu a workloadu.
Prakticka poznamka: Denormalizace zrychluje cteni, zhorsuje udrzbu.

## Jazyky a objekty DB
- DDL: CREATE, ALTER, DROP.
- DML: SELECT, INSERT, UPDATE, DELETE.
- DCL: GRANT, REVOKE.
- Objekty: tabulky, pohledy, indexy, procedury, trigery.
Prakticka poznamka: DDL definuje strukturu.

## Integritni omezeni
- Primarni klic (PK), cizi klic (FK).
- Unikatni, NOT NULL, CHECK.
- Referencni integrita + kaskady.
Prakticka poznamka: Integrita je zaklad konzistence dat.

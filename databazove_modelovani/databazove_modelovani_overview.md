# Databazove modelovani

## Uvod a motivace
Databazove modelovani je proces, jak formalne popsat data, jejich vztahy a omezeni. Cilem je vytvorit schema, ktere odpovida realnemu svetu a zaroven je efektivni pro ukladani a dotazovani. Proces typicky zacina konceptualnim modelem, pokracuje logickym modelem a konci fyzickou implementaci. V tomto okruhu se resi urovne abstrakce, typy datovych modelu, nastroje pro navrh, jazyky DB a integritni omezeni. Prakticka poznamka: U zkousky zmin rozdil konceptualni vs logicky model.

## Urovne abstrakce
Konceptualni model je nezavisly na konkretnim DBMS a slouzi k zachyceni reality (napr. ER diagram). Logicky model uz pouziva konkretni datovy model, napr. relacni, a definuje tabulky, atributy a vazby. Fyzicky model pak resi ulozeni, indexy, partice a konkretni optimalizace. Tato tri urovne pomahaji oddelit business pozadavky od implementacnich detailu. Prakticka poznamka: Konceptualni model popisuje „co“, fyzicky model „jak“.

## Datove modely
Relacni model je nejrozsirenejsi, pracuje s tabulkami, primarnimi a cizimi klici. Objektove-relacni model rozsiruje relacni databaze o uzivatelske typy, kolekce a objekty. Objektovy model uklada data jako objekty s dedičnosti a metodami. Volba modelu zavisi na povaze dat a aplikace. Prakticka poznamka: Relacni model je standard pro transakcni systemy.

## Normalizace a optimalizace
Normalizace (1NF, 2NF, 3NF) slouzi k odstraneni redundance a anomalii. V praxi se ale nekdy provadi denormalizace pro zrychleni dotazu. Optimalizace schematu zahrnuje vhodne indexy, rozdeleni tabulek a materializovane pohledy. Dulezita je analyza workloadu, aby se rozhodlo, zda preferovat cteni nebo zapis. Prakticka poznamka: Denormalizace zlepsuje vykon, ale zvysuje naroky na konzistenci.

## Nastroje pro modelovani
Pro navrh databazi se pouzivaji ER nastroje a CASE nastroje, napr. Visual Paradigm, ERwin nebo dbdiagram. Tyto nastroje umoznuji navrhovat ER diagramy, generovat SQL skripty a delat reverse engineering z existujicich databazi. Automatizuji kontrolu vazeb a konzistence. Prakticka poznamka: Uved, ze nastroje pomahaji udrzet konzistenci schema.

## Jazyky pro definici databaze
SQL obsahuje jazyky DDL (CREATE, ALTER, DROP) pro definici struktury, DML (SELECT, INSERT, UPDATE, DELETE) pro manipulaci s daty a DCL (GRANT, REVOKE) pro prava. Krome SQL existuji i specializovane jazyky v objektovych databazich. Databazove objekty zahrnuji tabulky, pohledy, indexy, procedury, funkce a trigery. Prakticka poznamka: DDL urcuje schema, DML data.

## Integritni omezeni
Integrita zajišťuje konzistenci dat. Primarni klic garantuje jednoznacnost radku, cizi klic udrzuje vazby mezi tabulkami. Dalsi omezeni jsou NOT NULL, UNIQUE a CHECK. Referencni integrita zajistuje, ze odkaz z tabulky je vzdy platny. Kaskadni akce (ON DELETE CASCADE) urcuji chovani pri mazani. Prakticka poznamka: Bez integritnich omezeni by data nebyla spolehliva.

## Prakticky priklad
V systemu pro studenty muzeme mit tabulku Student a tabulku Kurz. Vztah M:N se resi spojovaci tabulkou Zapis, ktera obsahuje cizi klice na obe tabulky a pripadne dalsi atributy, jako datum zapisu. To je typicky priklad prevodu konceptualniho vztahu do relacniho schematu. Prakticka poznamka: Uved, ze M:N se resi pomocnou tabulkou.

## Shrnuti
Databazove modelovani popisuje data, jejich vztahy a omezeni. Zaciná konceptualnim modelem, pokračuje logickym relacnim modelem a konci fyzickym navrhem. Relacni model je standard, ale existuji i objektove-relacni a objektove pristupy. Normalizace zlepsuje konzistenci, denormalizace zlepsuje vykon. Nastroje pro modelovani pomahaji navrhovat schema a generovat SQL. Integritni omezeni jako primarni a cizi klice jsou zakladem spolehlivych databazi. Prakticka poznamka: U zkousky vysvetli urovne abstrakce, normalizaci a integritu.

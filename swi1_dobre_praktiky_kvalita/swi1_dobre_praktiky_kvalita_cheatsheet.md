# Dobré praktiky při vývoji software a zajištění kvality - Cheat Sheet

## Kvalita a proces
- Kvalita software = funkční správnost + nefunkční vlastnosti (výkon, bezpečnost, použitelnost, udržitelnost).
- Zajištění kvality (QA) nastavuje procesy, kontrola kvality (QC) ověřuje výstupy.
- Kvalita je průběžný proces, ne jednorázová kontrola na konci.
- Praktická intuice: když je kvalita součást procesu, klesá technický dluh i stres v týmu.

## CASE nástroje
- CASE nástroje (Computer-Aided Software Engineering) podporují analýzu, návrh, implementaci i testování.
- Členění nástrojů: Upper CASE (analýza, návrh), Lower CASE (implementace, testování), Integrated CASE (trasovatelnost napříč fázemi).
- Příklady použití CASE nástrojů při programování: UML modelery, generátory kódu, správa požadavků, nástroje pro verzování a CI.
- Praktická intuice: CASE nástroj zrychluje rutinu, ale nenahrazuje rozhodování.

## Úrovně testování a dokumentace testu
- Unitové testování: izolované testy funkcí a tříd, často s mockováním objektů.
- Integrační testování: ověření spolupráce modulů, API a databáze.
- Akceptační testování: ověření požadavků zákazníka v reálných scénářích.
- Test case: popis vstupu, kroků a očekávaného výsledku.
- Test script: konkrétní sekvence kroků pro manuální nebo automatizované spuštění.
- Praktická intuice: čím nižší úroveň, tím rychlejší a levnější zpětná vazba.

## Testování webových aplikací
- Zajištění kvality webových aplikací řeší výkon, bezpečnost, kompatibilitu, UX a dostupnost.
- Mockování objektů izoluje závislosti při unitovém a integračním testování.
- Selenium slouží k automatizaci UI testů v reálném prohlížeči.
- Headless testování urychluje běh testů v CI/CD prostředí.
- Testování SPA aplikací ověřuje routing, stav, asynchronní data a chování klienta.
- Praktická intuice: webové aplikace vyžadují kombinaci API i UI testů.

## Automatizace a metriky
- CI/CD pipeline, code review, statická analýza, linting, test coverage a metriky kvality.
- Testovací pyramida doporučuje mnoho unit testů, méně integračních a minimum UI testů.
- Praktická intuice: automatizace odstraňuje rutinu a zkracuje feedback smyčku.

## Shrnutí dopadu
- Dobré praktiky jsou kombinací procesu, nástrojů a testovací strategie.
- Když jsou CASE nástroje, test case, test script a webové testy sladěné, kvalita je měřitelná.
- Praktická intuice: stabilní kvalita je výsledkem disciplíny, ne náhody.

# Vybrana prakticka aplikace vyvoje inteligentnich systemu

## Tema projektu a semestralni prace
- Tema projektu: inteligentni system pro predikci poruch elektromotoru v prumyslove lince.
- Semestralni prace: navrh, implementace a overeni prototypu na realnych datech.

## Cil projektu
- Cil: vcasne varovat udrzbu, snizit prostoje, zlepsit planovani nahradnich dilu.
- Metriky: presnost varovani, snizeni falesnych poplachu, doba reakce.

## Motivace a problem
- Motivace: poruchy stoji penize, data jsou dostupna, ale nevyuzita.
- Problem: malo oznacenych poruch, sum v signalu, drift provoznich podminek.

## Jak tema zapada do inteligentnich systemu
- Inteligentni systemy propojuji snimani, uceni, rozhodovani a akci.
- Projekt vytvari uzavrenou smycku: senzor -> model -> alarm -> reakce udrzby.

## Postup reseni
- Analyticka faze: pochopeni procesu, definice KPIs.
- Sber dat: vibrace, teplota, proud, otacky, zatizeni.
- Predzpracovani: filtrace, synchronizace, normalizace.
- Tvorba priznaku a segmentace casovych oken.
- Vyber modelu: anomaly detection + klasifikace.
- Trenovani, validace, test; nastaveni prahu alarmu.
- Nasazeni: edge compute + dashboard, integrace do CMMS.

## Technologie, techniky, nastroje, metody
- Technologie: Python, scikit-learn, TensorFlow, MQTT, Docker.
- Techniky: feature engineering, data augmentation, cross-validace.
- Nastroje: Jupyter, Git, Grafana, InfluxDB.
- Metody: statisticky baseline, random forest, autoencoder.

## Co se podarilo / co se nepodarilo
- Co se podarilo: stabilni detekce trendu, rychlejsi reakce udrzby.
- Co se nepodarilo: mala generalizace na nove typy poruch, nekonzistentni data.

## Znalosti a dovednosti
- Znalosti: statistika, zpracovani signalu, provozni procesy.
- Dovednosti: programovani, data engineering, komunikace s domenou.

## Vystup projektu a moznost navazat
- Vystup projektu: prototyp, dokumentace, vycisteny dataset, API.
- Navazat lze: rozsireni na dalsi stroje, online uceni, integrace s ERP.

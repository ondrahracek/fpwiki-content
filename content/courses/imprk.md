---
title: "Management průmyslových řešení (ImprK)"
course: imprk
type: course
degree: master
studyYear: 2
semester: winter
tags: [imprk, kyberneticka-bezpecnost, rizeni-rizik]
sources: []
created: 2026-12-11
updated: 2026-12-12
---
# Management průmyslových řešení (ImprK)

Výrobní linka čte senzory, řídí stroje a posílá informace lidem, kteří o provozu rozhodují. Kapitoly ukazují, co musí zůstat funkční při poruše, jak oddělit jednotlivé části sítě a jak ochránit údaje od snímače až po zálohu.

Za úvodem každé kapitoly si můžeš rozbalit výukové video s českými titulky.

## Průmyslové řízení a síť

[[imprk-prumyslove-rizeni-a-bezpecnost|Průmyslové řízení a význam zkratek]] · [[imprk-prumyslovy-ethernet|Průmyslový Ethernet]]

- [[imprk-prumyslove-rizeni-a-bezpecnost#ot-a-průmyslové-řídicí-systémy|Co patří k provozním technologiím a co dělá řídicí systém]]
- [[imprk-prumyslove-rizeni-a-bezpecnost#priority-průmyslového-řízení-a-komerčního-ict|Priority průmyslového řízení a podnikových systémů]]
- [[imprk-prumyslovy-ethernet#mice-a-automatizační-ostrůvek|MICE a cesta kabelu do automatizačního ostrůvku]]
- [[imprk-prumyslovy-ethernet#fyzická-vrstva-l1|Co řeší L1: kabeláž, signály a konektory]]
- [[imprk-prumyslovy-ethernet#linková-vrstva-l2|Co řeší L2: rámec, MAC adresa a přepínač]]
- [[imprk-prumyslovy-ethernet#síťová-vrstva-l3|Co řeší L3: paket a cesta mezi sítěmi]]

## Dohled a dostupnost

[[imprk-scada|SCADA a řízení]] · [[imprk-prumyslove-site-a-odolnost|Odolnost sítí]]

- [[imprk-scada#účel-a-funkce-scada|Jak SCADA sbírá data a pomáhá řídit provoz]]
- [[imprk-scada#od-koncového-zařízení-k-operátorovi|Cesta od čidla k operátorovi a zpět k zařízení]]
- [[imprk-scada#jak-z-měření-vznikne-alarm|Od měření odběru k alarmu a zásahu obsluhy]]
- [[imprk-scada#co-umí-hloubková-kontrola-paketů|Co firewall pozná z obsahu průmyslové zprávy]]
- [[imprk-prumyslove-site-a-odolnost#redundance-topologie|Náhradní cesta při poruše spoje]]
- [[imprk-prumyslove-site-a-odolnost#propojení-dvou-kruhů|Co se stane, když vypadne přepínač mezi dvěma kruhy]]
- [[imprk-prumyslove-site-a-odolnost#redundance-zařízení|Náhradní prvek při poruše zařízení]]
- [[imprk-prumyslove-site-a-odolnost#redundance-napájení|Záložní větev při výpadku napájení]]
- [[imprk-prumyslove-site-a-odolnost#redundantní-systémy-a-spof|Redundantní systém a společný bod selhání]]

## Datové centrum, virtualizace a cloud

[[imprk-datova-centra|Datová centra]] · [[imprk-virtualizace-a-kontejnery|Virtualizace]] · [[imprk-cloud-a-ochrana-dat|Cloud]]

- [[imprk-datova-centra#co-odlišuje-tier-i-až-iv|Jak odlišit Tier I, II, III a IV]]
- [[imprk-datova-centra#certifikace-návrhu-zařízení-a-provozu|Co ověřuje certifikace návrhu, provedení a provozu]]
- [[imprk-datova-centra#tři-vrstvy-infrastruktury|Technologická, provozní a zákaznická infrastruktura]]
- [[imprk-datova-centra#podpůrné-systémy|Napájení, chlazení a další podmínky provozu centra]]
- [[imprk-virtualizace-a-kontejnery#co-dělá-hypervizor|Úloha hypervizoru ve virtualizaci]]
- [[imprk-virtualizace-a-kontejnery#ochrana-hypervizoru-strojů-a-správy|Ochrana hypervizoru, virtuálních strojů a správy]]
- [[imprk-virtualizace-a-kontejnery#obnova-virtuálního-prostředí-po-havárii|Obnova virtuálních strojů, sítě a služby]]
- [[imprk-virtualizace-a-kontejnery#kontejnery-a-docker|Jak spolu souvisí Dockerfile, image a kontejner]]
- [[imprk-uloziste-zalohy-a-obnova|Úložná síť SAN, zálohy a obnova dat]]
- [[imprk-cloud-a-ochrana-dat#ochrana-cloudového-prostředí-a-sdílená-odpovědnost|Kdo za co odpovídá při zabezpečení cloudu]]
- [[imprk-cloud-a-ochrana-dat#bezpečnostní-pravidla-služby|Bezpečnostní pravidla pronajatého úložiště]]
- [[imprk-cloud-a-ochrana-dat#jak-chránit-data-v-cloudu|Ochrana dat v cloudu včetně obnovitelnosti]]

## Síťové zóny a bezdrátové připojení

[[imprk-prumyslove-bezpecnostni-zony|Zóny a firewally]] · [[imprk-prumyslove-bezdratove-site|Bezdrátové sítě]]

- [[imprk-prumyslove-bezpecnostni-zony#průmyslový-aplikační-firewall|Co umí průmyslový aplikační firewall]]
- [[imprk-prumyslove-bezpecnostni-zony#kde-vést-hranice-zón|Kam umístit hranice a jak řídit komunikaci mezi zónami]]
- [[imprk-prumyslove-bezdratove-site#návrh-a-ochrana-průmyslové-wifi|Návrh pokrytí, kapacity a ochrany průmyslové Wi-Fi]]
- [[imprk-prumyslove-bezdratove-site#clear-space-a-rušení-wifi|Jak Clear Space omezuje některé zdroje rušení]]

## Digitální výroba a připojená zařízení

[[imprk-prumysl-4-0-a-digitalni-vyroba|Digitální výroba]] · [[imprk-iot-a-prumyslova-data|IoT a průmyslová data]]

- [[imprk-prumysl-4-0-a-digitalni-vyroba#tři-principy-na-výrobní-lince|Modularita: jak vyměnit část výrobní linky]]
- [[imprk-prumysl-4-0-a-digitalni-vyroba#tři-principy-na-výrobní-lince|Škálovatelnost: jak zvýšit potřebnou kapacitu]]
- [[imprk-prumysl-4-0-a-digitalni-vyroba#tři-principy-na-výrobní-lince|Flexibilita: jak upravit výrobu pro jiný výrobek]]
- [[imprk-iot-a-prumyslova-data#bezpečnost-iot-od-zařízení-po-data|Šest oblastí ochrany od čidla po cloud a data]]

## Návaznosti k provozu a bezpečnosti

- [[imprk-zero-trust-a-sase|Zero Trust a SASE]] — jak se rozhoduje o přístupu ke službě a co má společného připojení se zabezpečením.
- [[imprk-ai-a-jeji-rizika|Umělá inteligence a její bezpečnost]] — jak vzniká a pracuje model, jaká rizika má při využití a jak se řídí.

## Reference

- [Oficiální karta předmětu ImprK](https://www.vut.cz/studenti/predmety/detail/305653)

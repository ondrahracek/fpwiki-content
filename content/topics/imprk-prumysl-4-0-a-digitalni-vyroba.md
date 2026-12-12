---
title: "Průmysl 4.0 a digitální výroba"
course: imprk
type: topic
tags: [imprk, digitalni-dvojce]
sources: []
created: 2026-12-11
updated: 2026-12-12
---
# Průmysl 4.0 a digitální výroba

Linka má po sérii kulatých dílů vyrobit hranaté. Stanice potřebují vědět, jakou zakázku právě plní, co s každým kusem udělat a jestli prošel kontrolou. **Průmysl 4.0** propojuje automatizaci, komunikaci a zpracování dat, aby na takové informace mohla výroba reagovat.

![[imprk-prumysl-4-0-a-digitalni-vyroba.mp4|Výukové video · 2 min 34 s]]

## Od stroje k propojené výrobě

Na dílu může být označení, podle kterého se dohledá jeho postup a provedené operace. Čidlo hlásí stav, řídicí systém provede operaci a nadřazené systémy údaje využijí pro dohled a plánování.

- **ERP** (*Enterprise Resource Planning*) — plánování podnikových zdrojů. Co máme vyrobit a z čeho?
- **MES** (*Manufacturing Execution System*) — systém řízení výroby. Co už linka provedla a které kusy ještě čekají?
- **WMS** (*Warehouse Management System*) — systém řízení skladu. Kde je materiál a kolik ho zbývá?

Identifikátor stačí k dohledání záznamu. Program a rozhodování mohou běžet ve stanici nebo v nadřazeném systému. Propojení funguje, když si účastníci rozumějí a údaje mají včas. Záleží i na tom, zda zařízení zvládnou rušení a namáhání ve skutečné hale.

## Tři principy na výrobní lince

![[imprk-tri-principy-linka.png|Modularita, škálování kapacity a změna výrobku na výrobní lince]]

| Princip | Co se na stejné lince změní |
|---|---|
| **Modularita** | Vyměníme kontrolní stanici jako samostatný modul. Musí pasovat mechanické, elektrické, komunikační i řídicí rozhraní. |
| **Škálovatelnost** | Přidáme paralelní obráběcí stanici. Kapacita stoupne, pokud více kusů zvládne i dopravník a navazující kontrola. |
| **Flexibilita** | Na stejné stanici změníme program nebo nastavení, aby zpracovala jiný tvar dílu. |

Modulární stavba usnadňuje výměnu i rozšiřování. Každý princip odpovídá na jinou otázku. **Z čeho se linka skládá? Kolik zvládne? Čemu se může přizpůsobit?**

## Průmysl 5.0 a spolupráce s člověkem

**Průmysl 5.0** rozvíjí digitální výrobu se třemi hledisky, která využiješ i u návrhu linky.

- **Člověk.** Jak mohou lidé využívat stroje a rozhodovat o provozu?
- **Udržitelnost.** Kolik energie a materiálu spotřebujeme?
- **Odolnost.** Jak bude výroba fungovat při poruše nebo narušení?

Příkladem spolupráce je **kobot** (*collaborative robot*, kolaborativní robot). Je navržený pro určité formy práce s člověkem. Vhodnost na konkrétní lince se posuzuje podle rizik, použitého nástroje, pohybu robota a dalších ochranných opatření.

## Digitální dvojče

![[imprk-digitalni-dvojce.png|Data ze stroje aktualizují digitální model, jehož výsledky pomáhají obsluze]]

Obsluha chce zjistit, co se stane, když zrychlí stanici. Nejdřív si změnu vyzkouší v modelu konkrétního stroje, který dostává údaje z provozu. To je **digitální dvojče** (*digital twin*). Může reprezentovat jeden stroj, proces i část závodu.

1. **Stroj a snímače** poskytují měření. Četnost aktualizace se volí podle účelu modelu.
2. **Řízení, komunikace a úložiště** doručí data do modelu. Zpracování může běžet lokálně i v cloudu.
3. **Model a obsluha** porovnají skutečný stav s očekáváním nebo zkusí jiné nastavení v simulaci. Výsledkem může být doporučení. Zpětný povel předá jen systém navržený a schválený pro řízení.

Při **virtuálním zprovoznění** lze řídicí řešení prověřit v simulaci ještě před připojením ke stroji. Dvojče také pomáhá s údržbou a návrhem výrobku. Jeho platnost závisí na tom, jaké vlastnosti zachycuje a jak dobře odpovídá měřením. Během životního cyklu se model ověřuje a podle potřeby upravuje.

## Bezpečnost propojené výroby

I správný model může z podvržených nebo zastaralých dat doporučit špatný zásah. Proto chráníme celou cestu:

- **Snímač a přenos.** Ověřujeme původ a stáří měření a oddělujeme sítě.
- **Úložiště a model.** Hlídáme přístup k datům a změny modelu.
- **Zpětné řízení.** Povel smí poslat jen oprávněný systém a změnu je potřeba ověřit vzhledem k fyzickému provozu.

[[imprk-iot-a-prumyslova-data|Připojená zařízení a jejich data]] rozvádí ochranu od snímače po aplikaci. [[imprk-prumyslove-rizeni-a-bezpecnost|Průmyslové řízení]] vysvětluje, proč má chyba v údajích fyzické důsledky.

## Reference

- [IBM — výrobní systém MES](https://www.ibm.com/think/topics/mes-system)
- [SAP — správa skladu WMS a plánování podnikových zdrojů](https://help.sap.com/docs/SAP_ERP/34fc810a607e4ae5a287b6e233b8566f?locale=en-US)
- [Evropská komise — tři hlediska Průmyslu 5.0](https://research-and-innovation.ec.europa.eu/research-area/industrial-research-and-innovation/industry-50_en)

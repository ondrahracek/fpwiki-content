---
title: "Datová centra"
course: imprk
type: topic
tags: [imprk, redundance]
sources: []
created: 2026-12-11
updated: 2026-12-12
---
# Datová centra

Server může fungovat, a přesto být služba nedostupná: stačí výpadek chlazení nebo jediné síťové trasy. Datové centrum proto kromě serverů, úložišť a sítí zajišťuje také napájení, chlazení, připojení a ochranu.

![[imprk-datova-centra.mp4|Výukové video · 5 min 26 s]]

## Tři vrstvy infrastruktury

Pro pochopení provozu centra lze rozlišit tři vzájemně navazující infrastruktury:

1. **Výrobní neboli technologická infrastruktura** zajišťuje a sleduje samotné technologie budovy, například napájení, generátory a chlazení. Senzory a řídicí prvky předávají údaje o jejich stavu do dohledu.
2. **Provozní infrastruktura** slouží provozovateli centra pro jeho vlastní komunikaci, správu a provozní data. Pomáhá mu služby a zařízení spravovat.
3. **Zákaznická infrastruktura** propojuje servery, úložiště a další prostředky informačních technologií (IT, *Information Technology*), přes které zákazníci využívají poskytované služby a přenášejí svá data.

![[imprk-tri-vrstvy-datoveho-centra.png|Chlazení a rozvod energie, pracoviště obsluhy a zákaznické servery s úložištěm]]

Vrstvy mají různé účely a přístupy, ale závisejí na sobě: zákaznický server potřebuje napájení a chlazení a provozovatel musí stav podpůrných systémů sledovat. Oddělení sítí a řízení přístupu omezuje vzájemný dopad problému. Jde o funkční členění centra, nikoli o tři vrstvy síťového modelu OSI (*Open Systems Interconnection*, propojení otevřených systémů).

## Podpůrné systémy

### Napájení a jeho záloha

Za běžného provozu vede napájení od přívodu přes rozvod k rozvaděčům a zařízením. Při výpadku se v příkladném uspořádání uplatní záloha:

1. **UPS** (*Uninterruptible Power Supply*, nepřerušitelný zdroj) dodá energii bezprostředně a překlene například dobu do náběhu generátoru.
2. **ATS** (*Automatic Transfer Switch*, automatický přepínač) přepojí napájení na připravený náhradní zdroj.
3. **Generátor** může napájet provoz déle, je-li provozuschopný a má palivo.

Baterie UPS musí mít dost **energie pro požadovanou dobu překlenutí** i **výkonu pro skutečný odběr**. Návrh proto zohledňuje odběr IT i podpůrných technologií, zejména chlazení, a potřebnou rezervu a údržbu. Dvě napájecí cesty pomohou jen tehdy, když jejich nezávislost nenaruší společný rozvaděč nebo přívod.

![[imprk-prechod-na-ups.png|Rozvodná síť, bateriová UPS a generátor v pořadí, v jakém při výpadku napájejí sál]]

Ochranné **pospojování** spojuje vodivé části tak, aby se při závadě omezily nebezpečné rozdíly potenciálů. **Uzemnění** je připojuje k zemnicí soustavě. Řešení podle elektroprojektu chrání osoby a zařízení a musí se ověřit i při úpravách starší stavby.

### Chlazení a prostředí

Servery mění elektrickou energii na teplo. V uspořádání se studenou a horkou uličkou proudí vzduch takto:

1. Chladicí systém přivede chladný vzduch do **studené uličky**, ke které míří čela rozvaděčů.
2. Servery jej nasají zepředu, ohřejí a vyfouknou dozadu do **horké uličky**.
3. Ohřátý vzduch se odvádí k chlazení. Oddělení proudů omezuje jeho návrat k sání serverů.

![[imprk-chlazeni-datoveho-centra.png|Dvě řady racků čely do studené uličky. Servery nasávají zepředu a ohřátý vzduch vyfukují do bočních horkých uliček.]]

Studenou nebo horkou uličku lze uzavřít. Vzduch může přicházet zdvojenou podlahou či z jednotky v řadě rozvaděčů; teplý vzduch se může odvádět podhledem. Mezery a nezaslepené pozice podporují nežádoucí míchání.

Dohled sleduje teplotu, další podmínky prostředí a únik vody. Záloha chlazení i její napájení musí odpovídat požadované dostupnosti IT.

### Energie, voda a emise

Při provozu centra se porovnává nejen výkon serverů, ale i spotřeba chlazení, vody a dopad výroby energie. Tři běžné ukazatele vztahují provoz ke spotřebě energie samotného IT za stejné posuzované období.

| Ukazatel | Co dělíme spotřebou IT |
|---|---|
| **PUE** (*Power Usage Effectiveness*), energetická účinnost provozu | Celkovou energii datového centra včetně podpůrných systémů. |
| **CUE** (*Carbon Usage Effectiveness*), uhlíková náročnost | Emise spojené s energií datového centra ve zvolené metodice. |
| **WUE** (*Water Usage Effectiveness*), náročnost na vodu | Provozní spotřebu vody v posuzované hranici. |

Úspora energie na chlazení může být vykoupena větší spotřebou vody. Ukazatele proto hodnotíme společně a při porovnání hlídáme hranice měření.

### Konektivita, ochrana a dohled

Konektivita spojuje centrum s okolními sítěmi i zařízení uvnitř centra:

- **Připojení ven:** dvě přípojky nebo dva poskytovatelé pomáhají jen při dostatečné kapacitě a nezávislých trasách bez společného místa selhání.
- **Kabeláž:** strukturované a označené vedení usnadňuje změny a hledání závad. V sále, kde přichází chladný vzduch podlahou, lze vést optiku žlaby nad rozvaděči. Technik se k ní dostane při změnách a kabely méně překážejí proudění pod podlahou.
- **Síť uvnitř centra:** v zapojení **leaf–spine** připojují přepínače leaf servery a každý leaf vede ke každému páteřnímu přepínači spine. Více páteřních přepínačů umožňuje více cest mezi koncovými částmi sítě.

![[imprk-optika-nad-rozvadeci.png|Optické kabely vede žlutý žlab nad rozvaděči. Studený vzduch přichází pod podlahou a stoupá otvory mezi rozvaděči.]]

**Úložná síť SAN** (*Storage Area Network*) propojuje servery s diskovými poli. Server přes ni může přistupovat k blokovému svazku, na němž má uložená data aplikace. Vlastní přístupová pravidla úložné sítě určují, které servery jednotlivé svazky uvidí. [[imprk-uloziste-zalohy-a-obnova#jak-lze-data-ukládat|SAN a síťově připojené úložiště]]

Fyzická ochrana postupně omezuje přístup od hranice areálu až k datovým sálům a jednotlivým prostorům podle oprávnění. Přístupový systém může doplňovat kamerový dohled a evidence vstupů. Požární ochrana zahrnuje detekci, upozornění, oddělení požárních úseků a vhodně navržené hašení; řešení musí zohlednit i bezpečnost osob.

![[imprk-fyzicka-ochrana-dc.png|Brána v oplocení areálu, dveře se čtečkou přístupových karet a datový sál s racky za dveřmi]]

Přístup oprávněného pracovníka také potřebuje kontrolu. Technik může omylem odpojit špatnou větev nebo použít širší oprávnění, než potřebuje. Pomůže označení tras, ověření zásahu před jeho provedením a evidence změn.

Dohled infrastruktury, označovaný také **DCIM** (*Data Center Infrastructure Management*, správa infrastruktury datového centra), soustřeďuje informace o energii, chlazení, prostředí a dalších technologiích. Varování má smysl jen tehdy, je-li určeno, kdo na něj reaguje a jak. Záložní prvek se také pravidelně udržuje a zkouší; samotné zapojení nezaručí úspěšné převzetí provozu.

## Co odlišuje Tier I až IV

Uptime Institute používá čtyři stupně Tier k popisu schopností podpůrné infrastruktury datového centra. Vyšší stupeň přidává vlastnosti předchozích stupňů:

| Stupeň | Rozlišující vlastnost |
|---|---|
| **Tier I** | Základní kapacita a jediná distribuční cesta k IT. Údržba nebo porucha některých prvků může vyžadovat odstávku. |
| **Tier II** | K jediné distribuční cestě přidává redundantní kapacitní komponenty, například v napájení nebo chlazení. |
| **Tier III** | Umožňuje souběžnou údržbu: každý prvek potřebné infrastruktury lze plánovaně vyřadit a udržovat bez přerušení provozu IT, při dodržení podmínek návrhu. |
| **Tier IV** | K souběžné údržbě přidává toleranci jednotlivé poruchy: při jedné uvažované poruše infrastruktury má provoz pokračovat díky nezávislým cestám a potřebné kapacitě. |

Tier III tedy neznamená automatickou toleranci každé neplánované poruchy. Ani Tier IV není slib absolutní bezvýpadkovosti při libovolné kombinaci událostí nebo chyb. Procento dostupnosti či obchodní označení samo o sobě nedokazuje splnění Tier; rozhodují konkrétní vlastnosti infrastruktury a jejich posouzení.

## Certifikace návrhu, zařízení a provozu

Návrh centra, hotové zařízení a jeho každodenní provoz jsou tři různé věci. Certifikace Uptime Institute proto rozlišuje:

- **Certifikace návrhu (Tier Certification of Design Documents)** — posouzení projektové dokumentace vůči požadavkům příslušného stupně. Potvrzuje vlastnosti návrhu, nikoli automaticky správné provedení stavby.
- **Certifikace realizovaného zařízení (Tier Certification of Constructed Facility)** — prověření realizovaného zařízení a jeho funkce, včetně zkoušek. Vztahuje se ke skutečně vybudované infrastruktuře.
- **Certifikace provozní udržitelnosti (Tier Certification of Operational Sustainability)** — hodnocení provozní udržitelnosti, tedy postupů, správy, personálního zajištění a dalších provozních podmínek ovlivňujících schopnost dlouhodobě udržet navržený provoz.

Tyto certifikace se vztahují k centru či jeho infrastruktuře. Individuální profesní kvalifikace, například pro návrháře nebo provozní specialisty, dokládá znalosti konkrétní osoby; není sama o sobě certifikátem datového centra.

## Studie proveditelnosti a životní cyklus

Před stavbou nebo úpravou existující budovy potřebuje investor rozhodnout, zda je záměr proveditelný a za jakých podmínek. Studie proveditelnosti proto spojuje technické, bezpečnostní, finanční a provozní požadavky. Typicky postupuje od požadovaných služeb a dostupnosti přes analýzy k návrhu, specifikaci, rámcovému rozpočtu a jednoznačnému doporučení.

Studie se věnuje zejména těmto otázkám:

- **Lokalita:** hrozí záplavy nebo rizika z okolního průmyslu a dopravy? Jsou dostupné přívod energie, nezávislá konektivita a přístup pro obsluhu a dodávky?
- **Stávající budova:** vyhovují stav konstrukce, nosnost podlah, prostor pro technologie a vedení tras?
- **Návrh:** jak budou uspořádány sály, chlazení, napájení, požární a fyzická ochrana, kabeláž a dohled?
- **Rozpočet:** kolik stojí stavba, technologie, projekt a provozní zajištění?

Rizika se mění během životního cyklu:

- **Příprava:** může chybět vhodná lokalita nebo realistický rozpočet.
- **Realizace:** selhat může koordinace dodavatelů.
- **Provoz:** mohou chybět vyškolení lidé či prostředky na údržbu. Pokud si prostor a služby objedná méně zákazníků, příjmy nemusejí pokrýt stálé náklady na provoz a dohled.

Posouzení zahrnuje aktiva, hrozby, pravděpodobnost a dopad, odpovědnosti i obnovu. Provoz vyžaduje průběžnou dokumentaci, revize, školení a zkoušky. [[imprk-prumyslove-site-a-odolnost|Odolnost sítí]] rozvádí redundanci, společné body selhání a záložní napájení.

## Reference

- [Uptime Institute: Tier Certification](https://uptimeinstitute.com/tier-certification)
- [U.S. Department of Energy: energetická účinnost datových center](https://www.energy.gov/sites/default/files/2024-07/best-practice-guide-data-center-design.pdf)

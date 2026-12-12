---
title: "Cloud a ochrana dat"
course: imprk
type: topic
tags: [imprk, cloud, ochrana-dat]
sources: []
created: 2026-12-11
updated: 2026-12-12
---
# Cloud a ochrana dat

Firma si pronajme aplikaci pro sdílení dokumentů. Servery provozuje poskytovatel, ale firma stále rozhoduje, kdo smí dokumenty číst a upravovat. Cloud poskytuje výpočetní prostředky jako služby; rozdělení odpovědnosti závisí na konkrétní službě.

![[imprk-cloud-a-ochrana-dat.mp4|Výukové video · 3 min 37 s]]

## Modely cloudových služeb

U cloudu je užitečné rozlišit, **co** poskytovatel dodává a **komu** je prostředí určeno. Model služby určuje hranici správy:

| Model | Co zákazník dostává | Co zákazník obvykle stále řeší |
|---|---|---|
| **IaaS** (*Infrastructure as a Service*) — infrastruktura jako služba | Výpočetní prostředky, síť a úložiště, například virtuální server | Svůj operační systém, aplikace, data a jejich nastavení |
| **PaaS** (*Platform as a Service*) — platforma jako služba | Prostředí pro vývoj a provoz aplikací | Aplikaci, data a přístupy v rozsahu služby |
| **SaaS** (*Software as a Service*) — software jako služba | Hotovou aplikaci | Uživatele, oprávnění a zacházení se svými daty |

Přesné rozdělení se řídí konkrétní službou a smlouvou. Prostředí může být:

- **Veřejné:** službu využívá více zákazníků.
- **Soukromé:** je určeno jedné organizaci.
- **Komunitní:** slouží skupině organizací se společnými požadavky.
- **Hybridní:** propojuje různá cloudová prostředí.

Podrobnosti rozvádí [[cloud-computing|cloud computing]].

Při výběru firma zvažuje obě strany:

- **Přínos:** může pružněji měnit kapacitu a využít provozní i bezpečnostní schopnosti poskytovatele.
- **Závislost:** potřebuje konektivitu a je vázána limity, cenou a podmínkami ukončení služby dodavatele.

Náklady ani bezpečnost nejsou automaticky lepší; záleží na konkrétní službě a jejím nastavení.

## Ochrana cloudového prostředí a sdílená odpovědnost

U aplikace pro dokumenty poskytovatel obvykle chrání fyzickou infrastrukturu a vrstvy služby, které provozuje. Firma spravuje svěřené identity, nastavení a data podle možností služby. Kdo například aktualizuje systém, zaznamenává události a zálohuje, musí vyplývat ze smlouvy a dokumentace.

U IaaS zákazník zpravidla řeší více povinností kolem systému než u hotové aplikace SaaS. **Bezpečnost je společná práce obou stran.**

![[imprk-cloud-a-ochrana-dat.png|Sdílená odpovědnost poskytovatele a zákazníka za cloud a ochranu dat]]

Základ tvoří několik navazujících opatření:

- **Izolace zákazníků:** poskytovatel odděluje prostředky a data různých zákazníků (*tenantů*). Síťová segmentace a pravidla přístupu omezují i komunikaci uvnitř prostředí zákazníka.
- **Identity a přístupy:** ověřit identitu, přidělit jen nezbytná oprávnění podle rolí, chránit správcovské účty a používat vícefaktorové ověření. Práva pravidelně kontrolovat a při odchodu osoby odebrat.
- **Ochrana komunikace a dat:** šifrovat přenos i uložená citlivá data, chránit klíče a certifikáty. Šifrování nenapraví situaci, kdy oprávnění umožní nepovolané osobě přístup k datům nebo klíčům.
- **Dohled a reakce:** zaznamenávat a vyhodnocovat bezpečnostní události, spravovat konfiguraci a zranitelnosti, aktualizovat vrstvy v odpovědnosti zákazníka a mít dohodnutý postup při incidentu.
- **Fyzická a organizační ochrana:** posoudit umístění a zabezpečení datového centra, napájení, konektivitu, kontrolu přístupu, pravidla pracovníků a postupy poskytovatele.

Síťová ochrana může zahrnovat firewall, oddělené virtuální sítě, detekci či prevenci průniku a šifrované spojení. Hloubková kontrola komunikace závisí na podporovaném protokolu a dostupnosti čitelného obsahu. Samotné oddělení sítě ani jediný bezpečnostní produkt nenahrazují řízení identit a dohled.

## Jak chránit data v cloudu

Dokument potřebuje ochranu při přenosu, uložení i používání. Cílem je **důvěrnost** před nepovolanými osobami, **integrita** proti nežádoucí změně a **dostupnost** pro oprávněnou práci.

- **Při přenosu** používat vhodné šifrované spojení a ověřovat protistranu. Správa certifikátů a klíčů je součástí řešení.
- **Při uložení** zapnout odpovídající šifrování, oddělit data zákazníků a omezit přístup. Určit, kdo klíče vlastní, spravuje a může použít, a jak se obnoví při ztrátě.
- **Při zpracování** řídit oprávnění aplikace a správců, chránit prostředí a sledovat neobvyklé operace. Data nejsou obecně po celou dobu zpracování automaticky šifrovaná.
- **Pro obnovu** stanovit četnost, historii a umístění záloh, chránit je před smazáním či změnou a pravidelně zkoušet obnovení dat i služby. Replikace pomáhá dostupnosti, ale může přenést i chybu nebo smazání; sama není zálohou.
- **Rozdělení odpovědnosti:** konkrétně určit, kdo nastavuje ochranu, spravuje klíče a práva, kontroluje zálohy, oznamuje incident a provádí obnovu. Tyto úkoly nesmí zůstat mezi stranami bez vlastníka.

Pomoci může i prevence úniku dat (**DLP**, *Data Loss Prevention*), která podle nastavených pravidel sleduje nebo omezuje nežádoucí předání citlivého obsahu. Účinnost závisí na správném nastavení a dalších opatřeních. Podrobnosti typů záloh a ověřování obnovy rozvádí [[imprk-uloziste-zalohy-a-obnova|úložiště, zálohy a obnova]].

### Bezpečnost cloudové služby a ochrana osobních údajů

U pronajaté aplikace pro dokumenty řešíme dvě otázky:

- **ISO/IEC 27017** popisuje bezpečnostní opatření pro cloudové služby. Pomáhá určit, kdo například spravuje přístupová oprávnění a kdo chrání vrstvy, na kterých aplikace běží.
- **ISO/IEC 27018** se zaměřuje na ochranu osobně identifikovatelných údajů (**PII**, *Personally Identifiable Information*), když je poskytovatel veřejného cloudu zpracovává pro zákazníka. U dokumentů s údaji o zaměstnancích řešíme například, jak má poskytovatel chránit tyto údaje a zacházet s nimi podle pokynů zákazníka.

## SLA a kontrola poskytovatele

### Bezpečnostní pravidla služby

**Zákazník musí při používání služby dodržovat bezpečnostní politiku poskytovatele.** Před nasazením úložiště proto zjistí, co musí upravit ve vlastním provozu. Poskytovatel může například vyžadovat vícefaktorové ověření správců a stanovit pravidla pro správu šifrovacích klíčů. Zákazník jim přizpůsobí účty i práci svých správců.

### Smlouva a zkouška služby

**SLA** (*Service Level Agreement*, dohoda o úrovni služby) vymezuje dohodnutou úroveň služby. Před nasazením i průběžně firma prověřuje:

- **Dostupnost a podporu:** co se měří, jak se hlásí a řeší výpadek, jaká podpora je dostupná a jaké jsou důsledky nedodržení.
- **Data a ochranu:** kde jsou data a kopie, kteří subdodavatelé se zapojují, jaké platí požadavky na ochranu a jaké existují auditní doklady.
- **Změnu a ukončení:** jak proběhne migrace a vrácení či odstranění dat.
- **Praktickou funkci:** v malém pilotním provozu si tým vyzkouší běžnou práci, správu přístupů i obnovu dat. Ukáže se, které postupy musí firma změnit a koho zaškolit.

SLA samo o sobě neobnoví data ani nezajistí cestu mezi uživatelem a cloudem.

## Bezpečnost jako služba

**SecaaS** (*Security as a Service*) znamená poskytování bezpečnostní funkce jako služby. Může jít například o správu identit, ochranu webu a pošty, DLP, sběr a vyhodnocování bezpečnostních událostí (**SIEM**, *Security Information and Event Management*, správa bezpečnostních informací a událostí), šifrování, síťovou ochranu či podporu obnovy po havárii. Služba může snížit nároky na vlastní infrastrukturu, ale organizace musí určit její rozsah, nastavit ji a řešit také hrozby na svých koncových zařízeních.

Další příklady jsou zálohování jako služba, správa klíčů jako služba nebo firewall jako služba. **NaaS** (*Network as a Service*, síť jako služba) poskytuje síťové funkce jako službu; není samo o sobě totožné s bezpečnostním modelem přístupu. U všech těchto nabídek rozhoduje konkrétní smlouva a schopnost navázat službu na procesy zákazníka.

## Reference

- [ISO/IEC 27017 — bezpečnost cloudových služeb](https://committee.iso.org/standard/27017)
- [ISO/IEC 27018 — ochrana osobně identifikovatelných údajů ve veřejných cloudech](https://www.iso.org/standard/27018)

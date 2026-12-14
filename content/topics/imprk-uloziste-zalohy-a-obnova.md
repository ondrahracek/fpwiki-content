---
title: "Úložiště, zálohy a obnova"
course: imprk
type: topic
tags: [imprk, zalohovani, uloziste]
sources: []
created: 2026-12-11
updated: 2026-12-13
---
# Úložiště, zálohy a obnova

Zaměstnanec omylem smaže sdílený dokument. Aby ho firma získala zpět, potřebuje použitelnou kopii a postup obnovy. Volba úložiště, zálohování a plánu obnovy vychází z významu dat a požadované dostupnosti služby.

![[imprk-uloziste-zalohy-a-obnova.mp4|Výukové video · 4 min 5 s]]

## Jak lze data ukládat

| Přístup | Co používá aplikace | K čemu se hodí |
|---|---|---|
| Souborové úložiště | Soubory a adresáře | Sdílené dokumenty a běžná práce se soubory |
| Blokové úložiště | Adresované bloky, z nichž systém sestaví svazek | Disky serverů a aplikace vyžadující blokový přístup |
| Objektové úložiště | Objekty s daty, identifikátorem a metadaty | Rozsáhlé soubory a data dostupná prostřednictvím rozhraní služby |

**NAS** (*Network Attached Storage*) je síťově připojené úložiště, které typicky poskytuje sdílené soubory. **SAN** (*Storage Area Network*) je úložná síť. Propojuje servery s úložišti, která jim často poskytují blokové svazky.

![[imprk-nas-a-san.png|U NAS pracuje počítač se sdílenými soubory. V příkladu SAN přistupuje server přes úložnou síť k diskovým blokům na poli.]]

SAN může používat například Fibre Channel nebo **iSCSI** (*Internet Small Computer System Interface*, rozhraní pro přístup k úložišti přes síť). Volba závisí na požadovaném výkonu, dostupnosti, správě a nákladech. NAS chráníme jako samostatné síťové zařízení s vlastní správou a účty. U SAN navíc oddělujeme provoz úložné sítě a určujeme, které servery smějí přistupovat ke konkrétním svazkům.

U **STaaS** (*Storage as a Service*, úložiště jako služba) si firma pronajímá úložný prostor.

U **SDS** (*Software-Defined Storage*, softwarově definované úložiště) spravuje kapacitu software oddělený od konkrétního hardwaru. Může třeba sdružit kapacitu více zařízení a přidělovat ji aplikacím z jednoho místa.

## Bezpečnost a správa úložiště

Správa úložiště začíná evidencí dat a jejich vlastníků. Podle významu dat stanovíme ochranu a dobu uchování. Po jejím uplynutí lze data nebo média bezpečně vyřadit.

**ROT** (*Redundant, Obsolete, Trivial*) označuje nadbytečná, zastaralá a bezvýznamná data.

Ochrana zahrnuje několik navazujících opatření:

- **Přístupy:** role a nejmenší potřebná oprávnění, zvláštní ochranu správců a vícefaktorové ověření.
- **Data:** šifrování při uložení i přenosu a správu klíčů. Záložní kopie potřebují ochranu odpovídající citlivosti originálu.
- **Provoz:** aktualizace, omezení nepotřebných služeb, segmentaci sítě a dohled nad událostmi.
- **Kontrolu:** sledování kapacity, výkonu a dostupnosti i zkoušky obnovy.

Zabezpečení médií, správy úložiště a dat popisuje **ISO/IEC 27040**. Doporučení **NIST SP 800-209** zahrnují také oddělení úložné infrastruktury, ochranu dat a ověřování obnovy.

## Záloha, replikace a archiv

- **Záloha** je kopie určená k obnově dat po smazání, poškození nebo havárii.
- **Replikace** přenáší data do dalšího systému kvůli dostupnosti nebo převzetí provozu. Chybná změna či smazání se však mohou přenést také, proto replikace sama nenahrazuje nezávislou zálohu.
- **Archivace** uchovává a zpřístupňuje historická data podle pravidel po potřebnou dobu. Má jiný účel než rychlá obnova aktuálního provozu.
- **Redundance**, například další disk nebo zařízení, umožňuje překonat některé poruchy. Ani RAID (*Redundant Array of Independent Disks*, redundantní pole nezávislých disků) nenahrazuje zálohu proti smazání nebo napadení.

## Pravidlo 3-2-1-1-0

![[imprk-zaloha-32110.png|Tři kopie dat na dvou typech médií, jedna mimo lokalitu, jedna offline či neměnná a ověřená obnova]]

Základní pravidlo **3-2-1** tvoří první tři body. Rozšíření **3-2-1-1-0** přidává ochranu jedné kopie proti změně a požadavek na ověření obnovy.

1. **3 kopie** dat včetně provozní kopie.
2. **2 různé typy médií** pro snížení společného rizika, například disk a páska.
3. **1 kopie mimo lokalitu**, aby místní havárie nezasáhla všechny kopie.
4. **1 kopie offline nebo neměnná**, chráněná před běžně dostupnými změnami; může být zároveň kopií mimo lokalitu, pokud splňuje obě podmínky.
5. **0 chyb při ověření obnovitelnosti**. Při zkoušce obnovíme kopii a zkontrolujeme, že soubory jdou přečíst.

Počet kopií říká, jak jsou zálohy rozložené. Jejich použitelnost ukáže až obnova. U sdíleného úložiště zkusíme třeba otevřít obnovený dokument a obnovit přístup lidem, kteří s ním pracují.

## Úplná, přírůstková a diferenciální záloha

| Typ | Co ukládá | Co je potřeba při obnově |
|---|---|---|
| Úplná | Vybraný celek dat | Příslušná úplná záloha |
| Přírůstková | Změny od poslední zálohy | Úplná záloha a navazující přírůstky |
| Diferenciální | Změny od poslední úplné zálohy | Úplná záloha a poslední požadovaná diferenciální záloha |

V pondělí pořídíme úplnou zálohu, v úterý a ve středu další kopii zvoleným způsobem. Chceme obnovit středeční stav.

- U **přírůstkové** varianty potřebujeme úplnou zálohu a oba přírůstky v pořadí. Ukládají obvykle méně změn, ale obnova závisí na celém řetězci.
- U **diferenciální** varianty potřebujeme úplnou a druhou diferenciální zálohu. Diferenciální kopie se může s časem od úplné zálohy zvětšovat.

![[imprk-obnova-z-prirustku-a-rozdilu.png|Ke středeční obnově z přírůstků potřebujeme plnou kopii z pondělí a úterní i středeční přírůstek. U diferenciální varianty stačí pondělní plná a středeční diferenciální kopie.]]

Výběr ovlivňuje prostor, doba zálohování, rychlost obnovy a požadovaná historie. **Zálohovací okno** je čas vyhrazený či potřebný pro vytvoření zálohy.

## Cíle a plán obnovy

Při výpadku sdíleného úložiště potřebujeme vědět, jak starou kopii ještě přijmeme a kdy musí služba opět fungovat. V čase sledujeme:

- **RPO** (*Recovery Point Objective*, cílový bod obnovy). Jak starý stav dat ještě můžeme přijmout? RPO měříme zpět od okamžiku výpadku.
- **RTO** (*Recovery Time Objective*, cílová doba obnovy). Do kdy po výpadku má být služba technicky zprovozněná?
- **WRT** (*Work Recovery Time*, doba návratu k práci). Kolik času pak zabere třeba kontrola a doplnění práce?
- **MTD** (*Maximum Tolerable Downtime*, maximální tolerovatelná doba výpadku). Do tohoto limitu se musí vejít technická obnova i navazující práce.

S RPO porovnáme stáří poslední použitelné kopie v okamžiku výpadku. S RTO porovnáme dobu, za kterou se službu podařilo zprovoznit.

![[imprk-cas-obnovy.png|Mez RPO leží před výpadkem. RTO běží od výpadku do cíle technické obnovy. Navazuje WRT pro návrat k práci.]]

Plán obnovy po havárii (**DR**, *Disaster Recovery*) stanoví priority služeb, odpovědné osoby, umístění kopií, závislosti a pořadí spouštění. Při obnově rozhoduje rozsah poruchy:

- **Částečný výpadek:** může postačit místní obnova.
- **Ztráta lokality:** je potřebná kopie i prostředí jinde.

**Failover** je převzetí provozu náhradním prostředím. **Failback** je řízený návrat do původního prostředí.

Náhradní pracoviště se liší v tom, co je před výpadkem připravené.

- **Studené místo** vyžaduje zprovoznit vybavení nebo doplnit chybějící prostředí.
- **Teplé či horké místo** má více prostředků připravených dopředu. Obnova stále závisí na stavu dat, dostupnosti sítě a postupu spuštění.
- **Replikace a automatizované převzetí** zkracují obnovu, pokud v náhradním prostředí už čekají aktuální data a je připravená potřebná kapacita.

Tato stupnice popisuje strategii obnovy. Tier popisuje podpůrnou infrastrukturu [[imprk-datova-centra|datového centra]].

## Zálohování a obnova jako služba

**BUaaS/BaaS** (*Backup as a Service*, zálohování jako služba) poskytuje zálohování; **DRaaS** (*Disaster Recovery as a Service*, obnova po havárii jako služba) poskytuje prostředky či procesy pro obnovu po havárii. Zálohovat lze z vlastního prostředí do cloudu i mezi cloudovými službami. Samotné cloudové úložiště se synchronizací ještě nemusí poskytovat historii a obnovu odpovídající zálohovací politice.

U **Storage as a Service** si firma pronajímá prostor. Pokud si nesjedná další službu, zálohování a zkoušky obnovy zajišťuje sama. **Backup as a Service** přebírá sjednané zálohovací úlohy. Ve smlouvě musí být jasné, zda poskytovatel také ověřuje použitelnost kopií nebo provádí obnovu a co zůstává na firmě.

Když se všechna data obnovují přes internet, kapacita linky ovlivní, zda se přenos vejde do RTO. Rozdělení odpovědnosti a smluvní podmínky rozvádí [[imprk-cloud-a-ochrana-dat|cloud a ochrana dat]].

## Reference

- [ISO/IEC 27040 — zabezpečení úložišť](https://www.iso.org/standard/80194.html)
- [NIST SP 800-209 — doporučení pro bezpečnost úložné infrastruktury](https://csrc.nist.gov/pubs/sp/800/209/final)

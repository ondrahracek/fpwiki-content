---
title: "Virtualizace a kontejnery"
course: imprk
type: topic
tags: [imprk, virtualizace, kontejnery]
sources: []
created: 2026-12-11
updated: 2026-12-12
---
# Virtualizace a kontejnery

Na jednom fyzickém serveru může běžet účetní aplikace i samostatný web. Virtualizace pro ně vytváří oddělené virtuální počítače; kontejnery oddělují aplikace při sdílení jádra operačního systému. Obě možnosti vytvářejí společné vrstvy, které potřebují ochranu.

![[imprk-virtualizace-a-kontejnery.mp4|Výukové video · 5 min 20 s]]

![[imprk-virtualizace-a-kontejnery.png|Virtuální stroje s vlastními systémy a kontejnery se sdíleným jádrem]]

## Co dělá hypervizor

Účetní aplikaci a web můžeme umístit do dvou virtuálních strojů. Každý se chová jako samostatný počítač s vlastním hostovaným operačním systémem a aplikacemi.

**Hypervizor** tyto virtuální stroje (VM, *Virtual Machines*) vytváří a spravuje. Přiděluje jim prostředky fyzického hostitele a zprostředkovává přístup k hardwaru. Na jednom serveru tak mohou běžet různé systémy, aniž by každá služba potřebovala vlastní hardware.

- **Typ 1, nativní:** hypervizor běží přímo nad hardwarem. Virtuální stroje běží nad ním; správa může využívat samostatné rozhraní či systém.
- **Typ 2, hostovaný:** hypervizor běží jako software v hostitelském operačním systému. Nad ním pak fungují virtuální stroje s vlastními systémy.

Virtualizovat lze servery i pracovní počítače; prostředí může zahrnovat jeden nebo více fyzických serverů. Vedle hypervizoru a VM je důležitá také síť, úložiště a správa. Soustředění více služeb usnadní využití prostředků, ale porucha společného hostitele může zasáhnout více služeb najednou.

## Ochrana hypervizoru, strojů a správy

Oddělení účetního stroje a webu snižuje jejich vzájemné ovlivnění. Pokud však někdo ovládne společný hypervizor nebo jeho správu, může ohrozit oba.

**Ochrana musí fungovat i uvnitř virtualizovaného prostředí.** Když web a účetní stroj komunikují přes virtuální přepínač na stejném hostiteli, pakety mohou zůstat uvnitř serveru. Fyzický firewall na výstupu ze serveru je v takovém případě neuvidí. Virtuální síť proto potřebuje vlastní oddělení, řízení povolené komunikace a dohled, například pomocí virtuálního firewallu.

![[imprk-provoz-mezi-virtualnimi-stroji.png|Webový a účetní virtuální stroj komunikují přes virtuální firewall uvnitř fyzického serveru. Fyzický firewall sleduje provoz na odděleném spoji ven.]]

Ochrana pokrývá také hostitele, správu a jednotlivé stroje:

- aktualizovat hypervizor, správu i operační systémy a aplikace uvnitř VM; sledovat zranitelnosti a plánovat jejich nápravu;
- přístup ke správě oddělit od běžného provozu, omezit jej na oprávněné osoby a přidělit jen potřebná práva;
- chránit obrazy virtuálních strojů, konfigurace a snapshoty před neoprávněnou změnou či čtením a prověřit aktualizace před opětovným spuštěním dlouho nepoužívaného stroje;
- zálohovat data i konfiguraci a zkoušet obnovu každé důležité služby. Snapshot zachycuje stav stroje v určitém okamžiku, ale sám o sobě nemusí být nezávislou zálohou.

VM spolu sdílejí výkon, paměť a úložiště. Současné náročné operace proto mohou zpomalit další služby. Při přesunu VM je třeba chránit i jeho data a ověřit, že cílové prostředí odpovídá požadované úrovni důvěry.

## Obnova virtuálního prostředí po havárii

Po poruše hostitele potřebujeme zprovoznit účetní aplikaci. Její virtuální stroj může nastartovat, ale bez přístupu k databázi služba nefunguje. **DR** (*Disaster Recovery*, obnova po havárii) proto plánuje obnovu služby včetně virtuálních strojů, sítě a správy, na kterých závisí.

1. Připravíme náhradního hostitele, přístup ke správě, úložiště a virtuální síť včetně příslušných bezpečnostních pravidel.
2. Obnovíme potřebné stroje a jejich data. Pořadí vychází ze závislostí. V tomto příkladu zprovozníme databázi před účetní aplikací.
3. Ověříme funkci celé služby. Zkusíme se přihlásit a načíst účetní záznam, abychom ověřili i spojení s databází a použitelnost obnovených dat.

Kopie konfigurace i dat musí být dostupné po ztrátě původního hostitele. Cíle, pořadí a ověření času obnovy rozvádí [[imprk-uloziste-zalohy-a-obnova#cíle-a-plán-obnovy|plán obnovy]].

## Kontejnery a Docker

Aplikaci s potřebnými knihovnami a soubory lze připravit také pro **kontejner**. Na jednom hostiteli kontejnery sdílejí jádro hostitelského operačního systému; každý tedy nepotřebuje vlastní celé jádro. To umožňuje úspornější provoz a přenos mezi kompatibilními prostředími.

Sdílené jádro je zároveň společnou bezpečnostní hranicí. Izolace kontejnerů není absolutní zárukou.

Docker je platforma pro sestavení, distribuci a spuštění kontejnerů. Je užitečné rozlišovat:

1. **Dockerfile** obsahuje pokyny k sestavení.
2. **Image (kontejnerový obraz)** je výsledek sestavení. Obsahuje soubory aplikace, její závislosti a výchozí nastavení pro spuštění. Image lze uložit do registru a odtud ji stáhnout.
3. **Kontejner** je instance vytvořená z image. Z jedné image můžeš vytvořit a spustit několik samostatných kontejnerů.

Přenositelnost závisí na operačním systému, konfiguraci a okolních službách. Pro bezpečný provoz je třeba:

- udržovat image a kontrolovat jejich původ a zranitelnosti;
- omezovat oprávnění kontejnerů a chránit přístup k registru i správě;
- pro data, která mají přežít životnost kontejneru, zajistit spravované úložiště, například připojený svazek (*volume*).

## Orchestrace kontejnerů

Pokud aplikaci tvoří mnoho kontejnerů na více strojích, ruční spouštění a sledování je obtížné. **Orchestrace** automatizuje nasazení, koordinaci a správu aplikací. Kubernetes je příklad orchestrátoru: správce stanoví požadovaný stav a systém průběžně porovnává skutečnost se zadáním. Při selhání může zajistit náhradní repliku, pokud má dostupné prostředky a vhodnou konfiguraci.

- **Cluster** je soustava uzlů; pracovní **uzel** poskytuje prostředky pro běh aplikací.
- **Pod** je jednotka nasazení obsahující jeden nebo více společně nasazených kontejnerů.
- Řídicí část plánuje a koordinuje stav; **kubelet** na pracovním uzlu zajišťuje běh podů. Úložiště **etcd** uchovává údaje o stavu clusteru.
- Svazek umožňuje předat aplikaci úložiště oddělené od samotného procesu kontejneru.

Orchestrace pomáhá škálovat počet replik a obnovovat provoz, avšak sama nezaručuje dostupnost dat ani bezpečnost. Řídicí rozhraní, uzly, image, síťová komunikace i uložený stav potřebují ochranu a omezená oprávnění. **CaaS** (*Containers as a Service*, kontejnery jako služba) nabízí kontejnerovou platformu jako službu; rozdělení provozu a ochrany mezi zákazníka a poskytovatele závisí na konkrétní službě.

## Reference

- [NIST SP 800-125B — ochrana virtuálních strojů v síti](https://csrc.nist.gov/pubs/sp/800/125/b/final)
- [Docker Docs — image a kontejnery](https://docs.docker.com/learn/content/what-is-a-container/)

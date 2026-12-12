---
title: "Průmyslový Ethernet a síťové prostředí"
course: imprk
type: topic
tags: [imprk, ethernet]
sources: []
created: 2026-12-11
updated: 2026-12-12
---
# Průmyslový Ethernet a síťové prostředí

Snímač u lisu změří rozměr dílu. Údaj má dorazit do dispečinku, i když se u stroje třese kabel nebo kolem létá prach. **Průmyslový Ethernet** využívá ethernetovou komunikaci v takovém provozu. Při návrhu se zohledňuje prostředí, požadovaná odezva a dostupnost celé trasy.

![[imprk-prumyslovy-ethernet.mp4|Výukové video · 3 min 10 s]]

## MICE a automatizační ostrůvek

**MICE** rozděluje vnější vlivy na čtyři samostatně hodnocené oblasti. Každá se označuje třídou 1 až 3 podle rostoucí náročnosti prostředí:

| Oblast | Co sleduje |
|---|---|
| M – *Mechanical*, mechanické vlivy | Například vibrace a nárazy. |
| I – *Ingress*, vnikání | Vniknutí vody a pevných částic. |
| C – *Climatic/Chemical*, klimatické a chemické vlivy | Například teplotu, vlhkost a působení chemických látek. |
| E – *Electromagnetic*, elektromagnetické vlivy | Rušení, které může ovlivnit elektrický přenos. |

![[imprk-mice.png|Příklady vlivů MICE v hale. Vibrace lisu, voda a prach na skříni, teplota a chemikálie, elektromagnetické rušení od motoru.]]

Sleduj kabel od chráněného rozvaděče přes halu až k lisu. **Automatizační ostrůvek** je část instalace přímo kolem stroje a jeho automatizačních zařízení. Právě u stroje může kabel vycházet z chráněného vedení do místa s vibracemi, prachem nebo vodou.

![[imprk-automatizacni-ostruvek.png|Kabel vede z chráněného rozvaděče přes výrobní halu a kolem ovládacího panelu až do vyznačeného automatizačního ostrůvku s lisem.]]

Příklad členění výrobního prostředí podle náročnosti:

| Část provozu | Orientační třídy |
|---|---|
| Základní výrobní úroveň | 1 nebo 2 |
| Pracovní oblast | 2 nebo 3 |
| Automatizační ostrůvek přímo u strojů | 3 |

U skutečné trasy se posuzuje každý ze čtyř vlivů zvlášť. Podle výsledku se vybírá kabel, konektor, ochrana a vedení každého úseku.

## Fyzická vrstva L1

Stroj posílá naměřenou hodnotu do dispečinku. Nejprve se informace musí fyzicky dostat k dalšímu zařízení. **Fyzická vrstva L1** zajišťuje přenos signálu: patří sem kabely, konektory, optická a elektrická rozhraní i převodníky mezi médii.

- **Měděný kabel** přenáší elektrický signál. Podle prostředí je třeba řešit rušení, stínění a provedení celé trasy.
- **Optické vlákno** vede světlo. Není samo citlivé na elektromagnetické rušení jako metalický spoj.

Při volbě záleží také na vzdálenosti, instalaci a provedení zařízení.

U stroje lze použít například robustní konektor M12 nebo chráněný ethernetový konektor běžně označovaný **RJ45**. Písmena **RJ** pocházejí z *Registered Jack*. Konektor musí odpovídat prostředí i protikusu; pouhý výběr odolného kabelu nezajistí odolnost celého spoje. Vedle vody a prachu se posuzuje ohyb, tah, vibrace, teplota a působení olejů či chemikálií. V rozvaděči a přímo u stroje mohou být potřeby rozdílné.

**PoE** (*Power over Ethernet*, napájení po Ethernetu) umožňuje po vhodném ethernetovém kabelu kromě dat přivést také napájení kompatibilnímu zařízení. Dostupný výkon a způsob zapojení závisejí na použité variantě a konkrétních zařízeních. Mediakonvertor propojí například metalickou a optickou část trasy. Převodník sériové komunikace na **TCP/IP** (*Transmission Control Protocol / Internet Protocol*, protokoly pro přenos dat v IP sítích) naproti tomu řeší také odlišné komunikační rozhraní a kontext.

Předem navrženou odolnost zajistí například kabel konstruovaný s armováním. Dodatečné zodolnění vznikne vhodným přídavným opatřením, například ochranou konektoru či kabelové trasy. Při výběru se posuzuje konkrétní namáhání a zůstávající slabá místa.

## Linková vrstva L2

Po kabelu dorazí údaj ze stroje do přepínače. Ten potřebuje rozhodnout, kterým ze svých portů jej poslat dál v místní síti. K tomu používá linková vrstva **rámec** a adresu **MAC** (*Media Access Control*, adresa síťového rozhraní).

Přepínač neboli **switch** se učí, které MAC adresy jsou dosažitelné přes jeho porty. Podle cílové MAC adresy pak rámec předá příslušným portem. Při neznámém cíli jej může rozeslat do příslušného segmentu. Pro cestu do jiné sítě je navíc potřeba síťová adresa a směrování.

Průmyslový switch může být na liště v rozvaděči nebo ve zodolněném provedení blízko stroje. Podle potřeb provozu vybíráme:

- **Řiditelný switch** dovoluje nastavení a dohled. Správce může sledovat porty, oddělit provoz do **VLAN** (*Virtual Local Area Network*, virtuální místní síť) a podle podpory nastavit redundantní spojení.
- **Neřízený switch** nabízí jednodušší připojení bez těchto možností správy.

Konkrétní funkce závisejí na zařízení a jeho nastavení.

## Síťová vrstva L3

Dispečink může být v jiné síti než stroj. **IP** (*Internet Protocol*, internetový protokol) dává paketu adresu cíle, podle které lze rozhodnout o cestě mezi sítěmi. Směrovač neboli **router**, případně switch s funkcí L3, vybírá další cestu podle cílové IP adresy a směrovacích informací.

Na jednotlivém úseku se IP paket přenáší v ethernetovém rámci. Switch na L2 předává rámec podle MAC adresy; router na L3 používá IP adresu k cestě mezi sítěmi.

![[imprk-vrstvy-ethernetu.png|Kabel s RJ45 pro L1, přepínač pro L2 a směrovač pro L3. V datové části ethernetového rámce je paket IP.]]

Směrování samo nerozhoduje o všech oprávněních. Na hranici sítí lze pravidly firewallu omezit, jaká komunikace smí projít. Podrobnější rozdělení provozu řeší [[imprk-prumyslove-bezpecnostni-zony|průmyslové bezpečnostní zóny]].

## Protokoly a časové požadavky

Ve výrobě nestačí vědět, že zpráva někdy dorazí: u některých úloh musí dorazit v předvídatelném čase. **Komunikace v reálném čase** se posuzuje podle časové potřeby dané úlohy. Deterministické chování znamená předvídatelnost doručení v daných mezích, ne automaticky nejvyšší přenosovou rychlost.

Průmyslové protokoly určují, jak zařízení organizují a interpretují data. Mezi příklady patří **EtherCAT** (*Ethernet for Control Automation Technology*), **PROFINET** (*Process Field Network*) a **EtherNet/IP** (*Ethernet Industrial Protocol*). Dalšími jsou Modbus TCP a Ethernet POWERLINK. Liší se způsobem práce i podporou zařízení; samotný ethernetový konektor nezaručuje jejich vzájemnou kompatibilitu. POWERLINK například rozlišuje časově řízený přenos procesních dat a asynchronní komunikaci. Při výběru se ověřuje podpora koncových zařízení, časové nároky a chování při poruše.

**TSN** (*Time-Sensitive Networking*, časově citlivá síťová komunikace) je skupina standardů IEEE 802.1. **IEEE** je *Institute of Electrical and Electronics Engineers*, odborná organizace pro elektrotechniku a elektroniku. TSN slouží pro předvídatelný přenos v Ethernetu. Podle požadavků může spojit synchronizovaný čas, plánování vysílání a omezení provozu, aby kritická data měla ohraničené zpoždění. Běžný Ethernet ani samotná synchronizace času takovou vlastnost automaticky nezajistí.

## Dohled a dostupnost sítě

Pokud dispečink přestane dostávat údaj ze stroje, dohled může upozornit na poruchu portu nebo změnu topologie. Řiditelná zařízení poskytují údaje pro mapu sítě a alarmy. Propojení dohledu s provozním systémem pomáhá spojit síťovou poruchu se ztrátou měření.

Mapa sama neprokáže, že komunikace po výpadku pokračuje. Funkci náhradní cesty je potřeba vyzkoušet.

Při návrhu se zvažují vhodné alternativní cesty, napájení i společné závislosti. Podrobněji je rozebírá [[imprk-prumyslove-site-a-odolnost|odolnost průmyslových sítí]]. Komunikační infrastruktura zároveň přivádí data k [[imprk-scada|systému pro dohled a sběr dat]].

## Reference

- [IEEE 802.1 — Time-Sensitive Networking](https://1.ieee802.org/tsn/)
- [EtherCAT Technology Group — principy EtherCAT](https://www.ethercat.org/en/technology.html)
- [PROFIBUS & PROFINET International — popis PROFINET](https://www.profinet.com/profinet-explained/technology-description)
- [Rockwell Automation — EtherNet/IP v průmyslové automatizaci](https://literature.rockwellautomation.com/idc/groups/literature/documents/sg/1756-sg002_-en-p.pdf)

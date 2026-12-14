---
title: "SCADA a řízení průmyslových procesů"
course: imprk
type: topic
tags: [imprk, scada]
sources: []
created: 2026-12-11
updated: 2026-12-14
---
# SCADA a řízení průmyslových procesů

Provozovatel vodárenské sítě potřebuje vidět stav čerpadel, hladiny a poruchy i na vzdálených místech. Nemusí přitom sedět u každého stroje: místní řídicí jednotky sbírají údaje a přes komunikační síť je poskytují dohledovému systému. Ten je představí obsluze a podle oprávnění umožní poslat povel zpět.

![[imprk-scada.mp4|Výukové video · 3 min]]

## Účel a funkce SCADA

**SCADA** znamená *Supervisory Control and Data Acquisition*, česky dohledové řízení a sběr dat. Dává dispečerovi přehled o vzdáleném provozu a zprostředkovává jeho zásahy.

- sběr analogových i digitálních hodnot a jejich vizualizace;
- vyhodnocení událostí a alarmů, aby obsluha rozpoznala stav vyžadující zásah;
- předání oprávněného povelu nebo nastavení do řídicího systému;
- ukládání historie, trendy, přehledy a následná analýza provozu.

Rychlou regulaci čerpadla obvykle zajišťuje místní automat. Pokud je navržený pro samostatný chod, může v regulaci pokračovat i při výpadku spojení s dispečinkem. Dispečer mezitím nedostává nová měření.

Některé nástroje obsahují model procesu. Operátor nebo projektant na něm může změnit hodnotu a sledovat, kdy se vyhlásí alarm.

### Jak z měření vznikne alarm

Odběr elektrické energie v hale během směny kolísá. Obsluha potřebuje poznat, kdy se příkon blíží k dohodnuté hranici.

1. Měřidlo průběžně posílá hodnoty a SCADA z nich kreslí časový průběh.
2. Jakmile příkon dosáhne nastavené varovné meze, SCADA vyhlásí alarm. Obsluha na křivce vidí, zda šlo o krátkou špičku, nebo odběr zůstává vysoký.
3. Operátor zjistí, která zařízení právě běží. Pokud to provoz dovoluje, může odložit spuštění dalšího stroje a podle dalších měření ověřit účinek.

![[imprk-scada-odberova-krivka.png|Příkon v hale stoupne k varovné mezi. V tu chvíli SCADA vyhlásí alarm. Po zásahu obsluhy klesne příkon zpět pod mez.]]

## Od koncového zařízení k operátorovi

Měření a povel putují opačnými směry:

1. **Senzor** změří fyzikální veličinu. Místní jednotka hodnotu přečte a přes síť ji poskytne serveru SCADA. Operátor ji vidí na rozhraní **HMI** (*Human–Machine Interface*, rozhraní člověk–stroj).
2. **Povel** putuje od operátora přes HMI, server, síť a řídicí jednotku k akčnímu členu, například ventilu nebo čerpadlu. Příkazy podléhají oprávněním a podmínkám bezpečného provozu.

![[imprk-scada.png|Čerpací stanice a dispečink. Měření jde od čidla přes místní jednotku do SCADA a povel od obsluhy vede přes jednotku k čerpadlu.]]

Jednotlivé role se doplňují:

| Prvek | Úloha |
|---|---|
| PLC (*Programmable Logic Controller*) – programovatelný automat | Průmyslový počítač vykonává místní řídicí logiku a pracuje se vstupy a výstupy procesu. |
| RTU (*Remote Terminal Unit*) – vzdálená terminálová jednotka | Sbírá data na vzdáleném místě, přenáší je a předává přijaté povely připojeným zařízením. |
| IED (*Intelligent Electronic Device*) – inteligentní elektronické zařízení | Specializované zařízení s vlastním zpracováním, například pro měření, automatizaci nebo ochrannou funkci. |
| Server SCADA | Zajišťuje sběr a zpracování dat a poskytuje je klientům; může zprostředkovávat povely. |
| Historian | Datové úložiště časových řad a událostí. Server do něj data ukládá a pro trendy či analýzu je z něj čte. |
| HMI – rozhraní člověk–stroj | Obrazovka nebo panel, přes který člověk sleduje proces a podle práv zadává povely. |

Konkrétní realizace se liší: funkce mohou být v jednom zařízení nebo rozdělené mezi několik serverů a klientů. Komunikace **M2M** (*Machine to Machine*, stroj–stroj) propojuje zařízení bez nutnosti ručního přepisu každé hodnoty. Například řídicí jednotka poskytne měření serveru; HMI pak představuje samostatné rozhraní pro člověka. Místní a vzdálené části mohou spojovat místní síť **LAN** (*Local Area Network*), rozlehlá síť **WAN** (*Wide Area Network*), optika nebo rádiový spoj podle podmínek provozu.

**Server OPC** funguje jako překladač mezi řídicím systémem a vizualizací. Získá třeba hodnotu z automatu u čerpadla a zpřístupní ji přes společné rozhraní klientovi, který ji zobrazí dispečerovi. Podle specifikace a oprávnění může server umožnit i zápis.

Původní název **OPC** je *OLE for Process Control*. **OLE** znamená *Object Linking and Embedding*. V novější terminologii se OPC rozepisuje jako *Open Platform Communications*.

- **OPC DA** (*OPC Data Access*) patří ke specifikacím OPC Classic. Klientovi zpřístupňuje hodnoty z procesu spolu s časem měření a informací o kvalitě hodnoty.
- **DCOM** (*Distributed Component Object Model*) je technologie Windows, kterou OPC Classic používá ke komunikaci mezi klientem a serverem po síti.

**OPC UA** (*OPC Unified Architecture*) sjednocuje funkce původních specifikací v architektuře nezávislé na platformě.

Od přípravy obrazovky k jejímu provozu mají jednotlivé součásti různé úlohy:

- Ve **vývojovém prostředí** projektant připraví obrazovky, vazby na proměnné a podmínky alarmů.
- **Runtime** hotový projekt provozuje: zobrazuje stav a vyhodnocuje nastavené podmínky.
- **Komunikační ovladač** spojuje aplikaci s technologickou stanicí protokolem, kterému obě strany rozumějí.
- **Tenký klient** zpřístupňuje obrazovky, zatímco hlavní výpočet a zpracování ponechává serveru.

## Komunikace a protokoly

Komunikační protokol stanoví podobu zpráv a jejich význam. Příklady v průmyslovém dohledu:

- **Modbus** a **DNP3** (*Distributed Network Protocol 3*, distribuovaný síťový protokol) propojují řídicí a dohledová zařízení.
- **IEC 60870-5-101 a 104** jsou protokoly pro teleřízení. **IEC** je *International Electrotechnical Commission*, Mezinárodní elektrotechnická komise. Verze 104 používá **TCP/IP** (*Transmission Control Protocol / Internet Protocol*, protokoly pro přenos dat v IP sítích).
- **ICCP** (*Inter-Control Center Communications Protocol*, komunikační protokol mezi řídicími centry) slouží také ke komunikaci mezi centry.

Protokol a přenosové médium jsou různé věci: tentýž přenosový spoj může nést komunikaci podle různých pravidel.

Výběr závisí na podporovaných zařízeních, přenosové cestě a požadované době odezvy. DNP3 například podporuje časové značky a hlášení událostí; ochranné možnosti je třeba posuzovat podle skutečné implementace a konfigurace. Správná interpretace zprávy, předvídatelnost doručení a ověření jejího původu jsou různé požadavky. Žádný z nich automaticky neplyne jen z toho, že síť funguje.

## Dostupnost a bezpečný provoz

Když porucha jediného serveru zastaví dohled nad čerpadly, je server **jediným bodem selhání**. Záložní server a nezávislé síťové cesty mohou dohled udržet. Při zkoušce převzetí sledujeme, za jak dlouho se na dispečinku znovu objeví aktuální měření.

Obě větve může vyřadit sdílené napájení nebo jiná společná závislost. Redundance sama nezaručuje nulový výpadek ani nenahrazuje zálohování dat.

Řídicí zařízení mohou mít dlouhou životnost a být těžko přístupná. Při změně nastavení nebo firmwaru nejprve na modelu či v testovacím prostředí zkontrolujeme, že automat reaguje včas a při ztrátě spojení přejde do stavu určeného pro daný proces. [[imprk-prumyslove-site-a-odolnost|Odolnost průmyslových sítí]] rozlišuje redundanci cest, zařízení a napájení.

Ochrana kombinuje několik opatření:

- oddělení sítí a omezení vzdáleného přístupu;
- ověřování identity a oprávnění podle role;
- dohled nad událostmi a fyzické zabezpečení zařízení.

Rozdělení do zón a ochranu komunikace rozvádějí [[imprk-prumyslove-bezpecnostni-zony|průmyslové bezpečnostní zóny]].

## Co umí hloubková kontrola paketů

**DPI** (*Deep Packet Inspection*, hloubková kontrola paketů) zkoumá vedle základních síťových údajů také obsah komunikace a význam podporovaného protokolu. Běžné pravidlo může rozhodovat například podle IP adresy a portu. Průmyslový filtr se znalostí daného protokolu může navíc rozlišit jeho službu, příkaz nebo objekt a podle pravidel povolit potřebnou operaci a jinou odmítnout.

![[imprk-dpi.png|Zásilka s lupou jako přirovnání k DPI. Adresy a porty odpovídají údajům o přenosu a obsah zásilky dostupné aplikační zprávě.]]

Povolení komunikace k řídicí jednotce samo nemusí rozlišit čtení stavu od změny hodnoty. Pravidlo se znalostí protokolu tyto operace může rozlišit, pokud je podporuje a obsah je dostupný ke kontrole.

Kontrola má své hranice:

- Šifrovaný obsah bez přístupu k dešifrování nelze přímo vyhodnotit.
- Kontrola obsahu může zvýšit zpoždění. Pokud filtr nerozumí použitému protokolu, nedokáže podle jeho funkcí rozlišit měření a povely.

## Reference

- [OPC Foundation — OPC Classic, Data Access a DCOM](https://opcfoundation.org/about/opc-technologies/opc-classic/)
- [OPC Connect — původní a novější rozpis názvu](https://opcconnect.opcfoundation.org/2014/12/opc-ua-makes-subsea-control-more-secure/)

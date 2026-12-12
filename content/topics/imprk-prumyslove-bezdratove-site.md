---
title: "Průmyslové bezdrátové sítě"
course: imprk
type: topic
tags: [imprk, wifi, lifi]
sources: []
created: 2026-12-11
updated: 2026-12-12
---
# Průmyslové bezdrátové sítě

Pohyblivý terminál ve skladu nelze snadno připojit pevným kabelem. Bezdrátová síť umožní jeho pohyb, ale sdílí přenosové prostředí s dalšími zařízeními. Návrh proto musí vedle pokrytí řešit kapacitu, rušení, bezpečnost a požadavky provozu.

![[imprk-prumyslove-bezdratove-site.mp4|Výukové video · 2 min 33 s]]

## Návrh a ochrana průmyslové Wi‑Fi

Wi‑Fi je rodina technologií bezdrátových místních sítí založená na IEEE 802.11. **IEEE** (*Institute of Electrical and Electronics Engineers*) je odborná organizace pro elektrotechniku a elektroniku.

Ve skladu se terminál připojuje přes **AP** (*Access Point*, přístupový bod), který jej propojí se síťovou infrastrukturou. Při přechodu mezi oblastmi pokrytí může dojít k předání spojení mezi přístupovými body. Tomu se říká **roaming**. Rádiové vlny se přitom mohou šířit i vakuem; vzduch k šíření nepotřebují.

Nejprve zjistíme, kde se klienti pohybují, kolik jich současně komunikuje, jaká data přenášejí a jaké zpoždění nebo výpadek je přijatelný.

Kovové konstrukce, stroje a pohybující se objekty mění šíření signálu. Pro časově kritickou funkci je proto nutné vhodnost bezdrátového řešení posoudit a ověřit.

Při návrhu se spolu řeší pět oblastí:

1. **Topologie a pokrytí:** umístění AP a antén vzhledem k prostoru, překážkám a pohybu klientů.
2. **Kapacita:** počet současně aktivních zařízení a jejich provozní nároky. Silný signál sám o sobě nezaručuje dostatečnou kapacitu.
3. **Kanály:** rozdělení rádiového pásma mezi AP tak, aby se omezoval dopad překrývání a zatížení kanálů.
4. **Vysílací výkon:** nastavení podle pokrytí, vzájemného ovlivnění a platných místních podmínek.
5. **Zabezpečení:** ověření klientů, šifrování, řízení přístupu a průběžná správa.

Po návrhu následuje měření v reálném prostředí. Ověřujeme sílu a kvalitu signálu, využití kanálů, rušení, spojení klientů i neznámé přístupové body. Měření se podle potřeby opakuje při změně provozu.

Pokud má terminál potíže, příčina nemusí být v rádiu. Přístupový bod je připojen ke kabelové síti a výslednou službu ovlivňuje i její stav a kapacita.

Signál může dosáhnout i mimo zamýšlený prostor. **SSID** (*Service Set Identifier*, identifikátor bezdrátové sítě) je její název, nikoli tajný přístupový údaj. Skrytí názvu není spolehlivou ochranou. Starý **WEP** (*Wired Equivalent Privacy*) má závažné slabiny.

**WPA2 a WPA3** (*Wi‑Fi Protected Access 2 a 3*) jsou dvě generace zabezpečení Wi‑Fi. V hale mohou novější přístupové body podporovat WPA3, zatímco část terminálů umí jen WPA2. Při přechodu zjistíme, které klienty je nutné vyměnit nebo omezit. Pokud stejná síť povoluje obě generace, připojení staršího terminálu přes WPA2 zůstává chráněné podle WPA2.

V podnikovém nasazení lze použít **802.1X**. Ověření přístupu probíhá mezi třemi stranami:

1. Klient požádá o připojení.
2. Přístupový bod jako autentizátor zprostředkuje ověření vůči autentizačnímu serveru.
3. Podle výsledku se přístup povolí nebo odmítne.

Samostatné účty nebo certifikáty umožňují odebrat přístup jednotlivému klientovi. Klient musí správně ověřovat identitu serveru, aby nepředal údaje podvržené síti.

Ověření přístupu řeší, kdo se smí připojit, zatímco šifrování chrání přenášená data. Obě opatření se doplňují se segmentací sítě a s omezením oprávnění již připojených zařízení. Mobilní zařízení je také třeba spravovat a aktualizovat.

## Clear Space a rušení Wi‑Fi

Terminál může ukazovat pokrytí, ale přesto mít potíže s přenosem. Přijímač totiž potřebuje rozlišit užitečný signál od šumu a jiných rádiových signálů. Rušení může pocházet i ze zařízení, která Wi‑Fi nepoužívají.

**Odstup signálu od šumu** vyjadřuje, jak výrazně užitečný signál převyšuje šum. Při nevhodných podmínkách mohou být nutné opakované přenosy a kvalita spojení klesá.

**Clear Space** označuje řešení pro omezení dopadu rádiového rušení. Selektivní filtr potlačuje nežádoucí signály mimo požadované pásmo přijímače. Za vhodných podmínek tím může zlepšit odstup užitečného signálu od šumu.

Účinek závisí na frekvenci a povaze rušení i na přijímači. Filtr neodstraní všechno rušení; zvlášť nelze obecně předpokládat odstranění rušení ve stejném kanálu. Stále je potřeba měřit prostředí, navrhnout kanály a zabezpečit přístup.

![[imprk-clear-space.png|Přístupový bod a okolní vysílač v hale. Srovnání spektra před a za filtrem ukazuje, že filtr zeslabuje rušení mimo propouštěné pásmo.]]

## LiFi: přenos světlem

**LiFi** (*Light Fidelity*) přenáší data pomocí modulovaného světla, například viditelného nebo infračerveného. Přístupový prvek či modem je připojen k síťové infrastruktuře a komunikuje s optickým přijímačem klienta. LiFi tak může doplnit rádiovou nebo kabelovou síť.

![[imprk-lifi-spoj.png|Síťový kabel vede do stropní jednotky. Žlutě vyznačený optický spoj pokračuje vzduchem k přijímači připojenému k notebooku.]]

Při výběru mezi Wi‑Fi a LiFi záleží na prostředí, pohybu zařízení a požadované službě. Neprůhledná stěna světelný spoj omezuje; okna, odrazy a poloha přijímače ovlivňují skutečnou oblast přenosu. Překážka může spoj zhoršit a potřeba přímé viditelnosti závisí na provedení.

Omezení světla na prostor samo nezaručuje důvěrnost. I zde je nutné ověřovat přístup, šifrovat a chránit navazující síť.

## Související stránky

- [[imprk-prumyslove-bezpecnostni-zony|Průmyslové zóny a firewally]]

## Reference

- [IEEE — Light Fidelity](https://technav.ieee.org/topic/light-fidelity/)

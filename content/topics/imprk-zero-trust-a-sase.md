---
title: "Zero Trust a SASE"
course: imprk
type: topic
tags: [imprk, zero-trust, sase]
sources: []
created: 2026-12-11
updated: 2026-12-12
---
# Zero Trust a SASE

Servisní technik se přihlásí z notebooku a potřebuje otevřít jednu aplikaci ve výrobě. Podle **Zero Trust** se každá žádost posuzuje podle identity, stavu zařízení a situace. Oprávnění platí pro to, co technik při práci potřebuje.

**SASE** (*Secure Access Service Edge*) spojuje síťové a bezpečnostní služby, často z cloudu. Pomáhá uplatnit pravidla přístupu i mimo podnikovou síť, třeba z domova nebo z pobočky.

![[imprk-zero-trust-a-sase.mp4|Výukové video · 2 min 29 s]]

## Princip nulové důvěry

Zero Trust neznamená, že se nikomu nikdy nesmí důvěřovat. Znamená, že důvěra není automaticky odvozena jen z umístění v síti nebo z toho, že zařízení patří podniku. Každý požadavek na prostředek se posuzuje podle politiky; přístup je omezený a v průběhu relace se může přehodnotit.

- **Výslovně ověřuj:** zjisti identitu subjektu a zohledni například způsob přihlášení, stav zařízení, požadovanou službu a rizikové signály. Subjektem může být člověk, zařízení i služba.
- **Nejmenší oprávnění:** povol jen potřebnou činnost na potřebném prostředku. Oprávnění může být uděleno jen na potřebnou dobu (*just in time*) a v potřebném rozsahu (*just enough access*).
- **Předpokládej narušení:** i platný účet nebo zařízení mohou být kompromitovány. Segmentace, šifrování, sledování a možnost přístup odebrat omezují následky.

**Autentizace** zjišťuje, kdo či co žádá. **Autorizace** rozhoduje, co tento subjekt za daných podmínek smí. **MFA** (*Multi-Factor Authentication*, vícefaktorové ověření) posiluje první krok, samo však nerozhoduje o rozsahu oprávnění. Přístup nemusí být jen povolen nebo zamítnut: politika může vyžadovat další ověření či povolit omezenou činnost.

### Co je potřeba chránit

Aby šlo žádost technika posoudit, podnik musí znát svá aktiva, jejich vlastníky a běžné vztahy mezi nimi. Ochrana se týká více oblastí:

- **Identita a zařízení:** evidence a kontrola stavu pomáhají zjistit, kdo žádá a z jakého zařízení.
- **Aplikace a rozhraní:** správně nastavená oprávnění určují dostupné činnosti.
- **Data:** klasifikace, omezení přístupu a šifrování pomáhají chránit jejich obsah.
- **Infrastruktura a síť:** pravidla omezují cesty k prostředkům.

Telemetrie, vyhodnocování, správa a automatizace propojují informace z těchto oblastí. Bez znalosti aktiv nelze sestavit ani ověřit smysluplnou politiku.

## Jak se rozhoduje o přístupu

![[imprk-zero-trust.png|Rozhodovací modul posoudí žádost, správce připraví spojení a brána vynutí výsledek]]

Technik potřebuje z notebooku servisní aplikaci. Jeho žádost projde těmito rolemi:

1. **PEP** (*Policy Enforcement Point*, bod vynucení politiky) žádost zachytí. Stojí na cestě mezi technikem a aplikací a později spojení propustí nebo ukončí.
2. **PIP** (*Policy Information Point*, zdroj informací pro politiku) dodá údaje pro rozhodnutí, například identitu, stav notebooku a informace o hrozbách. Sám nerozhoduje.
3. **PE** (*Policy Engine*, rozhodovací část politiky) porovná údaje s pravidly pro servisní aplikaci a rozhodne o přístupu.
4. **PA** (*Policy Administrator*, správce politiky) převede rozhodnutí na pokyny pro PEP a zajistí navázání nebo ukončení komunikační cesty. PE a PA společně tvoří logický **PDP** (*Policy Decision Point*, bod rozhodování o politice).

Po povolení technik pracuje s určenou aplikací. Pokud se změní oprávnění nebo stav notebooku, systém může relaci znovu posoudit a ukončit. Výsledek závisí na aktuálnosti vstupů a správnosti politiky. Jde o logické role: produkt je může sloučit nebo rozdělit mezi více systémů.

## Jak Zero Trust souvisí se segmentací a VPN

- **Segmentace** dělí síť na části a omezuje provoz mezi nimi. Sama nemusí posuzovat identitu a kontext každé žádosti.
- **Mikrosegmentace** chrání menší skupiny prostředků nebo jednotlivé úlohy jemnějšími pravidly. Je jednou z technik Zero Trust, nikoli úplnou strategií.
- **VPN** (*Virtual Private Network*, virtuální privátní síť) vytváří chráněné spojení přes jinou síť. Tunel sám neurčuje nejmenší potřebná oprávnění ke každé aplikaci.
- **ZTNA** (*Zero Trust Network Access*, síťový přístup podle principů Zero Trust) zprostředkovává přístup ke konkrétním aplikacím podle identity a politiky. Je jedním ze způsobů realizace, nikoli celou architekturou.

Tyto přístupy se mohou doplňovat. Například spojení VPN lze dále omezit segmentací a aplikačními oprávněními. Oproti širokému síťovému přístupu může ZTNA zpřístupnit jen schválenou aplikaci, ale skutečný rozsah ochrany závisí na implementaci.

**Rozšířená správa identit** staví rozhodování na identitách a jejich atributech. **SDN** (*Software-Defined Networking*, softwarově definovaná síť) odděluje řízení sítě od přeposílání provozu a umožňuje pravidla spravovat softwarem. **SDP** (*Software-Defined Perimeter*, softwarově definovaný perimetr) zprostředkovává přístup až po ověření a autorizaci a omezuje viditelnost chráněných prostředků. Jde o možné stavební prvky, ne o povinnou jedinou podobu Zero Trust.

Praktická opatření zahrnují **NAC** (*Network Access Control*, řízení přístupu do sítě) a správu zařízení, vícefaktorové ověřování, ochranu koncových bodů a záznamy pro odhalení neobvyklého chování. Vzdálená izolace prohlížeče může zpracovat nedůvěryhodný web mimo uživatelovo zařízení. Žádné jednotlivé opatření však nezaručuje odstranění všech hrozeb.

## SASE: síť a bezpečnost jako propojené služby

**SASE** spojuje síťové funkce a bezpečnostní služby do architektury pro přístup k aplikacím a zdrojům z různých míst. Provoz může procházet blízkým bodem přítomnosti poskytovatele (*Point of Presence*, PoP), kde se uplatní příslušné kontroly. Konkrétní uspořádání a nabídka se liší.

- **SD-WAN** (*Software-Defined Wide Area Network*, softwarově definovaná rozlehlá síť) softwarově řídí propojení lokalit a volbu cest pro provoz aplikací.
- **SWG** (*Secure Web Gateway*, bezpečná webová brána) kontroluje přístup na web podle bezpečnostní politiky.
- **CASB** (*Cloud Access Security Broker*, zprostředkovatel zabezpečení přístupu ke cloudu) pomáhá organizaci uplatňovat pravidla při používání cloudových služeb.
- **FWaaS** (*Firewall as a Service*, firewall jako služba) poskytuje firewallové kontroly jako službu.
- **ZTNA** řídí přístup ke konkrétním soukromým aplikacím podle identity a kontextu.

SASE tedy zahrnuje síťovou i bezpečnostní část; označení **SaaS** (*Software as a Service*, software jako služba) popisuje způsob poskytování aplikace, není samo o sobě bezpečnostní funkcí SASE. Pro pobočky a vzdálené uživatele může sjednocení politik zjednodušit správu a omezit nutnost vést veškerý cloudový provoz přes centrálu. Výsledek závisí na návrhu, konektivitě a dostupnosti služeb, nikoli jen na nákupu platformy.

### Přínosy a omezení nasazení

SASE může sjednotit politiku, zlepšit přehled a pružněji připojit pobočky. Při výběru je potřeba ověřit, co se stane, když se služba nebo spojení stane nedostupným:

- Jak jsou zálohované trasy a body poskytovatele?
- Jaké zpoždění připojení přidá a jsou aplikace kompatibilní?
- Jak se zpracovávají data a jaké jsou ceny a pokrytí?

Jediný poskytovatel automaticky neznamená jediný bod selhání. Společná závislost na jeho službách však může mít široký dopad.

V průmyslovém prostředí je třeba nejprve zmapovat komunikaci a požadavky **OT** (*Operational Technology*, provozní technologie). Starší řídicí zařízení nemusí podporovat agenta, moderní autentizaci nebo časté aktualizace; dostupnost a časová odezva mohou být zásadní pro bezpečný provoz. Přístup se proto zavádí postupně, s testováním a koordinací **IT** (*Information Technology*, informační technologie) a OT. Bezpečné místní řízení a vhodná segmentace zůstávají důležité i tehdy, když vzdálený přístup používá cloudovou službu.

## Reference

- [National Institute of Standards and Technology — Zero Trust Architecture, Special Publication 800-207](https://csrc.nist.gov/pubs/sp/800/207/final)
- [Standard služeb SASE, dokument 117](https://www.mef.net/wp-content/uploads/MEF-117.pdf)

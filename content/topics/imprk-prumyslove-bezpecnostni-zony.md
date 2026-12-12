---
title: "Průmyslové zóny a firewally"
course: imprk
type: topic
tags: [imprk, firewall, ics]
sources: []
created: 2026-12-11
updated: 2026-12-12
---
# Průmyslové zóny a firewally

Výrobní linka potřebuje předávat údaje o výrobě do podnikových aplikací. Neznamená to však, že každý kancelářský počítač potřebuje přímý přístup k řídicím automatům. Rozdělení sítě do zón pomáhá určit, která zařízení spolu musí komunikovat, a tuto komunikaci řídit.

![[imprk-prumyslove-bezpecnostni-zony.mp4|Výukové video · 3 min 43 s]]

## Kde vést hranice zón

**Bezpečnostní zóna** je skupina aktiv s podobnými bezpečnostními požadavky a riziky. Aktivem může být zařízení, program i data. Zóna má fyzickou nebo logickou hranici, na níž se kontroluje komunikace s jinými zónami. Vhodné rozdělení vychází z funkce a důsledků výpadku či neoprávněné změny, nikoli jen z organizačního schématu podniku.

**IT** (*Information Technology*, informační technologie), například kancelářské systémy, lze oddělit od výrobních aplikací a ty od průmyslového řídicího systému **ICS** (*Industrial Control System*). Systém pro řízení a sledování výroby **MES** (*Manufacturing Execution System*) a úložiště provozních údajů mohou dostat jen potřebná data z výroby. Samostatnou menší zónu lze vytvořit kolem kritického stroje nebo výrobní buňky. Přístup servisního dodavatele se může omezit na zařízení, které opravdu spravuje.

![[imprk-bezpecnostni-zony.png|Výrobní dohled předává vybrané měření podnikové aplikaci přes mezilehlou zónu]]

Mezi podnikovou sítí a **OT** (*Operational Technology*, provozní technologie) může být **DMZ** (*Demilitarized Zone*, demilitarizovaná zóna): oddělený prostor pro služby, které potřebují obě strany. Přesné rozmístění závisí na požadovaných tocích a rizicích. Zóna sama o sobě neznamená neomezenou důvěru mezi všemi jejími zařízeními; i uvnitř mohou platit další omezení.

### Zapojení demilitarizované zóny

Výrobní dohled má předávat měření podnikové aplikaci. Službu pro předávání umístíme do DMZ a každé straně povolíme jen spojení, která potřebuje.

- **Jeden firewall se třemi rozhraními.** Jedno vede k podnikové síti, druhé k výrobě a třetí do DMZ. Pravidla jednoho zařízení řídí komunikaci mezi všemi třemi zónami.
- **Dva firewally s DMZ mezi nimi.** Jeden hlídá hranici s podnikovou sítí, druhý hranici s výrobou. Každá hranice má vlastní pravidla. Samotné dva firewally v sérii neposkytují náhradní cestu při poruše.
- **Redundantní zapojení.** Náhradní firewall nebo cesta může převzít provoz při poruše (*failover*). Rozložení zátěže (*load balancing*) dělí provoz mezi aktivní prvky. Převzetí při poruše je potřeba ověřit i tam, kde se zátěž průběžně dělí.

![[imprk-dmz-jeden-a-dva-firewally.png|První zapojení vede podnikovou síť, výrobu a DMZ do tří rozhraní jednoho firewallu. Ve druhém zapojení je DMZ mezi dvěma firewally.]]

Při návrhu hranic postupujeme od potřeb provozu:

1. Sepíšeme aktiva a závislosti a posoudíme dopady narušení. Podle funkce a rizika vytvoříme skupiny.
2. Z dokumentace a bezpečného sledování ověříme potřebné datové toky. Pozorovaný provoz ještě není automaticky legitimní.
3. Pro každou hranici určíme zdroj, cíl, službu, účel a opatření. Komunikaci mezi zónami nepovolujeme, dokud není zdůvodněna a schválena.

Menší zóny mohou omezit šíření incidentu, ale přidávají správu a závislosti. Ochrana proto zahrnuje také řízení přístupu, aktualizace podle možností zařízení, dohled a obnovu. U staršího automatu, do něhož nelze instalovat ochranný software, může firewall na hranici fungovat jako doplňující opatření, nikoli jako záruka bezpečnosti celého zařízení.

## Průmyslový aplikační firewall

Měření z automatu má projít do výrobní aplikace. Povel ke změně nastavení má být dostupný jen oprávněnému servisu. Jak se tyto dva požadavky rozliší?

**Firewall** na hranici zón provoz povoluje nebo odmítá podle pravidel. Základní pravidlo pracuje se zdrojovou a cílovou adresou, protokolem a portem. Stavový firewall navíc sleduje souvislost paketů s navázaným spojením. Pravidla pro oba směry se navrhují podle skutečných potřeb.

**Permit** znamená povolit provoz odpovídající pravidlu, **deny** jej zamítne. Pro provoz, který neodpovídá žádnému pravidlu, rozhoduje výchozí politika. Při **výchozím zákazu** povolíme jen známé potřebné toky. Při **výchozím povolení** projde i provoz, který jsme při psaní pravidel opomněli. Pro výrobní buňku můžeme povolit předávání měření do dohledu a zbytek komunikace ve výchozím stavu zamítat.

**Průmyslový aplikační firewall** může u podporovaných protokolů rozpoznat i konkrétní službu nebo funkci. **DPI** (*Deep Packet Inspection*, hloubková kontrola paketů) zkoumá dostupný obsah a kontext zprávy. Firewall může tento výsledek použít při rozhodování. Samotné povolení portu nemusí rozlišit čtení měření od změny nastavení. Protokolové pravidlo je může odlišit, pokud zařízení daný protokol i operace podporuje. Šifrovaný obsah bez příslušného přístupu číst nelze.

Firewall může stát mezi IT a OT nebo před výrobní buňkou. Před nasazením ověříme podporu protokolů, zpoždění, propustnost, chování při poruše a dopad na řízení. Změny pravidel zavádíme řízeně a jejich činnost sledujeme. Firewall doplňuje zabezpečení zařízení a správu přístupů; nenahrazuje je.

## Další ochranné funkce

Při cestě měření a servisního povelu mohou pomáhat i další funkce:

- **IDS** (*Intrusion Detection System*, systém detekce průniku) provoz vyhodnocuje a upozorňuje na podezřelé chování.
- **IPS** (*Intrusion Prevention System*, systém prevence průniku) může být zapojen průchozím způsobem a nežádoucí provoz zastavit. Oba systémy mohou označit i legitimní činnost za podezřelou. Chybný zásah IPS tak může přerušit výrobu; pravidla i reakce je nutné ověřit vůči skutečnému provozu.
- **VPN** (*Virtual Private Network*, virtuální privátní síť) vytváří chráněný tunel přes jinou síť, například pro vzdálený servis nebo propojení provozů. Šifrování však nenahrazuje ověření uživatele ani omezení přístupu ke konkrétním zařízením a službám.

![[imprk-ids-a-ips.png|Pasivní IDS odebírá kopii provozu z přepínače. Průchozí IPS stojí v hlavní cestě a může vybraný provoz zastavit.]]

U vzdáleného servisu může tunel vést z notebooku k firemní bráně. Při propojení dvou poboček vede tunel mezi jejich bránami.

![[imprk-koncove-body-vpn.png|Klientská VPN má konce na notebooku a firemní bráně. VPN mezi pobočkami má konce na obou bránách, ke kterým jsou místně připojené počítače.]]

Pokud se detekce anomálií učí, jak vypadá běžný provoz, potřebuje vidět i činnosti, které nastávají zřídka. Sledování z jednoho pracovního dne nemusí zachytit nedělní zálohu. Když se pak mnoho dat přenese naráz, může detekce vyvolat falešný poplach.

Jedno zařízení může sdružovat firewall, VPN i detekci hrozeb. Správa je jednodušší, ale porucha může vyřadit více funkcí najednou. Redundantní zařízení a nezávislé cesty je třeba navrhnout a otestovat.

## Datová dioda

Někdy je nutné pouze vyvést údaje z výrobní sítě do monitoringu a žádné příkazy zpět nepřijímat. **Datová dioda** vytváří fyzicky vynucený jednosměrný přenosový kanál. Směr se volí podle účelu:

- **Z chráněné sítě ven:** monitoring dostane provozní údaje, ale tímto spojem nemůže poslat povel zpět. To pomáhá chránit integritu řízení.
- **Do chráněné sítě:** údaje mohou vstoupit dovnitř, ale tímto spojem nemohou unikat zpět.

Pokud přes stejnou hranici přidáme druhou diodu v opačném směru, otevřeme další cestu zpět. Každá dioda zůstává jednosměrná, ale hranice už umožňuje přenos oběma směry.

![[imprk-datova-dioda.png|Jednosměrný tok provozních údajů z výroby do monitoringu]]

Na rozdíl od firewallu dioda na svém jednosměrném spoji nepovoluje vybrané odpovědi v opačném směru. Běžné obousměrné protokoly proto mohou potřebovat zvláštní brány na obou stranách. Směr přenosu je nutné zvolit podle účelu a ostatní možné cesty mezi sítěmi samostatně chránit. Dioda také sama neposoudí nezávadnost dat, která v povoleném směru procházejí, a nezaručí bezpečnost celého systému.

## Související stránky

- [[imprk-prumyslove-bezdratove-site|Průmyslové bezdrátové sítě]]

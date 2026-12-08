---
title: "Síťová analýza CPM a PERT"
course: iosak
type: topic
tags: [iosak, sitova-analyza]
sources: []
created: 2026-12-06
updated: 2026-12-08
---

# Síťová analýza CPM a PERT

Nejdřív připravíš místnost. Potom v ní může zároveň probíhat montáž i zapojování. Provoz spustíš, až budou obě práce hotové. **Jak brzy můžeš spustit provoz a kde si můžeš dovolit zpoždění?**

## Průchod vpřed a vzad

| Činnost | Na co musí počkat | Doba trvání |
|---|---|---:|
| A – příprava | — | 3 |
| B – montáž | A | 4 |
| C – zapojování | A | 2 |
| D – spuštění | B i C | 2 |

![[iosak-sit-cpm.png|Po přípravě A běží B a C souběžně. Spuštění D čeká na obě práce. Zvýrazněna je větev A, B, D.]]

1. **Kdy bude hotovo nejdřív?** A skončí v čase 3. Od té chvíle poběží B do času 7 a C do času 5. D musí počkat na obě práce, takže začne v čase **7** a skončí v čase **9**. Při průchodu vpřed bereme z předchozích činností tu, která skončí nejpozději.
2. **Do kdy nejpozději musí být hotové zapojování C?** Aby D skončilo v čase 9, musí začít nejpozději v čase 7. Do té doby musí být hotové i C. Zapojování trvá dvě jednotky, takže musí začít nejpozději v čase $7-2=5$. Při více následovnících nás omezuje nejmenší z jejich nejpozdějších začátků.

## Rezerva větve C

Zapojování může začít nejdřív v čase 3 a nejpozději v čase 5. Rozdíl **dvě jednotky** je jeho **celková rezerva**. Pokud se zbytek plánu nezmění, může se začátek C o tuto dobu posunout a projekt stále skončí v čase 9.

Montáž B tou dobou žádný prostor nemá. Když se prodlouží, musí D čekat. Cesta **A → B → D** určuje, kdy nejdříve projekt skončí, a proto se jí říká **kritická cesta**. Metoda, která ji hledá pro zadané doby trvání, se označuje **CPM**. Při výpočtu s termínem rovným nejdřívějšímu dokončení mají činnosti na kritické cestě nulovou celkovou rezervu.

Kritických cest může být víc, když stejně dlouhé větve určují stejný termín. Posun jedné práce může ubrat rezervu další práci na téže větvi.

### Časy v tabulce

| Činnost | Nejdřívější začátek ZM | Nejdřívější konec KM | Nejpozdější začátek ZP | Nejpozdější konec KP | Rezerva |
|---|---:|---:|---:|---:|---:|
| A | 0 | 3 | 0 | 3 | 0 |
| B | 3 | 7 | 3 | 7 | 0 |
| C | 3 | 5 | 5 | 7 | 2 |
| D | 7 | 9 | 7 | 9 | 0 |

ZM a KM znamenají začátek a konec možný. ZP a KP označují začátek a konec přípustný vzhledem k termínu. Pro rezervu odečti nejdřívější čas od nejpozdějšího. Použít můžeš začátky ($\mathrm{ZP}-\mathrm{ZM}$) nebo konce ($\mathrm{KP}-\mathrm{KM}$).

### Zápis činností v síti

V obrázku jsou činnosti v rámečcích a šipka znamená „tato práce musí skončit dřív“. To je **uzlově definovaný graf**. V **hranově definovaném grafu** představuje samotná šipka činnost a uzel označuje událost, například její začátek nebo konec. Z tabulky předchůdců i ze správně nakresleného grafu musí vyjít stejné pořadí prací.

## PERT

Při jiné montáži máme rychlý odhad 2 dny, nejpravděpodobnější 5 dnů a pomalý odhad 14 dnů. **PERT** dá nejpravděpodobnějšímu odhadu čtyřikrát větší váhu než každému krajnímu. Vyjde $(2+4\cdot5+14)/6=6$ dnů. Prostým průměrem všech tří by vyšlo 7 dnů.

Obecně je $a$ optimistická doba, $m$ nejpravděpodobnější doba a $b$ pesimistická doba. Očekávaná doba **jedné činnosti** je

$$
t_e=\frac{a+4m+b}{6}.
$$

Když do sítě dosadíš tyto odhady jako pevné doby, průchod ti dá termín pro takto sestavený plán. Ve skutečnosti se však může pokaždé opozdit jiná větev. Proto se tento termín obecně liší od průměrného výsledku, který bys dostal při opakování celého projektu. Pokud se práce může vrátit na začátek nebo výsledek rozhodne, kterou větev spustíme, takové opakování a pravděpodobnostní větvení umí modelovat **GERT**.

## Procvičení

- **Co se stane s odhadem PERT, když se zvedne jen pesimistická doba ze 14 na 20 dnů?** Do váženého součtu přibude 6 dnů. Po vydělení šesti stoupne očekávaná doba z 6 na 7 dnů.
- **Co když C trvá pět jednotek místo dvou?** Skončí v čase $3+5=8$. Montáž B je hotová v 7, ale D teď čeká na C a skončí v čase 10. Kritická cesta se změní na A → C → D.

## Související stránky

- [[sitova-analyza-cpm-pert|Síťová analýza projektu]]
- [[iosak|Operační a systémová analýza]]

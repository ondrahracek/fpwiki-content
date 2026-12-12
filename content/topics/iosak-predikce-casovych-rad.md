---
title: "Predikce časových řad"
course: iosak
type: topic
tags: [iosak, predikce]
sources: []
created: 2026-12-06
updated: 2026-12-10
---

# Predikce časových řad

Teplárna potřebuje ještě dnes rozhodnout, kolik tepla pošle zítra. Skutečný zítřejší odběr zatím nezná. Předpověď proto sestaví ze starších měření a až další den zkontroluje, o kolik se spletla.

![[iosak-predikce-casovych-rad.mp4|Výukové video · 4 min 53 s]]

## Jak vzniká predikce

Teplárna potřebuje hodinový odběr na den dopředu. Délka výhledu je **horizont predikce**. Pokud se spotřeba v hodinových datech opakuje denně, má periodu 24. Jak poznat opakování a odlišit ho od dlouhodobé změny, ukazuje [[iosak-casove-rady|diagnostika časových řad]].

### Kvalitativní a kvantitativní metody

Model z číselných měření je **kvantitativní** metoda. Pokud se například chystá změna provozu, pro kterou minulá měření chybějí, může pomoct **kvalitativní** odhad odborníků. Patří sem osobní odhad, hledání shody v panelu nebo porovnání s podobnou situací z minulosti. Při metodě **Delphi** odborníci odhad nejprve poskytnou a v dalších kolech ho mohou upravit podle společné zpětné vazby.

## Jak vyhodnotit chybu

Srovnáme jednoduchou předpověď se skutečností. Naměřené hodnoty jsou **1, 3, 2 MWh** za stejně dlouhá období. Jako odhad dalšího období použijeme poslední známou hodnotu. Pro druhé období tedy předpovíme 1, pro třetí už 3.

### Malý výpočet MSE a MAPE

| Období | Skutečnost | Predikce | O kolik jsme se spletli |
|---|---:|---:|---:|
| 2 | 3 | 1 | 2 pod skutečností |
| 3 | 2 | 3 | 1 nad skutečností |

- **Chci, aby se velká odchylka projevila víc.** Velikosti chyb 2 a 1 umocním. První tak přispěje hodnotou 4 a druhá jen 1. Průměru $(4+1)/2=2{,}5$ říkáme **MSE**. Výsledek je v $\mathrm{MWh}^2$. Jeho odmocnina, **RMSE**, je opět v původní jednotce.
- **Chci vědět, o kolik se typicky spletu v jednotkách měření.** Udělám prostý průměr velikostí chyb, $(2+1)/2=1{,}5$ MWh. To je **MAE**.
- **Chci chybu poměřit skutečnou velikostí odběru.** Ve druhém období jsme se spletli o 2 MWh při odběru 3 MWh, tedy o $2/3$. Ve třetím o 1 MWh při odběru 2 MWh, tedy o $1/2$. Zprůměrujeme oba podíly a převedeme je na procenta. **MAPE** je přibližně **58,3 %**.

Pokud je některá skutečnost nula, MAPE v tomto zápisu nemůžeme spočítat, protože bychom nulou dělili. U velmi malé skutečnosti může vyjít velká procentní chyba i z malé absolutní odchylky. Dva odhady porovnávej na stejných skutečných hodnotách a stejných obdobích. Dvě období stačí na ruční ukázku, pro posouzení modelu potřebujeme delší úsek.

### Vzorce pro více období

Pro jedno období $t$ je $y_t$ skutečnost a $\hat y_t$ předpověď. Pro $N$ období sčítáme jednotlivé příspěvky a dělíme jejich počtem:

$$
\mathrm{MSE}=\frac{1}{N}\sum_{t=1}^{N}(\hat y_t-y_t)^2
$$

$$
\mathrm{MAPE}=\frac{100}{N}\sum_{t=1}^{N}\left|\frac{\hat y_t-y_t}{y_t}\right|\,\%.
$$

## Model ARIMA

V řadě **1, 3, 2** nejprve přepiš hodnoty na změny **+2 a −1**. Před prvním údajem nic nemáme, proto jsou změny jen dvě. V jednoduchém modelu zkusíme využít poslední známou změnu k odhadu té příští. Přesně toto uspořádání označuje **ARIMA(1, 1, 0)**. Prostřední jednička říká, že počítáme rozdíly jednou. První jednička používá jednu předchozí hodnotu upravené řady. Nula znamená, že samostatná složka pro minulé chyby chybí.

Zápis modelu říká, jak výpočet sestavit. Pro konkrétní odhad další změny ještě potřebujeme koeficient pro poslední změnu −1, případně i konstantu. Odhadnutou změnu pak přičteme k poslední hodnotě 2 a dostaneme předpověď v původních jednotkách. Pro odhad koeficientů potřebujeme delší řadu než tři měření.

| Místo v zápisu | Co si ověřit |
|---|---|
| $p$ – AR | Kolik předchozích hodnot používá autoregresní složka? Po diferencování jsou to hodnoty řady rozdílů. |
| $d$ – diference | Kolikrát odečteme předchozí hodnotu od aktuální a dál pracujeme s novou řadou? |
| $q$ – MA | Kolik minulých chyb, tedy překvapení oproti modelu, vstupuje do nové predikce? Složka MA pracuje s chybami modelu. Při vyhlazování klouzavým průměrem bychom počítali průměr přímo z pozorování. |

**SARIMA** přidává pravidelné opakování. V zápisu $\mathrm{SARIMA}(p,d,q)\times(P,D,Q)_s$ označují velká písmena sezónní obdobu předchozích složek a $s$ délku periody. Když je $s=24$ a $D=1$, sezónní diference jednou odečte od každé hodiny odběr před 24 hodinami. Nesezónní diference by porovnávala sousední hodiny.

### Rozšíření modelu

Zítřejší odběr může záviset i na venkovní teplotě. Přidáme-li k ARIMA takový vstup, dostaneme **ARIMAX**. Při předpovědi musíme mít i hodnotu vstupu pro budoucí období, třeba předpověď zítřejší teploty. Sezónní verze se označuje **SARIMAX**. Pokud je potřeba zachytit závislost, která přetrvává dlouho, jednou z možností je **ARFIMA**. Její parametr diferencování může být zlomkový.

Vedle statistického modelu můžeš zkusit **fuzzy model**. Místo ostré hranice „je chladno“ používá pravidla a míru příslušnosti, takže teplota může odpovídat pojmu „chladno“ zčásti. I u něj rozhoduje, jak funguje na stejných kontrolních datech.

## Výběr a ověření modelu

**Postup Boxe a Jenkinse** střídá návrh modelu, odhad a kontrolu chyb. Při ověřování předpovědi postupujeme v časovém pořadí.

1. **Navrhni model na starším úseku.** Zkontroluj výpadky čidel, nezvyklé špičky a pravidelnost. [[iosak-casove-rady|ACF a PACF]] pomohou zvolit zpoždění. Z tohoto úseku odhadni koeficienty. Pokud se v chybách pořád vrací ranní špička, zkus zachytit její pravidelný vliv.
2. **Porovnej varianty na dalším úseku.** Zkus třeba model s [[iosak-casove-rady|vlnkovou filtrací]] a bez ní. Filtr i jeho nastavení smějí použít jen měření dostupná v okamžiku předpovědi. Odhad odběru porovnej se skutečně naměřeným odběrem před filtrací.
3. **Změř chybu vybraného modelu na závěrečném úseku.** Tyto hodnoty si nech stranou až do této kontroly. Po nasazení dál sleduj chyby. Změna provozu může narušit vztahy, které platily dřív.

![[iosak-pasmo-predikce.png|Odhad modelu a odložená kontrola pracují se známou minulostí. Ve výhledu ukazuje pásmo nejistotu budoucí hodnoty.]]

Na obrázku je jediný kontrolní úsek. Pokud podle něj vybíráme mezi modely, přidáme před výhled ještě závěrečný test na jiných datech.

K bodovému odhadu můžeš přidat **pásmo predikce**. To ukazuje rozmezí budoucích hodnot na zvolené úrovni při předpokladech modelu. Dál do budoucnosti se často rozšiřuje. Z šířky samotné nepoznáš, který model se trefí líp. To zjistíš až z předpovědí a skutečností.

### Případ: spotřeba tepla v Brně

Dodávku tepla je třeba plánovat s předstihem. Zkoumané hodnoty jsou hodinové a odběr se může opakovat po 24 hodinách.

- **Odhad modelu.** Prvních 408 hodinových měření slouží k sestavení modelu s denní sezónností.
- **Kontrola.** Následujících 48 hodin je pro porovnání. V každé hodině spárujeme předpověď s naměřenou hodnotou.
- **Výsledek.** Pro jednu variantu je uvedeno MAPE 13,875 %, po filtraci 13,321 %. Pokud se v obou případech hodnotí stejné skutečné hodnoty a stejný horizont, je to pokles přibližně o **0,55 procentního bodu**. Pro jiný úsek nebo jiný provoz by se přínos musel ověřit znovu.

## Procvičení

Dva modely hlásí MAPE 4 % a 5 %, ale první byl měřen v létě a druhý v zimě. **Který z nich bychom měli vybrat?**

Z těchto dvou hodnot to nepoznáme. Předpovědi obou modelů porovnáme ve stejných hodinách se stejnou naměřenou spotřebou.

## Související stránky

- [[iosak|Operační a systémová analýza]] — přehled témat.
- [[iosak-casove-rady|Časové řady a jejich diagnostika]] — diference, zpoždění a vlnky.
- [[iosak-dolovani-z-dat|Dolování z dat a práce s textem]] — příprava a využití dat.
- [[predikce|Predikce]] — další pohled na předvídání budoucího vývoje.

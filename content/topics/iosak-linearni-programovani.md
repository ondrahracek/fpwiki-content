---
title: "Lineární programování a simplexová metoda"
course: iosak
type: topic
tags: [iosak, optimalizace]
sources: []
created: 2026-12-06
updated: 2026-12-08
---

# Lineární programování a simplexová metoda

Výrobek A vynáší 3 za kus, výrobek B vynáší 2. Dohromady se vejdou nejvýš čtyři kusy. Z toho smíme vyrobit nejvýš dva kusy A a nejvýš tři kusy B. Kolik vyrobíme od každého, abychom získali co nejvyšší výnos?

## Jak sestavit výrobní úlohu

1. **Co můžeme zvolit?** Počet A označíme $x$, počet B označíme $y$. To jsou rozhodovací proměnné. Obě množství mohou být nulová nebo kladná.
2. **Co musí každý plán splnit?** Zapíšeme všechny tři limity výroby. Do společného limitu zabere každý kus jedno místo.
3. **Podle čeho poznáme lepší plán?** Sečteme výnos z A a výnos z B. Výraz $z=3x+2y$ se nazývá účelová funkce. Například jeden kus A a dva kusy B vynesou $3+4=7$.

| Co nás omezuje | Zápis |
|---|---|
| Dohromady vyrobíme nejvýše čtyři jednotky. | $x+y\leq4$ |
| Výrobku A můžeme vyrobit nejvýše dvě jednotky. | $x\leq2$ |
| Výrobku B můžeme vyrobit nejvýše tři jednotky. | $y\leq3$ |

**Lineární programování** hledá nejvyšší nebo nejnižší hodnotu cíle při daných omezeních. V tomto příkladu každý další kus A přidá stejný výnos 3 a zabere stejné jedno místo. Takové příspěvky sčítáme. Součin počtů $xy$ by do lineárního modelu nepatřil.

## Grafické řešení

Každý bod v grafu je jeden výrobní plán. Třeba $(1,2)$ znamená jeden kus A a dva kusy B. **Přípustná oblast** je plocha plánů, které splňují všechny limity najednou. U takové uzavřené a ohraničené oblasti stačí porovnat výnos v jejích rozích, kterým říkáme vrcholy. Mají-li dva sousední vrcholy stejně vysoký nejlepší výnos, dosáhne ho i každý bod na hraně mezi nimi.

### Kolik výnosu ještě dosáhneme?

Fialově jsou povolené plány. Osy se protínají v nule. Vodorovná čára výš v grafu značí limit B ($y=3$), svislá čárkovaná čára limit A ($x=2$) a šikmá čára společný limit ($x+y=4$).

Červená přímka spojuje všechny plány se zvoleným výnosem. **Pokud se dotkne fialové plochy, takový výnos jde získat.** Na posuvníku zkus 6, 10 a 11. Při 6 prochází přímka mimo jiné bodem $(2,0)$. Při 10 se dotýká oblasti v bodě $(2,2)$. Při 11 už celou oblast míjí.

```graph
title: Jak vysoko se dostane výnos
alt: Fialová oblast obsahuje nezáporné hodnoty pod hranicemi y=3 a x+y=4 a vlevo od x=2. Osy se protínají v nule. Při posunutí výnosu na 10 se červená přímka dotkne oblasti v bodě (2, 2), při 11 ji míjí.
xAxis: { label: "x (počet A)", domain: [-0.25, 2.6] }
yAxis: { label: "y (počet B)", domain: [-0.3, 5.8] }
area:
  label: Přípustné plány
  color: fp-purple
  points: [[0, 3], [1, 3], [2, 2]]
params:
  - { name: Vynos, label: "Výnos z", min: 0, max: 12, default: 6, step: 1 }
curves:
  - { fn: "4-x", label: "Společný limit x + y = 4", color: "paper-700" }
  - { fn: "3", label: "Limit B: y = 3", color: "paper-500" }
  - { fn: "(Vynos-3*x)/2", label: "Plány se zvoleným výnosem", color: "fp-red" }
markers:
  - { x: "2", label: "Limit A: x = 2" }
```

## Rovnice a simplexová metoda

**Simplex** začíná v jednom vrcholu a hledá lepší plán po hranách přípustné oblasti. Na obrázku jsou dva kroky. Šipka doprava přidává A, šipka nahoru přidává B.

![[iosak-pripustna-oblast.png|Z nulové výroby přidáme dva kusy A. Potom přidáme dva kusy B.]]

### Tabulkový postup na našem příkladu

Na obrázku sledujeme, kde se naplní první limit. Podrobné změny rovnic jsou v [ručním výpočtu simplexovou tabulkou](#ruční-výpočet-simplexovou-tabulkou).

1. **Přidej A.** A vynáší 3 za kus, B jen 2. Přidáme tedy A, dokud jeho limit dovolí. Zastavíme u **2 A** s výnosem **6**.
2. **Přidej B.** Po dvou kusech A zbývají ve společné kapacitě jen dvě místa. Přidáme **2 B** a výnos stoupne na **10**.
3. **Zkus plán zlepšit.** Místa už jsou plná a limit A je vyčerpaný. Pokud místo jednoho A vyrobíme B, výnos klesne o 1. Nejlepší plán je **2 A a 2 B**.

## Řešitel v Excelu

1. Vyhraď dvě buňky pro počty A a B a třetí pro celkový výnos. Do ní zapiš vzorec, který počítá trojnásobek počtu A plus dvojnásobek počtu B.
2. V Řešiteli zvol jako cíl buňku s výnosem a nastav maximum. Řešitel smí měnit dvě buňky s množstvím. Přidej tři výrobní limity a podmínku, že počty jsou nezáporné. Vyber metodu **Simplex LP**.
3. Ověř výsledek dosazením. Dva kusy A a dva kusy B splňují všechny limity a dávají výnos 10.

MATLAB má pro lineární modely funkci `linprog`, která vždy hledá minimum. Zadáme jí tedy náš výnos s opačným znaménkem, $-3x-2y$. Omezení zadáme stejně. Minimum −10 pak odpovídá nejvyššímu výnosu 10.

## Procvičení

- **Jak přepsat podmínku „nejméně 3 kusy B“ do rovnice?** Vyrobíš-li pět kusů B, jsi dva kusy nad minimem. Od vyráběného množství proto odečti přebytek $s$: $y-s=3$, kde $s\geq0$. U limitu „nejvýš 3“ naopak přičítáš volné místo, $y+s=3$. U zápisu $y-s=3$ nelze začít s nulovou výrobou, protože by vyšel záporný přebytek. Pro sestavení počáteční báze může být potřeba pomocná proměnná.

- **Co se stane, když k dvěma A přidáš tři B?** Vyrobíš pět kusů a překročíš společný limit o jeden. Samotný limit B přitom splníš.
- **Jak dopadne plán s jedním A a třemi B?** Splní všechny limity. Výnos je $3+6=9$, o 1 méně než u dvou A a dvou B.

## Ruční výpočet simplexovou tabulkou

### Výchozí simplexová tabulka

Vedle počtu výrobků chceme evidovat ještě volná místa. Při výrobě dvou A a žádného B například zbývají dvě ze čtyř míst ve společné kapacitě. Tuto **rezervu** označíme $s_1$ a do rovnice ji zapíšeme jako $x+y+s_1=4$. Stejně označíme volná místa v limitu A jako $s_2$ a v limitu B jako $s_3$. Těmto rezervám se říká **přídatné proměnné**.

Každý řádek představuje jednu rovnici. V prvním řádku čti jen hodnoty u $x$, $y$ a $s_1$. Jsou tam tři jedničky a vpravo 4, tedy právě $x+y+s_1=4$. Jedničky u $x$ a $y$ říkají, kolik míst zabere jeden kus. To jsou **technické koeficienty**. Na začátku je výroba nulová, takže sloupec vpravo ukazuje plné rezervy 4, 2 a 3.

| Báze | x | y | s₁ | s₂ | s₃ | Pravá strana |
|---|---:|---:|---:|---:|---:|---:|
| s₁ | 1 | 1 | 1 | 0 | 0 | 4 |
| s₂ | 1 | 0 | 0 | 1 | 0 | 2 |
| s₃ | 0 | 1 | 0 | 0 | 1 | 3 |
| z | −3 | −2 | 0 | 0 | 0 | 0 |

Jak poznáme, co vpravo právě čteme? Vlevo jsou názvy proměnných, které mají v celém svém sloupci jednu jedničku a jinak nuly. Jejich hodnoty můžeme přečíst přímo z pravé strany, pokud ostatní proměnné nastavíme na nulu. Tomuto seznamu proměnných říkáme **báze** a takto upravené tabulce **kanonický tvar vzhledem k bázi**. Spodní řádek stejným způsobem sleduje výnos $z$.

### První krok v tabulce: přidáme A

1. **Vyber sloupec.** Řádek výnosu vyjadřuje rovnici $z-3x-2y=0$. Záporné číslo u $x$ i $y$ znamená, že zvýšením kteréhokoli z nich výnos roste. Tady zvolíme $x$, protože −3 odpovídá většímu přírůstku výnosu za kus.
2. **Najdi řádek, kde dojde kapacita.** Volnou kapacitu vyděl tím, kolik jí zabere jeden přidávaný kus. Podíly počítej jen v řádcích omezení s kladným číslem ve vybraném sloupci. Při zvyšování $x$ tedy porovnáváš $4/1$ a $2/1$. Nula u limitu B znamená, že výroba A z limitu B nic nečerpá. Vyber nejmenší nezáporný podíl, zde 2 u limitu A.
3. **Přepiš rovnice, abys mohl přímo přečíst nový počet A.** Číslo v průsečíku vybraného řádku a sloupce se nazývá **pivot**. Celý řádek vydělíme pivotem, aby na jeho místě byla 1. Tady je pivot už 1. V ostatních řádcích vynulujeme $x$ pomocí násobků vybraného řádku. Děláme tím totéž, jako když z limitu pro A vyjádříme $x=2-s_2$ a dosadíme ho do ostatních rovnic.

Například v rovnici výnosu po dosazení dostaneme $z-3(2-s_2)-2y=0$. Po roznásobení a přesunu konstanty vyjde $z-2y+3s_2=6$. Odtud pochází šestka vpravo dole.

| Báze | x | y | s₁ | s₂ | s₃ | Pravá strana |
|---|---:|---:|---:|---:|---:|---:|
| s₁ | 0 | 1 | 1 | −1 | 0 | 2 |
| x | 1 | 0 | 0 | 1 | 0 | 2 |
| s₃ | 0 | 1 | 0 | 0 | 1 | 3 |
| z | 0 | −2 | 0 | 3 | 0 | 6 |

Přečti vpravo $x=2$ a výnos 6. Společná rezerva $s_1$ klesla na 2. Rezerva v limitu A, $s_2$, je teď mimo bázi, takže je nulová.

### Druhý krok v tabulce: přidáme B

1. **Vyber sloupec $y$.** U $y$ je v řádku výnosu −2, takže přidáním B výnos ještě vzroste.
2. **Porovnej $2/1$ a $3/1$.** Dvě místa zbývají ve společné kapacitě, tři v samotném limitu B. Zastavíme se u dvou a použijeme řádek společné rezervy $s_1$.
3. **Uprav sloupec $y$ stejně jako předtím sloupec $x$.** Vybraný řádek už má jedničku. V ostatních řádcích vynuluj $y$. Při čtení výsledku bude společná rezerva nulová, protože jsme zaplnili všechna místa.

| Báze | x | y | s₁ | s₂ | s₃ | Pravá strana |
|---|---:|---:|---:|---:|---:|---:|
| y | 0 | 1 | 1 | −1 | 0 | 2 |
| x | 1 | 0 | 0 | 1 | 0 | 2 |
| s₃ | 0 | 0 | −1 | 1 | 1 | 1 |
| z | 0 | 0 | 2 | 1 | 0 | 10 |

Vpravo je $x=2$, $y=2$ a u limitu B zbývá jedno volné místo ($s_3=1$). Řádek výnosu čteme jako $z+2s_1+s_2=10$. Výnos dosáhne 10 s nulovými rezervami $s_1$ a $s_2$. Kdybychom v některém z těchto limitů nechali volné místo, výnos by klesl. V řádku už není záporný koeficient, takže jsme podle této znaménkové konvence v optimu. Při obráceném zápisu řádku se obrátí i test znamének.

## Související stránky

- [[operacni-vyzkum|Operační výzkum a snižování rizika]]
- [[iosak|Operační a systémová analýza]]

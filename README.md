# Engeto SQL projekt – Dostupnost potravin a vývoj mezd v ČR
# Engeto SQL project – Food affordability and wages in the Czech Republic

**[Česky](#česky) | [English](#english)**

---

# Česky

Projekt analyzuje dostupnost základních potravin v České republice vzhledem k průměrným mzdám v letech **2006–2018** a porovnává tento vývoj s růstem HDP. Všechny dotazy jsou v souboru [`projekt.sql`](projekt.sql) (PostgreSQL), všechna čísla v tomto dokumentu pocházejí z jejich výstupů.

**Obsah repozitáře**

| Soubor | Popis |
|---|---|
| `projekt.sql` | Skript vytvářející obě výstupní tabulky, kontroly kvality dat (DQ1–DQ6) a dotazy k pěti výzkumným otázkám |
| `README.md` | Tento dokument: metodika, informace o datech a odpovědi na otázky |

**Spuštění:** skript se spouští v databázi se zdrojovými tabulkami Engeto (`czechia_payroll`, `czechia_price`, `countries`, `economies` a příslušné číselníky). Tabulky se před vytvořením mažou (`DROP TABLE IF EXISTS`), takže lze skript pouštět opakovaně. Zdrojové tabulky se nijak neupravují.

---

## 1. Výstupní tabulky a metodika

### `t_marek_jungwirth_project_SQL_primary_final`
Mzdy a ceny potravin v ČR za společné roky (2006–2018). Jeden řádek = **rok × odvětví × kategorie potravin**.

- **Mzdy:** `czechia_payroll`, typ hodnoty `5958` (průměrná hrubá mzda na zaměstnance), kalkulace `200` (přepočtený počet), zprůměrováno přes čtvrtletí. Jde o **měsíční hrubou nominální mzdu**.
- **Ceny:** `czechia_price`, zprůměrováno přes týdny a regiony do ročního průměru za kategorii.
- **Propojení** mzdy a cen probíhá jen přes rok. Hodnota mzdy se proto opakuje pro každou kategorii potravin a cena pro každé odvětví. Analytické dotazy proto před počítáním hodnoty deduplikují nebo agregují.
- **„Průměrná mzda“ v ČR** je v otázkách 2, 4 a 5 **prostý (nevážený) průměr přes 19 odvětví**, nikoli vážený počtem zaměstnanců. Hodnoty se tak mohou lišit od oficiálně publikované průměrné mzdy.

### `t_marek_jungwirth_project_SQL_secondary_final`
HDP, GINI koeficient a populace 45 evropských států (`countries.continent = 'Europe'`) ve stejném období jako primární tabulka (2006–2018), celkem 585 řádků. K zodpovězení výzkumných otázek se z ní používá pouze řádek České republiky (otázka 5); ostatní státy slouží jako dodatečný materiál.

---

## 2. Informace o výstupních datech (chybějící hodnoty a omezení)

| Téma | Zjištění | Dopad |
|---|---|---|
| Společné období | Mzdy i ceny se překrývají v letech 2006–2018 (13 let) | Otázka 1 sleduje mzdy jen v tomto období, ne v celé historii dat o mzdách |
| Odvětví (DQ2) | Všech 19 odvětví má data za všech 13 let, bez mezer | Bez omezení |
| Kategorie potravin (DQ1) | 26 z 27 kategorií má data za všech 13 let, **Jakostní víno bílé jen za 2015–2018** | V roce 2015 vstupuje do průměru cen nová, dražší položka a zkresluje meziroční růst cen (viz níže) |
| Mzdy bez odvětví (DQ3) | Ze zdroje bylo vyřazeno **86 řádků** s typem 5958 a kalkulací 200 bez kódu odvětví | Počet odpovídá zhruba 22 letům × 4 čtvrtletí, takže se pravděpodobně jedná o celorepublikový souhrn, nikoli o chybu. Souhrn se nepoužívá, průměr se počítá z odvětví |
| Ceny bez regionu (DQ4) | **7 217 ze 108 249** cenových řádků (6,7 %) nemá region | Řádky jsou zahrnuty do ročního průměru; vliv na průměr je pravděpodobně malý, nebyl ale samostatně testován |
| Sekundární tabulka (DQ5) | Tabulka má **585 řádků** (45 států × 13 let). Chybí **HDP u 37 řádků (6,3 %)** a **GINI u 124 řádků (21,2 %)**, populace je úplná. Chybějící hodnoty zůstávají `NULL` a nijak se nedoplňují | Česká republika má HDP za všech 13 let (jinak by nešel spočítat růst HDP v otázce 5), takže chybějící hodnoty analýzu ČR neovlivňují. U ostatních států je třeba s `NULL` počítat, zejména u GINI |
| Nominální hodnoty | Mzdy i ceny jsou v běžných cenách, bez očištění o inflaci | Růst mezd je třeba číst jako nominální |

### Vliv vína na růst cen (dotaz 4b)
Meziroční růst průměrné ceny počítaný ze všech kategorií je v roce 2015 nadhodnocený, protože tam vstupuje víno. Porovnání s řadou „bez vína“ (*like-for-like*):

| Rok | Růst cen, všechny kategorie | Růst cen bez vína |
|---|---|---|
| 2015 | −0,55 % | **−2,91 %** |
| 2016 | −1,19 % | −1,42 % |
| 2017 | 9,63 % | **10,12 %** |
| 2018 | 2,17 % | 2,08 % |

V letech 2007–2014 jsou obě řady shodné. Otázky 1–3 se vína netýkají (mzdy, absolutní ceny, růst po jednotlivých kategoriích). Otázky 4 a 5 jsou proto vyhodnoceny pro obě řady.

---

## 3. Odpovědi na výzkumné otázky

### Otázka 1: Rostou v průběhu let mzdy ve všech odvětvích, nebo v některých klesají?

**Mzdy nerostou nepřetržitě ve všech odvětvích.** V letech 2007–2018 se vyskytlo **25 meziročních poklesů**, které postihly **16 z 19 odvětví**. Nikdy neklesly mzdy jen v odvětvích *Ostatní činnosti*, *Zdravotní a sociální péče* a *Zpracovatelský průmysl*. Nejčastěji klesaly mzdy v odvětví *Těžba a dobývání* (4× – v letech 2009, 2013, 2014 a 2016).

| Rok | Počet odvětví s poklesem | Největší pokles |
|---|---|---|
| 2009 | 4 | Těžba a dobývání (−3,12 %) |
| 2010 | 3 | Vzdělávání (−1,68 %) |
| 2011 | 4 | Veřejná správa a obrana (−2,27 %) |
| **2013** | **11** | **Peněžnictví a pojišťovnictví (−8,83 %)** |
| 2014 | 1 | Těžba a dobývání (−0,59 %) |
| 2015 | 1 | Výroba a rozvod elektřiny, plynu, tepla a klimatiz. vzduchu (−1,56 %) |
| 2016 | 1 | Těžba a dobývání (−0,57 %) |

- Nejvýraznější je rok **2013**: pokles zasáhl 11 odvětví, kromě peněžnictví (−8,83 %) také např. výrobu a rozvod elektřiny, plynu a tepla (−4,44 %) nebo těžbu (−3,24 %).
- V letech 2007, 2008, 2012, 2017 a 2018 nepoklesla mzda v žádném odvětví.
- Řádek „Doprava a skladování 2011“ s 0,00 % je ve skutečnosti pokles o 0,50 Kč, který se zaokrouhlil na nulu.
- Průměrná mzda napříč odvětvími za sledované období přesto vzrostla (viz otázka 2).

### Otázka 2: Kolik litrů mléka a kilogramů chleba lze koupit za první a poslední srovnatelné období?

Srovnatelné období zahrnuje roky **2006 (první)** a **2018 (poslední)**. Za průměrnou měsíční hrubou mzdu bylo možné koupit:

| | 2006 | 2018 | Změna |
|---|---|---|---|
| Průměrná mzda | 21 165,18 Kč | 33 091,45 Kč | +56,3 % |
| Cena chleba (1 kg) | 16,12 Kč | 24,24 Kč | +50,4 % |
| **Chleba za mzdu** | **1 312 kg** | **1 365 kg** | **+4,0 %** |
| Cena mléka (1 l) | 14,44 Kč | 19,82 Kč | +37,3 % |
| **Mléko za mzdu** | **1 465 l** | **1 669 l** | **+13,9 %** |

Mzdy rostly rychleji než ceny obou potravin, kupní síla se tedy zvýšila: u chleba mírně (+4,0 %), u mléka výrazněji (+13,9 %). Počty jsou zaokrouhleny dolů na celé jednotky.

### Otázka 3: Která kategorie potravin zdražuje nejpomaleji?

| Pořadí | Kategorie | Průměrný meziroční růst ceny |
|---|---|---|
| 1 | **Cukr krystalový** | **−1,92 %** |
| 2 | Rajská jablka červená kulatá | −0,74 % |
| 3 | Banány žluté | +0,81 % |

**Nejnižší průměrný meziroční růst má cukr krystalový (−1,92 %).** Cukr ani rajská jablka v průměru nezdražovala, ale zlevňovala. Pokud hledáme kategorii, která skutečně zdražuje, ale nejpomaleji, jsou to **banány žluté (+0,81 % ročně)**. Průměr je aritmetický průměr meziročních změn; porovnávají se jen po sobě jdoucí roky.

### Otázka 4: Existuje rok, ve kterém byl meziroční nárůst cen potravin výrazně vyšší než růst mezd (o více než 10 p. b.)?

**Ne, žádný takový rok neexistuje.** Největší rozdíl mezi růstem cen a růstem mezd byl v roce **2013 (6,65 p. b.)**.

| Rok | Růst mezd | Růst cen | Rozdíl (p. b.) |
|---|---|---|---|
| 2007 | 6,88 % | 6,76 % | −0,12 |
| 2008 | 7,69 % | 6,19 % | −1,51 |
| 2009 | 3,07 % | −6,41 % | −9,49 |
| 2010 | 1,91 % | 1,94 % | 0,03 |
| 2011 | 2,33 % | 3,35 % | 1,02 |
| 2012 | 2,93 % | 6,73 % | 3,80 |
| **2013** | −1,56 % | 5,10 % | **6,65** |
| 2014 | 2,57 % | 0,74 % | −1,84 |
| 2015 | 2,60 % | −0,55 % | −3,15 |
| 2016 | 3,64 % | −1,19 % | −4,83 |
| 2017 | 6,17 % | 9,63 % | 3,46 |
| 2018 | 7,70 % | 2,17 % | −5,53 |

- Dotaz vrací všechny roky a sloupec `exceeds_10_pp`, který je u všech řádků `false`.
- **Citlivost na víno (4b):** bez vína vychází v roce 2017 růst cen 10,12 %, ale mzdy rostly o 6,17 %, rozdíl je tedy 3,95 p. b. Závěr se nemění. Rok 2013, ve kterém je rozdíl největší, vínem ovlivněn není.
- Otázku jsem vyložil jako rozdíl o více než 10 procentních bodů mezi růstem cen a růstem mezd (průměr všech kategorií vs. průměr mezd napříč odvětvími).

### Otázka 5: Má výška HDP vliv na změny ve mzdách a cenách potravin (ve stejném nebo následujícím roce)?

Meziroční růst v letech 2007–2018 (dotaz 5a). Sloupec „Ceny bez vína“ je řada upravená o kategorii, která existuje až od roku 2015.

| Rok | HDP | Mzdy | Ceny | Ceny bez vína | Mzdy v dalším roce | Ceny v dalším roce |
|---|---|---|---|---|---|---|
| 2007 | 5,57 % | 6,88 % | 6,76 % | 6,76 % | 7,69 % | 6,19 % |
| 2008 | 2,69 % | 7,69 % | 6,19 % | 6,19 % | 3,07 % | −6,41 % |
| 2009 | −4,66 % | 3,07 % | −6,41 % | −6,41 % | 1,91 % | 1,94 % |
| 2010 | 2,43 % | 1,91 % | 1,94 % | 1,94 % | 2,33 % | 3,35 % |
| 2011 | 1,76 % | 2,33 % | 3,35 % | 3,35 % | 2,93 % | 6,73 % |
| 2012 | −0,79 % | 2,93 % | 6,73 % | 6,73 % | −1,56 % | 5,10 % |
| 2013 | −0,05 % | −1,56 % | 5,10 % | 5,10 % | 2,57 % | 0,74 % |
| 2014 | 2,26 % | 2,57 % | 0,74 % | 0,74 % | 2,60 % | −0,55 % |
| 2015 | 5,39 % | 2,60 % | −0,55 % | −2,91 % | 3,64 % | −1,19 % |
| 2016 | 2,54 % | 3,64 % | −1,19 % | −1,42 % | 6,17 % | 9,63 % |
| 2017 | 5,17 % | 6,17 % | 9,63 % | 10,12 % | 7,70 % | 2,17 % |
| 2018 | 3,20 % | 7,70 % | 2,17 % | 2,08 % | – | – |

Pearsonova korelace růstu HDP s růstem mezd a cen (dotaz 5b):

| | Stejný rok | Následující rok |
|---|---|---|
| Mzdy | 0,44 (p ≈ 0,15) | **0,68 (p ≈ 0,02)** |
| Ceny, všechny kategorie | 0,49 (p ≈ 0,11) | −0,03 (p ≈ 0,93) |
| Ceny bez vína | 0,41 (p ≈ 0,18) | −0,04 (p ≈ 0,91) |

*P-hodnoty jsou orientační, dopočítané z tabulky 5a mimo SQL (11 dvojic pro následující rok, 12 pro stejný rok).*

**Závěr**

- **Mzdy:** růst HDP se projevuje v růstu mezd **s ročním zpožděním** (r = 0,68). Tento výsledek je stabilní: po vynechání kteréhokoli jednoho roku zůstává korelace mezi 0,61 a 0,80. Ve stejném roce je vazba slabší a nejistá (r = 0,44).
  - Po silném růstu HDP v roce 2007 (+5,57 %) vzrostly mzdy v roce 2008 o 7,69 %. Po růstu v roce 2017 (+5,17 %) vzrostly mzdy v roce 2018 o 7,70 %.
  - Po růstu HDP v roce 2015 (+5,39 %) mzdy v témže roce nezrychlily (+2,60 % oproti +2,57 % v roce 2014). Zrychlení přišlo až v roce 2016 (+3,64 %).
  - Po poklesu HDP v letech 2012 (−0,79 %) a 2013 (−0,05 %) klesly mzdy v roce 2013 o 1,56 %. Je to jediný rok v datech, kdy klesla průměrná mzda.
- **Ceny potravin:** stabilní vztah k HDP **nevychází**. Zdánlivě středně silná korelace ve stejném roce (r = 0,49) pochází **výhradně z roku 2009** (HDP −4,66 %, ceny −6,41 %). Po vynechání tohoto roku klesá na 0,00. V následujícím roce je korelace nulová (−0,03). Silný růst HDP v letech 2007, 2015 a 2017 provázely ceny +6,76 %, −0,55 % a +9,63 %, tedy bez jednotného směru. Použití řady bez vína závěr nemění.
- **Omezení:** v datech je jen 11–12 pozorování, korelace neznamená příčinnost a ceny potravin ovlivňují i další faktory (zemědělská produkce, počasí, kurz měny, daně), které analýza neobsahuje.

---

## 4. Omezení analýzy (shrnutí)

- Analýza používá **nominální** mzdy a ceny, bez očištění o inflaci.
- „Průměrná mzda“ je nevážený průměr 19 odvětví.
- Průměrná cena „všech potravin“ je prostý průměr cen kategorií s různými jednotkami (kg, l, ks); používá se jen pro meziroční **změny**, nikoli pro úroveň cen.
- Řada všech kategorií je v roce 2015 zkreslená vstupem vína; kontrola je v dotazu 4b a v otázkách 4 a 5.
- Korelace v otázce 5 vychází z malého počtu pozorování (11–12).

---

# English

The project analyses the affordability of basic foods in the Czech Republic relative to average wages in **2006–2018** and compares this development with GDP growth. All queries are in [`projekt.sql`](projekt.sql) (PostgreSQL); every number in this document comes from their output.

**Repository contents**

| File | Description |
|---|---|
| `projekt.sql` | Script that creates both output tables, data quality checks (DQ1–DQ6) and the queries for the five research questions |
| `README.md` | This document: methodology, notes on the data and answers to the questions |

**Running it:** the script runs in a database with the Engeto source tables (`czechia_payroll`, `czechia_price`, `countries`, `economies` and the related code lists). The output tables are dropped before they are created (`DROP TABLE IF EXISTS`), so the script can be re-run. Source tables are never modified.

---

## 1. Output tables and methodology

### `t_marek_jungwirth_project_SQL_primary_final`
Wages and food prices in the Czech Republic for the years both are available (2006–2018). One row = **year × industry × food category**.

- **Wages:** `czechia_payroll`, value type `5958` (average gross wage per employee), calculation `200` (full-time equivalent), averaged over quarters. This is the **monthly gross nominal wage**.
- **Prices:** `czechia_price`, averaged over weeks and regions into an annual average per category.
- **Wages and prices are joined only by year.** The wage value therefore repeats for every food category and the price for every industry. The analytical queries deduplicate or aggregate before computing anything.
- **The "average wage" in the Czech Republic** in questions 2, 4 and 5 is a **simple (unweighted) average across 19 industries**, not weighted by the number of employees. It can therefore differ from the officially published average wage.

### `t_marek_jungwirth_project_SQL_secondary_final`
GDP, GINI coefficient and population of 45 European countries (`countries.continent = 'Europe'`) over the same period as the primary table (2006–2018), 585 rows in total. Only the Czech Republic rows are used to answer the research questions (question 5); the other countries are supplementary material.

---

## 2. Notes on the output data (missing values and limitations)

| Topic | Finding | Impact |
|---|---|---|
| Common period | Wages and prices overlap in 2006–2018 (13 years) | Question 1 looks at wages only in this period, not over the whole wage history |
| Industries (DQ2) | All 19 industries have data for all 13 years, with no gaps | No limitation |
| Food categories (DQ1) | 26 of 27 categories have data for all 13 years; **quality white wine only for 2015–2018** | In 2015 a new, more expensive item enters the price average and distorts the year-on-year price growth (see below) |
| Wages without industry (DQ3) | **86 rows** with type 5958 and calculation 200 but no industry code were excluded | The count matches roughly 22 years × 4 quarters, so it is most likely the national total, not an error. The total is not used; the average is computed from the industries |
| Prices without region (DQ4) | **7,217 of 108,249** price rows (6.7 %) have no region | These rows are included in the annual average; the effect on the average is probably small but was not tested separately |
| Secondary table (DQ5) | The table has **585 rows** (45 countries × 13 years). **GDP is missing in 37 rows (6.3 %)** and **GINI in 124 rows (21.2 %)**; population is complete. Missing values stay `NULL` and are not imputed | The Czech Republic has GDP for all 13 years (otherwise GDP growth in question 5 could not be computed), so missing values do not affect the Czech analysis. For other countries, `NULL` values need to be handled, especially for GINI |
| Nominal values | Wages and prices are in current prices, not adjusted for inflation | Wage growth must be read as nominal |

### Effect of wine on price growth (query 4b)
Year-on-year growth of the average price across all categories is overstated in 2015 because wine enters the data. Comparison with the series "without wine" (*like-for-like*):

| Year | Price growth, all categories | Price growth without wine |
|---|---|---|
| 2015 | −0.55 % | **−2.91 %** |
| 2016 | −1.19 % | −1.42 % |
| 2017 | 9.63 % | **10.12 %** |
| 2018 | 2.17 % | 2.08 % |

In 2007–2014 both series are identical. Questions 1–3 are not affected by wine (wages, absolute prices, growth per category). Questions 4 and 5 are therefore evaluated for both series.

---

## 3. Answers to the research questions

### Question 1: Do wages rise over the years in all industries, or do they fall in some?

**Wages do not rise continuously in all industries.** In 2007–2018 there were **25 year-on-year declines**, affecting **16 of 19 industries**. Wages never fell only in *Other service activities*, *Human health and social work* and *Manufacturing*. Wages fell most often in *Mining and quarrying* (4 times: in 2009, 2013, 2014 and 2016).

| Year | Industries with a decline | Largest decline |
|---|---|---|
| 2009 | 4 | Mining and quarrying (−3.12 %) |
| 2010 | 3 | Education (−1.68 %) |
| 2011 | 4 | Public administration and defence (−2.27 %) |
| **2013** | **11** | **Financial and insurance activities (−8.83 %)** |
| 2014 | 1 | Mining and quarrying (−0.59 %) |
| 2015 | 1 | Electricity, gas, steam and air conditioning supply (−1.56 %) |
| 2016 | 1 | Mining and quarrying (−0.57 %) |

- The most striking year is **2013**: the decline hit 11 industries; besides finance (−8.83 %) also, for example, electricity, gas and heat supply (−4.44 %) and mining (−3.24 %).
- In 2007, 2008, 2012, 2017 and 2018 wages did not fall in any industry.
- The row "Transportation and storage 2011" with 0.00 % is actually a decline of CZK 0.50 that rounds to zero.
- The average wage across industries still rose over the period (see question 2).

### Question 2: How many litres of milk and kilograms of bread can be bought in the first and last comparable period?

The comparable period covers **2006 (first)** and **2018 (last)**. The average monthly gross wage could buy:

| | 2006 | 2018 | Change |
|---|---|---|---|
| Average wage | CZK 21,165.18 | CZK 33,091.45 | +56.3 % |
| Price of bread (1 kg) | CZK 16.12 | CZK 24.24 | +50.4 % |
| **Bread per wage** | **1,312 kg** | **1,365 kg** | **+4.0 %** |
| Price of milk (1 l) | CZK 14.44 | CZK 19.82 | +37.3 % |
| **Milk per wage** | **1,465 l** | **1,669 l** | **+13.9 %** |

Wages grew faster than the prices of both foods, so purchasing power increased: slightly for bread (+4.0 %), more for milk (+13.9 %). Quantities are rounded down to whole units.

### Question 3: Which food category is getting more expensive the slowest?

| Rank | Category | Average year-on-year price growth |
|---|---|---|
| 1 | **Granulated sugar** | **−1.92 %** |
| 2 | Red round tomatoes | −0.74 % |
| 3 | Yellow bananas | +0.81 % |

**Granulated sugar has the lowest average year-on-year growth (−1.92 %).** On average, sugar and tomatoes did not get more expensive but cheaper. If we look for a category that actually gets more expensive, but the slowest, it is **yellow bananas (+0.81 % per year)**. The average is the arithmetic mean of year-on-year changes; only consecutive years are compared.

### Question 4: Is there a year in which food prices grew significantly faster than wages (by more than 10 percentage points)?

**No, there is no such year.** The largest gap between price growth and wage growth was in **2013 (6.65 pp)**.

| Year | Wage growth | Price growth | Difference (pp) |
|---|---|---|---|
| 2007 | 6.88 % | 6.76 % | −0.12 |
| 2008 | 7.69 % | 6.19 % | −1.51 |
| 2009 | 3.07 % | −6.41 % | −9.49 |
| 2010 | 1.91 % | 1.94 % | 0.03 |
| 2011 | 2.33 % | 3.35 % | 1.02 |
| 2012 | 2.93 % | 6.73 % | 3.80 |
| **2013** | −1.56 % | 5.10 % | **6.65** |
| 2014 | 2.57 % | 0.74 % | −1.84 |
| 2015 | 2.60 % | −0.55 % | −3.15 |
| 2016 | 3.64 % | −1.19 % | −4.83 |
| 2017 | 6.17 % | 9.63 % | 3.46 |
| 2018 | 7.70 % | 2.17 % | −5.53 |

- The query returns all years and an `exceeds_10_pp` column, which is `false` in every row.
- **Sensitivity to wine (4b):** without wine, price growth in 2017 is 10.12 % while wages grew by 6.17 %, a gap of 3.95 pp. The conclusion does not change. 2013, the year with the largest gap, is not affected by wine.
- I read the question as a gap of more than 10 percentage points between price growth and wage growth (average of all categories vs. average wage across industries).

### Question 5: Does GDP affect changes in wages and food prices (in the same or the following year)?

Year-on-year growth in 2007–2018 (query 5a). The "Prices without wine" column is the series adjusted for the category that exists only from 2015.

| Year | GDP | Wages | Prices | Prices without wine | Wages next year | Prices next year |
|---|---|---|---|---|---|---|
| 2007 | 5.57 % | 6.88 % | 6.76 % | 6.76 % | 7.69 % | 6.19 % |
| 2008 | 2.69 % | 7.69 % | 6.19 % | 6.19 % | 3.07 % | −6.41 % |
| 2009 | −4.66 % | 3.07 % | −6.41 % | −6.41 % | 1.91 % | 1.94 % |
| 2010 | 2.43 % | 1.91 % | 1.94 % | 1.94 % | 2.33 % | 3.35 % |
| 2011 | 1.76 % | 2.33 % | 3.35 % | 3.35 % | 2.93 % | 6.73 % |
| 2012 | −0.79 % | 2.93 % | 6.73 % | 6.73 % | −1.56 % | 5.10 % |
| 2013 | −0.05 % | −1.56 % | 5.10 % | 5.10 % | 2.57 % | 0.74 % |
| 2014 | 2.26 % | 2.57 % | 0.74 % | 0.74 % | 2.60 % | −0.55 % |
| 2015 | 5.39 % | 2.60 % | −0.55 % | −2.91 % | 3.64 % | −1.19 % |
| 2016 | 2.54 % | 3.64 % | −1.19 % | −1.42 % | 6.17 % | 9.63 % |
| 2017 | 5.17 % | 6.17 % | 9.63 % | 10.12 % | 7.70 % | 2.17 % |
| 2018 | 3.20 % | 7.70 % | 2.17 % | 2.08 % | – | – |

Pearson correlation of GDP growth with wage and price growth (query 5b):

| | Same year | Following year |
|---|---|---|
| Wages | 0.44 (p ≈ 0.15) | **0.68 (p ≈ 0.02)** |
| Prices, all categories | 0.49 (p ≈ 0.11) | −0.03 (p ≈ 0.93) |
| Prices without wine | 0.41 (p ≈ 0.18) | −0.04 (p ≈ 0.91) |

*P-values are indicative, computed from table 5a outside SQL (11 pairs for the following year, 12 for the same year).*

**Conclusion**

- **Wages:** GDP growth shows up in wage growth **with a one-year lag** (r = 0.68). This result is robust: leaving out any single year keeps the correlation between 0.61 and 0.80. In the same year the relationship is weaker and uncertain (r = 0.44).
  - After strong GDP growth in 2007 (+5.57 %), wages rose by 7.69 % in 2008. After growth in 2017 (+5.17 %), wages rose by 7.70 % in 2018.
  - After GDP growth in 2015 (+5.39 %), wages did not accelerate in the same year (+2.60 % vs. +2.57 % in 2014). The acceleration came only in 2016 (+3.64 %).
  - After GDP declines in 2012 (−0.79 %) and 2013 (−0.05 %), wages fell by 1.56 % in 2013. It is the only year in the data in which the average wage fell.
- **Food prices:** there is **no** stable relationship with GDP. The seemingly moderate same-year correlation (r = 0.49) comes **entirely from 2009** (GDP −4.66 %, prices −6.41 %). Without that year it drops to 0.00. In the following year the correlation is zero (−0.03). Strong GDP growth in 2007, 2015 and 2017 came with price changes of +6.76 %, −0.55 % and +9.63 %, with no common direction. Using the series without wine does not change the conclusion.
- **Limitations:** the data has only 11–12 observations, correlation does not imply causation, and food prices are also driven by other factors (agricultural output, weather, exchange rate, taxes) that the analysis does not include.

---

## 4. Limitations of the analysis (summary)

- The analysis uses **nominal** wages and prices, not adjusted for inflation.
- The "average wage" is an unweighted average of 19 industries.
- The average price of "all foods" is a simple average of category prices with different units (kg, l, pcs); it is used only for year-on-year **changes**, not for price levels.
- The all-categories series is distorted in 2015 by wine entering the data; this is checked in query 4b and in questions 4 and 5.
- The correlations in question 5 are based on a small number of observations (11–12).

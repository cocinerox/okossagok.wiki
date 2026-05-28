Az alábbiak mind **geometriai hipergráfok színezéséhez** kapcsolódó, aktívan kutatott problémakörök. Többnél nem feltétlenül a „nagy sejtés” megoldása reális kezdőként, hanem **speciális esetek, pontos konstansok, alsó korlátok, számítógépes ellenpéldakeresés** adhatnak jó belépési pontot.

Jelölésként: ha $\mathcal R$ egy geometriai tartománycsalád, pl. téglalapok, körök, háromszögek, akkor a pontokból és a tartományok által kimetszett részhalmazokból hipergráf lesz:

$$
H(P,\mathcal R)=\{P\cap R: R\in\mathcal R\}.
$$

---

## 1. Cover-decomposition sejtés homotetikus konvex sokszögekre

**Probléma.** Legyen $Q$ egy rögzített konvex sokszög. Igaz-e, hogy létezik olyan konstans $m=m(Q)$, hogy minden $m$-szeres fedés a síkon $Q$ homotetikus példányaival két fedésre bontható?

Másképp: ki lehet-e színezni pirosra-kékre a sokszögeket úgy, hogy minden pontot, amelyet legalább $m$ sokszög fed, fedjen piros és kék sokszög is?

**Miért érdekes?** Ez a Pach-féle cover-decomposition témakör egyik központi iránya. Transzlátumokra sok minden ismert, háromszögek homotetikus példányaira is vannak erős eredmények, de az általános homotetikus sokszög-változatok körül még sok a nyitott kérdés.

**Kezdőbarát belépő:** speciális sokszögek, pl. négyzetek, paralelogrammák, szabályos ötszögek; kis fedési multiplicitások; véges pontrendszerre átírt duális változatok.

Kulcsszavak: *cover-decomposability, Pach, Pálvölgyi, Tóth, homothets of polygons*.

---

## 2. Homotetikus háromszögek / 3-dimenziós oktánsok pontos küszöbei

A homotetikus háromszögek színezési problémája szorosan kapcsolódik a $\mathbb R^3$-beli oktánsokhoz.

**Tipikus kérdés.** Mi a legkisebb $m$, amelyre igaz, hogy bármely véges ponthalmaz kétszínezhető úgy, hogy minden elég sok pontot tartalmazó homotetikus háromszög mindkét színt tartalmazza?

Többszínű változatban: létezik-e kis, lehetőleg lineáris $m(k)$, hogy minden legalább $m(k)$ pontot tartalmazó tartomány mind a $k$ színt lássa?

**Sejtett viselkedés.** Az optimális küszöb valószínűleg lineáris $k$-ban:

$$
m(k)=\Theta(k),
$$

de a pontos konstansok és kis $k$-k esetei sokszor nyitottak vagy nem élesek.

**Kezdőbarát belépő:** számítógépes keresés kis ponthalmazokra; alsó korlátos konstrukciók; speciális pontelrendezések, pl. rácspontok, konvex helyzetű pontok.

---

## 3. Polikromatikus színezés tengelypárhuzamos téglalapokra

Legyen $\mathcal R$ a síkbeli tengelypárhuzamos téglalapok családja. Definiáljuk $p_{\mathcal R}(k)$-t úgy, mint a legkisebb $m$-et, amelyre minden véges ponthalmaz $k$-színezhető úgy, hogy minden legalább $m$ pontot tartalmazó tengelypárhuzamos téglalap mind a $k$ színt tartalmazza.

**Sejtés / nyitott irány.**

$$
p_{\mathcal R}(k)=O(k)
$$

vagy legalábbis a jelenlegi ismert korlátok javítása.

**Miért jó kezdőnek?** A téglalapok nagyon konkrét objektumok. Könnyű példákat rajzolni, programozni, SAT/ILP-modelleket írni, és kis $k$-ra pontos értékeket keresni.

**Belépő kérdések:**

- Mi a pontos küszöb $k=2$-re bizonyos speciális ponthalmazokra?
- Mi történik rácspontokra?
- Mi történik „általános helyzetű” pontokra?
- Lehet-e jobb alsó korlátot konstruálni?

Kulcsszavak: *polychromatic coloring, axis-parallel rectangles, geometric hypergraphs*.

---

## 4. Polikromatikus színezés körökre és pszeudokörökre

**Probléma.** Adott egy véges ponthalmaz a síkon. Színezzük ki $k$ színnel úgy, hogy minden elég sok pontot tartalmazó körlap mind a $k$ színt tartalmazza.

A természetes sejtés itt is az, hogy az optimális küszöb lineáris legyen:

$$
p_{\text{disks}}(k)=O(k).
$$

Hasonló kérdés vizsgálható pszeudokörökre vagy pszeudodiszkekre is.

**Miért aktív?** Körök és diszkek esetén a tartománycsalád geometriailag egyszerűnek tűnik, de kombinatorikailag sokkal nehezebb, mint a félsíkok vagy intervallumok.

**Kezdőbarát belépő:** egységkörök, azonos sugarú körök, ponthalmazok rácson, kis $k$-k, alsó korlátos példák keresése.

---

## 5. Conflict-free coloring tengelypárhuzamos téglalapokra

Conflict-free színezésnél azt akarjuk, hogy minden tartományban legyen olyan szín, amely pontosan egyszer fordul elő.

**Klasszikus nyitott irány.** Legyen $P$ egy $n$-elemű ponthalmaz a síkon. Hány szín kell ahhoz, hogy minden tengelypárhuzamos téglalap, amely tartalmaz legalább egy pontot, conflict-free legyen?

Ismert, hogy legalább $\Omega(\log n)$ szín kell, és vannak polilogaritmikus felső korlátok. A természetes sejtés:

$$
\chi_{\mathrm{CF}}(P,\text{rectangles})=O(\log n).
$$

**Miért jó kezdőnek?** Nagyon könnyen megfogalmazható, és algoritmikus, kombinatorikus, illetve számítógépes módszerekkel is támadható.

**Belépő kérdések:**

- speciális ponthalmazokra bizonyítani $O(\log n)$-et;
- jobb alsó korlátot adni;
- kis $n$-re pontos értékeket számolni;
- randomizált vagy rekurzív színezési algoritmusokat vizsgálni.

Kulcsszavak: *conflict-free coloring, axis-parallel rectangles, Smorodinsky*.

---

## 6. Conflict-free coloring magasabb dimenziós dobozokra

Legyenek a tartományok tengelypárhuzamos dobozok $\mathbb R^d$-ben.

**Sejtett viselkedés.** Az optimális conflict-free színszám valószínűleg valamilyen alacsony fokú polilogaritmikus függvény, gyakran a következő alakot várják:

$$
O(\log^{d-1} n)
$$

vagy ehhez közeli korlátot.

**Miért nehéz?** Már $d=2$-ben is vannak nyitott kérdések. Magasabb dimenzióban az indukciós módszerek működnek, de gyakran nem optimálisak.

**Kezdőbarát belépő:** $d=3$-ban speciális dobozcsaládok, pl. „anchored boxes”, „dominance ranges”, oktánsok.

---

## 7. Unique-maximum coloring geometriai hipergráfokra

Ez a conflict-free coloring erősebb változata. A pontokat pozitív egész számokkal színezzük, és azt akarjuk, hogy minden hiperélben a maximális szín pontosan egyszer forduljon elő.

**Nyitott irány.** Tengelypárhuzamos téglalapokra, dobozokra, diszkekre mennyi a minimális unique-maximum színszám?

Sok esetben azt várják, hogy ugyanabban a nagyságrendben legyen, mint a conflict-free coloring, de ez nem mindig ismert.

**Kezdőbarát belépő:** kis ponthalmazokra számítógépes keresés; speciális tartománycsaládok; relációk bizonyítása conflict-free és unique-maximum színezések között.

Kulcsszavak: *unique-maximum coloring, vertex ranking, conflict-free coloring*.

---

## 8. Online conflict-free coloring

Itt a pontok egyesével érkeznek, és megérkezéskor azonnal színt kell kapniuk; később nem változtathatjuk a színüket.

**Probléma.** Mennyivel több szín kell online módon, mint offline?

Intervallumokra már sok ismert eredmény van, de téglalapokra, diszkekre, félterekre és magasabb dimenziós tartományokra sok kérdés nyitott.

**Sejtett irány.** Sok családra polilogaritmikus online színszámot várnak, de az optimális nagyságrend gyakran ismeretlen.

**Miért jó kezdőnek?** Egyszerű algoritmusokat lehet tervezni, majd ellenpéldákat keresni. Nagyon programozható terület.

Kulcsszavak: *online conflict-free coloring, online geometric hypergraphs*.

---

## 9. Property B geometriai hipergráfokra

A Property B azt jelenti, hogy a hipergráf csúcsai kétszínezhetők úgy, hogy egy hiperél se legyen egyszínű.

Geometriai változatban: adott tartománycsalád $\mathcal R$. Mekkora $m$ kell ahhoz, hogy minden $m$-uniform vagy minden legalább $m$ pontot tartalmazó geometriai hiperél kétszínezhető legyen nem-monokromatikusan?

**Természetes sejtések.**

- Félterekre, intervallumokra könnyebb.
- Téglalapokra, diszkekre, háromszögekre sokkal nehezebb.
- Sok esetben a lineáris vagy kis konstans küszöbök pontos értékei nyitottak.

**Kezdőbarát belépő:** explicit ellenpéldák konstruálása kis $m$-re; algoritmikus kétszínezés; véges pontkonfigurációk vizsgálata.

---

## 10. Hadwiger–Nelson-probléma mint geometriai hipergráf-színezés

Bár ez gráfszínezési probléma, gráf tekinthető 2-uniform hipergráfnak.

**Probléma.** Hány szín kell a sík pontjainak kiszínezéséhez úgy, hogy két egységtávolságra levő pont ne legyen azonos színű?

Jelenleg ismert:

$$
5 \leq \chi(\mathbb R^2) \leq 7.
$$

**Nagy kérdés.** A pontos érték 5, 6 vagy 7?

**Miért jó kezdőnek?** Finite unit-distance graphokat lehet keresni számítógéppel. Aubrey de Grey 2018-as eredménye is számítógépes és kombinatorikus konstrukcióból indult.

**Belépő irányok:**

- kis egységtávolság-gráfok kromatikus számának vizsgálata;
- 5-kromatikus gráfok egyszerűsítése;
- új alsó korlátos konstrukciók keresése;
- SAT-solveres színezhetőségi tesztek.

Kulcsszavak: *Hadwiger–Nelson problem, unit distance graphs, chromatic number of the plane*.

---

## 11. Geometriai Ramsey-típusú hipergráf-színezések

Adott egy alakzat vagy ponthalmaz $S$. A hiperélek legyenek $S$ egybevágó vagy homotetikus másolatai.

**Kérdés.** Ha a síkot vagy egy nagy ponthalmazt véges sok színnel színezzük, muszáj-e megjelenjen egyszínű másolata $S$-nek?

Ez a klasszikus Ramsey-elmélet geometriai változata.

**Nyitott irányok.**

- Mely kis ponthalmazok Ramsey-tulajdonságúak a síkban?
- Mi történik csak rácspontokon?
- Mi történik homotetikus, nem pedig egybevágó másolatokkal?
- Hány színre igaz az állítás?

**Kezdőbarát belépő:** kis konfigurációk, pl. háromszögek, téglalapok, négyzetek; számítógépes színezések keresése.

Kulcsszavak: *Euclidean Ramsey theory, geometric Ramsey hypergraphs*.

---

## 12. Pontos konstansok „egyszerű” tartománycsaládokra

Sokszor nem a létezés a nyitott, hanem a pontos legjobb konstans.

Példák:

- félsíkok;
- sávok;
- kvadránsok;
- bottomless rectangle-ök;
- anchored rectangle-ök;
- intervallumok magasabb dimenziós megfelelői;
- háromszögek speciális családjai.

**Tipikus sejtésforma.**

$$
m(k)=ak+b
$$

valamilyen kis $a,b$ konstanssal.

**Miért jó kezdőnek?** Ezeknél a problémáknál gyakran elég elemi kombinatorika, rendezések, indukció, extremális példák és kis számítógépes keresés.

---

# Kezdőként melyikkel érdemes kezdeni?

Szerintem a legjobb belépési pontok:

1. **Conflict-free coloring tengelypárhuzamos téglalapokra.**  
   Könnyű megérteni, aktív, sok részprobléma van.

2. **Polikromatikus színezés téglalapokra vagy háromszögekre.**  
   Jól programozható, sok kis konstansos kérdés van.

3. **Hadwiger–Nelson véges egységtávolság-gráfokon.**  
   Nagyon konkrét, számítógéppel is jól vizsgálható.

4. **Homotetikus háromszögek / oktánsok pontos küszöbei.**  
   Mély téma, de vannak jól elkülöníthető kis esetek.

5. **Geometriai Ramsey-problémák kis konfigurációkra.**  
   Jó kombinatorikus játszótér, sok részben nyitott kérdéssel.

Ha konkrét kutatási témát keresel, akkor érdemes választani egy tartománycsaládot, például tengelypárhuzamos téglalapokat, és definiálni egy pontos paramétert, például:

$$
p_{\mathcal R}(2)=?
$$

vagy

$$
\chi_{\mathrm{CF}}(n,\mathcal R)=?
$$

majd kis $n$-re, speciális ponthalmazokra vagy algoritmikus színezésekre koncentrálni.
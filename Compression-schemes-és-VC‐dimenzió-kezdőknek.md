Az alábbiak mind a **compression schemes** és a **VC-dimenzió** körébe tartozó, viszonylag könnyen megfogalmazható, de aktívan kutatott problémák. Fontos megjegyzés: a nagy általános sejtések nagyon nehezek, viszont **kis VC-dimenzióra, speciális osztályokra, véges példákra, számítógépes kereséssel vagy extremális kombinatorikai módszerekkel** kezdő kutató is reálisan találhat új eredményeket.

Legyen egy konceptusosztály  

$$
\mathcal C\subseteq \{0,1\}^X
$$

és legyen $\mathrm{VCdim}(\mathcal C)=d$. Egy $k$-méretű sample compression scheme nagyjából azt jelenti, hogy minden realizálható mintából elég megtartani legfeljebb $k$ címkézett pontot, amelyekből visszaállítható egy hipotézis, amely az egész eredeti mintán helyes.

---

## 1. Littlestone–Warmuth sample compression conjecture

**Sejtés.** Minden VC-dimenzió $d$-jű konceptusosztálynak van $O(d)$-méretű compression scheme-je.

Az erősebb, klasszikus forma:

$$
\text{minden VC-dimenzió } d \text{ osztály tömöríthető } d \text{ pontra.}
$$

**Mi ismert?**  
Általánosan jelenleg exponenciális méretű felső korlát ismert, nagyjából

$$
2^{O(d)}.
$$

A lineáris, különösen az optimális $d$-méretű változat nyitott.

**Miért lehet kezdőnek is érdekes?**  
Nem kell rögtön az általános sejtést támadni. Lehet vizsgálni:

- kis $d$-re,
- véges alaphalmazokon,
- speciális konceptusosztályokra,
- számítógépes kereséssel,
- minimális ellenpéldák kizárásával.

---

## 2. A VC-dimenzió $2$ esete

**Probléma.** Igaz-e, hogy minden VC-dimenzió $2$-jű konceptusosztály tömöríthető $2$ pontra?

Ez az általános sejtés legelső igazán nemtriviális esetei közé tartozik.

**Mi ismert?**

- VC-dimenzió $1$-re az optimális kompresszió lényegében ismert.
- VC-dimenzió $2$-re a teljes, optimális $2$-méretű állítás még mindig nagyon nehéz.

**Kezdőbarát irányok.**

- Véges $\mathcal C\subseteq \{0,1\}^n$ osztályok számítógépes generálása.
- Kis $n$-re minden VC-dimenzió $2$-jű osztály tesztelése.
- Speciális szerkezetű $VC-2$ osztályok: gráfok, intervallumok, részbenrendezett halmazok, körívek stb.
- „Minimális ellenpélda” tulajdonságainak vizsgálata.

Ez talán az egyik legjobb belépési pont.

---

## 3. Alsó korlátok mintakompresszióra

**Probléma.** Létezik-e VC-dimenzió $d$-jű konceptusosztály, amelyhez minden kompressziós séma mérete nagyobb, mint $d$, például $d+1$, vagy akár $\Omega(d\log d)$?

**Mi ismert?**

- Triviálisan kell legalább $d$ pont bizonyos osztályokra, például a teljes $d$-dimenziós kockára.
- Nincsenek erős, általános, szuperlineáris alsó korlátok.
- Egy explicit $d+1$-es alsó korlát is nagyon érdekes lenne bizonyos formális modellekben.

**Kezdőbarát irányok.**

- Véges $0-1$ mátrixok vizsgálata.
- Counting argumentek.
- SAT/ILP-alapú keresés: adott $\mathcal C$-re létezik-e $k$-kompresszió?
- Kis $d,n$ esetek teljes feltérképezése.

Ez jó téma lehet annak, aki szeret kombinatorikát és számítógépes kísérletezést.

---

## 4. Proper sample compression conjecture

A kompressziós séma lehet **proper** vagy **improper**. Proper esetben a rekonstruált hipotézisnek magában az eredeti konceptusosztályban kell lennie:

$$
h\in \mathcal C.
$$

Improper esetben a visszaállított hipotézis kívül is lehet $\mathcal C$-n, csak a mintán kell helyesnek lennie.

**Sejtésszerű kérdés.** Minden VC-dimenzió $d$-jű osztálynak van-e proper kompressziós sémája $O(d)$ mérettel?

Erősebb változat:

$$
\text{van-e mindig proper kompresszió méret } d?
$$

**Miért érdekes?**

A proper változat sokkal természetesebb geometriai és kombinatorikai osztályoknál, például:

- intervallumok,
- téglatestek,
- félsíkok,
- monoton osztályok,
- gráfokon definiált osztályok.

**Kezdőbarát irány.**

Válassz ki egy konkrét természetes osztályt, és keresd meg az optimális proper kompressziót. Például:

- intervallumok uniói,
- tengelypárhuzamos téglalapok,
- részbenrendezett halmazok felső halmazai,
- gráfok vágásai,
- fákon definiált konvex részhalmazok.

---

## 5. Unlabeled sample compression

A szokásos kompresszióban a megtartott pontok címkékkel együtt szerepelnek. Az **unlabeled compression** esetben csak a pontokat tartjuk meg, a címkéket nem.

Ez erősebb követelmény.

**Probléma.** Milyen VC-dimenzió $d$-jű osztályokra létezik $d$-méretű vagy $O(d)$-méretű unlabeled compression scheme?

**Kapcsolódó sejtés.** Sok természetes osztály esetében az optimális címkézett kompresszió mellett optimális címkézetlen kompresszió is létezik.

**Kezdőbarát irányok.**

- Konkrét osztályokra explicit unlabeled sémák építése.
- Annak vizsgálata, mikor lehet a címkéket „kikövetkeztetni” a kiválasztott pontokból.
- Finite set systems: $\mathcal C\subseteq 2^X$ kis $|X|$-re.

Kulcsszavak kereséshez:

- unlabeled compression,
- no-clash teaching,
- representation maps,
- one-inclusion graph.

---

## 6. No-clash teaching maps

Ez a sample compressionhöz közeli, tisztán kombinatorikus fogalom.

Egy tanítási leképezés minden konceptushoz $c\in\mathcal C$ rendel egy kis részhalmazt $T(c)\subseteq X$. A „no-clash” feltétel azt mondja ki, hogy két különböző konceptus tanítóhalmaza nem lehet egyszerre kompatibilis úgy, hogy összekeverhetők legyenek.

**Sejtés/probléma.** Ha $\mathrm{VCdim}(\mathcal C)=d$, akkor létezik-e no-clash teaching map mérete $O(d)$, esetleg pontosan $d$?

**Miért jó kezdő témának?**

Ez véges objektumokon is értelmezhető:

$$
\mathcal C\subseteq \{0,1\}^n.
$$

Lehet vele kísérletezni:

- kézzel kis példákon,
- Python/Sage/Mathematica segítségével,
- SAT-solverrel,
- gráfelméleti fordításokkal.

Ez az egyik leginkább „kézzelfogható” belépési pont.

---

## 7. Maximum és ample/lopsided osztályok kompressziója

A **maximum osztályok** azok, amelyek elérik a Sauer–Shelah-korlátot. Ha $\mathrm{VCdim}(\mathcal C)=d$, akkor minden véges $Y\subseteq X$-re

$$
|\mathcal C|_Y|=\sum_{i=0}^d \binom{|Y|}{i}
$$

a lehető legnagyobb érték.

Ezek a VC-elmélet extremális objektumai.

**Problémák.**

- Milyen maximum osztályokra létezik kanonikus $d$-méretű kompresszió?
- Milyen maximum vagy ample/lopsided osztályokra létezik unlabeled kompresszió?
- Hogyan lehet ilyen osztályokból explicit kompressziós algoritmust konstruálni?
- Mely osztályok bonthatók le „corner peeling” módszerrel?

**Kezdőbarát irány.**

A maximum osztályok gyakran megfeleltethetők geometriai vagy gráfelméleti objektumoknak. Jó feladat lehet kis dimenzióban:

- maximum $VC-2$ osztályok osztályozása,
- maximum osztályok one-inclusion gráfjának vizsgálata,
- corner peeling algoritmus implementálása.

Kulcsszavak:

- maximum VC classes,
- ample classes,
- lopsided classes,
- corner peeling,
- one-inclusion graph.

---

## 8. Embedding és sandwich problémák

Egy természetes stratégia a sample compression conjecture bizonyítására az lenne, hogy tetszőleges $VC-d$ osztályt beágyazunk egy jól viselkedő, például maximum osztályba.

**Naiv remény.** Minden $VC-d$ osztály beágyazható egy maximum $VC-d$ osztályba.

Ez teljes általánosságban túl optimista; bizonyos formákban ellenpéldák ismertek.

**Aktívabb, óvatosabb kérdések.**

- Beágyazható-e minden $VC-d$ osztály egy maximum vagy ample osztályba VC-dimenzió $O(d)$-vel?
- Lehet-e „közrefogni” egy osztályt két jól viselkedő osztállyal?
- Speciális osztályokra igaz-e az azonos dimenziós beágyazás?

**Kezdőbarát irány.**

Itt sok véges kombinatorika adódik:

- adott $\mathcal C\subseteq 2^X$ bővíthető-e maximummá?
- minimális bővítés mérete?
- mekkora VC-dimenzió-növekedés kell?
- ellenpéldák keresése kis alaphalmazokon.

---

## 9. Recursive teaching dimension lineáris sejtése

A **recursive teaching dimension**, röviden RTD, a teaching dimension egy rekurzív változata. Szorosan kapcsolódik sample compressionhöz.

**Sejtés.**

$$
\mathrm{RTD}(\mathcal C)=O(\mathrm{VCdim}(\mathcal C)).
$$

Vagyis az RTD legyen legfeljebb lineáris a VC-dimenzióban.

**Mi ismert?**

Általánosan kvadratikus típusú felső korlátok ismertek, például

$$
\mathrm{RTD}(\mathcal C)=O(d^2).
$$

A lineáris korlát nyitott.

**Miért hozzáférhető?**

Ez is véges $0-1$ mátrixok problémája. Jó kezdő téma lehet:

- kis VC-dimenziójú osztályok RTD-jének kiszámítása,
- jobb korlátok speciális osztályokra,
- példák keresése, ahol RTD nagyobb, mint VCdim,
- extremális osztályok osztályozása.

Kulcsszavak:

- recursive teaching dimension,
- teaching sets,
- VC dimension,
- sample compression.

---

## 10. Stabil kompressziós sémák

Egy kompressziós séma **stabil**, ha a minta szűkítésekor a kompresszió viselkedése kompatibilis marad. Intuitívan: ha egy pont nem volt fontos az eredeti mintában, akkor annak elhagyása után sem borul fel a rekonstrukció.

**Probléma.** Milyen VC-dimenzió $d$-jű osztályokra létezik stabil $O(d)$-méretű kompresszió?

**Miért érdekes?**

A stabilitás erős szerkezeti tulajdonság, és gyakran összekapcsolódik:

- maximum osztályokkal,
- monotonitással,
- geometriai konvexitással,
- tanítási dimenzióval.

**Kezdőbarát irány.**

Speciális osztályokon lehet vizsgálni:

- intervallumok,
- fák részfái,
- konvex halmazok diszkrét változatai,
- posetek ideáljai/filterei,
- gráfokon definiált zárt halmazok.

---

## 11. Konkrét geometriai osztályok optimális kompressziója

A nagy általános sejtéseknél gyakran könnyebb konkrét osztályokon dolgozni.

Példák:

### Intervallumok és intervallumuniók

A valós egyenesen $k$ intervallum unióinak VC-dimenziója $2k$. Természetes kérdés:

$$
\text{optimális-e a } 2k\text{-méretű kompresszió?}
$$

### Tengelypárhuzamos téglatestek

$\mathbb R^d$-ben a tengelypárhuzamos dobozok VC-dimenziója $2d$. Itt explicit kompresszió adható szélső pontokkal. Variációk:

- nyílt/zárt dobozok,
- rácspontokon vett dobozok,
- dobozok uniói,
- ortogonális konvexitás.

### Félsíkok, félterek, lineáris szeparátorok

Félterekre a kompresszió összefügg Carathéodory-, Radon- és Helly-típusú tételekkel.

**Kezdőbarát irány.**

Válassz egy geometriai osztályt, számold ki:

1. a VC-dimenziót,
2. egy explicit kompressziós sémát,
3. alsó korlátot,
4. proper/unlabeled/stabil változatot.

Ez nagyon jó szakdolgozati vagy első kutatási téma lehet.

---

# Különösen ajánlott kezdőprojektek

Ha kevés előképzettséged van, szerintem ezek a legjobb induló témák:

1. **VC-dimenzió $2$ és $2$-kompresszió kis véges osztályokra.**  
   Számítógépes keresés + kombinatorika.

2. **No-clash teaching maps kis VC-dimenzióra.**  
   Jól formalizálható, véges, algoritmikusan tesztelhető.

3. **Recursive teaching dimension speciális osztályokra.**  
   Sok kis eredmény is publikálható lehet.

4. **Proper/unlabeled kompresszió konkrét geometriai osztályokra.**  
   Például intervallumuniók, dobozok, fák, posetek.

5. **Alsó korlátok keresése véges $0-1$ mátrixokon.**  
   Kombinatorika + brute force/SAT-solver.

---

# Hasznos kulcsszavak irodalomkereséshez

Angolul érdemes keresni:

- sample compression conjecture,
- Littlestone Warmuth compression,
- VC dimension sample compression,
- unlabeled compression schemes,
- proper sample compression,
- recursive teaching dimension,
- no-clash teaching maps,
- maximum VC classes,
- ample classes,
- lopsided set systems,
- one-inclusion graph,
- corner peeling,
- Sauer–Shelah lemma.

Röviden: ha kezdőként szeretnél belépni, ne a teljes sample compression conjecture-t próbáld rögtön megoldani. Válassz egy **kis dimenziós, véges vagy geometriailag természetes részproblémát**. Ezekben reális esély van új példákra, osztályozási eredményekre, algoritmusokra vagy éles alsó-felső korlátokra.

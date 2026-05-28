Az alábbiak mind **euklideszi Ramsey-elmélethez / euklideszi gráfszínezéshez** kapcsolódó nyitott problémák vagy „sejtéscsaládok”. Fontos: egyik sem „könnyű”, de többnél reális kezdőprojekt lehet **speciális esetek, számítógépes keresések, kis konfigurációk, új alsó/felső korlátok** vizsgálata.

Jelölés: egy véges ponthalmaz \(X\) **euklideszi Ramsey-tulajdonságú**, ha minden \(r\)-színezéshez létezik olyan dimenzió \(n\), hogy \(\mathbb R^n\) bármely \(r\)-színezésében van \(X\)-szel egybevágó egyszínű másolat.

---

## 1. Graham-féle gömbi halmaz sejtés

**Sejtés.** Minden véges ponthalmaz, amely egy euklideszi gömbön fekszik, euklideszi Ramsey-tulajdonságú.

Ez az egyik központi nyitott probléma. Ismert, hogy ha egy véges \(X\) halmaz Ramsey-tulajdonságú, akkor szükségképpen gömbön kell feküdnie. A nagy kérdés: elégséges-e ez a feltétel?

**Miért kapcsolódik szorosan az euklideszi Ramsey-elmélethez?**  
Lényegében ez a terület egyik alapklasszifikációs problémája: mely véges konfigurációk kényszeríthetők ki egyszínűen magas dimenzióban?

**Kezdőbarát belépési pontok.**

- Speciális gömbi konfigurációk vizsgálata.
- Négy- vagy ötpontos példák.
- Körön fekvő ponthalmazok.
- Racionális koordinátájú / szimmetrikus esetek.
- Annak vizsgálata, hogy egy adott konfiguráció beágyazható-e ismert Ramsey-konfigurációkba.

---

## 2. Körön fekvő négypontos halmazok sejtése

**Természetes speciális eset.** Minden körön fekvő négypontos halmaz euklideszi Ramsey-tulajdonságú.

Másként: minden ciklikus négyszög, mint véges ponthalmaz, Ramsey-tulajdonságú.

Ez a Graham-sejtés egyik nagyon konkrét, alacsony dimenziós részesete.

**Mi ismert?**

- A téglalapok és általánosabban bizonyos „dobozszerű” konfigurációk jól kezelhetők.
- A tetszőleges ciklikus négyszög viszont sokkal kevésbé triviális.

**Miért lehet jó kezdőtéma?**

Egy kezdő kutató megpróbálhat például ilyen részeseteket:

- húrtrapézok,
- egyenlő szárú trapézok,
- racionális szögekkel rendelkező ciklikus négyszögek,
- két adott távolság által meghatározott négypontos körkonfigurációk,
- kis színezésszámokra vonatkozó állítások.

---

## 3. Gömbön fekvő kis ponthalmazok Ramsey-tulajdonsága

**Általánosabb sejtéscsalád.** Legyen \(X\) egy gömbön fekvő kis elemszámú ponthalmaz, például \(|X|=4,5,6\). Igaz-e, hogy \(X\) Ramsey-tulajdonságú?

Három pont esetén a helyzet sokkal kezelhetőbb, mert a háromszögek szimplexek. Négy ponttól kezdve már affinnal függő konfigurációk is megjelennek, például síkbeli körnégyszögek vagy térbeli gömbi négypontos alakzatok.

**Kutatási lehetőségek.**

- Osztályozni a négypontos gömbi konfigurációkat.
- Megnézni, melyek vezethetők vissza ismert Ramsey-tételekre.
- Külön vizsgálni a síkbeli és térbeli eseteket.
- Megpróbálni bizonyítani: bizonyos távolságmátrixú konfigurációk Ramsey-tulajdonságúak.

Ez jó terep, mert sokszor elég elemi kombinatorika, lineáris algebra és euklideszi geometria.

---

## 4. „Minden gömbi ponthalmaz beágyazható ismert Ramsey-struktúrába?” típusú kérdések

Egy erős stratégia a Graham-sejtéshez: megmutatni, hogy egy adott gömbi konfiguráció része valamilyen nagyobb, erősen szimmetrikus véges konfigurációnak, amelyről már tudjuk, hogy Ramsey-tulajdonságú.

**Sejtésszerű kérdés.** Mely gömbi ponthalmazok ágyazhatók be véges tranzitív ponthalmazokba?

Itt egy véges ponthalmaz tranzitív, ha az izometriacsoportja tranzitívan hat a pontjaira, vagyis bármely pont bármely másikba vihető a konfiguráció szimmetriájával.

**Miért fontos?**  
Sok erősen szimmetrikus konfiguráció Ramsey-tulajdonsága ismert vagy könnyebben bizonyítható. Ha egy kis \(X\) ilyenbe beágyazható, akkor \(X\) is Ramsey-tulajdonságú.

**Kezdőbarát projektötlet.**

- Adott 4–6 pontos gömbi halmazról eldönteni, beágyazható-e véges szabályos politóp, rácskonfiguráció vagy tranzitív konfiguráció pontjai közé.
- Konkrét családokra algoritmust írni.
- Körön fekvő ponthalmazoknál vizsgálni, mikor lehet őket szabályos sokszög részhalmazaként vagy más szimmetrikus konfiguráció részeként megkapni.

---

## 5. Euklideszi Ramsey-dimenziók meghatározása

Ha \(X\) Ramsey-tulajdonságú, definiálható az a legkisebb dimenzió

\[
N(X,r),
\]

amelyre igaz, hogy \(\mathbb R^{N(X,r)}\) minden \(r\)-színezésében van egyszínű, \(X\)-szel egybevágó másolat.

**Probléma.** Határozzuk meg vagy becsüljük \(N(X,r)\)-t egyszerű konfigurációkra.

Példák:

- két pont adott távolságra,
- szabályos háromszög,
- négyzet,
- téglalap,
- szabályos szimplex,
- kis „dobozok”.

**Miért kezdőbarát?**

Itt nem feltétlenül kell a teljes Graham-sejtést megoldani. Már az is eredmény lehet, ha valaki:

- javít egy ismert felső korlátot,
- konstruál jobb alsó korlátot,
- pontos értéket talál kis esetekben,
- számítógépes kereséssel új példákat talál.

---

## 6. Hadwiger–Nelson-probléma

**Probléma.** Mennyi a sík kromatikus száma, ha az egységtávolságra lévő pontoknak különböző színt kell kapniuk?

Jelölés:

\[
\chi(\mathbb R^2).
\]

Jelenleg ismert:

\[
5 \leq \chi(\mathbb R^2) \leq 7.
\]

Tehát az érték 5, 6 vagy 7.

**Kapcsolat az euklideszi Ramsey-elmélettel.**  
Ha a sík kevés színnel színezhető úgy, hogy nincs egyszínű egységszakasz, akkor bizonyos euklideszi Ramsey-jelenségek nem fordulnak elő adott dimenzióban. Ez a probléma a „monokromatikus egységtávolság” tiltásának klasszikus formája.

**Miért aktív és kezdőknek is nyitott?**

A 2018-as de Grey-féle áttörés után rengeteg számítógépes és gráfelméleti kutatás indult. Kezdőként is lehet dolgozni:

- kis egységtávolság-gráfok keresésén,
- 5-kromatikus egységtávolság-gráfok egyszerűsítésén,
- SAT/ILP-alapú színezhetőségi vizsgálatokon,
- új alsó korlátot adó véges gráfok keresésén.

---

## 7. Létezik-e 6-kromatikus egységtávolság-gráf?

A Hadwiger–Nelson-probléma egyik konkrét útja:

**Nyitott kérdés.** Létezik-e véges síkbeli egységtávolság-gráf, amelynek kromatikus száma legalább 6?

Ha igen, akkor következne:

\[
\chi(\mathbb R^2) \geq 6.
\]

Ez hatalmas előrelépés lenne.

**Miért jó kezdőprojekt?**

Ez kifejezetten alkalmas számítógépes kombinatorikai kutatásra. Egy kezdő matematikus vagy programozni tudó hallgató próbálkozhat:

- ismert 5-kromatikus gráfok bővítésével,
- gráfoperációkkal,
- szimmetrikus kereséssel,
- SAT-solverekkel,
- genetikus vagy backtracking algoritmusokkal.

Még ha 6-kromatikus gráfot nem is talál valaki, kisebb 5-kromatikus példák, új konstrukciók vagy bizonyos gráfcsaládok kizárása is publikálható irány lehet.

---

## 8. A mérhető Hadwiger–Nelson-probléma

**Probléma.** Mennyi a sík mérhető kromatikus száma?

Itt csak olyan színezéseket engedünk meg, amelyekben a színosztályok Lebesgue-mérhetőek.

Jelölés:

\[
\chi_m(\mathbb R^2).
\]

Ismert:

\[
5 \leq \chi_m(\mathbb R^2) \leq 7.
\]

**Miért kapcsolódik?**

A mérhető színezések természetesebbek analízisből és ergodelméletből nézve. Sok euklideszi Ramsey-kérdésnél más a válasz, ha tetszőleges színezések helyett mérhető színezéseket vizsgálunk.

**Lehetséges kezdőirányok.**

- Egyszerűbb mérhető alsó korlátok megértése és variálása.
- Speciális távolsággráfokra vonatkozó mérhető korlátok.
- Periodikus mérhető színezések vizsgálata.
- Numerikus optimalizációs módszerek alkalmazása.

---

## 9. Több tiltott távolság kromatikus száma

Legyen \(D\subset \mathbb R_{>0}\) véges távolsághalmaz. Tekintsük azt a gráfot, amelynek csúcsai a sík pontjai, és két pont akkor szomszédos, ha a távolságuk \(D\)-beli.

**Probléma.** Határozzuk meg

\[
\chi(\mathbb R^2,D)
\]

értékét különböző kis \(D\) halmazokra, például

\[
D=\{1,\sqrt 2\}, \quad D=\{1,\sqrt 3\}, \quad D=\{1,2\}.
\]

**Kapcsolat az euklideszi Ramsey-elmélettel.**  
Ez azt vizsgálja, milyen színezésekkel lehet elkerülni bizonyos egyszínű távolságokat. Több tiltott távolság esetén erősebb Ramsey-jellegű kényszerek jelennek meg.

**Kezdőbarát részek.**

- Rácsokra korlátozott változatok.
- Periodikus színezések.
- Kis távolságkészletek.
- Számítógépes alsó/felső korlátok.
- Konstrukciók keresése adott számú színnel.

---

## 10. Egyszínű szabályos sokszögek színezett síkban

**Kérdéscsalád.** Adott \(r\)-színezésben, adott dimenzióban, milyen feltételek mellett kényszeríthető ki egyszínű szabályos háromszög, négyzet, ötszög stb.?

A teljes euklideszi Ramsey-definíció gyakran megengedi, hogy a dimenzió nőjön. De érdekesek a fix dimenziós változatok is, például a sík kétszínezései.

**Konkrét típusú kérdések.**

- Minden 2-színezésben van-e egyszínű szabályos háromszög adott oldallal?
- Milyen méretű egyszínű négyzetek kényszeríthetők?
- Mi történik, ha csak mérhető színezéseket engedünk meg?
- Mi történik periodikus színezéseknél?

**Miért lehet elérhető?**

Sok ilyen kérdés redukálható:

- elemi geometriára,
- véges gráfok színezésére,
- Fourier-analitikus vagy sűrűségi becslésekre,
- számítógépes esetszétválasztásra.

---

## 11. Euklideszi Ramsey-tulajdonság termékekre és „dobozokra”

Ismert, hogy sok téglatest- vagy dobozszerű konfiguráció Ramsey-tulajdonságú. De számos finomított kérdés nyitott.

**Kérdés.** Milyen műveletek őrzik meg a Ramsey-tulajdonságot?

Például ha \(X\) és \(Y\) Ramsey-tulajdonságú, akkor milyen feltételek mellett lesz \(X\times Y\) is az?

**Kutatási lehetőségek.**

- Konkrét termékkonfigurációk vizsgálata.
- Explicit dimenziókorlátok keresése.
- Jobb felső korlátok bizonyítása.
- Kis dobozok pontos Ramsey-dimenzióinak meghatározása.

Ez viszonylag technikai, de sok része véges kombinatorikára és indukciókra épül.

---

## 12. Algoritmikus kérdés: eldönthető-e egy kis konfigurációról, hogy ismert módszerekkel Ramsey?

**Probléma.** Adott egy véges ponthalmaz koordinátákkal. Tudunk-e algoritmust adni arra, hogy eldöntsük, beletartozik-e valamely ismert Ramsey-családba?

Például:

- szimplex,
- doboz,
- tranzitív halmaz részhalmaza,
- ismert gömbi konstrukció,
- termékkonfiguráció.

Ez nem feltétlenül a teljes Ramsey-tulajdonság eldöntése, hanem inkább „automatikus bizonyításkeresés” ismert tételek alapján.

**Miért jó kezdőknek?**

- Jól körülhatárolható.
- Kombinálja a geometriát, lineáris algebrát és programozást.
- Kis példákon is lehet eredményt elérni.
- Hasznos segédeszköz lehet a terület kutatóinak.

---

# Különösen ajánlott kezdőbarát témák

Ha kezdő matematikusnak kellene témát választani, én ezeket javasolnám sorrendben:

1. **Hadwiger–Nelson-probléma véges egységtávolság-gráfokon**  
   Sok számítógépes lehetőség, jól dokumentált irodalom.

2. **Körön fekvő négypontos konfigurációk Ramsey-tulajdonsága**  
   Konkrét, geometrikus, a Graham-sejtés természetes részesete.

3. **Euklideszi Ramsey-dimenziók kis konfigurációkra**  
   Jó keveréke a kombinatorikának és geometriának.

4. **Több tiltott távolságú síkbeli kromatikus számok**  
   Könnyen megfogalmazható, sok speciális eset vizsgálható.

5. **Algoritmikus beágyazási problémák tranzitív vagy dobozszerű konfigurációkba**  
   Jó programozós–geometriai projekt.

Röviden: ha inkább **számítógépes/kombinatorikus** irány érdekel, akkor Hadwiger–Nelson és egységtávolság-gráfok; ha inkább **tiszta geometriai Ramsey-elmélet**, akkor a Graham-sejtés kis gömbi részesetei, különösen a körön fekvő négypontos halmazok.
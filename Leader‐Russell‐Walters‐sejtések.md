Az **euklideszi Ramsey-elmélet** azt kérdezi, hogy egy véges pontkonfigurációt ki lehet-e kényszeríteni egyszínűen, ha elég nagy dimenziós euklideszi teret véges sok színnel színezünk.

Jelölésben: ha $X\subset \mathbb R^d$ véges, akkor

$$
\mathbb R^n \to (X)_r
$$

azt jelenti, hogy $\mathbb R^n$ bármely $r$-színezése tartalmaz egy $X$-szel egybevágó egyszínű másolatot. Azt mondjuk, hogy $X$ **euklideszi Ramsey-halmaz**, ha minden $r$-re van olyan $n$, hogy $\mathbb R^n \to (X)_r$.

A Leader–Russell–Walters-féle sejtések ebben a környezetben a **szimmetrikus**, úgynevezett **tranzitív** konfigurációkra vonatkoznak.

---

## 1. Tranzitív halmazok

Egy véges $T\subset \mathbb R^d$ halmazt **tranzitívnak** nevezünk, ha a szimmetriacsoportja tranzitívan hat a pontjaira: bármely két pont $x,y\in T$ esetén van olyan euklideszi izometria, amely $T$-t önmagába viszi, és $x$-et $y$-ba küldi.

Ekvivalensen: $T$ egy pont orbitja egy véges izometriacsoport hatása alatt.

Példák:

- szabályos szimplexek,
- szabályos sokszögek,
- kockák és általánosabb dobozok csúcsai,
- szabályos politópok csúcshalmazai,
- sok csoportorbitból származó konfiguráció.

Minden tranzitív halmaz gömbi: a pontjai egy közös gömbön fekszenek, mert a szimmetriacsoport egy középpont körül mozgatja őket.

---

## 2. A fő Leader–Russell–Walters-sejtés

A legismertebb sejtésük nagyjából így szól:

> **Leader–Russell–Walters tranzitívhalmaz-sejtés.**  
> Minden véges tranzitív euklideszi halmaz Ramsey-halmaz.

Vagyis ha $T$ véges tranzitív konfiguráció, akkor minden véges $r$-re létezik olyan dimenzió $n$, hogy $\mathbb R^n$ bármely $r$-színezése tartalmaz egyszínű, $T$-vel egybevágó példányt.

Ez nagyon természetes sejtés, mert a korábban ismert Ramsey-példák közül sok erősen szimmetrikus volt: szimplexek, kockák, ortogonális rácsszerű konfigurációk, derékszögű dobozok stb.

---

## 3. Kapcsolat a gömbi sejtéssel

Az euklideszi Ramsey-elmélet egyik alapvető szükséges feltétele:

> Ha egy véges $X$ halmaz Ramsey, akkor $X$ gömbi, azaz pontjai egy közös gömbön fekszenek.

Ez klasszikus eredmény Erdős, Graham, Montgomery, Rothschild, Spencer és Straus munkái nyomán.

A nagy általános álom tehát:

> **Gömbi Ramsey-sejtés.**  
> Minden véges gömbi euklideszi konfiguráció Ramsey.

A Leader–Russell–Walters-program ezt a problémát a tranzitív halmazok felől próbálja megközelíteni. Ha egy $X$ konfiguráció beágyazható egy véges tranzitív halmazba, akkor $X$-et **szubtranzitívnak** szokás nevezni. Ha a tranzitív halmazok Ramsey-k, akkor minden szubtranzitív halmaz is Ramsey, hiszen egy egyszínű $T$-másolat tartalmaz egyszínű $X$-másolatot.

Tehát a gondolatmenet:

$$
\text{tranzitív} \implies \text{Ramsey}
$$

esetén

$$
\text{szubtranzitív} \implies \text{Ramsey}.
$$

Ezért a tranzitív halmazokra vonatkozó sejtés a gömbi Ramsey-sejtés egyik fontos, szimmetrián alapuló változata.

---

## 4. Miért nem triviális?

A síkban például egy szabályos ötszög nagyon szimmetrikus, tehát tranzitív. A sejtés szerint minden véges színezésszámra elég nagy dimenzióban szükségképpen megjelenik egyszínű szabályos ötszög.

Ez nem következik egyszerűen abból, hogy háromszögek vagy szimplexek Ramsey-k. A magasabb dimenzió ugyan sok szabadságot ad, de egy adott távolságmintázat egyszínű kikényszerítése rendkívül érzékeny probléma.

A klasszikus eredmények például lefedik:

- szimplexeket,
- derékszögű dobozokat,
- bizonyos Cartesius-szorzatokat,
- szimplexek szorzatait,

de nem adnak automatikusan minden tranzitív konfigurációra választ.

---

## 5. Ismert részeredmények

A teljes sejtés általános formában továbbra is nagyon nehéz. Ismert, hogy Ramsey-k például:

- minden véges szimplex;
- többféle derékszögű doboz és hiperkockaszerű konfiguráció;
- bizonyos szimplexszorzatok;
- sok erős algebrai vagy kombinatorikus szerkezettel rendelkező konfiguráció.

A módszerek gyakran a Hales–Jewett-tétel, a Graham–Rothschild-paraméterhalmaz-tétel, illetve Frankl–Wilson- és Kříž-típusú euklideszi Ramsey-eredmények köré épülnek.

---

## 6. Mi a sejtések jelentősége?

A Leader–Russell–Walters-sejtések azért fontosak, mert hidat képeznek három világ között:

1. **Geometria:** milyen alakzatok fekszenek gömbön, milyen szimmetriáik vannak?
2. **Csoportelmélet:** tranzitív halmazok csoportorbitokként jelennek meg.
3. **Ramsey-elmélet:** véges színezésekben milyen struktúrák kényszerülnek ki?

A sejtés filozófiája az, hogy a nagy dimenzió és a nagy szimmetria együtt elég erős ahhoz, hogy bármely véges színezésben egyszínű példányt garantáljon.

Röviden:

> A Leader–Russell–Walters-sejtés szerint a véges, teljesen szimmetrikus euklideszi konfigurációk mind Ramsey-k.  
> Ha ez igaz lenne, az az euklideszi Ramsey-elmélet egyik központi problémáját vinné jelentősen előre, különösen a gömbi konfigurációk megértése felé.
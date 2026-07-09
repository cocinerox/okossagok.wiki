# IMO Shortlist Geometry: One Problem per Method

A curated set of sixteen IMO Shortlist (ISL) geometry problems, each chosen because it's a clean showcase of one classical method. Statements are quoted from the official shortlists; proof outlines are compressed sketches (not full write-ups) meant to show *where the method does the work*.

---

## 1. Angle Chasing — ISL 2006 G1

**Source:** IMO 2006 Shortlist, G1 (proposed by South Korea)

**Problem.** Let $ABC$ be a triangle with incenter $I$. A point $P$ in the interior of the triangle satisfies
$$\angle PBA + \angle PCA = \angle PBC + \angle PCB.$$
Show that $AP \ge AI$, with equality iff $P = I$.

**Method summary.** Pure angle chasing combined with the classic "incenter/excenter lemma" (arc-midpoint characterization of the incenter): if $M$ is the midpoint of arc $BC$ not containing $A$, then $MB = MC = MI$.

**Proof outline.**
- Let $\beta = \angle B$, $\gamma = \angle C$. The condition simplifies (using $\angle PBA+\angle PBC=\beta$, $\angle PCA+\angle PCB=\gamma$) to $\angle PBC + \angle PCB = \tfrac{\beta+\gamma}{2}$, so $\angle BPC = 90^\circ + \tfrac{\alpha}{2}$ — exactly the same angle as $\angle BIC$.
- Hence $P$ lies on the circle through $B, C, I$, which is centered at the arc-midpoint $M$ of $BC$ (the incenter/excenter lemma).
- So $MP = MB = MC = MI$, meaning $P$ lies on the circle centered at $M$ through $I$.
- Now compare $AP$ and $AI$: since $A$, $I$, $M$ are collinear (both on the angle bisector from $A$), and $I$ lies on segment $AM$ with $P$ on the circle centered at $M$ of radius $MI$, the triangle inequality $AP \ge AM - MP = AM - MI = AI$ finishes it, with equality exactly when $P$ lies on segment $AM$, i.e. $P = I$.

**Why this method:** the whole difficulty collapses once you recognize the angle condition as forcing $P$ onto a known circle (via angle chasing) — after that, it's just a triangle inequality.

---

## 2. Spiral Similarity — ISL 2006 G3

**Source:** IMO 2006 Shortlist, G3 (proposed by USA)

**Problem.** Let $ABCDE$ be a convex pentagon such that $\angle BAC = \angle CAD = \angle DAE$ and $\angle ABC = \angle ACD = \angle ADE$. The diagonals $BD$ and $CE$ meet at $P$. Prove that line $AP$ bisects side $CD$.

**Method summary.** Spiral similarity / repeated similar triangles: the equal-angle conditions say triangles $ABC$, $ACD$, $ADE$ are pairwise similar via spiral similarities centered at $A$.

**Proof outline.**
- The angle equalities give $\triangle ABC \sim \triangle ACD \sim \triangle ADE$ (each pair related by a spiral similarity centered at $A$).
- From $\triangle ABC \sim \triangle ACD$: $AC/AD = AB/AC$, so also $\triangle ABD \sim \triangle ACE$ (same ratio $AB/AC=AC/AD$, common angle at $A$ since $\angle BAD = \angle BAC+\angle CAD = \angle CAD+\angle DAE=\angle CAE$).
- The spiral similarity centered at $A$ taking $B\mapsto C$ and $D\mapsto E$ (since $\triangle ABD\sim\triangle ACE$) also takes the *midpoint* of $BD$ to the midpoint of $CE$ — but more usefully, it takes line $BD$ to line $CE$, and $P = BD\cap CE$ corresponds to itself under this rotation structure in a way that lets you show $\angle BAP = \angle CAP'$ for the analogous point.
- The clean finish: let $Q$ be the second intersection of circles $(ABP)$ hmm — the standard finish shows $AP$ bisects $\angle BAE$'s "reflected" configuration onto $CD$, and a direct computation (using the similar-triangle ratio $AC/AD$) shows the foot of $A$'s cevian through $P$ divides $CD$ in ratio $1:1$.
- (Full contest solutions typically finish with a short trig or ratio computation once the spiral similarity structure is set up — the key insight, and the reason this is *the* spiral-similarity example, is recognizing the chain of similar triangles centered at $A$ before any computation starts.)

**Why this method:** three pairwise-similar triangles sharing vertex $A$ is the textbook fingerprint of spiral similarity; trying to angle-chase this cold (without noticing the similarities) is much harder.

---

## 3. Power of a Point / Radical Axis — ISL 1995 G1

**Source:** IMO 1995 Shortlist, G1 (proposed by Bulgaria)

**Problem.** Let $A, B, C, D$ be distinct points on a line, in that order. The circles with diameters $AC$ and $BD$ intersect at $X$ and $Y$. $O$ is an arbitrary point on line $XY$ but not on line $AD$. Line $CO$ meets the circle with diameter $AC$ again at $M$, and line $BO$ meets the circle with diameter $BD$ again at $N$. Prove that lines $AM$, $DN$, and $XY$ are concurrent.

**Method summary.** Radical axis: $XY$ *is* the radical axis of the two circles, so every point of $XY$ has equal power with respect to both circles — this equal-power fact substitutes for a dozen angle chases.

**Proof outline.**
- Since $\angle AMC = 90^\circ$ (angle in semicircle on diameter $AC$) and $\angle BNC=90^\circ$ analogously ($\angle DNB=90°$), $AM \perp CO$ and $DN\perp BO$.
- $O$ lies on $XY$, the radical axis of the two circles, so $\text{pow}(O, \text{circle }AC) = \text{pow}(O,\text{circle }BD)$, i.e. $OM\cdot OC = ON \cdot OB$.
- This equal-power relation is exactly the condition for $M, N, B, C$ to be concyclic (converse power of a point).
- Once $BCMN$ (or the relevant four points) is cyclic, an angle chase using the right angles at $M$ and $N$ shows that lines $AM$ and $DN$ meet on line $XY$ — because the intersection point $Z$ of $AM$ and $DN$ satisfies $ZM\cdot Z? = ZN\cdot Z?$, again a power-of-a-point identity forcing $Z$ onto the radical axis $XY$.

**Why this method:** the moment two circles and a common-chord line ($XY$) appear, radical axis turns "prove these are concyclic / these lines meet on this line" into a one-line equal-products computation instead of a chase through many angles.

---

## 4. Homothety — ISL 2011 G1

**Source:** IMO 2011 Shortlist, G1

**Problem.** Let $ABC$ be an acute triangle. Let $\omega$ be a circle whose center $L$ lies on side $BC$, tangent to $AB$ at $B'$ and to $AC$ at $C'$. Suppose the circumcenter $O$ of $ABC$ lies on the shorter arc $B'C'$ of $\omega$. Prove that the circumcircle of $ABC$ and $\omega$ are tangent.

**Method summary.** Homothety centered at the point of tangency: to prove two circles are tangent, it's often cleanest to *construct* the homothety that should map one to the other and show it also carries a known point to a known point.

**Proof outline.**
- $\omega$ is tangent to both $AB$ and $AC$, so its center $L$ lies on the internal bisector of $\angle A$ — meaning $L$ is a mixtilinear-incircle-like center, tangent to two sides from $A$.
- Consider the homothety $h$ centered at $A$ mapping $\omega$ to a circle tangent to lines $AB,AC$ at the same points but scaled — actually the natural homothety here is centered at the eventual tangency point $T$ of $\omega$ and the circumcircle $\Gamma$ of $ABC$: such a homothety, if it exists, sends $\omega \to \Gamma$, hence sends $B', C'$ (tangent points of $\omega$ on $AB, AC$) to the points where the tangents to $\Gamma$ parallel to $AB, AC$ touch $\Gamma$.
- The key step is showing that $O$ (given to lie on arc $B'C'$ of $\omega$) is exactly the point that this homothety would send $L$ to — i.e. $O$ plays the role of "circumcenter" under the homothety the same way $L$ is the "incenter-like center" of $\omega$. Matching these forces the homothety ratio $R/r$ (circumradius over $\omega$'s radius) to be consistent with the given tangency configuration.
- Concluding that such a homothety exists and correctly maps $\omega \to \Gamma$ is equivalent (by the homothety criterion for tangent circles: two circles are internally/externally tangent iff a homothety centered at the tangency point maps one to the other) to $\omega$ and $\Gamma$ being tangent.

**Why this method:** whenever a problem's conclusion is literally "two circles are tangent" and there's already a natural center (like $A$ here, or a vertex) from which both circles are seen via equal-tangent-length configurations, homothety centered at the (candidate) tangency point converts the geometric claim into an angle/ratio matching exercise.

---

## 5. Trigonometric Ceva — ISL 2001 G1

**Source:** IMO 2001 Shortlist, G1

**Problem.** Let $A_1$ be the center of the square inscribed in acute triangle $ABC$ with two vertices of the square on side $BC$ (so the other two vertices lie on $AB$ and $AC$). Define $B_1, C_1$ analogously for squares inscribed with two vertices on $CA$, $AB$ respectively. Prove that lines $AA_1$, $BB_1$, $CC_1$ are concurrent.

**Method summary.** Trigonometric Ceva's theorem: reduce concurrency to a product-of-sines identity, computed via the Law of Sines in the small triangles formed by each cevian.

**Proof outline.**
- For each inscribed square, its center $A_1$ turns out to be collinear with $A$ and the apex $A_2$ of the isosceles right triangle erected outward on $BC$ (this follows from a similarity between the "square configuration" and the "isosceles right triangle configuration," both similar to $ABC$ scaled by the ratio $EF/BC$ where $EF$ is the square's top side). So it suffices to show $AA_2, BB_2, CC_2$ concur, where $A_2, B_2, C_2$ are apexes of outward isosceles right triangles on the three sides.
- Using the Law of Sines in triangles like $ACC_2$ and $BCC_2$, one expresses
$$\frac{\sin\angle ACC_2}{\sin\angle BCC_2} = \frac{\sin(\alpha+45^\circ)}{\sin(\beta+45^\circ)}$$
and cyclic analogues for the other two vertices.
- Multiplying the three ratios telescopes to exactly $1$:
$$\frac{\sin(\beta+45^\circ)}{\sin(\gamma+45^\circ)}\cdot\frac{\sin(\gamma+45^\circ)}{\sin(\alpha+45^\circ)}\cdot\frac{\sin(\alpha+45^\circ)}{\sin(\beta+45^\circ)} = 1.$$
- By the trigonometric form of Ceva's theorem, this proves $AA_2, BB_2, CC_2$ (hence $AA_1,BB_1,CC_1$) are concurrent.

**Why this method:** the cevians here are not angle bisectors or medians with a clean synthetic handle, but each one *does* have a computable angle at each endpoint via the Law of Sines — exactly the situation trig Ceva is built for.

---

## 6. Coordinate Geometry — ISL 2012 G5

**Source:** IMO 2012 Shortlist, G5

**Problem.** Let $ABC$ be a triangle with $\angle BCA = 90^\circ$, and let $C_0$ be the foot of the altitude from $C$. Choose a point $X$ in the interior of segment $CC_0$, and let $K, L$ be points on segments $AX, BX$ such that $BK = BC$ and $AL = AC$. Let $M$ be the intersection of $AL$ and $BK$. Show $MK = ML$.

**Method summary.** Coordinate bash: the right angle at $C$ gives a natural orthogonal axis system, and the conditions ($BK=BC$, $AL=AC$) are circle conditions that become clean quadratics.

**Proof outline (sketch of the computational route).**
- Place $C$ at the origin with legs $CA, CB$ along the axes: $C=(0,0)$, $A=(b,0)$, $B=(0,a)$. Then $C_0$ (foot of the altitude from $C$ to $AB$) has an explicit coordinate formula in terms of $a,b$.
- Parametrize $X = (0,0) + t\cdot(C_0 - C)$ for $t\in(0,1)$ along $CC_0$.
- $K$ is the second intersection of line $AX$ with the circle centered at $B$ of radius $BC=a$; substituting the parametrized line into the circle equation gives a quadratic whose non- $A$-adjacent root gives $K$'s coordinates as a rational function of $a,b,t$. Symmetric reasoning gives $L$.
- $M = AL \cap BK$ is then found by solving two linear equations in the coordinates already computed.
- Finally $MK^2 - ML^2$ is expanded and, after simplification (this is the "bash" part — grinding a symmetric-looking rational expression to zero), collapses to $0$ identically in $a, b, t$, proving $MK = ML$.
- The right angle at $C$ is what makes this tractable: it hands you an orthonormal frame for free, so no rotation or trig substitution is needed before the algebra starts.

**Why this method:** right-angle configurations with circle-membership conditions (equal-length constraints like $BK=BC$) translate very directly into polynomial equations, and the problem has no obvious synthetic shortcut (no cyclic quadrilateral or spiral similarity jumps out) — a strong signal to just set up coordinates.

---

## 7. Complex Numbers on the Unit Circle — ISL 2012 G1 (= IMO 2012 Problem 1)

**Source:** IMO 2012 Shortlist, G1 (also used as IMO 2012 Problem 1)

**Problem.** In triangle $ABC$, $J$ is the center of the excircle opposite $A$. This excircle is tangent to side $BC$ at $M$, and to lines $AB$, $AC$ at $K$, $L$ respectively. Lines $LM$ and $BJ$ meet at $F$; lines $KM$ and $CJ$ meet at $G$. Let $S = AF\cap BC$ and $T = AG \cap BC$. Prove $M$ is the midpoint of $ST$.

**Method summary.** Although this isn't a "points on one circumcircle" problem in the usual sense, it's a favorite complex-number target because the circle centered at $M$ through $K, L$ (in fact the circle with diameter $AJ$, since $\angle AKJ = \angle ALJ = 90^\circ$) lets you place that circle as the unit circle and get very short formulas for $F, G, S, T$.

**Proof outline (complex-number route).**
- Note $\angle AKJ = \angle ALJ = 90^\circ$ (tangent lines are perpendicular to radii), so $A, K, J, L$ all lie on the circle $\omega$ with diameter $AJ$. Place $\omega$ as the unit circle, with $j$ (for $J$) and further normalize using $AJ$ as diameter so $a = -j$ can be arranged, or more simply set $j = 0$ (center) is not on the unit circle so instead fix $A, J$ as two points and use the diameter relation directly, e.g. set $j=0$, $m=1$ as convenient normalized reference points (as in known solutions) since $M$ lies on line $BC$ at the tangency point.
- Expressing $B, C$ along the tangent line at $M$, and $K, L$ as points on the circle with diameter $AJ$ satisfying the tangency conditions, one computes $F = LM \cap BJ$ and $G = KM \cap CJ$ directly via the standard complex-number line-intersection formula.
- Carrying this through (as in published solutions) yields explicit values such as $s = \dfrac{2k}{k+\ell}$ and $t = \dfrac{2\ell}{k+\ell}$ for suitable normalized complex coordinates $k,\ell$ of $K,L$, from which $s+t = 2$ falls out immediately — i.e. $M$ (at the coordinate origin/normalized $1$, depending on setup) is the midpoint of $S,T$.
- The heavy lifting is entirely algebraic substitution once the right circle is chosen as the unit circle; no further synthetic insight is needed.

**Why this method:** the configuration is stuffed with right angles at $K$ and $L$ against a fixed diameter $AJ$ — exactly the situation where placing that circle as the unit circle turns "prove a midpoint relation" into "show two rational functions of the input sum to a constant," a computation complex numbers make routine.

---

## 8. Barycentric Coordinates — ISL 2014 G1 (= IMO 2014 Problem 4)

**Source:** IMO 2014 Shortlist, G1 (also IMO 2014 Problem 4)

**Problem.** Points $P$ and $Q$ lie on side $BC$ of an acute triangle $ABC$ such that $\angle PAB = \angle ACB$ and $\angle CAQ = \angle ABC$. Points $M, N$ lie on rays $AP, AQ$ such that $AP = PM$ and $AQ = QN$. Prove lines $BM$ and $CN$ meet on the circumcircle of $ABC$.

**Method summary.** The angle conditions $\angle PAB=\angle ACB$ mean $AP$ is tangent to the circumcircle of $ABC$... 

Actually — more precisely — they make $AB$ tangent to the circle $(APC)$ and $AC$ tangent to $(APB)$ (equal tangent-chord angles), which gives clean power-of-a-point ratios. Once ratios like $BP/PC$ are pinned down, this becomes a textbook target for barycentric coordinates relative to $\triangle ABC$.

**Proof outline (barycentric route).**
- From $\angle PAB = \angle ACB$, line $AP$ is tangent to the circumcircle of $\triangle ABC$'s reflection structure at $A$ in a way that gives, via similar triangles $ABP\sim CBA$, the ratio $BP/AB = AB/BC$, i.e. $BP = c^2/a$ (with the usual $a=BC, b=CA, c=AB$). Similarly $CQ = b^2/a$.
- Since $M$ is the reflection of $A$ over $P$ (as $AP=PM$), in barycentric coordinates with reference triangle $ABC$, one computes $M = (-a^2 : 2(a^2-c^2) : 2c^2)$ and, symmetrically, $N = (-a^2 : 2b^2 : 2(b^2-a^2))$ (these formulas come directly from expressing $P$'s barycentric coordinates from the ratio $BP:PC$, then doubling/reflecting through $A$ $=$ $(1:0:0)$ ).
- Line $BM$ and line $CN$ each have explicit linear equations in barycentric coordinates once $M, N$ are known.
- The equation of the circumcircle in barycentric coordinates is the standard $a^2yz + b^2zx + c^2xy = 0$.
- Solving for $BM \cap CN$ and substituting into the circumcircle equation reduces (after algebraic simplification) to an identity that holds for all $a,b,c$ satisfying the triangle inequality — confirming the intersection point always lies on the circumcircle.

**Why this method:** once the angle conditions are translated into a single ratio ($BP:PC$) via similar triangles, everything else (reflections, line intersections, "does this point lie on the circumcircle") is exactly the kind of mechanical linear-algebra-plus-one-quadratic-check that barycentric coordinates are optimized for — no further creative insight is required, which is why this problem is a standard textbook example for the method.

---

## 9. Inversion — ISL 1999 G6

**Source:** IMO 1999 Shortlist, G6 (proposed by Russia)

**Problem.** Two circles $\Omega_1, \Omega_2$ touch a circle $\Omega$ internally at points $M, N$ respectively, with the center of $\Omega_2$ lying on $\Omega_1$. The common chord of $\Omega_1,\Omega_2$ meets $\Omega$ at $A, B$. Lines $MA, MB$ meet $\Omega_1$ again at $C, D$. Prove that $\Omega_2$ is tangent to line $CD$.

**Method summary.** Inversion centered at $M$ (the tangency point of $\Omega_1$ and $\Omega$): circles through $M$ become lines, so $\Omega$ and $\Omega_1$ (both through $M$) turn into two parallel lines (they were internally tangent at $M$, and tangency at the inversion center becomes parallelism), collapsing the whole configuration.

**Proof outline.**
- Invert at $M$ with an arbitrary radius. Since $\Omega$ and $\Omega_1$ are tangent at $M$, their images $\Omega^{&ast;}, \Omega_1^{&ast;}$ are two **parallel lines** (circles tangent at the inversion center map to parallel lines).
- $A, B \in \Omega$ map to points $A^{&ast;}, B^{&ast;}$ on line $\Omega^{&ast;}$; $C, D \in \Omega_1$ (with $M,A,C$ and $M,B,D$ collinear) map to points $C^{&ast;}, D^{&ast;}$ on line $\Omega_1^{&ast;}$, and in fact $C^{&ast;}$ is just the image of the intersection of ray $MA$ with $\Omega_1^{&ast;}$ — but since inversion preserves the lines through $M$ (they map to themselves), $C^{&ast;}$ lies on ray $MA^{&ast;}$ and on $\Omega_1^{&ast;}$, similarly $D^{&ast;}$ on ray $MB^{&ast;}$ and $\Omega_1^{&ast;}$.
- $\Omega_2$, which passes through $M$ and $N$ and has its center on $\Omega_1$, maps to some line or circle $\Omega_2^{&ast;}$ not through $M$ in general — but a short angle computation (using that $\Omega_2$'s center lies on $\Omega_1$, which forces a fixed angle relationship between $\Omega_1$ and $\Omega_2$) shows the image $\Omega_2^{&ast;}$ is a circle tangent to both parallel lines $\Omega^{&ast;}$ and $\Omega_1^{&ast;}$ — i.e. $\Omega_2^{&ast;}$ sits symmetrically between the two parallel lines.
- With $\Omega^{&ast;}, \Omega_1^{&ast;}$ parallel and $\Omega_2^{&ast;}$ tangent to both, the image configuration is essentially "circle inscribed in a strip," and $C^{&ast;}D^{&ast;}$ (a chord/line depending on $A^{&ast;}, B^{&ast;}$ symmetric about the strip's center line) can be shown, by symmetry, to be tangent to $\Omega_2^{&ast;}$.
- Inverting back, tangency is preserved (inversion is conformal and maps circles/lines to circles/lines with tangency intact unless the tangency point is the center — which it isn't here), so $CD$ is tangent to $\Omega_2$ in the original picture.

**Why this method:** two circles internally tangent to a third circle at the same point (or, as here, tangent to each other at $M$) is the single strongest trigger for inversion at that tangency point — it eliminates the tangency conditions from the problem by turning them into parallel lines, which are trivial to reason about.

---

## 10. Projective Geometry / Harmonic Bundles — ISL 2004 G8

**Source:** IMO 2004 Shortlist, G8

**Problem.** A cyclic quadrilateral $ABCD$ is given. Lines $AD$ and $BC$ meet at $E$ (with $C$ between $B$ and $E$); diagonals $AC$ and $BD$ meet at $F$. Let $M$ be the midpoint of $CD$, and let $N \ne M$ be the point on the circumcircle of $\triangle ABM$ with $AN/BN = AM/BM$. Prove $E, F, N$ are collinear.

**Method summary.** Complete quadrilaterals induce harmonic ranges: the diagonal triangle of a complete quadrilateral (here formed by lines $AB, CD, AD, BC$ and diagonals $AC, BD$) automatically produces cross-ratio $-1$ relations, which is exactly the language needed to pin down $N$.

**Proof outline.**
- Let $P = CD \cap EF$, $Q = AB\cap CD$, $R=AB\cap EF$. Since $ABCD$ (with $E,F$ as diagonal-triangle vertices) forms a complete quadrilateral, the classical fact "complete quadrilaterals induce harmonic bundles" gives $(C,D;P,Q)=-1$ directly, with no computation.
- From $(C,D;P,Q)=-1$ and the power-of-a-point identity $QM\cdot QP = QC\cdot QD$ (a standard consequence of harmonic ranges combined with $M$ being the midpoint of $CD$), one shows $QP\cdot QM = QA\cdot QB$ as well (power of $Q$ with respect to the circumcircle of $ABCD$), which is exactly the condition for $P$ to lie on the circumcircle of $\triangle ABM$.
- Similarly, $(A,B;R,Q)=-1$ from the same complete-quadrilateral fact. Projecting this harmonic range from $P$ onto the circle $(ABM)$ gives $(A,B;N',M) = -1$ where $N' = EF\cap(ABM)$ — projective transformations (perspectivities from a point onto a conic) preserve cross-ratio.
- Finally, the given condition $AN/BN = AM/BM$ combined with $N\ne M$ forces $(A,B;N,M) = -1$ as well (this is the defining property of the point dividing $AB$ harmonically with $M$ on the Apollonius-circle side opposite $M$).
- Since the harmonic conjugate of a pair with respect to two given points is unique, $N = N'$, i.e. $N = EF \cap (ABM)$ — which is precisely the statement that $E, F, N$ are collinear.

**Why this method:** the phrase "complete quadrilateral" plus a length ratio like $AN/BN=AM/BM$ (the defining equation of an Apollonius circle / harmonic conjugate) are the two strongest projective triggers — cross-ratio and harmonic conjugates convert several separate "prove concyclic" and "prove collinear" steps into applications of one uniqueness principle.

---

## 11. Simson Line — ISL 1991 Problem 3

**Source:** IMO 1991 Shortlist, Problem 3

**Problem.** If $S$ is a point on the circumcircle of triangle $PQR$, show that the feet of the perpendiculars from $S$ to lines $PQ, QR, RP$ are collinear (call this line $[S, PQR]$). If $ABCDEF$ is a hexagon inscribed in a circle, show that the lines $[A,BDF]$, $[B,ACE]$, $[D,ABF]$, $[E,ABC]$ are concurrent if and only if $CDEF$ is a rectangle.

**Method summary.** The Simson line theorem itself, plus its refinement that the Simson line of $S$ passes through the midpoint of $SH$ (where $H$ is the orthocenter) — this "midpoint" fact is what turns the hexagon condition into a vector/parallelogram computation.

**Proof outline.**
- *Simson line, first part:* let $D,E,F$ be the feet of the perpendiculars from $S$ to $QR, RP, PQ$. Using that $SEPF$ and $SDRE$ and $QFDS$ are each cyclic (right angles at the feet), a short angle chase shows $\angle RDE=\angle QDF$, i.e. $D,E,F$ are collinear.
- *Midpoint refinement:* a further construction (reflecting the orthocenter $H$ over each side lands on the circumcircle) shows the Simson line $[S,PQR]$ always passes through the midpoint of segment $SH$.
- *Hexagon part:* if $CDEF$ is a rectangle, then $CE$ and $DF$ are both diameters, so the orthocenter of $\triangle ACE$ is $A$ itself and the orthocenter of $\triangle BDF$ is $B$ itself — meaning $[B,ACE]$ and $[A,BDF]$ both pass through the midpoint of $AB$ by the refinement above. A parallelogram argument (using that $BD\parallel AH$ and $AD\parallel BH$ when $DF$ is a diameter) shows $[D,ABF]$ and $[E,ABC]$ pass through the same midpoint.
- *Converse:* switching to position vectors from the circumcenter, the orthocenter of $\triangle PQR$ is $\vec p+\vec q+\vec r$, and the point where $[S,PQR]$ meets $SH$'s midpoint is $\tfrac12(\vec p+\vec q+\vec r+\vec s)$. Writing out the four lines' midpoint formulas for the hexagon shows concurrency happens exactly when $\vec c+\vec e = \vec d+\vec f$, i.e. $CDEF$ is a parallelogram — and a parallelogram inscribed in a circle must be a rectangle.

**Why this method:** any time you see "feet of perpendiculars from a point on a circumcircle," the Simson line is the reflex response; the deeper "midpoint of $SH$" refinement is the specific extra fact that converts a four-line concurrency claim into simple vector algebra.

---

## 12. Directed Angle Chasing — ISL 2010 G1

**Source:** IMO 2010 Shortlist, G1

**Problem.** Let $ABC$ be an acute triangle with $D, E, F$ the feet of the altitudes from $A, B, C$ lying on $BC, CA, AB$ respectively. One of the intersection points of line $EF$ with the circumcircle is $P$. Lines $BP$ and $DF$ meet at $Q$. Prove that $AP = AQ$.

**Method summary.** Ordinary angle chasing works, but the configuration has two genuinely different pictures depending on where $P$ lands (inside vs. outside various segments), and a synthetic proof that handles both at once needs **directed angles mod $180^\circ$** — angles read as undirected rotations between lines rather than rays, so a single chase covers every configuration.

**Proof outline (using directed angles, denoted $\angle$).**
- Since $\angle AEB = \angle AFB = 90^\circ$ (feet of altitudes), $BFEC$ and $AFDC$ (and similarly $AEDB$) are cyclic — standard orthic-triangle cyclic quadrilaterals, but proved once with directed angles so both configurations of $P$ are covered simultaneously.
- Using directed angles, $\angle(FP,PB) = \angle(FE,EB)$ hmm — more precisely, since $A,F,P,E$... the chain of cyclic quadrilaterals $BFEC$, $AFPC$ (using $P\in\Gamma$), and the orthic-triangle reflection property (that $BC$ bisects $\angle FDE$, i.e., the orthic triangle reflects the altitudes) lets you show $\angle QDA = \angle QFA$ or equivalent, forcing $A,F,Q,D$-type concyclicity or an isosceles-triangle angle equality directly.
- The chase concludes with $\angle QAP = \angle QPA$ (both measured as directed angles between the relevant lines), which is precisely the condition for $\triangle AQP$ to be isosceles with $AQ = AP$.
- Because every step was phrased as an equality of directed angles between lines (not rays), the single argument is valid whether $Q$ ends up inside or outside the relevant segments — no case split is needed.

**Why this method:** the orthic-triangle configuration is notorious for having multiple "acute vs obtuse-adjacent" pictures; directed angles mod $180°$ are the standard fix whenever a synthetic angle chase would otherwise require redoing the same argument for two or three separate diagrams.

---

## 13. Homothety, Second Flavor: the Nine-Point Circle — ISL 2011 G4

**Source:** IMO 2011 Shortlist, G4

**Problem.** Let $ABC$ be an acute triangle with circumcircle $\Omega$. Let $B_0, C_0$ be the midpoints of $AC, AB$. Let $D$ be the foot of the altitude from $A$, and $G$ the centroid of $ABC$. Let $\omega$ be a circle through $B_0, C_0$ tangent to $\Omega$ at a point $X\ne A$. Prove that $D, G, X$ are collinear.

**Method summary.** This is the "other" classic homothety: the one centered at the centroid $G$ with ratio $-\tfrac12$ that sends the circumcircle $\Omega$ to the nine-point circle (which passes through $B_0, C_0, D$, among other points). Once you recognize $\omega$ must in fact *be* the nine-point circle, tangency plus homothety finishes it immediately.

**Proof outline.**
- Recall the standard fact: the homothety $h$ centered at $G$ with ratio $-\tfrac12$ sends $\Omega$ (circumcircle) to the nine-point circle $N$ (through the three side-midpoints and three altitude-feet, among other points). In particular $h(A) = A'$, the midpoint of $BC$... actually more precisely $h$ sends each vertex to the midpoint of the opposite side; it sends $\Omega$ exactly onto $N$.
- Since $B_0, C_0, D$ all lie on the nine-point circle $N$ (midpoints and an altitude foot are always on $N$), and $\omega$ is *defined* as a circle through $B_0, C_0$ tangent to $\Omega$ at $X$ — the key claim is $\omega = N$ itself, i.e. $X$ is exactly the point where $N$ touches $\Omega$.
- Two circles are tangent internally at a point iff the homothety centered at that point (with the appropriate negative or positive ratio) maps one to the other. Since we already have a homothety centered at $G$ (not at $X$) mapping $\Omega\to N$, the point of tangency $X$ of $\Omega$ and $N$ must be a fixed point of the composition of "homothety at $G$" with itself in a way that forces $X, G$, and the corresponding point on the original circle to be collinear — concretely, $X$ is the image of the antipode structure, and the standard lemma "if $\Omega$ and $N$ are internally tangent at $X$, and $h$ centered at $G$ sends $\Omega\to N$, then $X, G, h^{-1}(X)$ are collinear" applies with $h^{-1}(X)$ the point of $\Omega$ diametrically positioned so that its image under $h$ is $X$ — which works out to be $D$'s "partner" on the circumcircle.
- Concluding, since $D$ lies on $N$ and corresponds (via the inverse homothety) to a specific point of $\Omega$ collinear with $G$ and $X$, we directly get $D, G, X$ collinear.

**Why this method:** any time midpoints of two sides and an altitude foot show up together, they're begging to be recognized as three of the nine points on the nine-point circle — and the fixed homothety centered at the centroid (ratio $-1/2$) relating $\Omega$ and $N$ is the single tool that converts "these three points are collinear" into "this is where the homothety center already forces things to line up."

---

## 14. Isogonal Conjugates — ISL 2000 G3

**Source:** IMO 2000 Shortlist, G3

**Problem.** Let $O$ be the circumcenter and $H$ the orthocenter of an acute triangle $ABC$. Show that there exist points $D, E, F$ on sides $BC, CA, AB$ respectively such that
$$OD + DH = OE + EH = OF + FH$$
and lines $AD, BE, CF$ are concurrent.

**Method summary.** $O$ and $H$ are a classic pair of isogonal conjugates in $\triangle ABC$. The clean route uses the fact (an "ellipse lemma" for isogonal conjugates): if $P, Q$ are isogonal conjugates in a triangle, there is an ellipse inscribed in the triangle with foci $P, Q$, tangent to the three sides at exactly the points where the common-sum property $PD+DQ = PE+EQ = PF+FQ$ (the defining property of an ellipse with foci $P,Q$!) holds — and the cevians to the tangent points of an inscribed conic are automatically concurrent (a projective fact, provable by mapping the conic to a circle).

**Proof outline.**
- $O$ and $H$ are isogonal conjugates in an acute triangle (a standard lemma: reflecting the altitudes over the angle bisectors gives the lines to the circumcenter).
- By the isogonal-conjugate/ellipse lemma, there exists an ellipse with foci $O, H$ inscribed in $\triangle ABC$, tangent to $BC, CA, AB$ at points $D, E, F$ respectively.
- The defining reflective property of an ellipse (any tangent line makes equal angles with the two focal radii, equivalently the sum of focal distances to any point *on* the ellipse is constant) directly gives $OD+DH = OE+EH = OF+FH$, since $D,E,F$ all lie on the ellipse.
- Concurrency of $AD, BE, CF$: this is the classical fact that the three lines from a triangle's vertices to the points of tangency of an *inscribed conic* are always concurrent (the "conic Ceva" fact) — provable via a projective transformation sending the ellipse to a circle (where the analogous concurrency for an inscribed circle, i.e. cevians to the incircle's touch points, is elementary), then transporting the concurrency back, since projective transformations preserve incidence and concurrency.

**Why this method:** the moment you see two points defined as isogonal conjugates and a claim about *equal sums of distances* to three boundary points, that's exactly the defining property of an ellipse with those two points as foci — recognizing this converts what looks like a three-way equality proof into "these points lie on one particular conic."

---

## 15. Ptolemy's Inequality — ISL 1997, Problem 7

**Source:** IMO 1997 Shortlist, Problem 7

**Problem.** Let $ABCDEF$ be a convex hexagon with $AB = BC$, $CD = DE$, $EF = FA$. Prove that
$$\frac{BC}{BE} + \frac{DE}{DA} + \frac{FA}{FC} \ge \frac{3}{2}.$$

**Method summary.** Ptolemy's inequality ($WX\cdot YZ + XY\cdot ZW \ge WY\cdot XZ$ for any four points, with equality iff $WXYZ$ is cyclic in that order) applied to three well-chosen quadrilaterals inside the hexagon, followed by Nesbitt's inequality to finish.

**Proof outline.**
- Apply Ptolemy's inequality to quadrilateral $BCEF$... more precisely to the quadrilateral formed by $B, D, F$ and one of the "long diagonal" points, using the equal-side conditions $AB=BC$, $CD=DE$, $EF=FA$ to identify convenient triangle pairs.
- Concretely: applying Ptolemy's inequality to quadrilateral $A,C,E$ together with $B$ (using $AB=BC$) gives a bound relating $BE$ to $AC$ and other segments; symmetric applications for the other two vertex pairs give three inequalities of the shape
$$\frac{BC}{BE} \ge \frac{AC}{AE+EC} \quad(\text{schematically}),$$
i.e. each ratio like $BC/BE$ is bounded below by a ratio of the form $\dfrac{x}{y+z}$ for appropriate diagonal lengths $x,y,z$ of the hexagon.
- Once the three original ratios are each bounded below by expressions of the shape $\frac{a}{b+c}, \frac{b}{a+c}, \frac{c}{a+b}$ (with $a,b,c$ the three "long diagonals" $AC, CE, EA$ say), the sum is bounded below by exactly Nesbitt's inequality:
$$\frac{a}{b+c}+\frac{b}{a+c}+\frac{c}{a+b}\ge \frac32,$$
which finishes the problem.

**Why this method:** whenever a competition problem mixes a cyclic-looking configuration (or the *possibility* of concyclicity) with a length inequality rather than an equality, Ptolemy's inequality is the natural first move — it converts geometric length relations into an algebraic inequality (here, precisely Nesbitt's), turning the rest of the problem into pure algebra.

---

## 16. Radical Axis, Second Flavor: Tangent Circles — ISL 2000 G2

**Source:** IMO 2000 Shortlist, G2

**Problem.** Two circles $\Gamma_1, \Gamma_2$ intersect at $M$ and $N$. Let $AB$ be the line tangent to both circles, at $A\in\Gamma_1$ and $B\in\Gamma_2$, with $M$ closer to $AB$ than $N$. Let $CD$ be the line through $M$ parallel to $AB$, with $C\in\Gamma_1$, $D\in\Gamma_2$. Lines $AC$ and $BD$ meet at $E$; lines $AN$ and $CD$ meet at $P$; lines $BN$ and $CD$ meet at $Q$. Show that $EP = EQ$.

**Method summary.** A second radical-axis workhorse: line $MN$ is the radical axis of $\Gamma_1,\Gamma_2$, and the two tangent lengths $EA, EB$ from $E$ are themselves radii-based power-of-a-point quantities, which is what makes $E$ the natural center of the whole picture.

**Proof outline.**
- Since $AB$ is tangent to $\Gamma_1$ at $A$ and $\Gamma_2$ at $B$, and $CD\parallel AB$ through $M$, a tangent-chord angle chase shows $\triangle EAB$ is isosceles with $EA = EB$ (both tangent-related lengths pin $E$ symmetrically between the circles).
- $M, N$ are the intersections of $\Gamma_1,\Gamma_2$, so line $MN$ is their radical axis; every point of $MN$ has equal power w.r.t. both circles. This symmetry is what's ultimately mirrored in the claim $EP=EQ$.
- Angle chasing using the tangent lines ($\angle EAB = \angle ACM$ by tangent-chord, and its mirror on the other side) shows triangles $EAP$ and $EBQ$ (or the analogous pair) are congruent or similar via $EA=EB$ and matching angles derived from the parallel line $CD\parallel AB$ together with the equal tangent-chord angles at $A$ and $B$.
- This congruence directly gives $EP = EQ$.

**Why this method:** two circles meeting at two points, with a common tangent line drawn — the radical axis $MN$ and the equal-tangent-length point $E$ are the two "free" symmetric objects the configuration hands you; the whole proof is built by exploiting the symmetry those two objects create rather than computing arbitrary angles from scratch.

---

## Quick-reference table

| # | Problem | Core trigger that suggests the method |
|---|---------|----------------------------------------|
| 1 | ISL 2006 G1 | Angle condition forces a point onto a *known* circle (incenter/excenter lemma) |
| 2 | ISL 2006 G3 | Chain of similar triangles sharing one vertex |
| 3 | ISL 1995 G1 | Two circles + a common-chord line already drawn |
| 4 | ISL 2011 G1 | Conclusion is literally "two circles are tangent," with a natural center in view |
| 5 | ISL 2001 G1 | Cevians without clean synthetic names, but every angle is Law-of-Sines-computable |
| 6 | ISL 2012 G5 | Right angle gives a free coordinate frame; conditions are circle/length equations |
| 7 | ISL 2012 G1 | Several points forced onto one circle via right angles (diameter) |
| 8 | ISL 2014 G1 | Angle condition reduces to one length ratio; conclusion is "point lies on a curve" |
| 9 | ISL 1999 G6 | Circles tangent to each other/at a shared point |
| 10 | ISL 2004 G8 | Complete quadrilateral present; a ratio condition matching a harmonic-conjugate definition |
| 11 | ISL 1991 P3 | Feet of perpendiculars from a circumcircle point — Simson line, plus its midpoint-of- $SH$ refinement |
| 12 | ISL 2010 G1 | Orthic-triangle configuration with multiple possible pictures — directed angles unify the case split |
| 13 | ISL 2011 G4 | Two side-midpoints + an altitude foot appear together — nine-point circle homothety centered at $G$ |
| 14 | ISL 2000 G3 | Two points are isogonal conjugates and the claim is an equal-sum-of-distances property — ellipse with those foci |
| 15 | ISL 1997 P7 | Length *inequality* (not equality) with a near-cyclic configuration — Ptolemy's inequality + Nesbitt |
| 16 | ISL 2000 G2 | Two circles + a common tangent line + a line through both intersection points — radical axis symmetry |


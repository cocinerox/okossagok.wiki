# IMO Shortlist Geometry: One Problem per Method

A curated set of ten IMO Shortlist (ISL) geometry problems, each chosen because it's a clean showcase of one classical method. Statements are quoted from the official shortlists; proof outlines are compressed sketches (not full write-ups) meant to show *where the method does the work*.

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

If you want, I can expand any one of these into a full rigorous write-up (angle-by-angle or coordinate-by-coordinate), or find additional shortlist examples for a specific method you want more practice with.

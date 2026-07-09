## 1. Synthetic / Classical Methods

**Angle chasing**
The workhorse of olympiad geometry. Track angles around cyclic quadrilaterals, isosceles triangles, and parallel lines until you find the relation you need.

*Example*: To prove four points are concyclic, show that angles subtended by a segment from two of the points are equal, or that opposite angles of a quadrilateral sum to 180°.

**Similar triangles & spiral similarity**
Spiral similarity is one of the most powerful "hidden" tools in olympiad geometry: if two segments AB and CD are related by a rotation+scaling, the center of that spiral similarity is the second intersection point of circles (XAC) and (XBD), and it's also the intersection of circles (ABX) and (CDX) for the appropriate X. This shows up constantly in problems about midpoints of arcs, symmedians, and Miquel points.

*Example*: IMO 2005 Problem 5 and many "prove two circles meet at a fixed point" problems reduce to identifying a spiral similarity center.

**Power of a point / Radical axes**
For a point P and a circle, power = PA·PB for any line through P meeting the circle at A, B. The radical axis of two circles is the locus of equal power; radical axes of three circles (taken pairwise) concur at the radical center.

*Example*: Proving three circles pass through a common point, or that a certain line is the radical axis (hence perpendicular to the line joining centers), often collapses a hard problem into an algebraic identity.

**Homothety**
Especially useful with incircles, excircles, and the nine-point circle. The homothety centered at a vertex mapping the incircle to an excircle, or the well-known homothety centered at the orthocenter (ratio -1/2 or 2) relating the circumcircle and nine-point circle, are classic tools.

*Example*: Many "prove a point lies on the nine-point circle" problems use the homothety centered at a vertex with ratio 1/2, sending the circumcircle to the nine-point circle.

**Cyclic quadrilaterals & Ptolemy**
Recognizing hidden cyclic quadrilaterals (often via equal angles) unlocks Ptolemy's theorem (AC·BD = AB·CD + AD·BC for cyclic ABCD) and Ptolemy's inequality for non-cyclic cases.

## 2. Trigonometric Methods

**Law of Sines / Cosines bashing**
When lengths and angles are the natural data, express everything in terms of side lengths and angles of a base triangle, then grind through trig identities.

**Trig Ceva's Theorem**
For concurrent cevians AD, BE, CF in triangle ABC:
$$\frac{\sin\angle BAD}{\sin\angle DAC}\cdot\frac{\sin\angle ACF}{\sin\angle FCB}\cdot\frac{\sin\angle CBE}{\sin\angle EBA}=1$$
Extremely useful for concurrency problems where synthetic angle chasing gets messy, especially with isogonal conjugates and symmedians.

*Example*: Proving three cevians related to angle bisectors, symmedians, or reflections are concurrent.

## 3. Coordinate Geometry

Set up Cartesian coordinates (often placing key points at nice values like (0,0), (1,0)) and turn geometric statements into polynomial identities. This is a "brute force" method but very reliable when:
- The configuration has a lot of right angles or a natural coordinate axis
- You're proving collinearity, concurrency, or a fixed algebraic relation

*Trade-off*: Can get messy fast with circles (quadratic terms) and many free points, but with careful setup (e.g., placing a circle as the unit circle) it's tractable.

## 4. Complex Numbers

Especially powerful when many points lie on a single circle — place that circle as the unit circle in ℂ, and points become complex numbers $a, b, \bar a = 1/a$, etc. Formulas exist for:
- Foot of perpendicular from a point to a chord
- Intersection of two chords
- Condition for four points to be concyclic (cross-ratio is real)
- Reflection over a chord

*Example*: Problems entirely about points on a circumcircle (isogonal conjugates, Simson lines, orthocenter reflections) often become clean algebra in complex numbers — e.g., the orthocenter of a triangle inscribed in the unit circle is simply $a+b+c$.

## 5. Vectors and Barycentric Coordinates

**Vectors**: good for midpoint, centroid, and parallelogram-type problems; the condition for concurrency or collinearity becomes a linear algebra statement.

**Barycentric coordinates**: represent points as $(x:y:z)$ relative to reference triangle ABC. Extremely powerful for problems involving cevians, the incenter $(a:b:c)$, centroid $(1:1:1)$, and standard triangle centers, since there are known formulas for lines, circles (including the circumcircle), and even the "displacement vector" for computing lengths.

*Example*: Proving a cevian triangle's properties, or that certain triangle centers are collinear, is often mechanical in barycentrics once you know the formula dictionary (conway's notation, etc.).

## 6. Inversion

Inversion centered at a point P with radius r sends a point X to X' on ray PX with $PX \cdot PX' = r^2$. Key facts:
- Circles through the center of inversion become lines, and vice versa
- Circles not through the center stay circles
- Angles are preserved (inversion is conformal)

This is the go-to tool when a configuration has many circles tangent to each other or passing through a common point — inverting at that common point turns tangent circles into parallel lines, which is far easier to reason about.

*Example*: Problems with a chain of mutually tangent circles (Descartes circle theorem flavor), or "prove these circles are tangent," often become trivial after inversion at a well-chosen point.

## 7. Projective Methods

**Cross-ratio and projective transformations**: The cross-ratio of four collinear points (or four concyclic points, via a circle-preserving correspondence) is invariant under projection. Useful for problems about conics, pole-polar relationships, and harmonic conjugates.

**Poles and polars**: The polar of a point with respect to a circle encodes tangent lines and harmonic divisions; La Hire's theorem (P lies on polar of Q iff Q lies on polar of P) often shortcuts long angle-chases.

*Example*: Problems about tangent lines from a point to a circle, harmonic bundles, or pole-polar duality — common in harder IMO Problem 3/6 slots.

## 8. Miscellaneous Powerful Lemmas

- **Simson line**: the feet of perpendiculars from a point on the circumcircle to the three sides are collinear.
- **Radical axis + Monge's theorem**: for three circles, external tangent line intersections are collinear (or concurrent with internal ones) — useful in tangent circle configurations.
- **Isogonal conjugates**: reflecting cevians over angle bisectors; the symmedian point, orthocenter/circumcenter pair are classic isogonal conjugate pairs.

## Practical strategy for a contest

1. Draw an accurate diagram first — guess the true statement (often stronger than what's asked) from the picture.
2. Angle-chase and look for cyclic quadrilaterals or spiral similarities as a first pass — it's fast and often reveals the key idea.
3. If many points lie on one circle, consider complex numbers on the unit circle.
4. If the problem is about concurrency/collinearity with cevians and known centers, try barycentrics.
5. If there's a chain of tangent circles or a point with many circles through it, try inversion.
6. Coordinate bash as a fallback if the configuration is right-angle-heavy or you're short on synthetic insight and have time.

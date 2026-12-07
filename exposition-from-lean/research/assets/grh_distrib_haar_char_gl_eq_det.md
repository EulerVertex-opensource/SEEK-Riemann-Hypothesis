---
type: lemma
title: "The inverse Haar character of an invertible matrix equals the generalized index of its determinant"
status: draft
source:
  kind: note
depends_on: [grh_smith_normal_form, grh_gen_index_eq_card_2]
uses_definitions: [grh_is_valuation_pair, grh_gen_index_2, grh_int_gl_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "distribHaarChar_GL_eq_det"
  module: "Lib.General.Measure.HaarModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/HaarModulus.lean"
  lines: "98-111"
  statement_hash: "8eb547685112"
  proof_hash: "9078b0e77204"
---

## Statement

Let $`I`$ be a finite index set and let $`R`$ be a locally compact Polish commutative topological ring. Let $`O`$ be a compact open subring of $`R`$ such that $`O\subseteq R`$ [is a valuation pair](../definitions/grh_is_valuation_pair.md). This means that for every $`a,b\in R`$ there is an $`e\in O`$ with $`e^2=e`$ such that
```math
Oa+Ob\subseteq O\bigl(a-e(a-b)\bigr),
```
where $`Ox=\{ox\mid o\in O\}`$. Write $`\Delta_{R^I}`$ for the modulus character of the action of $`\mathrm{GL}_I(R)`$ on the additive group $`R^I`$ by matrix-vector multiplication, with its values viewed in $`\mathbb R`$. Then for every $`g\in\mathrm{GL}_I(R)`$,
```math
\Delta_{R^I}(g)^{-1}=\mathrm{ind}_R(\det g).
```
Here the [generalised index](../definitions/grh_gen_index_2.md) $`\mathrm{ind}_R\colon R\to\mathbb R`$ is the multiplicative character whose value on a unit $`a`$ is $`\Delta_R(a)^{-1}`$, where $`\Delta_R`$ is the modulus character, viewed in $`\mathbb R`$, of the action of $`R^\times`$ on the additive group of $`R`$ by scalar multiplication. Its value on every nonunit is zero. The index set $`I`$ may be empty.

## Proof

For the actions below, let $`L`$ be a compact open additive subgroup, let $`t`$ be an acting element, and let $`\mu`$ be an additive Haar measure. Both $`t`$ and $`t^{-1}`$ act continuously, so $`tL`$ is compact and open. Put $`J=L\cap tL`$. The cosets of $`J`$ form an open cover of each of the compact groups $`L`$ and $`tL`$, so both indices $`[L:J]`$ and $`[tL:J]`$ are finite. Translation invariance gives $`\mu(L)=[L:J]\mu(J)`$ and $`\mu(tL)=[tL:J]\mu(J)`$. The subgroup $`J`$ is nonempty, open, and compact, so $`0<\mu(J)<\infty`$. In the formula for the inverse Haar modulus as a ratio of relative indices, the numerator $`[L:tL\cap L]`$ is $`[L:J]`$ and the denominator $`[tL:L\cap tL]`$ is $`[tL:J]`$. Thus, viewing the finite volumes as real numbers, we have
```math
\Delta(t)^{-1}=\frac{[L:J]}{[tL:J]}=\frac{\mu(L)}{\mu(tL)}.
```

The finite product $`R^I`$ is locally compact and Polish. Its subgroup $`L=O^I`$ is compact and open. Each matrix in $`\mathrm{GL}_I(R)`$ acts continuously because every coordinate of the action is a finite sum of continuous scalar multiplications. Let $`k`$ lie in the integral general linear group $`\mathrm{GL}_I(O)`$, the image in $`\mathrm{GL}_I(R)`$ of the invertible matrices over $`O`$. Since invertible matrices over $`O`$ preserve and reflect vectors with entries in $`O`$, $`kx\in L`$ if and only if $`x\in L`$. Bijectivity gives $`kL=L`$, so the volume formula yields $`\Delta_{R^I}(k)^{-1}=1`$. To evaluate $`\mathrm{ind}_R(\det k)`$, choose an invertible matrix $`h`$ over $`O`$ whose entrywise image under the inclusion $`O\hookrightarrow R`$ is $`k`$, using the definition of the [integral general linear group](../definitions/grh_int_gl_2.md). Because the inclusion is a ring homomorphism, $`\det k`$ is the image of $`\det h\in O`$, so $`\det k\in O`$. Since $`h`$ has an inverse $`h^{-1}`$ over $`O`$, the elements $`\det h`$ and $`\det(h^{-1})`$ are mutually inverse in $`O`$; hence $`\det h`$ is a unit of $`O`$, and its image $`\det k`$ is a unit of $`R`$. As $`O`$ is a compact open subring of $`R`$ and $`\det k\in O`$ is a unit of $`R`$, [the generalized index of an ambient unit as quotient cardinality](grh_gen_index_eq_card_2.md) gives $`\mathrm{ind}_R(\det k)=\lvert O/(\det h)\rvert`$. Since $`\det h`$ is a unit of $`O`$, the principal ideal $`(\det h)`$ equals $`O`$, so the quotient ring $`O/(\det h)`$ has a single element and therefore $`\mathrm{ind}_R(\det k)=1`$.

By the [Smith normal form over a valuation pair](grh_smith_normal_form.md), there are $`k,k'\in\mathrm{GL}_I(O)`$ and a family $`(d_i)_{i\in I}`$ in $`R`$ such that the underlying matrix of $`g`$ is $`k\mathrm{diag}(d)k'`$. Taking determinants shows that $`\prod_{i\in I}d_i`$ is a unit, since the determinants of $`g`$, $`k`$, and $`k'`$ are units. For each $`i`$, multiplying the inverse of this product by $`\prod_{j\ne i}d_j`$ gives an inverse for $`d_i`$. Thus the diagonal matrix of units $`D=\mathrm{diag}(d)`$ of this family of units is an element of $`\mathrm{GL}_I(R)`$ with this diagonal, and the matrix equality gives $`g=kDk'`$ in $`\mathrm{GL}_I(R)`$. Multiplicativity of both characters and of the determinant, together with the values for $`k`$ and $`k'`$, reduces the claim to $`D`$.

Choose additive Haar measure $`\lambda`$ on $`R`$, normalized by $`\lambda(O)=1`$, which is possible because $`O`$ is nonempty, open, and compact. The translates of $`O`$ cover $`R`$ and have a countable subcover by second countability, so $`\lambda`$ is $`\sigma`$-finite. The product measure $`\nu=\bigotimes_{i\in I}\lambda`$ on $`R^I`$ is additive Haar measure. Translation invariance follows from translation invariance on measurable rectangles and uniqueness of the product measure. Every compact set is contained in the rectangle formed by its compact coordinate projections, so its measure is finite. Every nonempty open set contains a nonempty open rectangle, so its measure is positive. For empty $`I`$, the product measure is unit mass on the singleton $`R^I`$.

The diagonal map multiplies coordinate $`i`$ by $`d_i`$. Hence $`D(O^I)=\prod_{i\in I}d_iO`$, with a preimage for each tuple in this rectangle obtained by multiplying each coordinate by $`d_i^{-1}`$. Every $`d_iO`$ is compact and open, so the volumes in the following ratios are finite and positive. The volume formula on $`R^I`$, the product measure formula, and the same volume formula on $`R`$ for multiplication by each $`d_i`$ give
```math
\begin{aligned}
\Delta_{R^I}(D)^{-1}
&=\frac{\nu(O^I)}{\nu(D(O^I))}\\
&=\prod_{i\in I}\frac{\lambda(O)}{\lambda(d_iO)}\\
&=\prod_{i\in I}\Delta_R(d_i)^{-1}\\
&=\prod_{i\in I}\mathrm{ind}_R(d_i)\\
&=\mathrm{ind}_R(\det D).
\end{aligned}
```
The penultimate equality holds because the generalized index of a unit is the reciprocal of its Haar character, applied to each unit. The last uses multiplicativity of $`\mathrm{ind}_R`$ and the formula for the determinant of a diagonal matrix. The empty products are $`1`$, so the calculation also covers empty $`I`$. This proves the equality for $`D`$ and hence for $`g`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/HaarModulus.lean#L98-L111)

```lean
/-- Let R be a locally compact Polish commutative ring with a compact open subring O satisfying
`IsValuationPair`. Then g in GL_n(R) scales Haar measure on R^n by the same factor as det g
scales Haar measure on R. -/
lemma distribHaarChar_GL_eq_det (val : IsValuationPair O) (g : GL n R) :
    (↑(distribHaarChar (n → R) g))⁻¹ = genIndex g.1.det := by
  have (k) (h : k ∈ intGL n O) := by simpa [relIndex_eq_one.2, LE.le, Units.smul_def,
    mem_inv_pointwise_smul_iff, mulVec_mem_intVectors_iff h] using
    (inv_distribHaarChar_eq_relIndex_div (intVectors O n).toAddSubgroup
    isOpen_intVectors (isCompact_pi_infinite (by tauto)) k⁻¹ :)
  choose _ _ _ _ d e using val.smith_normal_form g.1
  lift d to n → Rˣ using by simpa [e] using g.det.isUnit
  borelize R
  simpa [Units.ext (v := _ * diagGL d * _) e, genIndex_det_eq_one ho,
    ← genIndex_eq_inv_distribHaarChar, addHaarMeasure_self,
    real_def, ← distribHaarChar_mul, *] using fun C ↦ congr((Measure.pi fun _ ↦ addHaarMeasure
    C).real $((image_congr' (f := (diagGL d • ·)) (funext <| Matrix.mulVec_diagonal _ ·)).trans
    (piMap_image_univ_pi (d · • ·) (@const (Set R) n C))))
```

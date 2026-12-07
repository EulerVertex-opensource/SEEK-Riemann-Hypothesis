---
type: lemma
title: "Discriminant and relative index bound for an integral adelic matrix"
status: draft
source:
  kind: note
depends_on: [grh_gen_index_det_conj, grh_submodule_index_col_lattice_int_vectors, grh_submodule_index_dvd_of_le, lib_integral_finite_adeles_compact_open, lib_strong_approximation, grh_is_adelic_ohat, grh_is_valuation_pair_ohat, grh_exists_i_c0, grh_exists_norm_eq_ud4, grh_star_norm_neg_one_mul_self]
uses_definitions: [grh_gen_index_2, grh_sublattice_basis, grh_sublattice_disc, grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.sublatticeDisc_mul_index_sq_le"
  module: "New.Filling.GramLiouville"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GramLiouville.lean"
  lines: "64-79"
  statement_hash: "1c329de51052"
  proof_hash: "580da85833b5"
---

## Statement

Let $`E`$ be a CM number field containing a primitive $`5040`$th root of unity. Write $`A=\mathbb A_{E,f}`$ for its ring of finite adeles, $`R=\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place, and $`\iota`$ for the diagonal embedding $`E\to A`$, also applied entrywise to matrices. Write $`M^*`$ for the conjugate transpose, using CM conjugation on $`E`$ and its induced involution on $`A`$. For $`a\in A^\times`$, let the [generalised index](../definitions/grh_gen_index_2.md) $`\mathrm{ind}_A(a)`$ be the reciprocal of the factor by which multiplication by $`a`$ scales additive Haar measure, with $`\mathrm{ind}_A(a)=0`$ for nonunits. For $`R`$-submodules $`U,W`$ of the same ambient module, write $`[W:U\cap W]`$ for the additive group index, with value $`0`$ when the index is infinite.

Let $`P`$ and $`\sigma`$ be finite index sets and let $`\tau`$ be any index set. Fix $`L\in A^{\sigma\times P}`$ and $`H\in A^{P\times\sigma}`$ with $`LH=I_\sigma`$, and an $`E`$-linear subspace $`V\subseteq E^\sigma`$. Fix $`s\in\mathbb N`$, $`D\in\mathbb R`$, an $`R`$-submodule $`K\subseteq A^\tau`$, $`x\in E^{\sigma\times\{0,\ldots,s-1\}}`$, and $`Y\in A^{\tau\times P}`$. Suppose $`s=\dim_E V`$ and the $`E`$-span of the columns of $`x`$ lies in $`V`$. Put $`I=\{0,\ldots,s-1\}`$.

For every $`w\in\mathrm{GL}_I(A)`$ satisfying
```math
\mathrm{ind}_A\bigl(\det\iota(x^*x)\bigr)\,\mathrm{ind}_A(\det w)^2=D,
\qquad D\ne 0,
```
set $`N=H(\iota(x)w)`$. Suppose every entry of $`N`$ lies in $`R`$ and every column of $`YN`$ belongs to $`K`$. Let $`m=B_H(V)`$ denote the [chosen adelic basis matrix](../definitions/grh_sublattice_basis.md) of $`V`$ primitive under $`H`$, with its columns indexed by $`I`$ via $`s=\dim_E V`$. Thus $`m=\iota(y)a`$ for a basis matrix $`y`$ of $`V`$ over $`E`$ and some $`a\in\mathrm{GL}_I(A)`$, and $`Hm`$ has entries in $`R`$ and a left inverse with entries in $`R`$. Set
```math
d=\sqrt{\mathrm{ind}_A\bigl(\det(m^*m)\bigr)},
\qquad i=\bigl[(YHm)R^I:K\cap(YHm)R^I\bigr],
```
where $`(YHm)R^I`$ is the column lattice, the $`R`$-span of the columns of $`YHm`$, and the real square root has value $`0`$ on negative inputs. Then
```math
(di)^2\le D,\qquad 0< d,\qquad 1\le i.
```
In the first inequality $`i`$ is viewed as a real number.

## Proof

In the restricted-product topology, $`R=\prod_v\mathcal O_v`$ is compact and open in $`A`$, and CM conjugation carries $`\mathcal O_v`$ onto $`\mathcal O_{\bar v}`$. Thus $`A`$ is a locally compact Hausdorff topological ring and $`R`$ is stable under conjugation, by [the topology of the integral finite adeles, parts 1 and 3](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md). The countable field $`E`$ has dense diagonal image in $`A`$ by [strong approximation](../library/cassels_global_fields/assets/lib_strong_approximation.md), so $`A`$ is separable. The open neighborhood $`R`$ of zero is a countable product of metrizable local integer rings, so zero has a countable neighborhood basis in $`A`$. The additive uniformity is therefore metrizable, and it is complete by local compactness. Hence $`A`$ is Polish.

The primitive $`5040`$th root in the CM field $`E`$ gives the hypothesis of [the adelic subring theorem](grh_is_adelic_ohat.md) for $`R`$. For $`a,b\in A`$, the indicator of the places $`v`$ with $`|a_v|_v\le |b_v|_v`$ is the idempotent supplied by [the valuation-pair property](grh_is_valuation_pair_ohat.md). By [the integral square and trace identities](grh_exists_i_c0.md) for this field, there are $`z,t\in\mathcal O_E`$ with $`z^2=-1`$, $`\bar z=-z`$ and $`t+\bar t=1`$. Their diagonal images lie in $`R`$ and satisfy the same identities. Finally, $`-1`$ is fixed by conjugation and has multiplicative valuation $`1`$ at every finite place. The [integral unit norm theorem](grh_exists_norm_eq_ud4.md) therefore supplies the chosen unit $`\varepsilon\in R^\times`$, with $`\bar\varepsilon\varepsilon=-1`$ in $`A`$ by [its norm identity](grh_star_norm_neg_one_mul_self.md). These facts verify the hypotheses on $`R\subseteq A`$ for both index formulas.

Use the factorization $`m=\iota(y)a`$ and the integral left inverse $`J`$ of $`Hm`$ supplied by the definition of $`B_H(V)`$. Since each column of $`x`$ lies in $`V`$, it has a coordinate vector in the basis given by the columns of $`y`$. Collect these coordinate vectors into a matrix $`B\in E^{I\times I}`$, so that $`x=yB`$. This is the matrix factorization from columnwise range membership. Put $`C=a^{-1}\iota(B)w`$. The entrywise embedding preserves matrix products, so
```math
\iota(x)w=\iota(y)\iota(B)w=mC,
\qquad N=(Hm)C.
```

The entrywise embedding commutes with conjugate transpose. Consequently
```math
w^*\iota(x^*x)w=(\iota(x)w)^*(\iota(x)w)=C^*(m^*m)C.
```
Apply the [generalized index of the determinant under conjugate-transpose congruence](grh_gen_index_det_conj.md) to both sides and use the defining equality for $`D`$ to obtain
```math
D=\mathrm{ind}_A\bigl(\det(m^*m)\bigr)\,\mathrm{ind}_A(\det C)^2.
```
Since $`D\ne 0`$, neither generalized index on the right vanishes. The generalized index vanishes on nonunits, so both determinants are units in $`A`$. The adjugate formula makes $`C`$ invertible, and positivity of the generalized index on units gives $`\mathrm{ind}_A(\det(m^*m))>0`$. Thus $`d>0`$ and $`d^2=\mathrm{ind}_A(\det(m^*m))`$.

From $`J(Hm)=I_I`$ and $`N=(Hm)C`$ we obtain $`C=JN`$. Both factors have entries in $`R`$, so $`C`$ has entries in $`R`$. Let $`M=R^I`$, let $`U=CR^I\subseteq M`$, and set $`j=[M:U\cap M]`$. The [index formula for the column lattice of an integral invertible matrix](grh_submodule_index_col_lattice_int_vectors.md) gives $`j=\mathrm{ind}_A(\det C)`$ after casting $`j`$ to $`\mathbb R`$. In particular, $`j\ne 0`$ and $`D=d^2j^2`$.

Consider the $`R`$-linear map $`T\colon A^I\to A^\tau`$ given by multiplication by $`YHm`$. Its image on $`M`$ is $`(YHm)R^I`$. Its image on $`U`$ is $`(YN)R^I`$, which is contained in $`K`$ because each column of $`YN`$ belongs to $`K`$. Hence there is a surjection of additive groups
```math
M/U\longrightarrow T(M)/(T(M)\cap K),\qquad v+U\longmapsto T(v)+(T(M)\cap K).
```
The source has finite order $`j`$, and the target has order $`i`$. Thus $`i`$ divides $`j`$, by [divisibility of relative submodule indices under a linear map](grh_submodule_index_dvd_of_le.md). In particular $`1\le i\le j`$. Since $`d>0`$, multiplying by $`d`$ and squaring gives $`(di)^2\le(dj)^2=D`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GramLiouville.lean#L64-L79)

```lean
/-- Let n have dim V columns, adelic combinations of vectors of V, with Hn integral, D = [det
nᴴn] ≠ 0 and the columns of YHn in K. Let i be the index of K in the Ô-span of the columns of YHm,
m = `Filling.sublatticeBasis`, d = `Filling.sublatticeDisc`. Then (d·i)² ≤ D, d > 0 and i ≥ 1. -/
lemma sublatticeDisc_mul_index_sq_le (c : s = finrank E V) (e : colSpan x ≤
  V) (w : GL (Fin s) (𝔸f E)) (d : genIndex (finAdeleMat (xᴴ * x)).det * genIndex w.1.det ^ 2 =
  D) (h : D ≠ 0) : let n := H * (finAdeleMat x * w.1); IsIntMatrix (Ô E) n → (∀ j, (Y * n).col j ∈
    K) → let i := submoduleIndex K (colLattice (Ô E) (Y * (H * (sublatticeBasis u V).1)))
    (sublatticeDisc u V * i) ^ 2 ≤ D ∧ 0 < sublatticeDisc u V ∧ 1 ≤ i := by
  subst c d; rw [sublatticeDisc]; obtain ⟨b, ⟨-, l, j, o⟩, y, a, -, t, g⟩ := sublatticeBasis u V
  obtain ⟨B, rfl⟩ := exists_mul_eq_of_col_mem_range (t.ge <| e ⟨_, x.mulVec_single_one ·⟩)
  obtain ⟨A, f⟩ : ∃ A, finAdeleMat (y * B) * w.1 = b * A := ⟨a⁻¹ * finAdeleMat B * w, by simp [*]⟩
  rw [← genIndex_det_conj, show w.1ᴴ * _ * _ = Aᴴ * (bᴴ * b) *
    A by simpa [finAdeleMat_conjTranspose] using congr($fᴴ * $f), genIndex_det_conj, f] at *
  simp [← Matrix.mul_assoc]; intro i k
  obtain ⟨p, A, rfl⟩ := by simpa [genIndex.apply_eq_zero_iff, ← A.isUnit_iff_isUnit_det] using h
  rw [← submoduleIndex_colLattice_intVectors (by simpa [← Matrix.mul_assoc, o] using j.mul i)] at *
  obtain ⟨⟨z, w⟩⟩ := ne_zero_and_le_of_dvd (h <| by simp [·]) (submoduleIndex_dvd_of_le _ (K' :=
    colLattice ..) (colLattice_le k) le_sup_left), genIndex_pos p.unit
  use by grw [mul_pow, w, Real.sq_sqrt]; bound, by simpa, z.pos
```

---
type: lemma
title: "Liouville inequality for Gram determinants"
status: draft
source:
  kind: note
depends_on: [grh_norm_det_sq_le_of_pos_semidef, grh_gen_index_algebra_map, grh_is_adelic_ohat]
uses_definitions: [grh_stably_unram, grh_gen_index_2, grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.liouville_gram"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "45-55"
  statement_hash: "77e7ef833c47"
  proof_hash: "178c3bad77ee"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Let $`\sigma`$ and $`\tau`$ be finite index sets, and assume that $`E`$ contains a primitive root of unity of order $`5040`$. Write $`\mathbb A_{E,f}`$ for the finite adele ring and $`\iota`$ for the diagonal embedding of $`E`$ into it, also applied entrywise to matrices. Write $`M^*`$ for conjugate transpose, using CM conjugation over $`E`$ and the induced involution over $`\mathbb A_{E,f}`$. Let $`\mathrm{ind}=\mathrm{ind}_{\mathbb A_{E,f}}`$ be the [generalised index](../definitions/grh_gen_index_2.md), the real-valued multiplicative character on $`\mathbb A_{E,f}`$ that assigns to a unit the reciprocal of the factor by which multiplication by that unit scales additive Haar measure, and assigns zero to a nonunit.

Let $`Q\in E^{\tau\times\tau}`$ satisfy $`\Phi_w(Q)\succ 0`$ for every infinite place $`w`$, where $`\Phi_w`$ acts entrywise and positivity is Hermitian positive definiteness. Take $`a,b\in E^{\tau\times\sigma}`$ and $`v,v'\in\mathrm{GL}_{\sigma}(\mathbb A_{E,f})`$, and suppose $`\det(a^*Qb)\ne 0`$. Let $`x\in\mathbb R`$ satisfy $`x\ge 0`$, and set

```math
\delta=\det\bigl(v^*\bigl(\iota(a^*Qb)v'\bigr)\bigr).
```

Assume that if $`\delta`$ is a unit then $`x\le \mathrm{ind}(\delta)`$. Then

```math
x^2\le \mathrm{ind}(\det v)^2\Bigl(\bigl|N_{E/\mathbb Q}(\det(a^*Qa))\bigr|\,\bigl|N_{E/\mathbb Q}(\det(b^*Qb))\bigr|\,\mathrm{ind}(\det v')^2\Bigr),
```

where the rational field norms are viewed as real numbers before taking absolute values.

## Proof

Put $`D_{ab}=\det(a^*Qb)`$, $`D_{aa}=\det(a^*Qa)`$, and $`D_{bb}=\det(b^*Qb)`$. Determinants commute with ring maps and are multiplicative, so

```math
\delta=\overline{\det v}\,\iota(D_{ab})\,\det v',
```

where the bar denotes the adelic involution. The determinants of $`v`$ and $`v'`$ are units because the matrices are invertible. The involution preserves units, and $`\iota(D_{ab})`$ has inverse $`\iota(D_{ab}^{-1})`$ because $`D_{ab}\ne 0`$. Thus $`\delta`$ is a unit and the conditional hypothesis gives $`0\le x\le \mathrm{ind}(\delta)`$. By multiplicativity of $`\mathrm{ind}`$, its invariance under the involution, and its [value on diagonal elements](grh_gen_index_algebra_map.md), we obtain

```math
\mathrm{ind}(\delta)=\mathrm{ind}(\det v)\,|N_{E/\mathbb Q}(D_{ab})|\,\mathrm{ind}(\det v').
```

To justify the invariance used here, let $`R=\widehat{\mathcal O}_E`$. Since $`E`$ is a CM number field containing a primitive $`5040`$th root of unity, the [adelicity of the integral finite adeles](grh_is_adelic_ohat.md) gives a compact open subring $`R`$ with $`\overline R=R`$. For the unit $`u=\det v`$, put $`H=R\cap uR`$. Both $`R`$ and $`uR`$ are finite unions of cosets of the compact open subgroup $`H`$. Each coset has the same positive finite additive Haar measure, so the reciprocal Haar scaling factor is $`\mathrm{ind}(u)=[R:H]/[uR:H]`$. Conjugation carries $`R`$ onto itself, $`uR`$ onto $`\bar uR`$, and $`H`$ onto $`R\cap\bar uR`$. It therefore preserves both coset counts, giving $`\mathrm{ind}(\bar u)=\mathrm{ind}(u)`$. Squaring the bound on $`x`$ gives

```math
x^2\le \mathrm{ind}(\det v)^2\,|N_{E/\mathbb Q}(D_{ab})|^2\,\mathrm{ind}(\det v')^2.
```

For each infinite place $`w`$, write $`A_w=\Phi_w(a)`$, $`B_w=\Phi_w(b)`$, and $`Q_w=\Phi_w(Q)`$. Let $`C_w=[A_w\ B_w]`$ be the matrix with columns indexed by the disjoint union of two copies of $`\sigma`$. The matrix $`C_w^*Q_wC_w`$ is Hermitian positive semidefinite, because its quadratic form on any vector $`z`$ is $`(C_wz)^*Q_w(C_wz)\ge 0`$. Its block decomposition is

```math
C_w^*Q_wC_w=
\begin{pmatrix}
A_w^*Q_wA_w & A_w^*Q_wB_w\\
B_w^*Q_wA_w & B_w^*Q_wB_w
\end{pmatrix}.
```

Applying the [determinantal Cauchy–Schwarz inequality](grh_norm_det_sq_le_of_pos_semidef.md) to this matrix bounds the square of the absolute determinant of the upper-right block by the product of the absolute determinants of the two diagonal blocks. Since $`\Phi_w`$ commutes with conjugate transpose and with determinants, this gives

```math
|\Phi_w(D_{ab})|^2\le |\Phi_w(D_{aa})|\,|\Phi_w(D_{bb})|.
```

Both sides are nonnegative, so we may square the inequality and multiply it over the infinite places. The product formula for the absolute norm expresses the absolute rational norm of any $`d\in E`$ as $`\prod_w|\Phi_w(d)|^2`$. Consequently,

```math
|N_{E/\mathbb Q}(D_{ab})|^2
=\prod_w|\Phi_w(D_{ab})|^4
\le \left(\prod_w|\Phi_w(D_{aa})|^2\right)\left(\prod_w|\Phi_w(D_{bb})|^2\right)
=|N_{E/\mathbb Q}(D_{aa})|\,|N_{E/\mathbb Q}(D_{bb})|.
```

Substitute this estimate into the squared bound on $`x`$, using the nonnegativity of the two squared index factors.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L45-L55)

```lean
/-- Liouville inequality for Gram determinants: let Q be totally positive definite, det(aᴴQb) ≠
0, v, v' invertible finite adelic. If x ≥ 0 and x ≤ [det(vᴴaᴴQbv')], then x² ≤ [det v]²·|N
det(aᴴQa)|·|N det(bᴴQb)|·[det v']², N the norm to ℚ, [·] = `genIndex`. -/
lemma liouville_gram [Fintype σ] [Fintype τ] [StablyUnram E] {Q : Matrix τ τ E} (hQ : ∀ w,
    (Q.map (Φ w)).PosDef) (a b : Matrix τ σ E) (v v' : GL σ (𝔸f E)) (h : (aᴴ * Q * b).det ≠ 0) {x}
    (hx : 0 ≤ x) (i : let δ := (vᴴ * (finAdeleMat (aᴴ * Q * b) * v'.1)).det; IsUnit δ → x ≤
    genIndex δ) : x ^ 2 ≤ genIndex v.1.det ^ 2 * (|↑(Algebra.norm ℚ (aᴴ * Q * a).det)| *
  |↑(Algebra.norm ℚ (bᴴ * Q * b).det)| * genIndex v'.1.det ^ 2) := by
  grw [i] <;> simp [*, ← RingHom.mapMatrix_apply, ← RingHom.map_det,
    abs_norm_eq_prod_norm_sq, mul_pow, ← Finset.prod_pow, ← Finset.prod_mul_distrib]
  gcongr
  simpa [map_conjTranspose, RingHom.map_det, ← mul_pow, sq_le_sq] using
    norm_det_sq_le_of_posSemidef ((fromBlocks_toBlocks
    _).substr ((hQ _).posSemidef.conjTranspose_mul_mul_same ((a.fromCols b).map _)))
```

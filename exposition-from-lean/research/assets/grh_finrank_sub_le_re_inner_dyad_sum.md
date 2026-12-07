---
type: lemma
title: "Dimension bound from an approximate isometry and a subspace error condition"
status: draft
source:
  kind: note
depends_on: [grh_inner_dyad_sum]
uses_definitions: [grh_dyad_sum]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "finrank_sub_le_re_inner_dyadSum"
  module: "New.Heights.OneDeterminant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Heights/OneDeterminant.lean"
  lines: "67-82"
  statement_hash: "369d982dd00c"
  proof_hash: "890206185627"
---

## Statement

Let $`n`$ and $`m`$ be finite index sets, let $`H`$ be a finite-dimensional complex inner product space, and let $`b=(b_t)_{t\in m}`$ be an orthonormal basis of $`H`$. Put $`E=\mathbb C^n`$ with its Euclidean inner product, and write $`e_x`$ for its standard coordinate vectors. Inner products are conjugate-linear in the first variable.

For any finite family $`v=(v_i)_{i\in I}`$ in $`H`$, recall the [dyadic sum](../definitions/grh_dyad_sum.md)
```math
\mathsf D_b(v)=\sum_{i\in I}\bigl(\langle v_i,b_t\rangle\bigr)_{t\in m}\otimes_{\mathbb C}v_i
\in\mathbb C^m\otimes_{\mathbb C}H,
```
where the tensor product carries its induced inner product. Let $`P:E\to H`$ and $`R:H\to H`$ be complex-linear maps, let $`U\subseteq E`$ and $`A\subseteq H`$ be complex-linear subspaces, and let $`\varepsilon\in\mathbb R`$. Suppose that
```math
\sum_{x\in n}\|(P^*P-I_E)e_x\|\le\varepsilon
```
and that, for every $`v\in U`$,
```math
Pv-R(Pv)\in A.
```
Let $`(a_j)_{1\le j\le\dim_{\mathbb C}A}`$ be a fixed orthonormal basis of $`A`$, with its vectors regarded as elements of $`H`$. Then
```math
\dim_{\mathbb C}U-\varepsilon-\sum_{x\in n}\|R(Pe_x)\|^2
\le
\mathrm{Re}\left\langle \mathsf D_b((Pe_x)_{x\in n}),\mathsf D_b((a_j)_j)\right\rangle.
```
The dimension in this inequality is viewed as a real number, so both subtractions are ordinary real subtraction. Empty index sets and zero-dimensional subspaces are included.

## Proof

Write $`Q`$ for the orthogonal projection of $`E`$ onto $`U`$, and $`\Pi_A`$ and $`\Pi_{A^\perp}`$ for the orthogonal projections in $`H`$. Choose an orthonormal basis $`(u_j)_{j=1}^d`$ of $`U`$, where $`d=\dim_{\mathbb C}U`$, and regard its vectors as elements of $`E`$.

First we bound the energy of $`P`$ on $`U`$ from below. Set $`L=I_E-P^*P`$. The trace of $`QL`$ can be computed in an orthonormal basis of $`E`$ extending $`(u_j)`$. For a basis vector in $`U^\perp`$, its inner product with its image under $`QL`$ is zero; for $`u_j`$, self-adjointness of $`Q`$ gives $`\langle u_j,QLu_j\rangle=\langle u_j,Lu_j\rangle`$. Consequently, by the adjoint identity,
```math
\mathrm{Re}\mathrm{tr}(QL)
=\sum_{j=1}^d\mathrm{Re}\langle u_j,Lu_j\rangle
=d-\sum_{j=1}^d\|Pu_j\|^2.
```
Computing the same trace in the coordinate basis gives
```math
\begin{aligned}
d-\sum_{j=1}^d\|Pu_j\|^2
&=\sum_{x\in n}\mathrm{Re}\langle e_x,QLe_x\rangle\\
&\le\sum_{x\in n}\|QLe_x\|\\
&\le\sum_{x\in n}\|Le_x\|\\
&=\sum_{x\in n}\|(P^*P-I_E)e_x\|\le\varepsilon.
\end{aligned}
```
Here the first inequality is the inner-product bound with unit vector $`e_x`$, and the second is contraction of orthogonal projection. Thus
```math
d-\varepsilon\le\sum_{j=1}^d\|Pu_j\|^2.
```

For any complex-linear map $`T:H\to H`$, we next establish
```math
\sum_{j=1}^d\|TPu_j\|^2\le\sum_{x\in n}\|TPe_x\|^2.
```
Put $`S=TP`$. Parseval's identity in the basis $`b`$, the adjoint identity, and Bessel's inequality for the orthonormal family $`(u_j)`$ give
```math
\begin{aligned}
\sum_j\|Su_j\|^2
&=\sum_{t\in m}\sum_j|\langle u_j,S^*b_t\rangle|^2\\
&\le\sum_{t\in m}\|S^*b_t\|^2\\
&=\sum_{t\in m}\sum_{x\in n}|\langle e_x,S^*b_t\rangle|^2\\
&=\sum_{x\in n}\|Se_x\|^2.
\end{aligned}
```

The subspace hypothesis implies
```math
\Pi_{A^\perp}Pu_j=\Pi_{A^\perp}RPu_j,
```
since projection onto $`A^\perp`$ annihilates $`A`$. Orthogonal decomposition and contraction therefore yield
```math
\|Pu_j\|^2
=\|\Pi_A Pu_j\|^2+\|\Pi_{A^\perp}RPu_j\|^2
\le\|\Pi_A Pu_j\|^2+\|RPu_j\|^2.
```
Summing and applying the preceding energy comparison with $`T=\Pi_A`$ and $`T=R`$, we obtain
```math
d-\varepsilon
\le\sum_{x\in n}\|\Pi_A Pe_x\|^2+\sum_{x\in n}\|RPe_x\|^2.
```

Finally, the [inner product formula for dyadic sums](grh_inner_dyad_sum.md) and Parseval's identity in $`A`$ show that
```math
\begin{aligned}
\mathrm{Re}\langle \mathsf D_b((Pe_x)_x),\mathsf D_b((a_j)_j)\rangle
&=\sum_{x\in n}\sum_j|\langle a_j,Pe_x\rangle|^2\\
&=\sum_{x\in n}\|\Pi_A Pe_x\|^2.
\end{aligned}
```
Indeed, $`Pe_x-\Pi_A Pe_x`$ is orthogonal to every $`a_j`$, so the inner products in the middle expression are precisely the coordinates of $`\Pi_A Pe_x`$. Substituting this identity into the last inequality and subtracting the $`R`$-energy proves the assertion. All sums and arguments remain valid when the relevant spaces or index sets are empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Heights/OneDeterminant.lean#L67-L82)

```lean
lemma finrank_sub_le_re_inner_dyadSum [FiniteDimensional ℂ H] (P : EuclideanSpace ℂ n →ₗ[ℂ] H) (R :
  End ℂ H) (U A : Submodule ℂ _) {ε} (k : ∑ x, ‖(P.adjoint ∘ₗ P - 1) (.single x 1)‖ ≤ ε)
  (h : ∀ v ∈ U, P v - R (P v) ∈ A) : finrank ℂ U - ε - ∑ x, ‖R (P (.single x 1))‖ ^ 2 ≤
  re ⟪dyadSum b (P <| .single · 1), dyadSum b (stdOrthonormalBasis ℂ A ·)⟫_ℂ := by
  obtain u := stdOrthonormalBasis ℂ U, congrArg re (trace_comp_comm' U.subtype
    (U.orthogonalProjectionOnto ∘ₗ (1 - P.adjoint ∘ₗ P))),
    ((stdOrthonormalBasis ℂ A).sum_sq_norm_inner_right <| orthogonalProjectionOnto _ ·)
  have B (T : End ℂ H) : ∑ i, ‖T (P (basisFun n ℂ i))‖ ^ 2 ≥ ∑ j, ‖T (P (u j))‖ ^ 2
  simp_rw [← b.sum_sq_norm_inner_left, ← adjoint_inner_right, @sum_comm m, sum_sq_norm_inner_right]
  grw [Orthonormal.sum_inner_products_le]; exact u.orthonormal
  simp_all [trace_eq_sum_inner _ (basisFun ..), trace_eq_sum_inner _ u, ← ofReal_pow, norm_sub_rev,
    norm_coe, inner_sub_right, inner_single_left, adjoint_inner_right, -map_sub, sub_eq_iff_eq_add']
  grw (transparency := .all) [re_le_norm, PiLp.norm_apply_le, norm_starProjection_apply_le, ← B,
    ← B A.starProjection, ← sum_add_distrib, ← Aᗮ.norm_starProjection_apply_le (R _)]
  gcongr
  erw [← Aᗮ.starProjection.sub_mem_ker_iff.1 (by aesop), ← norm_sq_eq_add_norm_sq_projection]
```

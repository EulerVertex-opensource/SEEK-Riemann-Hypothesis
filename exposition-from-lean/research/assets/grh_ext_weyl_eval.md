---
type: lemma
title: "Weyl evaluations with nonzero determinant product determine linear maps"
status: draft
source:
  kind: note
depends_on: [grh_is_std_tableau_set_epsilon]
uses_definitions: [grh_det_pow_2, grh_weyl_eval, grh_weyl_index_fam, grh_std_tableau, grh_nabla_basis, grh_is_std_tableau_set, grh_tableau_poly]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "PolyRep.ext_weylEval"
  module: "Lib.GLn.SchurModule.Gram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Gram.lean"
  lines: "32-38"
  statement_hash: "15880d81d0fa"
  proof_hash: "9bb6acd79f0b"
---

## Statement

Let $`R`$ be an integral domain, let $`\Phi`$ be a finite set, and let $`n_\tau`$ be a finite set for each $`\tau\in\Phi`$. Let $`\kappa\colon\Phi\times\mathbb N\to\mathbb N`$, where $`\mathbb N`$ starts at zero. Put $`r_\tau=|n_\tau|`$ and $`J=(\coprod_{\tau\in\Phi}n_\tau)\times\mathbb N`$. Let $`I_{n,\kappa}`$ be the finite set of [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md) $`i=(i_\tau)_{\tau\in\Phi}`$, where $`i_\tau`$ belongs to the set $`\mathcal T^{\mathrm{std}}(n_\tau,r_\tau,\kappa_\tau)`$ of [chosen standard tableaux](../definitions/grh_std_tableau.md). A filling in this set assigns an ordered $`h`$-tuple of rows in $`n_\tau`$ to each of the $`\kappa(\tau,h)`$ columns of height $`0\le h< r_\tau`$.

For $`i\in I_{n,\kappa}`$, let $`b_i=b_i^{R,n,\kappa}\in R[X_j\mid j\in J]`$ be the [blockwise product](../definitions/grh_nabla_basis.md) over all blocks and all columns of $`i`$ of the corresponding minors. For a column of height $`h`$, use its ordered row tuple in the corresponding block and the variable columns $`0,\ldots,h-1`$. For an array $`y\colon J\to R`$, let $`b^{n,\kappa}(y)=(b_i(y))_{i\in I_{n,\kappa}}\in R^{I_{n,\kappa}}`$ be the [Weyl evaluation vector](../definitions/grh_weyl_eval.md). For $`e\colon\Phi\to\mathbb N`$, let $`\Delta_n^{e}`$ be the [product of powers of block determinants](../definitions/grh_det_pow_2.md),

```math
\Delta_n^{e}=\prod_{\tau\in\Phi}\det\bigl(X_{((\tau,\rho_\tau(a)),c)}\bigr)_{0\le a,c< r_\tau}^{\,e(\tau)},
```

where $`\rho_\tau\colon\{0,\ldots,r_\tau-1\}\to n_\tau`$ is a fixed enumeration of $`n_\tau`$, chosen once and for all. Empty determinants and empty products are $`1`$.

Let $`M`$ be a free $`R`$-module, let $`L,L'\colon R^{I_{n,\kappa}}\to M`$ be $`R`$-linear, and let $`s\subseteq R`$. Suppose that for every array $`y\colon J\to R`$ with all entries in $`s`$, the condition $`\Delta_n^{e}(y)\ne 0`$ implies $`L(b^{n,\kappa}(y))=L'(b^{n,\kappa}(y))`$. If $`s`$ is infinite, then $`L=L'`$.

## Proof

The proof has three steps: the chosen tableau sets are genuine [standard tableau sets](../definitions/grh_is_std_tableau_set.md), so the $`b_i`$ are linearly independent; multiplying by $`\Delta_n^e`$ preserves this; and a polynomial vanishing on $`s^J`$ is zero.

**Claim ([standard tableau sets](../definitions/grh_is_std_tableau_set.md) exist).** For every finite set $`m`$, every $`N\in\mathbb N`$ and every $`k\colon\mathbb N\to\mathbb N`$ there is a [standard tableau set](../definitions/grh_is_std_tableau_set.md) for $`(m,N,k)`$. Hence the set of [chosen standard tableaux](../definitions/grh_std_tableau.md) $`\mathcal T^{\mathrm{std}}(m,N,k)`$ is a standard tableau set.

*Proof of the claim.* Because $`m`$ is a finite set, $`N\in\mathbb N`$, and $`k\colon\mathbb N\to\mathbb N`$, the theorem that [the chosen standard tableaux form a standard tableau set](grh_is_std_tableau_set_epsilon.md) applies directly to $`(m,N,k)`$ and shows that $`\mathcal T^{\mathrm{std}}(m,N,k)`$ is a standard tableau set (in particular, one exists). That proof explicitly covers both the taller-column case and the case with no positive-height columns (such as $`N\le 1`$, or $`|m|=0`$ once taller columns are excluded), where the unique empty filling gives minor product $`1`$, weight monomial $`1`$, and diagram weight identically zero.

**Linear independence.** By the claim, for each $`\tau`$ the [tableau polynomials](../definitions/grh_tableau_poly.md) of the chosen set at $`\tau`$ are linearly independent over $`R`$ in the polynomial ring $`R[Y_\tau]`$ of the variables of block $`\tau`$. The ring $`R[X_j\mid j\in J]`$ is the tensor product over $`R`$ of the free modules $`R[Y_\tau]`$. Since free modules are flat, a tensor product of linearly independent families in free modules is linearly independent. Hence the family $`(b_i)_{i\in I_{n,\kappa}}`$ is linearly independent over $`R`$. As $`R`$ is a domain, so is the polynomial ring, and $`\Delta_n^e\ne0`$, since each block determinant contains the diagonal monomial with coefficient $`1`$. Multiplication by $`\Delta_n^e`$ is therefore injective, and $`(b_i\Delta_n^e)_i`$ is linearly independent.

**Conclusion.** Since $`M`$ is free, it suffices to show $`\varphi\circ L=\varphi\circ L'`$ for every $`R`$-linear $`\varphi\colon M\to R`$. Fix $`\varphi`$, put $`c_i=\varphi(L(\delta_i))-\varphi(L'(\delta_i))`$ with $`\delta_i`$ the unit vectors, and let

```math
F=\sum_{i\in I_{n,\kappa}}c_i\,b_i\,\Delta_n^e .
```

For an array $`y`$ with entries in $`s`$, either $`\Delta_n^e(y)=0`$, and then $`F(y)=0`$; or $`\Delta_n^e(y)\ne0`$, and then $`F(y)=\Delta_n^e(y)\bigl(\varphi L(b^{n,\kappa}(y))-\varphi L'(b^{n,\kappa}(y))\bigr)=0`$ by hypothesis, because $`b^{n,\kappa}(y)=\sum_ib_i(y)\delta_i`$. Thus $`F`$ vanishes on $`s^J`$. Since $`F`$ involves finitely many variables, $`s`$ is infinite and $`R`$ is a domain, $`F=0`$. Linear independence gives $`c_i=0`$ for all $`i`$, so $`\varphi\circ L=\varphi\circ L'`$, and therefore $`L=L'`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L32-L38)

```lean
/-- Over an infinite domain R, two linear maps L, L' from coordinate vectors of weight κ to a
free module are equal if D(y)L(ev_y) = D(y)L'(ev_y) for all arrays y, where D = ∏_τ
det_τ^{e_τ}. -/
lemma ext_weylEval [IsDomain R] {M} [AddCommGroup M] [Module R M] [Free R M] {L L' : _ →ₗ[R] M} {s}
  e (h : ∀ y ∈ Set.univ.pi fun _ ↦ s, eval y (detPow R n e) ≠ 0 → L (weylEval n κ y) =
  L' (weylEval n κ y)) (hs : s.Infinite := by exact Set.infinite_univ) : L = L' := by
  ext i; exact eval_apply_injective R (LinearMap.ext fun φ ↦
    (linearIndependent_nablaBasis_mul_detPow e).eq_coords_of_eq
    (funext_set _ (by tauto) fun y k ↦ by simpa [← mul_assoc, ← sum_mul, mul_comm _ (φ _),
    imp_iff_or_not] using (congrArg φ <| pi_eq_sum_univ' (weylEval n κ y) ▸ h y k · :)) i)
```

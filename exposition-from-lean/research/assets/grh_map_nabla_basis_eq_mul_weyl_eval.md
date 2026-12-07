---
type: lemma
title: "Factorization of a linear form on a tableau minor product at a row permutation"
status: draft
source:
  kind: note
depends_on: [grh_sum_tableau_weight_le]
uses_definitions: [grh_nabla_basis, grh_diagram_weight, grh_rank_at, grh_tableau_weight, grh_weyl_kernel, grh_perm_array, grh_weyl_eval, grh_weyl_index_fam, grh_std_tableau, grh_highest_poly]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "map_nablaBasis_eq_mul_weylEval"
  module: "Lib.GLn.SchurModule.Hook"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Hook.lean"
  lines: "65-75"
  statement_hash: "8efb93577ba3"
  proof_hash: "04bb706cb016"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, and for each $`\tau\in\Phi`$ let $`n_\tau`$ be a finite row set of cardinality $`N_\tau`$. Let $`\kappa_\tau\colon\mathbb N\to\mathbb N`$ be given for each $`\tau`$. Choose bijections $`e_\tau\colon n_\tau\to\{0,\ldots,N_\tau-1\}`$ and a family $`i\in I_{n,\kappa}`$ of [chosen standard tableaux](../definitions/grh_weyl_index_fam.md). Thus $`i_\tau`$ belongs to the set $`\mathcal T^{\mathrm{std}}(n_\tau,N_\tau,\kappa_\tau)`$ of [chosen standard tableaux](../definitions/grh_std_tableau.md), and $`i_\tau(h,j,s)\in n_\tau`$ is its entry for $`0\le h< N_\tau`$, $`0\le j<\kappa_\tau(h)`$, and $`0\le s< h`$.

Let $`P=R[X_{(\tau,a),r}\mid \tau\in\Phi,\ a\in n_\tau,\ r\in\mathbb N]`$. Let $`b_i=b_i^{R,n,\kappa}`$ be the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md), the product over all $`(\tau,h,j)`$ in the indicated ranges of the determinants with entries $`X_{(\tau,i_\tau(h,j,s)),r}`$ for $`0\le s,r< h`$. Let $`\delta_e`$ be the [indicator array](../definitions/grh_perm_array.md) with entry $`(\delta_e)_{(\tau,a),r}=1_R`$ if $`e_\tau(a)=r`$ and $`0_R`$ otherwise. Write $`f^+_{\kappa,N}`$ for the [highest polynomial](../definitions/grh_highest_poly.md), the product over $`\tau`$ and $`0\le h< N_\tau`$ of the leading principal $`h\times h`$ minors in block $`\tau`$, each raised to $`\kappa_\tau(h)`$, and $`f^+_\kappa(\delta_e^{\mathsf T}X)`$ for the [Weyl kernel](../definitions/grh_weyl_kernel.md) obtained from it by the blockwise substitution $`\delta_e^{\mathsf T}X`$, using the first $`N_\tau`$ columns of $`\delta_e`$ in block $`\tau`$. The determinant of a $`0\times0`$ matrix is $`1`$.

Let $`\lambda_{N,\kappa}`$ be the [diagram weight](../definitions/grh_diagram_weight.md) and $`\mathrm{wt}_i`$ the [tableau weight](../definitions/grh_tableau_weight.md):

```math
\lambda_{N,\kappa}(\tau,r)=\sum_{r< h< N_\tau}\kappa_\tau(h),\qquad
\mathrm{wt}_i(\tau,a)=\sum_{0\le h< N_\tau}\sum_{0\le j<\kappa_\tau(h)}\#\{s:0\le s< h,\ i_\tau(h,j,s)=a\}.
```

Let $`\varphi\colon P\to R`$ be $`R`$-linear. Assume that if $`\varphi(b_i)\ne0`$, then $`\lambda_{N,\kappa}(\tau,e_\tau(a))\le \mathrm{wt}_i(\tau,a)`$ for every $`\tau\in\Phi`$ and $`a\in n_\tau`$. Then

```math
\varphi(b_i)=\varphi\bigl(f^+_\kappa(\delta_e^{\mathsf T}X)\bigr)\,b_i(\delta_e).
```

## Proof

First suppose that $`e_\tau(i_\tau(h,j,s))< h`$ for every tableau entry. For each $`(\tau,h,j)`$, define an $`h\times h`$ matrix $`D_{\tau,h,j}`$ over $`R`$ by setting its $`(s,u)`$ entry to $`1_R`$ when $`e_\tau(i_\tau(h,j,s))=u`$ and to $`0_R`$ otherwise. Define the $`h\times h`$ matrix $`L_{\tau,h}`$ over $`P`$ by

```math
(L_{\tau,h})_{u,r}=X_{(\tau,e_\tau^{-1}(u)),r}\qquad(0\le u,r< h).
```

The blockwise substitution $`\delta_e^{\mathsf T}X`$ sends the variable in row $`u`$ and column $`r`$ to $`\sum_{a\in n_\tau}(\delta_e)_{(\tau,a),u}X_{(\tau,a),r}`$. The bijection $`e_\tau`$ singles out $`a=e_\tau^{-1}(u)`$, so $`L_{\tau,h}`$ is the leading minor matrix after substitution. View the entries of $`D_{\tau,h,j}`$ as constant polynomials. In the $`(s,r)`$ entry of $`D_{\tau,h,j}L_{\tau,h}`$, the only index $`u`$ selected by the indicator is $`u=e_\tau(i_\tau(h,j,s))`$. This index lies in the summation range by the case assumption. The entry is therefore $`X_{(\tau,i_\tau(h,j,s)),r}`$, so this matrix is the tableau minor matrix for $`(\tau,h,j)`$.

By multiplicativity of the determinant, the determinant of this tableau minor matrix is the product of the constant polynomial with value $`\det D_{\tau,h,j}`$ and $`\det L_{\tau,h}`$. Evaluating the tableau minor matrix at $`\delta_e`$ gives $`D_{\tau,h,j}`$, so the product of the scalar determinants is $`b_i(\delta_e)`$. Each $`\det L_{\tau,h}`$ occurs once for each $`j<\kappa_\tau(h)`$, so their product is $`f^+_\kappa(\delta_e^{\mathsf T}X)`$. Thus in $`P`$,

```math
b_i=b_i(\delta_e)\,f^+_\kappa(\delta_e^{\mathsf T}X),
```

where multiplication by $`b_i(\delta_e)`$ is scalar multiplication. Apply $`R`$-linearity and commute the two factors in $`R`$ to obtain the claimed identity.

Now suppose there is an entry $`i_\tau(k,j,s)`$ with $`e_\tau(i_\tau(k,j,s))\ge k`$. In the evaluation at $`\delta_e`$ of the minor for $`(\tau,k,j)`$, every entry in row $`s`$ vanishes, since its column index is strictly less than $`k`$. That determinant is zero, hence $`b_i(\delta_e)=0`$.

Suppose for contradiction that $`\varphi(b_i)\ne0`$. Let $`A=\{a\in n_\tau:e_\tau(a)< k\}`$. The bijection $`e_\tau`$ identifies $`A`$ with the numbers from $`0`$ to $`k-1`$, so $`|A|=k`$. Summing the assumed row weight inequalities over $`A`$ gives

```math
\sum_{0\le u<|A|}\lambda_{N,\kappa}(\tau,u)=\sum_{a\in A}\lambda_{N,\kappa}(\tau,e_\tau(a))\le\sum_{a\in A}\mathrm{wt}_i(\tau,a).
```

The equality case of the [tableau weight bound](grh_sum_tableau_weight_le.md) states that this inequality forces every entry in a column of height at most $`|A|`$ to belong to $`A`$. Applying it at height $`k=|A|`$ gives $`i_\tau(k,j,s)\in A`$, contrary to the choice of that entry. Hence $`\varphi(b_i)=0`$. Both sides of the claimed identity are zero in this case.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Hook.lean#L65-L75)

```lean
/-- Let w be the permutation matrix of the row numbering e, φ a linear form, b_i a basis
product. If φ(b_i) ≠ 0 forces b_i to have degree ≥ λ_τ(e a) in every row (τ,a), then φ(b_i)
= φ(f_λ(wᵀx))·b_i(w), f_λ = `highestPoly`. -/
lemma map_nablaBasis_eq_mul_weylEval (φ : _ →ₗ[R] R) (h : φ (nablaBasis R n κ i) ≠ 0 → ∀ τ a,
  diagramWeight (rankAt n) κ (τ, e τ a) ≤ tableauWeight i τ a) : φ (nablaBasis R n κ i) =
  φ (weylKernel n κ (permArray e)) * weylEval n κ (permArray e) i := by
  by_cases! p : ∀ τ h j s, e τ ((i τ).1 h j s) < h; rw [mul_comm, ← smul_eq_mul, ← map_smul]
  simp [nablaBasis, ← C_mul', ← prod_mul_distrib, ← det_mul, -prod_const]; congr!; ext
  rw [mul_apply, sum_eq_ite ⟨_, p ..⟩] <;> aesop
  choose τ k j s p using p; convert (mul_zero _).symm; by_contra
  simpa [p.not_gt] using (sum_tableauWeight_le i τ ((Iio k).map (e τ).symm)).2 (by
    grw [← h ‹_›]; simp [← Nat.Iio_eq_range, ← Fin.map_valEmbedding_Iio]) _ j s
  simp [nablaBasis]; repeat apply prod_eq_zero (mem_univ ‹_›)
  grind only [det_eq_zero_of_row_eq_zero s, of_apply]
```

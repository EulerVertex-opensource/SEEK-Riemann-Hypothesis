---
type: lemma
title: "The hyperplane count identity for partial Hecke operators"
status: draft
source:
  kind: note
depends_on: [grh_has_finite_cosets_partial_cosets, grh_mul_mem_partial_cosets_iff]
uses_definitions: [lib_pro_p_iwahori_gln, lib_spherical_hecke_operators_gln, grh_partial_hecke, grh_partial_cosets, grh_residue_or_zero]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "partialHecke_hyperplane_count"
  module: "Lib.LocalGL.Iwahori.HeckeCounts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Iwahori/HeckeCounts.lean"
  lines: "115-152"
  statement_hash: "f3efd4815ce9"
  proof_hash: "709aefbde2fd"
---

## Statement

Let $`E`$ be a number field and $`w`$ a finite place of $`E`$. Write $`F=E_w`$, let $`\mathcal O`$ be its valuation ring with maximal ideal $`\mathfrak m`$, and let $`k_w=\mathcal O/\mathfrak m`$ be the residue field and $`q=|k_w|`$. Let $`V`$ be a complex vector space, let $`N\in\mathbb N`$, and put $`G=\mathrm{GL}_N(F)`$ and $`K_w=\mathrm{GL}_N(\mathcal O)`$, with matrix indices $`0,\ldots,N-1`$. Let $`\rho`$ be a complex representation of $`G`$ on $`V`$. Fix $`\varpi\in F^\times`$ with $`v(\varpi)=\exp(-1)`$ for the multiplicative valuation $`v`$, so that $`\varpi`$ is a uniformizer.

For $`s,d\in\mathbb N`$, let the [partial Hecke locus](../definitions/grh_partial_cosets.md) $`P^s_d`$ be the set of $`g\in G`$ such that $`g`$ and $`\varpi g^{-1}`$ have integral entries, $`v(\det g)=\exp(-d)`$, and every column of $`g^{-1}`$ with index less than $`s`$ has integral entries. Define the [partial Hecke operator](../definitions/grh_partial_hecke.md) $`T^s_d\in\mathrm{End}_{\mathbb C}(V)`$ by summing $`\rho(g)`$ over the chosen representatives $`g`$ of the cosets $`gK_w`$ lying in $`P^s_d`$. The underlying finite-sum convention assigns zero if infinitely many summands are nonzero. Here only finitely many cosets contribute, by the [finite coset support of the partial-coset indicator](grh_has_finite_cosets_partial_cosets.md).

Let $`x\in V`$ satisfy $`\rho(k)x=x`$ for every $`k\in K_w`$, and let $`r\in\{0,\ldots,N-1\}`$. Write $`b`$ for the diagonal matrix with entry $`\varpi`$ at index $`r`$ and entry $`1`$ elsewhere. Let $`W`$ be a complex vector space and $`\psi\colon V\to W`$ a complex-linear map. Let $`I(1)`$ be the pro-$`p`$ [Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md), the subgroup of $`K_w`$ whose reductions modulo $`\mathfrak m`$ are upper triangular with diagonal entries all equal to $`1`$. Assume that for every $`k\in G`$ such that $`k_{i\ell}=0`$ whenever $`i\ne r`$ and $`\ell\ne i`$, if $`k^{-1}\in I(1)`$, then $`\psi(\rho(k^{-1})z)=\psi(z)`$ for every $`z\in V`$. Then for every $`j\in\mathbb N`$,

```math
q^{N-1-r}\,\psi\bigl(\rho(b)T^{r+1}_j x\bigr)
=\psi\bigl(q^j(T^r_{j+1}x-T^{r+1}_{j+1}x)\bigr).
```

The powers of $`q`$ act as complex scalars. The index $`r`$ is viewed as a natural number in the operator parameters and in the exponent.

## Proof

Fix $`j\in\mathbb N`$. For an integral matrix $`h`$, write $`\bar h`$ for its entrywise reduction in $`k_w`$. We first show that for every $`h\in G`$,

```math
b^{-1}h\in P^{r+1}_j
\quad\Longleftrightarrow\quad
h\in P^r_{j+1}\ \text{and row }r\text{ of }\bar h\text{ is zero}.
\qquad\text{(1)}
```

Left multiplication by $`b^{-1}`$ divides row $`r`$ by $`\varpi`$. Thus $`b^{-1}h`$ is integral exactly when $`h`$ is integral and row $`r`$ has all its entries in $`\varpi\mathcal O=\mathfrak m`$. The determinant valuation is multiplied by $`v(\varpi)^{-1}=\exp(1)`$, so the determinant condition at $`j`$ for $`b^{-1}h`$ is the condition at $`j+1`$ for $`h`$. The inverse $`(b^{-1}h)^{-1}=h^{-1}b`$ multiplies column $`r`$ of $`h^{-1}`$ by $`\varpi`$ and leaves the other columns unchanged. In the conditions defining $`P^{r+1}_j`$, the unchanged columns must lie in $`\varpi^{-1}\mathcal O`$ entrywise, with those indexed below $`r`$ required to lie in $`\mathcal O`$. Column $`r`$ of $`h^{-1}b`$ must lie in $`\mathcal O`$, which is equivalent to column $`r`$ of $`h^{-1}`$ lying in $`\varpi^{-1}\mathcal O`$. Together these are exactly the inverse conditions for $`h\in P^r_{j+1}`$.

Consider the finite set

```math
S=\{u\in k_w^N\mid u_i=0\text{ for }i< r,\ u_r=1\}.
```

Its $`N-1-r`$ free coordinates give $`|S|=q^{N-1-r}`$. For each $`u\in S`$, choose integral lifts of $`u_i`$ for $`i>r`$. Let $`n_u`$ be the matrix obtained from the identity by putting those lifts in row $`r`$ at columns $`i>r`$. Its entries are integral, its entries below the diagonal are zero, and its diagonal entries are $`1`$. Lifting a matrix to the pro-Iwahori subgroup therefore realizes this matrix as an element of $`I(1)`$. The reduction of its row $`r`$ is $`u`$. Since $`I(1)`$ is a subgroup, $`n_u^{-1}\in I(1)`$, and the hypothesis on $`\psi`$ applies to $`k=n_u`$.

The right $`K_w`$-invariance of each $`P^s_d`$ follows from the [left parahoric and right integral invariance of partial Hecke cosets](grh_mul_mem_partial_cosets_iff.md). Since $`x`$ is $`K_w`$-fixed, $`\rho(g)x`$ depends only on $`gK_w`$. For a coset $`C\in G/K_w`$, write $`g_C`$ for its chosen representative, and set $`f=\mathbf 1_{P^{r+1}_j}`$. For $`a\in G`$, left multiplication by $`a`$ permutes $`G/K_w`$, and $`g_{aC}`$ and $`ag_C`$ represent the same coset. Reindexing the finite sum gives the identity expressed by the left translation of a Hecke function on a fixed vector in this setting,

```math
\begin{aligned}
\sum_{C\in G/K_w} f(a^{-1}g_C)\rho(g_C)x
&=\sum_{C\in G/K_w} f(g_C)\rho(ag_C)x\\
&=\rho(a)T^{r+1}_j x.
\end{aligned}
```

The support on the left is the translate of the finite support of $`f`$ on $`G/K_w`$. Take $`a=n_u^{-1}b`$ and apply $`\psi`$. The invariance hypothesis makes the resulting value on the right equal to $`\psi(\rho(b)T^{r+1}_j x)`$ for every $`u\in S`$. Summing over $`S`$ and using linearity gives

```math
q^{N-1-r}\,\psi\bigl(\rho(b)T^{r+1}_j x\bigr)
=\psi\left(\sum_{C\in G/K_w} c(g_C)\rho(g_C)x\right),
\qquad
c(g)=\#\{u\in S\mid b^{-1}n_u g\in P^{r+1}_j\}.
\qquad\text{(2)}
```

For the block function $`i\mapsto\max(i+1-r,0)`$ on natural numbers, strict increase of the block value from index $`\ell`$ to index $`i`$ implies $`\ell< i`$. Thus, since the pro-$`p`$ Iwahori subgroup lies in the block parahoric, $`n_u`$ lies in the block parahoric used in the left-invariance part of the [invariance of partial Hecke cosets](grh_mul_mem_partial_cosets_iff.md). In particular, $`n_u g\in P^r_{j+1}`$ if and only if $`g\in P^r_{j+1}`$. By (1), this gives $`c(g)=0`$ for $`g\notin P^r_{j+1}`$.

Suppose now that $`g\in P^r_{j+1}`$ and put $`L=\ker\mathrm{red}_w(g^{\mathsf T})`$, the kernel after reduction, that is, the kernel of $`\bar g^{\mathsf T}\colon k_w^N\to k_w^N`$. Both $`n_u`$ and $`g`$ are integral. By the entrywise reduction of a product of integral matrices, reduction of their product is the product of their reductions, so row $`r`$ of $`\overline{n_u g}`$ is $`u^{\mathsf T}\bar g`$, with $`u`$ viewed as a column vector. Hence that row vanishes exactly when $`u\in L`$. By (1), $`c(g)=|S\cap L|`$.

Put $`A=g^{\mathsf T}`$. Since $`g\in P^r_{j+1}\subseteq K_w\varpi^{(j+1)}K_w`$ and transposing preserves the integrality of $`g`$, the integrality of $`\varpi g^{-1}`$ (as $`(g^{\mathsf T})^{-1}=(g^{-1})^{\mathsf T}`$), and the determinant, $`A`$ also lies in the [basic double coset](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) $`K_w\varpi^{(j+1)}K_w`$; in particular, both $`A`$ and $`\varpi A^{-1}`$ are integral. For $`s\in\{r,r+1\}`$ let $`D_s`$ be diagonal with entry $`1`$ at indices less than $`s`$ and $`0`$ at the other indices. The product $`D_s A^{-1}`$ is integral exactly when the columns of $`g^{-1}`$ indexed below $`s`$ are integral, since its rows indexed below $`s`$ are the transposes of those columns and its other rows are zero. We claim that $`D_s A^{-1}`$ is integral if and only if $`L\subseteq\ker\bar D_s`$. Indeed, if $`D_s A^{-1}`$ is integral, reducing the product of integral matrices $`D_s=(D_s A^{-1})A`$ modulo $`\mathfrak m`$ gives $`\bar D_s=\overline{D_s A^{-1}}\,\bar A`$, so every $`u\in L=\ker\bar A`$ satisfies $`\bar D_s u=0`$, giving $`L\subseteq\ker\bar D_s`$. Conversely, suppose $`L\subseteq\ker\bar D_s`$. Since $`A`$ and $`\varpi A^{-1}`$ are integral and $`A(\varpi A^{-1})=\varpi I_N`$ has all entries in $`\mathfrak m`$, reducing modulo $`\mathfrak m`$ gives $`\bar A\,\overline{\varpi A^{-1}}=\overline{\varpi I_N}=0`$. Hence every column of $`\overline{\varpi A^{-1}}`$ lies in $`L=\ker\bar A\subseteq\ker\bar D_s`$, so $`\bar D_s\,\overline{\varpi A^{-1}}=0`$. Because $`D_s`$ and $`\varpi A^{-1}`$ are integral, $`\overline{D_s(\varpi A^{-1})}=\bar D_s\,\overline{\varpi A^{-1}}=0`$, meaning every entry of $`D_s(\varpi A^{-1})=\varpi D_s A^{-1}`$ lies in $`\mathfrak m=\varpi\mathcal O`$; dividing by $`\varpi`$ shows that $`D_s A^{-1}`$ is integral. Since $`g\in K_w\varpi^{(j+1)}K_w`$ and $`(\bar D_s u)_i`$ equals $`u_i`$ for $`i< s`$ and $`0`$ otherwise, we obtain

```math
g\in P^s_{j+1}
\quad\Longleftrightarrow\quad
u_i=0\text{ for every }u\in L\text{ and every }i< s.
```

Since $`g\in P^r_{j+1}`$, the coordinates below $`r`$ already vanish throughout $`L`$. If $`p\colon L\to k_w`$ is the coordinate functional $`p(u)=u_r`$, then $`S\cap L=p^{-1}(1)`$ and $`g\in P^{r+1}_{j+1}`$ exactly when $`p=0`$. In that case the fiber over $`1`$ is empty. If $`p\ne0`$, it is surjective because its target is one-dimensional. Since $`A\in K_w\varpi^{(j+1)}K_w`$, writing $`A=k_1\varpi^{(j+1)}k_2`$ with $`k_1,k_2\in K_w`$ and reducing modulo $`\mathfrak m`$ gives $`\bar A=\bar k_1\overline{\varpi^{(j+1)}}\bar k_2`$ with $`\bar k_1,\bar k_2\in\mathrm{GL}_N(k_w)`$, hence $`\dim_{k_w} L=\dim_{k_w}\ker\overline{\varpi^{(j+1)}}=j+1`$, so rank-nullity yields $`\dim_{k_w}\ker p=j`$. Translation by any vector in $`p^{-1}(1)`$ identifies that fiber with $`\ker p`$, which has $`q^j`$ elements.

Since $`P^{r+1}_{j+1}\subseteq P^r_{j+1}`$, the counts give, for every $`g\in G`$,

```math
c(g)=q^j\bigl(\mathbf 1_{P^r_{j+1}}(g)-\mathbf 1_{P^{r+1}_{j+1}}(g)\bigr).
```

Substituting this formula into (2) and using the defining coset sums for the two partial Hecke operators yields the claimed identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Iwahori/HeckeCounts.lean#L115-L152)

```lean
/-- Let T^r_j be the Hecke operator of `partialCosets` r j, x fixed by GL_N(𝒪_w), b diagonal with ϖ
at index r (from 0), 1 elsewhere, and ψ linear, invariant under the k⁻¹ ∈ I₁ with k diagonal off row
r. Then q^(N−1−r) ψ(ρ(b)T^(r+1)_j x) = q^j ψ(T^r_(j+1) x − T^(r+1)_(j+1) x). -/
lemma partialHecke_hyperplane_count {W} [AddCommGroup W] [Module ℂ W] {ψ : V →ₗ[ℂ] W} (hψ : ∀ k,
  (∀ i ≠ r, ∀ l ≠ i, k.1 i l = 0) → k⁻¹ ∈ proIwahori → ∀ z, ψ (ρ k⁻¹ z) = ψ z) j :
  (w.q ^ r.rev.1 : ℂ) • ψ (ρ (diagGL (mulSingle r ϖ)) (partialHecke ρ (r + 1) j x)) =
  ψ ((w.q : ℂ) ^ j • (partialHecke ρ r (j + 1) x - partialHecke ρ (r + 1) (j + 1) x)) := by
  have I g : (diagGL (mulSingle r ϖ))⁻¹ * g ∈ partialCosets (r + 1) j ↔ g ∈ partialCosets r (j + 1)
    ∧ g.1.map residueOrZero r = 0 := by simp [partialCosets, basicDoubleCoset, diagGL, apply_ite,
                                          funext_iff, *, field, ← @lt_mul_exp_iff_le (exp 1 * _)]
                                        grind [@exp_le_exp ℤ _ 1 2]
  let S := Fintype.piFinset fun i ↦ ite (r < i) (@univ (ResField w) (.ofFinite _)) {ite (r = i) 1 0}
  choose n m b using fun u : _ → ResField w ↦ exists_proIwahori_coe_eq (of _) (fun i k ↦
    (ite (k ≤ i ∨ i ≠ r) (diagonal 1 i k) (u k).out).2) (by simp_all [le_of_lt, ne_of_gt])
  have A := apply_heckeFun (hasFiniteCosets_partialCosets (j := j) (m := r + 1)) (by simp) hx
  convert ← congr(ψ (∑ u ∈ S, $((A ((n u)⁻¹ * diagGL (mulSingle r ϖ))).2))).symm
  · simp +contextual [S, partialHecke, apply_ite card, prod_ite, card_ResField, filter_lt_eq_Ioi, *,
      eq_comm, tsub_add_eq_tsub_tsub_swap, ← cast_smul_eq_nsmul ℂ, Fintype.card_eq_nat_card]
  simp only [partialHecke, heckeFun, ← End.smul_def, finsum_smul', smul_assoc, ← sum_smul,
    ← finsum_sum_comm, smul_finsum, ← finsum_sub_distrib,
    fun_smul_left hasFiniteCosets_partialCosets, fun_smul_left (A _).1, implies_true]
  congr with g
  by_cases! h : g.out ∉ partialCosets r (j + 1) <;> simp [mul_assoc, mul_mem_partialCosets_iff.1
    (proIwahori_le_blockParahoric (by lia) (m _)), I, h]; grind [partialCosets]
  have M r := v_mul_inv_le_one_iff (z :=
    diagonal (if ·.1 < r then 1 else 0)) (transposeGL_mem_basicDoubleCoset.2 h.1)
  set L := residueKer (transposeGL g.out).1
  simp [IsConcreteLE.le_iff, funext_iff, apply_ite, diagonal_apply] at M
  rw [partialCosets, Set.mem_ofPred_eq, M, filter_congr (q := (· ∈ L)) fun u _ ↦ by
    simp [map_residueOrZero_mul (m u).1.isIntMatrix h.1.1, mul_apply_eq_vecMul, transpose_map, L]
    congr!; ext; simp [residueOrZero_coe, b, apply_ite (IsLocalRing.residue _)]
    split; exacts [show ite _ 1 0 = _ by grind, (u _).out_eq]] at *
  let p := L.dualRestrict (.proj r)
  simp_all [le_iff_lt_or_eq, or_imp, Fin.val_inj]
  split <;> simp; grind
  have F : p ≠ 0 := by simp [*, p, DFunLike.ext_iff]
  erw [← card_subtype, (subtype_card _ fun u ↦ by simp [p]; grind [h.2
    u.2]).symm.trans (card_congr (p.toAddMonoidHom.fiberEquivKerOfSurjective (p.surjective F)
    1)), @natCard_eq_pow_finrank (ResField w) p.ker, card_ResField]
  grind [finrank_residueKer (transposeGL_mem_basicDoubleCoset.2 h.1) ▸
    p.finrank_ker_add_one_of_ne_zero F]
```

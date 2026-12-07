---
type: lemma
title: "Iwasawa–Bruhat decomposition with a pro-Iwahori factor"
status: draft
source:
  kind: note
depends_on: [lib_iwasawa_bruhat_decomposition_gln]
uses_definitions: [lib_pro_p_iwahori_gln]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "exists_iwasawa_bruhat"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "298-313"
  statement_hash: "c6920a2ee635"
  proof_hash: "21c128040f29"
---

## Statement

Let $`n`$ be a finite linearly ordered set, let $`F`$ be a field with a multiplicative valuation $`v\colon F\to\mathbb Z^{\mathrm m 0}`$ (the multiplicative copy of the ordered group $`\mathbb Z`$ with an absorbing least element $`0`$ adjoined), and let $`g\in\mathrm{GL}_n(F)`$. Write $`I(1)`$ for the [pro-Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md), whose elements $`k`$ satisfy $`v(k_{ij})\le 1`$ for all $`i,j\in n`$, $`v(k_{ij})<1`$ whenever $`j< i`$, and $`v(k_{ii}-1)<1`$ for all $`i\in n`$. For a family $`t\colon n\to F^\times`$, let $`\mathrm{diag}(t)`$ be the diagonal matrix with entries $`t_i`$. For a permutation $`\sigma`$ of $`n`$, let $`P_\sigma`$ be the permutation matrix satisfying $`P_\sigma e_i=e_{\sigma(i)}`$.

There exists an upper unitriangular matrix $`u\in\mathrm{GL}_n(F)`$ such that there exist $`t\colon n\to F^\times`$ and $`\sigma\in\mathrm{Perm}(n)`$ with $`(\mathrm{diag}(t)P_\sigma)^{-1}(u^{-1}g)\in I(1)`$. The same $`u`$ also satisfies the implication that if $`g\in I(1)`$, then $`u\in I(1)`$ and $`(u^{-1}g)_{ij}=0`$ for all $`i,j\in n`$ with $`i< j`$.

## Proof

If $`n`$ is empty, then $`\mathrm{GL}_n(F)`$ consists solely of the identity matrix $`1`$, so $`g=1`$. The defining conditions for $`I(1)`$ and for being upper unitriangular hold vacuously, so $`g\in I(1)`$. Taking $`u=1`$, $`t\colon n\to F^\times`$ to be the empty family, and $`\sigma=\mathrm{id}`$ (so $`\mathrm{diag}(t)=P_\sigma=1`$), we have $`(\mathrm{diag}(t)P_\sigma)^{-1}(u^{-1}g)=1\in I(1)`$, $`u\in I(1)`$, and the condition $`(u^{-1}g)_{ij}=0`$ for $`i< j`$ holds vacuously.

Assume now that $`n`$ is nonempty, so $`|n|\ge1`$, and identify $`n`$ with $`\{1,\dots,|n|\}`$ via the unique order isomorphism. Let $`\mathcal O=\{a:v(a)\le1\}`$ and $`\mathfrak p=\{a:v(a)<1\}`$. A matrix $`k`$ lies in $`I(1)`$ exactly when its entries lie in $`\mathcal O`$ and its reduction modulo $`\mathfrak p`$ is upper unitriangular. Such a $`k`$ has $`\det k\in1+\mathfrak p`$, so $`k\in\mathrm{GL}_n(\mathcal O)`$, and $`I(1)`$ is the group of the cited result. Completeness of $`F`$ plays no role there. If $`v`$ is nontrivial, the image of $`F^\times`$ under $`v`$ is a nontrivial subgroup of the multiplicative copy of $`\mathbb Z`$, so $`v`$ is a discrete valuation; since $`|n|\ge1`$, [the Iwasawa–Bruhat decomposition](../library/iwahori_bruhat_decomposition/assets/lib_iwasawa_bruhat_decomposition_gln.md) of $`\mathrm{GL}_n`$ applies. Write $`B`$ for the upper triangular subgroup of $`\mathrm{GL}_n(F)`$, $`T`$ for its diagonal subgroup, $`T(\mathcal O)=T\cap\mathrm{GL}_n(\mathcal O)`$, and $`U`$ for its upper unitriangular subgroup. If $`v`$ is trivial, then $`\mathcal O=F`$, $`\mathfrak p=0`$, $`I=B`$, $`I(1)=U`$, and the decompositions used below are the classical Bruhat decomposition $`\mathrm{GL}_n(F)=\bigsqcup_w BwB`$ over permutation matrices $`w`$ and $`B=TU`$. The cited result differs from the statement only in the bookkeeping below. It fixes no explicit order or sign conventions, and it does not include the refinement for $`g\in I(1)`$, which we prove separately. We treat the two cases $`g\notin I(1)`$ and $`g\in I(1)`$.

**Case $`g\notin I(1)`$.** Only the first assertion has to be shown. By the Bruhat decomposition relative to $`B`$ and the Iwahori subgroup $`I`$, write $`g=bwi`$ with $`b`$ upper triangular, $`w`$ a permutation matrix and $`i\in I`$. By part 3 of the cited result, write $`i=t_2k`$ with $`t_2\in T(\mathcal O)`$ and $`k\in I(1)`$. Write $`b=ut_1`$ with $`u`$ upper unitriangular and $`t_1`$ diagonal. Since $`wt_2w^{-1}`$ is diagonal,
```math
g=u\,\bigl(t_1\,wt_2w^{-1}\bigr)\,w\,k.
```
Writing $`t_1wt_2w^{-1}=\mathrm{diag}(t)`$ and $`w=P_\sigma`$ gives $`(\mathrm{diag}(t)P_\sigma)^{-1}(u^{-1}g)=k\in I(1)`$.

**Case $`g\in I(1)`$.** For each $`i\in n`$, the principal submatrix of $`g`$ on the rows and columns $`\ge i`$ reduces modulo $`\mathfrak p`$ to an upper unitriangular matrix, so its determinant lies in $`1+\mathfrak p`$ and is a unit of $`\mathcal O`$. Since all these trailing principal minors are nonzero, $`g`$ has a decomposition $`g=ul`$ with $`u`$ upper unitriangular and $`l`$ lower triangular. The entries of $`u`$ and $`l`$ are quotients of minors of $`g`$ by these unit minors, so they lie in $`\mathcal O`$. Thus $`u\in I(1)`$. Moreover $`l=u^{-1}g`$ has entries in $`\mathcal O`$, and its reduction is both lower triangular and upper unitriangular, hence the identity, so $`l\in I(1)`$. So the first assertion holds with $`t=1`$ and $`\sigma=\mathrm{id}`$, and $`(u^{-1}g)_{ij}=l_{ij}=0`$ for $`i< j`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L298-L313)

```lean
/-- Iwasawa and Bruhat decompositions at once: every g in GL_n(F) is u·t·σ·k with u upper
unitriangular over F, t diagonal, σ a permutation matrix and k in the pro-p Iwahori
subgroup.

Known result: Iwasawa–Bruhat decomposition of GL_n over a local field; Iwahori factorisation. -/
lemma exists_iwasawa_bruhat (g : GL n F) : ∃ u ∈ unitriangular id F,
  (∃ t σ, (diagGL t * permGL σ)⁻¹ * (u⁻¹ * g) ∈ proIwahori) ∧
  (g ∈ proIwahori → u ∈ proIwahori ∧ ∀ i j, i < j → (u⁻¹ * g) i j = 0) := by
  have ⟨m, u, k, p, h⟩ : ∃ m, g / m ∈ unitriangular id F ∧ (g ∈ proIwahori → m ∈ proIwahori) ∧ ∃ p :
    Perm n, ∀ i ∈ univ, let x := m i (p i)
    x ≠ 0 ∧ (∀ l, v (m i l) < v x ∨ v (m i l) = v x ∧ p i ≤ l) ∧ ∀ r < i, m r (p i) = 0 :=
      univ.induction_on_min ⟨g, by simp⟩ fun a s h ⟨m, u, k, p, _⟩ ↦ by
    have ⟨j, _⟩ := exists_minimal_of_wellFoundedLT _ (univ.exists_max_image (v ∘ m a) ⟨a, by simp⟩)
    use .mk'' (updateCol 1 a fun r ↦ ite (r < a) (-m r j / m a j) (diagonal 1 r a)) ?_ * m,
      div_mul_eq_div_div_swap g .. ▸ div_mem u ?_, (mul_mem ?_ <| k ·), swap (p a) j * p <;>
      simp [← cramer_apply, updateCol_apply, mul_apply, apply_ite v, sum_ite,
      filter_eq', swap_apply_def] <;> grind [v_diag_eq_one_of_mem_proIwahori, div_one, Minimal,
      mem_proIwahori.1 ∘ k, m.det_ne_zero, det_eq_zero_of_row_eq_zero a, le_zero_iff]
  refine ⟨_, u, ⟨(.mk0 _ <| h · (by simp) |>.1), p⁻¹, ?_⟩, (⟨div_mem · (k ‹_›), ?_⟩)⟩ <;> simp
    [← map_inv, mul_assoc] <;> grind [inv_mul_le_one₀, inv_mul_lt_one₀,
    v_diag_eq_one_of_mem_proIwahori, mem_proIwahori]
```

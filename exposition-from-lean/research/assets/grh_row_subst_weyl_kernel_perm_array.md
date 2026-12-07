---
type: lemma
title: "Triangular row substitution on a Weyl kernel at a permutation array"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_row_subst, grh_weyl_kernel, grh_perm_array, grh_diagram_weight, grh_rank_at, grh_borel_mul, grh_highest_poly]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.rowSubst_weylKernel_permArray"
  module: "Lib.GLn.SchurModule.Gram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Gram.lean"
  lines: "73-80"
  statement_hash: "aae9c7d1fa59"
  proof_hash: "ccd667cb632c"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, and for each $`\tau\in\Phi`$ let $`n_\tau`$ be a finite row set of cardinality $`r_\tau`$. Let $`\kappa\colon\Phi\to\mathbb N\to\mathbb N`$. For each $`\tau`$, let $`e_\tau\colon n_\tau\simeq\mathrm{Fin}(r_\tau)`$ be a bijection and let $`g_\tau`$ be an $`n_\tau\times n_\tau`$ matrix over $`R`$. Assume that, for every $`\tau`$, $`g_\tau^{\mathsf T}`$ is block triangular with respect to $`e_\tau`$, that is, $`g_\tau^{\mathsf T}(a,b)=0`$ whenever $`e_\tau(b)< e_\tau(a)`$. Write $`e_\tau(a)`$ also for its natural-number value.

Work in the polynomial ring over $`R`$ with variables $`X_{(\tau,a),j}`$ for $`a\in n_\tau`$ and $`j\in\mathbb N`$. Let $`f\mapsto f(gX)`$ be the [row substitution](../definitions/grh_row_subst.md), the $`R`$-algebra homomorphism sending $`X_{(\tau,b),j}`$ to $`\sum_{a\in n_\tau}g_\tau(b,a)X_{(\tau,a),j}`$. Let $`H=f^+_{\kappa,r}`$ be the [highest polynomial](../definitions/grh_highest_poly.md), the product over $`\tau`$ and $`0\le h< r_\tau`$ of the leading $`h\times h`$ minor of the variable block indexed by $`\tau`$, each raised to $`\kappa(\tau,h)`$. The minor of size zero is $`1`$. For an array $`y`$ on the row and column indices of $`X`$, write $`K(y)=f^+_\kappa(y^{\mathsf T}X)`$ for the [Weyl kernel](../definitions/grh_weyl_kernel.md) obtained by substituting into $`H`$ the block entries $`\sum_{a\in n_\tau}y_{(\tau,a),i}X_{(\tau,a),j}`$ in position $`(i,j)`$, where $`0\le i< r_\tau`$ and $`j\in\mathbb N`$.

Let $`\delta_e`$ be the [indicator array](../definitions/grh_perm_array.md) of $`e`$: $`(\delta_e)_{(\tau,a),j}`$ is $`1`$ if $`e_\tau(a)=j`$ and $`0`$ otherwise. Let $`\lambda_{r,\kappa}(\tau,i)=\sum_{i< h< r_\tau}\kappa(\tau,h)`$ be the [diagram weight](../definitions/grh_diagram_weight.md), with $`h`$ ranging over natural numbers. Then

```math
K(\delta_e)(gX)
= \left(\prod_{\tau\in\Phi}\prod_{a\in n_\tau}g_\tau(a,a)^{\lambda_{r,\kappa}(\tau,e_\tau(a))}\right)K(\delta_e).
```

Empty products and zeroth powers are $`1`$, including $`0^0=1`$.

## Proof

For each $`\tau`$, the factor of $`K(\delta_e)`$ at $`\tau`$ is the product of powers of the leading minors of the matrix $`Z_\tau`$ whose row $`i< r_\tau`$ is the row of variables $`X_{(\tau,e_\tau^{-1}(i)),j}`$, $`j\in\mathbb N`$. The substitution $`f\mapsto f(gX)`$ replaces $`Z_\tau`$ by $`g'_\tau Z_\tau`$, where $`g'_\tau(i,j)=g_\tau(e_\tau^{-1}(i),e_\tau^{-1}(j))`$ vanishes for $`i< j`$ by the hypothesis on $`g_\tau^{\mathsf T}`$, so each leading $`h\times h`$ minor is multiplied by $`\prod_{i< h}g'_\tau(i,i)=\prod_{e_\tau(a)< h}g_\tau(a,a)`$. Raising to $`\kappa(\tau,h)`$ and multiplying over $`h< r_\tau`$ gives $`g_\tau(a,a)`$ the exponent $`\sum_{e_\tau(a)< h< r_\tau}\kappa(\tau,h)=\lambda_{r,\kappa}(\tau,e_\tau(a))`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L73-L80)

```lean
lemma rowSubst_weylKernel_permArray (hg : ∀ τ, (g τ)ᵀ.BlockTriangular (e τ)) :
  rowSubst g (weylKernel n κ (permArray e)) =
  (∏ τ, ∏ a, g τ a a ^ diagramWeight (rankAt n) κ (τ, e τ a)) • weylKernel n κ (permArray e) := by
  convert weylKernel_borelMul _ (∏ τ, ∏ a, ∏ b, if · = ⟨τ, e τ a, e τ b⟩ then g τ b a else 1)
  erw [rowSubst_rowSubst]; congr
  simp +instances [funext_iff, ← ext_iff, reindex_equiv (e _), borelMul]; tauto
  simp [← prod_pow, Finsupp.prod_finsetProd_comm, ← and_assoc, ← Prod.ext_iff (y := (_, _))]
  congr!; aesop
```

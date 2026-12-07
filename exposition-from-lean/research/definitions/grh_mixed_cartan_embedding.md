---
type: definition
title: "Integral mixed Cartan embedding of Weyl lattices"
status: draft
depends_on: [grh_weyl_index, grh_weyl_gram, grh_weyl_eval, grh_perm_array, grh_weyl_rep, grh_schur_2, grh_std_tableau, grh_is_std_tableau_set, grh_highest_poly, grh_schur_det_exp]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.MixedCartanEmbedding"
  module: "Lib.GLn.Dual.MixedCartan"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Dual/MixedCartan.lean"
  lines: "20-29"
  statement_hash: "2d2d95930e84"
  proof_hash: "16edc5f5f8af"
uses_definitions: []
---

## Statement

Let $`\Phi`$ and $`n`$ be finite sets, put $`r=|n|`$, and let $`k_p,k_m,\ell:\Phi\to\mathbb N\to\mathbb N`$ be arbitrary. Write $`I_\kappa=I_{n,\kappa}`$ for the [finite set](grh_weyl_index.md) of families of chosen standard fillings, one at each $`\tau\in\Phi`$, with rows indexed by $`n`$, column heights below $`r`$, and multiplicities $`\kappa_\tau`$. The permitted fillings at $`\tau`$ form the set $`\mathcal T^{\mathrm{std}}(n,r,\kappa_\tau)`$ of [chosen standard tableaux](grh_std_tableau.md), a [standard tableau set](grh_is_std_tableau_set.md) fixed once by choice. For $`u\in I_\kappa`$, let $`b_{\kappa,u}`$ denote the product over the places of the minor polynomials of the corresponding fillings, so that $`(b_{\kappa,u}(y))_{u\in I_\kappa}`$ is the [Weyl evaluation vector](grh_weyl_eval.md) $`b^{n,\kappa}(y)`$.

Write $`G_\kappa=G_{n,\kappa}`$ for the [Weyl Gram matrix](grh_weyl_gram.md), the integral coefficient matrix obtained by taking the chosen coordinates of the Weyl kernel $`f^+_\kappa(y^{\mathsf T}x)`$ first in the $`x`$-basis and then in the $`y`$-basis. Here the kernel is formed blockwise using the first $`r`$ columns of $`y`$, and $`f^+_\kappa`$ is the [product of leading minors](grh_highest_poly.md). For a family $`z`$ of $`n\times n`$ matrices over a field $`R`$, write $`S_\kappa(z)`$ for the [Schur matrix](grh_schur_2.md). Its row at $`u`$ is the chosen coordinate vector of $`b_{\kappa,u}(zy)`$ in the family $`(b_{\kappa,w}(y))_{w\in I_\kappa}`$, where $`zy`$ acts blockwise. The [Schur determinant exponent](grh_schur_det_exp.md) $`e^{\mathrm{sch}}_\tau`$ is zero here because the source and target row types are both $`n`$. Kronecker products use ordered pairs of indices, with the first factor supplying the first index.

A mixed Cartan embedding for $`(k_p,k_m,\ell)`$ consists of an integer matrix $`M`$ with rows indexed by $`I_{k_p}\times I_{k_m}`$ and columns indexed by $`I_\ell`$, and it is required that the following hold.

- There exists an integer matrix $`L`$ with rows indexed by $`I_\ell`$ and columns indexed by $`I_{k_p}\times I_{k_m}`$ such that $`LM=\mathrm{Id}_{I_\ell}`$.
- The Gram identity

  $`\displaystyle M^{\mathsf T}(G_{k_p}\otimes G_{k_m})M=G_\ell.`$

- For every field $`R`$ of characteristic zero, the following evaluation identity holds. Let $`\iota:n\to\{0,\dots,r-1\}`$ be a fixed enumeration. For $`p:\{0,\dots,r-1\}\to\mathbb N`$, let $`\delta_p`$ be the [indicator array](grh_perm_array.md) over $`R`$ whose entry in row $`(\tau,a)`$ and column $`j\in\mathbb N`$ is $`1`$ if $`j=p(\iota(a))`$ and $`0`$ otherwise. Write $`v_{\kappa,R}(p)`$ for the vector with $`u`$-coordinate $`b_{\kappa,u}(\delta_p)`$. Put $`p_1(t)=t`$ and $`p_{w_0}(t)=r-1-t`$ for $`0\le t< r`$, viewed as maps from $`\{0,\dots,r-1\}`$ to $`\mathbb N`$. If $`M_R`$ is obtained from $`M`$ by casting its entries to $`R`$, then for every $`(a,b)\in I_{k_p}\times I_{k_m}`$,

  $`\displaystyle \bigl(M_Rv_{\ell,R}(p_1)\bigr)_{(a,b)} =v_{k_p,R}(p_1)_a\,v_{k_m,R}(p_{w_0})_b.`$

- For every field $`R`$ of characteristic zero, every family $`g=(g_\tau)_{\tau\in\Phi}`$ of invertible matrices over $`R`$ with rows and columns indexed by $`n`$, and every $`v\in R^{I_\ell}`$, the following intertwining identity holds:

  $`\displaystyle M_R\left[\left(\prod_{\tau\in\Phi}\det(g_\tau)^{-\sum_{1\le i< r} k_{m,\tau}(i)}\right)S_\ell(g)v\right] =\left[S_{k_p}(g)\otimes S_{k_m}\bigl(((g_\tau^{-1})^{\mathsf T})_{\tau\in\Phi}\bigr)\right]M_Rv.`$

  The determinant exponents are integers. The sum is zero when $`r\le 1`$, and the product is one when $`\Phi`$ is empty.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Dual/MixedCartan.lean#L20-L29)

```lean
/-- An integral isometry Δ_l → Δ_kp ⊗ Δ_km of Weyl lattices with integral left inverse, sending
ev₁ to ev₁ ⊗ ev_{w₀} (w₀ the reversal) and intertwining ∏_τ det(g_τ)^{−∑_{0<i<|n|}
km_τ(i)}·S_l(g) with S_kp(g) ⊗ S_km(g⁻ᵀ) in characteristic 0. -/
structure PolyRep.MixedCartanEmbedding where
  matrix : Matrix (WeylIndex n kp × WeylIndex n km) (WeylIndex n l) ℤ
  hasLeftInv : HasLeftInv matrix
  gram_eq : matrixᵀ * weylGram n kp ⊗ₖ weylGram n km * matrix = weylGram _ _
  top R [Field R] [CharZero R] : let v {κ} p := weylEval (R := R) _ κ (permArray fun _ a ↦
      p (equivFin n a))
    matrix.map (↑) *ᵥ v Fin.val = (vecMulVec (v (·.rev)) (v Fin.val)).vec
  intertwines {R} [Field R] [CharZero R] (g : Φ → GL n R) v :
    matrix.map (↑) *ᵥ weylRep l (-∑ i ∈ Ico 1 (card n),
    km · i) g *ᵥ v = schur kp (g ·) ⊗ₖ schur _ (fun τ ↦ (g τ)⁻¹.1ᵀ) *ᵥ matrix.map (↑) *ᵥ v
```

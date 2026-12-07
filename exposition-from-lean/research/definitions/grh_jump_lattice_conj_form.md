---
type: definition
title: "Galois conjugation of an $A_{\\inf}$-linear functional"
status: draft
depends_on: [grh_functional, grh_frob_group_inr]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.conjForm"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "114-115"
  statement_hash: "33cfb557fc1d"
  proof_hash: "86b7dcdb4b31"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and fix a Kummer chart $`k`$ for $`\Gamma`$, a coefficient object $`O`$ for $`k`$, and a jump lattice $`L`$ over $`O`$. Write $`T`$ for the underlying $`\mathbb Z_p`$-module of $`L`$ and $`\rho_L`$ for its representation of $`\Gamma`$, viewed over $`\mathbb Z_p`$. Let $`\mathcal O_C^\flat`$ be the tilt of the ring of integers of $`C_p`$, and write $`W`$ for the $`p`$-typical Witt vectors. Set $`C^\flat=\mathrm{Frac}(\mathcal O_C^\flat)`$ and $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$. The ring $`A_{\inf}=W(\mathcal O_C^\flat)`$ acts on the left tensor factor of $`M`$ and on $`B_{\mathrm{dR}}=\mathrm{Frac}(B_{\mathrm{dR}}^+)`$ through its algebra map.

Given an $`A_{\inf}`$-linear map $`\mu\colon M\to B_{\mathrm{dR}}`$ (a [de Rham-valued functional](grh_functional.md)) and any $`g\in\Gamma`$, we write $`\mu^g`$ for the conjugate functional, the $`A_{\inf}`$-linear map with underlying function

```math
\mu^g(x)=j(g)^{-1}\cdot\mu\bigl(\iota_\Gamma(g)\cdot x\bigr)\qquad(x\in M).
```

Here $`\iota_\Gamma(g)=(\varphi^0,g)`$ is the [image](grh_frob_group_inr.md) of $`g`$ in the Frobenius group $`\varphi^{\mathbb Z}\times\Gamma`$ and acts diagonally by $`\iota_\Gamma(g)\cdot(w\otimes t)=(j(g)\cdot w)\otimes\rho_L(g)t`$. The outer action is the Galois action of the inverse element $`j(g)^{-1}\in G_p`$ on $`B_{\mathrm{dR}}`$. Linearity requires that $`\mu^g(x+y)=\mu^g(x)+\mu^g(y)`$ for all $`x,y\in M`$ and that $`\mu^g(a\cdot x)=a\cdot\mu^g(x)`$ for all $`a\in A_{\inf}`$ and $`x\in M`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L114-L115)

```lean
/-- The conjugate of an A_inf-linear map μ: W(C^♭) ⊗ L → B_dR by g in Γ, namely x ↦
j(g)⁻¹·μ(gx). -/
@[simps] noncomputable def conjForm (μ : L.Functional) (g : Γ) :
    L.Functional := ⟨⟨fun x ↦ (toGp g)⁻¹ • μ (inr g • x), by simp⟩, by simp [smul_distrib_smul]⟩
```

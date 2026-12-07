---
type: lemma
title: "Precomposition by a letter projector preserves the space of forms"
status: draft
source:
  kind: note
depends_on: [grh_form_gal_smul, grh_gal_smul_letter_proj, grh_letter_proj_mk_mem_ainf_lattice]
uses_definitions: [grh_jump_lattice_forms, grh_letter_proj]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.comp_letterProj_mem_forms"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "137-139"
  statement_hash: "9666ecdea9b5"
  proof_hash: "7896899c1948"
---

## Statement

Let $`p`$ be a prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Let $`k`$ be a Kummer chart for $`\Gamma`$, with positive integer parameter $`f`$ and subgroup $`\Gamma'`$, let $`O`$ be a coefficient object for $`k`$, and let $`L`$ be a jump lattice over $`O`$. Write $`T`$ for the underlying module of $`L`$ and $`\rho_L`$ for its $`\Gamma`$-representation. Set $`V=W(C^\flat)\otimes_{\mathbb Z_p}T`$, viewed as an $`A_{\inf}=W(\mathcal O_C^\flat)`$-module via the first factor. Let $`i`$ be a letter of $`k`$, meaning an element of the multiplicative group $`\mathbb F_{p^f}^\times`$ of the field with $`p^{f}`$ elements in $`\mathcal O_C^\flat`$, and write $`\mathrm{pr}_i`$ for the [letter projector](../definitions/grh_letter_proj.md).

Let $`\mathcal F_L`$ [↗](../definitions/grh_jump_lattice_forms.md) be the set of $`A_{\inf}`$-linear maps $`\lambda\colon V\to B_{\mathrm{dR}}`$ satisfying

```math
\forall t\in T\;\forall g\in\Gamma',\qquad
\lambda(1\otimes\rho_L(g)t)=j(g)\cdot\lambda(1\otimes t),
```

where $`g`$ is viewed in $`\Gamma`$ when applying $`\rho_L`$ and $`j`$. For every $`A_{\inf}`$-linear map $`\mu\colon V\to B_{\mathrm{dR}}`$, if $`\mu\in\mathcal F_L`$, then $`\mu\circ\mathrm{pr}_i\in\mathcal F_L`$, with $`\mathrm{pr}_i`$ regarded as $`A_{\inf}`$-linear by restriction of scalars.

## Proof

The projector $`\mathrm{pr}_i`$ is $`W(C^\flat)`$-linear, hence $`A_{\inf}`$-linear, and it commutes with the action of $`\Gamma'`$, because $`\Gamma'`$ fixes the Teichmüller lift $`[i^{-1}]`$ in the chart ring and its action commutes with multiplication by $`\zeta`$. Since $`\mathrm{pr}_i(1\otimes t)`$ lies in the $`A_{\inf}`$-span of the $`1\otimes u`$, $`u\in T`$, and the equivariance of $`\mu`$ on the generators $`1\otimes u`$ extends to that span by $`A_{\inf}`$-linearity and semilinearity of the actions, we get $`\mu(\mathrm{pr}_i(1\otimes\rho_L(g)t))=\mu(g\cdot\mathrm{pr}_i(1\otimes t))=j(g)\cdot\mu(\mathrm{pr}_i(1\otimes t))`$ for $`g\in\Gamma'`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L137-L139)

```lean
lemma comp_letterProj_mem_forms (h : μ ∈ L.forms) : μ ∘ₗ L.letterProj i ∈ L.forms := fun t g ↦ by
  erw [← form_gal_smul ⟨_, g, rfl⟩ h (le_saturateBy (letterProj_mk_mem_ainfLattice t)),
    gal_smul_letterProj]; simp
```

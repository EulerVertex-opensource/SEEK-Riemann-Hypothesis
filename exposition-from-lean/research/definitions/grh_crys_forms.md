---
type: definition
title: "Crystalline forms on a jump lattice"
status: draft
depends_on: [grh_jump_lattice_forms, lib_amax_bmax]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.crysForms"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "235-235"
  statement_hash: "aa66f6b34630"
  proof_hash: "f08b7d650845"
---

## Statement

Let $`p`$ be prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j:\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Fix a Kummer chart $`k`$ for $`\Gamma`$, with subgroup $`\Gamma'\le\Gamma`$, a coefficient datum $`O`$ for $`k`$, and a jump lattice $`L`$ over $`O`$. Write $`T`$ for the underlying module of $`L`$ and $`\rho`$ for its $`O`$-linear representation of $`\Gamma`$. Use the compatible $`\mathbb Z_p`$-module structure of $`T`$ to form $`W(C^\flat)\otimes_{\mathbb Z_p}T`$.

Here $`W`$ denotes the $`p`$-typical Witt vectors, $`C^\flat`$ is the fraction field of the tilt $`\mathcal O_C^\flat`$ of the ring of integers of $`C_p`$, and $`A_{\inf}=W(\mathcal O_C^\flat)`$ acts on the tensor product through the first factor. Let $`B_{\mathrm{cris}}`$ be the [crystalline period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md), Colmez's $`B_{\max}`$, obtained by inverting the image of $`[\varepsilon]-1`$ in $`B^+=A_{\max}[1/p]`$. Write $`\iota:B_{\mathrm{cris}}\to B_{\mathrm{dR}}`$ for the canonical algebra map to the de Rham period field.

We write $`\mathcal F_L^{\mathrm{cris}}`$ for the set of crystalline forms on $`L`$: the $`A_{\inf}`$-linear maps $`\mu:W(C^\flat)\otimes_{\mathbb Z_p}T\to B_{\mathrm{dR}}`$ satisfying both conditions below.

- For every $`t\in T`$ and every $`g\in\Gamma'`$, the restriction to $`1\otimes T`$ satisfies

  $`\displaystyle \mu(1\otimes\rho(g)t)=j(g)\cdot\mu(1\otimes t),`$

  where the action on the right is the Galois action on $`B_{\mathrm{dR}}`$.
- There exists a $`\mathbb Z_p`$-linear map $`\ell:T\to B_{\mathrm{cris}}`$ such that for every $`t\in T`$,

  $`\displaystyle \mu(1\otimes t)=\iota(\ell(t)).`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L235-L235)

```lean
/-- The invariant functionals μ (`Lift.KummerChart.JumpLattice.forms`) whose restriction to 1 ⊗ L
comes from a Z_p-linear map of L into the crystalline period ring B. -/
def crysForms := {μ ∈ L.forms | ∃ l : _ →ₗ[ℤ_[p]] Bcris, ∀ t, μ (.mk 1 t) = algebraMap _ _ (l t)}
```

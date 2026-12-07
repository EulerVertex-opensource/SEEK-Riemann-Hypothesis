---
type: lemma
title: "The $A_{\\inf}$-lattice is spanned by tensors of the chosen $\\mathbb Z_p$-basis"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_ainf_lattice, grh_diag_tensor_mk]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.ainfLattice_eq_span_basis"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "102-103"
  statement_hash: "15a5a2c48a47"
  proof_hash: "500cc934ae42"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Let $`O`$ be a coefficient object for $`k`$ and $`L`$ a jump lattice over $`O`$. Write $`T`$ for the underlying module of $`L`$, viewed over $`\mathbb Z_p`$, and let $`(e_i)_{0\le i< r}`$ be a chosen finite $`\mathbb Z_p`$-basis of $`T`$. Let $`A_{\inf}=W(\mathcal O^\flat)`$ act on the first factor of $`W(C^\flat)\otimes_{\mathbb Z_p}T`$ through $`W(\mathcal O^\flat)\to W(C^\flat)`$, and write $`A_{\inf}\otimes_{\mathbb Z_p}T`$ for the $`A_{\inf}`$-span [of the elements](../definitions/grh_ainf_lattice.md) $`1\otimes t`$, $`t\in T`$. Then, as $`A_{\inf}`$-submodules of $`W(C^\flat)\otimes_{\mathbb Z_p}T`$,

```math
A_{\inf}\otimes_{\mathbb Z_p}T=\mathrm{span}_{A_{\inf}}\{1\otimes e_i:0\le i< r\}.
```

## Proof

Each $`1\otimes e_i`$ lies in $`A_{\inf}\otimes_{\mathbb Z_p}T`$, and conversely, writing $`t=\sum_i c_ie_i`$ with $`c_i\in\mathbb Z_p`$, we get $`1\otimes t=\sum_i c_i(1\otimes e_i)`$, an $`A_{\inf}`$-combination of the $`1\otimes e_i`$, because $`\mathbb Z_p`$ acts through $`A_{\inf}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L102-L103)

```lean
lemma ainfLattice_eq_span_basis : L.ainfLattice = span _ (.range (DiagTensor.mk 1 ∘ finBasis ℤ_[p]
  _)) := .trans (by simp [range_comp]; rfl) (span_span_of_tower ℤ_[p] ..)
```

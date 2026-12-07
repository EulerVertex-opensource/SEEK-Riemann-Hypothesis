---
type: lemma
title: "Unit pure tensors lie in the $A_{\\inf}$-lattice"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_ainf_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.mk_one_mem_ainfLattice"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "132-132"
  statement_hash: "ff136ef29ccb"
  proof_hash: "b709907edba1"
---

## Statement

Let $`p`$ be a prime and let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Fix a Kummer chart $`k`$ for $`\Gamma`$, a coefficient object $`O`$ for $`k`$, and a jump lattice $`L`$ over $`O`$. Write $`T`$ for the underlying module of $`L`$, regarded as a $`\mathbb Z_p`$-module by restriction of scalars. Put $`A_{\inf}=W(\mathcal O^\flat)`$ and $`B=W(C^\flat)`$, where $`C^\flat`$ is the fraction field of $`\mathcal O^\flat`$. On $`B\otimes_{\mathbb Z_p}T`$, let $`A_{\inf}`$ act on the first factor through $`A_{\inf}\to B`$. For every $`t\in T`$, the element $`1_B\otimes t`$ belongs to the $`A_{\inf}`$-submodule $`A_{\inf}\otimes_{\mathbb Z_p}T`$ [↗](../definitions/grh_ainf_lattice.md) spanned by $`\{1_B\otimes y\mid y\in T\}`$.

## Proof

The element $`1_B\otimes t`$ is one of the generators of the span $`A_{\inf}\otimes_{\mathbb Z_p}T`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L132-L132)

```lean
lemma mk_one_mem_ainfLattice t : no_index (.mk 1 t) ∈ L.ainfLattice := subset_span ⟨t, rfl⟩
```

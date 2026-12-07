---
type: lemma
title: "Evaluation of the twisted Weil representation of a unitary pair"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_pair_weil, grh_pair_char, grh_space_2, grh_weil_data, grh_space_hom, grh_space_omega]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairWeil_apply"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "162-163"
  statement_hash: "de55db6ce25f"
  proof_hash: "474c791b4528"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n'`$ be finite index sets with sign functions $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$. Take [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) $`S`$ for $`(E,n,s)`$ and $`T`$ for $`(E,n',s')`$. Each consists of a matrix over $`E`$ and an invertible adelic frame in which the matrix becomes the standard form, with the prescribed diagonal signs at every infinite place and the identity at the finite adeles.

Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$ that are trivial on the diagonally embedded norm-one elements of $`E`$. Take $`p=(g,h)\in G(E,s)\times G(E,s')`$, where $`G(E,s)`$ is the adelic unitary group of the standard form for $`s`$, and likewise for $`s'`$. Equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Put $`V=\mathrm{Hom}(S,T)`$, the [Hom space](../definitions/grh_space_hom.md), indexed by $`n'\times n`$ with signs $`s'(i)s(j)`$, and let $`f\in\mathcal S(V)`$, the complex Banach space of its adelic Heisenberg model. Write $`\omega_V`$ for the [Weil representation](../definitions/grh_space_omega.md) on this space and $`\rho_{\mathrm{Hom}}(p)`$ for the unitary element acting on adelic matrices by $`X\mapsto hXg^{-1}`$. Then the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{a,b}`$ of the pair $`(S,T)`$ satisfies

```math
\omega_{a,b}(p)f
= a(\det h)\,b(\det g)^{-1}\,\omega_V\bigl(\rho_{\mathrm{Hom}}(p)\bigr)f,
```

where the character values are viewed as complex scalars.

## Proof

This is the definition of $`\omega_{a,b}`$: it sends $`p`$ to the [determinant character](../definitions/grh_pair_char.md) $`\chi_{a,b}(p)=a(\det h)b(\det g)^{-1}`$, viewed in $`\mathbb C`$, times $`\omega_V(\rho_{\mathrm{Hom}}(p))`$, and scalar multiples of operators are evaluated pointwise.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSplitting.lean#L162-L163)

```lean
@[local simp] lemma pairWeil_apply f : pairWeil S T a b p f = pairChar a b p • ω _ (onHom p) f :=
  rfl
```

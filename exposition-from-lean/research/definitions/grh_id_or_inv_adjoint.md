---
type: definition
title: "Identity or inverse-transpose adjoint automorphism of GL in the full lattice basis, selected by a Boolean"
status: draft
depends_on: [grh_lat_middle, grh_cm_type_2, grh_filling_2, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Filling.idOrInvAdjoint"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "119-120"
  statement_hash: "75a066baed9d"
  proof_hash: "0d0aeaccb756"
uses_definitions: [grh_shape_2, grh_bessel_index]
---

## Statement

Plain description: for a Boolean $`b`$, this is an automorphism of the general linear group in the full lattice basis that is the identity when $`b`$ is false, and a conjugated inverse-transpose map when $`b`$ is true.

Scope and conventions: $`E`$ is a [CM number field with a chosen complex embedding for each infinite place](grh_cm_type_2.md), $`\mathfrak{s}`$ is fixed, $`S`$ is a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$, and $`F`$ is a commutative ring. Write $`I_{\mathrm{Bessel}}`$ for the full [Bessel basis index set](grh_bessel_index.md) of the [shape](grh_shape_2.md) $`\mathfrak{s}`$, including the two hyperbolic blocks and the middle block, and put $`G = \mathrm{GL}_{I_{\mathrm{Bessel}}}(F)`$, and $`J = J_{T}`$ for the [split Gram matrix](grh_split_gram.md) with middle block $`T=T^{\mathrm{lat}}_{S,F}`$, the [middle Gram matrix in the lattice basis](grh_lat_middle.md). With the trivial involution on $`F`$, $`T`$ [is unimodular](../assets/grh_is_unimodular_lat_middle.md) over $`F`$. Thus $`J`$ is invertible because it acts by $`T`$ on the middle block and exchanges the two hyperbolic blocks by the identity pairings. Let $`u \in G`$ be the corresponding unit, so $`u^{-1}`$ is its inverse in $`G`$. Write $`\iota : G \to G`$ for the inverse-transpose automorphism $`g \mapsto (g^{-1})^{T}`$. Write $`\mathrm{conj}_h`$ for conjugation by $`h`$, the automorphism $`g \mapsto h g h^{-1}`$.

Definition: for a Boolean $`b\in\{\mathrm{true},\mathrm{false}\}`$, we write $`\alpha_J^{\,b} \in \mathrm{Aut}(G)`$ for the group automorphism

```math
\alpha_J^{\,b} =
\begin{cases}
\mathrm{conj}_{u^{-1}} * \iota & b = \mathrm{true},\\
1 & b = \mathrm{false}.
\end{cases}
```

Here $`*`$ is the product in $`\mathrm{Aut}(G)`$, which is composition with the left factor applied last. So for $`b=\mathrm{true}`$ the map is

```math
g \mapsto u^{-1}\,\bigl((g^{-1})^{T}\bigr)\,u.
```

The value $`1`$ is the identity automorphism.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L119-L120)

```lean
def idOrInvAdjoint b :=
  cond b (MulAut.conj (isUnit (J := (S.latMiddle F).splitGram)).unit⁻¹ * invTransposeGL) 1
```

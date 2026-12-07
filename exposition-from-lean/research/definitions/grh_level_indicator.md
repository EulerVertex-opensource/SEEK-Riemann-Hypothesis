---
type: definition
title: "Indicator of the auxiliary pair’s level conditions"
status: draft
depends_on: [grh_kf_map, grh_level_residue_at, grh_aux_pair_2, grh_is_conj_apart, grh_space_2, grh_has_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.levelIndicator"
  module: "New.Forms.AuxiliaryPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Forms/AuxiliaryPair.lean"
  lines: "29-32"
  statement_hash: "23ff0c44c569"
  proof_hash: "053e38c81599"
uses_definitions: [grh_incl_matrix]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`n,n'`$ be finite index sets, and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`E`$, $`n`$ and $`n'`$. Its level data consist of finite index sets $`I_M,I_Q`$ and maps $`i\mapsto w_i`$ and $`j\mapsto v_j`$ to the finite places of $`E`$, such that the map from their disjoint union is [injective and conjugate-apart](grh_is_conj_apart.md). The remaining data are a sign function $`\varepsilon_O\colon n\to\mathbb Z^\times`$, a Hermitian space $`W`$ on $`n`$ with those signs and a distinguished point of the [space of adelic Gram points](grh_space_2.md), an injection $`\iota\colon n\hookrightarrow n'`$, a function $`\mathrm{ord}_O\colon n\to\mathbb N`$, two column-count functions $`k^+_O,k^-_O\colon V_E^\infty\times\mathbb N\to\mathbb N`$, and an automorphic character $`\mu`$ of the norm-one ideles. The pair also specifies an integer weight $`\mathrm{wt}_O(v)`$ at each infinite place $`v`$ and a complex-valued multiplicative residue character $`\psi_w`$ at each finite place $`w`$. It is required that $`\mu`$ [has weight](grh_has_weight.md) $`\mathrm{wt}_O`$ and tame residue characters $`\psi_w`$, and that $`\psi_w`$ is the trivial multiplicative character outside the two families of places. The pair requires $`|n|<|n'|`$.

Write $`\mathcal O_E`$ for the ring of integers of $`E`$ and $`\mathfrak p_w`$ for the prime ideal corresponding to a finite place $`w`$. Set

```math
M=\prod_{i\in I_M}\mathfrak p_{w_i},\qquad Q=\prod_{j\in I_Q}\mathfrak p_{v_j}.
```

The indicator is a function from $`\mathrm{Mat}_{n'\times n}(\mathcal O_E/(MQ))`$ to $`\mathbb C`$, with rows indexed by $`n'`$ and columns by $`n`$. For each place $`w`$ in either family, let $`X_w(y)`$ be the matrix obtained by applying the [reduction map](grh_level_residue_at.md) $`\mathcal O_E/(MQ)\to k_w`$ entrywise, where $`k_w`$ is the residue field of the ring of integers of the completion $`E_w`$. This reduction is induced by the map from $`\mathcal O_E`$ to $`k_w`$.

Let $`P_\iota`$ over each residue field be the matrix associated with $`\iota`$, whose $`b`$-th column is the standard basis vector $`e_{\iota(b)}`$ for $`b\in n`$. For a matrix $`X`$ with rows indexed by $`n'`$ and columns by $`n`$, write $`X[\iota,\mathrm{id}_n]`$ for the matrix indexed by $`n\times n`$ whose $`(a,b)`$ entry is $`X_{\iota(a),b}`$. We write $`\mathbf 1^{\mathrm{lev}}_O`$ for the indicator defined by

```math
\mathbf 1^{\mathrm{lev}}_O(y)=
\begin{cases}
1, & \text{if } \bigl(\forall i\in I_M,\ X_{w_i}(y)=P_\iota\bigr)
\text{ and } \bigl(\forall j\in I_Q,\ X_{v_j}(y)[\iota,\mathrm{id}_n]=I_n\bigr),\\
0, & \text{otherwise},
\end{cases}
```

where $`I_n`$ is the identity matrix over the corresponding residue field and the output values are complex. An empty family contributes the unit ideal to the product and a vacuous condition to the formula.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Forms/AuxiliaryPair.lean#L29-L32)

```lean
/-- The indicator function of matrices y over O_E/MQ that reduce to the inclusion matrix of ι at
places of M and whose ι-rows reduce to the identity at places of Q. -/
noncomputable def AuxPair.levelIndicator
  y := let X i := map y (levelResidueAt (S := O.1) (c := 1) i)
  (ite ((∀ i, X (.inl i) = inclMatrix _ O.incl) ∧ ∀ i,
    (X (.inr i)).submatrix O.incl id = 1) 1 0 : ℂ)
```

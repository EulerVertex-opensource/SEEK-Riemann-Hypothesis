---
type: definition
title: "Cell chart in the complex unitary group"
status: draft
depends_on: [grh_u_of, grh_floor_weyl, grh_shape_2, grh_is_herm_unit]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cellChart"
  module: "Lib.DiscreteSeries.Bruhat.ComplexPlace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/ComplexPlace.lean"
  lines: "81-86"
  statement_hash: "cf45b9f5e72a"
  proof_hash: "2bce1e3149de"
uses_definitions: []
---

## Statement

Let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md) with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. The ambient complex space has ordered basis blocks $`(e_1,\ldots,e_\varrho)`$, $`(x_k)_{k\in\kappa}`$, $`(z)`$, and $`(e_1^*,\ldots,e_\varrho^*)`$. Its Hermitian Gram matrix $`J`$ pairs $`e_j`$ with $`e_j^*`$ by identity blocks, is the identity on the $`x_k`$ block, and has entry $`-1`$ at $`z`$. All other entries are zero. Let $`G_1`$ be the complex unitary group of the invertible linear maps $`g`$ of this complex space with $`g^*Jg=J`$, where $`g^*`$ denotes the conjugate transpose.

For every $`l\in\mathbb N`$ and $`c\in\mathbb C`$, we write $`s^{\mathrm{cell}}_l(c)\in G_1`$ for the cell chart at floor $`l`$, defined as follows. Set

```math
a=\frac{c}{\min(1,|c|)},\qquad t=\sqrt{|a|^2-1}\,\delta_{k_0},
```

where the denominator is viewed as a complex number, division by zero gives zero, and the real square root is zero on negative inputs. The coordinate vector $`\delta_{k_0}`$ is $`1`$ at $`k_0`$ and $`0`$ elsewhere. Define the diagonal matrix $`D`$ on the $`\kappa`$ block to have entry $`\overline a`$ at $`k_0`$ and entry $`1`$ at every other index.

If $`l=\varrho`$ and $`|a|\ge 1`$, the defining matrix in the ordered blocks above is

```math
\begin{pmatrix}
I_{\varrho} & 0 & 0 & 0 \\
0 & D & t & 0 \\
0 & -t^{\mathsf T} & -a & 0 \\
0 & 0 & 0 & I_{\varrho}
\end{pmatrix}.
```

Since $`J`$ is Hermitian and invertible and the displayed matrix $`M`$ satisfies $`M^*JM=J`$, it defines an [element of the unitary group](grh_u_of.md), and $`s^{\mathrm{cell}}_l(c)`$ is this element.

In every other case $`s^{\mathrm{cell}}_l(c)`$ is the [Weyl element at floor](grh_floor_weyl.md) $`l`$ $`s_l(c)`$. When $`l<\varrho`$ and $`c\ne0`$, this element sends $`e_{l+1}`$ to $`c e_{l+1}^*`$ and $`e_{l+1}^*`$ to $`e_{l+1}/\overline c`$, and fixes every other basis vector. It is the identity when $`l\ge\varrho`$ or $`c=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/ComplexPlace.lean#L81-L86)

```lean
/-- For l = ϱ and c ≠ 0, the boost in the plane of x_{k₀}, z with h(z, wz) = a = c/min(1, |c|);
otherwise the Weyl element `floorWeyl` of floor l with entry c. -/
def cellChart : 𝔰.G₁ := let a := c / min 1 ‖c‖
  let s := √(‖a‖ ^ 2 - 1) • Pi.single 𝔰.k₀ 1
  dite (l = 𝔰.ϱ ∧ 1 ≤ ‖a‖) (fun h ↦ U.of IsHermUnit.isUnit (fromBlocks 1 0 0 (((diagonal (update 1
    𝔰.k₀ (conj a))).fromBlocks (replicateCol _ s) (-replicateRow _ s) (of fun _ _ ↦ -a)).fromBlocks
    0 0 1)) (by simp [s, splitGram, middleGram, ← ext_iff, diagonal_apply, update_apply,
    apply_ite conj, ← ofReal_mul, RCLike.star_def, *]; grind [conj_mul'])) fun _ ↦ floorWeyl l c
```

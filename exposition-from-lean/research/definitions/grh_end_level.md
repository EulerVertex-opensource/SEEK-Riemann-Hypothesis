---
type: definition
title: "The level subgroup at a grid endpoint"
status: draft
depends_on: [grh_grid_modulus, grh_end_index, grh_node_level, grh_grid_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.endLevel"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "182-183"
  statement_hash: "ed64bfb2ee14"
  proof_hash: "e15f24e89129"
uses_definitions: [grh_is_level_2]
---

## Statement

Let $`P`$ be a parameter datum, $`D`$ an admissible datum for $`P`$, $`\vartheta_1`$ an $`m`$-fold twist of $`D`$, $`z\in\{\mathrm{false},\mathrm{true}\}`$, and $`b'\in\mathbb N`$. Here $`m`$ is the number of theta lifts of $`D`$, and the $`m`$-fold condition on the twist is $`\psi_w^k\ne 1`$ for every natural number $`1\le k\le m`$ and every $`w`$ in its tame set $`Q`$. Let $`E`$ be the CM field of $`D`$, set $`p=(z,b',m)`$, and let $`I=I_z(b',m)`$ be the finite basis [index set](grh_grid_index.md) of $`p`$. Write $`\mathfrak m=\mathfrak m_{\vartheta_1}=\mathfrak b\prod_{w\in Q}\mathfrak p_w`$ for the [grid modulus](grh_grid_modulus.md) of $`\vartheta_1`$, where $`\mathfrak b=M^{b_1}`$ with $`b_1`$ the thick-place base weight of $`D`$, $`M`$ is the product of the chosen prime ideals above the primes $`g_0,g_1`$ specified by $`D`$, and $`\mathfrak p_w`$ is the prime ideal of the place $`w`$.

Let $`G_f(E,I)`$ be the group of matrices $`g\in\mathrm{GL}_I(\mathbb A_{E,f})`$ satisfying $`g^*g=1`$, where $`g^*`$ is the conjugate transpose. Let $`K_0=G_f(E,I)\cap\mathrm{GL}_I(\widehat{\mathcal O}_E)`$, where $`\widehat{\mathcal O}_E`$ is the ring of integral finite adeles. Denote the reduction homomorphism on $`K_0`$ by $`\rho_{\mathfrak m}\colon K_0\to\mathrm{GL}_I(\mathcal O_E/\mathfrak m)`$. The node subgroup $`H_p\le\mathrm{GL}_I(\mathcal O_E/\mathfrak m)`$ is given by

```math
H_p=\begin{cases}
\{1\}, & z=\mathrm{false}\text{ and }b'=0,\\
\ker\!\left(\mathrm{GL}_I(\mathcal O_E/\mathfrak m)\longrightarrow\mathrm{GL}_I(\mathcal O_E/\mathfrak b)\right), & \text{otherwise},
\end{cases}
```

where the map in the second case is induced entrywise by the natural quotient map $`\mathcal O_E/\mathfrak m\to\mathcal O_E/\mathfrak b`$. We write $`K^{\mathrm{end}}_{z,b'}`$ for the endpoint level, the subgroup of $`G_f(E,I)`$ given by

```math
K^{\mathrm{end}}_{z,b'}=\{g\in K_0\mid \rho_{\mathfrak m}(g)\in H_p\}.
```

This subgroup is a level subgroup: it is contained in $`K_0`$ and it is open in $`G_f(E,I)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L182-L183)

```lean
/-- The level at node (j, m) of grid z: the elements of K₀ whose reduction modulo `Data.gridModulus`
lies in the subgroup `Data.nodeLevel` of that node. -/
def endLevel :=
  (gridModulus ϑ₁).levelOfSubgroup (n := EndIndex z b') (nodeLevel ϑ₁ (z, b', D.m)) deriving IsLevel
```

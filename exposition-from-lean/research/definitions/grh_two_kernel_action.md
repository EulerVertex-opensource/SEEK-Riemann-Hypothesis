---
type: definition
title: "Tensor-product action of two consecutive theta kernels"
status: draft
depends_on: [grh_weyl_index, grh_kernel_2, grh_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "twoKernelAction"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "285-285"
  statement_hash: "9c4431ab68f2"
  proof_hash: "bd205c82759e"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Write $`V_E^\infty`$ for its set of infinite places. Let $`(n_j)_{j\in\mathbb N}`$ be a family of finite matrix index sets and $`(S_j)_{j\in\mathbb N}`$ a family of complex vector spaces. Write $`G_j=G_f(E,n_j)`$ for the group of invertible $`n_j\times n_j`$ matrices over the finite adeles of $`E`$ satisfying $`g^*g=1`$, where $`g^*`$ is the conjugate transpose. Fix $`\kappa\colon V_E^\infty\to(\mathbb N\to\mathbb N)`$, a family $`e_j\colon V_E^\infty\to\mathbb Z`$, and arbitrary subgroups $`K_j\le G_j`$.

For every $`j\in\mathbb N`$, take an [abstract theta kernel](grh_kernel_2.md) $`k_j`$ with indices $`n_j,n_{j+1}`$, weight data $`\kappa,e_j,e_{j+1}`$, subgroup parameter $`K_j`$, and data space $`S_j`$. Put $`V_j=\mathbb C^{I_{n_j,\kappa}}`$, the space of complex-valued functions on the [index set](grh_weyl_index.md) $`I_{n_j,\kappa}`$ of families of chosen standard fillings at the infinite places. Let $`U_j(E)`$ be the rational unitary group of the identity form on $`E^{n_j}`$, let $`\iota_j\colon U_j(E)\to G_j`$ be its finite-adelic embedding. For the weight representation $`\rho_j`$ on $`V_j`$, let $`W_{\kappa,e_j}`$ denote the [determinant-twisted Weyl representation](grh_weyl_rep.md) for the constant row set $`n_j`$ at the infinite places, over $`\mathbb C`$. For $`\gamma\in U_j(E)`$, let $`\gamma_\tau`$ be the matrix obtained by applying the chosen embedding at $`\tau`$ to each entry of $`\gamma`$. Then the weight action is

```math
\rho_j(\gamma)v=W_{\kappa,e_j}\bigl((\overline{\gamma_\tau})_{\tau\in V_E^\infty}\bigr)\,v,
```

where the bar denotes entrywise complex conjugation and the right side is matrix multiplication on the coordinate vector $`v`$. The kernel $`k_j`$ consists of the following data, subject to the following requirements.

- A complex representation $`\omega_j`$ of $`G_j\times G_{j+1}`$ on $`S_j`$.
- A complex-linear jet matrix map $`J_j\colon S_j\to\mathrm{Hom}_{\mathbb C}(V_j,V_{j+1})`$.
- It is required that the equivariance identity holds: for every $`\gamma\in U_j(E)`$, $`\delta\in U_{j+1}(E)`$, $`\Phi\in S_j`$, and $`v\in V_j`$,

  $`\displaystyle J_j\bigl(\omega_j(\iota_j(\gamma),\iota_{j+1}(\delta))\Phi\bigr)\bigl(\rho_j(\gamma)v\bigr) =\rho_{j+1}(\delta)\bigl(J_j(\Phi)(v)\bigr).`$

- It is required that for each $`\Phi\in S_j`$, the right stabilizer of the orbit map $`g\mapsto\omega_j(g)\Phi`$, namely $`\{h\mid \forall g,\ \omega_j(gh)\Phi=\omega_j(g)\Phi\}`$, is open in $`G_j\times G_{j+1}`$.

Given a tuple $`a=(a_j)_{j\in\mathbb N}`$ with $`a_j\in G_j`$, for each $`i\in\mathbb N`$ we write $`\omega^{\otimes}_i(a)`$ for the complex-linear endomorphism of $`S_{2i}\otimes_{\mathbb C}S_{2i+1}`$ defined by

```math
\omega^{\otimes}_i(a)
=\omega_{2i}(a_{2i},a_{2i+1})\otimes_{\mathbb C}
  \omega_{2i+1}(a_{2i+1},a_{2i+2}).
```

This is the tensor product of the two linear maps. On a pure tensor $`x\otimes y`$, with $`x\in S_{2i}`$ and $`y\in S_{2i+1}`$, its value is

```math
\bigl(\omega_{2i}(a_{2i},a_{2i+1})x\bigr)\otimes
\bigl(\omega_{2i+1}(a_{2i+1},a_{2i+2})y\bigr).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L285-L285)

```lean
/-- The operator ω(a_{2i}, a_{2i+1}) ⊗ ω(a_{2i+1}, a_{2i+2}) on S_{2i} ⊗ S_{2i+1}, the data of
two consecutive kernels. -/
def twoKernelAction i := map ((k (2 * i)).ω (a _, a _)) ((k (2 * i + 1)).ω (a _, a _))
```

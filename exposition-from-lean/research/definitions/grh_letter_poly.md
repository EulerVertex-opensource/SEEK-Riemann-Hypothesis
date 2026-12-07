---
type: definition
title: "Letter substitution map for Weyl coordinates"
status: draft
depends_on: [grh_fock_letters, grh_to_poly, grh_std_tableau, grh_is_std_tableau_set, grh_nabla_basis, grh_nabla_combination, grh_weyl_gram, grh_weyl_kernel]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "letterPoly"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "40-40"
  statement_hash: "1c1782da3cd0"
  proof_hash: "82029d120b36"
uses_definitions: []
---

## Statement

Let $`r`$, $`n`$, and $`\Phi`$ be finite sets. Fix maps $`s\colon r\to\mathbb Z^\times`$ and $`\mathrm{ord}\colon r\to\mathbb N`$, a unit $`c\in\mathbb Z^\times`$, and a multiplicity function $`\kappa\colon\Phi\to\mathbb N\to\mathbb N`$. Write $`\kappa_\tau(h)=\kappa(\tau)(h)`$ and set
```math
I=\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(n,|n|,\kappa_\tau).
```
Here $`\mathcal T^{\mathrm{std}}(n,|n|,\kappa_\tau)`$ is the set of [chosen standard tableaux](grh_std_tableau.md): the fillings in the set selected by Hilbert's choice operator among the [standard tableau sets](grh_is_std_tableau_set.md) for $`(n,|n|,\kappa_\tau)`$. Thus an element of $`I`$ specifies one such filling for each $`\tau`$.

For a coefficient ring $`A`$, write $`P_A=A[Y_{\tau,i,h}\mid \tau\in\Phi,\ i\in n,\ h\in\mathbb N]`$. Let $`b_J^A\in P_A`$ be the [minor product](grh_nabla_basis.md) indexed by $`J\in I`$, and write $`B_A(u)=\sum_{J\in I}u_J b_J^A`$ for their [linear combination](grh_nabla_combination.md). Let $`G=G_{n,\kappa}`$ be the [Weyl Gram matrix](grh_weyl_gram.md) for the constant row family $`\tau\mapsto n`$, an integer matrix on $`I\times I`$. Its defining coordinate extractions are
```math
G_{J,L}=\bigl[B_{\mathbb Z}^{\leftarrow}\bigl((B_{P_{\mathbb Z}}^{\leftarrow}(K))_J\bigr)\bigr]_L,
```
where $`K=f^+_\kappa(y^{\mathsf T}Y)\in P_{P_{\mathbb Z}}`$ is the blockwise [Weyl kernel](grh_weyl_kernel.md) for the constant row family $`n`$, with $`Y`$ the polynomial variables of $`P_{P_{\mathbb Z}}`$ and $`y`$ the independent copy of those variables in the coefficient ring $`P_{\mathbb Z}`$, and $`B_A^{\leftarrow}`$ denotes a chosen section of $`B_A`$: it chooses a preimage on the range and takes a fixed default value elsewhere.

We write $`\mathrm{poly}^{s,c}_\kappa`$ (with $`\mathrm{ord}`$ left implicit) for the $`\mathbb C`$-linear map
```math
\mathbb C^I\longrightarrow\mathbb C[X_{\tau,i,a}\mid \tau\in\Phi,\ i\in n,\ a\in r],\qquad
\xi\longmapsto \sum_{J\in I}\left(\sum_{L\in I}G_{J,L}\,\xi_L\right)S(b_J^{\mathbb C}),
```
where $`\mathbb C^I`$ is the space of all functions $`I\to\mathbb C`$ and the integers $`G_{J,L}`$ are viewed in $`\mathbb C`$. The map $`S`$ is the [Fock letters substitution](grh_fock_letters.md) for $`(s,\mathrm{ord},c)`$, the $`\mathbb C`$-algebra homomorphism from $`P_{\mathbb C}`$ to the displayed target ring defined on generators by
```math
S(Y_{\tau,i,h})=\sum_{\substack{a\in r\\s(a)=c,\ \mathrm{ord}(a)=h}}X_{\tau,i,a}.
```
The sum is zero when no index satisfies both conditions. Equivalently, $`\mathrm{poly}^{s,c}_\kappa=S\circ\mathrm{poly}_\kappa`$: one first applies the [polynomial map](grh_to_poly.md) $`\mathrm{poly}_\kappa`$, which sends $`\xi`$ to $`B_{\mathbb C}(G_{\mathbb C}\xi)`$ using the entrywise image $`G_{\mathbb C}`$ of $`G`$ in $`\mathbb C`$, and then applies $`S`$ as a linear map.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L40-L40)

```lean
/-- The linear map sending ξ of weight κ to its polynomial `toPoly` ξ, with each variable
(τ, i, h) replaced by ∑ X(τ, i, a) over s(a) = c, ord(a) = h. -/
def letterPoly {Φ} [Fintype Φ] s ord c κ := (@fockLetters r n _ Φ s ord c).toLinearMap ∘ₗ toPoly _ κ
```

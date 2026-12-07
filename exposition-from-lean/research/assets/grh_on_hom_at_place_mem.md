---
type: lemma
title: "The action on the space of homomorphisms preserves integrality at a finite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_g, grh_kw]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "G.onHom_atPlace_mem"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "40-41"
---

## Statement

Let $`E`$ be a CM number field, let $`n,n'`$ be finite index sets, and let $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$ be sign vectors. Let $`G(s)=G_\infty(s)\times G_f(n)`$ and $`G(s')=G_\infty(s')\times G_f(n')`$ be the [adelic unitary groups](../definitions/grh_g.md), with [finite adelic factors](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`G_f(n)`$ and $`G_f(n')`$, and let $`\rho_{\mathrm{Hom}}\colon G(s)\times G(s')\to G(s'\otimes s)`$ be the action on $`n'\times n`$ matrices, $`x\mapsto hxg^{-1}`$, where $`s'\otimes s`$ is the [product sign vector](../definitions/grh_hom_signs.md). For an element $`a`$ of a finite adelic unitary group, write $`a_w`$ for its component at the finite place $`w`$, and write $`K_w`$ for the integral general linear subgroup at $`w`$ of the appropriate size. Let $`p=(g,h)\in G(s)\times G(s')`$, with finite components $`g_f\in G_f(n)`$ and $`h_f\in G_f(n')`$, and let $`w`$ be a finite place of $`E`$. If $`(g_f)_w\in K_w`$ and $`(h_f)_w\in K_w`$, then the finite component $`\rho_{\mathrm{Hom}}(p)_f\in G_f(n'\times n)`$ satisfies

```math
\bigl(\rho_{\mathrm{Hom}}(p)_f\bigr)_w\in K_w.
```

## Proof

By the definition of the action on matrices, the finite component of $`\rho_{\mathrm{Hom}}(p)`$ is the Kronecker product $`h_f\otimes(g_f^{-1})^{\mathsf T}`$, and taking the component at $`w`$ commutes with inverses, transposes and Kronecker products, so

```math
\bigl(\rho_{\mathrm{Hom}}(p)_f\bigr)_w=(h_f)_w\otimes\bigl((g_f)_w^{-1}\bigr)^{\mathsf T}.
```

The integral group $`K_w`$ is closed under inverses and transposes, and the Kronecker product of two matrices with entries in $`\mathcal O_w`$ whose inverses have entries in $`\mathcal O_w`$ has the same property, its inverse being the Kronecker product of the inverses. So the right-hand side lies in $`K_w`$.

## Formalization

```lean
@[simp] lemma G.onHom_atPlace_mem : p.1.2.atPlace w ∈ Kw .. → p.2.2.atPlace w ∈ Kw .. →
  (onHom p).2.atPlace w ∈ Kw ..
```

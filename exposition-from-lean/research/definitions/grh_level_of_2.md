---
type: definition
title: "Congruence level subgroup of G_f(E,n) attached to a family of finite places and a subgroup of residue-field GL_n groups"
status: draft
depends_on: [lib_unitary_group_hermitian_adelic]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "levelOf"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "117-117"
  statement_hash: "43aeca62fadd"
  proof_hash: "29cd539f5886"
uses_definitions: [grh_kf]
---

## Statement

**Description.** For a family $`\mathbf w=(w_i)_{i\in\iota}`$ of finite places and a subgroup $`H`$ of the product of the residue-field general linear groups, we write $`K(\mathbf w,H)`$, or simply $`K`$ when $`\mathbf w`$ and $`H`$ are fixed, for the subgroup of $`G_f(E,n)`$ consisting of the elements of $`K_f`$ whose reductions at the places $`w_i`$ lie in $`H`$.

**Setting.** $`E`$ is a CM number field. $`n`$ is a finite index set for matrices. $`\iota`$ is an index set. $`\mathbf w\colon\iota\to\Sigma_f`$ is a family of elements of the set of finite places $`\Sigma_f`$ of $`E`$. $`k_{w_i}`$ is the residue field at $`w_i`$. $`H\le\prod_{i\in\iota}\mathrm{GL}_n(k_{w_i})`$. $`K_f=K_f(E,n)`$ is the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`\mathrm{GL}_n(\widehat{\mathcal O}_E)\cap G_f(E,n)`$, the intersection with the integral general linear group, viewed as a subgroup of the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`G_f(E,n)`$.

**Reduction.** $`\mathrm{red}_{\mathbf w}:K_f\to\prod_{i}\mathrm{GL}_n(k_{w_i})`$ is the simultaneous reduction, the product homomorphism of the componentwise reductions modulo $`w_i`$ $`\mathrm{red}_{w_i}`$.

**Definition.**

```math
K(\mathbf w,H) := \iota_{K_f}\big(\mathrm{red}_{\mathbf w}^{-1}(H)\big)\ \le\ G_f(E,n),
```

where $`\mathrm{red}_{\mathbf w}^{-1}(H)=\{k\in K_f:\mathrm{red}_{\mathbf w}(k)\in H\}`$ and $`\iota_{K_f}:K_f\hookrightarrow G_f(E,n)`$ is the inclusion.

**Equivalent form.**

```math
K(\mathbf w,H)=\{\,g\in G_f(E,n) : g\in K_f\ \text{and}\ \mathrm{red}_{\mathbf w}(g)\in H\,\}.
```

The result is a subgroup of $`G_f(E,n)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L117-L117)

```lean
def levelOf := (H.comap (reduceFamily w)).map (Kf ..).subtype
```

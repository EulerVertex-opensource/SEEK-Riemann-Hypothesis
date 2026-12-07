---
type: lemma
title: "Commutation of finite adelic unitary elements with complementary local conditions"
status: draft
source:
  kind: note
depends_on: [grh_gf_ext, grh_gf_mem_supported_on, grh_u_inv_val_eq_conj_transpose]
uses_definitions: [grh_fin_place, grh_gf, grh_gf_at_place, grh_supported_on]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Gf.commute_supportedOn_trivialOn"
  module: "Lib.Adelic.Adeles.LocalComponents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/LocalComponents.lean"
  lines: "82-83"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`S`$ be a set of [finite places](../definitions/grh_fin_place.md) of $`E`$. If $`g \in`$ $`\mathrm{supportedOn}(n, S)`$ [↗](../definitions/grh_supported_on.md) and $`k \in \mathrm{trivialOn}(n, S)`$ (meaning $`k_w = 1`$ for all $`w \in S`$), then $`g`$ and $`k`$ commute in $`G_f(E, n)`$ [↗](../definitions/grh_gf.md).

## Proof

By [extensionality](../assets/grh_gf_ext.md) for $`G_f`$, it suffices to check $`g_u k_u = k_u g_u`$ at every finite place $`u`$. Because $`k \in \mathrm{trivialOn}(n, S)`$, we have $`k_u = 1`$ whenever $`u \in S`$. CM conjugation carries the valuation at $`\bar u`$ to the valuation at $`u`$, so it extends to an isomorphism $`c_u\colon E_{\bar u}\to E_u`$. Since $`k^{-1}\in U(I_n)`$, the [unitary inverse formula](grh_u_inv_val_eq_conj_transpose.md) gives $`k=(k^{-1})^\dagger`$. Taking the $`u`$-component gives $`k_u=c_u(k_{\bar u}^{-1})^T`$, where $`c_u`$ acts entrywise. Thus $`k_{\bar u}=1`$ implies $`k_u=1`$, and applying the same formula at $`\bar u`$ gives the converse since $`\overline{\bar u}=u`$. In particular, if $`\bar u\in S`$, then $`k_{\bar u}=1`$ and hence $`k_u=1`$. Otherwise $`u \notin S`$ and $`\bar{u} \notin S`$, so $`g_u = 1`$ by [membership](../assets/grh_gf_mem_supported_on.md) in $`\mathrm{supportedOn}`$. At every place $`u`$ at least one of $`g_u, k_u`$ is $`1`$, so they commute.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/LocalComponents.lean#L82-L83)

```lean
lemma Gf.commute_supportedOn_trivialOn (hg : g ∈ supportedOn n S) (hk : k ∈ trivialOn n S) :
  Commute g k := ext (by grind)
```

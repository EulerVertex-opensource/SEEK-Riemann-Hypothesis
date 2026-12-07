---
type: lemma
title: "Reduction at a finite place from an integral matrix representative"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_loc_int_2, grh_reduce_at, grh_fin_place, grh_gf_at_place, grh_kf, grh_kf_map, grh_reduce_at_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Kf.reduceAt_eq_of_atPlace"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "97-98"
  statement_hash: "37dae49aaa2e"
  proof_hash: "d2aff30749df"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`w`$ be a [finite place](../definitions/grh_fin_place.md) of $`E`$. Write $`E_w`$ for the [completion](../definitions/grh_loc_field.md) of $`E`$ at $`w`$, $`\mathcal O_w`$ for its [valuation ring](../definitions/grh_loc_int_2.md), and $`\mathfrak m_w`$ for the maximal ideal of $`\mathcal O_w`$. The [residue field](../definitions/grh_res_field.md) is $`\kappa_w=\mathcal O_w/\mathfrak m_w`$. Let $`\iota_w\colon\mathcal O_w\hookrightarrow E_w`$ be the inclusion and $`\rho_w\colon\mathcal O_w\to\kappa_w`$ the residue homomorphism. For a ring homomorphism $`f`$, write $`\mathrm{GL}_n(f)`$ for its entrywise action on invertible matrices. Write $`\mathrm{red}_w`$ for [entrywise reduction](../definitions/grh_reduce_at.md) at $`w`$ on the [integral subgroup](../definitions/grh_kf.md) $`K_f(E,n)`$.

For every $`k\in K_f(E,n)`$ and every $`t\in\mathrm{GL}_n(\mathcal O_w)`$, if the [local component](../definitions/grh_gf_at_place.md) of the underlying adelic element of $`k`$ satisfies

```math
k_w=\mathrm{GL}_n(\iota_w)(t),
```

then

```math
\mathrm{red}_w(k)=\mathrm{GL}_n(\rho_w)(t).
```

The subgroup hypothesis is membership in $`K_f(E,n)`$ alone.

## Proof

Fix $`k`$ and $`t`$ satisfying the stated equality. For each $`i,j\in n`$, let $`a_{ij}\in\widehat{\mathcal O}_E`$ be the integral finite adele given by the $`(i,j)`$ entry of $`k`$. Its integrality follows from the entrywise integrality condition for membership in the integral subgroup. Let $`b_{ij}\in\mathcal O_w`$ be its evaluation at $`w`$, regarded as a local integer.

By the definition of the local component at $`w`$, the $`(i,j)`$ entry of $`k_w`$ is $`\iota_w(b_{ij})`$. The hypothesis therefore gives

```math
\iota_w(b_{ij})=\iota_w(t_{ij}).
```

Since $`\iota_w`$ is the inclusion of the valuation subring into its ambient field, it is injective. Hence $`b_{ij}=t_{ij}`$, and consequently $`\rho_w(b_{ij})=\rho_w(t_{ij})`$.

By definition, the [scalar homomorphism for reduction](../definitions/grh_reduce_at_2.md) at $`w`$ evaluates an integral finite adele at $`w`$ and then applies $`\rho_w`$. Applying this homomorphism [to each matrix entry](../definitions/grh_kf_map.md) shows that the $`(i,j)`$ entry of $`\mathrm{red}_w(k)`$ is $`\rho_w(b_{ij})`$. The $`(i,j)`$ entry of the [reduction of the integral invertible matrix](../definitions/grh_reduce_gl.md) $`t`$ is $`\rho_w(t_{ij})`$. These entries agree for every $`i,j`$, so the underlying matrices agree. Elements of the general linear group are determined by their underlying matrices, proving the asserted equality. This argument also covers the empty index set.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L97-L98)

```lean
lemma Kf.reduceAt_eq_of_atPlace {t} (h : k.1.atPlace w = .map (LocInt w).subtype t) : reduceAt w k =
  .map (residue _) t := congr(reduceGL ⟨$h, t, by aesop⟩)
```

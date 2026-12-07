---
type: definition
title: "Local level subgroup of G_f at a set S of finite places"
status: draft
depends_on: [lib_unitary_group_hermitian_adelic]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "localLevel"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "174-175"
  statement_hash: "4974377a568d"
  proof_hash: "b660b51d81bd"
uses_definitions: [grh_fin_place, grh_kw]
---

## Statement

**Description.** The local level subgroup $`K_S`$ is the subgroup of $`G_f`$ consisting of the elements whose component at every finite place $`w\in S`$ lies in the chosen local subgroup at $`w`$, by default $`K_w`$.

**Scope and conventions.** $`E`$ is a number field, and $`E`$ is a CM field. $`n`$ is a finite index set. $`S\subseteq\Sigma_f`$ is a set of finite places of $`E`$, that is, of nonzero prime ideals of $`\mathcal O_E`$. No finiteness of $`S`$ is assumed. $`G_f=G_f(E,n)`$ is the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), the subgroup $`U(1)`$ of $`\mathrm{GL}_n(\mathbb A_{E,f})`$ cut out by the unitary condition for the identity matrix. For $`g\in G_f`$ and a finite place $`w`$, $`g_w\in\mathrm{GL}_n(E_w)`$ denotes the component of $`g`$ at $`w`$, where $`E_w`$ is the completion of $`E`$ at $`w`$. The default family of local subgroups is $`K_w`$, the integral subgroup at $`w`$: the integral general linear group of the valuation ring $`\mathcal O_w`$ inside $`\mathrm{GL}_n(E_w)`$.

**Definition.** For a family $`H=(H_w)_{w\in\Sigma_f}`$ of subgroups $`H_w\le\mathrm{GL}_n(E_w)`$, with default $`H_w=K_w`$, define

```math
K_S(H)=\{\,g\in G_f \;:\; \forall w\in S,\ g_w\in H_w\,\}.
```

This is a subgroup of $`G_f(E,n)`$; its closure properties follow from those of the subgroups $`H_w`$. For the default family we write $`K_S=K_S(H)`$ with $`H_w=K_w`$, so that $`K_S=\{g\in G_f: g_w\in K_w\ (w\in S)\}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L174-L175)

```lean
def localLevel (K := fun w : FinPlace E ↦ Kw n w) : Subgroup (Gf E n) := by
  use! {g | ∀ w ∈ S, g.atPlace w ∈ K w} <;> simp_all [mul_mem]
```

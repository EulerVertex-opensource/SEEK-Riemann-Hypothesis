---
type: definition
title: "Finite adelic coset representative supported on a set of places and its conjugate"
status: draft
depends_on: [lib_unitary_group_hermitian_adelic, grh_local_level, grh_supported_on, grh_component_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cosetRep"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "51-52"
  statement_hash: "934d563c8f08"
  proof_hash: "e001ca090279"
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place, with a chosen complex embedding inducing that place. Let $`n`$ be a finite index set and let $`A`$ be any set of finite places of $`E`$. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles and $`G_f(E,n)`$ for the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), the group of invertible $`n\times n`$ matrices $`g`$ over $`\mathbb A_{E,f}`$ satisfying $`g^*g=I_n`$, where $`g^*`$ is the conjugate transpose. For a finite place $`w`$, write $`g_w`$ for the component of $`g`$ over the completion $`E_w`$ and $`\mathcal O_w`$ for the ring of integers of $`E_w`$. Let

```math
K_A=\{g\in G_f(E,n):g_w\in\mathrm{GL}_n(\mathcal O_w)\text{ for every }w\in A\}
```

be the [local level subgroup](grh_local_level.md) at $`A`$, where membership in $`\mathrm{GL}_n(\mathcal O_w)`$ means that both $`g_w`$ and its inverse have entries in $`\mathcal O_w`$. Set $`\bar A=\{w:\bar w\in A\}`$, where $`\bar w`$ is the complex-conjugate place of $`w`$.

For a left coset $`\gamma\in G_f(E,n)/K_A`$, let $`g`$ be a fixed representative of $`\gamma`$. We write $`r_\gamma`$ for the coset representative supported on $`A`$ and its conjugate: it is an element of the [subgroup](grh_supported_on.md) $`G_{f,A}`$ of elements supported on $`A\cup\bar A`$, with underlying matrix the [component cutoff](grh_component_on.md) $`r_\gamma=g_A`$, given at every finite place by

```math
(r_\gamma)_w=\begin{cases}
g_w,& w\in A\cup\bar A,\\
I_n,& w\notin A\cup\bar A.
\end{cases}
```

It lies in $`G_{f,A}`$, since $`(r_\gamma)_w=I_n`$ at every place outside $`A\cup\bar A`$. Also $`g^{-1}r_\gamma\in K_A`$, because its component at each $`w\in A`$ is $`g_w^{-1}(r_\gamma)_w=I_n`$. Thus $`r_\gamma K_A=\gamma`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L51-L52)

```lean
/-- For a coset γ of the elements of G_f integral at A, the component above A ∪ Ā of a chosen
element of γ; it represents γ. -/
def cosetRep {A} (γ : Gf E n ⧸ localLevel n A) : supportedOn n A :=
  ⟨componentOn n A γ.out, by aesop⟩
```

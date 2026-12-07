---
type: definition
title: "Component cutoff on the finite adelic unitary group"
status: draft
depends_on: [lib_unitary_group_hermitian_adelic, grh_u_cut_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gf.componentOn"
  module: "Lib.Adelic.Adeles.LocalComponents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/LocalComponents.lean"
  lines: "97-98"
  statement_hash: "10779cb50262"
  proof_hash: "2555f37c6f3b"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`S`$ be any set of finite places of $`E`$, that is, of nonzero prime ideals of the ring of integers of $`E`$. Write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles, with the involution induced by complex conjugation on $`E`$. For matrices over $`A`$, let $`g^\dagger`$ denote conjugate transpose. The [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of the identity form is

```math
G_f(E,n)=\{g\in\mathrm{GL}_n(A):g^\dagger g=I_n\}.
```

Let $`T=S\cup\overline S=S\cup\{v \text{ a finite place of } E:\bar v\in S\}`$ be the conjugation closure of $`S`$, where $`\bar v`$ is the conjugate finite place. Let $`e_T\in A`$ have component $`1`$ at each place in $`T`$ and component $`0`$ at every other finite place. This is a self-adjoint idempotent. We write $`g\mapsto g_S`$ (so $`g_S=F(g)`$) for the monoid endomorphism $`F\colon G_f(E,n)\to G_f(E,n)`$, the [cutoff at the self-adjoint idempotent](grh_u_cut_at.md) $`e_T`$, whose underlying matrix map is

```math
F(g)=e_Tg+(1-e_T)I_n,
```

where the scalars multiply the matrix entries. Equivalently, for every $`g\in G_f(E,n)`$ and every finite place $`v`$,

```math
F(g)_v=\begin{cases}
g_v & \text{if } v\in T,\\
I_n & \text{if } v\notin T.
\end{cases}
```

The endomorphism satisfies the identity law $`F(I_n)=I_n`$ and the multiplication law $`F(gh)=F(g)F(h)`$ for all $`g,h\in G_f(E,n)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/LocalComponents.lean#L97-L98)

```lean
/-- The endomorphism of G_f that keeps the components of g at the places of S ∪ S̄ and replaces
all other components by 1. -/
noncomputable def Gf.componentOn : Gf E n →* Gf E n :=
  U.cutAt (idem_mul_self S.conjClosure) star_idem_conjClosure
```

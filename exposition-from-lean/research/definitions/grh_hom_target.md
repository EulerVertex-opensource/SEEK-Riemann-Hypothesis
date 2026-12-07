---
type: definition
title: "Induced splitting on Hom from a splitting of the target"
status: draft
depends_on: [grh_space_hom, grh_space_2, grh_splitting]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.Splitting.homTarget"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "216-217"
  statement_hash: "9e6a9924705c"
  proof_hash: "2fe2e7eae88e"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`n,n'`$ be finite index sets with sign functions $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$. Let $`n_0,p`$ be finite index sets and let $`s_0\colon n_0\to\mathbb Z^\times`$. Take [Hermitian spaces with a chosen adelic point](grh_space_2.md) $`V`$ and $`V_0`$ indexed by $`(n,s)`$ and $`(n_0,s_0)`$ respectively, and a [splitting](grh_splitting.md) $`D=(k,l,i)\in\mathrm{Spl}_p(V,V_0)`$ of $`V`$ over $`V_0`$ indexed by $`p`$. For each space $`T`$ indexed by $`(n',s')`$, we write $`\mathrm{Hom}(T,D)`$ for the induced splitting of $`\mathrm{Hom}(T,V)`$ over $`\mathrm{Hom}(T,V_0)`$ indexed by $`p\times n'`$, defined as follows.

Here a space with index set $`a`$ and sign function $`t`$ has a Gram matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(t)`$ at every infinite place and the identity at the finite places. The subscript $`\mathbb A`$ denotes entrywise application of the diagonal embedding of $`E`$ into its adeles, and $`*`$ denotes conjugate transpose. For $`U=V`$ or $`V_0`$, the [Hom space](grh_space_hom.md) $`\mathrm{Hom}(T,U)`$ is indexed by $`a\times n'`$ in target-first order, where $`(a,t)`$ indexes $`U`$. Its sign at $`(u,v)`$ is $`t(u)s'(v)`$, its Gram matrix is $`J_U\otimes(J_T^{-1})^{\mathsf T}`$, and its adelic matrix is $`x_U\otimes(x_T^{-1})^{\mathsf T}`$. The symbol $`\otimes`$ denotes the matrix Kronecker product and $`\mathsf T`$ denotes ordinary transpose.

The input splitting has $`k,l\in E^{n\times p}`$ and $`i\in E^{n\times n_0}`$. The output matrices are

```math
K=k\otimes J_T^{\mathsf T},\qquad L=l\otimes I_{n'},\qquad M=i\otimes I_{n'}.
```

Their row set is $`n\times n'`$. The column set is $`p\times n'`$ for $`K,L`$ and $`n_0\times n'`$ for $`M`$. Writing $`H=J_V\otimes(J_T^{-1})^{\mathsf T}`$ and $`H_0=J_{V_0}\otimes(J_T^{-1})^{\mathsf T}`$, the splitting satisfies the six Gram identities

```math
K^*HK=0,\qquad L^*HL=0,\qquad L^*HK=I_{p\times n'},\qquad M^*HM=H_0,\qquad M^*HK=0,\qquad M^*HL=0,
```

and the cardinality identity

```math
|n\times n'|=|n_0\times n'|+2|p\times n'|.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSplitting.lean#L216-L217)

```lean
/-- From a splitting (k, l, ι) of V over V₀, the splitting of Hom(T,V) over Hom(T,V₀) with
frames k⊗J_Tᵀ, l⊗1, ι⊗1. -/
noncomputable def homTarget : (T.hom V).Splitting (T.hom V₀) (p × n') := by
  use D.k ⊗ₖ T.Jᵀ, D.l ⊗ₖ 1, D.i ⊗ₖ 1 <;> simp [D.card_eq]; ring
```

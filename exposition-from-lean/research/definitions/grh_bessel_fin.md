---
type: definition
title: "Finite Bessel subgroup of a grading"
status: draft
depends_on: [grh_bessel_group, grh_space_2, grh_grading_2, grh_graded_gram, grh_grade_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.besselFin"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "151-151"
  statement_hash: "bcf8cadf011a"
  proof_hash: "ef15f02eb57f"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\iota`$ be a finite index set, $`\varepsilon\colon\iota\to\mathbb Z^\times`$ a sign vector, $`N\in E`$, $`X`$ a set, and $`s\in\mathbb N`$. Let $`V=(J,x)`$ be a [space](grh_space_2.md) over $`E`$ with index set $`\iota`$ and signs $`\varepsilon`$. Thus $`J`$ is an $`\iota\times\iota`$ matrix over $`E`$, $`x\in\mathrm{GL}_{\iota}(\mathbb A_E)`$, and $`x^*J_{\mathbb A}x`$ has component $`\mathrm{diag}(\varepsilon)`$ at each infinite place and identity component over the finite adeles. Here $`J_{\mathbb A}`$ is obtained by applying the diagonal adelic embedding entrywise, using the chosen embeddings at the infinite places, and $`*`$ denotes conjugate transpose.

Let $`Y`$ be a [grading](grh_grading_2.md) of $`V`$ with parameters $`(N,X,s)`$. It consists of a bijection $`e\colon X\sqcup\{0,\dots,s-1\}\to\iota`$, the required equality $`J=J_{e,N}`$, the required conditions $`N\ne0`$ and $`\overline N=N`$, and an element $`c\in E`$ for which $`c\ne0`$ and $`\overline c=c`$ are required. The [graded Gram matrix](grh_graded_gram.md) $`J_{e,N}`$ is the identity on the $`X`$ block and has zero mixed blocks. On the string block, indexed by $`0,\ldots,s-1`$, its $`(a,b)`$ entry is zero unless $`a+b=s-1`$, in which case it is $`1`$ for $`a\ne b`$ and $`-N`$ for $`a=b`$. Write $`\mathrm{gr}_Y(i)`$ for the [integer grade](grh_grade_of.md) of index $`i`$, equal to $`0`$ on the $`X`$ summand and $`s-1-2a`$ on string index $`a`$. Write $`t(k)=0`$ if $`e^{-1}(k)`$ belongs to the string summand and $`t(k)=1`$ if it belongs to the $`X`$ summand.

We write $`B_{Y,f}`$ for the finite Bessel subgroup of $`Y`$: the inverse image of the [Bessel subgroup](grh_bessel_group.md) $`B_Y`$ under the homomorphism $`g\mapsto(1,g)`$ from $`G_f(E,\iota)`$ into $`G_\infty(E,\varepsilon)\times G_f(E,\iota)`$, that is, $`B_{Y,f}=\{g\in G_f(E,\iota):(1,g)\in B_Y\}`$. Here $`G_f(E,\iota)`$ consists of the invertible matrices over the finite adeles satisfying $`g^*g=I`$, and $`G_\infty(E,\varepsilon)`$ is the product over the infinite places of the complex unitary groups of $`\mathrm{diag}(\varepsilon)`$. Explicitly, membership of $`g\in G_f(E,\iota)`$ means

```math
\forall i,k\in\iota,\qquad
\bigl(t(k)\le \mathrm{gr}_Y(k)\ \land\ \mathrm{gr}_Y(i)\le \mathrm{gr}_Y(k)\bigr)
\ \Longrightarrow\
\bigl[x(1,g)x^{-1}\bigr]_{ik}=\delta_{ik}\quad\text{in }\mathbb A_E.
```

In this formula $`(1,g)`$ is viewed as an adelic matrix, with identity at every infinite place. If $`s=0`$, the entry condition is vacuous and the subgroup is all of $`G_f(E,\iota)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L151-L151)

```lean
/-- The subgroup of the g in G_f such that (1, g) lies in the group `Grading.besselGroup` generated
by the unipotent group and U(X). -/
noncomputable def besselFin := Y.besselGroup.comap (.inr ..)
```

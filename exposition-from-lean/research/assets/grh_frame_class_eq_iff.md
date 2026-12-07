---
type: lemma
title: "Criterion for equality of frame classes"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frame_class, grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameClass_eq_iff"
  module: "Lib.LocalGL.TraceFormula.TraceComparison"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TraceFormula/TraceComparison.lean"
  lines: "53-55"
  statement_hash: "879b29624e0f"
  proof_hash: "8870d2be9ee1"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place of $`E`$, of a complex embedding inducing that place. Let $`n`$ be a finite index set, and write $`\mathrm{GL}_n`$ for the general linear group of matrices indexed by $`n`$. Let $`\mathbb A_{E,f}`$ be the ring of finite adeles of $`E`$, and let $`\iota\colon \mathrm{GL}_n(E)\to\mathrm{GL}_n(\mathbb A_{E,f})`$ be the diagonal embedding. Write $`U(1)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f})\mid g^*g=I_n\}`$, where $`g^*`$ is the conjugate transpose for the adelic involution induced by CM conjugation on $`E`$.

For $`x\in\mathrm{GL}_n(\mathbb A_{E,f})`$ and $`y\in\mathrm{GL}_n(E)`$, let $`[x,y]`$ be the [orbit class of the adelic frame](../definitions/grh_frame_class.md), that is, the orbit of $`(xU(1),y,0)`$ in $`(\mathrm{GL}_n(\mathbb A_{E,f})/U(1))\times\mathrm{GL}_n(E)\times\mathbb C`$ under the action $`z\cdot(gU(1),t,c)=(\iota(z)gU(1),ztz^{-1},c)`$ of $`\mathrm{GL}_n(E)`$.

For every $`x,x'\in\mathrm{GL}_n(\mathbb A_{E,f})`$ and $`y,y'\in\mathrm{GL}_n(E)`$,

```math
[x,y]=[x',y']
\quad\Longleftrightarrow\quad
\exists z\in\mathrm{GL}_n(E)\;\bigl(x^{-1}\iota(z)x'\in U(1)\ \land\ zy'z^{-1}=y\bigr).
```

## Proof

By definition, the two classes are equal exactly when some $`z\in\mathrm{GL}_n(E)`$ carries $`(x'U(1),y',0)`$ to $`(xU(1),y,0)`$, that is, $`\iota(z)x'U(1)=xU(1)`$ and $`zy'z^{-1}=y`$. The first condition is equivalent to $`x^{-1}\iota(z)x'\in U(1)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/TraceFormula/TraceComparison.lean#L53-L55)

```lean
lemma frameClass_eq_iff {x x' : GL n (𝔸f E)} {y y'} : frameClass (x, y) = frameClass (x', y') ↔ ∃ z,
  x⁻¹ * toFinGL z * x' ∈ U 1 ∧ z * y' * z⁻¹ = y := Quotient.eq.trans (exists_congr fun _ ↦ by
  erw [mul_assoc, ← QuotientGroup.eq, Prod.mk_inj, Prod.mk_inj]; tauto)
```

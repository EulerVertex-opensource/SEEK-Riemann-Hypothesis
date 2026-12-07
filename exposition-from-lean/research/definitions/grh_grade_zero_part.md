---
type: definition
title: "Weight-zero part of a Hermitian space"
status: draft
depends_on: [grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "GradeZeroPart"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "90-96"
  statement_hash: "3de5b13caaec"
  proof_hash: "ca7c1ad0601f"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\iota`$ and $`\iota''`$ be finite index sets, and let $`\varepsilon\colon\iota\to\mathbb Z^\times`$ and $`\varepsilon''\colon\iota''\to\mathbb Z^\times`$ be sign functions, where $`\mathbb Z^\times=\{1,-1\}`$. Let $`V`$ and $`V''`$ be [spaces](grh_space_2.md) over $`E`$ on $`\iota`$ with signs $`\varepsilon`$ and on $`\iota''`$ with signs $`\varepsilon''`$, respectively. A space on an index set $`I`$ with sign function $`s`$ carries a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$. After embedding $`J`$ entrywise into the adeles, the change of basis $`x`$ takes it to the standard adelic form, which is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Write $`J_V`$ and $`J_{V''}`$ for the matrices of the two given spaces.

For a weight function $`w\colon\iota\to\mathbb Z`$, a weight-zero part $`Z`$ of $`(V,w)`$ modelled on $`V''`$ consists of an injective map $`j=j_Z\colon\iota''\hookrightarrow\iota`$ and a matrix $`A=A_Z\in\mathrm{Mat}_{\iota\times\iota''}(E)`$, and it is required that the following four conditions hold.

- For every $`a\in\iota`$, $`a\in\mathrm{im}(j)`$ if and only if $`w(a)=0`$.
- For every $`a\in\iota`$ and $`b\in\iota''`$, if $`w(a)\ne 0`$, then $`A_{ab}=0`$.
- The matrix $`A`$ satisfies

  $`\displaystyle A^{\mathrm H}J_VA=J_{V''},`$

  where $`A^{\mathrm H}`$ is the conjugate transpose for CM conjugation on $`E`$.
- For every $`a,b\in\iota`$, if $`(J_V)_{ab}\ne 0`$, then $`w(a)+w(b)=0`$ in $`\mathbb Z`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L90-L96)

```lean
/-- For integer weights on the basis of V, with J pairing only opposite weights: a rational isometry
from V'' onto the span of the basis vectors of weight zero. -/
structure GradeZeroPart (V : Space E ι ε) (V'' : Space E _ ε'') (wt : ι → ℤ) where
  index : ι'' ↪ _
  mem_range_index incl : incl ∈ Set.range index ↔ wt incl = 0
  incl : Matrix ι _ E
  incl_eq_zero a b : wt a ≠ 0 → incl a b = 0
  gram_incl : inclᴴ * V.J * incl = V''.J
  grade_add a b : V.J a b ≠ 0 → wt a + wt b = 0
```

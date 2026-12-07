---
type: lemma
title: "The graded inclusion preserves the finite adelic factor"
status: draft
source:
  kind: note
depends_on: [grh_is_embedding_rat_coord_matrix]
uses_definitions: [grh_incl_x_fin, grh_space_2, grh_grading_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.inclX_inr"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "164-165"
  statement_hash: "b2503c5d25da"
  proof_hash: "2da10ccf073c"
---

## Statement

Let $`\iota'`$ be a finite index set, let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`\iota`$ be a finite index set. Fix $`\varepsilon\colon\iota\to\mathbb Z^\times`$, $`s\in\mathbb N`$, and $`N\in E`$. Let $`V`$ be a [space](../definitions/grh_space_2.md) over $`E`$ indexed by $`\iota`$ with signs $`\varepsilon`$. Thus $`V`$ consists of a Gram matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(\varepsilon)`$ at every infinite place and the identity over the finite adeles, where $`J_{\mathbb A}`$ is the entrywise image of $`J`$ in the adeles.

Let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameter $`N`$, summand indexed by $`\iota'`$, and string of length $`s`$. It gives a bijection $`e\colon\iota'\sqcup\{0,\dots,s-1\}\to\iota`$ under which $`J`$ has identity block on $`\iota'`$, zero mixed blocks, and string entry at $`(a,b)`$ equal to zero unless $`a+b=s-1`$. When $`a+b=s-1`$, the entry is $`1`$ for $`a\ne b`$ and $`-N`$ for $`a=b`$. The grading also requires $`N`$ to be nonzero and fixed by CM conjugation and specifies a nonzero conjugation-fixed scalar $`c\in E`$.

Write $`G(E,n,\eta)`$ for the product of the archimedean unitary group for the signs $`\eta`$ and the finite adelic unitary group $`G_f(E,n)`$ of the identity form on $`n`$. The inclusion of the definite factor $`i_Y\colon G(E,\iota',\mathbf 1)\to G(E,\iota,\varepsilon)`$ acts on the $`\iota'`$-summand and fixes the string in rational coordinates. The [finite-component homomorphism](../definitions/grh_incl_x_fin.md) $`i_{Y,f}\colon G_f(E,\iota')\to G_f(E,\iota)`$ sends $`h`$ to the finite component of $`i_Y(1,h)`$. For every $`h\in G_f(E,\iota')`$,

```math
i_Y(1,h)=\bigl(1,i_{Y,f}(h)\bigr)
```

in $`G(E,\iota,\varepsilon)`$, where each $`1`$ is the identity of the corresponding archimedean group.

## Proof

The finite component of $`i_Y(1,h)`$ is $`i_{Y,f}(h)`$ by definition. Its matrix in rational coordinates is the relabelling along $`e`$ of the block matrix with blocks the adelic matrix of $`(1,h)`$ and $`I_s`$, whose archimedean components are identity matrices; since conjugation by the adelic point acts componentwise, $`i_Y(1,h)`$ has identity archimedean components.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L164-L165)

```lean
lemma inclX_inr : Y₁.inclX (1, h) = (1, Y₁.inclXFin h) :=
  V.isEmbedding_ratCoordMatrix.2 (ext (by simp [reindex_equiv Y₁.indexEquiv]; aesop))
```

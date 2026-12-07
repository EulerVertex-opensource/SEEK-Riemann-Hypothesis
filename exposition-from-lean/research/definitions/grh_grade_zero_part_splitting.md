---
type: definition
title: "Hermitian splitting over the weight-zero part"
status: draft
depends_on: [grh_grade_zero_part, grh_splitting]
uses_definitions: [grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "GradeZeroPart.splitting"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "107-114"
  statement_hash: "5a5bb066457f"
  proof_hash: "4c1dd3c3c661"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`\iota`$ and $`\iota''`$ be finite index sets, with sign functions $`\varepsilon:\iota\to\mathbb Z^\times`$ and $`\varepsilon'':\iota''\to\mathbb Z^\times`$. Let $`V`$ and $`V''`$ be pointed Hermitian spaces over $`E`$ with these index sets and signs. On an index set $`A`$ with signs $`s`$, such a space has a Gram matrix over $`E`$ and an invertible adelic matrix $`x`$ whose congruence $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places. Here $`J_{\mathbb A}`$ is the entrywise adelic image of its Gram matrix. Write $`J=J_V`$ and $`J''=J_{V''}`$, and use $`*`$ for conjugate transpose.

Let $`w:\iota\to\mathbb Z`$, and let $`Z`$ be a [weight-zero part](grh_grade_zero_part.md) of $`(V,w)`$ modelled on $`V''`$. Its data are an injection $`j_Z:\iota''\hookrightarrow\iota`$ with image exactly $`\{a\in\iota:w(a)=0\}`$ and a matrix $`A_Z\in E^{\iota\times\iota''}`$. For every $`a\in\iota`$ and $`b\in\iota''`$, $`w(a)\ne0`$ implies $`(A_Z)_{ab}=0`$, and $`A_Z^*JA_Z=J''`$. For every $`a,b\in\iota`$, $`J_{ab}\ne0`$ implies $`w(a)+w(b)=0`$.

Put $`\iota^+=\{a\in\iota:0< w(a)\}`$ and let $`C=P_u\in E^{\iota\times\iota^+}`$ be the matrix of the coordinate inclusion $`u:\iota^+\hookrightarrow\iota`$, with column $`e_p`$ at $`p\in\iota^+`$, where $`e_p`$ is the standard basis vector at the underlying index in $`\iota`$. We write $`\Sigma_Z`$ for the [splitting](grh_splitting.md) of $`V`$ relative to $`V''`$ indexed by $`\iota^+`$ with frame matrices $`k,l\in E^{\iota\times\iota^+}`$ and inclusion matrix $`i\in E^{\iota\times\iota''}`$ given by

```math
k=C,\qquad l=J^{-1}C,\qquad i=A_Z.
```

Here $`J^{-1}`$ is the matrix inverse, with the convention that the inverse of a singular matrix is zero; $`J`$ is invertible by the adelic point condition. The splitting satisfies the required isotropy, pairing, isometry, orthogonality, and cardinality conditions

```math
\begin{aligned}
k^*Jk&=0,& l^*Jl&=0,& l^*Jk&=I_{\iota^+},\\
i^*Ji&=J'',& i^*Jk&=0,& i^*Jl&=0,\\
|\iota|&=|\iota''|+2|\iota^+|.
\end{aligned}
```

Here $`I_{\iota^+}`$ is the identity matrix indexed by $`\iota^+`$. The finite index sets may be empty.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L107-L114)

```lean
/-- The splitting of V over its weight-zero part V'' whose isotropic frame k consists of the basis
vectors of positive weight. -/
def GradeZeroPart.splitting (Z : GradeZeroPart V V'' w) : V.Splitting V'' {i // 0 < w i} :=
  have := congr((fun M ↦ (trace M, M * V.J⁻¹)) (V.J⁻¹ * $(show diagonal (if 0 < w · then 1 else 0) *
    V.J = V.J * diagonal fun i ↦ 1 - ite (0 < w i) 1 0 - ite (w i = 0) 1 0 by simp; grind
    [GradeZeroPart])))
  by use inclMatrix E (↑), V.J⁻¹ * inclMatrix E (@Subtype.val ι _), Z.incl <;> simp [↓gram_incl,
    Matrix.mul_assoc, Z.mem_range_index, V.isHermitian_J.inv.eq, ← @Nat.cast_inj E,
    ← Fintype.card_range Z.index, trace_mul_comm] at * <;>
    grind [GradeZeroPart, incl_eq_zero, star_zero, Fintype.sum_eq_zero]
```

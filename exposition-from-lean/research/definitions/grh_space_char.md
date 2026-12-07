---
type: definition
title: "Twisted base change of an automorphic character"
status: draft
depends_on: [lib_base_change_u1_gl1, grh_splitting_char, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AutChar.spaceChar"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "283-283"
  statement_hash: "51caf6a45ee2"
  proof_hash: "d9593205cdd9"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ as specified below. Write $`\mathbb A_E`$ for its adele ring, $`\mathbb A_{E,f}`$ for its finite adele ring, and $`x\mapsto\bar x`$ for the induced CM involution. Let $`a`$ be a continuous character of $`\{u\in\mathbb A_E:u\bar u=1\}`$ with values in the complex unit circle, trivial on the diagonally embedded elements of $`E`$ in that group. For each $`k\in\mathbb N=\{0,1,2,\ldots\}`$, we write $`\chi_{a,k}`$ for the twisted base change of $`a`$, the unitary Hecke character of $`E`$ defined by

```math
\chi_{a,k}(x)=a\!\left(x/\bar x\right)\bigl(\upsilon(x)^{-1}\bigr)^k,
\qquad x\in\mathbb A_E^\times.
```

The first factor is the [base change](../library/rogawski_automorphic_representations_unitary/definitions/lib_base_change_u1_gl1.md) $`\mathrm{BC}(a)`$ of $`a`$ along the norm-one map $`x\mapsto x/\bar x`$. Character multiplication and inversion are pointwise, and the twist is the trivial character when $`k=0`$. A unitary Hecke character here is a continuous character of $`\mathbb A_E^\times`$ with values in the complex unit circle, trivial on the principal ideles $`E^\times`$.

The Weil datum asserts that $`E`$ contains a primitive $`5040`$th root of unity and supplies $`j\in E`$, $`\alpha\in\mathbb A_{E,f}^\times`$, and a [splitting Hecke character](grh_splitting_char.md) $`\upsilon`$. The element $`j`$ satisfies $`\bar j=-j`$, $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place $`w`$, and $`(1-j^{-1})/2`$ is integral over $`\mathbb Z`$. At every finite place $`w`$, the multiplicative valuation of $`(j\alpha\bar\alpha)_w`$ is $`\mathrm{exp}(m_w)`$ in the multiplicative value group, where $`m_w`$ is the multiplicity of $`w`$ in the different ideal of $`E/\mathbb Q`$. For every idele $`x`$, the splitting character satisfies $`\upsilon(\bar x)=\upsilon(x)^{-1}`$. If the finite component of $`x`$ is a unit of the ring of integral finite adeles, then $`\upsilon(x)=\prod_{w\mid\infty}x_w/|x_w|`$. At every finite place fixed by CM conjugation, $`\upsilon`$ takes the value $`-1`$ on the local idele given by the chosen uniformizer.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L283-L283)

```lean
/-- For a character a of [U(1)] and a natural number k, the Hecke character x ↦ a(x/x̄)
υ(x)^(−k) of E. -/
def AutChar.spaceChar (k : ℕ) := a.baseChange * SplittingChar.υ⁻¹ ^ k
```

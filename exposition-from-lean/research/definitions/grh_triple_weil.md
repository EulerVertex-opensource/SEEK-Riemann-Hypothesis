---
type: definition
title: "Character-twisted Weil operator for a triple of unitary elements"
status: draft
depends_on: [grh_pair_char, grh_rank_twist, grh_upsilon_u1, grh_space_hom, grh_flip_sum, grh_weil_data, grh_norm_neg_one]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "tripleWeil"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "93-95"
  statement_hash: "9733304ef723"
  proof_hash: "75185c8835dd"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and fix [Weil data](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Write $`\mathbb A_E`$ and $`\mathbb A_{E,f}`$ for its adele ring and finite adele ring. Let $`\iota,\iota',\iota''`$ be finite index sets with sign functions $`\varepsilon,\varepsilon',\varepsilon''`$ valued in $`\{\pm1\}`$. Fix framed Hermitian spaces $`V,V',V''`$ on these respective index sets with these signs. A framed space with signs $`s`$ has a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ such that $`x^*J_{\mathbb A_E}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Here $`J_{\mathbb A_E}`$ is the entrywise adelic image of $`J`$ and $`*`$ denotes conjugate transpose.

For signs $`s`$, let $`G(E,s)`$ be the product of the complex unitary groups of $`\mathrm{diag}(s)`$ at all infinite places and the unitary group of the identity matrix over $`\mathbb A_{E,f}`$. Let $`a,b`$ be continuous circle-valued characters of the norm-one adelic group $`U(1)(\mathbb A_E)=\{z\in\mathbb A_E^\times:z\bar z=1\}`$ that are trivial on the norm-one elements of $`E^\times`$. Take $`g=(g_1,(g_2,g_3))`$ in $`G(E,\varepsilon)\times(G(E,\varepsilon')\times G(E,\varepsilon''))`$. Write $`\upsilon_{U(1)}`$ for the [restriction of the splitting character](grh_upsilon_u1.md) in the fixed Weil data to this norm-one adelic group. For $`\chi=a,b`$ and $`L=V,V',V''`$, let $`\chi_L=\chi\,\upsilon_{U(1)}^{\lfloor r_L/2\rfloor}`$ be the [rank twist](grh_rank_twist.md), where $`r_V=|\iota|`$, $`r_{V'}=|\iota'|`$, and $`r_{V''}=|\iota''|`$.

Put $`T=V^-\oplus V''`$, the [flipped orthogonal sum](grh_flip_sum.md), where $`V^-`$ has Gram matrix $`-J_V`$, signs $`-\varepsilon`$, and frame $`(1,\bar c\bar\alpha/\alpha)x_V`$. Here $`\alpha`$ is the finite idele in the Weil data and $`c`$ is the fixed [finite idele of norm](grh_norm_neg_one.md) $`-1`$ with $`\bar c c=-1`$. The sum uses block diagonal Gram matrices and frames. Set $`W=\mathrm{Hom}(V',T)`$, the [Hom space](grh_space_hom.md) with Gram matrix $`J_T\otimes(J_{V'}^{-1})^{\mathsf T}`$ and frame $`x_T\otimes(x_{V'}^{-1})^{\mathsf T}`$. Its signs are the products of the corresponding target and source signs. Let $`g_1^-`$ be the element for the opposite signs given by the same matrices as $`g_1`$. Let $`u`$ be the element of the adelic unitary group for the signs of $`W`$ that acts in the standard adelic matrix coordinates by $`X\mapsto\mathrm{diag}(g_1^-,g_3)Xg_2^{-1}`$.

We write $`\omega^{(3)}_{a,b}(g_1,g_2,g_3)`$ for the following continuous complex-linear endomorphism of $`\mathcal S(W)`$, with $`\omega_W`$ the Weil representation on that space and all character values viewed as complex scalars.

```math
\omega^{(3)}_{a,b}(g_1,g_2,g_3)
=\bigl[a_V(\det g_2)\,a_{V'}(\det g_1)^{-1}\,
 b_{V'}(\det g_3)\,b_{V''}(\det g_2)^{-1}\,
 \upsilon_{U(1)}(\det g_1)^{r_{V'}}\,
 \upsilon_{U(1)}(\det g_2)^{-r_V}\bigr]\,\omega_W(u).
```

Here each determinant is the componentwise adelic determinant, which takes values in the norm-one group. The space $`\mathcal S(W)`$ is the $`L^1`$ Banach model of the adelic Heisenberg datum for the signs of $`W`$. Its integrable functions satisfy $`f(x)=\int f(y)\beta_W(y,x)e(x-y)\,d\mu(y)`$ for the associated bicharacter $`\beta_W`$, vacuum $`e`$, and vacuum measure $`\mu`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L93-L95)

```lean
/-- The Weil operator of (g₂, g₁ ⊕ g₃) on Hom(V', V⁻ ⊕ V''), times a_V(det g₂) a_{V'}(det g₁)⁻¹
b_{V'}(det g₃) b_{V''}(det g₂)⁻¹ υ(det g₁)^{rk V'} υ(det g₂)^{−rk V}, where a_V = aυ^⌊rk
V/2⌋. -/
noncomputable def tripleWeil := (pairChar (rankTwist a ι) (rankTwist a ι') (.fst g, g.2.1) *
  pairChar (rankTwist b ι') (rankTwist b ι'') g.2 * pairChar (upsilonU1 ^ card ι') (upsilonU1 ^ card
  ι) (g.2.1, g.1)) • (V'.hom (flipSum V V'')).ω (.onHom (g.2.1, .sum (g.1.neg, g.2.2)))
```

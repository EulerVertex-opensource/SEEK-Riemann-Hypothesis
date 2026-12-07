---
type: definition
title: "Rank-twisted finite adelic Weil representation on a Hom space"
status: draft
depends_on: [grh_pair_weil_finite, grh_rank_twist, grh_weil_data, grh_std_form_2, grh_fin_heis_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "liftWeilFin"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "104-104"
  statement_hash: "34ec9f69e095"
  proof_hash: "19c15a708268"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with fixed [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota`$ and $`\iota'`$ be finite index sets with sign vectors $`\varepsilon:\iota\to\mathbb Z^\times`$ and $`\varepsilon':\iota'\to\mathbb Z^\times`$. Let $`V`$ and $`V'`$ be the corresponding spaces with adelic frames. For $`V`$, the data are a matrix $`J_V`$ over $`E`$ and an invertible adelic matrix $`x_V`$, both indexed by $`\iota`$, satisfying $`x_V^*J_Vx_V=J_{\varepsilon,\mathbb A}`$ after embedding the entries of $`J_V`$ into the adeles. The [standard form](grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ is $`\mathrm{diag}(\varepsilon)`$ at every infinite place and the identity at the finite places. The data for $`V'`$ use $`\iota'`$ and $`\varepsilon'`$ in the same way. Here $`*`$ denotes conjugate transpose.

Write $`W=\mathrm{Hom}(V,V')`$ for the space indexed by $`\iota'\times\iota`$, with sign $`\varepsilon'(i')\varepsilon(i)`$ at $`(i',i)`$, Gram matrix $`J_{V'}\otimes (J_V^{-1})^{\mathsf T}`$, and adelic frame $`x_{V'}\otimes(x_V^{-1})^{\mathsf T}`$, where the tensor products are Kronecker products. Its finite part $`\mathcal W_f(W)`$ is the complex linear span in the integrable-function Weil model $`\mathcal S(W)`$ of the vectors $`\varrho_f(z)\varphi^\circ_W`$ as $`z`$ ranges over $`\mathbb A_{E,f}^{\iota'\times\iota}`$, where $`\varphi^\circ_W`$ is the vacuum vector and $`\varrho_f(z)`$ is the [finite Heisenberg operator](grh_fin_heis_op.md) of $`W`$.

Let $`a`$ be a continuous circle-valued character of the norm-one adelic group $`U(1)(\mathbb A_E)`$, trivial on its rational points. Let $`\upsilon_{U(1)}`$ be the restriction of the splitting character in the Weil data to this group, and let
```math
a_V=a\,\upsilon_{U(1)}^{\lfloor |\iota|/2\rfloor},\qquad a_{V'}=a\,\upsilon_{U(1)}^{\lfloor |\iota'|/2\rfloor}
```
be the [rank twists](grh_rank_twist.md) of $`a`$.
For a finite index set $`I`$, let $`G_f(E,I)`$ be the group of invertible $`I`$-indexed matrices $`k`$ over the finite adeles $`\mathbb A_{E,f}`$ with $`k^*k=1`$. Write $`\delta_f(k)=(1,\det k)`$ for its determinant viewed as a norm-one idele with identity at every infinite place. We write $`\omega^f_{a_V,a_{V'}}`$ for the rank-twisted finite adelic Weil representation attached to $`a`$, that is, the [finite adelic Weil representation of the pair](grh_pair_weil_finite.md) for the characters $`a_V,a_{V'}`$: the monoid homomorphism
```math
\omega^f_{a_V,a_{V'}}:G_f(E,\iota)\times G_f(E,\iota')\longrightarrow\mathrm{End}_{\mathbb C}(\mathcal W_f(W))
```
defined by
```math
\omega^f_{a_V,a_{V'}}(g,h)=\left.a_V(\delta_f(h))\,a_{V'}(\delta_f(g))^{-1}\,\omega_W\!\left(1,\,h\otimes(g^{-1})^{\mathsf T}\right)\right|_{\mathcal W_f(W)}.
```
Here $`\omega_W`$ is the Weil representation on $`\mathcal S(W)`$. Its argument has identity archimedean component and finite component induced by $`X\mapsto hXg^{-1}`$ on Hom matrices. The restriction is taken in both domain and codomain. The homomorphism sends the identity pair to the identity endomorphism and multiplication of pairs to composition.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L104-L104)

```lean
/-- The Weil representation of the finite adelic U(V) × U(V') ∋ (g, h) on the finite part 𝒲_f of
Hom(V,V'), twisted by (aυ^⌊rk V/2⌋)(det h) (aυ^⌊rk V'/2⌋)(det g)⁻¹. -/
noncomputable abbrev liftWeilFin := pairWeilFinite V V' (rankTwist a ι) (rankTwist a ι')
```

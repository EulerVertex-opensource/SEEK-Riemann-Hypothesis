---
type: lemma
title: "Equivariance of the arrow product for rank-twisted Weil operators"
status: draft
source:
  kind: note
depends_on: [grh_flip_coords_map_omega, grh_omega_box_prod, grh_star_norm_neg_one_mul_self, grh_hom_signs_sum_target]
uses_definitions: [grh_arrow_product, grh_twisted_pair_weil, grh_rank_twist, grh_triple_weil, grh_pair_weil, grh_weil_data, grh_space_2, grh_aut_char, grh_flip_space, grh_flip_coords, grh_norm_neg_one, grh_std_map]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "arrowProduct_twistedPairWeil"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "133-135"
  statement_hash: "2863a85cbd48"
  proof_hash: "967f189647fc"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota,\iota',\iota''`$ be finite index sets with sign functions $`\varepsilon,\varepsilon',\varepsilon''`$ valued in $`\mathbb Z^\times=\{\pm1\}`$. Let $`V,V',V''`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ with those respective index sets and signs. Each has a Gram matrix over $`E`$ and an adelic frame in which the Gram matrix is the diagonal matrix of signs at every infinite place and the identity at the finite places.

Take $`f\in\mathcal S(\mathrm{Hom}(V,V'))`$ and $`f'\in\mathcal S(\mathrm{Hom}(V',V''))`$ in the corresponding Banach Weil models. Take $`a,b\in\widehat{[U(1)]}`$, the [continuous circle-valued characters](../definitions/grh_aut_char.md) of the norm-one adeles that are trivial on the diagonally embedded norm-one elements of $`E^\times`$. Finally take $`g\in G(E,\varepsilon)`$, $`g'\in G(E,\varepsilon')`$, and $`g''\in G(E,\varepsilon'')`$, where $`G(E,s)`$ is the adelic unitary group of the standard form with signs $`s`$.

Write $`\upsilon_{U(1)}`$ for the restriction of the splitting character to the norm-one adeles. For a character $`d`$ and a space $`S`$ with index set $`I_S`$, write $`d_S=d\,\upsilon_{U(1)}^{\lfloor |I_S|/2\rfloor}`$ for the [rank twist](../definitions/grh_rank_twist.md). For a pair $`(S,T)`$ and group elements $`(u,v)`$ in its source and target groups, let $`\rho_{\mathrm{Hom}}(u,v)`$ denote the unitary action $`X\mapsto vXu^{-1}`$ in standard adelic coordinates. The [rank-twisted Weil representation](../definitions/grh_twisted_pair_weil.md) $`\omega_{\mathbf d}(u,v)`$ of $`(S,T)`$ is the Weil operator $`\omega_{\mathrm{Hom}(S,T)}(\rho_{\mathrm{Hom}}(u,v))`$ multiplied by $`d_S(\det v)d_T(\det u)^{-1}`$; that is, it is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{d_S,d_T}(u,v)`$. Character values act as complex scalars.

Let $`V^-`$ be the [opposite space](../definitions/grh_flip_space.md) of $`V`$ with its prescribed frame, and let $`g^-`$ be $`g`$ viewed in the group with opposite signs. Put $`H=\mathrm{Hom}(V',V^-\oplus V'')`$. The [arrow product](../definitions/grh_arrow_product.md) $`f\star f'`$ is $`Ff\boxtimes f'`$ in $`\mathcal S(H)`$, where $`F`$ is the complex-linear map from $`\mathcal S(\mathrm{Hom}(V,V'))`$ to $`\mathcal S(\mathrm{Hom}(V',V^-))`$ induced by the [adelic coordinate flip](../definitions/grh_flip_coords.md) with the [chosen unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$. Here $`\boxtimes`$ is the box product for the splitting of the target $`V^-\oplus V''`$.

Let $`\omega^{(3)}_{a,b}(g,g',g'')`$ be the [triple Weil operator](../definitions/grh_triple_weil.md) on $`\mathcal S(H)`$, obtained by multiplying $`\omega_H(\rho_{\mathrm{Hom}}(g',\mathrm{diag}(g^-,g'')))`$ by
```math
a_V(\det g')a_{V'}(\det g)^{-1}
b_{V'}(\det g'')b_{V''}(\det g')^{-1}
\upsilon_{U(1)}(\det g)^{|\iota'|}\upsilon_{U(1)}(\det g')^{-|\iota|}.
```
Then
```math
\omega_{\mathbf a}(g,g')f\star\omega_{\mathbf b}(g',g'')f'
= \omega^{(3)}_{a,b}(g,g',g'')(f\star f').
```

## Proof

Set $`H_1=\mathrm{Hom}(V',V^-)`$ and $`H_2=\mathrm{Hom}(V',V'')`$. Write $`\lambda=a_V(\det g')a_{V'}(\det g)^{-1}`$, $`\mu=b_{V'}(\det g'')b_{V''}(\det g')^{-1}`$, and $`\eta=\upsilon_{U(1)}(\det g)^{|\iota'|}\upsilon_{U(1)}(\det g')^{-|\iota|}`$. Unfolding the definitions of $`\omega_{\mathbf a}`$, of the rank twist and of $`\omega_{a,b}`$, and evaluating the pair character, gives $`\lambda`$ and $`\mu`$ as the respective scalar factors of the two rank-twisted operators.

The chosen unit $`c`$ satisfies $`\bar c c=-1`$ [↗](grh_star_norm_neg_one_mul_self.md). Apply the [intertwining of the Weil representation under the adjoint coordinate change](grh_flip_coords_map_omega.md) with source $`V`$, target $`V'`$, and opposite space $`V^-`$. Its pair character has first character $`\upsilon_{U(1)}^{|\iota'|}`$ and second character $`\upsilon_{U(1)}^{|\iota|}`$, evaluated at $`(g',g)`$. Evaluating the pair character gives precisely $`\eta`$. Since the [semilinear transport](../definitions/grh_std_map.md) defining $`F`$ uses the identity on $`\mathbb C`$ as coefficient homomorphism, the map $`F`$ is complex-linear. It follows that
```math
F\bigl(\omega_{\mathbf a}(g,g')f\bigr)
=\lambda\eta\,\omega_{H_1}(\rho_{\mathrm{Hom}}(g',g^-))Ff.
```
The second rank-twisted operator gives $`\omega_{\mathbf b}(g',g'')f'=\mu\,\omega_{H_2}(\rho_{\mathrm{Hom}}(g',g''))f'`$. By complex bilinearity of the box product, the left-hand side of the asserted identity is therefore
```math
\lambda\mu\eta\,\bigl(\omega_{H_1}(\rho_{\mathrm{Hom}}(g',g^-))Ff\boxtimes
\omega_{H_2}(\rho_{\mathrm{Hom}}(g',g''))f'\bigr).
```

To apply [the Weil representation on box products for block-diagonal elements](grh_omega_box_prod.md), use the coordinate bijection from $`(\iota\times\iota')\sqcup(\iota''\times\iota')`$ to $`(\iota\sqcup\iota'')\times\iota'`$ that places each row index in its corresponding summand and leaves the column index unchanged. The signs on the two summands are respectively $`-\varepsilon(i)\varepsilon'(j)`$ and $`\varepsilon''(i'')\varepsilon'(j)`$, which are the restrictions of the signs of $`H`$ under this bijection. This is the [compatibility of Hom signs with a decomposition of the target](grh_hom_signs_sum_target.md). For the matrix condition, write an element of the adelic coordinate space of $`H`$ as a vertically stacked matrix with blocks $`X_1`$ and $`X_2`$. The block-diagonal matrix formula and the action formula for $`\rho_{\mathrm{Hom}}`$ give, in these coordinates,
```math
\mathrm{diag}(g^-,g'')\begin{pmatrix}X_1\\X_2\end{pmatrix}(g')^{-1}
=\begin{pmatrix}g^-X_1(g')^{-1}\\g''X_2(g')^{-1}\end{pmatrix}.
```
Thus the reindexed matrix of $`\rho_{\mathrm{Hom}}(g',\mathrm{diag}(g^-,g''))`$ is block diagonal with blocks the matrices of $`\rho_{\mathrm{Hom}}(g',g^-)`$ and $`\rho_{\mathrm{Hom}}(g',g'')`$, as required. The box product formula now identifies the product inside the parentheses with $`\omega_H(\rho_{\mathrm{Hom}}(g',\mathrm{diag}(g^-,g'')))(Ff\boxtimes f')`$. Finally, $`\lambda\mu\eta`$ is the scalar in $`\omega^{(3)}_{a,b}`$, and $`Ff\boxtimes f'=f\star f'`$ by definition of the arrow product. This gives the stated equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L133-L135)

```lean
lemma arrowProduct_twistedPairWeil g g' g'' : arrowProduct (twistedPairWeil (rankTwist a) (g, g') f)
  (twistedPairWeil (rankTwist b) (g', g'') f') = tripleWeil a b (g, g', g'')
  (arrowProduct f f') := by simp [pairWeil, flipCoords_map_omega]; rw [omega_boxProd]; module; aesop
```

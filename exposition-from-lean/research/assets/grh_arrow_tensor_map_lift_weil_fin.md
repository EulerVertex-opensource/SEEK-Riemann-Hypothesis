---
type: lemma
title: "Equivariance of the arrow tensor map for the finite-adelic Weil actions on two edges"
status: draft
source:
  kind: note
depends_on: [grh_arrow_product_twisted_pair_weil]
uses_definitions: [grh_arrow_tensor, grh_lift_weil_fin, grh_triple_weil, grh_weil_data, grh_space_2, grh_aut_char, grh_pair_weil_finite, grh_rank_twist, grh_arrow_product, grh_pair_weil, grh_twisted_pair_weil]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "arrowTensor_map_liftWeilFin"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "151-153"
  statement_hash: "c433dc43bfaf"
  proof_hash: "c8ab64691017"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota,\iota',\iota''`$ be finite index sets (possibly empty) with sign vectors $`\varepsilon,\varepsilon',\varepsilon''`$ valued in $`\mathbb Z^\times`$. Let $`V,V',V''`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ of these signs, each given by a rational Gram matrix $`J`$ and an adelic frame $`x`$ carrying $`J`$ to the standard form. Let $`a,b\in\widehat{[U(1)]}`$, the [continuous circle-valued characters](../definitions/grh_aut_char.md) of $`U(1)(\mathbb A_E)`$ that are trivial on rational points. Write $`\mathcal W_f(V,V')`$ and $`\mathcal W_f(V',V'')`$ for the finite parts of $`\mathcal S(\mathrm{Hom}(V,V'))`$ and $`\mathcal S(\mathrm{Hom}(V',V''))`$. For all $`a,b`$, all $`t\in\mathcal W_f(V,V')\otimes_{\mathbb C}\mathcal W_f(V',V'')`$, and all $`p\in G_f(E,\iota)`$, $`q\in G_f(E,\iota')`$, $`r\in G_f(E,\iota'')`$:

```math
\star_\otimes\Bigl(\bigl(\omega^f_{a_V,a_{V'}}(p,q)\otimes\omega^f_{b_{V'},b_{V''}}(q,r)\bigr)t\Bigr)
=\omega^{(3)}_{a,b}\bigl((1,p),(1,q),(1,r)\bigr)\,\star_\otimes(t).
```

Here $`\star_\otimes`$ is the [arrow tensor map](../definitions/grh_arrow_tensor.md) and $`\omega^{(3)}_{a,b}`$ is the [triple Weil operator](../definitions/grh_triple_weil.md). Each $`1`$ is the identity archimedean component, so $`(1,p)\in G_\infty\times G_f=G`$. The [rank-twisted finite Weil representation](../definitions/grh_lift_weil_fin.md) $`\omega^f_{a_V,a_{V'}}`$ is by definition the [finite adelic Weil representation](../definitions/grh_pair_weil_finite.md) of $`(V,V')`$ for the [rank twists](../definitions/grh_rank_twist.md) $`a_V=a\,\upsilon_{U(1)}^{\lfloor|\iota|/2\rfloor}`$ and $`a_{V'}=a\,\upsilon_{U(1)}^{\lfloor|\iota'|/2\rfloor}`$. This is a monoid homomorphism $`G_f(E,\iota)\times G_f(E,\iota')\to\mathrm{End}_{\mathbb C}(\mathcal W_f(V,V'))`$, and $`\omega^f_{a_V,a_{V'}}(p,q)`$ is its value at the pair $`(p,q)`$; similarly for $`\omega^f_{b_{V'},b_{V''}}`$ on $`\mathcal W_f(V',V'')`$.

## Proof

Write $`g=(1,p)`$, $`g'=(1,q)`$, $`g''=(1,r)`$.

Step 0 (linearity). The left side is $`\star_\otimes\circ\bigl(\omega^f_{a_V,a_{V'}}(p,q)\otimes\omega^f_{b_{V'},b_{V''}}(q,r)\bigr)`$, a composite of $`\mathbb C`$-linear maps. The right side is $`\omega^{(3)}_{a,b}(g,g',g'')\circ\star_\otimes`$, a continuous linear operator composed with a linear map. Both sides are additive and $`\mathbb C`$-homogeneous in $`t`$. By induction on tensors, it suffices to treat $`t=0`$, sums, and pure tensors.

Step 1 (pure tensors $`f\otimes f'`$).
(i) $`\star_\otimes`$ is the linear map induced on the tensor product by the bilinear [arrow product](../definitions/grh_arrow_product.md) $`\star`$, composed with the tensor product of the inclusions of the finite parts into $`\mathcal S`$. Hence $`\star_\otimes(x\otimes y)=x\star y`$, where $`x`$ and $`y`$ are viewed in $`\mathcal S`$.
(ii) The tensor product of two linear maps acts factorwise: $`\bigl(\omega^f_{a_V,a_{V'}}(p,q)\otimes\omega^f_{b_{V'},b_{V''}}(q,r)\bigr)(f\otimes f')=\omega^f_{a_V,a_{V'}}(p,q)f\otimes\omega^f_{b_{V'},b_{V''}}(q,r)f'`$.
(iii) By the definition of $`\omega^f`$ as a restriction of the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md), applied with the pair $`(V,V')`$ and the characters $`(a_V,a_{V'})`$, the vector $`\omega^f_{a_V,a_{V'}}(p,q)f`$ viewed in $`\mathcal S`$ equals $`\omega_{a_V,a_{V'}}(g,g')f`$. The right side is $`\omega_{\mathbf a}(g,g')f`$, the [rank-twisted Weil representation](../definitions/grh_twisted_pair_weil.md), since $`\omega_{\mathbf a}`$ is by definition $`\omega_{a_V,a_{V'}}`$. In the same way $`\omega^f_{b_{V'},b_{V''}}(q,r)f'`$ viewed in $`\mathcal S`$ equals $`\omega_{\mathbf b}(g',g'')f'`$.
(iv) By (i) to (iii), the left side equals $`\omega_{\mathbf a}(g,g')f\star\omega_{\mathbf b}(g',g'')f'`$.
(v) By the [equivariance of the arrow product for rank-twisted Weil operators](grh_arrow_product_twisted_pair_weil.md), this equals $`\omega^{(3)}_{a,b}(g,g',g'')(f\star f')`$. By (i), that is $`\omega^{(3)}_{a,b}(g,g',g'')\,\star_\otimes(f\otimes f')`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L151-L153)

```lean
lemma arrowTensor_map_liftWeilFin p q r : arrowTensor
  (.map (liftWeilFin a (p, q)) (liftWeilFin b (q, r)) t) = tripleWeil a b ((1, p), (1, q), 1, r)
  (arrowTensor t) := by induction t with simp_all [arrowProduct_twistedPairWeil, -arrowProduct]
```

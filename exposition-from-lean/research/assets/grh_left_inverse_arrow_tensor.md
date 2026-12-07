---
type: lemma
title: "The left inverse of the arrow tensor map recovers every tensor"
status: draft
source:
  kind: note
depends_on: [grh_star_norm_neg_one_mul_self, grh_theta_arrow_product, grh_space_theta_u3f1, grh_data_ext, grh_beta_phi, grh_hom_signs_sum_target, grh_rho_box_prod]
uses_definitions: [grh_arrow_tensor, grh_flip_coords, grh_weil_data, grh_space_2, grh_space_hom, grh_flip_sum, grh_arrow_product, grh_norm_neg_one, grh_std_map]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "leftInverse_arrowTensor"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "137-143"
  statement_hash: "b0fe1f730e46"
  proof_hash: "84c8e82ddb9c"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota,\iota',\iota''`$ be finite index sets, with sign functions $`s,s',s''`$ on the respective sets taking values in $`\mathbb Z^\times=\{1,-1\}`$. Let $`V,V',V''`$ be the corresponding [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md). Each has a Gram matrix over $`E`$ and an invertible adelic frame in which the Gram matrix is diagonal with the specified signs at every infinite place and is the identity at the finite places.

Write $`H_1=\mathrm{Hom}(V,V')`$, $`H_2=\mathrm{Hom}(V',V'')`$, and $`H=\mathrm{Hom}(V',V^-\oplus V'')`$, using the [Hom space](../definitions/grh_space_hom.md) and the [flipped orthogonal sum](../definitions/grh_flip_sum.md) $`V^-\oplus V''`$. For a pointed space $`K`$, let $`\mathcal W_f(K)`$ be the complex span in its Weil model $`\mathcal S(K)`$ of the translates of the vacuum by the finite Heisenberg operators. Let

```math
\star_\otimes\colon \mathcal W_f(H_1)\otimes_{\mathbb C}\mathcal W_f(H_2)\longrightarrow\mathcal S(H)
```

be the [arrow tensor map](../definitions/grh_arrow_tensor.md), the linear map induced by the restriction of the [arrow product](../definitions/grh_arrow_product.md) $`\star`$ to the two finite parts. This bilinear product transports the first datum to $`\mathcal S(\mathrm{Hom}(V',V^-))`$ by the scaled adjoint change of coordinates and then takes the box product with the second datum. Let $`L`$ be the chosen left inverse of $`\star_\otimes`$. For every $`t\in\mathcal W_f(H_1)\otimes_{\mathbb C}\mathcal W_f(H_2)`$,

```math
L\bigl(\star_\otimes(t)\bigr)=t.
```

## Proof

Write $`\mathbb A_E`$ for the adeles of $`E`$, and let $`X_K`$ be the space of adelic vectors indexed by the coordinates of a pointed space $`K`$. For $`a\in\mathcal S(K)`$ and $`x\in X_K`$, write $`a[x]=\theta_K(\varrho_K(x)a)`$. By [adelic evaluation by the theta functional](grh_space_theta_u3f1.md) this is the evaluation used in [extensionality by theta evaluation](grh_data_ext.md). It is linear in $`a`$, and a datum whose evaluations all vanish is zero by extensionality. In particular, the functionals $`\ell_x(a)=a[x]`$ on $`\mathcal W_f(H_1)`$, indexed by $`x\in X_{H_1}`$, separate points.

Put $`H_0=\mathrm{Hom}(V',V^-)`$ and take the coordinate equivalence $`\phi\colon X_{H_0}\to X_{H_1}`$ of the [adelic coordinate flip](../definitions/grh_flip_coords.md), using the [chosen unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$ $`\varepsilon`$, with $`\bar\varepsilon\varepsilon=-1`$ [↗](grh_star_norm_neg_one_mul_self.md). The spaces $`X_{H_0}`$ and $`X_{H_2}`$ have coordinates indexed by $`\iota\times\iota'`$ and $`\iota''\times\iota'`$, respectively. For $`u\in X_{H_0}`$ and $`y\in X_{H_2}`$, let $`w(u,y)\in X_H`$ be the adelic vector given by $`u`$ on the first block and $`y`$ on the second under the distributivity bijection

```math
(\iota\sqcup\iota'')\times\iota'\simeq (\iota\times\iota')\sqcup(\iota''\times\iota').
```

Let $`P\colon\mathcal S(H_1)\to\mathcal S(H_0)`$ be the [semilinear transport](../definitions/grh_std_map.md) for this equivalence, with the identity scalar twist. On the underlying reproducing-model coefficient functions, $`P`$ is pullback by $`\phi`$. It satisfies

```math
\varrho_{H_0}(u)Pa=P\varrho_{H_1}(\phi(u))a.
```

Indeed, if $`p`$ is the model coefficient function of $`a`$, the left side has coefficient at $`v\in X_{H_0}`$ given by $`\beta_{H_0}(u,v)p(\phi(v-u))`$, using the Heisenberg operator on model coefficients. The right side has coefficient $`\beta_{H_1}(\phi(u),\phi(v))p(\phi(v)-\phi(u))`$. These agree by additivity of $`\phi`$ and [preservation of the bicharacter under a standard change of coordinates](grh_beta_phi.md) for the identity twist.

By definition, $`a\star b`$ is the box product of $`Pa`$ and $`b`$. The sign splitting in the [compatibility of Hom signs with a decomposition of the target](grh_hom_signs_sum_target.md) uses the two blocks above. Thus the [equivariance of the box product under adelic Heisenberg operators](grh_rho_box_prod.md) and the pullback identity give

```math
\varrho_H(w(u,y))(a\star b)=\bigl(\varrho_{H_1}(\phi(u))a\bigr)\star\bigl(\varrho_{H_2}(y)b\bigr).
```

By the [factorization of the theta functional on the arrow product](grh_theta_arrow_product.md) there is a single $`\lambda\in\mathbb C^\times`$ such that $`\theta_H(a\star b)=\lambda\theta_{H_1}(a)\theta_{H_2}(b)`$ for all $`a`$ and $`b`$ in the full Weil models. Apply this identity to the translated data in the preceding display. The definition of evaluation gives

```math
(a\star b)[w(u,y)]=\lambda\,a[\phi(u)]\,b[y].
```

Now let $`Z\in\ker\star_\otimes`$. Since the tensor product is algebraic, write $`Z=\sum_{k=1}^{m}a_k\otimes b_k`$ with $`a_k\in\mathcal W_f(H_1)`$ and $`b_k\in\mathcal W_f(H_2)`$. Fix $`x\in X_{H_1}`$ and choose $`u\in X_{H_0}`$ with $`\phi(u)=x`$ by surjectivity of the coordinate equivalence. For every $`y\in X_{H_2}`$, the pure tensor formula for $`\star_\otimes`$ and linearity of evaluation give

```math
0=\star_\otimes(Z)[w(u,y)]=\lambda\sum_{k=1}^{m}\ell_x(a_k)b_k[y].
```

Cancel $`\lambda`$. The sum on the right after cancellation is the evaluation at $`y`$ of $`\sum_{k=1}^{m}\ell_x(a_k)b_k`$, which lies in $`\mathcal W_f(H_2)`$. Since it vanishes at every $`y`$, extensionality makes the datum zero in $`\mathcal S(H_2)`$ and hence in its finite part. This datum is the contraction of $`Z`$ by $`\ell_x`$ on the first factor, since the contraction sends $`a\otimes b`$ to $`\ell_x(a)b`$.

Every contraction in the separating family $`(\ell_x)_{x\in X_{H_1}}`$ therefore vanishes on $`Z`$. Separating linear forms detect zero tensors over a principal ideal domain; this applies because $`\mathbb C`$ is a principal ideal domain and the second factor is a torsion-free complex module. It yields $`Z=0`$. Thus $`\ker\star_\otimes=\{0\}`$, so $`\star_\otimes`$ is injective and its left inverse gives the asserted identity for every $`t`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L137-L143)

```lean
lemma leftInverse_arrowTensor : arrowTensor.leftInverse (arrowTensor t) = t :=
  leftInverse_apply_of_inj (ker_eq_bot'.2 fun t
  ht ↦ tensor_eq_zero_of_separating (f := (θ _ ∘L ϱ _ · |>.1.domRestrict _)) (by aesop) t fun x ↦ by
  obtain ⟨⟨x, ⟨⟩⟩, ⟨⟩⟩ := flipCoords star_normNegOne_mul_self rfl (t := ε) (s := ε').φ.surjective x,
    theta_arrowProduct V V' V''
  ext y; apply_fun (· ((x ⊕ᵥ y) ∘ Equiv.sumProdDistrib ..)) at ht
  rw [← θ_ϱ, t.exists_finset.choose_spec] at *; simp_all [Function.comp_def, ← Finset.mul_sum]) t
```

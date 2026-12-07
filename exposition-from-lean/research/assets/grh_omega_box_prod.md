---
type: lemma
title: "The Weil representation on box products for block-diagonal elements"
status: draft
source:
  kind: note
depends_on: [grh_weil_multiplier_from_blocks, grh_adelic_heis_beta_eq_prod, grh_vacuum_fn_eq_prod, grh_smul_eq_mat_mul_vec, grh_measure_preserving_equiv, grh_weil_model_complete_schwartz_bruhat, grh_norm_apply_le, grh_map_integrated_eq_integral]
uses_definitions: [grh_space_omega, grh_box_prod, grh_space_2, grh_std_form_2, grh_weil_data, grh_adelic_heis, grh_vacuum_fn, grh_orthogonal_sum, grh_vacuum_measure, grh_adelic_action, grh_weil_multiplier, grh_weil_rep, grh_heisenberg_is_vacuum, grh_formalization_conventions, grh_adelic_sum, grh_rep_integrated]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.omega_boxProd"
  module: "Lib.Weil.Construction.DataProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/DataProduct.lean"
  lines: "117-120"
  statement_hash: "92e91e57e44b"
  proof_hash: "b8eb225c1957"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n_2,n_1`$ be finite index sets with respective sign functions $`s,s_2,s_1`$ valued in $`\mathbb Z^\times=\{1,-1\}`$. Fix a bijection $`e:n_1\sqcup n_2\to n`$ satisfying $`s\circ e=s_1\sqcup s_2`$, where the function on the right restricts to $`s_i`$ on $`n_i`$.

Take [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) $`V`$ for $`(E,n,s)`$ and $`V_i`$ for $`(E,n_i,s_i)`$, $`i=1,2`$. Such a space for $`(E,m,t)`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$, both indexed by $`m`$, satisfying $`x^*J_{\mathbb A_E}x=J_{t,\mathbb A}`$, where $`J_{\mathbb A_E}`$ is obtained by applying the [diagonal embedding](../definitions/grh_to_adele_2.md) $`E\to\mathbb A_E`$ entrywise to $`J`$. The [standard form](../definitions/grh_std_form_2.md) $`J_{t,\mathbb A}`$ is $`\mathrm{diag}(t)`$ at every infinite place and the identity over the finite adeles.

Fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$ and take $`g\in G(E,s)`$, $`g_1\in G(E,s_1)`$, and $`g_2\in G(E,s_2)`$, where $`G(E,t)`$ is the adelic unitary group for this standard form. Write $`g_{\mathrm{mat}}`$ for the adelic matrix of $`g`$, and let $`M[e,e]`$ denote the matrix with entries $`M_{e(a),e(b)}`$. Suppose

```math
g_{\mathrm{mat}}[e,e]=\begin{pmatrix}(g_1)_{\mathrm{mat}}&0\\0&(g_2)_{\mathrm{mat}}\end{pmatrix}.
```

For every $`f_1\in\mathcal S(V_1)`$ and $`f_2\in\mathcal S(V_2)`$, one has

```math
\omega_V(g)(f_1\boxtimes f_2)=\bigl(\omega_{V_1}(g_1)f_1\bigr)\boxtimes\bigl(\omega_{V_2}(g_2)f_2\bigr).
```

Here $`\mathcal S`$ denotes the adelic Heisenberg vacuum model, $`\omega_V`$ is its [adelic Weil representation](../definitions/grh_space_omega.md), and $`\boxtimes`$ is the [box product](../definitions/grh_box_prod.md) for the chosen sign-compatible splitting.

## Proof

Put $`W=\mathbb A_E^n`$ and $`W_i=\mathbb A_E^{n_i}`$. The continuous additive isomorphism used in the definition of $`\boxtimes`$ is

```math
\phi:W_1\times W_2\longrightarrow W,\qquad \phi(x_1,x_2)=(x_1\sqcup x_2)\circ e^{-1}.
```

Its inverse restricts $`x\circ e`$ to the two summands. Write $`\beta_s`$ for the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ with signs $`s`$, and $`\varphi^\circ_{\mathbb A,n}`$ for the [adelic vacuum function](../definitions/grh_vacuum_fn.md) on $`W`$. Use the corresponding notation for the two factors. By [the coordinate factorization of the adelic Heisenberg bicharacter](grh_adelic_heis_beta_eq_prod.md) and [the coordinate factorization of the adelic vacuum function](grh_vacuum_fn_eq_prod.md), the bicharacter and vacuum are products of their one-coordinate values. Reindex these products along $`e`$ and split them over the two summands. On each summand the identity $`s\circ e=s_1\sqcup s_2`$ identifies the signs in the bicharacter factors. Thus, for $`x=(x_1,x_2)`$ and $`y=(y_1,y_2)`$,

```math
\beta_s(\phi x,\phi y)=\beta_{s_1}(x_1,y_1)\beta_{s_2}(x_2,y_2),\qquad \varphi^\circ_{\mathbb A,n}(\phi x)=\varphi^\circ_{\mathbb A,n_1}(x_1)\varphi^\circ_{\mathbb A,n_2}(x_2).
```

These are the two product identities required of the [orthogonal sum of Heisenberg data](../definitions/grh_orthogonal_sum.md) $`S`$ used by $`\boxtimes`$, which is its external product $`\boxtimes_S`$. Write $`\mu=\mu_{\mathbb A,n}`$ and $`\mu_i=\mu_{\mathbb A,n_i}`$ ($`i=1,2`$) for the [vacuum Haar measures](../definitions/grh_vacuum_measure.md) on $`W`$ and $`W_i`$.

Each infinite factor $`\mathbb C`$ is locally compact and second countable, and the finite adeles $`\mathbb A_{E,f}`$ are locally compact and second countable (being the restricted product of countably many locally compact second-countable completions with compact open valuation rings, so $`\widehat{\mathcal O}_E`$ is a compact open neighborhood of $`0`$, the countable field $`E`$ is dense, and the subgroups $`N\widehat{\mathcal O}_E`$ for $`N\ge 1`$ form a countable neighborhood basis at $`0`$). Thus $`W,W_1,W_2`$ and $`W_1\times W_2`$ are locally compact, second-countable topological abelian groups; their Borel $`\sigma`$-algebras coincide with product Borel $`\sigma`$-algebras, and their additive Haar measures are $`\sigma`$-finite.

For any Heisenberg pairing $`\beta`$, multiplicativity in each variable and $`|\beta|=1`$ imply $`\beta(z,0)=\beta(0,z)=1`$ for all $`z`$. For any [vacuum](../definitions/grh_heisenberg_is_vacuum.md) $`(H,\nu,q)`$, setting $`y=x=0`$ in the twisted convolution identity and using evenness and reality yields $`\int |q(z)|^2\,d\nu(z)=1`$, so $`|q|^2`$ is $`\nu`$-integrable by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md); setting $`y=x`$ then gives, since the integrand is continuous with modulus $`|q(z)|^2\in L^1(\nu)`$,

```math
|q(x)|^2=\left|\int q(z)\,\beta(z,x)\,\beta(z+x,x)\,q(-z)\,d\nu(z)\right|\le\int |q(z)|^2\,d\nu(z)=1,
```

hence $`|q(x)|\le 1`$ everywhere. Consequently, given two vacua $`(H_a,\nu_a,e_a)`$ and $`(H_b,\nu_b,e_b)`$ on locally compact second-countable groups with $`\sigma`$-finite measures, $`(u,v)\mapsto e_a(u)e_b(v)`$ is a vacuum for the product Heisenberg structure (with bicharacter $`\beta_a\beta_b`$) and product measure $`\nu_a\otimes\nu_b`$: continuity, value $`1`$ at $`0`$, evenness, and reality are immediate, $`(\nu_a\otimes\nu_b)`$-integrability follows from Tonelli's theorem, and in the twisted convolution identity the integrand factors into the continuous twisted convolution integrands for $`e_a`$ and $`e_b`$, bounded in modulus by $`|e_a(z_a)|\in L^1(\nu_a)`$ and $`|e_b(z_b)|\in L^1(\nu_b)`$ respectively, so Fubini's theorem splits the integral into the product $`e_a(y_a)e_a(x_a)e_b(y_b)e_b(x_b)`$. Transporting along an additive homeomorphism $`\psi`$ matching the bicharacters and vacua preserves all six vacuum axioms for the pushforward measure $`\psi_*(\nu_a\otimes\nu_b)`$ by change of variables.

Applying this transport to the [orthogonal sum decomposition](../definitions/grh_adelic_sum.md) $`\Sigma_s`$ (whose underlying additive homeomorphism $`T:\mathbb C^{V_E^\infty\times n}\times\mathbb A_{E,f}^n\to W`$ does not depend on $`s`$, so $`T_*`$ pushes the product of the real and finite measures to $`\mu`$) shows that $`\varphi^\circ_{\mathbb A,n}`$ is a vacuum for $`(\mathsf H_{\mathbb A,s},\mu)`$, and likewise $`\varphi^\circ_{\mathbb A,n_i}`$ is a vacuum for $`(\mathsf H_{\mathbb A,s_i},\mu_i)`$ on $`W_i`$ ($`i=1,2`$). Applying the product-vacuum property to $`(W_1,\mathsf H_{\mathbb A,s_1},\mu_1,\varphi^\circ_{\mathbb A,n_1})`$ and $`(W_2,\mathsf H_{\mathbb A,s_2},\mu_2,\varphi^\circ_{\mathbb A,n_2})`$ shows that $`(x_1,x_2)\mapsto\varphi^\circ_{\mathbb A,n_1}(x_1)\varphi^\circ_{\mathbb A,n_2}(x_2)`$ is a vacuum for the product Heisenberg structure and product additive Haar measure $`\mu_1\otimes\mu_2`$ on $`W_1\times W_2`$. Since $`\phi:W_1\times W_2\to W`$ is an additive homeomorphism matching the vacua and $`W`$ is locally compact and second countable, [vacuum-compatible topological group isomorphisms preserve Haar measures](grh_measure_preserving_equiv.md) gives that $`\phi`$ is measure preserving from $`(W_1\times W_2,\mu_1\otimes\mu_2)`$ to $`(W,\mu)`$, that is, $`\phi_*(\mu_1\otimes\mu_2)=\mu`$.

Since [the adelic unitary action is matrix–vector multiplication](grh_smul_eq_mat_mul_vec.md), the group actions on the underlying adelic vectors are matrix multiplication. For $`a\in n_1\sqcup n_2`$, reindex the matrix-vector sum along $`e`$ to obtain

```math
(g\cdot\phi(x_1,x_2))(e(a))=\sum_{b\in n_1\sqcup n_2}(g_{\mathrm{mat}})_{e(a),e(b)}(x_1\sqcup x_2)(b).
```

For $`a`$ in the first summand the second summand contributes zero, and the first block acts on $`x_1`$. For $`a`$ in the second summand the first summand contributes zero, and the second block acts on $`x_2`$. Since $`e`$ is surjective, this gives $`g\cdot\phi(x_1,x_2)=\phi(g_1\cdot x_1,g_2\cdot x_2)`$ for every pair.

The multiplier of each [adelic multiplier action](../definitions/grh_adelic_action.md) $`\mathcal A_s`$ is the [adelic Weil multiplier](../definitions/grh_weil_multiplier.md) $`\Delta_{\mathbb A}`$. [Block multiplicativity of the Weil multiplier](grh_weil_multiplier_from_blocks.md), applied to the sign compatibility and the assumed matrix identity, gives $`\Delta_{\mathbb A}(g)=\Delta_{\mathbb A}(g_1)\Delta_{\mathbb A}(g_2)`$ for these actions.

We next evaluate the box product pointwise. On $`\mathcal S(V)`$, the maps $`\varrho_1(y_1)=\varrho_V(\phi(y_1,0))`$ and $`\varrho_2(y_2)=\varrho_V(\phi(0,y_2))`$ define Heisenberg representations of $`\mathsf H_{\mathbb A,s_1}`$ and $`\mathsf H_{\mathbb A,s_2}`$ (norm preservation and joint continuity follow from those of $`\varrho_V`$ and continuity of $`\phi`$, while the cocycle law follows from the bicharacter factorization and $`\beta_{s_2}(0,0)=\beta_{s_1}(0,0)=1`$). By definition of $`\boxtimes`$ and the [integrated form](../definitions/grh_rep_integrated.md), for every $`u_1\in\mathcal S(V_1)`$ and $`u_2\in\mathcal S(V_2)`$ we have $`u_1\boxtimes u_2=I_{\varrho_1}(u_1)h`$ with $`h=I_{\varrho_2}(u_2)\varphi^\circ_V\in\mathcal S(V)`$. By part 1 of [completeness of the vacuum model](grh_weil_model_complete_schwartz_bruhat.md), $`\mathcal S(V)`$ is complete, and for every $`z\in W`$ the evaluation functional $`\mathrm{ev}_z:\mathcal S(V)\to\mathbb C`$, $`u\mapsto u(z)`$, is bounded and linear by [pointwise evaluation is bounded by the model norm](grh_norm_apply_le.md). Fix $`x=\phi(x_1,x_2)\in W`$. Applying [continuous linear maps commute with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) first to $`\mathrm{ev}_x`$ on $`I_{\varrho_1}(u_1)h`$ and then, for each $`y_1\in W_1`$, to $`\mathrm{ev}_{x-\phi(y_1,0)}`$ on $`I_{\varrho_2}(u_2)\varphi^\circ_V`$ gives

```math
(u_1\boxtimes u_2)(\phi(x_1,x_2))=\int_{W_1} u_1(y_1)\,\beta_s(\phi(y_1,0),\phi(x_1,x_2))\,h(\phi(x_1-y_1,x_2))\,d\mu_1(y_1)
```

with

```math
h(\phi(x_1-y_1,x_2))=\int_{W_2} u_2(y_2)\,\beta_s(\phi(0,y_2),\phi(x_1-y_1,x_2))\,\varphi^\circ_{\mathbb A,n}(\phi(x_1-y_1,x_2-y_2))\,d\mu_2(y_2).
```

Using the bicharacter and vacuum factorizations together with $`\beta_{s_2}(0,x_2)=\beta_{s_1}(0,x_1-y_1)=1`$, the inner integral becomes

```math
\varphi^\circ_{\mathbb A,n_1}(x_1-y_1)\int_{W_2} u_2(y_2)\,\beta_{s_2}(y_2,x_2)\,\varphi^\circ_{\mathbb A,n_2}(x_2-y_2)\,d\mu_2(y_2)=\varphi^\circ_{\mathbb A,n_1}(x_1-y_1)\,u_2(x_2)
```

by the reproducing identity for $`u_2\in\mathcal S(V_2)`$. Substituting this into the outer integral and pulling out $`u_2(x_2)`$ yields, by the reproducing identity for $`u_1\in\mathcal S(V_1)`$,

```math
(u_1\boxtimes u_2)(\phi(x_1,x_2))=u_2(x_2)\int_{W_1} u_1(y_1)\,\beta_{s_1}(y_1,x_1)\,\varphi^\circ_{\mathbb A,n_1}(x_1-y_1)\,d\mu_1(y_1)=u_1(x_1)\,u_2(x_2).
```

Now consider the [Weil representation](../definitions/grh_weil_rep.md) $`\omega_V=\omega_{\mathcal A_s}`$. Because the action $`y\mapsto g\cdot y`$ in $`\mathcal A_s`$ is continuous, additive, and preserves $`\beta_s`$, the family $`\varrho_{V,g}(y)=\varrho_V(g\cdot y)`$ is a Heisenberg representation of $`\mathsf H_{\mathbb A,s}`$ on $`\mathcal S(V)`$, and $`\omega_V(g)u=\Delta_{\mathbb A}(g)\,I_{\varrho_{V,g}}(u)\varphi^\circ_V`$ for every $`u\in\mathcal S(V)`$. Applying [continuous linear maps commute with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) to $`\mathrm{ev}_x`$ gives

```math
(\omega_V(g)u)(x)=\Delta_{\mathbb A}(g)\int_W u(y)\,\beta_s(g\cdot y,x)\,\varphi^\circ_{\mathbb A,n}(x-g\cdot y)\,d\mu(y),
```

and the analogous formulas hold for $`\omega_{V_1}(g_1)f_1`$ and $`\omega_{V_2}(g_2)f_2`$ on $`W_1`$ and $`W_2`$.

Take $`u=f_1\boxtimes f_2`$ and $`x=\phi(x_1,x_2)`$, and set $`F(y)=(f_1\boxtimes f_2)(y)\,\beta_s(g\cdot y,x)\,\varphi^\circ_{\mathbb A,n}(x-g\cdot y)`$. By the pointwise box-product formula, the block-action identity $`g\cdot\phi(y_1,y_2)=\phi(g_1\cdot y_1,g_2\cdot y_2)`$, additivity of $`\phi`$, and the bicharacter and vacuum factorizations, we have $`F(\phi(y_1,y_2))=F_1(y_1)F_2(y_2)`$, where

```math
F_i(y_i)=f_i(y_i)\,\beta_{s_i}(g_i\cdot y_i,x_i)\,\varphi^\circ_{\mathbb A,n_i}(x_i-g_i\cdot y_i)\qquad(i=1,2).
```

Each $`f_i\in\mathcal S(V_i)`$ is $`\mu_i`$-integrable, the factors $`y_i\mapsto\beta_{s_i}(g_i\cdot y_i,x_i)`$ and $`y_i\mapsto\varphi^\circ_{\mathbb A,n_i}(x_i-g_i\cdot y_i)`$ are continuous, and $`|\beta_{s_i}|=1`$ and $`|\varphi^\circ_{\mathbb A,n_i}|\le 1`$. Hence $`|F_i(y_i)|\le |f_i(y_i)|`$, so $`F_i\in L^1(\mu_i)`$, and by Tonelli's theorem for the $`\sigma`$-finite measures $`\mu_1,\mu_2`$ the product $`(y_1,y_2)\mapsto F_1(y_1)F_2(y_2)`$ is $`(\mu_1\otimes\mu_2)`$-integrable with $`|F_1(y_1)F_2(y_2)|\le |f_1(y_1)|\,|f_2(y_2)|`$. Since $`\phi:W_1\times W_2\to W`$ is a homeomorphism with $`\phi_*(\mu_1\otimes\mu_2)=\mu`$, $`F`$ is $`\mu`$-integrable, and change of variables along $`\phi`$, Fubini's theorem, and the multiplier identity $`\Delta_{\mathbb A}(g)=\Delta_{\mathbb A}(g_1)\Delta_{\mathbb A}(g_2)`$ give

```math
\begin{aligned}
\bigl(\omega_V(g)(f_1\boxtimes f_2)\bigr)(\phi(x_1,x_2))
&=\Delta_{\mathbb A}(g)\int_{W_1\times W_2} F_1(y_1)F_2(y_2)\,d(\mu_1\otimes\mu_2)(y_1,y_2)\\
&=\left(\Delta_{\mathbb A}(g_1)\int_{W_1} F_1(y_1)\,d\mu_1(y_1)\right)\left(\Delta_{\mathbb A}(g_2)\int_{W_2} F_2(y_2)\,d\mu_2(y_2)\right)\\
&=\bigl(\omega_{V_1}(g_1)f_1\bigr)(x_1)\,\bigl(\omega_{V_2}(g_2)f_2\bigr)(x_2)\\
&=\Bigl(\bigl(\omega_{V_1}(g_1)f_1\bigr)\boxtimes\bigl(\omega_{V_2}(g_2)f_2\bigr)\Bigr)(\phi(x_1,x_2)),
\end{aligned}
```

where the last step applies the pointwise box-product formula to $`\omega_{V_1}(g_1)f_1\in\mathcal S(V_1)`$ and $`\omega_{V_2}(g_2)f_2\in\mathcal S(V_2)`$. Since $`\phi`$ is surjective, the two elements of $`\mathcal S(V)`$ agree at every $`x\in W`$, which proves $`\omega_V(g)(f_1\boxtimes f_2)=(\omega_{V_1}(g_1)f_1)\boxtimes(\omega_{V_2}(g_2)f_2)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/DataProduct.lean#L117-L120)

```lean
/-- If the matrix of g is block diagonal with blocks g₁, g₂ for a sign-compatible splitting of
the coordinates, then ω(g)(f₁ ⊠ f₂) = ω(g₁)f₁ ⊠ ω(g₂)f₂. -/
lemma Space.omega_boxProd f₁ f₂ : V.ω g (boxProd hs f₁ f₂) =
  boxProd hs (V₁.ω g₁ f₁) (V₂.ω g₂ f₂) := by
  apply_rules [weilRep_tmul, weilMultiplier_fromBlocks]
  ext1; erw [e.eq_comp_symm, ← submatrix_mulVec_equiv, h, fromBlocks_mulVec]; aesop
```

---
type: lemma
title: "Compatibility of the Adelic Box Product with Integrated Heisenberg Actions"
status: draft
source:
  kind: note
depends_on: [grh_real_signs_comp_split, grh_rho_box_prod, grh_weil_model_complete_schwartz_bruhat, grh_norm_apply_le, grh_map_integrated_eq_integral, grh_integrable_mul_kernel]
uses_definitions: [grh_box_prod, grh_integrated, grh_real_box_prod, grh_real_vec_2, grh_real_coord_sum, grh_space_2, grh_weil_data, grh_fock_space, grh_real_heis, grh_model_eval]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.boxProd_integrated"
  module: "Lib.Weil.Construction.DataProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/DataProduct.lean"
  lines: "98-102"
  statement_hash: "c841f2e185e5"
  proof_hash: "7806933f1991"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n_2,n_1`$ be finite index sets with sign maps $`s,s_2,s_1`$ taking values in $`\mathbb Z^\times=\{1,-1\}`$. Let $`e:n_1\sqcup n_2\to n`$ be a bijection, and write $`e_a:n_a\to n`$ for its restriction to summand $`a`$. Assume $`s\circ e=s_1\sqcup s_2`$, so $`s(e_a(i))=s_a(i)`$ on both summands. Choose [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) $`V,V_1,V_2`$ for $`(E,n,s)`$, $`(E,n_1,s_1)`$, and $`(E,n_2,s_2)`$, respectively, and fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Each such space consists of a matrix over $`E`$ and an invertible adelic matrix giving its standard Gram matrix, with the indicated signs at the infinite places and the identity at the finite places.

Write $`V_E^\infty`$ for the set of infinite places of $`E`$. For an index set $`m`$ with sign map $`t`$, let $`\mathcal F_t`$ be the [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_{t_\infty}`$, the reproducing model of the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_{t_\infty}`$ on $`\mathbb C^{V_E^\infty\times m}`$ with signs $`t_\infty(w,i)=t(i)`$, vacuum $`z\mapsto \exp(-\|z\|^2/2)`$, and measure $`\pi^{-|V_E^\infty\times m|}`$ times Lebesgue measure. For a space $`U`$ for $`(E,m,t)`$, write $`\mathcal S(U)`$ for the adelic vacuum reproducing Banach space on $`\mathbb A_E^m`$ and $`I_U(v)f`$ for the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md), with $`v\in \mathcal F_t`$ and $`f\in\mathcal S(U)`$.

Let $`(c_1,c_2)\mapsto c_1\boxtimes c_2`$ be the [adelic box product](../definitions/grh_box_prod.md) from $`\mathcal S(V_1)\times\mathcal S(V_2)`$ to $`\mathcal S(V)`$ for $`e`$. Let $`(v_1,v_2)\mapsto v_1\boxtimes_\infty v_2`$ from $`\mathcal F_{s_1}\times\mathcal F_{s_2}`$ to $`\mathcal F_s`$ be the [real box product](../definitions/grh_real_box_prod.md) for the induced bijection $`(V_E^\infty\times n_1)\sqcup(V_E^\infty\times n_2)\to V_E^\infty\times n`$, which sends $`(w,i)`$ in summand $`a`$ to $`(w,e_a(i))`$. This bijection preserves the lifted signs because $`s\circ e=s_1\sqcup s_2`$, as in [the splitting of coordinate signs](grh_real_signs_comp_split.md). For every $`v_1\in \mathcal F_{s_1}`$, $`v_2\in \mathcal F_{s_2}`$, $`f_1\in\mathcal S(V_1)`$, and $`f_2\in\mathcal S(V_2)`$, one has the following equality in $`\mathcal S(V)`$.

```math
\bigl(I_{V_1}(v_1)f_1\bigr)\boxtimes\bigl(I_{V_2}(v_2)f_2\bigr)
= I_V\bigl(v_1\boxtimes_\infty v_2\bigr)(f_1\boxtimes f_2).
```

## Proof

Write $`W=\mathbb C^{V_E^\infty\times n}`$, $`W_1=\mathbb C^{V_E^\infty\times n_1}`$, and $`W_2=\mathbb C^{V_E^\infty\times n_2}`$, with Fock measures $`\mu,\mu_1,\mu_2`$, Gaussian vacua $`\varphi^\circ_\infty,\varphi^\circ_{\infty,1},\varphi^\circ_{\infty,2}`$, and bicharacters $`\beta_s,\beta_{s_1},\beta_{s_2}`$ for the lifted signs $`s_\infty,s_{1,\infty},s_{2,\infty}`$. Let $`\tilde e\colon(V_E^\infty\times n_1)\sqcup(V_E^\infty\times n_2)\to V_E^\infty\times n`$ be the induced sign-preserving bijection from the statement, and let $`\phi_\infty\colon W_1\times W_2\to W`$, $`\phi_\infty(y_1,y_2)=(y_1\sqcup y_2)\circ\tilde e^{-1}`$, be the coordinate gluing isomorphism of the [orthogonal sum](../definitions/grh_real_coord_sum.md) $`\Sigma^\infty_{\tilde e}`$.

We first derive the pointwise identity $`(v_1\boxtimes_\infty v_2)(\phi_\infty(y_1,y_2))=v_1(y_1)\,v_2(y_2)`$ from the defining iterated integral of the [real box product](../definitions/grh_real_box_prod.md):

```math
v_1\boxtimes_\infty v_2
=\int_{W_1} v_1(a_1)\,\varrho_s\bigl(\phi_\infty(a_1,0)\bigr)u\,d\mu_1(a_1),
\qquad
u=\int_{W_2} v_2(a_2)\,\varrho_s\bigl(\phi_\infty(0,a_2)\bigr)\varphi^\circ_\infty\,d\mu_2(a_2),
```

where $`\varrho_s`$ is the Heisenberg representation on $`\mathcal F_s`$. The spaces $`W,W_1,W_2`$ are second-countable topological abelian groups with their Borel $`\sigma`$-algebras, $`\mathcal F_s`$ is complete by part 1 of [completeness of the vacuum model](grh_weil_model_complete_schwartz_bruhat.md), and $`\mathbb C`$ is complete. By the [orthogonal sum](../definitions/grh_real_coord_sum.md) $`\Sigma^\infty_{\tilde e}`$, $`\phi_\infty`$ splits both the bicharacter and the Gaussian vacuum by blocks:

```math
\beta_s\bigl(\phi_\infty(a_1,a_2),\phi_\infty(b_1,b_2)\bigr)=\beta_{s_1}(a_1,b_1)\,\beta_{s_2}(a_2,b_2),
\qquad
\varphi^\circ_\infty\bigl(\phi_\infty(a_1,a_2)\bigr)=\varphi^\circ_{\infty,1}(a_1)\,\varphi^\circ_{\infty,2}(a_2).
```

Since $`\beta_{s_j}(0,\cdot)=1`$, the maps $`a_1\mapsto\varrho_s(\phi_\infty(a_1,0))`$ and $`a_2\mapsto\varrho_s(\phi_\infty(0,a_2))`$ are isometric, strongly continuous Heisenberg representations of $`\mathrm{Heis}_{s_{1,\infty}}`$ and $`\mathrm{Heis}_{s_{2,\infty}}`$ on $`\mathcal F_s`$. For every $`z\in W`$, [pointwise evaluation is bounded by the model norm](grh_norm_apply_le.md) ($`|w(z)|\le\|w\|`$), so [continuous point evaluation](../definitions/grh_model_eval.md) $`\mathrm{ev}_z\colon\mathcal F_s\to\mathbb C`$, $`w\mapsto w(z)`$, is a bounded complex-linear functional.

Fix $`(y_1,y_2)\in W_1\times W_2`$ and put $`y=\phi_\infty(y_1,y_2)`$. Passing $`\mathrm{ev}_y`$ through the outer Bochner integral via [commutativity of continuous linear maps with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) gives

```math
(v_1\boxtimes_\infty v_2)(y)
=\int_{W_1} v_1(a_1)\,\bigl(\varrho_s(\phi_\infty(a_1,0))u\bigr)(y)\,d\mu_1(a_1).
```

Using the Heisenberg action formula $`(\varrho_s(a)w)(z)=\beta_s(a,z)\,w(z-a)`$, additivity of $`\phi_\infty`$, block factorization of $`\beta_s`$, and $`\beta_{s_2}(0,y_2)=1`$, we obtain

```math
\bigl(\varrho_s(\phi_\infty(a_1,0))u\bigr)\bigl(\phi_\infty(y_1,y_2)\bigr)
=\beta_{s_1}(a_1,y_1)\,\mathrm{ev}_{\phi_\infty(y_1-a_1,y_2)}(u).
```

Passing $`\mathrm{ev}_{\phi_\infty(y_1-a_1,y_2)}`$ through the inner Bochner integral defining $`u`$ via [commutativity of continuous linear maps with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) again, and applying the action formula, additivity of $`\phi_\infty`$, and the block factorizations of $`\beta_s`$ (with $`\beta_{s_1}(0,y_1-a_1)=1`$) and $`\varphi^\circ_\infty`$, yields

```math
\begin{aligned}
\mathrm{ev}_{\phi_\infty(y_1-a_1,y_2)}(u)
&=\int_{W_2} v_2(a_2)\,\beta_s\bigl(\phi_\infty(0,a_2),\phi_\infty(y_1-a_1,y_2)\bigr)\,\varphi^\circ_\infty\bigl(\phi_\infty(y_1-a_1,y_2-a_2)\bigr)\,d\mu_2(a_2)\\
&=\varphi^\circ_{\infty,1}(y_1-a_1)\int_{W_2} v_2(a_2)\,\beta_{s_2}(a_2,y_2)\,\varphi^\circ_{\infty,2}(y_2-a_2)\,d\mu_2(a_2)\\
&=\varphi^\circ_{\infty,1}(y_1-a_1)\,v_2(y_2),
\end{aligned}
```

where the reproducing integrand is $`\mu_2`$-integrable by [multiplication by the vacuum kernel preserves integrability](grh_integrable_mul_kernel.md) (so the $`a_2`$-independent factor $`\varphi^\circ_{\infty,1}(y_1-a_1)`$ pulls out) and the inner integral equals $`v_2(y_2)`$ by the reproducing identity for $`v_2\in\mathcal F_{s_2}`$. Substituting this into the outer integral, pulling out $`v_2(y_2)`$ (using [multiplication by the vacuum kernel preserves integrability](grh_integrable_mul_kernel.md) for $`v_1`$), and applying the reproducing identity for $`v_1\in\mathcal F_{s_1}`$ gives

```math
(v_1\boxtimes_\infty v_2)\bigl(\phi_\infty(y_1,y_2)\bigr)
=v_2(y_2)\int_{W_1} v_1(a_1)\,\beta_{s_1}(a_1,y_1)\,\varphi^\circ_{\infty,1}(y_1-a_1)\,d\mu_1(a_1)
=v_1(y_1)\,v_2(y_2).
```

Now write $`R(y)=\varrho_V(\Sigma_s(y,0))`$ for the archimedean Heisenberg representation on $`\mathcal S(V)`$ used in $`I_V`$, and set $`R_1(y_1)=R(\phi_\infty(y_1,0))`$ and $`R_2(y_2)=R(\phi_\infty(0,y_2))`$. Because $`\phi_\infty`$ is a coordinate permutation of $`\mathbb C^{V_E^\infty\times n_1}\times\mathbb C^{V_E^\infty\times n_2}\cong\mathbb C^{V_E^\infty\times n}`$ and $`|V_E^\infty\times n_1|+|V_E^\infty\times n_2|=|V_E^\infty\times n|`$, $`\phi_\infty`$ carries $`\mu_1\times\mu_2`$ to $`\mu`$. Moreover, $`\phi_\infty(y_1,y_2)=\phi_\infty(y_1,0)+\phi_\infty(0,y_2)`$ and $`\beta_s(\phi_\infty(y_1,0),\phi_\infty(0,y_2))=\beta_{s_1}(y_1,0)\,\beta_{s_2}(0,y_2)=1`$, so the Heisenberg relation for $`R`$ gives $`R(\phi_\infty(y_1,y_2))=R_1(y_1)R_2(y_2)`$. Changing variables along $`\phi_\infty`$ and substituting $`(v_1\boxtimes_\infty v_2)(\phi_\infty(y_1,y_2))=v_1(y_1)\,v_2(y_2)`$ therefore yields

```math
I_V(v_1\boxtimes_\infty v_2)(f_1\boxtimes f_2)
=\int_{W_1\times W_2} v_1(y_1)\,v_2(y_2)\,R_1(y_1)R_2(y_2)(f_1\boxtimes f_2)\,d(\mu_1\times\mu_2)(y_1,y_2).
```

The integrand is strongly measurable and, since $`R_1`$ and $`R_2`$ are isometric, its norm is $`|v_1(y_1)|\,|v_2(y_2)|\,\|f_1\boxtimes f_2\|`$, which is $`(\mu_1\times\mu_2)`$-integrable because $`v_1\in L^1(\mu_1)`$ and $`v_2\in L^1(\mu_2)`$. Applying Fubini's theorem and pulling the bounded linear operator $`R_1(y_1)`$ out of the inner integral via [commutativity of continuous linear maps with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) (with $`\mathcal S(V)`$ complete by part 1 of [completeness of the vacuum model](grh_weil_model_complete_schwartz_bruhat.md)) gives

```math
I_V(v_1\boxtimes_\infty v_2)(f_1\boxtimes f_2)
=\int_{W_1} v_1(y_1)\,R_1(y_1)\!\left(\int_{W_2} v_2(y_2)\,R_2(y_2)(f_1\boxtimes f_2)\,d\mu_2(y_2)\right)d\mu_1(y_1).
```

By [equivariance of the box product under adelic Heisenberg operators](grh_rho_box_prod.md), evaluating at $`\Sigma_s(\phi_\infty(0,y_2),0)`$ (whose restriction along $`e_1`$ is $`0`$ and along $`e_2`$ is $`\Sigma_{s_2}(y_2,0)`$) and using $`\varrho_{V_1}(0)=\mathrm{id}`$ gives $`R_2(y_2)(f_1\boxtimes g_2)=f_1\boxtimes\bigl(\varrho_{V_2}(\Sigma_{s_2}(y_2,0))g_2\bigr)`$ for every $`g_2\in\mathcal S(V_2)`$; similarly, $`R_1(y_1)(g_1\boxtimes g_2)=\bigl(\varrho_{V_1}(\Sigma_{s_1}(y_1,0))g_1\bigr)\boxtimes g_2`$ for all $`g_1\in\mathcal S(V_1)`$ and $`g_2\in\mathcal S(V_2)`$. Because the [adelic box product](../definitions/grh_box_prod.md) is continuous and complex-linear in each argument, applying [commutativity of continuous linear maps with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) first to $`g_2\mapsto f_1\boxtimes g_2`$ and then to $`g_1\mapsto g_1\boxtimes\bigl(I_{V_2}(v_2)f_2\bigr)`$ identifies the inner integral with $`f_1\boxtimes\bigl(I_{V_2}(v_2)f_2\bigr)`$ and the outer integral with $`\bigl(I_{V_1}(v_1)f_1\bigr)\boxtimes\bigl(I_{V_2}(v_2)f_2\bigr)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/DataProduct.lean#L98-L102)

```lean
lemma Space.boxProd_integrated v₁ v₂ f₁ f₂ : boxProd hs (V₁.integrated v₁ f₁)
  (V₂.integrated v₂ f₂) = V.integrated (realBoxProd (realSigns_comp_split hs) v₁ v₂)
  (boxProd hs f₁ f₂) := by erw [map_integrated _ ((boxProd hs).flip _),
  map_integrated _ (boxProd hs _), eq_comm, integrated_tmul] <;>
  simp [left, right, rho_boxProd, realVec, realCoordSum, comp_def, ← Pi.zero_def, ← Prod.zero_eq_mk]
```

---
type: lemma
title: "Equivariance of the box product under adelic Heisenberg operators"
status: draft
source:
  kind: note
depends_on: [grh_adelic_heis_beta_eq_prod, grh_vacuum_fn_eq_prod, grh_weil_model_complete_schwartz_bruhat, grh_norm_apply_le, grh_map_integrated_eq_integral, grh_integrable_mul_kernel]
uses_definitions: [grh_space_u3f1, grh_box_prod, grh_space_2, grh_std_form_2, grh_weil_data, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_vac_elem, grh_rep_integrated, grh_heis_rep, grh_model_eval]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.rho_boxProd"
  module: "Lib.Weil.Construction.DataProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/DataProduct.lean"
  lines: "85-86"
  statement_hash: "7342795e818d"
  proof_hash: "7ec7b1d5dd9f"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n,n_2,n_1`$ be finite index sets with sign functions $`s:n\to\mathbb Z^\times`$, $`s_2:n_2\to\mathbb Z^\times`$, and $`s_1:n_1\to\mathbb Z^\times`$, where $`\mathbb Z^\times=\{1,-1\}`$. Let $`e:n_1\sqcup n_2\simeq n`$ be a bijection, and assume $`s\circ e=s_1\oplus s_2`$, where $`s_1\oplus s_2`$ agrees with $`s_i`$ on the $`i`$th summand. Write $`\iota_i:n_i\to n_1\sqcup n_2`$ for the two inclusions.

Let $`V`$, $`V_1`$, and $`V_2`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$, $`(E,n_1,s_1)`$, and $`(E,n_2,s_2)`$, respectively. Such a space for $`(E,m,t)`$ consists of a matrix $`J`$ over $`E`$ indexed by $`m\times m`$ and an invertible adelic matrix $`P`$ satisfying $`P^*J_{\mathbb A}P=J_{t,\mathbb A}`$, with $`J_{\mathbb A}`$ obtained by entrywise adelic embedding and the [standard form](../definitions/grh_std_form_2.md) $`J_{t,\mathbb A}`$ equal to $`\mathrm{diag}(t)`$ at the infinite places and to the identity at the finite places. Fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Write $`\mathcal S(V)`$ and $`\mathcal S(V_i)`$ for the corresponding adelic Heisenberg vacuum models, $`\varrho_V`$ and $`\varrho_{V_i}`$ for their [Heisenberg operators](../definitions/grh_space_u3f1.md), and $`\boxtimes`$ for the [box product](../definitions/grh_box_prod.md) determined by $`e`$.

For every $`x:n\to\mathbb A_E`$, $`f_1\in\mathcal S(V_1)`$, and $`f_2\in\mathcal S(V_2)`$, the following equality holds in $`\mathcal S(V)`$.

```math
\varrho_V(x)(f_1\boxtimes f_2)
=\bigl(\varrho_{V_1}(x\circ e\circ\iota_1)f_1\bigr)
\boxtimes
\bigl(\varrho_{V_2}(x\circ e\circ\iota_2)f_2\bigr).
```

## Proof

Put $`W=\mathbb A_E^n`$, $`W_1=\mathbb A_E^{n_1}`$, and $`W_2=\mathbb A_E^{n_2}`$, and let $`\phi\colon W_1\times W_2\to W`$ be the continuous additive isomorphism $`\phi(z_1,z_2)=(z_1\oplus z_2)\circ e^{-1}`$ used in the [box product](../definitions/grh_box_prod.md), whose inverse is $`\phi^{-1}(z)=(z\circ e\circ\iota_1,z\circ e\circ\iota_2)`$. Write $`\beta`$, $`\beta_1`$, $`\beta_2`$ for the bicharacters of the [adelic Heisenberg data](../definitions/grh_adelic_heis.md) for $`(n,s)`$, $`(n_1,s_1)`$, $`(n_2,s_2)`$; $`g`$, $`g_1`$, $`g_2`$ for the corresponding [adelic vacuum functions](../definitions/grh_vacuum_fn.md); and $`\mu`$, $`\mu_1`$, $`\mu_2`$ for the corresponding [vacuum Haar measures](../definitions/grh_vacuum_measure.md). By [coordinate factorization of the adelic Heisenberg bicharacter](grh_adelic_heis_beta_eq_prod.md) and [coordinate factorization of the adelic vacuum function](grh_vacuum_fn_eq_prod.md), reindexing the finite products over $`n`$ along $`e`$ and splitting over $`n_1\sqcup n_2`$ using $`s\circ e=s_1\oplus s_2`$ yields, for all $`u_1,v_1\in W_1`$ and $`u_2,v_2\in W_2`$,

```math
\beta\bigl(\phi(u_1,u_2),\phi(v_1,v_2)\bigr)=\beta_1(u_1,v_1)\,\beta_2(u_2,v_2),
\qquad
g\bigl(\phi(u_1,u_2)\bigr)=g_1(u_1)\,g_2(u_2).
```

We first show that for arbitrary $`v_1\in\mathcal S(V_1)`$, $`v_2\in\mathcal S(V_2)`$, and $`(z_1,z_2)\in W_1\times W_2`$,

```math
(v_1\boxtimes v_2)\bigl(\phi(z_1,z_2)\bigr)=v_1(z_1)\,v_2(z_2).
```

By definition of the [box product](../definitions/grh_box_prod.md),

```math
v_1\boxtimes v_2=I_{R_1}(v_1)\bigl(I_{R_2}(v_2)\,\varphi^\circ_V\bigr)
=\int_{W_1} v_1(y_1)\,R_1(y_1)\!\left(\int_{W_2} v_2(y_2)\,R_2(y_2)\varphi^\circ_V\,d\mu_2(y_2)\right)d\mu_1(y_1),
```

where $`\varphi^\circ_V\in\mathcal S(V)`$ is the [vacuum element](../definitions/grh_vac_elem.md) with underlying function $`g`$, $`R_1(y_1)=\varrho_V(\phi(y_1,0))`$, $`R_2(y_2)=\varrho_V(\phi(0,y_2))`$, and $`I_{R_i}`$ is the [integrated form](../definitions/grh_rep_integrated.md). Because $`\varrho_V`$ is the [adelic Heisenberg representation](../definitions/grh_heis_rep.md) on $`\mathcal S(V)`$ and $`\phi`$ is a continuous additive homomorphism, the bicharacter factorization together with $`\beta_i(0,\cdot)=1`$ (from multiplicativity of $`\beta_i`$ in its first argument and $`|\beta_i|=1`$) gives $`R_1(y_1)R_1(y_1')=\beta_1(y_1,y_1')R_1(y_1+y_1')`$ and $`R_2(y_2)R_2(y_2')=\beta_2(y_2,y_2')R_2(y_2+y_2')`$; both $`R_1`$ and $`R_2`$ preserve the norm and are jointly continuous, so they are Heisenberg representations of the factor data on $`\mathcal S(V)`$. Moreover, $`W`$, $`W_1`$, and $`W_2`$ are second-countable topological abelian groups with their Borel $`\sigma`$-algebras, $`\mathcal S(V)`$ is complete by part 1 of [completeness of the vacuum model](grh_weil_model_complete_schwartz_bruhat.md), and $`\mathbb C`$ is complete. For every $`w\in W`$, [pointwise evaluation is bounded by the model norm](grh_norm_apply_le.md) ($`|u(w)|\le\|u\|`$), so [continuous point evaluation](../definitions/grh_model_eval.md) $`\mathrm{ev}_w\colon\mathcal S(V)\to\mathbb C`$, $`u\mapsto u(w)`$, is a bounded complex-linear functional.

Fix $`z=\phi(z_1,z_2)\in W`$. Applying [commutativity of continuous linear maps with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) to $`\mathrm{ev}_z`$ and $`I_{R_1}(v_1)(I_{R_2}(v_2)\varphi^\circ_V)`$ gives

```math
(v_1\boxtimes v_2)(z)
=\int_{W_1} v_1(y_1)\,\bigl(R_1(y_1)(I_{R_2}(v_2)\varphi^\circ_V)\bigr)(z)\,d\mu_1(y_1).
```

For each $`y_1\in W_1`$, the action formula $`(\varrho_V(a)u)(b)=\beta(a,b)\,u(b-a)`$, additivity of $`\phi`$, the bicharacter factorization, and $`\beta_2(0,z_2)=1`$ give

```math
\bigl(R_1(y_1)(I_{R_2}(v_2)\varphi^\circ_V)\bigr)\bigl(\phi(z_1,z_2)\bigr)
=\beta_1(y_1,z_1)\,\mathrm{ev}_{\phi(z_1-y_1,z_2)}\bigl(I_{R_2}(v_2)\varphi^\circ_V\bigr).
```

Applying [commutativity of continuous linear maps with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) again, now to $`\mathrm{ev}_{\phi(z_1-y_1,z_2)}`$ and $`I_{R_2}(v_2)\varphi^\circ_V`$, yields

```math
\mathrm{ev}_{\phi(z_1-y_1,z_2)}\bigl(I_{R_2}(v_2)\varphi^\circ_V\bigr)
=\int_{W_2} v_2(y_2)\,\bigl(R_2(y_2)\varphi^\circ_V\bigr)\bigl(\phi(z_1-y_1,z_2)\bigr)\,d\mu_2(y_2).
```

Using the action formula for $`\varrho_V(\phi(0,y_2))`$ on $`\varphi^\circ_V`$ (whose underlying function is $`g`$), additivity of $`\phi`$, the bicharacter factorization with $`\beta_1(0,z_1-y_1)=1`$, and the vacuum factorization, we obtain

```math
\begin{aligned}
\bigl(R_2(y_2)\varphi^\circ_V\bigr)\bigl(\phi(z_1-y_1,z_2)\bigr)
&=\beta\bigl(\phi(0,y_2),\phi(z_1-y_1,z_2)\bigr)\,g\bigl(\phi(z_1-y_1,z_2-y_2)\bigr)\\
&=\beta_2(y_2,z_2)\,g_1(z_1-y_1)\,g_2(z_2-y_2).
\end{aligned}
```

Pulling the $`y_2`$-independent factor $`g_1(z_1-y_1)`$ out of the Bochner integral (the reproducing integrand is $`\mu_2`$-integrable by [integrability of the reproducing integrand](grh_integrable_mul_kernel.md)) and applying the reproducing identity for $`v_2\in\mathcal S(V_2)`$ gives

```math
\mathrm{ev}_{\phi(z_1-y_1,z_2)}\bigl(I_{R_2}(v_2)\varphi^\circ_V\bigr)
=g_1(z_1-y_1)\int_{W_2} v_2(y_2)\,\beta_2(y_2,z_2)\,g_2(z_2-y_2)\,d\mu_2(y_2)
=g_1(z_1-y_1)\,v_2(z_2).
```

Substituting this into the outer integral, pulling out $`v_2(z_2)`$ (using [integrability of the reproducing integrand](grh_integrable_mul_kernel.md) for $`v_1`$), and applying the reproducing identity for $`v_1\in\mathcal S(V_1)`$ establishes

```math
(v_1\boxtimes v_2)\bigl(\phi(z_1,z_2)\bigr)
=v_2(z_2)\int_{W_1} v_1(y_1)\,\beta_1(y_1,z_1)\,g_1(z_1-y_1)\,d\mu_1(y_1)
=v_1(z_1)\,v_2(z_2).
```

Now fix $`x\in W`$ and write $`(x_1,x_2)=\phi^{-1}(x)=(x\circ e\circ\iota_1,x\circ e\circ\iota_2)`$, so $`x=\phi(x_1,x_2)`$. For any $`z\in W`$ with $`(z_1,z_2)=\phi^{-1}(z)`$, additivity of $`\phi`$ gives $`z-x=\phi(z_1-x_1,z_2-x_2)`$. Applying the action formula for $`\varrho_V(x)`$, the bicharacter factorization, and the pointwise product identity just proved (first to $`f_1\boxtimes f_2`$ at $`z-x`$ and then to $`(\varrho_{V_1}(x_1)f_1)\boxtimes(\varrho_{V_2}(x_2)f_2)`$ at $`z`$) gives

```math
\begin{aligned}
\bigl(\varrho_V(x)(f_1\boxtimes f_2)\bigr)(z)
&=\beta\bigl(\phi(x_1,x_2),\phi(z_1,z_2)\bigr)\,(f_1\boxtimes f_2)\bigl(\phi(z_1-x_1,z_2-x_2)\bigr)\\
&=\beta_1(x_1,z_1)\,\beta_2(x_2,z_2)\,f_1(z_1-x_1)\,f_2(z_2-x_2)\\
&=\bigl(\beta_1(x_1,z_1)\,f_1(z_1-x_1)\bigr)\bigl(\beta_2(x_2,z_2)\,f_2(z_2-x_2)\bigr)\\
&=\bigl(\varrho_{V_1}(x_1)f_1\bigr)(z_1)\,\bigl(\varrho_{V_2}(x_2)f_2\bigr)(z_2)\\
&=\Bigl(\bigl(\varrho_{V_1}(x_1)f_1\bigr)\boxtimes\bigl(\varrho_{V_2}(x_2)f_2\bigr)\Bigr)(z).
\end{aligned}
```

Since elements of $`\mathcal S(V)`$ are functions on $`W`$ determined by their pointwise values, this gives the claimed equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/DataProduct.lean#L85-L86)

```lean
lemma Space.rho_boxProd x f₁ f₂ : V.ϱ x (boxProd hs f₁ f₂) =
  boxProd hs (V₁.ϱ (x ∘ e ∘ inl) f₁) (V₂.ϱ (x ∘ e ∘ inr) f₂) := heisOp_tmul ..
```

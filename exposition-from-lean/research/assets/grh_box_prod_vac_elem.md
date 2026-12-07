---
type: lemma
title: "The box product of vacuum vectors is the vacuum vector"
status: draft
source:
  kind: note
depends_on: [grh_adelic_heis_beta_eq_prod, grh_vacuum_fn_eq_prod, grh_weil_model_complete_schwartz_bruhat, grh_norm_apply_le]
uses_definitions: [grh_box_prod, grh_vac_elem, grh_space_2, grh_weil_data, grh_model_eval]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.boxProd_vacElem"
  module: "Lib.Weil.Construction.DataProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/DataProduct.lean"
  lines: "95-96"
  statement_hash: "0fef066d4a2a"
  proof_hash: "6b25b1ba1d70"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n_2,n_1`$ be finite index sets with sign functions $`s\colon n\to\mathbb Z^\times`$, $`s_2\colon n_2\to\mathbb Z^\times`$, and $`s_1\colon n_1\to\mathbb Z^\times`$. Let $`e\colon n_1\sqcup n_2\xrightarrow{\sim}n`$ be a bijection and suppose that $`s\circ e=s_1\sqcup s_2`$, where the right side is the function given by $`s_1`$ and $`s_2`$ on the respective summands. Take [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) $`V`$ for $`(E,n,s)`$, $`V_1`$ for $`(E,n_1,s_1)`$, and $`V_2`$ for $`(E,n_2,s_2)`$. Such a space for $`(E,I,t)`$ consists of an $`I\times I`$ matrix $`J`$ over $`E`$ and an invertible $`I\times I`$ adelic matrix $`x`$ such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(t)`$ at each infinite place and the identity at the finite places, with $`J_{\mathbb A}`$ the entrywise adelic image of $`J`$.

Fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. For each of these spaces $`U`$, write $`\varphi^\circ_U\in\mathcal S(U)`$ for its [vacuum vector](../definitions/grh_vac_elem.md) in the adelic Heisenberg reproducing model. Then the continuous complex bilinear [box product](../definitions/grh_box_prod.md) $`\boxtimes\colon\mathcal S(V_1)\times\mathcal S(V_2)\to\mathcal S(V)`$ determined by $`e`$ satisfies

```math
\varphi^\circ_{V_1}\boxtimes\varphi^\circ_{V_2}=\varphi^\circ_V.
```

## Proof

Write $`W_I=\mathbb A_E^I`$, let $`\mu,\mu_1,\mu_2`$ be the vacuum Haar measures on $`W_n,W_{n_1},W_{n_2}`$, let $`\beta,\beta_1,\beta_2`$ be the adelic Heisenberg bicharacters of $`V,V_1,V_2`$, and let $`g,g_1,g_2`$ be the underlying vacuum functions of $`\varphi^\circ_V,\varphi^\circ_{V_1},\varphi^\circ_{V_2}`$. Let $`\phi\colon W_{n_1}\times W_{n_2}\xrightarrow{\sim}W_n`$ be the continuous additive isomorphism that joins the two coordinate families and reindexes them along $`e`$. Since $`s\circ e=s_1\sqcup s_2`$, splitting the finite products over $`n`$ along $`e`$ in the [coordinate factorization of the adelic Heisenberg bicharacter](grh_adelic_heis_beta_eq_prod.md) and the [coordinate factorization of the adelic vacuum function](grh_vacuum_fn_eq_prod.md) gives

```math
\beta\bigl(\phi(a_1,a_2),\phi(b_1,b_2)\bigr)=\beta_1(a_1,b_1)\,\beta_2(a_2,b_2),\qquad g\bigl(\phi(a_1,a_2)\bigr)=g_1(a_1)\,g_2(a_2)
```

for all $`a_1,b_1\in W_{n_1}`$ and $`a_2,b_2\in W_{n_2}`$. Since each $`\beta_i`$ is multiplicative in its first argument and has modulus $`1`$, $`\beta_i(0,\cdot)=1`$, so $`\beta(\phi(y_1,0),\phi(z_1,z_2))=\beta_1(y_1,z_1)`$ and $`\beta(\phi(0,y_2),\phi(z_1-y_1,z_2))=\beta_2(y_2,z_2)`$.

Because $`W_n`$ is a second-countable topological abelian group with its Borel $`\sigma`$-algebra and $`g`$ is a vacuum for $`(\beta,\mu)`$ (as in the definition of the [vacuum vector](../definitions/grh_vac_elem.md)), the model $`\mathcal S(V)`$ is a Banach space for the $`L^1(\mu)`$ norm by part 1 of [completeness of the vacuum model](grh_weil_model_complete_schwartz_bruhat.md), and for every $`x\in W_n`$ the [pointwise evaluation bound](grh_norm_apply_le.md) $`|h(x)|\le\|h\|`$ shows that [point evaluation](../definitions/grh_model_eval.md) $`\mathrm{ev}_x\colon\mathcal S(V)\to\mathbb C`$, $`h\mapsto h(x)`$, is a bounded linear functional. Moreover, for any $`h\in\mathcal S(V)`$, the Heisenberg shift $`\rho(a)h(x)=\beta(a,x)h(x-a)`$ is an $`L^1(\mu)`$-isometry depending continuously on $`a`$, so $`y_2\mapsto g_2(y_2)\rho(\phi(0,y_2))\varphi^\circ_V`$ and $`y_1\mapsto g_1(y_1)\rho(\phi(y_1,0))h`$ are Bochner integrable in $`\mathcal S(V)`$ by the integrability of $`g_2`$ and $`g_1`$. Thus $`\mathrm{ev}_x`$ commutes with both Bochner integrals.

Set

```math
I_2=\int_{W_{n_2}} g_2(y_2)\,\rho\bigl(\phi(0,y_2)\bigr)\varphi^\circ_V\,d\mu_2(y_2)\in\mathcal S(V),
```

so that by definition of the [box product](../definitions/grh_box_prod.md),

```math
\varphi^\circ_{V_1}\boxtimes\varphi^\circ_{V_2}=\int_{W_{n_1}} g_1(y_1)\,\rho\bigl(\phi(y_1,0)\bigr)I_2\,d\mu_1(y_1).
```

Fix $`z\in W_n`$ and write $`z=\phi(z_1,z_2)`$ with $`(z_1,z_2)\in W_{n_1}\times W_{n_2}`$. Passing $`\mathrm{ev}_z`$ through the outer Bochner integral and using the shift formula together with $`z-\phi(y_1,0)=\phi(z_1-y_1,z_2)`$ gives

```math
(\varphi^\circ_{V_1}\boxtimes\varphi^\circ_{V_2})(z)=\int_{W_{n_1}} g_1(y_1)\,\beta_1(y_1,z_1)\,I_2\bigl(\phi(z_1-y_1,z_2)\bigr)\,d\mu_1(y_1).
```

Next, passing $`\mathrm{ev}_{\phi(z_1-y_1,z_2)}`$ through the inner Bochner integral defining $`I_2`$, applying the shift formula with $`\phi(z_1-y_1,z_2)-\phi(0,y_2)=\phi(z_1-y_1,z_2-y_2)`$, and factoring $`g`$ yields

```math
I_2\bigl(\phi(z_1-y_1,z_2)\bigr)=\int_{W_{n_2}} g_2(y_2)\,\beta_2(y_2,z_2)\,g_1(z_1-y_1)\,g_2(z_2-y_2)\,d\mu_2(y_2)=g_1(z_1-y_1)\,g_2(z_2),
```

where the second equality pulls $`g_1(z_1-y_1)`$ outside the integral and applies the reproducing identity for $`\varphi^\circ_{V_2}\in\mathcal S(V_2)`$. Substituting this into the outer integral, pulling out $`g_2(z_2)`$, and applying the reproducing identity for $`\varphi^\circ_{V_1}\in\mathcal S(V_1)`$ gives

```math
(\varphi^\circ_{V_1}\boxtimes\varphi^\circ_{V_2})(z)=g_2(z_2)\int_{W_{n_1}} g_1(y_1)\,\beta_1(y_1,z_1)\,g_1(z_1-y_1)\,d\mu_1(y_1)=g_1(z_1)\,g_2(z_2)=g(z)=\varphi^\circ_V(z).
```

Since $`z\in W_n`$ was arbitrary and elements of $`\mathcal S(V)`$ are determined by their underlying functions, $`\varphi^\circ_{V_1}\boxtimes\varphi^\circ_{V_2}=\varphi^\circ_V`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/DataProduct.lean#L95-L96)

```lean
/-- For a splitting of the coordinates of V into those of V₁ and V₂ compatible with the signs,
the product of the vacua of V₁ and V₂ is the vacuum of V. -/
@[simp] lemma Space.boxProd_vacElem : boxProd hs V₁.vacElem V₂.vacElem = V.vacElem :=
  tmul_vacElem ..
```

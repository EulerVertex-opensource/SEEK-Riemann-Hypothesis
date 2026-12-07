---
type: lemma
title: "External product of polynomial Fock vectors under a sign-preserving coordinate split"
status: draft
source:
  kind: note
depends_on: [grh_weil_model_complete_schwartz_bruhat, grh_norm_apply_le, grh_map_integrated_eq_integral, grh_integrable_mul_kernel]
uses_definitions: [grh_real_box_prod, grh_poly_vector, grh_fock_space, grh_real_coord_sum, grh_vac_vector, grh_rep_integrated, grh_rep_left, grh_is_vacuum_heis_rep, grh_heisenberg_rep, grh_real_heis, grh_real_measure, grh_model_eval, grh_real_heis_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realBoxProd_polyVector"
  module: "Lib.Weil.Fock.FockTensor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockTensor.lean"
  lines: "195-197"
  statement_hash: "66ba0636f811"
  proof_hash: "64f2677863bf"
---

## Statement

Let $`I,I_1,I_2`$ be finite index sets with sign functions $`\varepsilon:I\to\mathbb Z^\times`$ and $`\varepsilon_k:I_k\to\mathbb Z^\times`$ for $`k=1,2`$. Let $`e:I_1\sqcup I_2\to I`$ be a bijection satisfying $`\varepsilon\circ e=\varepsilon_1\sqcup\varepsilon_2`$. Write $`j_k=e\circ\mathrm{in}_k`$, where $`\mathrm{in}_k`$ is the inclusion of the $`k`$th summand.

For a sign function $`\eta`$ on a finite set $`J`$ and $`R\in\mathbb C[X_i\mid i\in J]`$, write $`v_R\in\mathcal F_\eta`$ for the polynomial Fock vector given by the [polynomial vector map](../definitions/grh_poly_vector.md), whose value at $`z\in\mathbb C^J`$ is $`R(\zeta_\eta(z))\exp(-\tfrac12\sum_{i\in J}|z_i|^2)`$. Here $`\zeta_\eta(z)_i=\overline{z_i}`$ if $`\eta(i)=1`$ and $`\zeta_\eta(z)_i=z_i`$ otherwise. Below, the sign function is always $`\varepsilon_k`$ for polynomials in the variables indexed by $`I_k`$ and $`\varepsilon`$ for polynomials in the variables indexed by $`I`$. Write $`v_1\boxtimes_\infty v_2`$ for the [external product of Fock vectors](../definitions/grh_real_box_prod.md) associated with the given sign compatibility, and let $`\sigma_k`$ send each variable $`X_i`$ to $`X_{j_k(i)}`$ while fixing complex coefficients.

For every $`P\in\mathbb C[X_i\mid i\in I_1]`$ and $`Q\in\mathbb C[X_i\mid i\in I_2]`$, the following equality holds in the [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_\varepsilon`$:

```math
v_P\boxtimes_\infty v_Q
=v_{\sigma_1(P)\,\sigma_2(Q)}.
```

## Proof

Elements of $`\mathcal F_\varepsilon`$ are functions on $`\mathbb C^I`$, so it suffices to compare values at an arbitrary $`x\in\mathbb C^I`$. Put $`x^{(k)}=x\circ j_k\in\mathbb C^{I_k}`$ for $`k=1,2`$, and let $`\Phi\colon\mathbb C^{I_1}\times\mathbb C^{I_2}\to\mathbb C^I`$ be the continuous additive isomorphism $`\Phi(y_1,y_2)=(y_1\sqcup y_2)\circ e^{-1}`$ of the [orthogonal sum](../definitions/grh_real_coord_sum.md) $`\Sigma^\infty_e`$. Since $`j_k=e\circ\mathrm{in}_k`$, we have $`\Phi(x^{(1)},x^{(2)})=x`$.

By definition of the [external product of Fock vectors](../definitions/grh_real_box_prod.md), $`v_P\boxtimes_\infty v_Q`$ is the nested Bochner integral

```math
v_P\boxtimes_\infty v_Q
=I_{\varrho_1}(v_P)(u),
\qquad
u=I_{\varrho_2}(v_Q)\varphi^\circ_\varepsilon,
```

where $`\varphi^\circ_\varepsilon\in\mathcal F_\varepsilon`$ is the [Gaussian vacuum vector](../definitions/grh_vac_vector.md) (with underlying function $`\varphi^\circ_\infty(z)=\exp(-\tfrac12\sum_{i\in I}|z_i|^2)`$), $`I_{\varrho_k}`$ is the [integrated form](../definitions/grh_rep_integrated.md), $`\varrho_1(a)=\varrho_\varepsilon(\Phi(a,0))`$ is the [left restriction](../definitions/grh_rep_left.md) of the [Heisenberg representation](../definitions/grh_is_vacuum_heis_rep.md) $`\varrho_\varepsilon`$ on $`\mathcal F_\varepsilon`$, and $`\varrho_2(b)=\varrho_\varepsilon(\Phi(0,b))`$. Symmetrically to $`\varrho_1`$, the operators $`\varrho_2(b)`$ form a [Heisenberg representation](../definitions/grh_heisenberg_rep.md) of the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_{\varepsilon_2}`$ on $`\mathcal F_\varepsilon`$: each $`\varrho_2(b)`$ preserves the norm because $`\varrho_\varepsilon`$ does, $`(b,f)\mapsto\varrho_2(b)f`$ is jointly continuous by precomposing with $`(b,f)\mapsto(\Phi(0,b),f)`$, and additivity of $`\Phi`$, the bicharacter factorization in $`\Sigma^\infty_e`$, and $`\beta_{\varepsilon_1}(0,0)=1`$ give $`\varrho_2(b)\varrho_2(b')=\beta_{\varepsilon_2}(b,b')\varrho_2(b+b')`$.

Each $`\mathbb C^{I_k}`$ is a finite-dimensional complex vector space, hence a second-countable topological abelian group with its Borel $`\sigma`$-algebra, on which $`\varphi^\circ_\infty`$ is a vacuum for $`(\mathrm{Heis}_{\varepsilon_k},\mu_{I_k})`$ with the [scaled Lebesgue measure](../definitions/grh_real_measure.md) $`\mu_{I_k}`$. The target [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_\varepsilon`$ is complete for its $`L^1(\mu_I)`$ norm by part 1 of [completeness of the vacuum model](grh_weil_model_complete_schwartz_bruhat.md), and $`\mathbb C`$ is complete. For every $`z\in\mathbb C^I`$, [point evaluation](../definitions/grh_model_eval.md) $`\mathrm{ev}_z\colon\mathcal F_\varepsilon\to\mathbb C`$ is complex-linear and continuous, since $`|f(z)|\le\|f\|_1`$ by the [pointwise evaluation bound](grh_norm_apply_le.md). Applying [commutation of continuous linear maps with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) to $`\varrho_1`$ with $`T=\mathrm{ev}_x`$, $`v_P\in\mathcal F_{\varepsilon_1}`$, and $`u\in\mathcal F_\varepsilon`$, and then expanding $`\varrho_\varepsilon(\Phi(a,0))`$ via the [Heisenberg translation formula](../definitions/grh_real_heis_op.md), gives

```math
(v_P\boxtimes_\infty v_Q)(x)
=\int_{\mathbb C^{I_1}} v_P(a)\,\bigl(\varrho_\varepsilon(\Phi(a,0))u\bigr)(x)\,d\mu_{I_1}(a)
=\int_{\mathbb C^{I_1}} v_P(a)\,\beta_\varepsilon(\Phi(a,0),x)\,u\bigl(x-\Phi(a,0)\bigr)\,d\mu_{I_1}(a).
```

For each $`a\in\mathbb C^{I_1}`$, applying [commutation of continuous linear maps with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) to $`\varrho_2`$ with $`T=\mathrm{ev}_{x-\Phi(a,0)}`$, $`v_Q\in\mathcal F_{\varepsilon_2}`$, and $`\varphi^\circ_\varepsilon\in\mathcal F_\varepsilon`$, and again using the [Heisenberg translation formula](../definitions/grh_real_heis_op.md), yields

```math
u\bigl(x-\Phi(a,0)\bigr)
=\int_{\mathbb C^{I_2}} v_Q(b)\,\beta_\varepsilon\bigl(\Phi(0,b),x-\Phi(a,0)\bigr)\,\varphi^\circ_\infty\bigl(x-\Phi(a,0)-\Phi(0,b)\bigr)\,d\mu_{I_2}(b).
```

Write $`K_k(y,z)=\beta_{\varepsilon_k}(y,z)\,\varphi^\circ_\infty(z-y)`$ for the reproducing kernel on $`\mathbb C^{I_k}`$. Because $`x=\Phi(x^{(1)},x^{(2)})`$ and $`\Phi`$ is additive, we have $`x-\Phi(a,0)=\Phi(x^{(1)}-a,x^{(2)})`$ and $`x-\Phi(a,0)-\Phi(0,b)=\Phi(x^{(1)}-a,x^{(2)}-b)`$. Using the bicharacter and Gaussian factorization identities of the [orthogonal sum](../definitions/grh_real_coord_sum.md) $`\Sigma^\infty_e`$ together with $`\beta_{\varepsilon_k}(0,\cdot)=1`$, we obtain

```math
\beta_\varepsilon(\Phi(a,0),x)=\beta_{\varepsilon_1}(a,x^{(1)}),
\qquad
\beta_\varepsilon\bigl(\Phi(0,b),x-\Phi(a,0)\bigr)=\beta_{\varepsilon_2}(b,x^{(2)}),
```

and

```math
\varphi^\circ_\infty\bigl(x-\Phi(a,0)-\Phi(0,b)\bigr)=\varphi^\circ_\infty(x^{(1)}-a)\,\varphi^\circ_\infty(x^{(2)}-b).
```

Pulling the $`b`$-independent factor $`\varphi^\circ_\infty(x^{(1)}-a)`$ out of the inner integral, we find

```math
u\bigl(x-\Phi(a,0)\bigr)
=\varphi^\circ_\infty(x^{(1)}-a)\int_{\mathbb C^{I_2}} v_Q(b)\,K_2(b,x^{(2)})\,d\mu_{I_2}(b)
=\varphi^\circ_\infty(x^{(1)}-a)\,v_Q(x^{(2)}),
```

where the scalar integrand is $`\mu_{I_2}`$-integrable by [multiplication by the vacuum kernel preserves integrability](grh_integrable_mul_kernel.md) and reproduces $`v_Q(x^{(2)})`$ because $`v_Q\in\mathcal F_{\varepsilon_2}`$. Substituting this back into the outer integral and pulling out the constant $`v_Q(x^{(2)})`$ gives

```math
(v_P\boxtimes_\infty v_Q)(x)
=\left(\int_{\mathbb C^{I_1}} v_P(a)\,K_1(a,x^{(1)})\,d\mu_{I_1}(a)\right)v_Q(x^{(2)})
=v_P(x^{(1)})\,v_Q(x^{(2)}),
```

again using [multiplication by the vacuum kernel preserves integrability](grh_integrable_mul_kernel.md) and the reproducing identity for $`v_P\in\mathcal F_{\varepsilon_1}`$.

Since $`\varepsilon\circ j_k=\varepsilon_k`$, one has $`\zeta_\varepsilon(x)\circ j_k=\zeta_{\varepsilon_k}(x^{(k)})`$, so the renamed polynomials evaluate to $`(\sigma_1(P))(\zeta_\varepsilon(x))=P(\zeta_{\varepsilon_1}(x^{(1)}))`$ and $`(\sigma_2(Q))(\zeta_\varepsilon(x))=Q(\zeta_{\varepsilon_2}(x^{(2)}))`$. Moreover, $`\sum_{i\in I}|x_i|^2`$ splits along the bijection $`e`$ into the sums over $`I_1`$ and $`I_2`$, so $`\varphi^\circ_\infty(x)=\varphi^\circ_\infty(x^{(1)})\,\varphi^\circ_\infty(x^{(2)})`$. Hence $`v_P(x^{(1)})v_Q(x^{(2)})=v_{\sigma_1(P)\,\sigma_2(Q)}(x)`$, and since $`x`$ was arbitrary, $`v_P\boxtimes_\infty v_Q=v_{\sigma_1(P)\,\sigma_2(Q)}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockTensor.lean#L195-L197)

```lean
lemma realBoxProd_polyVector P Q : realBoxProd he (polyVector _ P) (polyVector _ Q) =
  rename (e ∘ inl) P * rename (e ∘ inr) Q
  := by ext; simp [realBoxProd, reindex_equiv e, by simpa using congrFun he]; ring!
```

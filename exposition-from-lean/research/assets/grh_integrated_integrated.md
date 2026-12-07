---
type: lemma
title: "Composition of Integrated Archimedean Heisenberg Operators"
status: draft
source:
  kind: note
depends_on: [grh_gap_integrated_eq_smul, grh_integrated_real_heis_op, grh_map_integrated_eq_integral, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_integrated, grh_weil_data, grh_space_2, grh_real_heis, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_real_vec_2, grh_adelic_sum, grh_rep_integrated, grh_real_heis_op, grh_rep_left]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.integrated_integrated"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "86-87"
  statement_hash: "ab37edc25fd2"
  proof_hash: "2709ea07f8a0"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type (a chosen complex embedding $`\Phi_\tau`$ at each infinite place $`\tau`$) and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times=\{-1,1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Here $`J_{\mathbb A}`$ is the entrywise diagonal embedding of $`J`$ and $`x^*`$ is the conjugate transpose.

Set $`D=V_E^\infty\times n`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$, and $`W=\mathbb C^D`$. Let $`\mathcal F_\varepsilon`$ be the reproducing model on $`W`$ for the bicharacter of the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_\varepsilon`$ with signs $`\varepsilon_{\tau,i}=s_i`$, the Gaussian vacuum $`\varphi^\circ_\infty(z)=\exp(-\sum_{d\in D}|z_d|^2/2)`$, and the measure $`\mu=\pi^{-|D|}`$ times Lebesgue measure. More explicitly, with $`S=\mathrm{diag}(\varepsilon)`$ and $`\beta_\infty(y,z)=\exp((z^*Sy-y^*Sz)/2)`$, the elements $`u\in \mathcal F_\varepsilon`$ are the $`\mu`$-integrable functions satisfying

```math
u(z)=\int_W u(y)\,\beta_\infty(y,z)\,\varphi^\circ_\infty(z-y)\,d\mu(y)\qquad(z\in W).
```

Write $`\mathcal S(V)`$ for the adelic reproducing model with datum the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, vacuum the [adelic vacuum function](../definitions/grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$, and measure the [vacuum Haar measure](../definitions/grh_vacuum_measure.md) $`\mu_{\mathbb A}`$, and write $`\varrho_V`$ for its Heisenberg action. For $`u\in \mathcal F_\varepsilon`$, let $`I_V(u)`$ be the bounded complex-linear operator on $`\mathcal S(V)`$ given by

```math
I_V(u)h=\int_W u(y)\,\varrho_V(\lambda_\infty(y))h\,d\mu(y),
```

where the [archimedean scaling map](../definitions/grh_real_vec_2.md) $`\lambda_\infty`$ multiplies the coordinate at $`(\tau,i)`$ by $`(2\pi\mathrm{Im}\Phi_\tau(j))^{-1/2}`$, with $`j`$ from the Weil data, and sets every finite adelic coordinate to zero. For every $`v,w\in \mathcal F_\varepsilon`$ and then every $`f\in\mathcal S(V)`$,

```math
I_V(v)\bigl(I_V(w)f\bigr)=w(0)\,I_V(v)f.
```

## Proof

Write $`R(y)=\varrho_V(\lambda_\infty(y))`$ for the action on $`\mathcal S(V)`$ and $`R_F(y)=\varrho_\varepsilon(y)`$ for the [Fock Heisenberg operator](../definitions/grh_real_heis_op.md) on $`\mathcal F_\varepsilon`$, given by $`(R_F(y)u)(z)=\beta_\infty(y,z)u(z-y)`$. By the definition of the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md) $`I_V`$, $`I_V`$ is the integrated representation of the [restriction](../definitions/grh_rep_left.md) of $`\varrho_V`$ to the archimedean factor of the [orthogonal sum decomposition](../definitions/grh_adelic_sum.md) with coordinates $`\Sigma_s`$, which equals $`R`$ since $`\Sigma_s(y,0)=\lambda_\infty(y)`$. The space $`W=\mathbb C^D`$ is a second-countable topological abelian group with its Borel $`\sigma`$-algebra, $`\mu`$ is an additive Haar measure (a positive scalar multiple of Lebesgue measure on $`W`$), and the Gaussian $`\varphi^\circ_\infty`$ is a vacuum for $`\mathrm{Heis}_\varepsilon`$ and $`\mu`$. Likewise $`\mu_{\mathbb A}`$ and $`\varphi^\circ_{\mathbb A}`$ give a vacuum on the second-countable topological abelian group $`\mathbb A_E^n`$, so both $`\mathcal F_\varepsilon`$ and $`\mathcal S(V)`$ are complete by part 1 of [completeness of the vacuum model](grh_weil_model_complete_schwartz_bruhat.md).

Fix $`f\in\mathcal S(V)`$ and define $`T_f:\mathcal F_\varepsilon\to\mathcal S(V)`$ by $`T_f(u)=I_V(u)f`$. This is continuous and complex-linear because the integrated action is a bounded bilinear map. Equivalently, the isometry of $`R(y)`$ gives $`\|T_f(u)\|\leq\|u\|_{L^1(\mu)}\|f\|`$. For each $`y\in W`$ and $`u\in \mathcal F_\varepsilon`$, applying [equivariance of the integrated Fock action under archimedean Heisenberg operators](grh_integrated_real_heis_op.md) with $`R_F(y)=\varrho_\varepsilon(y)`$ gives

```math
T_f(R_F(y)u)=I_V(\varrho_\varepsilon(y)u)f=\varrho_V(\lambda_\infty(y))\bigl(I_V(u)f\bigr)=R(y)T_f(u).
```

Thus $`T_f`$ intertwines $`R_F`$ and $`R`$. Let $`I_F`$ be the [integrated representation](../definitions/grh_rep_integrated.md) of $`R_F`$ with the same measure $`\mu`$. Because $`W`$ is a second-countable topological abelian group with its Borel $`\sigma`$-algebra, $`\varphi^\circ_\infty`$ is a vacuum for $`(\mathrm{Heis}_\varepsilon,\mu)`$, both $`\mathcal F_\varepsilon`$ and $`\mathcal S(V)`$ are complete, and $`T_f:\mathcal F_\varepsilon\to\mathcal S(V)`$ is continuous and complex-linear, [continuous linear maps commute with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) applies to $`R_F`$, $`T_f`$, $`v`$, and $`w`$ and passes $`T_f`$ inside the Bochner integral defining $`I_F(v)w`$. Substituting the equivariance identity $`T_f(R_F(y)w)=R(y)T_f(w)`$ into the integrand and using the definition of $`I_V`$ as the [integrated representation](../definitions/grh_rep_integrated.md) of $`R`$ yields

```math
T_f\bigl(I_F(v)w\bigr)=\int_W v(y)\,T_f\bigl(R_F(y)w\bigr)\,d\mu(y)=\int_W v(y)\,R(y)\bigl(T_f(w)\bigr)\,d\mu(y)=I_V(v)T_f(w)=I_V(v)\bigl(I_V(w)f\bigr).
```

[The integrated action on the reproducing model itself satisfies](grh_gap_integrated_eq_smul.md) $`I_F(v)w=w(0)v`$. Substitution and complex linearity of $`T_f`$ give $`T_f(I_F(v)w)=w(0)T_f(v)=w(0)I_V(v)f`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L86-L87)

```lean
@[simp] lemma integrated_integrated : V.integrated v (V.integrated w f) = w 0 • V.integrated v
  f := by erw [← map_integrated _ (V.integrated.flip f), integrated_eq_smul] <;> simp [integrated]
```

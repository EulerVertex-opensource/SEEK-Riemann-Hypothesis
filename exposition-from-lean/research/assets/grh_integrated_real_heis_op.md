---
type: lemma
title: "Equivariance of the integrated Fock action under archimedean Heisenberg operators"
status: draft
source:
  kind: note
depends_on: [grh_map_integrated_eq_integral, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_integrated, grh_real_heis_op, grh_space_u3f1, grh_real_vec_2, grh_weil_data, grh_space_2, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_real_heis, grh_adelic_sum, grh_rep_left, grh_is_vacuum_heis_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.integrated_realHeisOp"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "46-47"
  statement_hash: "ea2959274717"
  proof_hash: "6d9c026d21ed"
---

## Statement

Let $`E`$ be a CM number field with a chosen embedding $`\Phi_\tau:E\hookrightarrow\mathbb C`$ inducing each infinite place $`\tau`$, and equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and a point $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^*J_{\mathbb A_E}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

Put $`Q=V_E^\infty\times n`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$, and $`\varepsilon(\tau,i)=s(i)`$. Write $`\mathcal F_\varepsilon`$ for the Fock vacuum model on $`\mathbb C^Q`$, with Gaussian $`z\mapsto e^{-\sum_{p\in Q}|z_p|^2/2}`$ and measure $`\mu=\pi^{-|Q|}`$ times Lebesgue measure. Write $`\mathcal S(V)`$ for the adelic vacuum model of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ with the [adelic vacuum function](../definitions/grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$ and the [vacuum Haar measure](../definitions/grh_vacuum_measure.md) $`\mu_{\mathbb A}`$, and $`\varrho_V`$ for its Heisenberg action. For $`y\in\mathbb C^Q`$, let $`\lambda_\infty(y)\in\mathbb A_E^n`$ be the [archimedean scaling](../definitions/grh_real_vec_2.md) of $`y`$, with zero finite component and archimedean coordinates $`\lambda_\infty(y)_{i,\tau}=(2\pi\mathrm{Im}\Phi_\tau(j))^{-1/2}y_{\tau,i}`$, where $`j`$ comes from the Weil data. Let $`\varrho_\varepsilon(y)`$ be the [Fock Heisenberg operator](../definitions/grh_real_heis_op.md) $`(\varrho_\varepsilon(y)v)(z)=\beta_\varepsilon(y,z)v(z-y)`$, where $`\beta_\varepsilon`$ is the bicharacter of the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_\varepsilon`$. Denote the [integrated action](../definitions/grh_integrated.md) by $`I_V`$, so $`I_V(v)f=\int_{\mathbb C^Q}v(z)\,\varrho_V(\lambda_\infty(z))f\,d\mu(z)`$.

For every $`y\in\mathbb C^Q`$, every $`v\in\mathcal F_\varepsilon`$, and every $`f\in\mathcal S(V)`$, one has the following equality in $`\mathcal S(V)`$.

```math
I_V(\varrho_\varepsilon(y)v)f=\varrho_V(\lambda_\infty(y))\bigl(I_V(v)f\bigr).
```

## Proof

Let $`\Sigma_s`$ be the additive equivalence of [orthogonal-sum coordinates](../definitions/grh_adelic_sum.md). The [restriction](../definitions/grh_rep_left.md) $`R=\varrho_V|_{H_1}`$ of the Heisenberg representation $`\varrho_V`$ to the archimedean summand $`H_1`$ of this orthogonal sum is a representation of the archimedean Heisenberg datum on $`\mathcal S(V)`$, obtained by evaluating the adelic action at $`\Sigma_s(z,0)`$. The formula for $`\Sigma_s`$ gives $`\Sigma_s(z,0)=\lambda_\infty(z)`$, since the scaling idele multiplies the archimedean coordinates by $`(2\pi\mathrm{Im}\Phi_\tau(j))^{-1/2}`$ and sends the zero finite component to zero. Thus $`R(z)=\varrho_V(\lambda_\infty(z))`$. By definition, $`I_V`$ is the integrated action of $`R`$.

The additive group $`\mathbb C^Q`$ is second countable with its product topology and Borel measurable structure, and $`\mu`$ is an additive Haar measure. The Gaussian is a vacuum for this datum and measure, its reproducing model is $`\mathcal F_\varepsilon`$, and $`\varrho_\varepsilon(y)`$ is the [model Heisenberg operator](../definitions/grh_is_vacuum_heis_op.md) $`\varrho(y)`$, sending $`v`$ to $`z\mapsto\beta_\varepsilon(y,z)\,v(z-y)`$. The target $`\mathcal S(V)`$ is a complex Banach space by [completeness of the vacuum model, part 1](grh_weil_model_complete_schwartz_bruhat.md).

Expanding $`I_V(\varrho_\varepsilon(y)v)f`$ using the definition of $`I_V`$ as the integrated action of $`R`$ and the formula for $`\varrho_\varepsilon(y)`$ gives

```math
I_V(\varrho_\varepsilon(y)v)f=\int_{\mathbb C^Q}(\varrho_\varepsilon(y)v)(z)\,R(z)f\,d\mu(z)=\int_{\mathbb C^Q}\beta_\varepsilon(y,z)\,v(z-y)\,R(z)f\,d\mu(z).
```

Since $`v`$ and $`\varrho_\varepsilon(y)v`$ lie in $`\mathcal F_\varepsilon`$, they are $`\mu`$-integrable and hence $`\mu`$-almost everywhere strongly measurable. Because $`R`$ is a representation of $`\mathrm{Heis}_\varepsilon`$ on $`\mathcal S(V)`$, the orbit map $`z\mapsto R(z)f`$ is continuous—hence strongly measurable, as $`\mathbb C^Q`$ is second countable with its Borel $`\sigma`$-algebra, so its image is separable—and each $`R(z)`$ is an isometry. Therefore both $`z\mapsto(\varrho_\varepsilon(y)v)(z)\,R(z)f`$ and $`u\mapsto v(u)\,R(u)f`$ are $`\mu`$-almost everywhere strongly measurable with $`\mu`$-integrable norms $`|(\varrho_\varepsilon(y)v)(z)|\,\|f\|`$ and $`|v(u)|\,\|f\|`$, hence Bochner integrable. By additive Haar invariance of $`\mu`$ under the translation $`z=y+u`$,

```math
I_V(\varrho_\varepsilon(y)v)f=\int_{\mathbb C^Q}\beta_\varepsilon(y,y+u)\,v(u)\,R(y+u)f\,d\mu(u).
```

By multiplicativity of $`\beta_\varepsilon`$ in its second variable and $`\beta_\varepsilon(y,y)=1`$, we have $`\beta_\varepsilon(y,y+u)=\beta_\varepsilon(y,y)\,\beta_\varepsilon(y,u)=\beta_\varepsilon(y,u)`$. By the multiplication law of the Heisenberg representation $`R`$, we have $`R(y)(R(u)f)=\beta_\varepsilon(y,u)\,R(y+u)f`$, so for every $`u\in\mathbb C^Q`$,

```math
\beta_\varepsilon(y,y+u)\,v(u)\,R(y+u)f=v(u)\,\bigl(\beta_\varepsilon(y,u)\,R(y+u)f\bigr)=v(u)\,R(y)\bigl(R(u)f\bigr).
```

Since $`R(y):\mathcal S(V)\to\mathcal S(V)`$ is a continuous complex-linear map on the complex Banach space $`\mathcal S(V)`$, applying [commutation of continuous linear maps with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) to $`R`$, $`T=R(y)`$, $`v\in\mathcal F_\varepsilon`$, and $`f\in\mathcal S(V)`$ yields

```math
I_V(\varrho_\varepsilon(y)v)f=\int_{\mathbb C^Q}v(u)\,R(y)\bigl(R(u)f\bigr)\,d\mu(u)=R(y)\bigl(I_V(v)f\bigr).
```

Substituting the identified action $`R(y)=\varrho_V(\lambda_\infty(y))`$ from the first paragraph yields the claimed equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L46-L47)

```lean
lemma integrated_realHeisOp : V.integrated (realHeisOp y v) f =
  V.ϱ (realVec y) (V.integrated v f) := by simp [integrated]
```

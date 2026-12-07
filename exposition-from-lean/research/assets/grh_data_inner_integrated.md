---
type: lemma
title: "Factorization of the adelic inner product for integrated Fock vectors"
status: draft
source:
  kind: note
depends_on: [grh_integral_form_eq_mul_model_inner, grh_integrated_real_heis_op, grh_data_inner_rho]
uses_definitions: [grh_data_inner, grh_integrated, grh_real_inner, grh_proj_real, grh_cm_type_2, grh_weil_data, grh_space_2, grh_vac_vector, grh_adelic_heis, grh_vacuum_measure, grh_vacuum_fn, grh_space_u3f1, grh_real_vec_2, grh_real_heis_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.dataInner_integrated"
  module: "Lib.Weil.Fock.RealData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/RealData.lean"
  lines: "12-16"
  statement_hash: "e537b9325e28"
  proof_hash: "c4dc38975ee2"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md) and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times=\{\pm1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ whose Gram matrix $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Here $`J_{\mathbb A}`$ is the image of $`J`$ under the adelic embedding determined by the chosen complex embeddings.

Put $`I=V_E^\infty\times n`$, $`W=\mathbb C^I`$, and $`\varepsilon(\tau,i)=s(i)`$. Let $`\mu=\pi^{-|I|}`$ times Lebesgue measure on $`W`$, let $`\varphi^\circ_\infty(y)=\exp(-\|y\|^2/2)`$, and put $`\beta(y,z)=\exp((z^*D_\varepsilon y-y^*D_\varepsilon z)/2)`$, where $`D_\varepsilon=\mathrm{diag}(\varepsilon)`$. The Fock space $`\mathcal F_\varepsilon`$ consists of the $`\mu`$-integrable functions $`u:W\to\mathbb C`$ satisfying $`u(z)=\int_W u(y)\beta(y,z)\varphi^\circ_\infty(z-y)\,d\mu(y)`$ for every $`z\in W`$. Write $`\langle u,t\rangle_{\mathcal F}=\int_W\overline{u(y)}t(y)\,d\mu(y)`$ for the [Fock pairing](../definitions/grh_real_inner.md), and $`\varphi^\circ_\varepsilon\in\mathcal F_\varepsilon`$ for the Gaussian $`\varphi^\circ_\infty`$ viewed as the [vacuum vector](../definitions/grh_vac_vector.md).

Let $`\mathcal S(V)`$ be the adelic vacuum reproducing model on $`\mathbb A_E^n`$ for the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, the [vacuum Haar measure](../definitions/grh_vacuum_measure.md) $`\mu_{\mathbb A}`$, and the [adelic vacuum function](../definitions/grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$. Write $`\langle\cdot,\cdot\rangle_V`$ for the [sesquilinear form](../definitions/grh_data_inner.md) on $`\mathcal S(V)`$, the integral of the conjugate of the first function times the second against $`\mu_{\mathbb A}`$. For $`u\in\mathcal F_\varepsilon`$ and $`g\in\mathcal S(V)`$, the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md) $`I_V`$ and the [real vacuum projection](../definitions/grh_proj_real.md) $`P^\infty_V`$ are

```math
I_V(u)g=\int_W u(y)\,\varrho_V(\lambda_\infty(y))g\,d\mu(y),\qquad P^\infty_Vg=I_V(\varphi^\circ_\varepsilon)g.
```

Here $`\varrho_V`$ is the [adelic Heisenberg operator](../definitions/grh_space_u3f1.md), and the [archimedean scaling map](../definitions/grh_real_vec_2.md) $`\lambda_\infty`$ multiplies the coordinates at $`\tau`$ by $`(2\pi\,\mathrm{Im}\Phi_\tau(j))^{-1/2}`$ and sets the finite adelic component to zero. For every $`v,w\in\mathcal F_\varepsilon`$ and every $`f,f'\in\mathcal S(V)`$,

```math
\langle I_V(v)f,I_V(w)f'\rangle_V
=\langle v,w\rangle_{\mathcal F}\,\langle P^\infty_V f,P^\infty_V f'\rangle_V.
```

## Proof

Fix $`f,f'\in\mathcal S(V)`$. Define a form on the Fock model by $`B(u,t)=\langle I_V(u)f,I_V(t)f'\rangle_V`$. The map $`(u,g)\mapsto I_V(u)g`$ is continuous and complex bilinear, so fixing $`f`$ or $`f'`$ in its second argument gives a bounded linear map on the Fock model. Composing these maps with the bounded form $`\langle\cdot,\cdot\rangle_V`$ gives a bounded sesquilinear form $`B`$, conjugate-linear in $`u`$ and linear in $`t`$.

For $`y\in W`$, let $`\varrho_\varepsilon(y)`$ be the [Fock Heisenberg operator](../definitions/grh_real_heis_op.md), given by $`(\varrho_\varepsilon(y)u)(z)=\beta(y,z)u(z-y)`$. By [equivariance of the integrated Fock action under archimedean Heisenberg operators](grh_integrated_real_heis_op.md), one has $`I_V(\varrho_\varepsilon(y)u)f=\varrho_V(\lambda_\infty(y))I_V(u)f`$, and the same identity applies to $`I_V(\varrho_\varepsilon(y)t)f'`$. The two resulting arguments of $`\langle\cdot,\cdot\rangle_V`$ are therefore acted on by the same adelic Heisenberg operator. Since [Heisenberg operators preserve the adelic pairing](grh_data_inner_rho.md), this leaves the pairing unchanged, so $`B(\varrho_\varepsilon(y)u,\varrho_\varepsilon(y)t)=B(u,t)`$ for all $`y,u,t`$.

Apply [uniqueness of the integrated invariant form on the Heisenberg vacuum model](grh_integral_form_eq_mul_model_inner.md) to the real Heisenberg datum on $`W`$ with measure $`\mu`$ and vacuum $`\varphi^\circ_\infty`$. The finite-dimensional space $`W`$ is a locally compact, second-countable topological additive group with its Borel measurable structure. The measure $`\mu`$ is additive Haar measure, and $`\varphi^\circ_\infty`$ has the vacuum property. For the auxiliary measure space take a singleton $`\{*\}`$ with its Dirac probability measure, and assign $`B`$ to its sole point. For each $`u,t`$ the resulting scalar integrand is constant and integrable, with integral $`B(u,t)`$. The integrated invariance hypothesis is exactly the invariance proved above. The theorem thus gives

```math
B(v,w)=B(\varphi^\circ_\varepsilon,\varphi^\circ_\varepsilon)\,\langle v,w\rangle_{\mathcal F},
```

since $`\varphi^\circ_\varepsilon`$ is the Gaussian $`\varphi^\circ_\infty`$ as an element of the model and $`\langle\cdot,\cdot\rangle_{\mathcal F}`$ is the model pairing. By definition of $`P^\infty_V`$, $`I_V(\varphi^\circ_\varepsilon)f=P^\infty_Vf`$ and $`I_V(\varphi^\circ_\varepsilon)f'=P^\infty_Vf'`$. Substituting these expressions for the arguments in $`B(\varphi^\circ_\varepsilon,\varphi^\circ_\varepsilon)`$ and commuting the two complex scalar factors gives the claimed identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/RealData.lean#L12-L16)

```lean
/-- For v, w in the Fock space and f, f′ in 𝒮(V), ⟨v⊗f, w⊗f′⟩ = ⟨v,w⟩·⟨Pf, Pf′⟩, where
v⊗f = ∫v(y)ϱ(y)f dy over real vectors y and P is this operator for the Gaussian. -/
lemma dataInner_integrated : V.dataInner (V.integrated v f) (V.integrated w f') =
  realInner v w * V.dataInner (V.projReal f) (V.projReal f') := by
    simpa [mul_comm] using
      Heisenberg.IsVacuum.integral_form_eq_mul_modelInner (ν := .dirac ()) (fun _ ↦ .bilinearComp _
    (.flip _ f) (.flip _ f')) (by simp) (by simp [integrated_realHeisOp]) ..
```

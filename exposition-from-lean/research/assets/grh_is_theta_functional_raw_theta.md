---
type: lemma
title: "The raw theta functional is invariant and normalized"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_theta_functional_signed_space, grh_model_inner_weil_rep, grh_gap_comp, grh_smul_eq_mat_mul_vec, grh_exists_is_theta_functional, grh_space_omega_u3f1]
uses_definitions: [grh_is_theta_functional, grh_raw_theta, grh_adelic_action, grh_vacuum_fn, grh_adelic_heis, grh_vacuum_measure, grh_signed_space, grh_g_mat, grh_model_inner]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.isThetaFunctional_rawTheta"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "126-129"
  statement_hash: "1018646f2b13"
  proof_hash: "bc1476d35940"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place and with Weil data. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times=\{1,-1\}`$, and let $`V=(J,a)`$ be a space of signs $`s`$. Thus $`J`$ is an $`n\times n`$ matrix over $`E`$, $`a`$ is an invertible matrix over the adele ring $`\mathbb A_E`$, and $`a^*J_{\mathbb A}a`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Here $`J_{\mathbb A}`$ is obtained by applying the diagonal embedding entrywise. Put $`W=\mathbb A_E^n`$ and let $`R_V=\{a^{-1}y_{\mathbb A}:y\in E^n\}\subseteq W`$ be the additive subgroup of rational vectors.

Write $`\beta`$ for the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, $`e=\varphi^\circ_{\mathbb A}`$ for the [adelic vacuum function](../definitions/grh_vacuum_fn.md), and $`\mu=\mu_{\mathbb A}`$ for the [vacuum Haar measure](../definitions/grh_vacuum_measure.md). The model $`\mathcal S(V)`$ consists of the $`\mu`$-integrable complex-valued functions $`v`$ on $`W`$ satisfying $`v(x)=\int_W v(y)\beta(y,x)e(x-y)\,d\mu(y)`$ for every $`x\in W`$, with the $`L^1`$ norm. Write $`\varphi^\circ_V`$ for the vacuum vector in this model, given by $`e`$, and let $`\varrho(x)v`$ be the function $`z\mapsto\beta(x,z)v(z-x)`$.

The chosen bounded complex-linear functional $`\theta^{\mathrm{raw}}_V:\mathcal S(V)\to\mathbb C`$, the [raw theta functional](../definitions/grh_raw_theta.md), satisfies

```math
\theta^{\mathrm{raw}}_V(\varrho(\gamma)v)=\theta^{\mathrm{raw}}_V(v)
\qquad\text{for every }\gamma\in R_V\text{ and every }v\in\mathcal S(V),
```

and

```math
\int_{W/R_V}\bigl|\theta^{\mathrm{raw}}_V(\varrho(\tilde q)\varphi^\circ_V)\bigr|^2\,dq=1,
```

where $`\tilde q`$ is the chosen representative of the coset $`q`$ and $`dq`$ is Haar probability measure on the compact additive quotient $`W/R_V`$. The squared modulus is viewed as a complex number. The integral uses the convention that a nonintegrable integrand has integral zero.

## Proof

Let $`I_s`$ be the [signed diagonal space](../definitions/grh_signed_space.md) and let $`\Theta_s`$ be the functional selected from the [factorization of theta functionals on the signed space](grh_exists_is_theta_functional_signed_space.md). The first property of that witness says that $`\Theta_s`$ is a theta functional for $`I_s`$. The models for $`V`$ and $`I_s`$ coincide because the defining adelic Heisenberg datum, vacuum, and measure are the same for the fixed $`E,n,s`$.

Suppose there is a $`g\in G(E,s)`$ such that $`g\gamma\in R_{I_s}`$ for every $`\gamma\in R_V`$, where $`g`$ also denotes its [adelic matrix](../definitions/grh_g_mat.md). Take the witness $`g`$ selected in the definition of $`\theta^{\mathrm{raw}}_V`$. By definition, $`\theta^{\mathrm{raw}}_V=\Theta_s\circ\omega_V(g)`$. Put $`T=\omega_V(g)`$, a bounded complex-linear operator on the common model, and put $`\phi(x)=gx`$. The matrix action is continuous and additive, and the action of $`g^{-1}`$ gives its continuous inverse. Thus $`\phi`$ is a continuous additive equivalence of $`W`$, and the witness property gives $`\phi(R_V)\subseteq R_{I_s}`$. Since $`\omega_V`$ is the Weil representation $`\omega_{\mathcal A_s}`$ of the [adelic multiplier action](../definitions/grh_adelic_action.md) $`\mathcal A_s`$, and $`\phi(x)=gx`$ agrees with the group action $`g\cdot x`$ by [the adelic unitary action is matrix–vector multiplication](grh_smul_eq_mat_mul_vec.md), applying [the adelic Weil representation intertwines the Heisenberg operators](grh_space_omega_u3f1.md) to the space $`V`$ and $`g\in G(E,s)`$ gives, for every $`x\in W`$ and every $`v`$ in the common model $`\mathcal S(V)=\mathcal S(I_s)`$,

```math
T(\varrho(x)v)=\varrho(\phi(x))T(v).
```

For the [model sesquilinear form](../definitions/grh_model_inner.md) $`\langle\cdot,\cdot\rangle_H`$, [invariance of this form under Weil operators](grh_model_inner_weil_rep.md) gives $`\langle T\varphi^\circ_V,T\varphi^\circ_V\rangle_H=\langle \varphi^\circ_V,\varphi^\circ_V\rangle_H`$. By the evaluation identity for the vacuum element, the latter is $`e(0)`$, which equals $`1`$ since $`e`$ is a vacuum for $`\mathsf H_{\mathbb A,s}`$ and $`\mu`$. These are the three hypotheses of the [transport lemma for theta functionals](grh_gap_comp.md): the rational-vector inclusion, the intertwining identity, and the normalization of $`T\varphi^\circ_V`$. Apply it with $`I_s`$ as the space carrying $`\Theta_s`$, $`V`$ as the source of $`T`$ and $`\phi`$, and the identity as the scalar ring homomorphism. It gives the theta-functional property for $`\Theta_s\circ T=\theta^{\mathrm{raw}}_V`$ on $`V`$.

If no such $`g`$ exists, $`\theta^{\mathrm{raw}}_V`$ is the theta functional for $`V`$ given by the [existence of a normalized adelic theta functional](grh_exists_is_theta_functional.md). That witness has the theta-functional property by the existential theorem. In each case, expanding the definition of a [theta functional](../definitions/grh_is_theta_functional.md) gives the invariance identity and the quotient mean in the statement, since $`z\overline z=|z|^2`$ for every $`z\in\mathbb C`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L126-L129)

```lean
/-- The functional `rawTheta` of V is a theta functional for the rational vectors of V: bounded,
invariant under their Heisenberg operators, with |rawTheta(ϱ(x)vac)|² of mean one over the
quotient. -/
lemma isThetaFunctional_rawTheta : V.IsThetaFunctional V.rawTheta :=
  dite_mem (s := {θ | V.IsThetaFunctional θ}).2 ⟨fun h ↦ exists_isThetaFunctional_signedSpace (E :=
  E) (s := s).choose_spec.1.comp _ _ (.mk' (.smul h.choose) (by simp))
  h.choose_spec (weilRep_heisOp adelicAction _) (by simp [vacuumFn]), fun _ ↦ choose_spec _⟩
```

---
type: lemma
title: "Pulling back a theta functional along an intertwining semilinear map"
status: draft
source:
  kind: note
depends_on: [grh_gap_quot_mean_eq, grh_exists_has_fund_domain_to_adele, grh_mem_rat_vectors_iff]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_adelic_heis, grh_is_vacuum_heis_op, grh_is_vacuum_vac_elem, grh_model_inner, grh_space_rat_vectors, grh_is_theta_functional, grh_heisenberg_rep]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.IsThetaFunctional.comp"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "83-89"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets with sign vectors $`s`$ and $`s'`$, and let $`V`$ and $`V_1`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of signs $`s`$ on $`n`$ and $`s'`$ on $`n'`$. For a sign vector $`r`$ write $`\mathcal S(\mathsf H_{\mathbb A,r})`$ for the vacuum model of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,r}`$, with [Heisenberg operators](../definitions/grh_is_vacuum_heis_op.md) $`\varrho(x)`$, [vacuum vector](../definitions/grh_is_vacuum_vac_elem.md) $`\varphi^\circ`$ and [inner product](../definitions/grh_model_inner.md) $`\langle\cdot,\cdot\rangle_H`$; write $`R_V`$ for the [rational vectors](../definitions/grh_space_rat_vectors.md) of $`V`$.

Let $`\theta`$ be a [theta functional](../definitions/grh_is_theta_functional.md) for $`V`$. Let $`\sigma\colon\mathbb C\to\mathbb C`$ be a ring homomorphism with $`|\sigma(z)|=|z|`$ for all $`z`$ and $`\sigma\circ\sigma=\mathrm{id}`$. Let $`T\colon\mathcal S(\mathsf H_{\mathbb A,s'})\to\mathcal S(\mathsf H_{\mathbb A,s})`$ be a continuous $`\sigma`$-semilinear map and $`\phi\colon\mathbb A_E^{n'}\to\mathbb A_E^{n}`$ an additive homeomorphism such that:

1. $`\phi(x)\in R_V`$ for every $`x\in R_{V_1}`$;
2. $`T(\varrho(x)v)=\varrho(\phi(x))\,T(v)`$ for all $`x\in\mathbb A_E^{n'}`$ and $`v\in\mathcal S(\mathsf H_{\mathbb A,s'})`$;
3. $`\langle T\varphi^\circ,T\varphi^\circ\rangle_H=1`$.

Then $`\sigma\circ\theta\circ T`$ is a theta functional for $`V_1`$.

## Proof

Put $`\theta_1=\sigma\circ\theta\circ T`$. It is additive, and $`\theta_1(\lambda v)=\sigma(\theta(\sigma(\lambda)Tv))=\sigma(\sigma(\lambda))\,\theta_1(v)=\lambda\,\theta_1(v)`$ because $`\sigma\circ\sigma=\mathrm{id}`$; it is continuous because $`\sigma`$ is isometric. We check the two conditions defining a [theta functional](../definitions/grh_is_theta_functional.md) for $`V_1`$.

Invariance: for $`x\in R_{V_1}`$ and $`v\in\mathcal S(\mathsf H_{\mathbb A,s'})`$, hypotheses 2 and 1 and the invariance of $`\theta`$ under $`R_V`$ give $`\theta_1(\varrho(x)v)=\sigma(\theta(\varrho(\phi(x))Tv))=\sigma(\theta(Tv))=\theta_1(v)`$.

Normalization: put $`f=T\varphi^\circ`$ and $`G(y)=|\theta(\varrho(y)f)|^2`$ on $`\mathbb A_E^n`$. The [Heisenberg representation](../definitions/grh_heisenberg_rep.md) acts jointly continuously, so $`y\mapsto\varrho(y)f`$ is continuous. Composing with $`\theta`$ and then taking squared moduli shows that $`G`$ is continuous. For $`\gamma\in R_V`$, apply $`\theta`$ to the multiplication law $`\varrho(\gamma)\varrho(y)f=\beta(\gamma,y)\varrho(\gamma+y)f`$. Rational invariance on the left and complex linearity on the right give
```math
\theta(\varrho(\gamma+y)f)=\beta(\gamma,y)^{-1}\theta(\varrho(y)f).
```
The bicharacter $`\beta`$ has modulus one, so $`G(\gamma+y)=G(y)`$. Thus $`G`$ descends to a continuous function on $`\mathbb A_E^n/R_V`$.

Both rational quotients are compact. Indeed, the [fundamental domain for the totally complex field](grh_exists_has_fund_domain_to_adele.md) $`E`$ lies in a compact set whose finite powers meet every coset of the corresponding diagonal rational subgroup. For each of $`V`$ and $`V_1`$, its [adelic frame](grh_mem_rat_vectors_iff.md) identifies its rational quotient homeomorphically with the diagonal one. By hypothesis 1 and the surjectivity of $`\phi`$, the map $`[x]\mapsto[\phi(x)]`$ is a continuous surjective homomorphism between these compact groups. Its pushforward of Haar probability is translation invariant by surjectivity and has total mass one, so it is the target Haar probability. By hypothesis 2 and $`|\sigma(z)|=|z|`$, the source vacuum coefficient satisfies $`|\theta_1(\varrho(x)\varphi^\circ)|^2=G(\phi(x))`$. Integrating and applying [the mean formula](grh_gap_quot_mean_eq.md) with both functionals equal to $`\theta`$ and both vectors equal to $`f`$ gives the following identity, since $`\theta`$ is rationally invariant and its vacuum mean is $`1`$.

```math
\int_{\mathbb A_E^{n'}/R_{V_1}}G(\phi(\tilde q))\,dq=\int_{\mathbb A_E^{n}/R_{V}}G(\tilde q)\,dq=\langle T\varphi^\circ,T\varphi^\circ\rangle_H=1,
```

using hypothesis 3.

## Formalization

```lean
lemma IsThetaFunctional.comp {V₁ : Space E _ s'} {θ σ} [RingHomIsometric σ] [RingHomInvPair σ σ]
  (h : V.IsThetaFunctional θ) (T : _ →SL[σ] _) (φ : _ ≃ₜ+ _) (hφ : ∀ x ∈ V₁.ratVectors,
  φ x ∈ V.ratVectors) (hρ : ∀ x v, T (heisOp x v) = heisOp (φ x) (T v)) (h1 :
  modelInner (T IsVacuum.vacElem) (T IsVacuum.vacElem) = 1) : V₁.IsThetaFunctional
  (σ.toSemilinearMap.mkContinuous 1 (by simp) ∘SL θ ∘SL T) :=
```

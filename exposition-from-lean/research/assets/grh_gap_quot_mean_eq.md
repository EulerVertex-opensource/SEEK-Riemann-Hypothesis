---
type: lemma
title: "Mean of a product of two rationally invariant functionals"
status: draft
source:
  kind: note
depends_on: [grh_integral_form_eq_mul_model_inner, grh_exists_has_fund_domain_to_adele, grh_mem_rat_vectors_iff]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_adelic_heis, grh_u1d4ae, grh_is_rat_invariant, grh_space_rat_vectors, grh_quot_mean, grh_is_vacuum_heis_op, grh_vac_elem, grh_model_inner, grh_to_adele_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.IsRatInvariant.quotMean_eq"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "235-238"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md), let $`n`$ be a finite index set, $`s\colon n\to\mathbb Z^\times`$ a sign vector, and $`V`$ a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Let $`\mathcal S(V)`$ be the [vacuum model](../definitions/grh_u1d4ae.md) of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, with [Heisenberg operators](../definitions/grh_is_vacuum_heis_op.md) $`\varrho(x)`$, [vacuum element](../definitions/grh_vac_elem.md) $`\varphi^\circ`$ and [sesquilinear form](../definitions/grh_model_inner.md) $`\langle\cdot,\cdot\rangle_H`$. Let $`\ell,\ell'\colon\mathcal S(V)\to\mathbb C`$ be continuous linear functionals that are both [invariant under the rational vectors](../definitions/grh_is_rat_invariant.md) of $`V`$, and let $`c\in\mathbb C`$ be the [mean](../definitions/grh_quot_mean.md)
```math
c=\int_{\mathbb A_E^n/R_V}\ell\bigl(\varrho(\tilde q)\varphi^\circ\bigr)\,\overline{\ell'\bigl(\varrho(\tilde q)\varphi^\circ\bigr)}\,dq,
```
where $`R_V`$ is the [group of rational vectors](../definitions/grh_space_rat_vectors.md). Then for all $`f,f'\in\mathcal S(V)`$,
```math
\int_{\mathbb A_E^n/R_V}\ell\bigl(\varrho(\tilde q)f\bigr)\,\overline{\ell'\bigl(\varrho(\tilde q)f'\bigr)}\,dq=c\,\langle f',f\rangle_H .
```

## Proof

We first verify that $`Q=\mathbb A_E^n/R_V`$ is compact and carries the Haar probability measure used in the [mean](../definitions/grh_quot_mean.md). Write $`\iota\colon E\to\mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md) attached to the chosen CM type, applied entrywise to $`E^n`$. Because the CM field $`E`$ is a totally complex number field, [a volume-one fundamental domain for a totally complex number field in its adeles](grh_exists_has_fund_domain_to_adele.md) gives $`R>0`$ and a compact set $`C_R\subseteq\mathbb A_E`$ containing a measurable set $`D`$ of volume $`1`$ such that every $`z\in\mathbb A_E`$ has a unique $`a\in E`$ satisfying $`\iota(a)+z\in D`$. Taking the $`n`$-fold product over the finite index set $`n`$, the set $`C_R^n\subseteq\mathbb A_E^n`$ is compact and contains the measurable set $`D^n`$ of product volume $`1`$, and for every $`y\in\mathbb A_E^n`$ there is a unique $`a\in E^n`$ with $`\iota(a)+y\in D^n`$. Every coset in $`\mathbb A_E^n/\iota(E^n)`$ therefore has a representative in $`C_R^n`$, so the continuous quotient projection maps $`C_R^n`$ onto $`\mathbb A_E^n/\iota(E^n)`$, proving that $`\mathbb A_E^n/\iota(E^n)`$ is compact. Moreover, since $`D^n`$ is measurable of positive finite Haar measure $`1`$, $`D^n-D^n`$ is a neighborhood of $`0`$ in $`\mathbb A_E^n`$ meeting $`\iota(E^n)`$ only at $`0`$ (by uniqueness of $`a`$), so $`\iota(E^n)`$ is discrete and hence closed in the Hausdorff group $`\mathbb A_E^n`$; thus $`\mathbb A_E^n/\iota(E^n)`$ is compact Hausdorff. Now let $`g\in\mathrm{GL}_n(\mathbb A_E)`$ be the chosen adelic frame of $`V`$. Left multiplication $`y\mapsto g^{-1}y`$ is a topological group automorphism of $`\mathbb A_E^n`$ with continuous inverse $`y\mapsto gy`$. By [rational vectors in an adelic frame](grh_mem_rat_vectors_iff.md), a vector $`u\in\mathbb A_E^n`$ lies in $`R_V`$ if and only if $`gu\in\iota(E^n)`$, so $`g^{-1}y_2-g^{-1}y_1\in R_V`$ if and only if $`y_2-y_1\in\iota(E^n)`$. Consequently $`y\mapsto g^{-1}y`$ descends to a homeomorphism (indeed, a topological group isomorphism) from $`\mathbb A_E^n/\iota(E^n)`$ onto $`Q=\mathbb A_E^n/R_V`$. Hence $`Q`$ is a compact Hausdorff abelian group, and its Borel additive Haar measure normalized to total mass $`1`$ is a Haar probability measure $`dq`$.

Recall that the Heisenberg operators satisfy $`\varrho(x)\varrho(y)=\beta(x,y)\varrho(x+y)`$ with $`|\beta|=1`$, where $`\beta`$ is the bicharacter of $`\mathsf H_{\mathbb A,s}`$. For $`f,f'\in\mathcal S(V)`$ put $`F_{f,f'}(x)=\ell(\varrho(x)f)\,\overline{\ell'(\varrho(x)f')}`$. It is continuous in $`x`$, by the joint continuity of the Heisenberg representation. It is $`R_V`$-periodic: for $`\gamma\in R_V`$, $`\varrho(\gamma+x)=\beta(\gamma,x)^{-1}\varrho(\gamma)\varrho(x)`$, the unimodular scalar cancels in $`F`$, and $`\ell,\ell'`$ are [invariant under the rational vectors](../definitions/grh_is_rat_invariant.md). So $`q\mapsto F_{f,f'}(\tilde q)`$ is a continuous function on $`Q`$, hence integrable.

For $`q\in Q`$ define the sesquilinear form $`B_q(f',f)=F_{f,f'}(\tilde q)`$, conjugate-linear in $`f'`$ and linear in $`f`$, bounded by $`\|\ell\|\|\ell'\|\|f'\|\|f\|`$ since each $`\varrho(x)`$ is isometric. For $`x\in\mathbb A_E^n`$, again $`\varrho(\tilde q)\varrho(x)=\beta(\tilde q,x)\varrho(\tilde q+x)`$ and the scalar cancels, so $`B_q(\varrho(x)f',\varrho(x)f)=F_{f,f'}(\tilde q+x)`$; by translation invariance of the mean,

```math
\int_Q B_q(\varrho(x)f',\varrho(x)f)\,dq=\int_Q B_q(f',f)\,dq.
```

The [identification of invariant sesquilinear integrals](grh_integral_form_eq_mul_model_inner.md), applied to the vacuum model of $`\mathsf H_{\mathbb A,s}`$ with $`Z=Q`$, now gives

```math
\int_Q B_q(f',f)\,dq=\Bigl(\int_Q B_q(\varphi^\circ,\varphi^\circ)\,dq\Bigr)\langle f',f\rangle_H=c\,\langle f',f\rangle_H ,
```

and the left side is the mean in the statement.

## Formalization

```lean
lemma quotMean_eq : quotMean V.ratVectors (fun x ↦ ℓ (heisOp x f) * conj (ℓ' (heisOp x f'))) =
  c * modelInner f' f :=
```

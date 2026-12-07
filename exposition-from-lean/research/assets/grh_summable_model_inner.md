---
type: lemma
title: "Absolute summability of adelic Heisenberg matrix coefficients over rational vectors"
status: draft
source:
  kind: note
depends_on: [grh_wiener_bound, grh_conj_model_inner, grh_exists_has_fund_domain_to_adele, lib_adele_fundamental_domain_volume]
uses_definitions: [grh_model_inner, grh_is_vacuum_heis_op, grh_vec_at_point, grh_is_vacuum_vac_elem, grh_vacuum_fn, grh_weil_data, grh_space_2, grh_to_adele_2, grh_std_form_2, grh_adelic_heis, grh_vacuum_measure, grh_is_vacuum_model, grh_heisenberg_is_vacuum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.summable_modelInner"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "219-223"
  statement_hash: "d6e523de3ded"
  proof_hash: "75ee58cfd4b3"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$, and let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`J`$ is an $`n\times n`$ matrix over $`E`$, $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and $`x^*\iota(J)x=J_{s,\mathbb A}`$, where $`\iota`$ is the [diagonal adelic embedding](../definitions/grh_to_adele_2.md) applied entrywise and the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

Put $`W=\mathbb A_E^n`$, let $`\beta`$ be the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`H=\mathsf H_{\mathbb A,s}`$, and use the specified [vacuum function](../definitions/grh_vacuum_fn.md) $`e=\varphi^\circ_{\mathbb A}`$ and [vacuum measure](../definitions/grh_vacuum_measure.md) $`\mu=\mu_{\mathbb A}`$. Let $`\mathcal S(H)`$ be the corresponding [vacuum model](../definitions/grh_is_vacuum_model.md), consisting of the $`\mu`$-integrable complex-valued functions $`v`$ on $`W`$ satisfying

```math
v(b)=\int_W v(a)\,\beta(a,b)e(b-a)\,d\mu(a)\qquad(b\in W).
```

Write $`\varrho(a)v(b)=\beta(a,b)v(b-a)`$ for the [Heisenberg operator](../definitions/grh_is_vacuum_heis_op.md) and $`\langle v,w\rangle_H=\int_W\overline{v(b)}w(b)\,d\mu(b)`$ for the [model form](../definitions/grh_model_inner.md). For every $`f',f\in\mathcal S(H)`$, the complex family

```math
\left(\left\langle f',\varrho\bigl(x^{-1}\iota(\gamma)\bigr)f\right\rangle_H\right)_{\gamma\in E^n}
```

is summable. Here $`\iota(\gamma)`$ is the coordinatewise diagonal image of $`\gamma`$, so $`x^{-1}\iota(\gamma)`$ is its [adelic coordinate vector](../definitions/grh_vec_at_point.md).

## Proof

Give $`\mathcal S(H)`$ its $`L^1(\mu)`$ norm. The map $`T(v)=\langle f',v\rangle_H`$ is continuous and complex-linear by the definition of the model form. Let $`\varphi^\circ_H`$ be the [vacuum element](../definitions/grh_is_vacuum_vac_elem.md), whose underlying function is $`e`$. Since $`e`$ is a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(H,\mu)`$, one has $`\varphi^\circ_H(0)=1`$, and $`e`$ is real-valued and even. For all $`a,b\in W`$, expanding $`\beta(a+b,a+b)=1`$ by multiplicativity in each variable and using $`\beta(a,a)=\beta(b,b)=1`$ gives $`\beta(a,b)\beta(b,a)=1`$; since $`|\beta(a,b)|=1`$, it follows that $`\overline{\beta(a,b)}=\beta(a,b)^{-1}=\beta(b,a)`$. Realness and evenness of $`e`$ similarly give $`\overline{e(b-a)}=e(b-a)=e(a-b)`$. Substituting both identities into the definitions of the Heisenberg operator and the model form and applying the reproducing identity for $`f'\in\mathcal S(H)`$ yields

```math
\langle \varrho(a)\varphi^\circ_H,f'\rangle_H
=\int_W \overline{\beta(a,b)\,e(b-a)}\,f'(b)\,d\mu(b)
=\int_W f'(b)\,\beta(b,a)\,e(a-b)\,d\mu(b)
=f'(a).
```

By [conjugate symmetry of the model form](grh_conj_model_inner.md), for every $`a\in W`$,

```math
T(\varrho(a)\varphi^\circ_H)=\overline{\langle \varrho(a)\varphi^\circ_H,f'\rangle_H}=\overline{f'(a)}.
```

Apply the [Wiener-type bound for the vacuum representation](grh_wiener_bound.md) with both vector groups equal to $`W`$, both Haar measures equal to $`\mu`$, the continuous additive homomorphism $`\kappa`$ and the map $`t`$ both equal to the identity, and the comparison function $`g=f'`$. The hypotheses on the groups hold for the finite product of the adelic ring, and the target $`\mathbb C`$ is complete. The model condition makes $`g`$ integrable. The displayed identity gives $`|T(\varrho(z+a)\varphi^\circ_H)|=|g(z+a)|`$ for all $`z,a\in W`$, which is the required comparison. The bound therefore gives a compact set $`B\subseteq W`$ and a finite nonnegative constant $`M`$.

Take the index group to be the additive group of $`E^n`$, the additive homomorphism to be $`\phi(\gamma)=x^{-1}\iota(\gamma)`$, and the model vector to be $`f`$. For each finite subset $`F\subseteq E^n`$, the Wiener bound on the sum of extended norms gives

```math
\sum_{\gamma\in F}|T(\varrho(\phi(\gamma))f)|
\le \#\bigl(\phi^{-1}(B)\bigr)M\|f\|_{L^1(\mu)}.
```

Here $`\#`$ is the cardinality with values in $`\mathbb N\cup\{\infty\}`$. The matrix $`x`$ acts on $`W`$ by a homeomorphism, since multiplication by each of $`x`$ and $`x^{-1}`$ is continuous. Thus $`xB`$ is compact, and $`\phi^{-1}(B)=\iota^{-1}(xB)`$. The coordinatewise diagonal map is injective, and its range is the subgroup of rational adelic vectors $`\iota(E^n)`$. The CM field $`E`$ is totally complex, so $`\iota(E^n)`$ is a lattice of covolume one in $`W`$ by [the fundamental domain of the adele quotient](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md). A lattice of covolume one meets every compact set in a finite set, so, applied to the injective diagonal map and the compact set $`xB`$, this shows that $`\iota^{-1}(xB)`$ is finite.

The finite sums of absolute values consequently have a finite supremum $`S`$. For any $`\varepsilon>0`$, choose a finite $`F_0`$ whose sum of absolute values exceeds $`S-\varepsilon`$. Every finite subset disjoint from $`F_0`$ has sum of absolute values less than $`\varepsilon`$, by adjoining it to $`F_0`$ and using the upper bound $`S`$. For any two finite sets containing $`F_0`$, their symmetric difference is disjoint from $`F_0`$, so the corresponding complex partial sums differ in modulus by less than $`\varepsilon`$. The net of finite complex partial sums is Cauchy and converges by completeness of $`\mathbb C`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/ThetaFunctional.lean#L219-L223)

```lean
lemma summable_modelInner : Summable fun γ ↦ modelInner f' (heisOp (V.vecAtPoint γ) f) :=
  (wiener_bound (modelInner f') (u := vacElem) (by simp [vacuumFn]) (.id _) f'.2.1 id
  (by simp [← conj_modelInner])).elim fun _ ⟨k, _, h⟩ ↦ .of_enorm
  ((h V.vecAtPoint.toAddMonoidHom f).trans_lt ((isCovolOneLattice_ratVectors.finite_preimage
  (k.preimage_smul V.x⁻¹)).cast_ncard_eq ▸ by tauto)).ne
```

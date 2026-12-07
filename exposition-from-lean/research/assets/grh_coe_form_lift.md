---
type: lemma
title: "The Form Lift Agrees with the Theta Lift on Arrow Data"
status: draft
source:
  kind: note
depends_on: [grh_eq_form_lift_of_coe_eq]
uses_definitions: [grh_form_lift, grh_space_2, grh_is_arrow, grh_space_form, grh_space_lift, grh_space_is_form, grh_space_quot_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsArrow.coe_formLift"
  module: "Lib.Weil.Lift.Arrow"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Arrow.lean"
  lines: "63-64"
  statement_hash: "80d4bfbdc1b7"
  proof_hash: "9c07f6552fe7"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n,n'`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`t:n'\to\mathbb Z^\times`$ be sign vectors, and let $`S,T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',t)`$, respectively. Write $`G_S=G(E,s)`$ and $`G_T=G(E,t)`$ for their adelic unitary groups, with archimedean factors $`G_{S,\infty}`$ and $`G_{T,\infty}`$. Let $`X`$ be a complex Banach space, let $`K=(\omega,\theta)`$ be a theta kernel on $`X`$ for $`S,T`$, and let $`e:G_{S,\infty}\to\mathbb C`$ and $`e':G_{T,\infty}\to\mathbb C`$ be arbitrary functions.

Suppose $`\phi\in X`$ is an [arrow](../definitions/grh_is_arrow.md) from $`e`$ to $`e'`$ for $`K`$. This means that for every $`y`$ in the space $`\mathcal A(S,e)`$ of [automorphic forms of type](../definitions/grh_space_form.md) $`e`$, its underlying function $`\bar y`$ is a rapidly decaying automorphic function for $`S`$ and the [theta lift](../definitions/grh_space_lift.md) $`\Theta_K(\phi,\bar y)`$ is a [bounded automorphic form of type](../definitions/grh_space_is_form.md) $`e'`$ on $`T`$, where
```math
\Theta_K(\phi,\bar y)(h)=\int_{G_S}\theta\bigl(\omega(g,h)\phi\bigr)\,\bar y(g)\,d\mu_S(g)\qquad(h\in G_T).
```
Here $`\mu_S`$ is the [cutoff-weighted Haar measure](../definitions/grh_space_quot_measure.md) on $`G_S`$ used to compute quotient integrals. The integral is the Bochner integral, with value zero for a nonintegrable integrand.

Then for every $`y\in\mathcal A(S,e)`$, the underlying function of the form $`\Theta^{\mathrm{form}}_K(\phi,y)\in\mathcal A(T,e')`$, the value of the [chosen bilinear theta lift on forms](../definitions/grh_form_lift.md), equals $`\Theta_K(\phi,\bar y)`$ on all of $`G_T`$.

## Proof

By the arrow hypothesis, $`\Theta_K(\phi,\bar y)`$ is a bounded automorphic form of type $`e'`$ on $`T`$, so it is the underlying function of some $`z\in\mathcal A(T,e')`$. By the [identification of the form-valued theta lift by its underlying function](./grh_eq_form_lift_of_coe_eq.md), $`z=\Theta^{\mathrm{form}}_K(\phi,y)`$, and taking underlying functions gives the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Arrow.lean#L63-L64)

```lean
/-- If φ is an arrow e → e' from S to T, then for every form y of type e on S, `formLift` of φ
and y equals, as a function, the theta lift `Space.lift` of y. -/
lemma coe_formLift y : formLift K e e' φ y = lift K φ y :=
  h.eq_formLift_of_coe_eq ⟨_, (h _).2⟩ rfl ▸ rfl
```

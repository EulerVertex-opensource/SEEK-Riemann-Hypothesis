---
type: lemma
title: "Identification of the form-valued theta lift by its underlying function"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_form_lift, grh_lift_bilin, grh_space_2, grh_space_lift, grh_space_quot_measure, grh_space_form, grh_is_arrow]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsArrow.eq_formLift_of_coe_eq"
  module: "Lib.Weil.Lift.Arrow"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Arrow.lean"
  lines: "55-57"
  statement_hash: "ce80252d8080"
  proof_hash: "779efd70b4d9"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n'`$ be finite index sets, let $`s:n\to\{\pm1\}`$ and $`t:n'\to\{\pm1\}`$ be sign functions, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',t)`$. Write $`G_S=G(E,s)`$ and $`G_T=G(E,t)`$ for the associated adelic groups. Let $`X`$ be a complex Banach space and $`K`$ a theta kernel on $`(S,T)`$ with datum space $`X`$. Write $`\theta_K`$ for its continuous complex-linear functional. Fix arbitrary functions $`e:G_\infty(E,s)\to\mathbb C`$ and $`e':G_\infty(E,t)\to\mathbb C`$, and data $`\varphi,\varphi'\in X`$.

For a datum $`\psi\in X`$ and a function $`f:G_S\to\mathbb C`$, write $`\Theta_K(\psi,f)`$ for the [theta lift](../definitions/grh_space_lift.md), the function on $`G_T`$ given by

```math
\Theta_K(\psi,f)(k)=\int_{G_S}\theta_K\bigl(\omega_K(g,k)\psi\bigr)f(g)\,d\mu_S(g),
```

where $`\mu_S`$ is the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) on $`G_S`$ used to compute quotient integrals. The integral is zero for a nonintegrable integrand. Write $`\bar u`$ for the underlying function of a form $`u`$, and $`\mathcal A(V,a)`$ for the space of [automorphic forms of type](../definitions/grh_space_form.md) $`a`$ on $`V`$. Assume that $`\varphi`$ is an [arrow](../definitions/grh_is_arrow.md) from $`e`$ to $`e'`$ for $`K`$, meaning that for every $`u\in\mathcal A(S,e)`$, the function $`\bar u`$ is rapidly decaying and automorphic for $`S`$, and $`\Theta_K(\varphi,\bar u)`$ is a form of type $`e'`$ on $`T`$.

Then for every $`y\in\mathcal A(S,e)`$ and every $`z\in\mathcal A(T,e')`$, if $`\bar z=\Theta_K(\varphi',\bar y)`$ as functions on $`G_T`$, then

```math
z=\Theta^{\mathrm{form}}_K(\varphi',y),
```

where $`\Theta^{\mathrm{form}}_K`$ is the [chosen bilinear theta lift on forms](../definitions/grh_form_lift.md).

## Proof

By definition, $`\Theta^{\mathrm{form}}_K(\varphi',y)=r_T\bigl(\Theta_K(\varphi',r_R(\bar y))\bigr)`$, where $`r_R`$ and $`r_T`$ are the chosen linear left inverses of the inclusions of the rapidly decaying automorphic functions and of $`\mathcal A(T,e')`$ into the ambient function spaces. The arrow hypothesis makes $`\bar y`$ rapidly decaying, so $`r_R(\bar y)=\bar y`$, and then $`\Theta_K(\varphi',\bar y)=\bar z`$ gives $`r_T(\bar z)=z`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Arrow.lean#L55-L57)

```lean
lemma eq_formLift_of_coe_eq {y} z (a : z.1 = lift K φ' y.1) : z = formLift K e e' φ' y :=
  have l := @leftInverse_apply_of_inj; l (ker_subtype _) z ▸
  congrArg _ (a.trans congr(K.liftBilin φ' $(l (by simp) ⟨_, (h y).1⟩)).symm)
```

---
type: lemma
title: "Equivariance of the theta lift under finite-adelic right translation"
status: draft
source:
  kind: note
depends_on: [grh_eq_form_lift_of_coe_eq, grh_coe_form_lift, grh_lift_equivariant]
uses_definitions: [grh_form_lift, grh_space_2, grh_space_form, grh_is_arrow, grh_rapid_functions, grh_space_lift, grh_form_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsArrow.formRep_formLift"
  module: "Lib.Weil.Lift.Arrow"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Arrow.lean"
  lines: "68-70"
  statement_hash: "0e8d3f61534d"
  proof_hash: "f13b32fbfdae"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n'`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`t:n'\to\mathbb Z^\times`$ be sign functions, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',t)`$, respectively. Put $`G_S=G_\infty(E,s)\times G_f(E,n)`$ and $`G_T=G_\infty(E,t)\times G_f(E,n')`$. Let $`X`$ be a complex Banach space and $`K`$ a theta kernel on $`X`$ for $`S,T`$, with representation $`\omega_K`$ of $`G_S\times G_T`$ on $`X`$.

Let $`e:G_\infty(E,s)\to\mathbb C`$ and $`e':G_\infty(E,t)\to\mathbb C`$ be arbitrary functions. Write $`L_\psi y=\Theta^{\mathrm{form}}_K(\psi,y)`$ for the value of the [chosen bilinear theta lift on forms](../definitions/grh_form_lift.md) on $`(\psi,y)\in X\times\mathcal A(S,e)`$, where $`\mathcal A(V,a)`$ is the space of [automorphic forms of type](../definitions/grh_space_form.md) $`a`$ on $`V`$, and write $`R_{S,e}(k)`$ and $`R_{T,e'}(k')`$ for the finite-adelic right-translation operators on the respective spaces of forms. Suppose $`\phi\in X`$ is an [arrow](../definitions/grh_is_arrow.md) from $`e`$ to $`e'`$ for $`K`$. This means that every $`y\in\mathcal A(S,e)`$ has underlying function in the space $`\mathcal A^{\mathrm{rd}}(S)`$ of [rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md) and that its function-valued [theta lift](../definitions/grh_space_lift.md) $`\Theta_K(\phi,y)`$ is a form of type $`e'`$ on $`T`$. Then for every $`k\in G_f(E,n)`$, $`k'\in G_f(E,n')`$, and $`y\in\mathcal A(S,e)`$, one has the following equality in $`\mathcal A(T,e')`$.

```math
R_{T,e'}(k')L_\phi y
= L_{\omega_K((1,k),(1,k'))\phi}\bigl(R_{S,e}(k)y\bigr).
```

## Proof

Fix $`k,k',y`$ and write $`a=(1,k)\in G_S`$, $`b=(1,k')\in G_T`$, $`\psi=\omega_K(a,b)\phi`$, and $`v=R_{S,e}(k)y`$. Use $`\underline{u}`$ for the underlying function of a form $`u`$. By the definition of $`R_{S,e}`$, $`\underline v(g)=\underline y(ga)`$ for every $`g\in G_S`$, and the target translation acts on underlying functions by right multiplication by $`b`$. In particular, $`z=R_{T,e'}(k')L_\phi y`$ is a form of type $`e'`$ on $`T`$.

The arrow hypothesis gives $`\underline{L_\phi y}=\Theta_K(\phi,\underline y)`$, since [the form lift agrees with the theta lift on arrow data](grh_coe_form_lift.md). Also, $`\underline y`$ is automorphic, since automorphy is part of its form condition. Thus [right-translation equivariance of the theta lift](grh_lift_equivariant.md), applied to $`\underline y`$, $`\phi`$, $`a`$, and $`b`$, gives for every $`q\in G_T`$

```math
\begin{aligned}
\underline z(q)
&=\underline{L_\phi y}(qb)\\
&=\Theta_K(\phi,\underline y)(qb)\\
&=\Theta_K\bigl(\psi,g\mapsto\underline y(ga)\bigr)(q)\\
&=\Theta_K(\psi,\underline v)(q).
\end{aligned}
```

Hence $`\underline z=\Theta_K(\psi,\underline v)`$. Since $`z`$ is already a form of type $`e'`$ and $`v`$ is a form of type $`e`$, the [identification of the form-valued theta lift by its underlying function](grh_eq_form_lift_of_coe_eq.md), with the original arrow hypothesis on $`\phi`$, now gives $`z=L_\psi v`$. Substituting the definitions of $`z`$, $`\psi`$, and $`v`$ proves the asserted equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Arrow.lean#L68-L70)

```lean
/-- If φ is an arrow e → e', then for k, k' in the finite groups of S, T and a form y of type e,
the right translate by k' of L_φ y equals L_{ω(k,k')φ} applied to the translate of y by k. -/
lemma formRep_formLift k k' y : T.formRep _ k' (formLift K e _ φ y) =
  formLift K e e' (K.ω ((1, k), 1, k') φ) (S.formRep e k y) :=
  h.eq_formLift_of_coe_eq _ (h.coe_formLift y ▸ funext (K.lift_equivariant y.2.1 _ _ _) :)
```

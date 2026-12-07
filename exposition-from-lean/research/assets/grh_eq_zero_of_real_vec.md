---
type: lemma
title: "Vanishing of a Weil-model vector from its archimedean theta evaluations"
status: draft
source:
  kind: note
depends_on: [grh_data_ext, lib_strong_approximation, grh_apply_vec_at_point_add, grh_real_vec_real_coord_add]
uses_definitions: [grh_real_vec_2, grh_weil_data, grh_space_2, grh_std_form_2, grh_raw_theta, grh_real_coord]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.eq_zero_of_realVec"
  module: "Lib.Weil.Fock.EntireTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/EntireTheta.lean"
  lines: "22-26"
  statement_hash: "ebd4789d688d"
  proof_hash: "4e7f6d418345"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be a finite index set, let $`s:I\to\mathbb Z^\times`$, and let $`V=(J,X)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,I,s)`$. Thus $`J`$ is an $`I\times I`$ matrix over $`E`$ and $`X\in\mathrm{GL}_I(\mathbb A_E)`$ satisfies $`X^*\iota(J)X=J_{s,\mathbb A}`$, where $`\iota`$ is the diagonal adelic embedding applied entrywise to $`J`$. The [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite part.

Let $`f\in\mathcal S(V)`$, the Banach model attached to the adelic Heisenberg datum of signs $`s`$. For $`a\in\mathbb A_E^I`$, write $`F_f(a)=\theta^{\mathrm{raw}}_V(\varrho_V(a)f)`$ for its evaluation, where $`\theta^{\mathrm{raw}}_V`$ is the [raw theta functional](../definitions/grh_raw_theta.md) of $`V`$. Let $`V_E^\infty`$ be the set of infinite places of $`E`$. For a complex array $`y\in\mathbb C^{V_E^\infty\times I}`$, let $`\lambda_\infty(y)`$ be its image under the [archimedean scaling map](../definitions/grh_real_vec_2.md): the adelic vector with zero finite part and with coordinate $`(2\pi\mathrm{Im}\Phi_w(j))^{-1/2}y_{w,i}`$ at place $`w`$ and index $`i`$, where $`j`$ is the distinguished element of $`\mathcal W_E`$. If $`F_f(\lambda_\infty(y))=0`$ for every such $`y`$, then $`f=0`$ in $`\mathcal S(V)`$.

## Proof

Write $`B=\mathbb C^{V_E^\infty}`$ and $`\mathbb A_E=B\times\mathbb A_{E,f}`$. Let $`\iota_f:E\to\mathbb A_{E,f}`$ be the finite component of $`\iota`$. The map

```math
D:B^I\times E^I\longrightarrow\mathbb A_E^I,\qquad D(z,\gamma)_i=(z_i,\iota_f(\gamma_i))
```

has dense range. Indeed, the [density](../library/cassels_global_fields/assets/lib_strong_approximation.md) of $`E`$ in its finite adeles gives density in each finite-adelic coordinate. Any nonempty basic open set in $`\mathbb A_E^I`$ restricts finitely many coordinates to products of nonempty open sets in $`B`$ and $`\mathbb A_{E,f}`$. In each restricted coordinate choose $`z_i`$ in the specified open set in $`B`$ and $`\gamma_i`$ with $`\iota_f(\gamma_i)`$ in the specified finite-adelic open set. These choices give a point of the range in the basic open set; this is the usual argument that a product of maps with dense range has dense range.

Put $`T(a)=X^{-1}a`$ and $`r(\gamma)=T(\iota\circ\gamma)`$, the adelic coordinates $`X^{-1}\gamma`$ of the rational vector $`\gamma`$. Take $`a=D(z,\gamma)`$ and set $`u=T(a)`$. The finite projection is a ring homomorphism, so taking the finite part commutes with matrix-vector multiplication. Since $`a_f=(\iota\circ\gamma)_f`$, it follows that

```math
u_f=(X^{-1})_f a_f=(X^{-1})_f(\iota\circ\gamma)_f=r(\gamma)_f.
```

Thus $`v=u-r(\gamma)`$ has zero finite part. By the [reconstruction of an adelic vector from its Fock coordinates and finite part](grh_real_vec_real_coord_add.md), $`v=\lambda_\infty(c_\infty(v))`$, where $`c_\infty`$ is the map of [archimedean Fock coordinates](../definitions/grh_real_coord.md), so the hypothesis gives $`F_f(v)=0`$. The [quasi-periodicity of theta functions under rational translations](grh_apply_vec_at_point_add.md), applied to $`-\gamma`$ and $`u`$, now gives

```math
F_f(u)=\beta(r(-\gamma),u)\,F_f(r(-\gamma)+u)=\beta(r(-\gamma),u)\,F_f(v)=0,
```

where $`r(-\gamma)=-r(\gamma)`$ by additivity and $`\beta`$ is the bicharacter of the adelic Heisenberg datum.

The map $`F_f\circ T`$ is continuous by the continuity of the evaluation $`a\mapsto F_f(a)`$ on $`\mathbb A_E^I`$ and continuity of multiplication by the fixed matrix $`X^{-1}`$. The latter follows coordinatewise from continuity of multiplication and finite sums in the adelic topological ring. This map agrees with the continuous zero function on the dense range of $`D`$. Since $`\mathbb C`$ is Hausdorff, two continuous maps that agree on a dense set are equal, so $`F_f\circ T=0`$ everywhere. The inverse of $`T`$ is multiplication by $`X`$, so $`F_f`$ vanishes on all of $`\mathbb A_E^I`$. These are precisely the evaluations of the zero vector, and [extensionality by theta evaluation](grh_data_ext.md) yields $`f=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/EntireTheta.lean#L22-L26)

```lean
/-- An element f of 𝒮(V) whose values f(y) = θ(ϱ(y)f) vanish at all adelic vectors y with finite
part zero is zero. -/
lemma Space.eq_zero_of_realVec (h : ∀ y, f (realVec y) = 0) : f = 0 :=
  V.data_ext ((MulAction.surjective V.x⁻¹).forall.2 ((DenseRange.piMap fun _ ↦
  denseRange_id.prodMap denseRange_algebraMap_finAdele).eq (by
    erw [← V.apply_vecAtPoint_add f <| -snd ∘ ·, ← mulVec_add, ← realVec_realCoord_add (_ *ᵥ _)]
    simp_all [mulVec_eq_sum, Pi.add_def, realVec, snd_sum])))
```

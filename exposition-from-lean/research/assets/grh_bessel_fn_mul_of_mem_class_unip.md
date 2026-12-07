---
type: lemma
title: "Invariance of the Bessel function under the class unipotent subgroup"
status: draft
source:
  kind: note
depends_on: [grh_bessel_fn_rat_to_inf_mul, grh_unipotent_char_eq_of_mem_principal_level, grh_mem_bessel_u, grh_to_lat_basis_mem_bessel_u, grh_simple_root_sum_eq_zero_of_mem_bessel_h]
uses_definitions: [grh_class_unip, grh_bessel_fn, grh_rat_to_inf, grh_rat_to_fin, grh_filling_classes, grh_incl_h_fin, grh_unipotent_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.besselFn_mul_of_mem_classUnip"
  module: "New.Filling.AmplitudeSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/AmplitudeSums.lean"
  lines: "41-44"
  statement_hash: "f2682a0614c4"
  proof_hash: "1659510cc756"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape and $`S`$ a filling datum of shape $`\mathfrak s`$ over $`E`$. Choose $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$. Write $`G_\infty=\prod_{v\mid\infty}G_1`$, where $`G_1`$ is the complex unitary group for the form with $`\varrho`$ hyperbolic planes, the identity form on $`X_0`$, and the entry $`-1`$ on the line spanned by $`z`$. Let $`\gamma\mapsto\gamma_\infty`$ be the [rescaled archimedean image](../definitions/grh_rat_to_inf.md) and $`\gamma\mapsto\gamma_f`$ the [finite adelic image in the lattice basis](../definitions/grh_rat_to_fin.md).

For each double coset $`c`$ in the [class set](../definitions/grh_filling_classes.md) $`\mathcal C_S`$, let $`c_{\mathrm{out}}`$ be its chosen representative and let $`h_c`$ be its [image in the finite adelic group in lattice coordinates](../definitions/grh_incl_h_fin.md). Write $`K(g)`$ for the principal congruence subgroup in the finite adelic group. The [class unipotent subgroup](../definitions/grh_class_unip.md) $`\mathsf U_c(g)`$ consists of the elements $`u`$ of the rational Bessel unipotent subgroup $`\mathsf U(E)`$ of $`G_S(E)`$ for which $`h_c^{-1}u_fh_c\in K(g)`$.

For every $`c\in\mathcal C_S`$, every $`u\in\mathsf U_c(g)`$, and every $`y\in G_\infty`$, one has
```math
W_{S,\sigma}(u_\infty y)=W_{S,\sigma}(y).
```
Here multiplication in $`G_\infty`$ is componentwise, and the equality is between functions on the Bessel coordinate set $`\prod_{v\mid\infty} I_v`$. For $`i=(i_v)_v`$ in that set, the [product of local Bessel coordinates](../definitions/grh_bessel_fn.md) is $`W_{S,\sigma}(y)_i=\prod_{v\mid\infty}W_{v,\sigma}(y_v)_{i_v}`$, where $`I_v`$ and $`W_{v,\sigma}`$ belong to the Bessel system of $`S`$ at $`v`$.

## Proof

Fix $`c`$, $`u`$, and $`y`$ as in the statement, and put $`a=u_f`$. By the definition of $`\mathsf U_c(g)`$, $`u`$ lies in the rational Bessel unipotent subgroup and $`h_c^{-1}ah_c\in K(g)`$. Let $`x`$ be the image of $`u`$ under the entrywise embedding into the finite adelic unitary group in the standard basis. By the [entrywise membership criterion](grh_mem_bessel_u.md), the level blocks of $`u`$ are zero below the diagonal and are identity matrices on the diagonal. The embedding preserves these blocks, so the same criterion gives Bessel unipotent membership for $`x`$. By [invariance of membership under change to the lattice basis](grh_to_lat_basis_mem_bessel_u.md), the conjugate $`a=B^{-1}xB`$, where $`B`$ is the lattice basis matrix of $`S`$, lies in the finite adelic Bessel unipotent subgroup in lattice coordinates. This subgroup also contains the identity.

Write $`\chi_S`$ for the [unipotent character](../definitions/grh_unipotent_char.md). Apply the [equality of unipotent character values modulo the principal level](grh_unipotent_char_eq_of_mem_principal_level.md) to the pair $`(1,a)`$ and the representative $`c_{\mathrm{out}}`$. The required level condition for this pair is $`1^{-1}(h_c^{-1}ah_c)\in K(g)`$, which holds by the defining condition on $`u`$. This gives $`\chi_S(a)=\chi_S(1)`$. Since the identity belongs to the middle subgroup $`\mathsf H`$ fixing both hyperbolic basis blocks pointwise and fixing $`z`$, its [simple-root sum vanishes](grh_simple_root_sum_eq_zero_of_mem_bessel_h.md). Thus $`\chi_S(1)`$ is the value of the self-dual additive character at zero, which is $`1`$.

By the [transformation of the Bessel function under rational unipotent left translation](grh_bessel_fn_rat_to_inf_mul.md), applied to the rational unipotent element $`u`$ and the tuple $`y`$,
```math
W_{S,\sigma}(u_\infty y)=\chi_S(a)^{-1}\,W_{S,\sigma}(y),
```
where the complex scalar acts pointwise on the coordinate functions. Since $`\chi_S(a)=1`$, its inverse is $`1`$, and multiplication by this scalar fixes every coordinate. This proves the equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/AmplitudeSums.lean#L41-L44)

```lean
lemma besselFn_mul_of_mem_classUnip {c} (u : S.classUnip c) y : S.besselFn (S.ratToInf u * y) =
  S.besselFn y := have := u.2
  by simp_all [classUnip, besselFn_ratToInf_mul,
    unipotentChar_eq_of_mem_principalLevel (one_mem _) _ c.out]
```

---
type: lemma
title: "Modulus at T of an S-unit through its infinite absolute values"
status: draft
source:
  kind: note
depends_on: [grh_gen_index_eq_inv_prod_norm, lib_product_formula, lib_module_local_field]
uses_definitions: [grh_cm_type_2, grh_integral_place, grh_gen_index_2, grh_place_embedding]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.md_evalPlaces_rpow_half"
  module: "New.Filling.GlobalToLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalToLocal.lean"
  lines: "222-228"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) $`(\Phi_v)_v`$, $`v`$ running over the infinite places of $`E`$. Let $`T`$ be a finite set of finite places of $`E`$ stable under conjugation, and let $`A=\prod_{w\in T}E_w`$ carry an [integral place structure](../definitions/grh_integral_place.md) $`P`$ with modulus $`\mathrm{mod}_P`$. Let $`x\in E^\times`$ be such that both $`x`$ and $`x^{-1}`$ are integral at every finite place outside $`T`$, and let $`x_T\in A^\times`$ be its diagonal image. Then

```math
\mathrm{mod}_P(x_T)^{1/2}=\Bigl(\prod_v|\Phi_v(x)|\Bigr)^{-1}
```

in $`[0,\infty]`$.

## Proof

For a finite place $`w`$ write $`v_w`$ for the normalized discrete valuation of $`E_w`$, $`N(w)`$ for the number of elements of its residue field, and $`\|\cdot\|_w`$ for the norm on $`E_w`$. Saying that $`y\in E`$ is integral at $`w`$ means $`v_w(y)\ge0`$. Write $`\mathrm{ind}_A`$ for the [generalised index](../definitions/grh_gen_index_2.md) of the locally compact ring $`A`$. Put $`\Pi=\prod_v|\Phi_v(x)|`$, a positive real number because each $`\Phi_v`$ is injective and $`x\ne0`$.

**Claim 1.** $`\mathrm{mod}_P(x_T)=\prod_{w\in T}\|x\|_w`$, and this is a positive real number.

*Proof.* The components of $`x_T`$ are the images of $`x`$ in the fields $`E_w`$, $`w\in T`$. They are nonzero because $`x\ne0`$, so $`x_T`$ is a unit of $`A`$. By [the generalized index as the reciprocal of the product of local norms](grh_gen_index_eq_inv_prod_norm.md), $`\mathrm{ind}_A(x_T)=\bigl(\prod_{w\in T}\|x\|_w\bigr)^{-1}`$. Each factor $`\|x\|_w`$ is positive, so this is a positive real number. (For $`T=\emptyset`$ the empty product is $`1`$.) Requirement 3 of an [integral place structure](../definitions/grh_integral_place.md) gives $`\mathrm{mod}_P(x_T)=\bigl(\max(\mathrm{ind}_A(x_T),0)\bigr)^{-1}`$, with the inverse taken in $`[0,\infty]`$. The argument of the inverse is the positive real number $`\mathrm{ind}_A(x_T)`$, so the inverse is the real inverse, namely $`\prod_{w\in T}\|x\|_w\in(0,\infty)`$. $`\square`$

**Claim 2.** For every finite place $`w`$ of $`E`$, $`\|x\|_w=N(w)^{-v_w(x)}`$. This is the factor $`|x|_{w}`$ of $`w`$ in the normalization of the [product formula](../library/neukirch_algebraic_number_theory/assets/lib_product_formula.md).

*Proof.* The norm on $`E_w`$ is the module of $`E_w`$: for $`a\in E_w^\times`$, $`\|a\|_w`$ is the factor by which multiplication by $`a`$ scales additive Haar measure. Equivalently, $`\mathrm{ind}_{E_w}(a)=\|a\|_w^{-1}`$; this is the case $`T=\{w\}`$ of the result used in Claim 1. By [the module of a local field](../library/weil_basic_number_theory/assets/lib_module_local_field.md), the module of $`a\in E_w^\times`$ is $`N(w)^{-v_w(a)}`$, since the residue field of $`E_w`$ has $`N(w)`$ elements. Applying this to the image of $`x`$ gives the claim. The right-hand side is $`\mathfrak N(\mathfrak p)^{-v_{\mathfrak p}(x)}`$ for the prime $`\mathfrak p`$ of $`w`$, which is the factor in the [product formula](../library/neukirch_algebraic_number_theory/assets/lib_product_formula.md). $`\square`$

**Claim 3.** For every finite place $`w\notin T`$, $`\|x\|_w=1`$.

*Proof.* By hypothesis $`x`$ and $`x^{-1}`$ are integral at $`w`$, so $`v_w(x)\ge0`$ and $`v_w(x^{-1})=-v_w(x)\ge0`$. Hence $`v_w(x)=0`$, and Claim 2 gives $`\|x\|_w=N(w)^0=1`$. $`\square`$

**Claim 4.** For every infinite place $`v`$ of $`E`$, the factor of $`v`$ in the [product formula](../library/neukirch_algebraic_number_theory/assets/lib_product_formula.md) is $`|x|_v=|\Phi_v(x)|^2`$.

*Proof.* $`E`$ is a CM field, hence totally complex ([CM type](../definitions/grh_cm_type_2.md), item 2), so every infinite place $`v`$ is complex. In the [product formula](../library/neukirch_algebraic_number_theory/assets/lib_product_formula.md), the factor of a complex place given by an embedding $`\tau\colon E\to\mathbb C`$ is $`|\tau(x)|^2`$. The two embeddings inducing $`v`$ are $`\tau`$ and $`\bar\tau`$, and $`|\bar\tau(x)|=|\tau(x)|`$, so the factor does not depend on which one is chosen. The [chosen embedding](../definitions/grh_place_embedding.md) $`\Phi_v`$ induces $`v`$, so the factor is $`|\Phi_v(x)|^2`$. $`\square`$

**Claim 5.** $`\prod_{w\in T}\|x\|_w\cdot\Pi^2=1`$.

*Proof.* Apply the [product formula](../library/neukirch_algebraic_number_theory/assets/lib_product_formula.md) to $`x\in E^\times`$. It says that $`|x|_u=1`$ for almost all places $`u`$ and that $`\prod_u|x|_u=1`$. Split the places into three groups. The finite places in $`T`$ contribute $`\prod_{w\in T}\|x\|_w`$ (Claim 2). The finite places outside $`T`$ contribute $`1`$ each (Claims 2 and 3). The infinite places contribute $`\prod_v|\Phi_v(x)|^2=\Pi^2`$ (Claim 4). Only finitely many factors differ from $`1`$, so the product is a finite product and the claim follows. $`\square`$

**Conclusion.** By Claims 1 and 5, $`\mathrm{mod}_P(x_T)=\prod_{w\in T}\|x\|_w=\Pi^{-2}`$, a positive real number. On a finite nonnegative real $`r`$, the power $`r^{1/2}`$ in $`[0,\infty]`$ is the real square root of $`r`$. Hence

```math
\mathrm{mod}_P(x_T)^{1/2}=\sqrt{\Pi^{-2}}=\Pi^{-1}=\Bigl(\prod_v|\Phi_v(x)|\Bigr)^{-1}.
```

Here $`\Pi\in(0,\infty)`$, so the inverse in $`[0,\infty]`$ is the real inverse, and $`\prod_v|\Phi_v(x)|`$ computed in $`[0,\infty]`$ is the same finite product. This proves the statement. $`\blacksquare`$

For any $`y\in E^\times`$ integral outside $`T`$, write $`y_T`$ for its diagonal image in $`A`$. The [product formula](../library/neukirch_algebraic_number_theory/assets/lib_product_formula.md) gives $`\sqrt{\mathrm{ind}_A(y_T)}\le\prod_v|\Phi_v(y)|`$ because the finite-place factors outside $`T`$ are at most $`1`$. Applying the bound to $`x`$ gives $`\sqrt{\mathrm{ind}_A(x_T)}\le\Pi`$. Applying it to $`x^{-1}`$ and taking reciprocals gives the reverse inequality, since the generalized index and the infinite absolute values take reciprocal values on inverses. Thus $`\sqrt{\mathrm{ind}_A(x_T)}=\Pi`$, which also follows directly from Claims 1 and 5.

## Formalization

```lean
lemma _root_.IntegralPlace.md_evalPlaces_rpow_half {x : Eˣ} (h : ↑x ∈ ratIntegralOff T ∧
  ↑x⁻¹ ∈ ratIntegralOff T) : P.md (evalPlaces T x) ^ (2⁻¹ : ℝ) = (∏ v, ‖Φ v x.1‖ₑ)⁻¹
```

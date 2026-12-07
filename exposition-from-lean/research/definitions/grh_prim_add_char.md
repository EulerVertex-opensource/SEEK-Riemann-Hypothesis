---
type: definition
title: "Primitive additive character of the residue ring of a modulus"
status: draft
depends_on: [grh_modulus_2, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.primAddChar"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "167-168"
  statement_hash: "ad98170511a5"
  proof_hash: "0a1ac1f7d345"
uses_definitions: [grh_std_lattice_psi0]
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place. Let $`\mathfrak m`$ be a [modulus](grh_modulus_2.md), given by a nonzero ideal $`\mathfrak m\subseteq\mathcal O_E`$ such that $`\mathfrak m\subseteq w`$ implies $`\mathfrak m\nsubseteq\bar w`$ for every finite prime $`w`$ of $`E`$. Assume $`E`$ is equipped with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$, and write $`j\in E`$ and $`\alpha\in(\mathbb A_{E,f})^\times`$ for its specified element and finite idele.

Write $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place. Let $`\rho\colon\widehat{\mathcal O}_E\to\mathcal O_E/\mathfrak m`$ be the chosen surjective ring homomorphism extending reduction on $`\mathcal O_E`$. Let $`t\in(\mathbb A_{E,f})^\times`$ be the chosen integral finite idele that equals $`1`$ at every finite prime not dividing $`\mathfrak m`$ and satisfies $`\ker\rho=t\widehat{\mathcal O}_E`$. Write $`\psi_f`$ for the standard circle-valued additive character of the finite adeles, given by $`\psi_f(y)=\exp(2\pi i\,\mathrm{Tr}_{E/\mathbb Q}(a))`$ for any $`a\in E`$ with $`y-a\in\widehat{\mathcal O}_E`$.

Let $`\psi_0\colon\mathbb A_{E,f}\to\mathbb C`$ be the [additive character attached to the Weil datum](grh_std_lattice_psi0.md), given by $`\psi_0(u)=\psi_f(j\alpha\bar\alpha\,u)`$ viewed in $`\mathbb C`$, where the product is taken in $`\mathbb A_{E,f}`$ using the diagonal image of $`j`$ and the CM involution on $`\alpha`$. Because $`E`$ is a CM number field with a chosen CM type and Weil datum $`\mathcal W_E`$, and $`\mathfrak m`$ is a modulus of $`E`$ with chosen reduction map $`\rho`$ and idele generator $`t`$, the hypotheses of [surjectivity of reduction](../assets/grh_reduction_surjective.md), [the kernel criterion for the chosen idele generator](../assets/grh_generator_spec.md), and [self-duality](../assets/grh_forall_psi0_mul_eq_one_iff.md) of $`\widehat{\mathcal O}_E`$ under $`\psi_0`$ are satisfied.

This yields the existence of a primitive additive character of $`\mathcal O_E/\mathfrak m`$ descending from $`x\mapsto\psi_0(t^{-1}x)`$ on $`\widehat{\mathcal O}_E`$. Indeed, if $`\tilde r_1,\tilde r_2\in\widehat{\mathcal O}_E`$ satisfy $`\rho(\tilde r_1)=\rho(\tilde r_2)`$, then $`\rho(\tilde r_1-\tilde r_2)=0`$, so [the kernel criterion](../assets/grh_generator_spec.md) gives $`t^{-1}(\tilde r_1-\tilde r_2)\in\widehat{\mathcal O}_E`$. By [self-duality](../assets/grh_forall_psi0_mul_eq_one_iff.md) under $`\psi_0`$ applied with $`z=t^{-1}(\tilde r_1-\tilde r_2)`$ and $`u=1\in\widehat{\mathcal O}_E`$, we have $`\psi_0(t^{-1}(\tilde r_1-\tilde r_2))=1`$, and hence $`\psi_0(t^{-1}\tilde r_1)=\psi_0(t^{-1}\tilde r_2)`$. Since $`\rho`$ is surjective by [surjectivity of reduction](../assets/grh_reduction_surjective.md), setting $`\psi_{\mathfrak m}(r)=\psi_0(t^{-1}\tilde r)`$ for any lift $`\tilde r\in\widehat{\mathcal O}_E`$ of $`r`$ defines a map $`\psi_{\mathfrak m}\colon\mathcal O_E/\mathfrak m\to\mathbb C`$. It is an additive character because $`\rho`$ is a ring homomorphism and $`\psi_0`$ is an additive character: $`\psi_{\mathfrak m}(0)=\psi_0(0)=1`$, and if $`\tilde r,\tilde s\in\widehat{\mathcal O}_E`$ lift $`r,s\in\mathcal O_E/\mathfrak m`$, then $`\tilde r+\tilde s`$ lifts $`r+s`$ and $`\psi_{\mathfrak m}(r+s)=\psi_0(t^{-1}(\tilde r+\tilde s))=\psi_{\mathfrak m}(r)\psi_{\mathfrak m}(s)`$. Moreover, for any nonzero $`a\in\mathcal O_E/\mathfrak m`$, choosing a lift $`\tilde a\in\widehat{\mathcal O}_E`$ via [surjectivity of reduction](../assets/grh_reduction_surjective.md) gives $`\rho(\tilde a)\ne 0`$, so [the kernel criterion](../assets/grh_generator_spec.md) implies $`t^{-1}\tilde a\notin\widehat{\mathcal O}_E`$. By [self-duality](../assets/grh_forall_psi0_mul_eq_one_iff.md) under $`\psi_0`$, there exists $`u\in\widehat{\mathcal O}_E`$ with $`\psi_0(t^{-1}\tilde a u)\ne 1`$; putting $`b=\rho(u)\in\mathcal O_E/\mathfrak m`$ gives $`\rho(\tilde a u)=ab`$ and hence $`\psi_{\mathfrak m}(ab)=\psi_0(t^{-1}\tilde a u)\ne 1`$, so $`r\mapsto\psi_{\mathfrak m}(ar)`$ is nontrivial.

We write $`\psi_{\mathfrak m}\colon\mathcal O_E/\mathfrak m\to\mathbb C`$ for a chosen primitive additive character satisfying this descent formula. As an additive character it satisfies $`\psi_{\mathfrak m}(0)=1`$ and $`\psi_{\mathfrak m}(r+s)=\psi_{\mathfrak m}(r)\psi_{\mathfrak m}(s)`$ for all $`r,s\in\mathcal O_E/\mathfrak m`$. The selected character is primitive, that is, $`r\mapsto\psi_{\mathfrak m}(ar)`$ is nontrivial for every nonzero $`a\in\mathcal O_E/\mathfrak m`$, and, for every $`r\in\mathcal O_E/\mathfrak m`$ and every lift $`\tilde r\in\widehat{\mathcal O}_E`$ with $`\rho(\tilde r)=r`$, it satisfies
```math
\psi_{\mathfrak m}(r)=\psi_f\!\left(j\alpha\bar\alpha\,t^{-1}\tilde r\right).
```
The circle value on the right is viewed in $`\mathbb C`$. Surjectivity of $`\rho`$ makes the formula determine the character uniquely on the entire residue ring, including the case $`\mathfrak m=\mathcal O_E`$, when its sole value is $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L167-L168)

```lean
/-- The additive character r ↦ ψ_f(ȷ α ᾱ t⁻¹ r̃) of O_E/𝔪, where t is the chosen idele
generating 𝔪 and r̃ ∈ Ô lifts r. -/
def primAddChar := (exists_primitive_residue_addChar ⟨𝔪.reduction_surjective,
  𝔪.generator_spec.2.2⟩ forall_psi₀_mul_eq_one_iff).choose
```

---
type: lemma
title: "Evaluation of the primitive residue character on integral finite adeles"
status: draft
source:
  kind: note
depends_on: [grh_reduction_surjective, grh_generator_spec, grh_forall_psi0_mul_eq_one_iff]
uses_definitions: [grh_prim_add_char, grh_std_lattice_psi0, grh_modulus_generator, grh_weil_data, grh_modulus_reduction]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.primAddChar_reduction"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "172-173"
  statement_hash: "32561080bece"
  proof_hash: "e266ce5cab3c"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and write $`\widehat{\mathcal O}_E`$ for the subring of the finite adele ring $`\mathbb A_{E,f}`$ consisting of adeles integral at every finite place. Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ such that, for every finite prime $`\mathfrak p`$ containing $`\mathfrak m`$, the conjugate prime $`\overline{\mathfrak p}`$ does not contain $`\mathfrak m`$. Take any $`x\in\widehat{\mathcal O}_E`$ and equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$.

Let $`\mathrm{red}_{\mathfrak m}\colon\widehat{\mathcal O}_E\to\mathcal O_E/\mathfrak m`$ be the chosen reduction map and $`t_{\mathfrak m}\in\mathbb A_{E,f}^{\times}`$ the chosen integral finite idele generating its kernel, the [idele generator](../definitions/grh_modulus_generator.md) of $`\mathfrak m`$. Write $`\psi_{\mathfrak m}`$ for the complex-valued [primitive additive character](../definitions/grh_prim_add_char.md) on $`\mathcal O_E/\mathfrak m`$. With $`j`$ and $`\alpha`$ from the Weil datum, put $`\psi_0(u)=\psi_f(j\alpha\overline{\alpha}\,u)`$ for $`u\in\mathbb A_{E,f}`$, where $`\psi_f`$ is the standard finite-adelic additive character viewed as complex-valued. Then

```math
\psi_{\mathfrak m}(\mathrm{red}_{\mathfrak m}(x))=\psi_0(t_{\mathfrak m}^{-1}x).
```

## Proof

Since $`\mathfrak m`$ is a modulus of the CM field $`E`$, [surjectivity of reduction](grh_reduction_surjective.md) gives an integral lift of every residue, and the [kernel criterion for the chosen idele](grh_generator_spec.md) says that an integral adele $`a`$ reduces to zero exactly when $`t_{\mathfrak m}^{-1}a`$ is integral. The chosen CM type and Weil datum give [self-duality](grh_forall_psi0_mul_eq_one_iff.md) under $`\psi_0`$, so a finite adele $`z`$ is integral exactly when $`\psi_0(zb)=1`$ for every integral $`b`$.

If two integral lifts $`a,a'`$ have the same residue, the kernel criterion gives $`t_{\mathfrak m}^{-1}(a-a')\in\widehat{\mathcal O}_E`$. Self-duality with $`b=1`$ gives $`\psi_0(t_{\mathfrak m}^{-1}(a-a'))=1`$, so $`\psi_0(t_{\mathfrak m}^{-1}a)=\psi_0(t_{\mathfrak m}^{-1}a')`$. By surjectivity this defines a character on the residue ring, since the reduction map preserves addition and $`a\mapsto\psi_0(t_{\mathfrak m}^{-1}a)`$ is an additive character.

For a nonzero residue $`r`$, take an integral lift $`a`$. The kernel criterion gives $`t_{\mathfrak m}^{-1}a\notin\widehat{\mathcal O}_E`$, so self-duality gives an integral $`b`$ with $`\psi_0(t_{\mathfrak m}^{-1}ab)\ne1`$. As $`ab`$ lifts $`r\mathrm{red}_{\mathfrak m}(b)`$, this witnesses primitivity. The defining choice of $`\psi_{\mathfrak m}`$ takes a primitive character satisfying the resulting formula on all integral lifts, which gives the asserted identity at $`x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L172-L173)

```lean
/-- For x in Ô, the character ψ′ of O_E/𝔪 takes at the reduction of x the value ψ₀(𝗆⁻¹x), with 𝗆
the chosen idele of 𝔪 and ψ₀ = ψ_f(ȷαᾱ·). -/
@[simp] lemma primAddChar_reduction : 𝔪.primAddChar (𝔪.reduction x) =
  psi₀ E (𝔪.generator⁻¹ * x) := by grind [primAddChar]
```

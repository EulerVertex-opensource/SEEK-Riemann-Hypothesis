---
type: lemma
title: "Unramifiedness of the associated algebraic Hecke character"
status: draft
source:
  kind: note
depends_on: [grh_char_unramified_at_upsilon, grh_char_unramified_at]
uses_definitions: [grh_has_weight_to_algebraic, grh_has_weight, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AutChar.HasWeight.charUnramifiedAt_toAlgebraic"
  module: "Lib.ClassField.HeckeL.AutCharLFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeL/AutCharLFunction.lean"
  lines: "93-94"
  statement_hash: "ee2864d85f9b"
  proof_hash: "fee61214bdd6"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`e`$ be an integer-valued function on the infinite places of $`E`$, and let $`\nu`$ be a continuous circle-valued character of the norm-one adeles of $`E`$, trivial on the norm-one elements of $`E^\times`$. For each finite place $`t`$, let $`\psi_t`$ be a multiplicative character of $`\kappa_t`$ with values in $`\mathbb C`$, where $`\kappa_t`$ is the residue field at $`t`$. Assume that $`\nu`$ [has weight](../definitions/grh_has_weight.md) $`e`$ with tame residue characters $`\psi`$.

Let $`w`$ be a finite place, and assume $`\psi_w=1`$ and $`\psi_{\bar w}=1`$, where $`\bar w`$ is the conjugate place. For any choice of [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ and any integers $`k,j`$, let $`\theta_{k,j}\colon\mathbb A_{E,f}^\times\to\mathbb C^\times`$ be the finite-idele character of the [algebraic Hecke character](../definitions/grh_has_weight_to_algebraic.md) $`\nu^{\mathrm{alg}}_{k,j}`$. Then $`\theta_{k,j}`$ is unramified at $`w`$. Explicitly, for every $`u\in E_w^\times`$ with multiplicative valuation $`v_w(u)=1`$, one has $`\theta_{k,j}([u]_w)=1`$, where $`[u]_w`$ is the finite idele with component $`u`$ at $`w`$ and $`1`$ elsewhere.

## Proof

Let $`u\in E_w^\times`$ with $`v_w(u)=1`$. By construction $`\theta_{k,j}([u]_w)=\rho([u]_w)\,(\sqrt{q_w})^{(2j-k)m}`$, where $`\rho`$ is the finite part of $`\nu^{\mathrm{BC}}\upsilon^{-k}`$ with $`\nu^{\mathrm{BC}}(x)=\nu(x/\bar x)`$, $`q_w=|\kappa_w|`$ is the cardinality of the residue field at $`w`$, and $`m`$ is the integer with $`v_w(u)=\exp(m)`$, so $`m=0`$. Hence $`(\sqrt{q_w})^{(2j-k)m}=1`$. Since $`\nu`$ has weight $`e`$ with tame residue characters $`\psi`$ satisfying $`\psi_w=1`$ and $`\psi_{\bar w}=1`$ (whether $`w=\bar w`$ or not), [unramifiedness of base change when both conjugate residue characters are trivial](grh_char_unramified_at.md) implies that the finite part $`\nu^{\mathrm{BC}}_f`$ of $`\nu^{\mathrm{BC}}`$ is unramified at $`w`$, so $`\nu^{\mathrm{BC}}_f([u]_w)=1`$. Since $`\upsilon`$ is a splitting character from $`\mathcal W_E`$ and $`v_w(u)=1`$, [the splitting character is unramified at every finite place](./grh_char_unramified_at_upsilon.md) gives $`\upsilon_f([u]_w)=1`$. Therefore $`\rho([u]_w)=\nu^{\mathrm{BC}}_f([u]_w)\,\upsilon_f([u]_w)^{-k}=1`$, and consequently $`\theta_{k,j}([u]_w)=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeL/AutCharLFunction.lean#L93-L94)

```lean
lemma charUnramifiedAt_toAlgebraic : CharUnramifiedAt (h.toAlgebraic k j).1.1 w :=
  fun _ _ ↦ by ext; simp [toAlgebraic, h.charUnramifiedAt .., charUnramifiedAt_upsilon .., *]
```

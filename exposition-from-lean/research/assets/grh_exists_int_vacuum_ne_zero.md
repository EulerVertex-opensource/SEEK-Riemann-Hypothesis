---
type: lemma
title: "Nonvanishing of the scaled vacuum on the finite adelic slice"
status: draft
source:
  kind: note
depends_on: [grh_norm_data_inner_le, grh_exists_is_jet_conjugate_generator, grh_space_smul_apply, grh_data_inner_vac_elem_vac_elem]
uses_definitions: [grh_int_vacuum, grh_fin_vec_2, grh_vac_elem, grh_parameters_2, grh_parameters_e, grh_space_2, grh_space_is_std, grh_parameters_alpha, grh_vacuum_scale, grh_raw_theta, grh_data_inner]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.exists_intVacuum_ne_zero"
  module: "New.Curve.IntegralVacuum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/IntegralVacuum.lean"
  lines: "97-98"
  statement_hash: "11f370fa1f40"
  proof_hash: "b054941f519e"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md), so $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$ and let $`E=E(P,s)`$ be the [cyclotomic extension](../definitions/grh_parameters_e.md) of $`K=\mathbb Q(i\sqrt d)`$ of conductor parameter $`N_1(P,s)`$, with its specified CM type and Weil data. Let $`I`$ be a finite index set, let $`\varepsilon:I\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`I`$ and $`\varepsilon`$. Assume $`V`$ is [standard](../definitions/grh_space_is_std.md), meaning that $`\varepsilon(i)=1`$ for every $`i\in I`$ and that the adelic point of $`V`$ is the identity matrix.

Write $`\mathbb A_{E,f}`$ for the finite adele ring and $`\alpha=\alpha(P,s)\in\mathbb A_{E,f}^\times`$ for the [finite idele](../definitions/grh_parameters_alpha.md) in the Weil data. For $`x\in\mathbb A_{E,f}^I`$, the [finite-place vector embedding](../definitions/grh_fin_vec_2.md) is given by $`\lambda_f(x)_i=(0,\alpha x_i)`$, with zero at every infinite place. Let $`\varphi^\circ_V\in\mathcal S(V)`$ be the [vacuum vector](../definitions/grh_vac_elem.md) and let $`c_{\mathrm{vac}}=c_{\mathrm{vac}}(P,s)`$ be the [vacuum scaling factor](../definitions/grh_vacuum_scale.md), the scalar selected from the rank-one standard-space case of the [existence theorem for jet-conjugate generators](grh_exists_is_jet_conjugate_generator.md). Let $`\theta^{\mathrm{vac}}_V=c_{\mathrm{vac}}^{|I|}\varphi^\circ_V`$ be the [scaled vacuum](../definitions/grh_int_vacuum.md). Evaluation of $`f\in\mathcal S(V)`$ at an adelic vector $`y`$ means $`\theta^{\mathrm{raw}}_V(\varrho_V(y)f)`$, the [raw theta functional](../definitions/grh_raw_theta.md) applied after Heisenberg translation. Then there exists $`x\in\mathbb A_{E,f}^I`$ such that

```math
\theta^{\mathrm{vac}}_V(\lambda_f(x))\ne 0.
```

## Proof

By its definition, the scalar $`c_{\mathrm{vac}}`$ is nonzero. Hence $`c_{\mathrm{vac}}^{|I|}`$ is nonzero, including when $`I`$ is empty, in which case the power is $`1`$. Suppose that $`\theta^{\mathrm{vac}}_V(\lambda_f(x))=0`$ for every $`x\in\mathbb A_{E,f}^I`$. By [the rule for scalar multiplication under theta evaluation](grh_space_smul_apply.md), each such value is $`c_{\mathrm{vac}}^{|I|}\varphi^\circ_V(\lambda_f(x))`$. Cancelling the nonzero scalar gives $`\varphi^\circ_V(\lambda_f(x))=0`$ for every $`x`$.

Apply [the bound of the diagonal Weil pairing by its finite-adelic values](grh_norm_data_inner_le.md) to $`f=\varphi^\circ_V`$ with the real bound $`M=0`$. Its hypothesis holds because each of these vacuum values has norm zero. Writing $`\langle\cdot,\cdot\rangle_V`$ for the [bounded sesquilinear form](../definitions/grh_data_inner.md) on $`\mathcal S(V)`$, we obtain

```math
\bigl|\langle \varphi^\circ_V,\varphi^\circ_V\rangle_V\bigr|\le 0^2=0.
```

But [the normalization of the adelic vacuum](grh_data_inner_vac_elem_vac_elem.md) gives $`\langle\varphi^\circ_V,\varphi^\circ_V\rangle_V=1`$, so the inequality would imply $`1\le 0`$. This contradiction proves the claimed existence.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/IntegralVacuum.lean#L97-L98)

```lean
lemma Parameters.exists_intVacuum_ne_zero : ∃ x, intVacuum V (finVec x) ≠ 0 := by
  simpa [intVacuum] using norm_dataInner_le (f := V.vacElem) (M := 0).mt
```

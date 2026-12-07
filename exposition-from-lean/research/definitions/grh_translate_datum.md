---
type: definition
title: "Finite Heisenberg translate of the normalized vacuum"
status: draft
depends_on: [grh_data_translations, grh_hom_x, grh_data_2, grh_fin_heis_op, grh_semichar, grh_fin_vec_2, grh_vacuum_scale]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.translateDatum"
  module: "New.Exchange.CrudeModularData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeModularData.lean"
  lines: "52-53"
  statement_hash: "b4767cced344"
  proof_hash: "91e2208b9d6f"
uses_definitions: [grh_int_vacuum, grh_heis_fin_part]
---

## Statement

Fix parameters $`P`$ and [admissible data](grh_data_2.md) $`D`$ for $`P`$. Let $`s`$ be the exponent of $`D`$, $`E=E(P,s)`$ the CM field at $`s`$, $`r`$ the row rank of $`D`$, and $`m`$ its number of theta lifts. Equip $`E`$ with its prescribed CM type and the [tower Weil datum](../assets/grh_gap_inst_weil_data_e.md) at $`(P,s)`$. Use this datum throughout for the theta kernels, the Heisenberg model and its vacuum, the semicharacter, the finite-place embedding and the rank-one normalization. For each $`i\in\mathbb N`$, let

```math
n_i=\max(r+1-m,0)+i(5r+1),\qquad X_i=\{q\in\mathbb N:q<\max(n_i-1,0)\}\sqcup\{\ast\}.
```

Let $`x=(x_i)_{i\in\mathbb N}`$ be a family of [finite adelic translation matrices](grh_data_translations.md), with $`x_i\colon X_{i+1}\times X_i\to\mathbb A_{E,f}`$, rows indexed by $`X_{i+1}`$ and columns by $`X_i`$.

For any $`j\in\mathbb N`$, put $`I_j=X_{j+1}\times X_j`$. Let $`V_j=\mathrm{Hom}(X_j,X_{j+1})`$ be the [Hermitian Hom space](grh_hom_x.md) from the standard definite space on $`X_j`$ to the standard definite space on $`X_{j+1}`$, and let $`e_j`$ be its vacuum vector in the adelic Heisenberg model $`\mathcal S(V_j)`$. For $`a\colon I_j\to\mathbb A_{E,f}`$, the [finite Heisenberg operator](grh_fin_heis_op.md) $`\varrho_f(a)`$ of $`V_j`$ on this model is

```math
\varrho_f(a)=\mathrm{sc}(a)\,\varrho_{V_j}(\lambda_f(a)),
```

where the scalar $`\mathrm{sc}(a)`$ is the standard lattice [semicharacter](grh_semichar.md) evaluated at $`a`$, the [finite-place vector embedding](grh_fin_vec_2.md) has coordinates $`\lambda_f(a)_i=(0,\alpha(P,s)a_i)`$ for $`i\in I_j`$, with $`\alpha(P,s)`$ the finite idele of the tower datum, and $`\varrho_{V_j}`$ is the Heisenberg action on the model. The finite part is the complex linear span

```math
\mathcal W_f(V_j)=\mathrm{span}_{\mathbb C}\{\varrho_f(a)e_j\mid a\colon I_j\to\mathbb A_{E,f}\}.
```

Let $`c_{\mathrm{vac}}`$ be the [rank-one vacuum scaling factor](grh_vacuum_scale.md) at $`(P,s)`$, chosen for the standard rank-one space with this same Weil datum. The [normalized vacuum](grh_int_vacuum.md) of $`V_j`$ is $`\Upsilon_j=c_{\mathrm{vac}}^{|I_j|}e_j`$, with $`|I_j|=|X_{j+1}|\,|X_j|`$. The definition regards $`\Upsilon_j`$ as an element of $`\mathcal W_f(V_j)`$ and applies the [restriction of the finite Heisenberg operator](grh_heis_fin_part.md) at $`x_j`$ to it. Thus we write $`x\cdot\Upsilon_j`$ for the element of $`\mathcal W_f(V_j)`$ with underlying vector

```math
\varrho_f(x_j)\bigl(c_{\mathrm{vac}}^{|I_j|}e_j\bigr),
```

where [the vacuum lies in the finite part](../assets/grh_vac_elem_mem_finite_part.md) because $`\varrho_f(0)e_j=e_j`$ is one of its spanning vectors. Closure under complex scalar multiplication gives $`\Upsilon_j\in\mathcal W_f(V_j)`$. Since $`x_j`$ is a finite adelic vector indexed by $`I_j`$, [preservation of the finite part](../assets/grh_fin_heis_op_mem_finite_part.md) gives $`\varrho_f(x_j)\Upsilon_j\in\mathcal W_f(V_j)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeModularData.lean#L52-L53)

```lean
/-- The j-th datum of the tuple x: the normalised vacuum `Parameters.intVacuum` of Hom(X_j, X_{j+1})
translated by the finite Heisenberg operator of x_j. -/
def Data.translateDatum (x : D.Translations) j :=
  (homX j).heisFinPart (x j) ⟨P.intVacuum _, SMulMemClass.smul_mem _ (by simp)⟩
```

---
type: lemma
title: "Coefficient bound for finite Heisenberg translates of the scaled vacuum"
status: draft
source:
  kind: note
depends_on: [grh_is_admissible_comb_name, grh_is_admissible_comb_single, grh_proj_on_vac_elem, grh_bind]
uses_definitions: [grh_is_admissible_comb, grh_fin_heis_op, grh_int_vacuum, grh_vacuum_datum, grh_std_space_2, grh_parameters_2, grh_parameters_e, grh_vac_elem, grh_vacuum_scale, grh_modulus_lift_fn, grh_name, grh_integral_away, grh_proj_on, grh_is_admissible_coeffs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.isAdmissibleComb_vacuumDatum"
  module: "New.Exchange.CrudeModularData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeModularData.lean"
  lines: "133-139"
  statement_hash: "48c2969f0f90"
  proof_hash: "c079a01d8786"
---

## Statement

Let $`P=(N_0,d)`$ be [admissible parameters](../definitions/grh_parameters_2.md), so $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$, put $`E=E(P,s)`$, the [cyclotomic extension](../definitions/grh_parameters_e.md) of $`K=\mathbb Q(i\sqrt d)`$ of root-of-unity order $`N_1(P,s)`$, with its specified CM type and Weil data. Let $`n,n'`$ be finite index sets, write $`I=n'\times n`$, and let $`V=\mathrm{Hom}(I_n,I_{n'})`$, where $`I_n`$ and $`I_{n'}`$ are the [standard definite spaces](../definitions/grh_std_space_2.md) over $`E`$. Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ such that no finite place $`w`$ and its conjugate $`\bar w`$ both divide $`\mathfrak m`$. Write $`R=\mathcal O_E/\mathfrak m`$, and let $`\Psi`$ be a complex-valued function on the $`n'\times n`$ matrices over $`R`$.

Let $`M\in\mathbb R`$. Assume that $`|\sigma(\Psi(X))|\le M`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$ and every such matrix $`X`$. Write $`\varphi^\circ_V`$ for the [vacuum element](../definitions/grh_vac_elem.md) of $`V`$, $`\kappa=c_{\mathrm{vac}}(P,s)`$ for the [vacuum scaling factor](../definitions/grh_vacuum_scale.md), and $`\theta^\circ=\kappa^{|I|}\varphi^\circ_V`$. Let $`S_{\mathfrak m}`$ be the set of finite places dividing $`\mathfrak m`$. For $`y\in R^I`$, let $`\Psi_I(y)=\Psi((y(i,j))_{i\in n',\,j\in n})`$. Write $`\mathrm{infl}_{\mathfrak m}\Psi_I`$ for the [adelic lift](../definitions/grh_modulus_lift_fn.md) that evaluates $`\Psi_I`$ on the coordinatewise reductions of the components at $`S_{\mathfrak m}`$ when those components are integral, and is zero otherwise. The underlying vector of the [vacuum datum](../definitions/grh_vacuum_datum.md) $`\Psi\otimes\varphi^\circ`$ is

```math
D_\Psi=\mathcal N_{S_{\mathfrak m}}(\mathrm{infl}_{\mathfrak m}\Psi_I)\varphi^\circ_V,
```

where $`\mathcal N_{S_{\mathfrak m}}`$ is the [naming map](../definitions/grh_name.md) of $`V`$.

There exists a finitely supported function $`r\colon \mathbb A_{E,f}^{I}\to\mathbb C`$ such that

```math
\kappa^{|I|}D_\Psi=\sum_{x\in\mathrm{supp}(r)}r(x)\,\varrho_f(x)\theta^\circ
```

where $`\varrho_f`$ is the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) of $`V`$, and, for every field automorphism $`\sigma`$ of $`\mathbb C`$,

```math
\sum_{x\in\mathrm{supp}(r)}|\sigma(r(x))|\le |R^I|M.
```

In the language of [admissible combinations](../definitions/grh_is_admissible_comb.md), the parameters are the full set of finite adelic vectors, the two natural numbers $`0,0`$, and the trivially true condition. In particular, the coefficient integrality condition is $`0\cdot r(x)\in\mathbb C^{\mathrm{int},0}`$ for every $`x`$, which holds because the [subring of complex numbers integral away from zero](../definitions/grh_integral_away.md) contains zero. The factor $`|R^I|`$ equals $`|R|^{|n'||n|}`$, including when an index set is empty.

## Proof

Set $`A=\mathbb A_{E,f}^I`$, $`B=|R^I|M`$, and $`T=\mathcal N_{S_{\mathfrak m}}(\mathrm{infl}_{\mathfrak m}\Psi_I)`$. By the definition of the vacuum datum and complex linearity of $`T`$, the vector to be represented is

```math
\kappa^{|I|}D_\Psi=\kappa^{|I|}T(\varphi^\circ_V)=T(\theta^\circ).
```

By [the fixing of the vacuum by projections](grh_proj_on_vac_elem.md), the [averaging operator](../definitions/grh_proj_on.md) $`P^{S_{\mathfrak m}}_V`$ fixes $`\varphi^\circ_V`$. Since this operator is complex-linear, it also fixes $`\theta^\circ`$.

Apply the [admissible Heisenberg expansion of a mixed-model name](grh_is_admissible_comb_name.md) with input and projected vector both equal to $`\theta^\circ`$, coefficient function $`\Psi_I`$, the trivially true proposition, and $`g=0`$ and $`q=0`$. The ideal membership $`gq\in\mathfrak m`$ holds because $`gq=0`$. The default integral adele is the diagonal image of $`g`$, hence is zero, and the reduction of its product with $`q`$ is zero. Every value $`\Psi_I(y)`$ belongs to $`\mathbb C^{\mathrm{int},0}`$ because no prime is coprime to zero. For each field automorphism $`\sigma`$, the hypothesis gives the bound on every summand in

```math
\sum_{y\in R^I}|\sigma(\Psi_I(y))|\le \sum_{y\in R^I} M= B.
```

The naming lemma therefore gives an admissible combination for $`T(\theta^\circ)`$ in the family $`x\mapsto\varrho_f(x)\theta^\circ`$, with bound $`B`$ and first natural parameter $`0`$. Its support lies in the translation subgroup supplied by the lemma, which is a subset of $`A`$. Write $`D`$ for the second natural parameter of this intermediate combination.

For each allowed index $`x`$ of that combination, the [admissibility of a single vector](grh_is_admissible_comb_single.md) represents the corresponding translate in the family indexed by all of $`A`$, with the sole coefficient $`1`$ at $`x`$. Use natural parameters $`0,1`$ and bound $`1`$ for this singleton. The support condition holds because $`x\in A`$, the integrality condition holds in $`\mathbb C^{\mathrm{int},0}`$, and every field automorphism fixes $`1`$. Now apply the [composition of admissible linear combinations](grh_bind.md) with output second parameter $`0`$. Its divisibility condition is $`D\cdot 1\mid 0`$, witnessed by the multiplier zero, and its bound condition is $`B|1|\le B`$, which is equality. This yields the required admissible combination. Expanding the definitions of an admissible combination and of an [admissible coefficient vector](../definitions/grh_is_admissible_coeffs.md) gives the asserted finitely supported function, vector identity, and bound for every $`\sigma`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeModularData.lean#L133-L139)

```lean
/-- If all conjugates of the values of Ψ have modulus at most M, the datum Ψ ⊗ θ° is a finite
combination of translates of θ° whose coefficients have, under every automorphism of ℂ,
total modulus at most |O_E/𝔪|^(nn′)·M. -/
lemma Parameters.isAdmissibleComb_vacuumDatum M (hM : ∀ (σ : ℂ ≃+* ℂ) x, ‖σ (Ψ x)‖ ≤ M) :
    IsAdmissibleComb (Space.finHeisOp _ · (intVacuum _)) .univ 0 0 True (Fintype.card (n' × n →
  𝔪.ResRing) * M)
  (P.vacuumScale s ^ Fintype.card (n' × n) • (vacuumDatum (stdSpace ..) (stdSpace ..) 𝔪 Ψ).1) := by
  erw [← map_smul]
  exact .bind (isAdmissibleComb_name (g := 0) _ _ (by simp) (fun _ _ ⟨p⟩ ↦ by aesop) (fun _ _ ↦ by
    grw [comp_def, hM]) rfl) 1 1 (by simp [IsAdmissibleComb.single, intVacuum])
```

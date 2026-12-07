---
type: definition
title: "Row budget"
status: draft
depends_on: [grh_data_2, grh_data_h2, grh_crude_unit, grh_data_t, grh_data_f, grh_loss_2, grh_chosen_group_order, grh_cyclo_conductor, grh_sha_odd, grh_data_e, grh_to_cyclo_field, grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "rowBudget"
  module: "New.Selmer.RibetElement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RibetElement.lean"
  lines: "36-37"
  statement_hash: "9230aea240cd"
  proof_hash: "0ef0bd70fc3a"
uses_definitions: []
---

## Statement

For each [parameter record](grh_parameters_2.md) $`P=(N_0,d)`$, [admissible datum](grh_data_2.md) $`D`$ for $`P`$, and natural number $`\ell`$, we write $`B_{\mathrm{row}}(D,\ell)`$ for the row budget, the following nonnegative real number:
```math
B_{\mathrm{row}}(D,\ell)
=h_2^{27}\left(v_\ell(\#\mathcal G_{rt})+2^{-\ell}+v_\ell(X_D)\right)
+4\,\#\mathrm{Inf}(E)\,\mathrm{loss}(\ell)
\in\mathbb R_{\ge0}.
```
Here $`r`$ is the row rank of $`D`$, $`h_2=r^8`$ is the [quantity](grh_data_h2.md) $`h_2`$ of $`D`$, $`\#\mathcal G_{rt}`$ is the [order of the product of general linear groups at the chosen places](grh_chosen_group_order.md), $`E`$ is the [CM number field](grh_data_e.md) of $`D`$, and $`\#\mathrm{Inf}(E)`$ is the number of infinite places of $`E`$. The factor $`\mathrm{loss}(\ell)`$ is the nonnegative-real-valued [local loss](grh_loss_2.md) of $`D`$ at $`\ell`$. To define $`X_D\in\mathbb N`$, let $`N=N_1d=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s\,d`$ be the [cyclotomic conductor](grh_cyclo_conductor.md) of $`D`$ (where $`s`$ is the exponent of $`D`$, with $`\lfloor\log_3 0\rfloor=0`$) and let $`t=5r`$ be the [natural number](grh_data_t.md) $`t`$ of $`D`$. Since $`d`$ is prime, $`d>0`$ and $`2(d+1)>0`$; because $`N_0\mid 2(d+1)`$, it follows that $`N_0>0`$, and since $`N_1`$ is $`N_0`$ times positive powers of $`3`$ and $`2`$, we have $`N_1>0`$ and hence $`N=N_1d>0`$. Let $`\Omega=\overline{\mathbb Q}`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`\mathbb Q(\zeta_N)\subseteq\Omega`$ be the fixed field of the kernel of the mod-$`N`$ cyclotomic character of $`\mathrm{Gal}(\Omega/\mathbb Q)`$. Equip $`\Omega`$ with the $`E`$-algebra structure induced by the embedding $`\iota_E\colon E\hookrightarrow\Omega`$ obtained by composing the [chosen rational embedding into the cyclotomic field of order](grh_to_cyclo_field.md) $`N_1d`$ $`E\hookrightarrow\mathbb Q(\zeta_N)`$ with the inclusion $`\mathbb Q(\zeta_N)\hookrightarrow\Omega`$. By the lemma that [the chosen embedding lands in the conductor fixed field](../assets/grh_algebra_map_mem_cyclo_field.md), we have $`\iota_E(E)\subseteq\mathbb Q(\zeta_N)`$. Applying the [uniform integer bound for lengths of odd Tate-twisted Selmer submodules](../assets/grh_exists_length_sha_odd_le.md) with $`N\ne0`$, $`t=5r`$, the CM number field $`E`$, and the embedding $`\iota_E\colon E\hookrightarrow\Omega`$, we fix once and for all (for $`D`$, independently of $`\ell`$ and uniformly for all primes and coefficient rings) a witness $`X_D\in\mathbb N`$. In particular, $`X_D`$ is nonzero and satisfies
```math
X_D\le 2^{4(N+t+3)^{27}}h_E,
```
where $`h_E`$ is the class number of $`E`$.
Put $`M=\exp\bigl((\mathbb Z/N\mathbb Z)^\times\bigr)`$, the exponent of the finite group $`(\mathbb Z/N\mathbb Z)^\times`$. The defining witness property of $`X_D`$ also requires that, for every prime $`q`$ and every $`q`$-adic integer ring $`O`$ (a characteristic-zero discrete valuation ring equipped with a $`\mathbb Z_q`$-algebra structure that is finite and free as a $`\mathbb Z_q`$-module and has finite quotients by nonzero ideals), if $`O`$ contains a primitive $`M`$th root of unity and its group of $`M`$th roots of unity is cyclic, then for every $`e\in\mathbb N`$ with $`e< t`$ and every $`n\in\mathbb N`$,
```math
\mathrm{length}_O\bigl(Z^{1,-}_{q,e,n}\bigr)
\le \mathrm{ord}_O(X_D),
```
where $`Z^{1,-}_{q,e,n}`$ is the [Selmer submodule of odd Tate-twisted cocycles](grh_sha_odd.md) for $`E`$ (via the chosen embedding $`\iota_E`$) with coefficients in $`O`$, and $`\mathrm{ord}_O`$ is the normalized additive valuation of the discrete valuation ring $`O`$.
The definition uses this chosen witness, without asserting uniqueness or minimality. All natural-number quantities in the row-budget formula are viewed as nonnegative real numbers. There is no primality hypothesis on $`\ell`$: throughout, for each $`b\in\mathbb N`$, $`v_\ell(b)`$ is defined as the largest integer $`k\ge0`$ for which $`\ell^k\mid b`$ when $`\ell\ge2`$ and $`b>0`$, and as $`0`$ when $`\ell=0`$, $`\ell=1`$, or $`b=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/RibetElement.lean#L36-L37)

```lean
noncomputable def rowBudget {P} (D : Data P) ℓ := D.h₂ ^ 27 * (crudeUnit ℓ D + padicValNat ℓ
  (exists_length_shaOdd_le _ D.t _ D.algebraMap_mem_cycloField).choose) + 4 * D.f * loss D ℓ
```

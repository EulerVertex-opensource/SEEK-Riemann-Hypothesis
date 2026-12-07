---
type: definition
title: "Restriction of weighted theta-lift chains from columns to algebraic forms on $Y_m$"
status: draft
depends_on: [grh_chain_comb, grh_translate_datum, grh_column, grh_restrict_to_y, grh_data_2, grh_data_tame_char, grh_data_x, grh_data_y, grh_last_entry, grh_alg_form, grh_weight_rep, grh_column_level, grh_columns_y, grh_vacuum_scale, grh_kernel_lift, grh_data_lift_kernel, grh_last_index_equiv, grh_branching, grh_kept_columns]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.Bμ"
  module: "New.Exchange.CrudeModularData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeModularData.lean"
  lines: "62-62"
  statement_hash: "04fec8a96faa"
  proof_hash: "911031a3fb61"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, $`D`$ [admissible data](grh_data_2.md) for $`P`$, and $`\vartheta`$ a [weight-zero tame character](grh_data_tame_char.md) of $`D`$. Write $`E`$ for the CM field of $`D`$, $`m`$ for its number of theta lifts, $`X_j`$ for the [basis index set](grh_data_x.md) at stage $`j`$, $`Y_m`$ for the [block index set](grh_data_y.md) at stage $`m`$, $`\kappa`$ for its column-multiplicity datum, and $`e_j`$ for the [determinant exponent](grh_last_entry.md) at stage $`j`$. Let $`\Psi`$ be a finitely supported complex-valued function on the set of tuples $`x=(x_j)_{j\in\mathbb N}`$, where $`x_j`$ is an arbitrary matrix over the finite adeles $`\mathbb A_{E,f}`$ with rows indexed by $`X_{j+1}`$ and columns indexed by $`X_j`$.

Write $`\mathcal A^{\mathrm{sm}}_{\lambda,e}(I)`$ for the complex space of [algebraic forms](grh_alg_form.md) of weight $`(\lambda,e)`$ on the standard definite unitary group indexed by $`I`$. These are functions on the finite adelic unitary group with open right stabilizer and left equivariance under the rational unitary group through the [weight representation](grh_weight_rep.md). The [space of level-invariant columns](grh_column.md) $`\mathcal C_D`$ consists of the forms in $`\mathcal A^{\mathrm{sm}}_{\kappa,e_0}(X_0)`$ fixed by right translation by the [column congruence subgroup](grh_column_level.md) $`K^{\mathrm{col}}_0`$, with $`e_0=0`$. We write $`B_\mu(\vartheta,\Psi)`$ for the complex-linear map

```math
B_\mu(\vartheta,\Psi)\colon \mathcal C_D\longrightarrow \mathcal A^{\mathrm{sm}}_{c_Y,e_m}(Y_m)
```

obtained as follows, where $`c_Y`$ is the [number of columns of each height for the weight](grh_columns_y.md) on $`Y_m`$. At stage $`j`$, let $`V_j`$ be the Hermitian space of homomorphisms from the standard definite space on $`X_j`$ to the one on $`X_{j+1}`$. Apply the finite Heisenberg operator with translation $`x_j`$ to the scaled vacuum $`c_{\mathrm{vac}}^{|X_{j+1}|\,|X_j|}\mathrm{vac}_{V_j}`$, where $`c_{\mathrm{vac}}`$ is the [vacuum scaling factor](grh_vacuum_scale.md) at the exponent $`s`$ of $`D`$; this is the [finite Heisenberg translate of the normalized vacuum](grh_translate_datum.md) $`x\cdot\Upsilon_j`$. Let $`T_{\vartheta,j,x_j}`$ be the [theta lift](grh_kernel_lift.md) of the [kernel](grh_data_lift_kernel.md) $`\mathcal K^X_{\vartheta,j}`$ at stage $`j`$ with character datum $`\vartheta`$ and this translated vacuum as its lift datum. Define $`C_x=T_{\vartheta,m-1,x_{m-1}}\circ\cdots\circ T_{\vartheta,0,x_0}`$, with the empty composite equal to the identity.

For a column $`f`$, regard $`f`$ as a stage-zero form via the subspace inclusion. For $`h`$ in the finite adelic unitary group on $`Y_m`$, the defining formula is

```math
\bigl(B_\mu(\vartheta,\Psi)f\bigr)(h)
=\left(\prod_{\tau\in\Phi}\Phi_\tau(\overline{\pi})^{-b_\tau}\right)
 A^{\mathrm{br}}\left(\sum_{x\in\mathrm{supp}(\Psi)}\Psi(x)\,(C_x f)\bigl(\mathrm{diag}(h,1)\bigr)\right).
```

Here $`\mathrm{diag}(h,1)`$ uses the [chosen bijection](grh_last_index_equiv.md) $`Y_m\simeq\{0,\ldots,n_m-2\}`$ from $`Y_m`$ to the indices of $`X_m`$ other than the last, where $`n_m`$ is the rank of $`D`$ at stage $`m`$. The matrix $`A^{\mathrm{br}}`$ is the chosen integer [branching matrix](grh_branching.md) of $`D`$, acting on coordinate vectors after its entries are viewed in $`\mathbb C`$. The product runs over the set $`\Phi`$ of infinite places of $`E`$, with $`\Phi_\tau`$ the chosen complex embedding at $`\tau`$, $`\pi`$ the element $`\pi`$ of $`D`$, and

```math
b_\tau=e_m(\tau)+\sum_{1\le a<|X_m|}\max\{\kappa(\tau,a)-\kappa'(a),0\},
```

where $`\kappa'(a)`$ is the [number of columns that retain height](grh_kept_columns.md) $`a`$ under branching. The target column multiplicity at height $`a\in\mathbb N`$ is $`\kappa'(a)+\max\{\kappa(\tau,a+1)-\kappa'(a+1),0\}`$. The empty support gives the zero map.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeModularData.lean#L62-L62)

```lean
/-- The map B_μ from columns to algebraic forms on Y_m: the combination ∑_x Ψ(x)·(chain of m
lifts with the data of x), followed by the restriction `Data.restrictToY`. -/
def Data.Bμ Ψ := D.restrictToY ∘ₗ chainComb ϑ Ψ translateDatum _ ∘ₗ D.Column.subtype
```

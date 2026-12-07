---
type: lemma
title: "Projection fixes an integral Heisenberg translate of the scaled vacuum"
status: draft
source:
  kind: note
depends_on: [grh_proj_on_fin_heis_op, grh_proj_on_vac_elem]
uses_definitions: [grh_data_2, grh_integral_after, grh_proj_on, grh_translate_datum, grh_int_vacuum, grh_data_x, grh_hom_x, grh_vacuum_scale]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.projOn_translateDatum"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "294-297"
  statement_hash: "ea94498ff12f"
  proof_hash: "9b0faee57280"
---

## Statement

Let $`P`$ be a parameter record and $`D`$ an admissible data record for $`P`$. Let $`E`$ be the CM field attached to $`P`$ at the exponent $`s`$ of $`D`$, and write $`\mathbb A_{E,f}`$ for its finite adele ring. For each $`\ell\in\mathbb N`$, let $`X_\ell=\{0,\ldots,\max(n_\ell-1,0)-1\}\sqcup\{\ast\}`$ be the [basis index set](../definitions/grh_data_x.md) at stage $`\ell`$, where $`n_\ell`$ is the rank of $`D`$ at stage $`\ell`$. Let $`x=(x_\ell)_{\ell\in\mathbb N}`$ be a family of maps $`x_\ell\colon X_{\ell+1}\times X_\ell\to\mathbb A_{E,f}`$. Fix $`j\in\mathbb N`$ and any subset $`S`$ of the finite places of $`E`$, and put $`C=S\cup\{w:\bar w\in S\}`$. Suppose that for every $`i\in X_{j+1}\times X_j`$ and every $`w\in C`$, the component $`(x_j(i))_w`$ belongs to the valuation ring of $`E_w`$.

Let $`V_j=\mathrm{Hom}(X_j,X_{j+1})`$ be the [Hermitian Hom space](../definitions/grh_hom_x.md) from the standard definite space on $`X_j`$ to the one on $`X_{j+1}`$. Write $`T_j(x)\in\mathcal S(V_j)`$ for the underlying vector of $`x\cdot\Upsilon_j`$, the [finite Heisenberg translate](../definitions/grh_translate_datum.md) by $`x_j`$ of the scaled vacuum of $`V_j`$. Then the [finite-place averaging operator](../definitions/grh_proj_on.md) $`P^S_{V_j}`$ fixes this vector in $`\mathcal S(V_j)`$.
```math
P^S_{V_j}T_j(x)=T_j(x).
```

## Proof

Write $`I=X_{j+1}\times X_j`$, $`V=V_j`$, $`H(y)`$ for the finite Heisenberg operator of $`V`$ with parameter $`y`$, and $`\Pi=P^S_V`$. Let $`e_V`$ be the vacuum vector of $`V`$ and set $`a=c_{\mathrm{vac}}^{|I|}`$, where $`c_{\mathrm{vac}}`$ is the [rank-one vacuum scaling factor](../definitions/grh_vacuum_scale.md) at the exponent $`s`$. By definition, the [scaled vacuum](../definitions/grh_int_vacuum.md) is $`f=\theta^{\mathrm{vac}}_V=a e_V`$. The operator defining $`x\cdot\Upsilon_j`$ is the restriction of $`H(x_j)`$ to the finite part of $`\mathcal S(V)`$. Its value on the scaled vacuum, viewed in $`\mathcal S(V)`$, is therefore $`T_j(x)=H(x_j)f`$.

The hypothesis is membership in the [subgroup](../definitions/grh_integral_after.md) $`\mathcal X_{1,C}`$ of vectors integral after scaling with multiplier $`1`$, since the algebra map sends $`1`$ to $`1`$ and evaluation at $`w`$ gives the $`w`$-component. Thus $`v_w((x_j(i))_w)\le 1`$ for each $`i\in I`$ and $`w\in C`$, where $`v_w`$ is the multiplicative valuation on $`E_w`$. By the integrality of the product of a finite adele with the idempotent of a set of places, each $`e_Cx_j(i)`$ belongs to the ring of everywhere integral finite adeles, where $`e_C`$ is the idempotent of $`C`$. By membership in the integral box, this gives $`x_j\in\Lambda_C`$, the integral box at $`C`$ on the index set $`I`$. Consequently, the complex-valued indicator $`\mathbf 1_{\Lambda_C}`$ of this box takes the value $`1`$ at $`x_j`$.

Since [the projection fixes the vacuum vector](grh_proj_on_vac_elem.md), $`\Pi e_V=e_V`$. Complex linearity gives $`\Pi f=a\Pi e_V=a e_V=f`$. Apply the [projection of a finite Heisenberg translate of a fixed vector](grh_proj_on_fin_heis_op.md) to this fixed vector and to $`x_j`$. Since $`C`$ is the conjugation closure $`S\cup\overline S`$, the resulting identity is
```math
\Pi T_j(x)=\Pi(H(x_j)f)=\mathbf 1_{\Lambda_C}(x_j)\,H(x_j)f=T_j(x).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L294-L297)

```lean
lemma projOn_translateDatum (D : Data P) {x j S} (h :
  x j ∈ Parameters.integralAfter 1 (· ∈ Set.conjClosure S)) : projOn _ S (translateDatum x
  j).1 = (D.translateDatum x j).1 := by simp_all [translateDatum, projOn_finHeisOp,
  Parameters.intVacuum, mem_integralBox, idem_mul_mem_Ô, Parameters.integralAfter]
```

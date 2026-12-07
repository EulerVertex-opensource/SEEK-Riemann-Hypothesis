---
type: lemma
title: "Generalized index of a diagonal finite adele"
status: draft
source:
  kind: note
depends_on: [lib_product_formula, grh_gen_index_eq_inv_fin_idele_abs, lib_module_local_field]
uses_definitions: [grh_gen_index_2, grh_af]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "genIndex_algebraMap"
  module: "Lib.General.Algebra.LatticeComplement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/LatticeComplement.lean"
  lines: "22-24"
  statement_hash: "b3bd5c217ee3"
  proof_hash: "4648c832db50"
---

## Statement

Let $`E`$ be a number field, let $`\mathbb A_{E,f}`$ be its ring of finite adeles, and let $`\iota\colon E\to\mathbb A_{E,f}`$ be the diagonal algebra map. For every $`x\in E`$, the real-valued [generalized index](../definitions/grh_gen_index_2.md) $`\mathrm{ind}_{\mathbb A_{E,f}}`$ satisfies

```math
\mathrm{ind}_{\mathbb A_{E,f}}(\iota(x))=\left|\mathrm{N}_{E/\mathbb Q}(x)\right|,
```

where the rational field norm is viewed as a real number before taking the absolute value.

## Proof

If $`x=0`$, then $`\iota(x)=0`$ is not a unit of $`\mathbb A_{E,f}`$, so its [generalized index](../definitions/grh_gen_index_2.md) is $`0`$ by convention, and $`\mathrm{N}_{E/\mathbb Q}(0)=0`$.

Let $`x\ne0`$. Then $`\iota(x)`$ is the principal finite idele of $`x`$. By [the formula for the index of a finite idele](grh_gen_index_eq_inv_fin_idele_abs.md),

```math
\mathrm{ind}_{\mathbb A_{E,f}}(\iota(x))=\Bigl(\prod_{w\ \mathrm{finite}}\|x\|_w\Bigr)^{-1}.
```

For each finite place $`w`$, corresponding to a nonzero prime ideal $`\mathfrak p_w`$ of $`\mathcal O_E`$, the local norm $`\|x\|_w`$ is the factor by which multiplication by $`x`$ scales additive Haar measure on $`E_w`$. Since $`E_w`$ is a non-archimedean, non-discrete locally compact field with normalized discrete valuation $`v_w`$ and residue field of cardinality $`\mathfrak N(\mathfrak p_w)`$, and $`x\in E_w^\times`$, [the module of multiplication on a local field](../library/weil_basic_number_theory/assets/lib_module_local_field.md) gives $`\|x\|_w=\mathfrak N(\mathfrak p_w)^{-v_w(x)}`$. This is the normalization of the finite places in the [product formula](../library/neukirch_algebraic_number_theory/assets/lib_product_formula.md). There the infinite places carry $`|\tau x|`$ at a real place and $`|\tau x|^2`$ at a complex place, so their product is $`\prod_{\tau\colon E\to\mathbb C}|\tau x|=|\mathrm{N}_{E/\mathbb Q}(x)|`$. The [product formula](../library/neukirch_algebraic_number_theory/assets/lib_product_formula.md) then gives $`\prod_{w\ \mathrm{finite}}\|x\|_w=|\mathrm{N}_{E/\mathbb Q}(x)|^{-1}`$, and taking reciprocals proves the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/LatticeComplement.lean#L22-L24)

```lean
@[simp] lemma genIndex_algebraMap (x : E) : genIndex (x : 𝔸f E) = |↑(Algebra.norm ℚ x)| := by
  by_cases x = 0; simp_all [genIndex.map_nonunit]
  simpa using! genIndex_eq_inv_finIdeleAbs (principalIdele (.mk0 x ‹_›))
```

---
type: lemma
title: "Valuation of the local norm at a finite place"
status: draft
source:
  kind: note
depends_on: [lib_local_norm_valuation, grh_norm_local_norm]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "v_localNorm"
  module: "Lib.Adelic.Adeles.NormAbsValue"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/NormAbsValue.lean"
  lines: "26-28"
  statement_hash: "6cef3b552c59"
  proof_hash: "21d8fd77fa66"
---

## Statement

Let $`K`$ and $`L`$ be number fields with a $`K`$-algebra structure on $`L`$. Let $`w`$ be a finite place of $`L`$ and let $`u=w|_K`$ be the finite place of $`K`$ below $`w`$, obtained by contracting the prime ideal of $`w`$ to $`\mathcal O_K`$. Write $`q_u`$ and $`q_w`$ for the respective residue-field cardinalities. Let $`v_u`$ and $`v_w`$ be the multiplicative valuations on the completions $`K_u`$ and $`L_w`$, taking values in the multiplicative copy of $`\mathbb Z`$ with zero adjoined. Let $`\mathrm{N}_{L_w/K_u}\colon L_w^\times\to K_u^\times`$ be the local norm, defined by taking the $`u`$-component of the finite adelic norm of the idele with component $`y`$ at $`w`$ and $`1`$ elsewhere. For every $`f\in\mathbb N`$ satisfying $`q_u^f=q_w`$ and every $`y\in L_w^\times`$, the underlying field elements satisfy

```math
v_u\bigl(\mathrm{N}_{L_w/K_u}(y)\bigr)=v_w(y)^f.
```

## Proof

Write $`\mathrm{ord}_u`$ and $`\mathrm{ord}_w`$ for the additive normalized valuations, so that $`v_u(x)`$ is $`\mathrm{ord}_u(x)`$ written multiplicatively, as the element $`\gamma^{-\mathrm{ord}_u(x)}`$ for the generator $`\gamma`$ of the multiplicative copy of $`\mathbb Z`$, and similarly for $`v_w`$. The normalized absolute values are $`\lVert x\rVert_u=q_u^{-\mathrm{ord}_u(x)}`$ and $`\lVert y\rVert_w=q_w^{-\mathrm{ord}_w(y)}`$. By [the local norm preserves normalized absolute values](grh_norm_local_norm.md), which is the identity $`|\mathrm{N}_{L/K}(y)|_K=|y|_L`$ of the [valuation of a local norm](../library/neukirch_algebraic_number_theory/assets/lib_local_norm_valuation.md) transported to the adelically defined local norm,
```math
q_u^{-\mathrm{ord}_u(\mathrm{N}_{L_w/K_u}(y))}=q_w^{-\mathrm{ord}_w(y)}=q_u^{-f\mathrm{ord}_w(y)}.
```
Since $`q_u>1`$, this gives $`\mathrm{ord}_u(\mathrm{N}_{L_w/K_u}(y))=f\mathrm{ord}_w(y)`$, the relation $`v_K(\mathrm{N}y)=f\,v_L(y)`$ of the cited result. Here $`f`$ is pinned down by $`q_u^f=q_w`$, so it is the residue degree. In multiplicative notation this reads $`v_u(\mathrm{N}_{L_w/K_u}(y))=v_w(y)^f`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/NormAbsValue.lean#L26-L28)

```lean
lemma v_localNorm {f} (hf : (w.below K).q ^ f = w.q) y : v (localNorm K w y).1 = v y.1 ^ f :=
    (toNNReal_strictMono (one_lt_absNorm_nnreal _)).injective (NNReal.eq (by
  simpa [norm_def, toNNReal_neg_apply, ← hf, ← zpow_natCast, zpow_comm] using norm_localNorm y))
```

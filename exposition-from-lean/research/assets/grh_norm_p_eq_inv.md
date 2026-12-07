---
type: lemma
title: "Norm of the prime p in a p-adic normed field"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_padic_field]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "norm_p_eq_inv"
  module: "Lib.General.Algebra.AdicRingHomExt"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/AdicRingHomExt.lean"
  lines: "98-98"
  statement_hash: "03f7954c6c4e"
  proof_hash: "a9aa3fd6fcf8"
---

## Statement

Let $`p`$ be a prime and let $`F`$ be a [normed field equipped with a normed algebra structure](../definitions/grh_padic_field.md) over $`\mathbb{Q}_p`$. The chosen algebra structure specifies the prime $`p`$. Write $`p_F`$ for the image of the natural number $`p`$ in $`F`$. Then
```math
\|p_F\|=p^{-1},
```
where $`p^{-1}`$ is the real reciprocal of $`p`$.

## Proof

**Step 1 (the algebra map preserves norms).** Write $`\iota^{\mathrm{alg}}\colon\mathbb{Q}_p\to F`$ for the algebra map. The assumed [field structure](../definitions/grh_padic_field.md) over $`\mathbb{Q}_p`$ supplies the normed algebra structure. Since $`\iota^{\mathrm{alg}}(x)=x\cdot 1_F`$ and $`\|1_F\|=1`$, the scalar-action bound gives $`\|\iota^{\mathrm{alg}}(x)\|\leq\|x\|`$. For $`x\ne 0`$, applying the same bound to $`x^{-1}\cdot\iota^{\mathrm{alg}}(x)=1_F`$ gives $`1\leq\|x\|^{-1}\|\iota^{\mathrm{alg}}(x)\|`$. Multiplying by $`\|x\|>0`$ gives the reverse inequality. For $`x=0`$ both norms vanish. Thus
```math
\|\iota^{\mathrm{alg}}(x)\|=\|x\| \qquad \text{for every }x\in\mathbb{Q}_p.
```
Apply this identity to the image $`p_{\mathbb{Q}_p}`$ of $`p`$ in $`\mathbb{Q}_p`$.

**Step 2 (the norm of $`p`$ in $`\mathbb{Q}_p`$).** By normalization of the $`p`$-adic norm,
```math
\|p_{\mathbb{Q}_p}\|=p^{-1}.
```
Together with Step 1 this gives
```math
\|\iota^{\mathrm{alg}}(p_{\mathbb{Q}_p})\|=\|p_{\mathbb{Q}_p}\|=p^{-1}.
```

**Step 3 (the image of $`p`$ in $`F`$).** The algebra map is a unital ring homomorphism, so $`\iota^{\mathrm{alg}}(p_{\mathbb{Q}_p})=p_F`$. Substitution gives $`\|p_F\|=p^{-1}`$. $`\qquad\blacksquare`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/AdicRingHomExt.lean#L98-L98)

```lean
lemma norm_p_eq_inv : ‖(p : F)‖ = (↑p)⁻¹ := mod_cast (norm_algebraMap' ..).trans norm_p
```

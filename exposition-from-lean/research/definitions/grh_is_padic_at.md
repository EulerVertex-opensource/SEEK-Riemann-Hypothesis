---
type: definition
title: "$p$-adic compatibility at a finite place"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsPadicAt"
  module: "Lib.ClassField.Places.DecompositionLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/DecompositionLocal.lean"
  lines: "23-27"
  statement_hash: "473e9db91ebf"
  proof_hash: "b9acbd8b915f"
uses_definitions: [grh_int_qp_bar, grh_loc_int_2]
---

## Statement

Let $`K`$ be a number field with a chosen embedding $`\iota_\Omega\colon K\hookrightarrow\Omega`$, where $`\Omega`$ is the fixed algebraic closure of $`\mathbb Q`$. Let $`v`$ be a finite place of $`K`$, let $`K_v`$ be its completion with valuation ring $`\mathcal O_v`$, and write $`\iota_v\colon K\to K_v`$ for the canonical map. Let $`p\in\mathbb N`$ be prime and write $`\mathcal O_{\overline{\mathbb Q}_p}`$ for the valuation ring of the algebraic closure $`\overline{\mathbb Q}_p`$ of $`\mathbb Q_p`$. Fix a valuation subring $`A\subseteq\Omega`$, allowing $`A=\Omega`$, a $`K_v`$-algebra structure $`a`$ on $`\overline{\mathbb Q}_p`$ with structure map $`\alpha\colon K_v\to\overline{\mathbb Q}_p`$, and a unital ring homomorphism $`j\colon\Omega\to\overline{\mathbb Q}_p`$.

For these parameters, we say that $`(\alpha,j)`$ is a $`p`$-adic embedding at $`v`$ compatible with $`A`$ if the following four conditions hold.

- The map $`\alpha`$ is continuous for the valuation topologies.
- The inverse image $`\alpha^{-1}(\mathcal O_{\overline{\mathbb Q}_p})`$ is $`\mathcal O_v`$, as valuation subrings of $`K_v`$.
- The inverse image $`j^{-1}(\mathcal O_{\overline{\mathbb Q}_p})`$ is $`A`$, as valuation subrings of $`\Omega`$.
- For every $`x\in K`$, $`j(\iota_\Omega(x))=\alpha(\iota_v(x))`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/DecompositionLocal.lean#L23-L27)

```lean
/-- The map K_v → ℚ̄_p is continuous and pulls the valuation ring back to that of K_v; j: Ω →
ℚ̄_p agrees with it on K and pulls the valuation ring back to A. -/
structure IsPadicAt where
  continuous : Continuous a.algebraMap
  valRingBelow_eq : valRingBelow _ (intQpBar p) = LocInt v
  comap_eq : (intQpBar p).comap j = A
  map_algebraMap x : j (algebraMap K Ω x) = a.algebraMap (algebraMap K _ x)
```

---
type: definition
title: "Reduction modulo a finite place on the integral finite adeles"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "reduceAt"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "102-103"
  statement_hash: "b62be0358b85"
  proof_hash: "ce04a9241f9a"
---

## Statement

The map $`\mathrm{red}_w`$ sends an integral finite adele of a number field $`E`$ to the residue class of its component at a finite place $`w`$.

Let $`E`$ be a number field with ring of integers $`\mathcal{O}_E`$, and let $`w`$ be a [finite place](grh_fin_place.md) of $`E`$, that is, a nonzero prime ideal of $`\mathcal{O}_E`$. Use the following notation.

- $`E_w`$ is the [completion](grh_loc_field.md) of $`E`$ at $`w`$, and $`v_w`$ is its multiplicative valuation.
- $`\mathcal{O}_w`$ is the [valuation ring](grh_loc_int_2.md) of $`E_w`$, consisting of the elements $`a`$ with $`v_w(a)\le 1`$. Its maximal ideal is $`\mathfrak{m}_w`$.
- $`k_w=\mathcal{O}_w/\mathfrak{m}_w`$ is the [residue field](grh_res_field.md) of $`\mathcal{O}_w`$.
- $`\mathbb{A}_f`$ is the [finite adele ring](grh_af.md) of $`E`$.
- $`\widehat{\mathcal{O}}`$ is the subring of finite adeles integral at every finite place.

The evaluation ring homomorphism $`\mathrm{ev}^{\mathrm{ad}}_w\colon\mathbb{A}_f\to E_w`$ sends $`x`$ to its component $`x_w`$. By the characterization of integral finite adeles, an adele $`x`$ lies in $`\widehat{\mathcal{O}}`$ exactly when $`v_u(x_u)\le 1`$ at every finite place $`u`$.

The reduction map is the ring homomorphism

```math
\mathrm{red}_w\colon\widehat{\mathcal{O}}\to k_w,\qquad \mathrm{red}_w(x)=x_w\bmod\mathfrak{m}_w .
```

Equivalently, it is the composite

```math
\widehat{\mathcal{O}}\xrightarrow{\ \mathrm{ev}^{\mathrm{ad}}_w|_{\widehat{\mathcal{O}}}\ }\mathcal{O}_w\xrightarrow{\ \text{quotient map}\ }k_w .
```

The codomain restriction to $`\mathcal{O}_w`$ is valid because $`x\in\widehat{\mathcal{O}}`$ implies $`v_w(x_w)\le 1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L102-L103)

```lean
def reduceAt : Ô E →+* ResField w :=
  (residue _).comp (((evalAt w).domRestrict _).codRestrict _ (mem_Ô.1 ·.2 w))
```

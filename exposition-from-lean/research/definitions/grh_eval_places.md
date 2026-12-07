---
type: definition
title: "Evaluation of finite adeles at a finite set of places"
status: draft
depends_on: [grh_af, grh_loc_prod_2, grh_fin_place]
uses_definitions: [grh_af, grh_loc_prod_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "evalPlaces"
  module: "Lib.Adelic.Adeles.ExtensionByZero"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/ExtensionByZero.lean"
  lines: "17-17"
  statement_hash: "236abda106d6"
  proof_hash: "975c21fd7773"
---

## Statement

The map $`\mathrm{eval\,places}_P`$ sends a finite adele of a number field $`E`$ to the tuple of its local components at the finite places in a fixed finite set $`P`$.

**Scope and conventions.** $`E`$ is a number field. $`P`$ is a finite set of [finite places](./grh_fin_place.md) of $`E`$. $`\mathbb{A}_f(E)`$ denotes the [finite adele ring](./grh_af.md) formed using the ring of integers $`\mathcal O_E`$, a restricted product of the completions $`E_v`$ over finite places $`v`$. For a finite place $`v`$, $`E_v`$ is the completion of $`E`$ at $`v`$. The [semilocal product](./grh_loc_prod_2.md) is

```math
R^{\mathrm{loc}}(P)=\prod_{w\in P} E_w,
```

with one factor for each place $`w\in P`$. Evaluation at $`v`$ is the ring homomorphism $`\mathrm{ev}^{\mathrm{ad}}_v\colon\mathbb{A}_f(E)\to E_v`$ given by $`x\mapsto x_v`$.

**Definition.** $`\mathrm{eval\,places}_P`$ is the unital ring homomorphism

```math
\mathrm{eval\,places}_P\colon\mathbb{A}_f(E)\longrightarrow\prod_{w\in P}E_w,\qquad x\longmapsto(x_w)_{w\in P},
```

constructed as the product of the component homomorphisms $`\mathrm{ev}^{\mathrm{ad}}_w`$ for $`w\in P`$. Its $`w`$-component is $`x\mapsto x_w`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/ExtensionByZero.lean#L17-L17)

```lean
@[simps!] noncomputable def evalPlaces : 𝔸f E →+* LocProd P := .pi (evalAt ·.1)
```

---
type: definition
title: "The self-dual finite-adelic character of a filling, pulled back to the product of completions at a finite set of places"
status: draft
depends_on: [grh_self_dual_char, grh_cm_type_2, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Filling.charOnPlaces"
  module: "New.Filling.GlobalSieve"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalSieve.lean"
  lines: "26-27"
  statement_hash: "a762b8fa51fd"
  proof_hash: "7ed16544b7e6"
uses_definitions: [grh_loc_prod_2]
---

## Statement

The additive character $`\psi_{S,T}`$ is the self-dual finite-adelic character of the filling $`S`$, composed with the extension-by-zero map from the product of the completions at the places in $`T`$ to the finite adeles.

**Scope and conventions.** $`E`$ is a [CM number field with a chosen complex embedding for each infinite place](grh_cm_type_2.md), $`\mathfrak{s}`$ is a shape, $`S`$ is a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$, and $`T`$ is a finite set of finite places of $`E`$. For $`w\in T`$ let $`E_w`$ be the completion of $`E`$ at $`w`$, and consider the finite product of local completions

```math
\prod_{w\in T} E_w .
```

Let $`\mathbb{A}_{E,f}`$ be the finite adeles of $`E`$. The extension by zero is a non-unital ring homomorphism

```math
s_T:\prod_{w\in T} E_w\to\mathbb{A}_{E,f}.
```

Here $`s_T(y)`$ is the finite adele whose component at $`w`$ is $`y_w`$ if $`w\in T`$ and $`0`$ if $`w\notin T`$.

Let $`\psi_S`$ be the [self-dual additive character](grh_self_dual_char.md) $`\mathbb{A}_{E,f}\to\mathbb{C}`$. It is given by $`\psi_S(x)=\psi_f(-\varpi^{-1}x)`$, where $`\psi_f`$ is the base finite-adelic character, valued in the unit circle and viewed in $`\mathbb{C}`$, and $`\varpi`$ is the different generator of $`S`$.

**Definition.** We write $`\psi_{S,T}`$ for the map

```math
\psi_{S,T}:\ \prod_{w\in T} E_w\to\mathbb{C},\qquad y\mapsto \psi_S\big(s_T(y)\big).
```

It is the composition of $`\psi_S`$ with the additive homomorphism underlying $`s_T`$. It is an additive character of $`\prod_{w\in T}E_w`$, so $`\psi_{S,T}(0)=1`$ and $`\psi_{S,T}(y+y')=\psi_{S,T}(y)\,\psi_{S,T}(y')`$ for all $`y,y'\in\prod_{w\in T}E_w`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalSieve.lean#L26-L27)

```lean
noncomputable def charOnPlaces : AddChar (LocProd T) ℂ :=
  S.selfDualChar.compAddMonoidHom (adeleOfLocal T)
```

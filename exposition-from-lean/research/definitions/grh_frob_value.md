---
type: definition
title: "Frobenius value: scalar by which a uniformiser acts in the Weil representation"
status: draft
depends_on: [grh_cm_type_2, grh_weil_data, grh_aut_char, grh_space_char, lib_base_change_u1_gl1, grh_at_unif]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AutChar.frobValue"
  module: "Lib.Weil.Unramified.UniformiserScalar"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/UniformiserScalar.lean"
  lines: "10-11"
  statement_hash: "02715552b631"
  proof_hash: "3745fbce956b"
uses_definitions: []
---

## Statement

For a finite place $`w`$, we write $`q_w^{k/2}\,\chi_{a,k}(\varpi_w)`$ for the complex number obtained by evaluating a twisted Hecke character at the chosen uniformiser at $`w`$ and multiplying by a power of $`\sqrt{q_w}`$.

**Definition.** Let $`E`$ be a field with a [CM type](grh_cm_type_2.md) and a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. In particular, $`E`$ is a CM number field with a chosen embedding $`\Phi_w`$ for each infinite place. Let $`a\in\widehat{[U(1)]}`$ be an [automorphic character](grh_aut_char.md) of $`E`$. Let $`n`$ be a finite set, and let $`w`$ be a finite place of $`E`$. Put $`k := |n| \in \mathbb{N}`$.

Let $`\chi_{a,k}`$ be the [twisted base change](grh_space_char.md) of $`a`$, the Hecke character

```math
\chi_{a,k} = \mathrm{BC}(a)\cdot \upsilon^{-k},
```

where $`\mathrm{BC}(a)(x)=a(x/\bar x)`$ is the [base change](../library/rogawski_automorphic_representations_unitary/definitions/lib_base_change_u1_gl1.md) of $`a`$ and $`\upsilon`$ is the splitting Hecke character in $`\mathcal W_E`$. Thus $`\chi_{a,k}(x)=a(x/\bar x)\,\upsilon(x)^{-k}`$.

Let $`\chi_{a,k}(\varpi_w)`$ denote the [value](grh_at_unif.md) of $`\chi_{a,k}`$ at the chosen uniformizer. It is the value of the finite part of $`\chi_{a,k}`$ at the local idele that has the chosen uniformiser $`\varpi_w`$ at $`w`$, taken as a complex number. Let $`q_w`$ be the natural number given by the absolute norm of the prime ideal of $`w`$. It is viewed in $`\mathbb{R}`$, and its real square root is viewed in $`\mathbb{C}`$.

Then

```math
q_w^{k/2}\,\chi_{a,k}(\varpi_w) \;:=\; \chi_{a,k}(\varpi_w)\cdot\big(\sqrt{q_w}\big)^{k} \;=\; \chi_{a,k}(\varpi_w)\, q_w^{k/2}\in\mathbb{C}.
```

It is a function of $`a`$, of the finite set $`n`$, and of the finite place $`w`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/UniformiserScalar.lean#L10-L11)

```lean
noncomputable def AutChar.frobValue {E : Type} [Field E] [CMType E] [WeilData E] (a : AutChar E) n
    [Fintype n] w := (a.spaceChar (Fintype.card n)).atUnif w * √w.q ^ Fintype.card n
```

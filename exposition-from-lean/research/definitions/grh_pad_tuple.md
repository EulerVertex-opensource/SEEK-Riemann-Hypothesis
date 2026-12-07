---
type: definition
title: "Extension of a finite tuple by a value at index n and by 1 beyond"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "padTuple"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "71-71"
  statement_hash: "178ace990a8a"
  proof_hash: "05ca24f5638d"
---

## Statement

Given a set $`C`$ with a distinguished element $`1`$ and a tuple $`c : \{0,\dots,n-1\}\to C`$, the padded tuple $`(c,t,1,1,\ldots)`$ extends $`c`$ to all natural-number indices by placing a chosen element $`t\in C`$ at index $`n`$ and $`1`$ at every index larger than $`n`$.

**Scope and conventions.** $`C`$ is a set with a distinguished element $`1`$, $`n\in\mathbb N`$, $`c : \{0,\dots,n-1\} \to C`$, $`t\in C`$, and the index $`a`$ ranges over $`\mathbb N`$.

**Definition.** For $`c:\{0,\dots,n-1\}\to C`$, $`t\in C`$ and $`a\in\mathbb N`$, we write $`(c,t,1,1,\ldots)`$ for the sequence whose $`a`$-th entry is

```math
(c,t,1,1,\ldots)_a=\begin{cases}
c(a) & \text{if } a< n,\\
t & \text{if } a\ge n \text{ and } a=n,\\
1 & \text{if } a\ge n \text{ and } a\ne n.
\end{cases}
```

The result is $`(c,t,1,1,\ldots)_a\in C`$. Equivalently, the value is $`c_a`$ for $`a< n`$, $`t`$ for $`a=n`$, and $`1`$ for $`a>n`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L71-L71)

```lean
def padTuple {C n} [One C] (c : Fin n → C) t a := dite _ (c ⟨a, ·⟩) fun _ ↦ ite (a = n) t 1
```

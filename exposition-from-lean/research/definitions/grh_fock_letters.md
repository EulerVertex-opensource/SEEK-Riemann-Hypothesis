---
type: definition
title: "Fock letters substitution algebra map"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "fockLetters"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "35-36"
  statement_hash: "ed8b5150e07a"
  proof_hash: "7b6a3e47585f"
---

## Statement

Given a sign function and an order function on a finite index set, the Fock letters substitution is the $`\mathbb{C}`$-algebra map that sends the variable indexed by $`((\tau,i),h)`$ to the sum of the variables $`(\tau,i,a)`$ over the indices $`a`$ with sign $`c`$ and order $`h`$.

**Scope and conventions.** $`\Phi`$, $`r`$ and $`n`$ are sets, and $`r`$ is finite, which is used for the finite filtered sum. No finiteness of $`n`$ or of $`\Phi`$ is required, and no number field enters the definition.

**Data.** Let $`s : r \to \mathbb{Z}^{\times}`$, $`\mathrm{ord} : r \to \mathbb{N}`$ and $`c \in \mathbb{Z}^{\times}`$. For a set $`m`$ and a ring $`R`$, write $`R[X_{(j,k)} : (j,k)\in m\times\mathbb{N}]`$ for the polynomial ring in row- and column-indexed variables. Take $`m=\Phi\times n`$, whose elements are pairs $`(\tau,i)`$.

**Definition.** We write $`\Lambda_{s,\mathrm{ord},c}`$ for the substitution $`X_{\tau,i,h}\longmapsto\sum_{a:\,s(a)=c,\,\mathrm{ord}(a)=h}X_{\tau,i,a}`$, the $`\mathbb C`$-algebra homomorphism

```math
\Lambda_{s,\mathrm{ord},c}\;:\;\mathbb{C}\big[X_{((\tau,i),h)} : \tau\in\Phi,\, i\in n,\, h\in\mathbb{N}\big]\;\longrightarrow_{\mathbb{C}\text{-alg}}\;\mathbb{C}\big[X_{(\tau,i,a)} : \tau\in\Phi,\, i\in n,\, a\in r\big].
```

It is the unique $`\mathbb{C}`$-algebra homomorphism such that for every $`\tau\in\Phi`$, $`i\in n`$, $`h\in\mathbb{N}`$,

```math
\Lambda_{s,\mathrm{ord},c}\big(X_{((\tau,i),h)}\big)=\sum_{\substack{a\in r\\ s(a)=c,\ \mathrm{ord}(a)=h}} X_{(\tau,i,a)}.
```

An empty sum is $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L35-L36)

```lean
def fockLetters {Φ} (s : r → ℤˣ) (ord : r → ℕ) (c : ℤˣ) : MatrixPoly (Σ _ : Φ, n) ℂ →ₐ[ℂ]
    MvPolynomial (Φ × n × r) ℂ := aeval fun x ↦ ∑ a with s a = c ∧ ord a = x.2, X (x.1.1, x.1.2, a)
```

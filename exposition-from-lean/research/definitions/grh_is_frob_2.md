---
type: definition
title: "Frobenius element at a valuation subring for a natural-number parameter q"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "IsFrob"
  module: "Lib.ClassField.Places.GaloisDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/GaloisDefs.lean"
  lines: "76-76"
  statement_hash: "5b9653dc12f1"
  proof_hash: "32aa87bbe982"
---

## Statement

**Description.** An element $`\sigma\in\Gamma`$ is a Frobenius element at the valuation subring $`A`$ of $`\Omega`$ (for the parameter $`q`$) if it lies in the decomposition group of $`A`$ and acts on $`A`$ modulo its maximal ideal as $`x\mapsto x^q`$.

**Scope and conventions.** $`\Gamma`$ is a group acting on the field $`\Omega`$ by ring automorphisms. Let $`A\subseteq\Omega`$ be a valuation subring and let $`v_A\colon\Omega\to G_A`$ be its valuation, where $`G_A`$ is the multiplicative value group with zero. The [decomposition group](grh_decomp_group.md) of $`A`$ is $`D(A)=\{\sigma\in\Gamma:\sigma\cdot A=A\}`$, the stabilizer of $`A`$ under the pointwise action on subsets of $`\Omega`$. The parameter $`q`$ may be any natural number, including $`0`$.

**Definition.** For $`\sigma\in\Gamma`$ and $`q\in\mathbb N`$,

```math
\mathrm{is\,Frobenius}_A(q,\sigma)\iff \sigma\in D(A)\ \wedge\ \forall x\in\Omega,\ v_A(x)\le 1\ \Rightarrow\ v_A(\sigma\cdot x-x^q)<1 .
```

Here $`v_A(x)\le1`$ means $`x\in A`$, and $`v_A(y)<1`$ means $`y\in\mathfrak m_A`$, the maximal ideal of $`A`$. So the condition says $`\sigma\cdot x\equiv x^q \pmod{\mathfrak m_A}`$ for all $`x\in A`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/GaloisDefs.lean#L76-L76)

```lean
def IsFrob q σ := σ ∈ decompGroup Γ A ∧ ∀ x, A.valuation x ≤ 1 → A.valuation (σ • x - x ^ q) < 1
```

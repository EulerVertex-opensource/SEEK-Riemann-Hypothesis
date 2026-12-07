---
type: definition
title: "Finite set of allowed polynomial tuples with a primitive label"
status: draft
depends_on: [grh_is_primitive_label]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "goodTuples"
  module: "New.Trace.BadShare"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/BadShare.lean"
  lines: "55-57"
  statement_hash: "0f191b2e7b5a"
  proof_hash: "4c0309c23419"
---

## Statement

Let $`I`$ be a finite index set, let $`k_w`$ be a finite field for each $`w\in I`$, and let $`M,r\in\mathbb N`$. Write $`q_w=|k_w|`$. We write $`\mathrm{Lab}^{\mathrm{good}}_{r,M}`$ for the finite set obtained by filtering the finite product of the sets $`\mathrm{Mon}_r`$ of monic polynomials of degree $`r`$ in $`k_w[X]`$. It consists of the tuples $`c=(c_w)_{w\in I}`$ that satisfy both conditions below.

- For every $`w\in I`$, the polynomial $`c_w`$ is a label of degree $`r`$: it is monic and squarefree, has degree $`r`$, and has nonzero constant coefficient. For every $`x\in k_w`$, if $`x^M=1`$, then $`c_w(x)\ne 0`$.
- There exists $`w\in I`$ for which $`c_w`$ is a [primitive label](grh_is_primitive_label.md) of degree $`r`$. This means that $`c_w`$ is monic and squarefree, has degree $`r`$ and nonzero constant coefficient, is irreducible in $`k_w[X]`$, and has a root $`\xi`$ in the algebraic closure of $`k_w`$ that is a primitive $`(q_w^r-1)`$-th root of unity, in the sense that $`\xi^{q_w^r-1}=1`$ and $`q_w^r-1`$ divides every $`\ell`$ with $`\xi^\ell=1`$. For $`r>0`$, this says that $`\xi`$ has multiplicative order $`q_w^r-1`$.

When $`M=0`$, the first condition requires each $`c_w`$ to have no root in $`k_w`$, since $`x^0=1`$ for every $`x\in k_w`$. The finite set is empty if $`I`$ is empty or $`r=0`$. In degree zero the only monic polynomial is $`1`$, which is a unit and hence fails the irreducibility requirement.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/BadShare.lean#L55-L57)

```lean
/-- The set of tuples (c_w) of polynomials over the finite fields k_w, each an allowed label of
degree r (no root x with x^M = 1), with at least one c_w irreducible with a primitive root. -/
noncomputable def goodTuples {ι} [Fintype ι] {k : ι → _} [∀ w, Field (k w)] [∀ w, Finite (k w)]
    M r := {c ∈ Fintype.piFinset fun w ↦ monicsOfDegree (k w) r |
  (∀ w, IsLabel r (c w) ∧ ∀ x, x ^ M = 1 → ¬(c w).IsRoot x) ∧ ∃ w, IsPrimitiveLabel r (c w)}
```

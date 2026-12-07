---
type: definition
title: "The local Galois subset at a prime"
status: draft
depends_on: []
uses_definitions: [grh_closure_place, grh_cyc_char, grh_inertia_group]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "shaLocalSet"
  module: "Lib.ClassField.Places.SelmerDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/SelmerDefs.lean"
  lines: "91-92"
  statement_hash: "7e1d55ca11b2"
  proof_hash: "27f7733067d2"
---

## Statement

Let $`\ell`$ be a prime natural number, let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`E`$ be a number field equipped with a chosen embedding into $`\Omega`$. Put $`G=\mathrm{Gal}(\Omega/E)`$ and let $`e\in\mathbb N`$. For each valuation subring $`A\in\mathrm{Spv}(\Omega)`$, let $`\lvert\cdot\rvert_A`$ be its associated multiplicative valuation, so that $`A=\{x\in\Omega:\lvert x\rvert_A\le 1\}`$. Write $`D_A=\{g\in G:g(A)=A\}`$ for its decomposition group and $`I_A=\{g\in D_A:\lvert g(x)-x\rvert_A<1\text{ for every }x\in A\}`$ for its inertia group. Let $`\chi_\ell\colon G\to\mathbb Z_\ell^\times`$ be the $`\ell`$-adic cyclotomic character induced by the action of $`G`$ on $`\Omega`$.

We write $`\mathsf L_{\ell,e}\subseteq G`$ for the set defined by the following membership condition for $`g\in G`$.

```math
g\in\mathsf L_{\ell,e}
\quad\Longleftrightarrow\quad
\exists\text{ valuation subring }A\subseteq\Omega,\quad
\lvert\ell\rvert_A<1\quad\text{and}\quad
\begin{cases}
g\in I_A & \text{if }e=0,\\
g\in D_A\text{ and }\chi_\ell(g)=1 & \text{if }e\ne 0.
\end{cases}
```

Here $`\ell`$ is viewed as an element of $`\Omega`$. The set also depends on $`E`$ through $`G`$. The quantifier includes the trivial valuation subring $`A=\Omega`$, which fails $`\lvert\ell\rvert_A<1`$ because $`\ell`$ is nonzero in $`\Omega`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/SelmerDefs.lean#L91-L92)

```lean
/-- The union over places above ℓ of the inertia groups if e = 0, and of the kernels of cyc in
the decomposition groups if e ≠ 0. -/
def shaLocalSet := {g : Gal(Ω/E) | ∃ A : ClosurePlace, A.valuation ℓ < 1 ∧
  if e = 0 then g ∈ inertiaGroup _ A else g ∈ decompGroup _ A ∧ cycChar Ω ℓ g = 1}
```

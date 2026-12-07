---
type: definition
title: "Hook number of a product of leading principal minors"
status: draft
depends_on: [lib_fischer_pairing, grh_highest_poly]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "hookNumber"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "123-123"
  statement_hash: "4ce052283e23"
  proof_hash: "2ee6f33fa1e6"
---

## Statement

Let $`\Phi`$ be a finite set, let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$, and let $`N\colon\Phi\to\mathbb N`$. Set $`A=\{(\tau,r):\tau\in\Phi,\ 0\le r< N(\tau)\}`$ and work in the polynomial ring over $`\mathbb Z`$ with variables $`y_{a,i}`$ indexed by $`(a,i)\in A\times\mathbb N`$. Let $`f`$ be the [highest polynomial](grh_highest_poly.md) $`f^+_{\kappa,N}`$ over $`\mathbb Z`$:

```math
f=\prod_{\tau\in\Phi}\prod_{h=0}^{N(\tau)-1}
\det\bigl(y_{(\tau,r),i}\bigr)_{0\le r,i< h}^{\,\kappa(\tau)(h)}.
```

The inner product ranges over the natural numbers $`h< N(\tau)`$. The determinant at $`h=0`$ is $`1`$, and empty products are $`1`$.

The hook number $`H_{\kappa,N}`$ is the integer $`f(\partial)f\rvert_{y=0}`$, where $`f(\partial)`$ replaces each variable by the corresponding partial derivative; that is, $`H_{\kappa,N}=\langle f,f\rangle_F`$ is the [Fock pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md) of $`f`$ with itself. Explicitly, writing $`f=\sum_d c_d y^d`$ for finitely supported multi-indices $`d\colon A\times\mathbb N\to\mathbb N`$, it is

```math
H_{\kappa,N}
=\sum_{d:\,c_d\ne0} c_d^2
\prod_{(a,i)\in\mathrm{supp}(d)} d(a,i)!.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L123-L123)

```lean
/-- The hook number: the integer ⟨f,f⟩ = f(∂)f(0), where f is the product of the leading
principal h×h minors raised to κ_τ(h), h<N_τ. -/
def hookNumber N := fockPairing ℤ (highestPoly ℤ κ N) (highestPoly ℤ κ N)
```

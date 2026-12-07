---
type: definition
title: "Unitarity with a prescribed polynomial growth bound"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsUnitaryRep"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "201-206"
  statement_hash: "1de36f3a222b"
  proof_hash: "e254895bc16e"
---

## Statement

Let $`n`$ be a finite index set, let $`J\in\mathrm{Mat}_{n\times n}(\mathbb C)`$, and let $`X`$ be a complex normed vector space. Write

```math
U(J)=\{g\in\mathrm{GL}_n(\mathbb C):g^*Jg=J\},
```

where $`g^*`$ is the conjugate transpose. Fix $`A\in\mathbb N`$, a monoid homomorphism $`\pi:U(J)\to\mathcal L_{\mathbb C}(X,X)`$ into the monoid of bounded complex-linear operators under composition, and a bounded sesquilinear form $`B`$ given as a bounded conjugate-linear map $`X\to\mathcal L_{\mathbb C}(X,\mathbb C)`$, with $`B(x,y)`$ denoting evaluation at $`y`$. We say that $`\pi`$ is a unitary representation for $`B`$ with growth exponent $`A`$ if the following five conditions hold.

- **Strong continuity.** For every $`x\in X`$, the map $`g\mapsto\pi(g)x`$ from $`U(J)`$ to $`X`$ is continuous.
- **Invariance.** For every $`g\in U(J)`$ and every $`x,y\in X`$, $`B(\pi(g)x,\pi(g)y)=B(x,y)`$.
- **Hermitian symmetry.** For every $`x,y\in X`$, $`\overline{B(x,y)}=B(y,x)`$.
- **Positive definiteness.** For every $`x\in X`$ with $`x\ne 0`$, $`\mathrm{Re}B(x,x)>0`$.
- **Growth bound.** There exists $`c\in\mathbb R`$ such that for every $`g\in U(J)`$,

```math
\|\pi(g)\|_{\mathrm{op}}\le c\,\|g\|_{2\to 2}^{A}.
```

Here $`\|g\|_{2\to 2}`$ is the Euclidean operator norm of the underlying matrix of $`g`$. The growth condition imposes only the displayed inequality on $`c`$, and exponent zero gives the value $`1`$ even when the matrix norm is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L201-L206)

```lean
/-- The representation π of U(J) on X is strongly continuous with ‖π(g)‖ ≤ c‖g‖^A, and the
bounded form B is hermitian, positive definite and π-invariant. -/
structure IsUnitaryRep (B : X →L⋆[ℂ] X →L[ℂ] ℂ) where
  continuous x : Continuous (π · x)
  invariant g x y : B (π g x) (π g y) = B x y
  conj_symm x y : starRingEnd ℂ (B x y) = B y x
  pos : ∀ x ≠ 0, 0 < (B x x).re
  growth : ∃ c, ∀ g, ‖π g‖ ≤ c * ‖g.1.1‖ ^ A
```

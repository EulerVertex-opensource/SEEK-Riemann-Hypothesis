---
type: definition
title: "Real differentiability of a map into $U(J)$"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "DifferentiableAtU"
  module: "Lib.DiscreteSeries.Haar.LogDerivative"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/LogDerivative.lean"
  lines: "19-19"
  statement_hash: "a6f671b31273"
  proof_hash: "89cb89fb7ce8"
---

## Statement

Let $`n`$ be a finite index set, let $`J\in M_n(\mathbb C)`$, and let $`V`$ be a real normed vector space. Let $`U(J)=\{g\in\mathrm{GL}_n(\mathbb C)\mid g^*Jg=J\}`$, where $`g^*`$ is the conjugate transpose. Given $`\Phi:V\to U(J)`$ and $`p\in V`$, we say that $`\Phi`$ is differentiable at $`p`$ if the map sending $`x\in V`$ to the underlying complex matrix of $`\Phi(x)`$ is Fréchet differentiable over $`\mathbb R`$ at $`p`$. The underlying-matrix map is the composite of the inclusions $`U(J)\subseteq\mathrm{GL}_n(\mathbb C)\subseteq M_n(\mathbb C)`$. Its codomain is $`M_n(\mathbb C)`$ viewed as a real normed space with the $`\ell^2`$ operator norm.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/LogDerivative.lean#L19-L19)

```lean
/-- The condition that a map Φ from a real normed space to U(J), viewed as matrix-valued, is
real differentiable at the point p. -/
abbrev DifferentiableAtU := DifferentiableAt ℝ (Φ · |>.1.1) p
```

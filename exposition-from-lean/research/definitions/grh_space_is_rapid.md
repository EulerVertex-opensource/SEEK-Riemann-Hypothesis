---
type: definition
title: "Rapid Decay with Respect to the Adelic Height"
status: draft
depends_on: [grh_space_height, grh_space_2, grh_std_form_2, grh_space_move, grh_base_lattice, grh_arch_coords]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.IsRapid"
  module: "Lib.Adelic.Reduction.MinkowskiSecond"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/MinkowskiSecond.lean"
  lines: "88-88"
  statement_hash: "6e04a8b14823"
  proof_hash: "c85b4d7091a1"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding $`\Phi_w\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times`$ assign a sign to each index. Write $`\mathbb A_{E,f}`$ for the finite adeles and $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for the adele ring. Let $`G`$ be the product of one copy of $`U(\mathrm{diag}(s))`$ at each infinite place and the group of $`g_f\in\mathrm{GL}_n(\mathbb A_{E,f})`$ satisfying $`g_f^*g_f=I`$. Here $`*`$ denotes conjugate transpose for the relevant involution.

Fix a [space](grh_space_2.md) $`V=(J,x)`$ with $`J`$ an $`n\times n`$ matrix over $`E`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$, together with the Gram identity $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$. The matrix $`J_{\mathbb A}`$ is obtained by applying the diagonal embedding $`E\to\mathbb A_E`$ entrywise, using $`\Phi_w`$ at each infinite place. The [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

For $`g\in G`$, put $`W=V\cdot g=(J,xg)`$, the [translate](grh_space_move.md) of $`V`$ by $`g`$. Its first minimum, cut off at $`1`$, and the [height](grh_space_height.md) of $`g`$ relative to $`V`$ are

```math
\lambda(W)=\inf\bigl(\{1\}\cup\{\|((xg)^{-1}y)_\infty\|:y\in L_W,\ y\ne 0\}\bigr),\qquad \mathrm{ht}_V(g)=\lambda(W)^{-1}.
```

Here $`L_W`$ is the [base lattice](grh_base_lattice.md) of $`W`$ and $`y\mapsto((xg)^{-1}y)_\infty`$ is its [archimedean coordinate map](grh_arch_coords.md). The reciprocal uses the convention $`0^{-1}=0`$.

We say that $`F\colon G\to\mathbb C`$ has rapid decay relative to $`V`$ if

```math
\forall B\in\mathbb N\;\exists C\in\mathbb R\;\forall g\in G,\qquad |F(g)|\,\mathrm{ht}_V(g)^B\le C.
```

The exponent $`B=0`$ is included, with $`\mathrm{ht}_V(g)^0=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MinkowskiSecond.lean#L88-L88)

```lean
/-- F on G has rapid decay: |F(g)|·ht(g)^B is bounded on G for every natural number B. -/
def Space.IsRapid := ∀ B, ∃ C, ∀ g, ‖F g‖ * V.height g ^ B ≤ C
```

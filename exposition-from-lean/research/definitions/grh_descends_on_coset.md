---
type: definition
title: "Descent on a Coset"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "DescendsOnCoset"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "23-24"
  statement_hash: "591251fb66c9"
  proof_hash: "f94add6ccd88"
---

## Statement

Let $`E`$ and $`\Gamma`$ be groups, let $`G`$ be a set, and let $`\pi\colon E\to\Gamma`$ be a group homomorphism. Fix $`\sigma\in\Gamma`$ and functions $`j\colon G\to E`$, $`h\colon E\to\mathbb C`$, and $`f\colon G\to\mathbb C`$. Let $`m=\mathrm{ord}(\sigma)`$ be the order of $`\sigma`$, with $`m=0`$ when $`\sigma`$ has infinite order. We say that $`h`$ descends to $`f`$ on the coset $`\pi^{-1}(\sigma)`$ (along $`j`$) if

```math
\forall s\in E,\ \forall\gamma\in G,\quad
\pi(s)=\sigma\ \Longrightarrow\ \bigl(s^m=j(\gamma)\ \Longrightarrow\ h(s)=f(\gamma)\bigr).
```

When $`m=0`$, the power $`s^m`$ is the identity of $`E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L23-L24)

```lean
/-- For every s in E with π(s) = σ and every γ in G with s^{ord σ} = j(γ), h(s) = f(γ). -/
def DescendsOnCoset (j : G → E) (h : E → ℂ) (f : G → ℂ) := ∀ s γ, π s = σ → s ^ orderOf σ = j γ →
  h s = f γ
```

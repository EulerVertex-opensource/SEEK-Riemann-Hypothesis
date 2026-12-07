---
type: definition
title: "Hodge–Tate frame relation"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsHodgeTateFrame"
  module: "Lib.PadicHodge.WachKisin.HodgeFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/HodgeFrame.lean"
  lines: "310-311"
  statement_hash: "c297cf74566c"
  proof_hash: "6b8a90b0694a"
---

## Statement

Let $`p`$ be a prime natural number and let $`I`$ be a finite index set. Fix matrices $`N,P\in\mathrm{Mat}_{I\times I}(\mathbb C_p)`$, an integer weight function $`k:I\to\mathbb Z`$, and an element $`g\in G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$. Write $`\chi_{\mathrm{cyc}}:G_p\to\mathbb Z_p^\times`$ for the $`p`$-adic cyclotomic character. We say that $`(N,P)`$ is a Hodge–Tate frame of weight $`k`$ at $`g`$ if, for every vector $`w:I\to\mathbb C_p`$,

```math
P\bigl((\chi_{\mathrm{cyc}}(g)^{-k(i)}(g\cdot w_i))_{i\in I}\bigr)=N\bigl(g\cdot(Pw)\bigr).
```

Here matrices act on column vectors by matrix–vector multiplication, and $`g`$ acts coordinatewise on vectors through its action on $`\mathbb C_p`$. Each power $`\chi_{\mathrm{cyc}}(g)^{-k(i)}`$ is taken in $`\mathbb Z_p^\times`$, and the underlying $`p`$-adic integer acts as a scalar on $`\mathbb C_p`$. The condition consists solely of this equality for all $`w`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/HodgeFrame.lean#L310-L311)

```lean
/-- For square matrices N, P over C_p, integers k_i and g in G_p, the relation
N·gP·diag(χ(g)^k_i) = P. -/
abbrev IsHodgeTateFrame (N P : Matrix ι ι ℂ_[p]) (k : ι → ℤ) g :=
  ∀ w, P *ᵥ (fun i ↦ (cyclotomicGp g ^ (-k i)).1 • g • w i) = N *ᵥ g • P *ᵥ w
```

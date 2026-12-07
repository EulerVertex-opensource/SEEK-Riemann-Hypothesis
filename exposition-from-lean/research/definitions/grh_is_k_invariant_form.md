---
type: definition
title: "K-invariance of the form defined by a finite family of endomorphisms"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsKInvariantForm"
  module: "Lib.DiscreteSeries.Rigidity.CasimirGrowth"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirGrowth.lean"
  lines: "23-24"
  statement_hash: "55a9ca0db41e"
  proof_hash: "834f4443e841"
uses_definitions: []
---

## Statement

Let $`n`$ and $`I`$ be finite index sets, let $`H`$ be a complex inner product space, and let $`\varepsilon\colon n\to\mathbb Z^\times`$ be a function taking values in the integer units. Let $`\rho`$ be a $`\mathfrak{gl}_n(\mathbb C)`$-module structure on $`H`$, consisting of a complex-linear map $`\rho\colon\mathrm{Mat}_{n\times n}(\mathbb C)\to\mathrm{End}_{\mathbb C}(H)`$ satisfying

```math
\rho(XY-YX)=\rho(X)\rho(Y)-\rho(Y)\rho(X)
```

for all $`X,Y\in\mathrm{Mat}_{n\times n}(\mathbb C)`$. For $`c,d\in n`$, write $`e_{cd}`$ for the elementary matrix with a $`1`$ at $`(c,d)`$ and zeros elsewhere, so that $`\rho(e_{cd})=E_{cd}`$ is its action on $`H`$. Let $`J\colon I\to\mathrm{End}_{\mathbb C}(H)`$ be a family of complex-linear endomorphisms.

We say that the form $`\sum_i\langle J_iu,J_iv\rangle`$ is $`K`$-invariant (for $`\varepsilon`$ and $`\rho`$) if there exists a complex-linear endomorphism $`D`$ of $`H`$ such that $`\rho(e_{cd})D=D\rho(e_{cd})`$ for every $`c,d\in n`$ with $`\varepsilon(c)=\varepsilon(d)`$, and for every $`u,v\in H`$,

```math
\sum_{i\in I}\langle J_i u,J_i v\rangle_{\mathbb C}=\langle u,Dv\rangle_{\mathbb C}.
```

Products of endomorphisms denote composition. The inner product is conjugate-linear in its first argument and linear in its second, and the sum is zero when $`I`$ is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Rigidity/CasimirGrowth.lean#L23-L24)

```lean
/-- For finitely many endomorphisms J_i of H: some operator D commuting with all E_cd, ε_c =
ε_d, has Σ_i⟨J_i u, J_i v⟩ = ⟨u, Dv⟩ for all u, v. -/
def IsKInvariantForm := ∃ D, (∀ c d, ε c = ε d → Commute (ρ.E c d) D) ∧ ∀ u v, ∑ i, ⟪J i u,
  J i v⟫_ℂ = ⟪u, D v⟫_ℂ
```

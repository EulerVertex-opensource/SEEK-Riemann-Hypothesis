---
type: definition
title: "Adelic unitary group isomorphism under reversal of all signs"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "G.neg"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "159-160"
  statement_hash: "3fedccbc5fc5"
  proof_hash: "358e473190aa"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`s\colon n\to\mathbb Z^\times=\{1,-1\}`$ be a sign function. Write $`J_s=\mathrm{diag}(s(i))_{i\in n}`$ over $`\mathbb C`$ for the diagonal matrix of signs, and define $`(-s)(i)=-s(i)`$. For a matrix $`J`$ over a ring $`R`$ with involution, write $`U(J)=\{g\in\mathrm{GL}_n(R):g^*Jg=J\}`$, where $`g^*`$ is the conjugate transpose for that involution. The group $`G(E,s)`$ is

```math
G(E,s)=\left(\prod_{v\in V_E^\infty}U(J_s)\right)\times U(I_n).
```

Here $`V_E^\infty`$ is the set of infinite places of $`E`$. Each infinite factor is over $`\mathbb C`$ with complex conjugation. The finite factor $`U(I_n)`$ is over the ring of finite adeles $`\mathbb A_{E,f}`$ with the involution induced by the CM involution of $`E`$.

We write $`g\mapsto g^-`$ for the multiplicative isomorphism $`G(E,s)\to G(E,-s)`$ given by

```math
((g_v)_v,g_f)\longmapsto ((g_v)_v,g_f).
```

At each infinite place, the same matrix is regarded as an element of $`U(J_{-s})`$. Indeed, $`J_{-s}=-J_s`$, so $`g^*J_{-s}g=J_{-s}`$ is equivalent to $`g^*J_sg=J_s`$ by negating both sides. The finite component is the identity on $`U(I_n)`$. The inverse uses the same formula with source and target exchanged. Both composites are identities, and the forward map preserves multiplication because it preserves the matrices and multiplication is componentwise.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L159-L160)

```lean
/-- The isomorphism between the adelic unitary groups for signs s and −s that is the identity on
matrices, since U(J) = U(−J) at each infinite place. -/
def G.neg : G E s ≃* G E (-s) := .prodCongr
    (.piCongrRight fun _ ↦ .subgroupCongr (by simp [U, -signMatrix])) (.refl _)
```

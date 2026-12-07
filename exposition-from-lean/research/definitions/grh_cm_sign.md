---
type: definition
title: "Sign of a complex embedding relative to chosen place representatives"
status: draft
depends_on: [grh_place_embedding]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "cmSign"
  module: "New.Selmer.DeterminantBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/DeterminantBound.lean"
  lines: "56-56"
  statement_hash: "8e23b9cb690e"
  proof_hash: "d75f2b832bad"
---

## Statement

Let $`E`$ be a field equipped with a [choice](grh_place_embedding.md) $`\Phi`$ of a unital ring homomorphism $`\Phi(w):E\to\mathbb C`$ for every infinite place $`w`$ of $`E`$, such that $`\Phi(w)`$ induces $`w`$. For a complex embedding $`\sigma`$ write $`v_\sigma`$ for the infinite place it induces. We write $`\mathrm{sgn}_\Phi(\sigma)`$ for the sign of a complex embedding $`\sigma:E\to\mathbb C`$, which records whether it equals the chosen representative of its associated infinite place:
```math
\mathrm{sgn}_\Phi:\mathrm{Hom}(E,\mathbb C)\longrightarrow\mathbb Z^\times,\qquad
\mathrm{sgn}_\Phi(\sigma)=
\begin{cases}
1,&\sigma=\Phi(v_\sigma),\\
-1,&\sigma\ne\Phi(v_\sigma),
\end{cases}
```
where $`\mathrm{Hom}(E,\mathbb C)`$ denotes the set of unital ring homomorphisms and $`1,-1`$ are units of $`\mathbb Z`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/DeterminantBound.lean#L56-L56)

```lean
def cmSign {E} [Field E] [c : PlaceEmbedding E] σ := ite (σ = c.1 (.mk σ)) 1 (-1 : ℤˣ)
```

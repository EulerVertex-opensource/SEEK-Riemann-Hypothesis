---
type: definition
title: "First-block homomorphism at the chosen places"
status: draft
depends_on: [grh_chosen_gl, grh_place_at, grh_level_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "firstBlockHom"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "40-41"
  statement_hash: "685111fa6ad6"
  proof_hash: "c54516c8f72a"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field, let $`r`$ and $`n`$ be finite index sets, let $`\mathsf P`$ be [level-place data](grh_level_places.md) for $`E`$, and let $`u\colon r\hookrightarrow n`$ be an injection. The data $`\mathsf P`$ consist of finite index sets $`M`$ and $`Q`$ and maps $`w_M`$ and $`w_Q`$ from those sets to the finite places of $`E`$. Their [combined map](grh_place_at.md) $`w`$ on $`M\sqcup Q`$ is injective and satisfies $`\overline{w(i)}\ne w(j)`$ for every $`i,j\in M\sqcup Q`$, where the bar denotes complex conjugation on places. For a finite place $`v`$, let $`k_v`$ be the residue field of the ring of integers of the completion $`E_v`$. Write $`\mathrm{GL}_A(k)`$ for the group of invertible matrices over $`k`$ with rows and columns indexed by $`A`$.

We write $`g\mapsto\mathrm{diag}_u(g,1)`$ for the first-block homomorphism at the chosen places, the group homomorphism

```math
\mathrm{diag}_u(\cdot,1)\colon
\mathcal G^{\mathrm{ch}}_{\mathsf P,r}=\prod_{m\in M}\mathrm{GL}_r(k_{w_M(m)})
\longrightarrow
\prod_{i\in M\sqcup Q}\mathrm{GL}_n(k_{w(i)}),
```

from the [product of general linear groups at the chosen places](grh_chosen_gl.md), with pointwise multiplication in both products. For $`g=(g_m)_{m\in M}`$, its coordinates are

```math
\bigl(\mathrm{diag}_u(g,1)\bigr)_i
=
\begin{cases}
I_n+P_u(g_m-I_r)P_u^{\mathsf T}, & i=m\in M,\\
I_n, & i=q\in Q.
\end{cases}
```

Here $`I_A`$ is the identity matrix indexed by $`A`$, and $`P_u`$ is the matrix over the chosen residue field whose column indexed by $`a\in r`$ is the standard basis vector $`e_{u(a)}`$. Thus at a chosen place the coordinate is the extension $`\mathrm{diag}(g_m,1)`$ of $`g_m`$ along $`u`$: the matrix acts by $`g_m`$ on the coordinates indexed by $`u(r)`$, identified with $`r`$ via $`u`$, and by the identity on the complementary coordinates.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L40-L41)

```lean
/-- The homomorphism sending (g_w) in ∏_M GL_r(k_w) to the family equal to diag(g_w, 1) at the
places of M and 1 at those of Q. -/
def firstBlockHom : S.ChosenGL r →* ∀ i, GL n (ResField (S.placeAt i)) :=
  .pi (rec ((extendGL u).comp <| Pi.evalMonoidHom _ ·) fun _ ↦ 1)
```

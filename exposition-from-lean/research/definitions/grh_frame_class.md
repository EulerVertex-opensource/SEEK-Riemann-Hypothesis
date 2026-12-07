---
type: definition
title: "Orbit class of an adelic frame"
status: draft
depends_on: [grh_marked_triple]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameClass"
  module: "Lib.LocalGL.TraceFormula.TraceComparison"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TraceFormula/TraceComparison.lean"
  lines: "50-51"
  statement_hash: "7a233524941e"
  proof_hash: "2531758fd019"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place of $`E`$, of a complex embedding inducing that place. Let $`n`$ be a finite matrix index set. Write $`G=\mathrm{GL}_n(E)`$, $`H=\mathrm{GL}_n(\mathbb A_{E,f})`$, and let $`\iota\colon G\to H`$ be the diagonal embedding into the general linear group over the finite adeles of $`E`$. Put

```math
G_f=U(I_n)=\{u\in H\mid u^*I_nu=I_n\},
```

where $`I_n`$ is the identity matrix and $`u^*`$ is the conjugate transpose for the involution on $`\mathbb A_{E,f}`$ induced by CM conjugation on $`E`$.

The [marked triples](grh_marked_triple.md) form $`X=(H/G_f)\times G\times\mathbb C`$, with $`H/G_f`$ the set of cosets $`hG_f`$. The action of $`G`$ on $`X`$ is

```math
g\cdot(hG_f,y,c)=(\iota(g)hG_f,\,gyg^{-1},\,c).
```

For $`(x,y)\in H\times G`$, we write $`[x,y]`$ for the class of $`(xG_f,y,0)`$ in the quotient of $`X`$ by this action. Its orbit is

```math
\{(\iota(g)xG_f,\,gyg^{-1},\,0)\mid g\in G\}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/TraceFormula/TraceComparison.lean#L50-L51)

```lean
/-- For x in GL_n(𝔸_f) and y in GL_n(E), the GL_n(E)-orbit of (xG_f, y), with z acting by
(zxG_f, zyz⁻¹); formally the orbit of the triple (xG_f, y, 0). -/
def frameClass (a : _ × GL n E) :=
  Quotient.mk (orbitRel (GL n E) (MarkedTriple (U 1))) (⟦a.1⟧, a.2, 0)
```

---
type: lemma
title: "Changing the first columns and inverse last rows of an invertible matrix over a subring"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_reindex_gl]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_firstCols_eq_mul"
  module: "Lib.General.LinearAlgebra.PartnerAlgebra"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/PartnerAlgebra.lean"
  lines: "80-83"
  statement_hash: "90acbca8fd0d"
  proof_hash: "131947c71d5c"
---

## Statement

Let $`R`$ be a commutative ring, let $`A,B,N`$ be finite index sets, and fix a bijection $`e:B\sqcup A\to N`$ and a matrix $`k\in\mathrm{GL}_N(R)`$. For a subring $`O\subseteq R`$ and a finite index set $`I`$, write $`\mathrm{GL}_I(O)`$ for the image in $`\mathrm{GL}_I(R)`$ of the entrywise inclusion. Write $`e_B`$ and $`e_A`$ for the restrictions of $`e`$ to the two summands. For $`x\in\mathrm{GL}_N(R)`$, write $`x[\ast,B]`$ for the $`N\times B`$ column submatrix with entries $`x[\ast,B]_{i,b}=x_{i,e_B(b)}`$, and $`x^{-1}[A,\ast]`$ for the $`A\times N`$ submatrix of rows of the inverse with entries $`x^{-1}[A,\ast]_{a,i}=(x^{-1})_{e_A(a),i}`$.

For every subring $`O\subseteq R`$, every $`g\in\mathrm{GL}_B(O)`$, and every $`f\in\mathrm{GL}_A(O)`$, if $`k\in\mathrm{GL}_N(O)`$, then there exists $`j\in\mathrm{GL}_N(O)`$ such that

```math
j[\ast,B]=k[\ast,B]\,g,\qquad j^{-1}[A,\ast]=f\,k^{-1}[A,\ast],\qquad \det(j)\det(f)=\det(k)\det(g).
```

## Proof

Take $`j=k\cdot e_*\mathrm{diag}(g,f^{-1})`$, using the [relabelling along](../definitions/grh_reindex_gl.md) $`e`$ of the block diagonal matrix. It lies in $`\mathrm{GL}_N(O)`$ because $`g`$, $`f`$ and $`k`$ do. Its columns indexed by $`e_B(B)`$ are $`k[\ast,B]\,g`$. Its inverse is $`e_*\mathrm{diag}(g^{-1},f)\,k^{-1}`$, whose rows indexed by $`e_A(A)`$ are $`f\,k^{-1}[A,\ast]`$. Finally $`\det j=\det k\det g\det(f^{-1})`$, and $`\det(f^{-1})\det f=1`$ gives $`\det(j)\det(f)=\det(k)\det(g)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/PartnerAlgebra.lean#L80-L83)

```lean
lemma exists_firstCols_eq_mul O g (hg : g ∈ intGL b O) f (hf : f ∈ intGL a O) (hk : k ∈ intGL n O) :
  ∃ j ∈ intGL n O, firstCols e j = firstCols e k * g.1 ∧ invLastRows e j = f.1 * invLastRows e k ∧
  j.1.det * f.1.det = k.1.det * g.1.det := ⟨k * reindexGL e (blockGL (g, f⁻¹)), by simp_all
  [mul_mem, mul_apply, reindex_equiv e, mul_assoc, Ring.inverse_mul_cancel]⟩
```

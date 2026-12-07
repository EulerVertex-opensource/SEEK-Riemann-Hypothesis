---
type: definition
title: "Reindexing a Hermitian space with an adelic point"
status: draft
depends_on: [grh_space_2, grh_reindex_gl, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.reindex"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "216-216"
  statement_hash: "df8242b56255"
  proof_hash: "e403d844354f"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`w`$, with a complex embedding $`\Phi_w`$ inducing $`w`$. Let $`m`$ and $`n`$ be finite index sets, with sign functions $`s\colon n\to\mathbb Z^\times`$ and $`t\colon m\to\mathbb Z^\times`$, where $`\mathbb Z^\times=\{-1,1\}`$. Given a [Hermitian space with an adelic point](grh_space_2.md) $`V`$ of signs $`s`$ on $`n`$, a bijection $`e\colon n\to m`$, and an equality $`s\circ e^{-1}=t`$, the reindexed space, denoted $`e_*V`$, is a space of signs $`t`$ on $`m`$.

Write $`J=J_V`$ and $`x=x_V`$. The matrix $`J_e\in\mathrm{Mat}_{m\times m}(E)`$ and the point $`x_e\in\mathrm{GL}_m(\mathbb A_E)`$ of $`e_*V`$ are given, for $`a,b\in m`$, by
```math
\begin{aligned}
(J_e)_{ab}&=J_{e^{-1}(a),e^{-1}(b)},\\
(x_e)_{ab}&=x_{e^{-1}(a),e^{-1}(b)}.
\end{aligned}
```
The second formula gives the underlying matrix of the invertible point. Its inverse is obtained by applying the same relabelling to $`x^{-1}`$.

The Gram condition of $`e_*V`$ is
```math
x_e^{\mathrm H}\,\iota(J_e)\,x_e=J_{t,\mathbb A}.
```
Here $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, with $`\mathbb A_{E,f}`$ the finite adele ring. The map $`\iota`$ is applied entrywise and is given by $`\Phi_w`$ at each infinite place and by the canonical map to $`\mathbb A_{E,f}`$ on the finite component. The superscript $`\mathrm H`$ denotes adelic conjugate transpose. The [standard adelic sign form](grh_std_form_2.md) $`J_{t,\mathbb A}`$ is diagonal, with entry $`((t(a))_{w\mid\infty},1)`$ at $`(a,a)`$, so its finite component is the identity matrix. The Gram condition is obtained by relabelling the Gram condition of $`V`$ on both indices. This relabelling commutes with entrywise application of $`\iota`$ and with conjugate transpose, and it preserves matrix products by reindexing the summation over the middle index. The relabelled standard form has sign $`s(e^{-1}(a))=t(a)`$ at $`a`$ and retains the identity on the finite component.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L216-L216)

```lean
/-- For a space V with signs s and an index bijection carrying s to t, the space with signs t
obtained by relabelling its matrix and point. -/
def reindex : Space E m t := ⟨V.J.reindex e e, reindexGL e V.x, h ▸ by simp [← submatrix_map]⟩
```

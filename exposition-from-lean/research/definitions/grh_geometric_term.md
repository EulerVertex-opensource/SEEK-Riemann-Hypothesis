---
type: definition
title: "Geometric term for a rational unitary element"
status: draft
depends_on: [grh_rat_embed, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.geometricTerm"
  module: "Lib.LocalGL.TraceFormula.TraceComparison"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TraceFormula/TraceComparison.lean"
  lines: "61-62"
  statement_hash: "a66fba628632"
  proof_hash: "6383bfcb28f1"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, let $`n`$ be a finite index set, and let $`s\colon n\to\mathbb Z^\times=\{-1,1\}`$ be a sign vector. Write $`\mathbb A_{E,f}`$ and $`\mathbb A_E`$ for the finite and full adele rings of $`E`$. For a matrix $`M`$ over a ring $`R`$ with involution, write $`U_R(M)=\{g\in\mathrm{GL}_n(R):g^*Mg=M\}`$, where $`*`$ is conjugate transpose for the relevant involution. Use CM conjugation on $`E`$ and its induced involution on $`\mathbb A_{E,f}`$. Put

```math
G_\infty=\prod_{w\mid\infty}U_{\mathbb C}(\mathrm{diag}(s)),\qquad G_f=U_{\mathbb A_{E,f}}(I),\qquad G=G_\infty\times G_f.
```

Let $`V`$ consist of a matrix $`J\in\mathrm{Mat}_{n\times n}(E)`$, a point $`a\in\mathrm{GL}_n(\mathbb A_E)`$, and the condition $`a^*J_{\mathbb A}a=J_{s,\mathbb A}`$. Here $`J_{\mathbb A}`$ is obtained by applying the diagonal adele embedding entrywise, using the chosen embeddings at the infinite places, and the [standard adelic sign form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite adeles. For $`\gamma\in U_E(J)`$, write $`\iota_V(\gamma)\in G`$ for the element represented by $`a^{-1}\gamma_{\mathbb A}a`$, with $`\gamma_{\mathbb A}`$ obtained by the same entrywise embedding; this is the [rational unitary homomorphism in adelic coordinates](grh_rat_embed.md).

Given any function $`k\colon G_\infty\to\mathbb C`$ and any subset $`\Omega\subseteq G_f`$, we write $`(k\otimes\mathbf 1_\Omega)(x^{-1}\gamma x)`$ for the geometric term, defined for every $`\gamma\in U_E(J)`$ and $`x\in G`$ by

```math
(k\otimes\mathbf 1_\Omega)(x^{-1}\gamma x)
=k\bigl((x^{-1}\iota_V(\gamma)x)_\infty\bigr)\,\mathbf 1_\Omega\bigl((x^{-1}\iota_V(\gamma)x)_f\bigr).
```

On the left, $`\gamma`$ stands for its image $`\iota_V(\gamma)`$ in $`G`$, and the dependence on $`V`$ is left implicit. The subscripts $`\infty`$ and $`f`$ denote the two projections of $`G`$. The indicator $`\mathbf 1_\Omega`$ takes the complex value $`1`$ on $`\Omega`$ and $`0`$ elsewhere.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/TraceFormula/TraceComparison.lean#L61-L62)

```lean
/-- For a rational γ in U(J)(E), seen in G, the function x ↦ k((x⁻¹γx)_∞)·1_Ω((x⁻¹γx)_f) on G,
for k a function on G_∞ and Ω a subset of G_f. -/
def geometricTerm (k : _ → ℂ) (Ω : Set _) γ x :=
  k (x⁻¹ * V.ratEmbed γ * x).1 * Ω.indicator 1 (x⁻¹ * V.ratEmbed γ * x).2
```

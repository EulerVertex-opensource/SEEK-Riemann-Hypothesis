---
type: definition
title: "Descent to a function on similarity classes over the fixed field"
status: draft
depends_on: [grh_descends_on_coset]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "DescendsTo"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "227-228"
  statement_hash: "bbee94f4289c"
  proof_hash: "b73baabd377e"
---

## Statement

Let $`k,k',k_0`$ be fields with specified algebra structures of $`k'`$ over $`k`$ and $`k_0`$, and let $`n`$ be a finite index set. Write $`\Gamma=\mathrm{Gal}(k'/k)`$ for the group of $`k`$-algebra automorphisms of $`k'`$, and let $`E=\mathrm{GL}_n(k')\rtimes\Gamma`$, with $`\Gamma`$ acting entrywise on matrices. Let $`\pi:E\to\Gamma`$ be the projection onto the second factor. Write $`\iota:k_0\to k'`$ for the specified algebra map and $`\iota_*(\gamma)`$ for the matrix obtained by applying $`\iota`$ entrywise to $`\gamma\in\mathrm{GL}_n(k_0)`$.

Let $`\Phi:E\to\mathbb C`$ be a function and let $`X`$ be a complex-valued function on similarity classes of square matrices over $`k_0`$ of all sizes, including singular matrices. Write $`[\gamma]`$ for the similarity class of the endomorphism of $`k_0^n`$ represented by $`\gamma`$. We say that $`\Phi`$ descends to $`X`$ over $`k_0`$ if, for every $`\sigma\in\Gamma`$ with

```math
\iota(k_0)=\{a\in k':\sigma(a)=a\},
```

one has

```math
\forall s\in E\;\forall\gamma\in\mathrm{GL}_n(k_0),\qquad
\pi(s)=\sigma\ \Longrightarrow\ s^{\mathrm{ord}(\sigma)}=(\iota_*(\gamma),1)\ \Longrightarrow\ \Phi(s)=X([\gamma]).
```

Here $`\mathrm{ord}(\sigma)`$ is the order of $`\sigma`$ as a natural number, taken to be $`0`$ for an element of infinite order, and the power is taken in $`E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L227-L228)

```lean
/-- For each σ ∈ Gal(k'/k) with fixed field k₀ and each s over σ in GL_n(k')⋊Gal(k'/k) whose
power s^{ord σ} is γ ∈ GL_n(k₀), Φ(s) = X(γ). -/
def DescendsTo := ∀ σ, HasFixedField k₀ σ →
  DescendsOnCoset rightHom σ (inl <| ·.map (algebraMap ..)) Φ X.evalGL
```

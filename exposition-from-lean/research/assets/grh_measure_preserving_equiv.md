---
type: lemma
title: "Vacuum-compatible topological group isomorphisms preserve Haar measures"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_heisenberg_is_vacuum, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.measurePreserving_equiv"
  module: "Lib.Weil.Fock.FockTensor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockTensor.lean"
  lines: "119-121"
  statement_hash: "b3cab5d81909"
  proof_hash: "d17f53df4e1e"
---

## Statement

Let $`W`$ and $`W'`$ be commutative topological groups, each with its Borel $`\sigma`$-algebra. Assume $`W`$ is locally compact and second countable. No further hypothesis is placed on $`W'`$. Let $`H`$ be a Heisenberg structure on $`W`$ and $`H'`$ one on $`W'`$. Let $`\mu`$ and $`\mu'`$ be additive Haar measures on $`W`$ and $`W'`$, and let $`e\colon W\to\mathbb C`$ and $`e'\colon W'\to\mathbb C`$ be such that $`e`$ is a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(H,\mu)`$ and $`e'`$ is a vacuum for $`(H',\mu')`$. Let $`\varphi\colon W'\to W`$ be an isomorphism of topological groups (an additive homeomorphism) with $`e(\varphi(x))=e'(x)`$ for all $`x\in W'`$. Then $`\varphi`$ is measure preserving from $`(W',\mu')`$ to $`(W,\mu)`$. That is, $`\varphi`$ is measurable and $`\varphi_*\mu'=\mu`$.

## Proof

Since $`\varphi`$ is an additive homeomorphism, it is Borel measurable, and pushing the additive Haar measure $`\mu'`$ forward along $`\varphi`$ preserves translation invariance, finiteness on compact sets, positivity on nonempty open sets, and regularity, so $`\varphi_*\mu'`$ is an additive Haar measure on $`W`$.

We first derive the squared-norm normalization $`\int_W |e|^2\,d\mu=1`$ from the [vacuum](../definitions/grh_heisenberg_is_vacuum.md) axioms for $`(H,\mu,e)`$. For every $`z\in W`$, multiplicativity of $`\beta_H`$ in its second argument gives $`\beta_H(z,0)=\beta_H(z,0+0)=\beta_H(z,0)^2`$, and since $`|\beta_H(z,0)|=1`$ (so $`\beta_H(z,0)\neq 0`$), it follows that $`\beta_H(z,0)=1`$. Setting $`x=y=0`$ in the twisted convolution identity therefore makes both bicharacter factors $`\beta_H(z,0)`$ and $`\beta_H(z+0,0)`$ equal to $`1`$, while evenness ($`e(-z)=e(z)`$) and reality ($`\overline{e(z)}=e(z)`$) give $`e(z)e(0-(z+0))=e(z)e(-z)=e(z)\overline{e(z)}=|e(z)|^2`$ for every $`z\in W`$, and $`e(0)=1`$ makes the right-hand side equal to $`e(0)^2=1`$. Hence

```math
\int_W |e(z)|^2\,d\mu(z)=1
```

as a complex Bochner integral, and therefore also as a real Bochner integral since $`|e(z)|^2\in\mathbb R`$. Because this integral is nonzero, the function $`|e|^2`$ is $`\mu`$-integrable by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Applying the same calculation to the vacuum $`e'`$ for $`(H',\mu')`$ shows that $`|e'|^2`$ is $`\mu'`$-integrable and satisfies $`\int_{W'}|e'|^2\,d\mu'=1`$.

Since $`\varphi`$ is a homeomorphism between the Borel spaces $`W'`$ and $`W`$, the function $`|e|^2`$ is continuous, and $`|e|^2\circ\varphi=|e'|^2`$ from $`e\circ\varphi=e'`$, the change of variables formula for the pushforward measure gives

```math
\int_W |e|^2\,d(\varphi_*\mu')=\int_{W'}|e\circ\varphi|^2\,d\mu'=\int_{W'}|e'|^2\,d\mu'=1=\int_W|e|^2\,d\mu.
```

By uniqueness of additive Haar measure on the locally compact second countable topological group $`W`$, there is a scalar $`c>0`$ with $`\varphi_*\mu'=c\mu`$. Comparing the integrals of the $`\mu`$-integrable function $`|e|^2`$ yields $`1=\int_W|e|^2\,d(\varphi_*\mu')=c\int_W|e|^2\,d\mu=c`$, so $`c=1`$ and $`\varphi_*\mu'=\mu`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockTensor.lean#L119-L121)

```lean
/-- Let e, e' be vacua (`Heisenberg.IsVacuum`) for Haar measures μ on W and μ' on W'. An isomorphism
of topological groups φ : W' → W with e ∘ φ = e' carries μ' to μ. -/
lemma measurePreserving_equiv : MeasurePreserving φ μ' μ :=
  ⟨by fun_prop, addHaar_eq_of_integral_eq_one he.integral_norm_sq_eq_one
  (he'.integral_norm_sq_eq_one ▸ _root_.funext hφ ▸ φ.isClosedEmbedding.integral_map _)⟩
```

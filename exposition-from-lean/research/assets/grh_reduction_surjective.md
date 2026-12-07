---
type: lemma
title: "Surjectivity of reduction modulo a modulus"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_modulus_reduction]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Modulus.reduction_surjective"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "90-90"
  statement_hash: "ec8b1ca0c330"
  proof_hash: "21e36e22a836"
---

## Statement

Let $`E`$ be a CM number field and let $`\mathfrak m`$ be a modulus of $`E`$. Its underlying ideal $`I\subseteq\mathcal O_E`$ is nonzero and satisfies, for every finite place $`w`$, $`I\subseteq\mathfrak p_w\implies I\not\subseteq\mathfrak p_{\bar w}`$. Write $`\widehat{\mathcal O}_E`$ for the ring of integral finite adeles and $`\mathcal O_E/I`$ for the residue ring of $`\mathfrak m`$. The chosen reduction homomorphism $`\rho_{\mathfrak m}:\widehat{\mathcal O}_E\to\mathcal O_E/I`$ is surjective; explicitly,
```math
\forall y\in\mathcal O_E/I,\quad \exists x\in\widehat{\mathcal O}_E,\quad \rho_{\mathfrak m}(x)=y.
```

## Proof

Fix $`y\in\mathcal O_E/I`$. Since this ring is a quotient of $`\mathcal O_E`$, choose a representative $`a\in\mathcal O_E`$ with $`y=[a]`$. Let $`\iota:\mathcal O_E\to\widehat{\mathcal O}_E`$ be the canonical algebra map and put $`x=\iota(a)`$. The identity for adelic reduction of an algebraic integer states that reduction of this image equals the residue class of $`a`$. Hence
```math
\rho_{\mathfrak m}(x)=\rho_{\mathfrak m}(\iota(a))=[a]=y.
```
Thus every element of the residue ring has a preimage.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L90-L90)

```lean
lemma reduction_surjective : Surjective 𝔪.reduction := Quot.ind (⟨_, reduction_algebraMap _ ·⟩)
```

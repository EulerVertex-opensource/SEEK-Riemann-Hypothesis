---
type: lemma
title: "The prime has valuation less than one in the pulled-back p-adic valuation ring"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_int_qp_bar]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "valuation_comap_intQpBar_lt_one"
  module: "Lib.ClassField.Places.PadicDecomposition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/PadicDecomposition.lean"
  lines: "72-73"
---

## Statement

Let $`p`$ be a prime number, let $`\Omega`$ be the algebraic closure of $`\mathbb{Q}`$, and let $`\iota : \Omega \hookrightarrow \overline{\mathbb{Q}}_p`$ be a ring homomorphism into an algebraic closure of $`\mathbb{Q}_p`$. Let $`\mathcal{O}_{\overline{\mathbb{Q}}_p}`$ be the [valuation subring](../definitions/grh_int_qp_bar.md) of $`p`$-adic integers in $`\overline{\mathbb{Q}}_p`$, and let $`A = \iota^{-1}(\mathcal{O}_{\overline{\mathbb{Q}}_p})`$ be its pullback valuation subring of $`\Omega`$. Then the valuation associated to $`A`$ satisfies $`v_A(p) < 1`$.

## Proof

By the characterization of valuations of pulled-back valuation subrings, $`v_A(p) < 1`$ holds if and only if $`v_{\mathcal{O}_{\overline{\mathbb{Q}}_p}}(\iota(p)) < 1`$. Since $`\iota`$ is a ring homomorphism, $`\iota(p) = p`$ in $`\overline{\mathbb{Q}}_p`$, and the $`p`$-adic norm of $`p`$ in $`\overline{\mathbb{Q}}_p`$ is strictly less than $`1`$, so its valuation in $`\mathcal{O}_{\overline{\mathbb{Q}}_p}`$ is strictly less than $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/PadicDecomposition.lean#L72-L73)

```lean
lemma valuation_comap_intQpBar_lt_one :
  ((intQpBar p).comap ι) p < 1 := by simp [val_comap_lt_one, _root_.norm_p_lt_one]
```

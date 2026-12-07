---
type: definition
title: "The chosen idele with finite part of norm minus one"
status: draft
depends_on: [grh_a, grh_norm_neg_one]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "normNegOneIdele"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "193-193"
  statement_hash: "25a424b0fd14"
  proof_hash: "af9744d0896c"
---

## Statement

Let $`E`$ be a CM number field containing a primitive root of unity of order $`5040`$. Write $`\mathbb A_{E,f}`$ for its ring of finite adeles, $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place, and $`\iota\colon\widehat{\mathcal O}_E\hookrightarrow\mathbb A_{E,f}`$ for the inclusion. Let $`\varepsilon\in\widehat{\mathcal O}_E`$ be the chosen witness from the [existence of norms for conjugation-invariant integral finite adelic units](../assets/grh_exists_norm_eq_ud4.md) at $`u=-1`$, so that $`\bar\varepsilon\varepsilon=-1`$, where the bar denotes the involution on finite adeles induced by CM conjugation. The [chosen integral finite adele unit of norm](grh_norm_neg_one.md) $`-1`$ has value $`\varepsilon`$ and inverse $`-\bar\varepsilon`$ in $`\widehat{\mathcal O}_E`$.

Let $`\mathbb A_E=(\prod_{v\text{ infinite}}\mathbb C)\times\mathbb A_{E,f}`$ be the [ring attached](grh_a.md) to $`E`$. We write $`\varepsilon_{\mathbb A}\in\mathbb A_E^\times`$ for the image of this unit under $`a\mapsto((1)_v,\iota(a))`$. Its value and inverse are respectively

```math
\bigl((1)_v,\iota(\varepsilon)\bigr)
\qquad\text{and}\qquad
\bigl((1)_v,-\iota(\bar\varepsilon)\bigr),
```

where $`(1)_v`$ is the tuple equal to $`1`$ at every infinite place. Both inverse identities follow from $`\bar\varepsilon\varepsilon=-1`$ and commutativity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L193-L193)

```lean
/-- For stably unramified E, a chosen idele that is 1 at the infinite places and whose finite
part is an integral ε with ε̄ε = −1. -/
def normNegOneIdele : (𝔸 E)ˣ := Weil.normNegOne.map (.prod 1 (Ô E).subtype.1)
```

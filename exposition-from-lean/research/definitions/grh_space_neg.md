---
type: definition
title: "Negation of a pointed Hermitian space"
status: draft
depends_on: [grh_space_2, grh_norm_neg_one_idele, grh_std_form_2, grh_stably_unram, grh_norm_neg_one]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.neg"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "220-222"
  statement_hash: "f6f1d100fddd"
  proof_hash: "cdc74559222e"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`N`$ be a finite index set and let $`s:N\to\mathbb Z^\times=\{1,-1\}`$ be a sign function. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for the adele ring. For a matrix $`J`$ over $`E`$, write $`J_{\mathbb A}`$ for its entrywise image under the diagonal adelic embedding, which uses the chosen complex embeddings at infinity and the canonical map to the finite adeles. Write $`J_{s,\mathbb A}`$ for the [standard adelic sign form](grh_std_form_2.md), the adelic diagonal matrix with component $`\mathrm{diag}(s)`$ at every infinite place and identity matrix at the finite places.

Let $`V=(J,x)`$ be a [space](grh_space_2.md) of signs $`s`$, with $`J`$ an $`N\times N`$ matrix over $`E`$ and $`x\in\mathrm{GL}_N(\mathbb A_E)`$ satisfying the Gram condition $`x^\dagger J_{\mathbb A}x=J_{s,\mathbb A}`$, where $`\dagger`$ denotes conjugate transpose. Assume that $`E`$ is [stably unramified](grh_stably_unram.md), meaning that it contains a primitive $`5040`$th root of unity. Let $`\varepsilon`$ be the fixed [unit of norm](grh_norm_neg_one.md) $`-1`$ of the subring of finite adeles integral at every finite place. It satisfies $`\overline\varepsilon\varepsilon=-1`$ under the involution on finite adeles induced by CM conjugation. The [chosen idele](grh_norm_neg_one_idele.md) $`\varepsilon_{\mathbb A}`$ has infinite component $`1`$ at every infinite place and finite component $`\varepsilon`$.

The negation of $`V`$, denoted $`V^-`$, is the space of signs $`(-s)(i)=-s(i)`$ with matrix $`J'=-J`$ and point $`x'=\varepsilon_{\mathbb A}x`$, where the underlying matrix of $`x'`$ is obtained by multiplying every entry of $`x`$ by $`\varepsilon_{\mathbb A}`$. Its Gram condition is

```math
(x')^\dagger J'_{\mathbb A}x'=-\overline{\varepsilon_{\mathbb A}}\varepsilon_{\mathbb A}\,J_{s,\mathbb A}=J_{-s,\mathbb A}.
```

The scalar $`-\overline{\varepsilon_{\mathbb A}}\varepsilon_{\mathbb A}`$ equals $`-1`$ at every infinite place and $`1`$ in the finite adeles, so the identity reverses the infinite signs and preserves the finite identity matrix.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L220-L222)

```lean
/-- For stably unramified E and a space (J, x) with signs s, the space with signs −s, matrix −J
and point x multiplied by the scalar `normNegOneIdele`. -/
def neg : Space E n (-s) := ⟨-V.J, normNegOneIdele E • V.x, by
  simp [Matrix.map_neg, normNegOneIdele, Units.smul_def,
    ← diagonal_smul]; grind [star_normNegOne_mul_self]⟩
```

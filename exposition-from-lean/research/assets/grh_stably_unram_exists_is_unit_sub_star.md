---
type: lemma
title: "A unit of the form $y-\\overline y$ in a stably unramified CM field"
status: draft
source:
  kind: note
depends_on: [grh_exists_i_c0]
uses_definitions: [grh_stably_unram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "StablyUnram.exists_isUnit_sub_star"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "245-246"
  statement_hash: "99e53797099d"
  proof_hash: "61b544969104"
---

## Statement

Let $`E`$ be a CM number field containing a primitive $`5040`$th root of unity. Write $`\mathcal O_E`$ for its ring of integers and $`\overline y`$ for complex conjugation on $`\mathcal O_E`$. Then there exists $`y\in\mathcal O_E`$ such that $`y-\overline y`$ is a unit of $`\mathcal O_E`$.

## Proof

Since $`E`$ is a CM number field containing a primitive $`5040`$th root of unity (that is, $`E`$ is [stably unramified](../definitions/grh_stably_unram.md)), [the existence of elements of square](grh_exists_i_c0.md) $`-1`$ and conjugate trace $`1`$ yields $`i, \omega \in \mathcal O_E`$ satisfying $`i^2 = -1`$, $`\overline{i} = -i`$, and $`\omega + \overline{\omega} = 1`$. Set $`y = i\omega \in \mathcal O_E`$. Because complex conjugation is a ring involution on the commutative ring $`\mathcal O_E`$, we have $`\overline{y} = \overline{\omega}\,\overline{i} = \overline{i}\,\overline{\omega} = -i\overline{\omega}`$, and therefore $`y - \overline{y} = i(\omega + \overline{\omega}) = i`$. Since $`i(-i) = -i^2 = 1`$, the element $`y - \overline{y}`$ has inverse $`-i \in \mathcal O_E`$ and is thus a unit of $`\mathcal O_E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L245-L246)

```lean
lemma StablyUnram.exists_isUnit_sub_star [StablyUnram E] : ∃ y : 𝓞 E, IsUnit (y - star y) :=
  exists_i_c₀.elim fun i ⟨ω, _⟩ ↦ ⟨i * ω, .of_mul_eq_one (-i) (by grind [star_mul])⟩
```

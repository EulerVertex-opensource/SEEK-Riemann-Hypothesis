---
type: definition
title: "Finite-adelic right translation on forms"
status: draft
depends_on: [grh_space_2, grh_g_inf_2, grh_cm_type_2, grh_space_is_form]
uses_definitions: [grh_g_inf_2, grh_space_2, grh_space_form]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Space.formRep"
  module: "Lib.Adelic.Reduction.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/Defs.lean"
  lines: "232-233"
  statement_hash: "45a18f018de4"
  proof_hash: "8eff1ea62074"
---

## Statement

For a field $`E`$ equipped with a [CM type](grh_cm_type_2.md), a finite index set $`n`$, a sign function $`s:n\to\mathbb Z^\times`$, an [adelic Gram point](grh_space_2.md) $`V`$ for the standard form over $`E`$ with index set $`n`$ and signs $`s`$, and any function $`e:G_\infty(E,s)\to\mathbb C`$, the representation $`\rho_{V,e}`$ is the restriction of finite-adelic right translation to the [complex vector space of forms](grh_space_form.md) $`\mathcal A(V,e)`$.

Explicitly, let $`G_f=G_f(E,n)`$ be the [finite adelic unitary group](grh_gf.md), let $`G_\infty=G_\infty(E,s)`$ be the [archimedean unitary group](grh_g_inf_2.md), and put $`G=G_\infty\times G_f`$. The space $`\mathcal A(V,e)`$ consists of the functions $`F:G\to\mathbb C`$ that are [bounded automorphic forms of type](grh_space_is_form.md) $`e`$ on $`V`$, with pointwise vector-space operations. The definition is the monoid homomorphism

```math
\rho_{V,e}:G_f\longrightarrow\mathrm{End}_{\mathbb C}(\mathcal A(V,e)),\qquad
(\rho_{V,e}(a)F)(g)=F\bigl(g(1,a)\bigr)
\quad(a\in G_f,\ F\in\mathcal A(V,e),\ g\in G).
```

Here $`1`$ in $`(1,a)`$ is the identity in $`G_\infty`$. Finite-adelic right translation preserves bounded automorphic forms of type $`e`$, so the translated function belongs to $`\mathcal A(V,e)`$. Restricting the [right-translation representation on all complex-valued functions](grh_fin_right_rep.md) on $`G`$ gives $`\rho_{V,e}(1)=\mathrm{id}`$ and $`\rho_{V,e}(ab)=\rho_{V,e}(a)\circ\rho_{V,e}(b)`$. The function $`e`$ may be nonintegrable.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/Defs.lean#L232-L233)

```lean
def formRep (V : Space E n s) (e : GInf E s → ℂ) : Representation ℂ (Gf E n) (V.Form e) :=
  (finRightRep ..).subrepresentation _ fun _ _ ↦ (·.comp_mul_right _)
```

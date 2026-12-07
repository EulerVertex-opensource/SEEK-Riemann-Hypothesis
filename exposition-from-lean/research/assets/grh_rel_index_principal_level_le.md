---
type: lemma
title: "Index bound for a principal congruence subgroup of the finite adelic unitary group"
status: draft
source:
  kind: note
depends_on: [grh_card_ohat_quot_span]
uses_definitions: [grh_kf, grh_kf_map, grh_principal_level]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "relIndex_principalLevel_le"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "397-402"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`a \in \mathcal{O}_E`$ be nonzero. Then the relative index of the [principal congruence subgroup](../definitions/grh_principal_level.md) $`\mathrm{principalLevel}(n, a)`$ in $`K_f(E, n)`$ [↗](../definitions/grh_kf.md) satisfies

```math
[K_f(E, n) : \mathrm{principalLevel}(n, a)] \le \mathrm{N}((a))^{|n|^2},
```

where $`\mathrm{N}((a))`$ is the absolute norm of the ideal $`(a)`$.

## Proof

Consider the [entrywise reduction homomorphism](../definitions/grh_kf_map.md) from $`K_f(E, n)`$ to $`\mathrm{GL}_n(\widehat{\mathcal{O}}_E / a\widehat{\mathcal{O}}_E)`$ induced by the quotient map $`\widehat{\mathcal{O}}_E \to \widehat{\mathcal{O}}_E / a\widehat{\mathcal{O}}_E`$. Its kernel is contained in $`\mathrm{principalLevel}(n, a) \cap K_f(E, n)`$ (in fact equals it), so the relative index is at most the index of the kernel, which equals the cardinality of the image in $`\mathrm{GL}_n(\widehat{\mathcal{O}}_E / a\widehat{\mathcal{O}}_E)`$. This is at most $`|\mathrm{GL}_n(\widehat{\mathcal{O}}_E / a\widehat{\mathcal{O}}_E)| \le |\widehat{\mathcal{O}}_E / a\widehat{\mathcal{O}}_E|^{|n|^2} = \mathrm{N}((a))^{|n|^2}`$ by the [cardinality of the principal quotient](../assets/grh_card_ohat_quot_span.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L397-L402)

```lean
lemma relIndex_principalLevel_le [IsCMField E] : (principalLevel n a).relIndex (Kf ..) ≤
  absNorm (span {a}) ^ Fintype.card
  n ^ 2 := have := finite_of_card_ne_zero ((card_Ohat_quot_span h).trans_ne (by simpa))
  by grw [← card_Ohat_quot_span h, ← card_GL_le, ← (map n (mk _)).range.card_le_card_group,
       ← index_ker]
     exact index_antitone fun _ ↦ by simpa [↓eq_zero_iff_dvd] using! id
```

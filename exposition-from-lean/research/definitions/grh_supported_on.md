---
type: definition
title: "Subgroup of finite adelic unitary elements supported on a set of places and its conjugate"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gf.supportedOn"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "170-170"
  statement_hash: "f20cad811d0b"
  proof_hash: "c0713a52e41f"
uses_definitions: [grh_gf_at_place]
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`S`$ be any subset of the set $`\Sigma_f`$ of finite places of $`E`$. A finite place $`w`$ is a nonzero prime ideal of the ring of integers of $`E`$. Write $`E_w`$ for the completion at $`w`$ and $`\bar w`$ for the inverse image of $`w`$ under CM conjugation on the ring of integers. Set $`\bar S=\{\bar w:w\in S\}`$. Let $`G_f(E,n)`$ be the group of invertible $`n\times n`$ matrices $`g`$ over the finite adele ring $`\mathbb A_{E,f}`$ satisfying $`g^*g=I_n`$, where $`g^*`$ is the conjugate transpose for the involution induced by CM conjugation on $`\mathbb A_{E,f}`$. For each finite place $`w`$, let $`g\mapsto g_w`$, $`G_f(E,n)\to\mathrm{GL}_n(E_w)`$, be the homomorphism given by evaluating each matrix entry at $`w`$.

We write $`G_{f,S}`$ for the subgroup

```math
G_{f,S}=\bigcap_{\substack{w\in\Sigma_f\\w\notin S,\;\bar w\notin S}}\ker(g\mapsto g_w).
```

Its underlying set consists of the $`g\in G_f(E,n)`$ whose component at every place outside $`S\cup\bar S`$ is $`I_n`$. Its identity, multiplication, and inverse are inherited from $`G_f(E,n)`$, and it is a subgroup as an intersection of kernels. If there are no places outside $`S\cup\bar S`$, the intersection is the whole group.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L170-L170)

```lean
/-- The subgroup of G_f of elements supported on S ∪ S̄, that is, with component 1 at every
place outside S ∪ S̄. -/
def Gf.supportedOn := ⨅ w, ⨅ _ : w ∉ S ∧ star w ∉ S, (atPlace (n := n) w).ker
```

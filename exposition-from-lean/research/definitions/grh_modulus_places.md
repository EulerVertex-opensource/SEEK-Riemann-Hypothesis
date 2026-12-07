---
type: definition
title: "Set of finite places dividing a modulus"
status: draft
depends_on: [grh_modulus_2, grh_fin_place, grh_cm_type_2, grh_weil_data]
uses_definitions: [grh_fin_place, grh_modulus_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Modulus.places"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "39-39"
  statement_hash: "abc4d7f1c480"
  proof_hash: "04fd9409c89b"
---

## Statement

The set of [finite places](./grh_fin_place.md) of $`E`$ dividing the [modulus](./grh_modulus_2.md) $`\mathfrak m`$ consists of the nonzero prime ideals of $`\mathcal O_E`$ that contain the ideal of $`\mathfrak m`$.

**Scope and conventions.** Let $`E`$ be a CM number field with ring of integers $`\mathcal O_E`$. The set $`\Sigma_f(E)=\mathrm{Spec}^{(1)}(\mathcal O_E)`$ consists of the nonzero prime ideals of $`\mathcal O_E`$. Identify each finite place $`w`$ with its corresponding prime ideal.

**Definition.** Let $`\mathfrak m`$ be a modulus of $`E`$ with underlying ideal $`I_{\mathfrak m}\subseteq\mathcal O_E`$. Thus $`I_{\mathfrak m}\neq 0`$, and no finite place $`w`$ containing $`I_{\mathfrak m}`$ has $`I_{\mathfrak m}\subseteq w^{*}`$, where $`w^{*}`$ is the conjugate place. Define

```math
\Sigma_f(\mathfrak m)=\{\,w\in \Sigma_f(E)\ :\ I_{\mathfrak m}\subseteq w\,\}.
```

This is a subset of $`\Sigma_f(E)`$. Membership is containment of ideals, which is equivalent to $`w\mid I_{\mathfrak m}`$ because $`\mathcal O_E`$ is a Dedekind domain.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L39-L39)

```lean
def places (𝔪 : Modulus E) := {w : FinPlace E | 𝔪.ideal ≤ w}
```

---
type: definition
title: "Global Artin map on finite ideles"
status: draft
depends_on: [grh_artin_at, lib_local_global_artin_maps, grh_is_pro_galois, grh_local_artin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "artinMap"
  module: "Lib.General.Groups.ArtinDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ArtinDefs.lean"
  lines: "107-108"
  statement_hash: "0db9ec483f24"
  proof_hash: "ea20852873bc"
uses_definitions: []
---

## Statement

Let $`K`$ be a number field and let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, equipped with a $`K`$-algebra structure. Let $`\Gamma`$ be a group with a topology and an action on $`\Omega`$ by field automorphisms. Assume that $`\Gamma`$ is a [profinite Galois group](grh_is_pro_galois.md) of $`\Omega/K`$. Thus $`\Omega/K`$ is Galois, $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, $`\Gamma`$ is a compact, totally disconnected topological group, and the stabilizer of each $`x\in\Omega`$ is open.

Write $`\Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}`$ for the topological abelianization and $`\mathbb A_{K,f}^{\times}`$ for the group of units of the finite adele ring. For each finite place $`v`$ of $`K`$, write $`K_v`$ for the completion and $`a_v\in K_v^{\times}`$ for the component of a finite idele $`a`$. The [local Artin homomorphism](grh_artin_at.md) $`\mathrm{Art}_v\colon K_v^{\times}\to\Gamma^{\mathrm{ab}}`$ is the [local Artin map](grh_local_artin.md) $`\mathrm{Art}_{K_v,A}`$ for the chosen valuation subring $`A`$ of $`\Omega`$ above $`v`$, followed by the map on topological abelianizations induced by inclusion of its decomposition group into $`\Gamma`$.

For a continuous character $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$, where $`\mathbb Q/\mathbb Z`$ is discrete, let $`\chi^{\mathrm{ab}}`$ be the induced homomorphism on $`\Gamma^{\mathrm{ab}}`$ with values in $`\mathbb Q/\mathbb Z`$ written multiplicatively. We write $`\mathrm{Art}\colon\mathbb A_{K,f}^{\times}\to\Gamma^{\mathrm{ab}}`$ for the group homomorphism chosen, by a choice function (Hilbert's $`\varepsilon`$), among the group homomorphisms $`f\colon\mathbb A_{K,f}^{\times}\to\Gamma^{\mathrm{ab}}`$ satisfying the following condition: for every such $`\chi`$ and then every $`a\in\mathbb A_{K,f}^{\times}`$,

```math
\chi^{\mathrm{ab}}(f(a))=\prod_{v\text{ finite}}^{\mathrm{fin}}\chi^{\mathrm{ab}}\bigl(\mathrm{Art}_v(a_v)\bigr).
```

The finite product multiplies the factors different from the identity when there are finitely many, and has value equal to the identity when there are infinitely many. The choice returns a homomorphism satisfying the condition if one exists, and an unspecified homomorphism $`\mathbb A_{K,f}^{\times}\to\Gamma^{\mathrm{ab}}`$ otherwise.

## Relation to the standard definition

On finite ideles, $`\mathrm{Art}(a)=\mathrm{Art}_K(a)^{-1}`$, where $`\mathrm{Art}_K`$ is the global Artin map of [Local and global Artin maps of a number field](../library/neukirch_algebraic_number_theory/definitions/lib_local_global_artin_maps.md); this is the geometric normalization. Indeed, the [local Artin homomorphisms](grh_artin_at.md) $`\mathrm{Art}_v`$ of this project are the inverses of the local Artin maps of that definition. So $`a\mapsto\mathrm{Art}_K(a)^{-1}=\prod_{v}\mathrm{Art}_v(a_v)`$ satisfies the defining condition, in which only finitely many factors differ from the identity, and the condition determines the homomorphism because continuous characters separate the points of $`\Gamma^{\mathrm{ab}}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ArtinDefs.lean#L107-L108)

```lean
/-- The global Artin map from finite ideles to Γ^ab, chosen so that χ(Art a) = ∑_v χ(Art_v a_v)
for every continuous character χ of Γ. -/
noncomputable def artinMap := Classical.epsilon fun f : _ →* _ ↦ ∀ χ a,
  QZChar.abelianLift χ (f a) = ∏ᶠ v, QZChar.abelianLift χ (artinAt Γ v (ideleAt v a))
```

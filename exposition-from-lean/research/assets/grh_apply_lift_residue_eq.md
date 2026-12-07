---
type: lemma
title: "A residue lift has the same action as any element with the same reduction"
status: draft
source:
  kind: note
depends_on: [grh_level_space_level_of_apply]
uses_definitions: [grh_lift_residue, grh_level_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "apply_liftResidue_eq"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "198-200"
  statement_hash: "53529b0b6753"
  proof_hash: "0fc5f1968ca7"
---

## Statement

Let $`N`$ and $`I`$ be finite sets, let $`E`$ be a CM number field, and let $`\mathbf w=(w_i)_{i\in I}`$ be an injective family of finite places of $`E`$ such that $`\overline{w_i}\ne w_j`$ for every $`i,j\in I`$, where the bar denotes CM conjugation. Write $`k_{w_i}`$ for the residue field of the completion at $`w_i`$. Let $`\mathbb A_{E,f}`$ be the ring of finite adeles of $`E`$ and $`\widehat{\mathcal O}_E`$ its subring of adeles integral at every finite place. Define

```math
G_f=\{g\in\mathrm{GL}_N(\mathbb A_{E,f}):g^{\mathrm H}g=1\},\qquad K_0=G_f\cap\mathrm{GL}_N(\widehat{\mathcal O}_E),\qquad P=\prod_{i\in I}\mathrm{GL}_N(k_{w_i}),
```

where $`g^{\mathrm H}`$ is the conjugate transpose and the matrices are indexed by $`N`$. Let $`\mathrm{red}_{\mathbf w}:K_0\to P`$ be the simultaneous reduction at the $`w_i`$.

Let $`A`$ be a commutative ring, $`W`$ an $`A`$-module, and $`\pi`$ an $`A`$-linear representation of $`G_f`$ on $`W`$. Let $`H\le P`$ and let $`\chi:H\to A`$ be a unital monoid homomorphism to the multiplicative monoid of $`A`$. Put $`L=\mathrm{red}_{\mathbf w}^{-1}(H)\le G_f`$ and write $`\mathrm{red}_{\mathbf w}|_L:L\to H`$ for the restriction of $`\mathrm{red}_{\mathbf w}`$ with codomain $`H`$. For each $`s\in P`$, let $`\widetilde s_{\mathbf w}\in K_0`$ be the [chosen lift](../definitions/grh_lift_residue.md) of $`s`$, with identity components outside the $`w_i`$ and their conjugates.

For every $`v\in W`$ satisfying $`\pi(g)v=\chi(\mathrm{red}_{\mathbf w}|_L(g))\cdot v`$ for all $`g\in L`$, every $`k\in K_0`$, and every $`s\in P`$ with $`\mathrm{red}_{\mathbf w}(k)=s`$, one has

```math
\pi(\widetilde s_{\mathbf w})v=\pi(k)v.
```

## Proof

Since $`\mathrm{red}_{\mathbf w}(\widetilde s_{\mathbf w})=s=\mathrm{red}_{\mathbf w}(k)`$, the element $`u=k^{-1}\widetilde s_{\mathbf w}`$ reduces to $`1_P\in H`$, so $`u\in L`$ and $`\pi(u)v=\chi(1_H)v=v`$. Hence $`\pi(\widetilde s_{\mathbf w})v=\pi(k)\pi(u)v=\pi(k)v`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L198-L200)

```lean
lemma apply_liftResidue_eq (v : levelSpace π _ (χ.comp (levelOf.reduction ..))) k {s} (e :
  Kf.reduceFamily w k = s) : π (liftResidue s).1 v =
  π k v := by simpa using congr(π k $(levelSpace_levelOf_apply v.2 (k⁻¹ * _) 1 (by aesop)))
```

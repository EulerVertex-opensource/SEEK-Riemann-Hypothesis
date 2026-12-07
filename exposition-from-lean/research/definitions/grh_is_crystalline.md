---
type: definition
title: "Crystalline representation, defined as admissibility for the top filter on Γ"
status: draft
depends_on: [grh_is_admissible_2, lib_crystalline_representation, grh_the_prime, grh_frob_gal, grh_fixed_periods]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsCrystalline"
  module: "Lib.PadicHodge.Crystalline.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Defs.lean"
  lines: "49-49"
  statement_hash: "bd70ac637079"
  proof_hash: "a3002f8f5968"
uses_definitions: []
---

## Statement

Fix a prime $`p`$ (the [fixed prime](grh_the_prime.md)). Let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open. Let $`R`$ be a commutative ring with a $`\mathbb Z_p`$-algebra structure. Let $`T`$ be an additive commutative group with an $`R`$-module structure and a $`\mathbb Z_p`$-module structure, such that $`\mathbb Z_p`$, $`R`$ and $`T`$ form a scalar tower. Let $`\rho\colon\Gamma\to\mathrm{GL}_R(T)`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$. Write $`B=B_{\mathrm{cris}}`$, the period ring $`B^+[1/\mu]`$ (Colmez's $`B_{\max}`$). It carries a ring action of $`G_p`$, through the action of the [Frobenius–Galois monoid](grh_frob_gal.md) $`\varphi^{\mathbb N}\times G_p`$, and it is a $`\mathbb Z_p`$-algebra.

Define the set of fixed periods $`F(\rho)=\{x\in B\otimes_{\mathbb Z_p}T\mid (j(g)\otimes\rho(g))(x)=x\text{ for all }g\in\Gamma\}`$. Here $`j(g)\otimes\rho(g)`$ is the action of $`g`$ on $`B\otimes_{\mathbb Z_p}T`$ through $`j(g)`$ on $`B`$ and $`\rho(g)`$ on $`T`$. This set is the [set of periods fixed along](grh_fixed_periods.md) the top filter $`\{\Gamma\}`$ on $`\Gamma`$, for which "for almost every $`g`$" means "for every $`g`$".

We say that $`\rho`$ is crystalline if $`\mathrm{span}_B F(\rho)=B\otimes_{\mathbb Z_p}T`$. In words, the elements of $`B\otimes_{\mathbb Z_p}T`$ fixed by every $`g\in\Gamma`$ span $`B\otimes_{\mathbb Z_p}T`$ as a $`B`$-module. Equivalently, $`\rho`$ is [admissible](grh_is_admissible_2.md) along the top filter on $`\Gamma`$, where $`\rho`$ is admissible along a filter $`\mathcal G`$ if the periods fixed along $`\mathcal G`$ span $`B\otimes_{\mathbb Z_p}T`$ over $`B`$. The $`B`$-module structure on $`B\otimes_{\mathbb Z_p}T`$ is the one induced from the left tensor factor.


## Relation to the standard definition

Suppose that $`j`$ is an isomorphism of topological groups onto $`G_K`$, where $`K`$ is the fixed field of $`j(\Gamma)`$, and that $`R=\mathbb Q_p`$ and $`T=V`$ is a $`p`$-adic representation of $`G_K`$. Then $`\rho`$ is crystalline in this sense exactly when $`V`$ is crystalline in [Crystalline](../library/fontaine_padic_galois_representations/definitions/lib_crystalline_representation.md) $`p`$-adic representations, although $`B=B_{\max}`$ is used here in place of Fontaine's crystalline period ring $`B^{\mathrm{Fon}}_{\mathrm{cris}}`$. Indeed $`B^{\mathrm{Fon}}_{\mathrm{cris}}\subseteq B_{\max}`$, while the injective Frobenius $`\varphi`$ commutes with $`G_K`$ and maps $`B_{\max}`$ into $`B^{\mathrm{Fon}}_{\mathrm{cris}}`$, so the $`G_K`$-invariants of $`B_{\max}\otimes V`$ and of $`B^{\mathrm{Fon}}_{\mathrm{cris}}\otimes V`$ have the same dimension over $`K_0`$, and for both rings admissibility means that this dimension equals $`\dim_{\mathbb Q_p}V`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Defs.lean#L49-L49)

```lean
/-- T is crystalline: the elements of B⊗T fixed by all of Γ span B⊗T over B. -/
abbrev IsCrystalline := IsAdmissible ρ ⊤
```

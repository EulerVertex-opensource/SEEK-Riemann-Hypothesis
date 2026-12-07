---
type: lemma
title: "The multiset of Hodge–Tate jumps of a potentially crystalline representation"
status: draft
source:
  kind: note
depends_on: [lib_potentially_crystalline_hodge_tate, grh_exists_is_hodge_tate_frame]
uses_definitions: [grh_is_pot_crys, grh_has_jumps, grh_jump]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsPotCrys.exists_hasJumps"
  module: "Lib.PadicHodge.Crystalline.HodgeTateFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/HodgeTateFrame.lean"
  lines: "178-180"
  statement_hash: "944e86f4c62d"
  proof_hash: "4297dc6caa5d"
---

## Statement

Let $`p`$ be prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra that is algebraic over $`\mathbb Z_p`$. Let $`T`$ be an $`R`$-module with a $`\mathbb Z_p`$-module structure compatible with the scalar tower $`\mathbb Z_p\to R\to T`$, and let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$. Assume that $`\rho`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md), meaning that the elements of $`B_{\mathrm{cris}}\otimes_{\mathbb Z_p}T`$ fixed by all $`g`$ with $`j(g)`$ sufficiently close to $`1`$ span that tensor product over $`B_{\mathrm{cris}}`$. Assume that $`T`$ is finite free over $`R`$.

For every $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon R\to\mathbb C_p`$, there exists a multiset $`J`$ of integers of cardinality $`\mathrm{rank}_R T`$ such that $`\rho`$ [has Hodge–Tate jumps](../definitions/grh_has_jumps.md) $`J`$ at $`\gamma`$: for every $`u\in\mathbb Z`$, the multiplicity of $`u`$ in $`J`$ equals the [Hodge–Tate jump multiplicity](../definitions/grh_jump.md) $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho,\gamma)`$. This jump multiplicity is the $`\overline{\mathbb Q}_p`$-dimension of the space $`\mathrm{HT}_u(\rho,\gamma)`$ of $`\gamma`$-semilinear maps $`f\colon T\to\mathbb C_p`$ satisfying, for every $`x\in T`$ and all $`g`$ with $`j(g)`$ sufficiently close to $`1`$,

```math
f(\rho(g)x)=\chi(g)^{-u}\,j(g)(f(x)),
```

where $`\chi`$ is the cyclotomic character pulled back along $`j`$. The neighborhood of $`1`$ may depend on $`f`$ and $`x`$. The dimension is taken with the convention that an infinite-dimensional space has dimension zero.

## Proof

The cited fact that [potentially crystalline representations are de Rham, hence Hodge–Tate](../library/fontaine_padic_galois_representations/assets/lib_potentially_crystalline_hodge_tate.md) concerns $`\mathbb Q_p`$-representations and $`B_{\mathrm{cris}}`$; the passage to coefficients in $`R`$ with a $`\mathbb Z_p`$-algebra homomorphism $`\gamma`$, to Colmez's period ring, and to jump multiplicities defined through semilinear maps is carried out in [the existence of a Hodge–Tate frame](grh_exists_is_hodge_tate_frame.md), and we only have to count. Since $`\gamma`$ is a ring homomorphism to a field, $`R`$ is nonzero, so the rank of the finite free $`R`$-module $`T`$ is well defined; choose an $`R`$-basis $`(e_i)_{i\in\iota}`$ with $`|\iota|=\mathrm{rank}_RT`$. The frame result gives $`k\colon\iota\to\mathbb Z`$ with
```math
\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho,\gamma)=\#\{i\in\iota:k(i)=u\}\qquad(u\in\mathbb Z).
```
Let $`J`$ be the multiset of the values $`k(i)`$, $`i\in\iota`$. Its cardinality is $`|\iota|=\mathrm{rank}_RT`$, and the multiplicity of $`u`$ in $`J`$ is $`\#\{i:k(i)=u\}`$, so $`\rho`$ [has Hodge–Tate jumps](../definitions/grh_has_jumps.md) $`J`$ at $`\gamma`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/HodgeTateFrame.lean#L178-L180)

```lean
/-- Let j have open image, R be algebraic over Z_p, and T be finite free over R and potentially
crystalline. Then at each γ: R → C_p the jumps of T, with multiplicity, form a multiset of
cardinality the rank of T.

Known result: Potentially crystalline representations, Hodge–Tate weights, Weil–Deligne
Frobenius. -/
lemma IsPotCrys.exists_hasJumps (h : IsPotCrys ρ) [Free R T] [Module.Finite R T] γ : ∃ J, J.card =
  finrank R T ∧ HasJumps ρ γ J := let :=
    γ.domain_nontrivial; (h.exists_isHodgeTateFrame (finBasis ..) γ).rec (by bound)
```

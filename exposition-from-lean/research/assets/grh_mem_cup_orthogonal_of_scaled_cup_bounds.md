---
type: lemma
title: "Scaled cup coboundary bounds imply cup orthogonality"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_in_class, grh_universal_side, grh_cup_orthogonal, grh_cup_bounds]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.mem_cupOrthogonal_of_scaledCupBounds"
  module: "New.Lift.ExponentTheorems"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentTheorems.lean"
  lines: "56-59"
  statement_hash: "f6122d499a8a"
  proof_hash: "74694005f9d4"
---

## Statement

Let $`p`$ be prime, let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$, and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p`$ with open image. Let $`O`$ be a characteristic-zero discrete valuation ring equipped with a $`\mathbb Z_p`$-algebra structure, finite and free over $`\mathbb Z_p`$, with finite quotients by nonzero ideals. Equip $`\Gamma`$ with a topology $`\tau_0`$. Let $`L`$ be a Galois lattice over $`O`$ for $`\Gamma`$, and let $`U,U'`$ assign a finite subset of $`\mathbb Z`$ to each $`\mathbb Z_p`$-algebra homomorphism $`O\to\mathbb C_p`$. Here a Galois lattice is a finite free $`O`$-module with compatible $`\mathbb Z_p`$-module structure and an $`O`$-linear action of $`\Gamma`$.

Let $`k`$ be a Kummer chart for $`\Gamma`$, with subgroup $`\Gamma'`$ and letter set $`I`$, and let $`\zeta\in O`$ satisfy $`\zeta^{|I|}=1`$. Assume $`j`$ is an open embedding for $`\tau_0`$. Let $`F`$ be a filter on $`\Gamma`$ such that every member of $`F`$ contains $`\Gamma'`$. Let $`Q`$ be a predicate on the Galois lattices over $`O`$ for $`\Gamma`$. Assume that every $`Y`$ satisfying $`Q(Y)`$ [lies in the class](../definitions/grh_in_class.md) $`(F,\bot,U)`$ and that $`L`$ lies in the class $`(F,\bot,U')`$. Lying in the class $`(F,\bot,V)`$ means that the periods fixed eventually along $`j^*\mathcal N(1)\vee F`$ span $`B_{\mathrm{cris}}\otimes_{\mathbb Z_p}Y`$ over $`B_{\mathrm{cris}}`$, and that for every $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon O\to\mathbb C_p`$ and every $`u\in\mathbb Z`$, a nonzero Hodge–Tate jump multiplicity at $`(\gamma,u)`$ implies $`u\in V(\gamma)`$. The multiplicity is the finite rank of the Hodge–Tate map space over $`\overline{\mathbb Q}_p`$, with value zero in infinite dimension. The bottom polynomial predicate $`\bot`$ imposes no further condition.

Write $`Z^1_f(T)`$ for the $`O`$-module of functions $`a\colon\Gamma\to T`$ for which there exists $`w\in B_{\mathrm{cris}}\otimes_{\mathbb Z_p}T`$ satisfying $`1\otimes a(g)=g\cdot w-w`$ for every $`g\in\Gamma`$, with the diagonal action through $`j`$ on the period-ring factor and through the lattice action on $`T`$. In the [universal side](../definitions/grh_universal_side.md) $`S^{\mathrm{univ}}_T`$ of $`T`$, the auxiliary lattice has underlying module $`Z^1_f(T)`$ with trivial action, and its map to $`Z^1_f(T)`$ is the identity. The underlying lattices of the universal sides of $`Y`$ and $`L`$ are $`Y`$ and $`L`$, respectively, so their side pairings are the pairings of $`Y`$ and $`L`$.

Let $`e\in\mathbb N`$ and let $`x`$ belong to the auxiliary lattice of the universal side of $`L`$. Suppose that for every Galois lattice $`Y`$, every witness of $`Q(Y)`$, every pairing $`P`$ of $`Y`$ and $`L`$, and every $`c`$ in the auxiliary lattice of the universal side of $`Y`$, the cup product of $`c`$ and $`p^e\cdot x`$ under $`P`$ is a continuous coboundary for every topology on $`\Gamma`$ for which $`j`$ is an open embedding. Here $`p^e\cdot x`$ uses the natural-number action, and the cup product is the cochain on $`\Gamma\times\Gamma`$ obtained by evaluating the reduced pairing of $`P`$ on $`(c(g),\rho_L(g)x(h))`$ with the second input scaled by $`p^e`$, then applying the chosen map into the discrete group $`\overline{\mathbb Q}_p^{\times}`$. The coefficient action on that group is through $`j`$.

Then $`(p\cdot 1_O)^e x`$ belongs to the [cup-orthogonal submodule](../definitions/grh_cup_orthogonal.md) $`L^{\perp_Q}`$ as an element of the function module $`\Gamma\to L`$. Equivalently, for every Galois lattice $`Y`$ and every pairing $`P`$ of $`Y`$ and $`L`$, if $`Q(Y)`$ holds, then the cup product under $`P`$ of every $`a\in Z^1_f(Y)`$ with $`(p\cdot 1_O)^e x`$ is a continuous coboundary for the given topology $`\tau_0`$.

## Proof

Expand the definition of $`L^{\perp_Q}`$. Fix a Galois lattice $`Y`$, a pairing $`P`$ of $`Y`$ and $`L`$, a witness $`b`$ of $`Q(Y)`$, and a function $`a\colon\Gamma\to Y`$ with $`a\in Z^1_f(Y)`$. The class inclusion applied to $`Y`$ and $`b`$ supplies the class witness used to form the universal side of $`Y`$. By the definition of the universal side $`S^{\mathrm{univ}}_Y`$, its auxiliary module consists of the functions belonging to $`Z^1_f(Y)`$. Thus $`a`$ gives an element $`c`$ of this module, and the identity map of the universal side sends $`c`$ to the cocycle with underlying function $`a`$. The same construction on $`L`$ sends $`x`$ to the cocycle with underlying function $`x`$. The given $`P`$ is a side pairing between these universal sides, since their underlying lattices are $`Y`$ and $`L`$.

Apply the assumed coboundary hypothesis to $`Y`$, $`b`$, $`P`$, and $`c`$, and then specialize its topology quantifier to $`\tau_0`$ using the given open embedding $`j`$. This shows that the cup product of $`a`$ and the underlying function of the natural-number multiple $`p^e\cdot x`$ is a [continuous coboundary](../definitions/grh_cup_bounds.md). In an $`O`$-module, multiplication by the natural number $`p^e`$ agrees with scalar multiplication by its image in $`O`$, and this image is $`(p\cdot 1_O)^e`$. The inclusion of $`Z^1_f(L)`$ into the function module preserves scalar multiplication, and hence the second input is exactly the function $`g\mapsto(p\cdot 1_O)^e x(g)`$. The resulting coboundary assertion is the one required for the chosen $`Y,P,b,a`$. Since these choices were arbitrary, the defining condition of $`L^{\perp_Q}`$ holds.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/ExponentTheorems.lean#L56-L59)

```lean
lemma KummerChart.mem_cupOrthogonal_of_scaledCupBounds {Q} (hc : Q ≤ InClass F ⊥ U) (hL :
  InClass F ⊥ U' L) e x (H : ∀ Y a (P : (k.universalSide ζ hF (hc Y
  a)).SidePairing (k.universalSide ζ hF hL)) c, P.ScaledCupBounds e c x) :
  (p : O) ^ e • x.1 ∈ cupOrthogonal Q L := fun Y P b y c ↦ mod_cast H Y b P ⟨y, c⟩ ho
```

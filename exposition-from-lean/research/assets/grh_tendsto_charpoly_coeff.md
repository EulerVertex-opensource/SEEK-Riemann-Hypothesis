---
type: lemma
title: "Coefficientwise convergence of attached polynomials along the Frobenius filter"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_padic_iso, grh_attached, grh_most_frobenii_at, grh_most_frobenii]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Attached.tendsto_charpoly_coeff"
  module: "Lib.GaloisRep.WeightCongruence.WeightCongruence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/WeightCongruence/WeightCongruence.lean"
  lines: "176-182"
  statement_hash: "213970b208f8"
  proof_hash: "c1537da337c8"
---

## Statement

Let $`\ell`$ be a prime and put $`K=\overline{\mathbb Q}_\ell`$ with its $`\ell`$-adic norm. Let $`E`$ be a number field with a chosen embedding into a fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Let $`n`$ be a finite index set and let $`H`$ be a group equipped with a topology. Fix a family $`P=(P_w)_{w\in\Sigma_f}`$ of polynomials in $`\mathbb C[T]`$ indexed by the finite places $`\Sigma_f`$ of $`E`$, a map $`j:H\to\mathrm{Gal}(\Omega/E)`$, a group homomorphism $`\rho:H\to\mathrm{GL}_n(K)`$, and a [ring isomorphism](../definitions/grh_padic_iso.md) $`\iota_\ell:\mathbb C\to K`$. Write $`C_h(T)=\det(TI-\rho(h))`$ for $`h\in H`$.

A Frobenius datum $`y=(w_y,A_y,s_y)`$ consists of a finite place $`w_y`$ of prime absolute norm, a valuation subring $`A_y`$ of $`\Omega`$ above $`w_y`$, and a geometric Frobenius $`s_y`$ at $`A_y`$. A set $`S`$ of such data belongs to the [filter of most Frobenius data](../definitions/grh_most_frobenii.md) $`\mathcal F_E`$ if every nonempty open set $`V`$ of the Galois group contains a nonempty open subset $`O`$ such that for all but finitely many finite places $`w`$, every Frobenius datum $`(w,A,s)`$ with $`s\in O`$ belongs to $`S`$. For $`g\in\mathrm{Gal}(\Omega/E)`$, let $`\mathcal F_{E,g}`$ be the [filter of most Frobenius data tending](../definitions/grh_most_frobenii_at.md) to $`g`$,

```math
\mathcal F_{E,g}=\mathcal F_E\wedge \pi^*\mathcal N(g),\qquad \pi(y)=s_y,
```

where $`\wedge`$ denotes the infimum of filters and $`\pi^*`$ denotes the preimage (comap) filter under the Frobenius-element projection $`\pi`$.

Assume that $`\rho`$ is [attached](../definitions/grh_attached.md) to $`P`$ via $`j`$, that is, $`\mathrm{Attached}_{\ell,\iota_\ell}(P,\rho,j)`$ holds. Explicitly, $`\rho`$ is continuous, the trace pairing on the $`K`$-linear span of the matrices $`\rho(h)`$ is nondegenerate, and $`j`$ is open. In addition, for every real $`\eta>0`$, eventually in $`\mathcal F_E`$, the datum $`y`$ satisfies the following condition for every $`h\in H`$ with $`j(h)=s_y`$ and every $`i\in\mathbb N`$:

```math
\left\lVert [T^i]C_h-\iota_\ell\bigl([T^i]P_{w_y}\bigr)\right\rVert\le \eta.
```

Then for every $`x\in H`$ and every $`i\in\mathbb N`$, the function $`y\mapsto\iota_\ell([T^i]P_{w_y})`$ tends to $`[T^i]C_x`$ along $`\mathcal F_{E,j(x)}`$.

## Proof

The coefficient $`c(h)=[T^i]C_h`$ is a polynomial in the entries of $`\rho(h)`$, hence continuous in $`h`$. Given $`\eta>0`$, the set $`U=\{h:\|c(h)-c(x)\|\le\eta\}`$ is a neighbourhood of $`x`$, and $`j(U)`$ is a neighbourhood of $`j(x)`$ since $`j`$ is open. The data $`y`$ satisfying the attachment bound at radius $`\eta`$ with $`s_y\in j(U)`$ form a set in $`\mathcal F_{E,j(x)}`$, and for each of them, choosing $`z\in U`$ with $`j(z)=s_y`$, the ultrametric inequality gives $`\|\iota_\ell([T^i]P_{w_y})-c(x)\|\le\eta`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/WeightCongruence/WeightCongruence.lean#L176-L182)

```lean
/-- If ρ is attached to the family of polynomials P_w, then for every x, ιP_w converges
coefficientwise to det(X − ρ(x)) along most Frobenii (w, A, s) with s tending to j(x). -/
lemma Attached.tendsto_charpoly_coeff [PadicIso ℓ] (h : Attached P ρ j) x i :
  Tendsto (ιℓ <| P ·.w |>.coeff i) (mostFrobeniiAt E (j x)) (𝓝 ((ρ x).1.charpoly.coeff i)) :=
  nhds_basis_closedBall.tendsto_right_iff.2 fun η
  p ↦ mem_inf_of_inter (h.2.2.2 η p) (Filter.map_comap_le
  (h.2.2.1.image_mem_nhds ((((MvPolynomial.continuous_eval _).comp (h.rec (by fun_prop))).congr fun
  x ↦ charpoly.univ_coeff_eval₂Hom n _ (ρ x).1.uncurry i).tendsto x (closedBall_mem_nhds _ p))))
  fun y ⟨b, z, u, v⟩ ↦ closedBall_eq_of_mem u ▸ by simpa [dist_eq_norm'] using! b _ v i
```

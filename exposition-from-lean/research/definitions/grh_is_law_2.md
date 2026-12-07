---
type: definition
title: "Reciprocity law for an odd homomorphism on the cyclotomic kernel"
status: draft
depends_on: [grh_conj_gal_2, grh_is_split_place, grh_frobenius_datum, grh_coeff_ring, grh_even_classes]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsLaw"
  module: "New.Selmer.ReciprocityLaw"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/ReciprocityLaw.lean"
  lines: "32-40"
  statement_hash: "19e82e472338"
  proof_hash: "0514c17ee012"
uses_definitions: []
---

## Statement

Let $`\ell`$ be a prime and let $`E`$ be a CM number field with a chosen embedding into a fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`r,e\in\mathbb N`$, put $`G=\mathrm{Gal}(\Omega/E)`$ and $`R=\mathbb Z/\ell^r\mathbb Z`$, and write $`\bar\chi_{\ell^r}:G\to R^\times`$ for the cyclotomic character modulo $`\ell^r`$, the action on the $`\ell^r`$th roots of unity. For $`g\in G`$, write $`g^{\mathsf c}=\mathsf c g\mathsf c^{-1}`$ for [conjugation by the chosen complex conjugation](grh_conj_gal_2.md) $`\mathsf c\in\mathrm{Gal}(\Omega/\mathbb Q)`$. Let $`\Phi\subseteq G`$, let $`T`$ be a finite set of finite places of the maximal real subfield $`E^+`$, and let $`z:G\to R`$.

We say that $`z`$ is a reciprocity law of level $`r`$ and twist $`e`$ for $`(\Phi,T)`$ if the following four conditions hold.

1. $`z`$ is locally constant on $`G`$.
2. For every $`g,a,b\in G`$, if $`\bar\chi_{\ell^r}(a)=1`$ and $`\bar\chi_{\ell^r}(b)=1`$, then

   $`\displaystyle z(gag^{-1}b)=\bar\chi_{\ell^r}(g)^{e+1}z(a)+z(b).`$

   The unit $`\bar\chi_{\ell^r}(g)^{e+1}`$ acts by multiplication in $`R`$.
3. For every $`b\in G`$ with $`\bar\chi_{\ell^r}(b)=1`$, one has $`z(b^{\mathsf c})=-z(b)`$.
4. For every finite index set $`J`$ and every family of [Frobenius data](grh_frobenius_datum.md) $`x_j=(w_j,A_j,\sigma_j)\in\mathsf{Frob}(E)`$ indexed by $`J`$, suppose the map sending $`j`$ to the finite place $`w_j|_{E^+}`$ of $`E^+`$ below $`w_j`$ is injective. Suppose also that for every $`j\in J`$, $`x_j`$ is [split of level](grh_is_split_place.md) $`r`$ (that is, $`w_j`$ does not lie above $`\ell`$ and $`\bar\chi_{\ell^r}(\sigma_j)=1`$), and $`w_j|_{E^+}\notin T`$. Each Frobenius datum consists of a finite place $`w_j`$ of $`E`$ of prime norm, a valuation subring $`A_j`$ of $`\Omega`$ lying over $`w_j`$, and a geometric Frobenius element $`\sigma_j\in G`$ at $`A_j`$.

   For every $`j\in J`$, assume that $`z(\sigma_i)=0`$ for every $`i\in J`$ with $`i\ne j`$. Then for every coefficient ring $`O\in\mathrm{Coef}_\ell`$ and every $`c\in\mathrm{Sel}^+_S((O/\ell^r)(-e))`$, where $`S=\{w_i:i\in J\}`$, if $`c(g)=0`$ for every $`g\in\Phi`$, then for every $`n\in\mathbb N`$,

   $`\displaystyle 2z(\sigma_j)\mid \overline n\quad\Longrightarrow\quad n\,c(\tau_j)=0.`$

   Here $`\overline n`$ is the image of $`n`$ in $`R`$. Divisibility is in $`R`$, so the premise means that $`\overline n=(2z(\sigma_j))u`$ for some $`u\in R`$. The element $`\tau_j\in G`$ is the chosen representative in the inertia group at $`A_j`$ of a tame inertia generator, and $`n\,c(\tau_j)`$ denotes repeated addition.

The [coefficient rings](grh_coeff_ring.md) $`O\in\mathrm{Coef}_\ell`$ are the rings of integers of finite Galois extensions of $`\mathbb Q_\ell`$ inside its fixed algebraic closure. The set $`\mathrm{Sel}^+_S((O/\ell^r)(-e))`$ of [even Selmer cocycles](grh_even_classes.md) consists of locally constant cocycles $`c:G\to (O/\ell^rO)(-e)`$ for the inverse $`e`$th power of the $`\ell`$-adic cyclotomic character. They are unramified outside the places above $`\ell`$ and the places in $`S`$ or their complex conjugates. They satisfy $`c(g^{\mathsf c})=c(g)`$ for every $`g\in G`$, and $`c`$ vanishes on the intersection of each decomposition group above $`\ell`$ with the kernel of the full $`\ell`$-adic cyclotomic character. The rank-one values are written as scalars by identifying a vector indexed by a one-point set with its sole coordinate. The definition allows $`r=0`$, in which case $`R=\mathbb Z/1\mathbb Z`$, and allows $`J`$ to be empty, in which case there is no $`j`$ to check in the fourth condition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/ReciprocityLaw.lean#L32-L40)

```lean
/-- A locally constant z with values in ℤ/ℓ^r, on the kernel of cyc mod ℓ^r an odd homomorphism
of twist e + 1, with a reciprocity law off the finite set T bounding the ramification of
even cocycles of twist −e that vanish on Φ. -/
structure IsLaw e (Φ : Set _) (T : Finset _) (z : Gal(Ω/E) → ZMod (ℓ ^ r)) where
  isLocallyConstant : IsLocallyConstant z
  map_conj_mul g a b : cycCharMod Ω (ℓ ^ r) a = 1 → cycCharMod Ω (ℓ ^ r) b = 1 →
    z (g * a * g⁻¹ * b) = cycCharMod Ω (ℓ ^ r) g ^ (e + 1) * z a + z b
  odd b : cycCharMod Ω (ℓ ^ r) b = 1 → z (conjGal b) = -z b
  reciprocity {J : Type} [Fintype J] (x : J → _) : Injective (primeBelowPlus <| x · |>.w) → (∀ j,
    IsSplitPlace r (x j) ∧ primeBelowPlus (x j).w ∉ T) → ∀ j, (∀ i ≠ j, z (x i).frob = 0) → ∀ O,
    ∀ c ∈ evenClasses O (.range (x · |>.w)) r e,
    (∀ g ∈ Φ, c g = 0) → ∀ n : ℕ, 2 * z (x j).frob ∣ n → n • c (x j).isPlaceOver.tameGenerator = 0
```

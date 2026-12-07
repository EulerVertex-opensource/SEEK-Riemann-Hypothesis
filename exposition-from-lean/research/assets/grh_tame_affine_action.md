---
type: lemma
title: "Tame inertia and Frobenius commutation in the affine action of a cocycle"
status: draft
source:
  kind: note
depends_on: [grh_tame_inertia]
uses_definitions: [grh_tame_generator, grh_is_frob_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "tame_affineAction"
  module: "Lib.ClassField.GaloisCohomology.TameCocycles"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/TameCocycles.lean"
  lines: "44-50"
  statement_hash: "b79b6eec5afc"
  proof_hash: "a15a4bf1e371"
---

## Statement

Let $`E`$ be a number field with a chosen embedding into the fixed algebraic closure $`\Omega=\overline{\mathbb Q}`$, and give $`G=\mathrm{Gal}(\Omega/E)`$ its Krull topology. Let $`O`$ be a commutative ring, $`n`$ a finite index set, and $`\rho\colon G\to\mathrm{Mat}_{n\times n}(O)`$ a homomorphism into the multiplicative monoid of matrices. Let $`A`$ be a valuation subring of $`\Omega`$ with multiplicative valuation $`v_A`$. Let $`B`$ be an $`O`$-module and let $`\ell,M\in\mathbb N`$ satisfy $`\ell^M b=0`$ for every $`b\in B`$, where multiplication by $`\ell^M`$ means repeated addition.

Let $`P`$ be a finite place of $`E`$ and assume that $`A`$ lies over $`P`$. This means that for each $`x\in\mathcal O_E`$, its image in $`\Omega`$ has valuation less than $`1`$ exactly when $`x`$ belongs to the prime ideal corresponding to $`P`$. Write $`I_A`$ for the subgroup of $`G`$ consisting of the elements that stabilize $`A`$ and induce the identity on its residue field. Write $`\tau_A\in I_A`$ for the [chosen tame inertia generator](../definitions/grh_tame_generator.md) at $`A`$.

Let $`c\colon G\to B^n`$ satisfy $`c(gh)=c(g)+\rho(g)c(h)`$ for all $`g,h\in G`$, using the matrix action on $`B^n`$. Let $`m\in\mathbb N`$ and assume $`\rho(i^m)=1`$ for every $`i\in I_A`$. Assume that in some neighborhood of $`1`$ in $`G`$, every element $`g`$ belonging to $`I_A`$ has $`\rho(g)=1`$. Fix $`\gamma\in I_A`$, put $`q=m\ell^M`$, and assume $`v_A(q)=1`$, with $`q`$ viewed in $`\Omega`$. Assume $`c`$ is locally constant. Define the affine permutation $`T_g`$ of $`B^n`$ by $`T_g(v)=c(g)+\rho(g)v`$.

Then $`c(\tau_A)=0`$ implies $`c(\gamma)=0`$. Also, for every $`k\in\mathbb N`$ with $`k\equiv 1\pmod q`$ and every $`\phi\in G`$ that stabilizes $`A`$ and satisfies
```math
v_A(\phi(x)-x^k)<1\qquad\text{for every }x\in A,
```
the permutations $`T_\phi`$ and $`T_\gamma`$ commute. The stabilization and valuation conditions on $`\phi`$ say exactly that $`\phi`$ is a $`k`$-Frobenius at $`A`$.

## Proof

Put $`V=B^n`$. Since $`\rho`$ is a monoid homomorphism from a group, $`\rho(g^{-1})`$ is the inverse of $`\rho(g)`$, so $`T_g`$ is a permutation of $`V`$. The cocycle identity and multiplicativity of $`\rho`$ give
```math
T_g(T_h(v))=c(g)+\rho(g)c(h)+\rho(gh)v=T_{gh}(v).
```
Thus $`g\mapsto T_g`$ is a monoid homomorphism from $`G`$ to the permutations of $`V`$, the affine action attached to $`c`$, with permutation multiplication given by composition. In particular $`T_1=\mathrm{id}_V`$, and evaluating at $`0`$ gives $`c(1)=0`$. Local constancy gives a neighborhood of $`1`$ on which $`c(g)=c(1)=0`$. Intersecting it with the neighborhood from the hypothesis on $`\rho`$ gives a neighborhood of $`1`$ on which every inertial element $`g`$ satisfies $`T_g=\mathrm{id}_V`$.

For $`i\in I_A`$ we have $`T_i^m=T_{i^m}`$. By the hypothesis on $`\rho(i^m)`$, this permutation is translation by $`c(i^m)`$. Iterating that translation $`\ell^M`$ times adds $`\ell^M c(i^m)`$, which is zero in each coordinate by the hypothesis on $`B`$. Hence $`T_i^q=\mathrm{id}_V`$ for every $`i\in I_A`$.

Apply [the tame inertia lemma at a finite place](grh_tame_inertia.md) at $`A`$ over $`P`$, with the homomorphism $`g\mapsto T_g`$, and the natural exponent $`q`$. Its hypotheses are the local identity on inertia, the equality $`v_A(q)=1`$, and the power identity $`T_i^q=\mathrm{id}_V`$ just established. At $`\gamma`$ it yields an $`a\in\mathbb N`$ with $`T_\gamma=T_{\tau_A}^a`$, and for every $`k\in\mathbb N`$ and every $`k`$-Frobenius $`\phi\in G`$ at $`A`$ it gives
```math
T_{\phi\gamma\phi^{-1}}=T_\gamma^k.
```
If $`c(\tau_A)=0`$, then $`T_{\tau_A}`$ fixes $`0`$, so all its nonnegative powers fix $`0`$. Therefore $`c(\gamma)=T_\gamma(0)=0`$.

Now take $`k\equiv 1\pmod q`$ and a $`k`$-Frobenius $`\phi`$ at $`A`$. Since $`T_\gamma^q=\mathrm{id}_V`$, powers of $`T_\gamma`$ with congruent natural exponents modulo $`q`$ agree. Indeed, $`q>0`$ follows from $`v_A(q)=1`$ and $`v_A(0)=0`$, and dividing each exponent by $`q`$ reduces its power to the power with the corresponding remainder. Thus $`T_\gamma^k=T_\gamma`$. By the homomorphism property, the displayed conjugation identity becomes $`T_\phi T_\gamma T_\phi^{-1}=T_\gamma`$. Multiplication on the right by $`T_\phi`$ gives $`T_\phi T_\gamma=T_\gamma T_\phi`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/TameCocycles.lean#L44-L50)

```lean
/-- Let ℓ^M kill B, ρ kill m-th powers of inertia and inertia near 1, q = mℓ^M be a unit at A, c
a locally constant cocycle, γ inertial. If c kills the tame generator, c(γ) = 0; in the
affine action γ commutes with Frobenii of exponent ≡ 1 mod q. -/
lemma tame_affineAction (hl : IsLocallyConstant c) : (c hA.tameGenerator = 0 → c γ = 0) ∧ ∀ ⦃k⦄,
  k ≡ 1 [MOD m * ℓ ^ M] → ∀ φ, IsFrob A k φ → Commute (affineAction hc φ) (affineAction hc γ) :=
  (fun K ↦ (hA.tame_inertia (affineAction hc) ((hl.eventually_eq 1).mp
  (ho.mono (by simp_all [← (affineAction hc).map_one, affineAction]))) hq K γ).imp
  (fun ⟨a, H⟩ z ↦ by simpa [affineAction, z, Function.iterate_fixed] using congr($H 0)) fun F k
  e ↦ by simpa [pow_eq_pow_of_modEq e, K, mul_inv_eq_iff_eq_mul, commute_iff_eq] using F k)
  (by simp_all [↓pow_mul, ↓← map_pow, affineAction, Function.comp_def, funext_iff])
```

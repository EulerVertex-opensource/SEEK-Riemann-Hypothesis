---
type: lemma
title: "The residue class of a ratio of infinite places"
status: draft
source:
  kind: note
depends_on: [grh_phi_mul, grh_gal_of_place_zeta, grh_cm_sign_spec, grh_is_primitive_root_zeta]
uses_definitions: [grh_complex_emb_of, grh_parameters_place_class, grh_cm_sign, grh_gal_of_place, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "placeClass_ratio"
  module: "New.Selmer.ThickSpacing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/ThickSpacing.lean"
  lines: "30-39"
  statement_hash: "ea217644bf60"
  proof_hash: "a9ace71f688c"
---

## Statement

Let $`P`$ be a parameter datum and $`D`$ an admissible datum for $`P`$. Let $`s`$ be the tower exponent of $`D`$, $`N=N_1(s)`$, $`E=K(\zeta)`$, and $`\zeta`$ the chosen primitive $`N`$th root of unity, where $`K=\mathbb Q(i\sqrt d)`$. Thus $`E`$ is the cyclotomic extension of $`K`$ obtained by adjoining $`\zeta`$. Give the set $`\mathcal V=V_E^\infty`$ of infinite places of $`E`$ its group law via the [isomorphism from infinite places to the Galois group](../definitions/grh_gal_of_place.md) $`\mathrm{Gal}(E/K)`$. For each $`m\mid N`$, write $`\mathrm{cyc}_m\colon\mathcal V\to(\mathbb Z/m\mathbb Z)^\times`$ for the [cyclotomic place class reduced modulo](../definitions/grh_parameters_place_class.md) $`m`$. For a complex embedding $`\sigma`$ of $`E`$, write $`[\sigma]`$ for its infinite place and $`\mathrm{sgn}_\Phi(\sigma)`$ for its [CM sign](../definitions/grh_cm_sign.md), equal to $`1`$ if $`\sigma`$ is the embedding chosen at $`[\sigma]`$ and $`-1`$ otherwise.

Let $`\ell\in\mathbb N`$ be prime. Fix a field embedding $`e\colon E\to\overline{\mathbb Q}_\ell`$, elements $`g,g'\in G_\ell=\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$, and a ring isomorphism $`\iota_\ell\colon\mathbb C\to\overline{\mathbb Q}_\ell`$. For $`u\in G_\ell`$, put $`\sigma_u=\iota_\ell^{-1}\circ u^{-1}\circ e`$, the [associated complex embedding](../definitions/grh_complex_emb_of.md). Let $`a,n\in\mathbb N`$ and suppose that
```math
(g'g^{-1})\bigl(e(\zeta)^{\ell^a}\bigr)=\bigl(e(\zeta)^{\ell^a}\bigr)^{\ell^n}.
```
For every $`y\in\mathcal V`$ and every $`m\in\mathbb N`$ with $`m\mid N`$ and $`\gcd(\ell^a,m)=1`$, if $`[\sigma_{g'}]y=[\sigma_g]`$, then the underlying residue class of $`\mathrm{cyc}_m(y)`$ is
```math
\mathrm{cyc}_m(y)=\mathrm{sgn}_\Phi(\sigma_g)\mathrm{sgn}_\Phi(\sigma_{g'})\ell^n\qquad\text{in }\mathbb Z/m\mathbb Z.
```

## Proof

Put $`v=[\sigma_g]`$, $`v'=[\sigma_{g'}]`$, $`\varepsilon=\mathrm{sgn}_\Phi(\sigma_g)`$, $`\varepsilon'=\mathrm{sgn}_\Phi(\sigma_{g'})`$, and $`x=e(\zeta)`$. Write $`L=\ell^a`$ and $`Q=\ell^n`$. Let $`b`$ be the least nonnegative representative of the full place class of $`y`$ modulo $`N`$. The modulus $`N`$ is positive because $`N_0`$ and the [tower degree](../definitions/grh_tower_deg.md) $`3^{\lfloor\log_3s\rfloor+5}2^s`$ are nonzero. By [the action of the automorphism attached to an infinite place on the chosen root of unity](grh_gal_of_place_zeta.md), the automorphism corresponding to $`y`$ sends $`\zeta`$ to $`\zeta^b`$.

Write $`\Phi_w`$ for the chosen embedding at the infinite place $`w`$. Since $`v'y=v`$, [the compatibility of infinite-place embeddings with Galois composition](grh_phi_mul.md) gives
```math
\Phi_v(\zeta)=\Phi_{v'}(\zeta^b)=\Phi_{v'}(\zeta)^b.
```
By the second identity in [the CM sign determining the image of the chosen root of unity](grh_cm_sign_spec.md), the chosen embedding at $`[\sigma]`$ takes $`\zeta`$ to $`\sigma(\zeta)^{\mathrm{sgn}_\Phi(\sigma)}`$. Consequently,
```math
\sigma_g(\zeta)^{\varepsilon}=\sigma_{g'}(\zeta)^{\varepsilon'b}.
```
All the bases in this equality are nonzero because $`\zeta`$ is a root of unity and the maps are field embeddings. Applying $`g'\circ\iota_\ell`$ and using the definitions of $`\sigma_g`$ and $`\sigma_{g'}`$ yields
```math
\bigl((g'g^{-1})(x)\bigr)^{\varepsilon}=x^{\varepsilon'b}.
```
Raise both sides to the integer power $`\varepsilon'L`$. Since $`(\varepsilon')^2=1`$, the hypothesis on $`g'g^{-1}`$ gives
```math
x^{bL}=\bigl((g'g^{-1})(x^L)\bigr)^{\varepsilon\varepsilon'}=x^{LQ\varepsilon\varepsilon'}.
```
Since [the chosen cyclotomic element is a primitive root of unity](grh_is_primitive_root_zeta.md) and $`e`$ is injective, the element $`x`$ has order $`N`$. Dividing the two powers and using that an integer power of a primitive $`N`$th root of unity is $`1`$ exactly when $`N`$ divides the exponent gives $`N\mid L(b-Q\varepsilon\varepsilon')`$ in $`\mathbb Z`$. Since $`m\mid N`$, the same product is divisible by $`m`$. Coprimality of $`m`$ and $`L`$ allows cancellation of $`L`$, so $`m\mid b-Q\varepsilon\varepsilon'`$. As $`\mathrm{cyc}_m`$ reduces the full place class modulo $`m`$, its underlying residue class is the class of $`b`$, which is $`Q\varepsilon\varepsilon'`$ by this divisibility.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/ThickSpacing.lean#L30-L39)

```lean
/-- Let g'g⁻¹ raise e(ζ)^{ℓ^a} to the power ℓ^n, and y be the ratio of the infinite places of
the embeddings read by g and g'. Modulo any m ∣ N₁ prime to ℓ^a, y ≡ ±ℓ^n, the sign being
the product of their signs. -/
lemma placeClass_ratio {y} m d (c : (ℓ ^ a).Coprime m) (hy : .mk (complexEmbOf e g') * y =
  .mk (complexEmbOf e g) := by apply mul_div_cancel) : (@placeClass P _ m d y).1 =
  (cmSign (complexEmbOf e g) * cmSign (complexEmbOf e g') : ℤ) * ℓ ^ n := by
  have E := congr((g' (ιℓ $(hy ▸ phi_mul _ _ (ζ ..))) ^ (cmSign (complexEmbOf e g')).1) ^ ℓ ^ a)
  simp [galOfPlace_zeta, cmSign_spec, complexEmbOf, ← zpow_natCast, ← zpow_mul] at *
  rw [zpow_mul', h, ← zpow_mul, mul_rotate, ← div_eq_one_iff_eq, ← zpow_sub₀, ← sub_mul,
    (isPrimitiveRoot_zeta.map_of_injective e.injective).zpow_eq_one_iff_dvd] at E
  simpa [placeClass, unitsMap, mul_comm, ↓← mul_assoc, ← intCast_eq_intCast_iff_dvd_sub] using
    c.symm.cast.dvd_of_dvd_mul_right (d.natCast.trans E)
  repeat simp [isPrimitiveRoot_zeta.ne_zero, NeZero.ne, zpow_ne_zero]
```

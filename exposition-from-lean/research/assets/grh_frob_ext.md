---
type: lemma
title: "A two-generator criterion for Frobenius compatibility on the ring of integers"
status: draft
source:
  kind: note
depends_on: [grh_different_eq_span_and_adjoin_c0, grh_rel_different_spec, grh_is_primitive_root_zeta_int, grh_eq_map_c0_pow_iff, grh_is_coprime_n0_of_not_dvd, grh_gal_of_place_place_of_int_zeta, grh_star_c0_in_e, grh_star_zeta]
uses_definitions: [grh_gal_of_place_int, grh_zeta_int, grh_place_of_int, grh_sqrt_neg_d_in_e, grh_parameters_2, grh_gal_of_place, grh_chi_k_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.frob_ext"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "46-56"
  statement_hash: "7fa18a905710"
  proof_hash: "f7e64c7126a9"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$, set $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, where $`\lfloor\log_3 s\rfloor`$ is the floor of the base-$`3`$ logarithm for $`s\ge 1`$ and is read as $`0`$ for $`s=0`$. Put $`K=\mathbb Q(i\sqrt d)`$ and let $`E`$ be the cyclotomic extension of $`K`$ obtained by adjoining the [chosen primitive](../definitions/grh_zeta_int.md) $`N_1`$-th root of unity $`\zeta`$. Write $`\mathcal O_E`$ for its ring of integers and $`\sqrt{-d}\in\mathcal O_E`$ [↗](../definitions/grh_sqrt_neg_d_in_e.md) for the image of $`i\sqrt d\in\mathcal O_K`$. For an infinite place $`v`$ of $`E`$, let $`\sigma_v`$ [↗](../definitions/grh_gal_of_place_int.md) be the action on $`\mathcal O_E`$ of the element of $`\mathrm{Gal}(E/K)`$ assigned to $`v`$ by the [isomorphism from infinite places to the Galois group](../definitions/grh_gal_of_place.md). For $`a\in\mathbb Z`$, the place $`\mathrm{cyc}^{-1}(a)`$ [↗](../definitions/grh_place_of_int.md) is the place corresponding to the unit class of $`a`$ modulo $`N_1`$ under the cyclotomic identification, with the identity place as the value when the class is a nonunit.

Let $`p\in\mathbb N`$ be prime, let $`R`$ be a commutative ring of characteristic $`p`$, and let $`v`$ be an infinite place of $`E`$. Assume $`p\nmid N_1`$. For every unital ring homomorphism $`\varphi\colon\mathcal O_E\to R`$, every $`n\in\mathbb N`$, every ring automorphism $`c`$ of $`\mathcal O_E`$, and every $`e\in\mathbb Z`$ such that $`(c,e)`$ is either $`(\mathrm{id},1)`$ or $`(\text{complex conjugation},-1)`$, put $`u=\mathrm{cyc}^{-1}(e p^n)`$, using the integer value of $`e p^n`$. Then

```math
\bigl(\forall x\in\mathcal O_E,\;\varphi(\sigma_v(x))=\varphi(c(x))^{p^n}\bigr)
\quad\Longleftrightarrow\quad
\bigl(\varphi(\sigma_v(\zeta))=\varphi(\sigma_u(\zeta))\bigr)
\;\land\;
\bigl(\chi_K(p)^n e\,\varphi(\sqrt{-d})=\varphi(\sqrt{-d})\bigr),
```

where $`\chi_K(p)=\left(\frac{p}{d}\right)`$ is the integer-valued Legendre symbol. In the second equality, $`\chi_K(p)`$ and $`e`$ are mapped to $`R`$, and the exponent $`n`$ may be zero, in which case the power is $`1`$ even if $`\chi_K(p)=0`$.

## Proof

Write $`q=p^n`$ and let $`j\colon\mathcal O_K\to\mathcal O_E`$ be the inclusion. The conditions on $`P`$ give $`d\equiv7\pmod8`$. Thus $`(1+i\sqrt d)/2`$ is the quadratic integer $`c_0`$. Put $`b=j(c_0)`$, so that $`\sqrt{-d}=2b-1`$ in $`\mathcal O_E`$. The generation assertion of [the description of the different and ring of integers](grh_different_eq_span_and_adjoin_c0.md) of $`K`$ gives $`\mathcal O_K=\mathbb Z[c_0]`$. The generation assertion of [the relative different theorem](grh_rel_different_spec.md), applied using [primitivity](grh_is_primitive_root_zeta_int.md) of $`\zeta`$ in $`\mathcal O_E`$, gives $`\mathcal O_E=j(\mathcal O_K)[\zeta]`$. Consequently $`\mathcal O_E=\mathbb Z[b,\zeta]`$.

The maps $`F(x)=\varphi(\sigma_v(x))`$ and $`G(x)=\varphi(c(x))^q`$ are unital ring homomorphisms $`\mathcal O_E\to R`$. For $`G`$, the $`p`$-th power map preserves addition by the binomial theorem in characteristic $`p`$, and it preserves multiplication and the identity because $`R`$ is commutative. Its $`n`$-fold iterate is the $`q`$-th power map, including the identity when $`n=0`$. If $`F`$ and $`G`$ agree everywhere, they agree on $`\zeta`$ and $`b`$. Conversely, if they agree on these two elements, they agree on all integer coefficients because they are unital ring homomorphisms. They then agree on every polynomial in $`b`$ and $`\zeta`$, hence on all of $`\mathcal O_E`$.

By [coprimality](grh_is_coprime_n0_of_not_dvd.md) of $`p`$ and $`N_0`$ when $`p\nmid N_1`$, the integers $`p`$ and $`N_0`$ are coprime. Taking a power and multiplying by $`e\in\{1,-1\}`$ preserves this coprimality. It follows from [the action of the place attached to an integer](grh_gal_of_place_place_of_int_zeta.md) on $`\zeta`$ that $`\sigma_u(\zeta)=\zeta^{e q}`$. The equality holds in $`\mathcal O_E`$ by injectivity of its inclusion into $`E`$, and negative powers are defined by the inverse of the root of unity, which is itself integral. In the identity case $`c(\zeta)=\zeta`$, and in the conjugation case [complex conjugation gives](grh_star_zeta.md) $`c(\zeta)=\zeta^{-1}`$. Thus $`c(\zeta)^q=\sigma_u(\zeta)`$ in both cases, so $`F(\zeta)=G(\zeta)`$ is exactly the asserted equality at $`\zeta`$.

Since $`2\mid N_0`$ and $`N_0\mid N_1`$, the assumption $`p\nmid N_1`$ implies $`p\ne2`$. Let $`\psi=\varphi\circ c\circ j\colon\mathcal O_K\to R`$ and $`y=\varphi(\sigma_v(b))`$. The equality $`F(b)=G(b)`$ is $`y=\psi(c_0)^q`$. Apply [the Legendre-symbol criterion for iterated Frobenius powers](grh_eq_map_c0_pow_iff.md) with this $`\psi`$, $`n`$, and $`y`$. It gives the equivalent equality

```math
2y-1=\chi_K(p)^n\,\psi(\sqrt{-d}).
```

The automorphism associated to $`v`$ fixes $`K`$, so it fixes $`b`$ and $`2y-1=2\varphi(b)-1=\varphi(\sqrt{-d})`$. The map $`c`$ sends $`\sqrt{-d}`$ to $`e\sqrt{-d}`$. Indeed this is immediate for the identity, and for conjugation [complex conjugation](grh_star_c0_in_e.md) of $`c_0`$ in $`E`$ sends $`b`$ to $`1-b`$, hence sends $`2b-1`$ to its negative. Therefore $`\psi(\sqrt{-d})=e\varphi(\sqrt{-d})`$. Substituting gives exactly $`\chi_K(p)^n e\,\varphi(\sqrt{-d})=\varphi(\sqrt{-d})`$, with the two sides interchanged. The two generator equivalences together prove both directions.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L46-L56)

```lean
/-- Let p ∤ N₁ be prime, φ : 𝓞_E → R, char R = p, (c, e) = (identity, 1) or (conjugation, −1). Then
φ(σ_v x) = φ(cx)^{pⁿ} for all x iff φ(σ_v ζ) = φ(σ_u ζ), u the place named by epⁿ, and (p/d)ⁿ e
φ(√−d) = φ(√−d). -/
lemma frob_ext : (∀ x, φ (galOfPlaceInt v x) = φ (c x) ^ p ^ n) ↔ φ (galOfPlaceInt v
  (P.zetaInt s)) = φ (galOfPlaceInt (P.placeOfInt s (e * p ^ n)) (P.zetaInt s)) ∧ chiK P.d p ^ n *
  e * φ (P.sqrtNegDInE s) = φ (P.sqrtNegDInE s) := .trans ⟨fun e ↦ And.intro (e (zetaInt ..))
  (e (c₀InE ..)), fun _ x ↦ by induction (adjoin_eq_adjoin_union ℤ _ _
  (different_eq_span_and_adjoin_c₀ _).2).le ((relDifferent_spec isPrimitiveRoot_zetaInt).2.2.ge
  (x := x) ⟨⟩) using adjoin_induction <;> simp_all [← iterateFrobenius_def]; lia⟩ (by
  erw [← map_pow,
    eq_map_c₀_pow_iff (h <| · ▸ by grind [Parameters] : p ≠ 2) (φ.comp (c.toRingHom.comp _))]
  congrm _ = φ ?_ ∧ ?_ <;> cases he <;> simp [*, RingOfIntegers.ext_iff,
    (isCoprime_N₀_of_not_dvd h).pow_left, galOfPlace_placeOfInt_zeta, IsCoprime.neg_left,
    star_c₀InE, galOfPlaceInt.eq_1 v, sqrtNegDInE] <;> norm_cast <;> grind)
```

---
type: lemma
title: "Characterization of powers of the Frobenius element"
status: draft
source:
  kind: note
depends_on: [grh_is_primitive_root_zeta_int, grh_frob_ext, grh_gal_of_place_zeta, grh_place_of_int_pow]
uses_definitions: [grh_gal_of_place_int, grh_frob_elem, grh_parameters_2, grh_zeta_int, grh_parameters_place_class, grh_gal_of_place, grh_place_of_int, grh_place_mul_equiv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.frob_iff_eq_frobElem_pow"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "59-69"
  statement_hash: "fc8b74edf830"
  proof_hash: "acb50cab5f71"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, where $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$, put $`N=N_1(s)=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, where the natural-number logarithm $`\lfloor\log_3 s\rfloor`$ is zero at $`s=0`$ and equals the floor of $`\log_3 s`$ for $`s\ge 1`$. Let $`K=\mathbb Q(\sqrt{-d})`$, let $`E=E(s)`$ be the $`N`$th cyclotomic extension of $`K`$ with its [chosen primitive root](../definitions/grh_zeta_int.md) $`\zeta`$, and write $`\mathcal O_E`$ for its ring of integers. Write $`\Phi`$ for the group of infinite places of $`E`$ identified with $`\mathrm{Gal}(E/K)`$ by the [isomorphism](../definitions/grh_gal_of_place.md) $`v\mapsto\sigma_v`$. For $`v\in\Phi`$, let $`\sigma_v`$ [↗](../definitions/grh_gal_of_place_int.md) also denote the induced automorphism of $`\mathcal O_E`$. For an integer $`m`$, let $`\mathrm{cyc}^{-1}(m)`$ [↗](../definitions/grh_place_of_int.md) denote the place corresponding under the cyclotomic character to $`m\bmod N`$ when that class is a unit, and the identity place otherwise. Put $`\chi=\left(\frac{p}{d}\right)`$ and let $`\mathrm{Frob}_p=(\mathrm{cyc}^{-1}(\chi p),\chi)\in\Phi\times\mathbb Z`$ be the [Frobenius pair](../definitions/grh_frob_elem.md), with componentwise multiplication.

For every prime $`p\in\mathbb N`$, every commutative ring $`R`$ of characteristic $`p`$, every $`v\in\Phi`$, every unital ring homomorphism $`\varphi\colon\mathcal O_E\to R`$, every $`n\in\mathbb N`$, every ring automorphism $`c`$ of $`\mathcal O_E`$, and every $`e\in\mathbb Z`$, assume either $`(c,e)=(\mathrm{id},1)`$ or $`(c,e)=(\text{complex conjugation},-1)`$. Assume $`p\nmid Nd`$. If $`R`$ is an integral domain, then
```math
\bigl(\forall x\in\mathcal O_E,\quad \varphi(\sigma_v(x))=\varphi(c(x))^{p^n}\bigr)
\quad\Longleftrightarrow\quad
(v,e)=\mathrm{Frob}_p^n.
```

## Proof

The hypothesis $`p\nmid Nd`$ gives $`p\nmid N`$ and $`p\nmid d`$. Since $`2\mid N_0`$ and $`N_0\mid N`$, we also have $`p\ne 2`$. By the values of $`\chi_K`$ at a prime, $`\chi\in\{1,-1\}`$ because $`p`$ and $`d`$ are distinct primes. Write $`\sqrt{-d}\in\mathcal O_E`$ for the image of the element $`\sqrt{-d}\in\mathcal O_K`$ and regard $`\zeta`$ as an element of $`\mathcal O_E`$. Put $`u=\mathrm{cyc}^{-1}(e p^n)`$.

By [the two-generator criterion for Frobenius compatibility](grh_frob_ext.md), applied with $`p\nmid N`$ and the assumed relation between $`c`$ and $`e`$, the equality for every $`x\in\mathcal O_E`$ is equivalent to the conjunction of
```math
\varphi(\sigma_v(\zeta))=\varphi(\sigma_{u}(\zeta))
\qquad\text{and}\qquad
\chi^n e\,\varphi(\sqrt{-d})=\varphi(\sqrt{-d}),
```
where the integer coefficient on the right-hand test is interpreted in $`R`$.

The element $`\varphi(\zeta)`$ is a primitive $`N`$th root of unity. Indeed, [primitivity](grh_is_primitive_root_zeta_int.md) of $`\zeta`$ in $`\mathcal O_E`$ shows that $`\zeta`$ is a root of the $`N`$th cyclotomic polynomial. Since $`p\nmid N`$, the image of $`N`$ in $`R`$ is nonzero. Base change of cyclotomic polynomials shows that $`\varphi(\zeta)`$ is a root of the $`N`$th cyclotomic polynomial $`\Phi_N`$ over $`R`$. Passing to the fraction field $`F=\mathrm{Frac}(R)`$ of the integral domain $`R`$, we have $`X^N-1=\prod_{m\mid N}\Phi_m(X)`$ in $`F[X]`$. Since $`p\nmid N`$, the image of $`N`$ in $`F`$ is nonzero, so the formal derivative $`NX^{N-1}`$ of $`X^N-1`$ has only $`0`$ as a root and is therefore coprime to $`X^N-1`$ in $`F[X]`$. Hence $`X^N-1`$ is separable over $`F`$, and the factors $`\Phi_m`$ for $`m\mid N`$ have pairwise disjoint root sets in $`F`$ (and in any extension of $`F`$). Because $`\Phi_N\mid X^N-1`$, we have $`\varphi(\zeta)^N=1`$, so the multiplicative order of $`\varphi(\zeta)`$ in $`F^\times`$ divides $`N`$. If its order were a proper divisor $`m< N`$ of $`N`$, then $`\varphi(\zeta)`$ would also be a root of $`X^m-1=\prod_{j\mid m}\Phi_j(X)`$, hence a root of $`\Phi_j`$ for some $`j\mid m`$ (so $`j< N`$), contradicting the disjointness of the root sets of $`\Phi_j`$ and $`\Phi_N`$. Therefore $`\varphi(\zeta)`$ is a primitive $`N`$th root of unity in $`R`$. By [the action](grh_gal_of_place_zeta.md) of $`\sigma_v`$ on $`\zeta`$, the two sides of the first test are powers of $`\varphi(\zeta)`$ with exponents given by the least nonnegative representatives of the cyclotomic classes of $`v`$ and $`u`$. A primitive $`N`$th root has distinct powers for exponents in $`\{0,\ldots,N-1\}`$. The two powers therefore agree exactly when the classes agree, which by the [cyclotomic isomorphism](../definitions/grh_place_mul_equiv.md) $`\mathrm{cyc}`$ is equivalent to $`v=u`$.

By the square of the image of $`i\sqrt d`$, applied to the composite from $`\mathcal O_K`$ to $`\mathcal O_E`$ and then to $`R`$, we have $`\varphi(\sqrt{-d})^2=-d`$ in $`R`$. This is nonzero because $`R`$ has characteristic $`p`$ and $`p\nmid d`$. Hence $`\varphi(\sqrt{-d})\ne 0`$, and cancellation in the domain $`R`$ turns the second test into $`\chi^n e=1`$ in $`R`$. Both $`\chi^n`$ and $`e`$ are signs. The signs have distinct images in $`R`$ because $`p\ne 2`$, so the last equality holds exactly when $`e=\chi^n`$ in $`\mathbb Z`$.

The two tests together are thus equivalent to $`e=\chi^n`$ and $`v=\mathrm{cyc}^{-1}(\chi^n p^n)`$. By [compatibility](grh_place_of_int_pow.md) of $`\mathrm{cyc}^{-1}`$ with natural powers and the integer power identity $`(\chi p)^n=\chi^n p^n`$, we have
```math
\mathrm{Frob}_p^n=(\mathrm{cyc}^{-1}(\chi p)^{n},\chi^n)=(\mathrm{cyc}^{-1}(\chi^n p^n),\chi^n).
```
These are exactly the two component equalities in $`(v,e)=\mathrm{Frob}_p^n`$. The identities also apply at $`n=0`$, when both components of $`\mathrm{Frob}_p^0`$ are identities.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L59-L69)

```lean
lemma frob_iff_eq_frobElem_pow [IsDomain R] : (∀ x, φ (galOfPlaceInt v x) = φ (c x) ^ p ^ n) ↔
  (v, e) = P.frobElem s p ^ n := by
  rw [hp.1.dvd_mul, not_or] at hc
  rcases of_not_dvd R hc.1, chiK_cases P.d p, (hc.1 <| · ▸ by grind [Parameters] : p ≠ 2),
    em (Even n)
  simp [val_lt, (val_injective _).eq_iff, Units.val_inj, (isRoot_cyclotomic_iff.1 (map_cyclotomic _
    φ ▸ (isPrimitiveRoot_zetaInt.isRoot_cyclotomic one_le).map)).injOn_pow.eq_iff,
    frob_ext hc.1 φ n he, (Subtype.ext (galOfPlace_zeta _) : galOfPlaceInt _ (zetaInt ..) =
    zetaInt .. ^ _), mul_left_eq_self₀, placeClass, mul_pow]
  erw [← sq_eq_zero_iff, map_sqrtNegDInt_sq (.comp ..)]
  casesm* _ ∨ _, _ ∧ _ <;> simp_all [_root_.neg_one_eq_one_iff, ringChar.eq, ringChar.spec]
```

---
type: lemma
title: "Conjugation of the induced prime by an odd power of the class of an inert prime’s negative"
status: draft
source:
  kind: note
depends_on: [grh_place_of_int_pow, grh_p_mem_induced_place, grh_induced_place_mul, grh_chi_k_eq_one_of_dvd, grh_frob_iff_eq_frob_elem_pow]
uses_definitions: [grh_data_place_of_int, grh_chi_k_2, grh_frob_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.inducedPlace_neg_pow_mul_of_odd"
  module: "New.Columns.JetExponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/JetExponentBound.lean"
  lines: "51-53"
  statement_hash: "5051b3cc1b1a"
  proof_hash: "82994b0a4b39"
---

## Statement

Let $`P`$ be a parameter record and $`D'\in\mathrm{Data}(P)`$ be admissible data. Let $`e,p\in\mathbb N`$, assume $`p`$ is prime, and fix a ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$ as the chosen $`p`$-adic place of $`\mathbb C`$. Let $`d`$ be the prime of $`P`$, $`s`$ the exponent of $`D'`$, $`N_1=N_1(s)`$, and $`E=K(\zeta_{N_1})`$ the field of $`D'`$, where $`K=\mathbb Q(\sqrt{-d})`$ and $`\zeta_{N_1}`$ is a primitive $`N_1`$-th root of unity. Let $`\Phi`$ be the group of infinite places of $`E`$, identified with $`\mathrm{Gal}(E/K)`$ and with $`(\mathbb Z/N_1\mathbb Z)^\times`$. For $`a\in\mathbb Z`$, let $`\sigma_a`$ be the [place attached](../definitions/grh_data_place_of_int.md) to $`a`$, the place corresponding to the residue class of $`a`$ if that class is a unit, and the identity place otherwise. For $`\tau\in\Phi`$, let $`\mathfrak P_\tau`$ be the finite prime of $`E`$ induced by $`\iota_p\circ\varphi_\tau`$, where $`\varphi_\tau\colon E\to\mathbb C`$ is the chosen embedding over $`K`$ for $`\tau`$. Write $`\overline w`$ for the pullback of a finite prime $`w`$ by complex conjugation on $`\mathcal O_E`$.

If $`\chi_K(p)=-1`$, where $`\chi_K(p)=\bigl(\frac{p}{d}\bigr)`$ is the quadratic character modulo $`d`$, and $`e`$ is odd, then for every $`\tau\in\Phi`$,

```math
\mathfrak P_{\sigma_{-(p^e)}\tau}=\overline{\mathfrak P_\tau},
```

where $`-(p^e)`$ is computed in $`\mathbb Z`$.

## Proof

Fix $`\tau\in\Phi`$. Since [the induced prime ideal contains](grh_p_mem_induced_place.md) $`p`$, the image of $`p`$ in $`\mathcal O_E`$ belongs to $`\mathfrak P_\tau`$. Write $`w=\mathfrak P_\tau`$ and let $`q\colon\mathcal O_E\to\mathcal O_E/w`$ be reduction. The quotient is an integral domain because $`w`$ is prime, and it has characteristic $`p`$ because $`p\in w`$ and $`p`$ is prime. Since $`\chi_K(p)=-1`$ and $`\chi_K(d)=0`$, the primes $`p`$ and $`d`$ are distinct. Also $`p\nmid N_1`$, since [the quadratic character is one at every prime divisor](grh_chi_k_eq_one_of_dvd.md) of $`N_1`$. Thus $`p\nmid N_1d`$.

Let $`c`$ denote complex conjugation on $`\mathcal O_E`$ and put $`u=\sigma_{-p}^{e}`$. The [Frobenius pair](../definitions/grh_frob_elem.md) at $`p`$ is $`(\sigma_{-p},-1)`$, so its $`e`$-th power is $`(u,-1)`$ by oddness. Apply the [characterization of powers of the Frobenius element](grh_frob_iff_eq_frob_elem_pow.md) to $`q`$, the pair $`(c,-1)`$, and the exponent $`e`$. Writing $`g_u`$ for the automorphism attached to $`u`$, we obtain

```math
q(g_u(x))=q(c(x))^{p^e}\qquad(x\in\mathcal O_E).
```

Since $`p^e>0`$ and the quotient is a domain, the right side vanishes exactly when $`c(x)\in w`$. Thus $`g_u(x)\in w`$ exactly when $`c(x)\in w`$, giving $`u\cdot w=\overline w`$ by equality of the two inverse images.

Since $`e`$ is odd, $`(-p)^e=-(p^e)`$ in $`\mathbb Z`$. Since [the infinite place attached to an integer respects natural powers](grh_place_of_int_pow.md), we therefore have

```math
\sigma_{-(p^e)}=\sigma_{(-p)^e}=\sigma_{-p}^e.
```

Set $`v=\sigma_{-(p^e)}`$. Then $`v=u`$, so $`v\cdot \mathfrak P_\tau=\overline{\mathfrak P_\tau}`$. The group $`\Phi`$ is commutative, and the [equivariance of the induced finite place under multiplication of infinite places](grh_induced_place_mul.md) gives $`\mathfrak P_{\tau v}=v\cdot \mathfrak P_\tau`$. Hence

```math
\mathfrak P_{\sigma_{-(p^e)}\tau}=\mathfrak P_{v\tau}=\mathfrak P_{\tau v}=v\cdot \mathfrak P_\tau=\overline{\mathfrak P_\tau}.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/JetExponentBound.lean#L51-L53)

```lean
/-- If p is inert in K and e is odd, the place (−p^e)σ induces the conjugate of the prime that σ
induces. -/
lemma Data.inducedPlace_neg_pow_mul_of_odd (h : chiK P.d p = -1) (he : Odd e) σ :
    D'.inducedPlace (D'.placeOfInt (-p ^ e) * σ) =
  star (inducedPlace σ) := by grind [mul_comm, placeOfInt_pow, he.neg_pow (p : ℤ)]
```

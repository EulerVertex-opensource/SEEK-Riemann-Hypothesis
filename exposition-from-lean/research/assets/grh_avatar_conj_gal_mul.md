---
type: lemma
title: "Cyclotomic product of an ℓ-adic avatar and its complex conjugate"
status: draft
source:
  kind: note
depends_on: [grh_dense_of_most_frobenii, grh_eventually_most_frobenii, grh_upsilon_at_unif_mul_star, grh_avatar_frob, grh_char_unramified_at_to_algebraic, grh_eventually_not_mem_star_not_mem, grh_char_unramified_at]
uses_definitions: [grh_conj_gal_2, grh_has_weight_to_algebraic, grh_at_unif, grh_parameters_2, grh_data_2, grh_data_e, grh_aut_char, grh_has_weight, grh_frobenius_datum, grh_most_frobenii, grh_cyc_char, grh_avatar, grh_cyc_inv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "avatar_conjGal_mul"
  module: "New.Selmer.LevelPlacesChosen"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/LevelPlacesChosen.lean"
  lines: "64-73"
  statement_hash: "ad571f5c733b"
  proof_hash: "09bf2128918b"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Let $`E=E(P,s)`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$, where $`s`$ is the exponent of $`D`$, with its prescribed CM type and its fixed embedding into $`\Omega=\overline{\mathbb Q}`$ through $`\mathbb Q(\mu_{N_1(s)d})`$, where $`N_1(s)`$ is the cyclotomic order and $`d`$ the prime of $`P`$. Let $`c`$ be the fixed complex conjugation on $`\Omega`$. Fix a prime $`\ell\in\mathbb N`$ and a ring isomorphism $`\iota_\ell:\mathbb C\simeq\overline{\mathbb Q}_\ell`$.

Let $`a\in\widehat{[U(1)]}`$ be an [automorphic character](../definitions/grh_aut_char.md) of $`E`$, that is, a continuous circle-valued character of the norm-one adeles, trivial on the diagonally embedded norm-one elements of $`E^\times`$. Let $`e`$ be an integer-valued function on the infinite places of $`E`$, and let $`\psi_w`$ be a complex multiplicative character of the residue field at each finite place $`w`$. Assume that $`a`$ [has weight](../definitions/grh_has_weight.md) $`e`$ and tame part $`\psi`$. This means that $`\{w:\psi_w\ne1\}`$ is finite and that for every norm-one adele $`u`$ with integral finite part,

```math
a(u)=\left(\prod_{v\mid\infty}u_v^{e(v)}\right)\prod_{w\nmid\infty}\psi_w(u_f\bmod w).
```

The second product is taken over the finite support of the nontrivial residue characters. For $`k,j\in\mathbb Z`$, let $`\theta=a^{\mathrm{alg}}_{k,j}`$ be the [associated algebraic Hecke character](../definitions/grh_has_weight_to_algebraic.md). Its finite idele character is the finite restriction of $`\mathrm{bc}(a)\upsilon^{-k}`$ multiplied by the finite idele modulus to the power $`(2j-k)/2`$, where $`\mathrm{bc}(a)(x)=a(x/\bar x)`$ and $`\upsilon`$ is the splitting character from the prescribed Weil data. Its infinity type is $`j+e(v)-k`$ at the chosen embedding $`\Phi_v`$ and $`j-e(v)`$ at the conjugate embedding. Let $`\mu`$ be the $`\ell`$-adic avatar of $`\theta`$ and let $`\chi_\ell`$ be the $`\ell`$-adic cyclotomic character on $`\mathrm{Gal}(\Omega/E)`$, viewed in $`\overline{\mathbb Q}_\ell^\times`$ via the canonical map from $`\mathbb Z_\ell^\times`$. Then for every $`g\in\mathrm{Gal}(\Omega/E)`$,

```math
\mu(cgc)\,\mu(g)=\chi_\ell(g)^{2j-k}.
```

## Proof

Put $`m=2j-k`$ and $`S=\{w:\psi_w\ne1\}`$. By the weight hypothesis $`S`$ is finite. Since $`\ell`$ is prime, it is nonzero. By [cofinite avoidance of a finite set, its conjugates, and places above a nonzero natural number](grh_eventually_not_mem_star_not_mem.md), for all but finitely many finite places $`w`$ we have $`w,\bar w\notin S`$ and $`\ell\notin w`$. These conditions also imply $`\ell\notin\bar w`$, since conjugation fixes the rational integer $`\ell`$ and membership in a conjugate finite-place ideal is membership after conjugation in $`w`$. By [the unramifiedness of the associated algebraic Hecke character](grh_char_unramified_at_to_algebraic.md), the finite idele character $`\theta_f`$ is trivial on local units at both $`w`$ and $`\bar w`$. For the application at $`\bar w`$, use $`\overline{\bar w}=w`$.

Take a [Frobenius datum](../definitions/grh_frobenius_datum.md) $`(w,A,g)\in\mathsf{Frob}(E)`$ at such a place $`w`$. Write $`A`$ for its valuation subring above $`w`$ and $`g`$ for its geometric Frobenius, so that $`g^{-1}`$ is an arithmetic Frobenius at $`A`$ with residue order $`q_w`$. Since the conjugate of a valuation subring lies over the conjugate finite place, the conjugate valuation subring lies above $`\bar w`$. Conjugating by $`c`$ transports Frobenius elements to the conjugate place, so $`cg^{-1}c=(cgc)^{-1}`$ is an arithmetic Frobenius there with the same residue order, since $`q_{\bar w}=q_w`$ because complex conjugation preserves the norm of a finite place. We can therefore apply [the value of the avatar at geometric Frobenius away](grh_avatar_frob.md) from $`\ell`$ at both places. With $`\varpi_u`$ the chosen uniformizer at $`u`$ and $`x_u=[\varpi_u]_u`$ the finite idele with component $`\varpi_u`$ at $`u`$ and $`1`$ elsewhere, the coefficient in that theorem is $`\theta_f(x_u)`$ because the exceptional set in the Hecke coefficient is empty. Thus, taking values in $`\overline{\mathbb Q}_\ell`$,

```math
\mu(g)=\iota_\ell(\theta_f(x_w)),\qquad
\mu(cgc)=\iota_\ell(\theta_f(x_{\bar w})).
```

For $`u=w,\bar w`$ write $`B_u=\mathrm{bc}(a)(\varpi_u)`$ and $`U_u=\upsilon(\varpi_u)`$ for the [values at the chosen uniformizer](../definitions/grh_at_unif.md). In the definition of $`a^{\mathrm{alg}}_{k,j}`$, the sum of the two infinity exponents over each infinite place is $`m`$. Applying the formula for the associated algebraic Hecke character at a local idele with this sum and using the valuation of the chosen uniformizer, whose multiplicative valuation has logarithm $`-1`$, gives

```math
\theta_f(x_u)=B_u\,U_u^{-k}(\sqrt{q_u})^{-m}.
```

The square root is the positive real square root viewed in $`\mathbb C`$. Since conjugation preserves local valuations, the image $`\bar\varpi_w\in E_{\bar w}^\times`$ of $`\varpi_w`$ under the induced isomorphism $`E_w\xrightarrow{\sim}E_{\bar w}`$ has the same multiplicative valuation $`\exp(-1)`$ as $`\varpi_{\bar w}`$, so $`\varpi_{\bar w}/\bar\varpi_w\in E_{\bar w}^\times`$ has valuation $`1`$. Because $`\psi_{\bar w}=\psi_{\overline{\bar w}}=1`$ (using $`\overline{\bar w}=w`$), [unramifiedness of base change when both conjugate residue characters are trivial](grh_char_unramified_at.md) applies at $`\bar w`$ and yields $`\mathrm{bc}(a)_f([\varpi_{\bar w}/\bar\varpi_w]_{\bar w})=1`$ for the finite part $`\mathrm{bc}(a)_f`$ of $`\mathrm{bc}(a)`$. Writing $`\overline{x_w}=[\bar\varpi_w]_{\bar w}`$, it follows that $`B_{\bar w}=\mathrm{bc}(a)_f(x_{\bar w})=\mathrm{bc}(a)_f(\overline{x_w})`$ (this holds equally when $`\bar w=w`$). Moreover, for the full idele $`\tilde x_w=(1,x_w)\in\mathbb A_E^\times`$, its conjugate is $`\overline{\tilde x_w}=(1,\overline{x_w})`$ and $`\overline{\tilde x_w}/\overline{\overline{\tilde x_w}}=\overline{\tilde x_w}/\tilde x_w=(\tilde x_w/\overline{\tilde x_w})^{-1}`$, so $`\mathrm{bc}(a)_f(\overline{x_w})=a(\overline{\tilde x_w}/\tilde x_w)=a(\tilde x_w/\overline{\tilde x_w})^{-1}=B_w^{-1}`$. Hence $`B_{\bar w}=B_w^{-1}`$. The [reciprocity of splitting-character values at conjugate places](grh_upsilon_at_unif_mul_star.md) gives $`U_wU_{\bar w}=1`$. All these character values are nonzero. Combining the two local formulas and using $`q_{\bar w}=q_w`$ yields

```math
\theta_f(x_{\bar w})\theta_f(x_w)=(\sqrt{q_w})^{-2m}=q_w^{-m}.
```

The ring isomorphism $`\iota_\ell`$ fixes the natural-number cast of $`q_w`$ and preserves integer powers of nonzero elements. Hence the product of the two avatar values is $`q_w^{-m}`$ in $`\overline{\mathbb Q}_\ell`$. Because $`A`$ lies over $`w`$ and $`\ell\notin w`$, the image of $`\ell`$ in $`A/\mathfrak m_A`$ is nonzero. Fix $`r\ge 1`$ and put $`N=\ell^r`$. Every $`N`$-th root of unity in $`\Omega`$ has valuation $`1`$ and hence belongs to $`A^\times`$. Reducing the factorization of $`X^N-1`$ into linear factors over $`A`$ shows that these roots have distinct reductions: the reduced polynomial has no repeated root because its derivative is $`NX^{N-1}`$, with $`N`$ nonzero in the residue field. For each such root $`\zeta`$, the arithmetic Frobenius congruence gives $`g^{-1}(\zeta)\equiv\zeta^{q_w}\pmod{\mathfrak m_A}`$. Both sides are $`N`$-th roots of unity, so $`g^{-1}(\zeta)=\zeta^{q_w}`$. Taking a primitive $`N`$-th root gives $`\chi_\ell(g^{-1})\equiv q_w\pmod{\ell^r}`$ by [the definition of the cyclotomic character](../definitions/grh_cyc_char.md). Since this holds for every $`r\ge 1`$, we have $`\chi_\ell(g)^{-1}=\chi_\ell(g^{-1})=q_w`$ in $`\mathbb Z_\ell^\times`$, and hence in $`\overline{\mathbb Q}_\ell`$. Thus $`q_w^{-m}=\chi_\ell(g)^m`$. This proves the desired identity on the geometric Frobenius elements of the data satisfying the stated cofinite conditions.

Since [cofinite conditions on the place hold along the filter of most Frobenii](grh_eventually_most_frobenii.md), the identity consequently holds eventually along the [filter](../definitions/grh_most_frobenii.md) $`\mathcal F_E`$ on Frobenius data. Since [a property holding for most geometric Frobenius elements holds on a dense set](grh_dense_of_most_frobenii.md), its equality locus is dense in $`\mathrm{Gal}(\Omega/E)`$. It is also closed. Indeed, the $`\ell`$-adic [avatar](../definitions/grh_avatar.md) is continuous, conjugation is continuous as the restriction of conjugation in $`\mathrm{Gal}(\Omega/\mathbb Q)`$, and each reduction of the cyclotomic character modulo $`\ell^r`$ is locally constant because it is determined by the action on a primitive $`\ell^r`$-th root of unity. Multiplication and fixed integer powers are continuous on the unit group, and the equality of their values can be tested in the Hausdorff field $`\overline{\mathbb Q}_\ell`$. The closed equality locus contains its dense closure and therefore equals the whole Galois group. Equality in the field gives equality in its unit group.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/LevelPlacesChosen.lean#L64-L73)

```lean
/-- The ℓ-adic avatar μ of the algebraic character bc(a)·υ^{−k}·|·|^{j−k/2} satisfies μ(g^c)
μ(g) = cyc(g)^{2j−k} for all g. -/
lemma avatar_conjGal_mul : ∀ g, let μ := (h.toAlgebraic k j).avatar
  μ (conjGal g) * μ g = cycCharIn _ Ω ℓ g ^ (2 * j - k) := (dense_of_mostFrobenii
  (eventually_mostFrobenii (eventually_notMem_star_notMem ℓ h.1.toFinset) fun x _ ↦ by
  obtain _ := upsilon_atUnif_mul_star (star x.w), x.isFrob, x.isFrob.conjPlace_conjGal,
    @h.atUnif_star
  simp_all [← val_inj, avatar_frob _ x.isPlaceOver, avatar_frob _ x.isPlaceOver.conjPlace_star,
    charUnramifiedAt_toAlgebraic, congr(ψ $(star_star x.w) = 1)]
  simp [toAlgebraic, HeckeChar.atUnif, heckeCoeff] at *
  simp [*, field, sq, ← mul_zpow, ← map_mul, ← Complex.ofReal_mul, ← cycInv_eq_of_isFrob,
    cycInv])).induction (fun _ ↦ id) (by apply isClosed_eq <;> fun_prop)
```

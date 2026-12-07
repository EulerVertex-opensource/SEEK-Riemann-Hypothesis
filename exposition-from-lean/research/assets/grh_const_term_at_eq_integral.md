---
type: lemma
title: "The contribution of a rational vector to the constant term along an isotropic line"
status: draft
source:
  kind: note
depends_on: [lib_adele_ring_self_dual, grh_average_quot_measure_eq_quot_mean, grh_gram_at_point_eq_map, grh_gap_source_term_radical_elt, grh_gap_is_dual_family_rat_matrices, grh_exists_has_fund_domain_to_adele]
uses_definitions: [grh_const_term_at, grh_line_radical, grh_radical_measure, grh_is_dual_family_2, grh_std_add_char, grh_to_adele_2, grh_weil_data, grh_std_form_2, grh_splitting, grh_aut_char, grh_theta_term, grh_subgroup_qms, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "constTermAt_eq_integral"
  module: "Lib.SiegelWeil.Tower.ConstantTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Tower/ConstantTerm.lean"
  lines: "31-36"
  statement_hash: "aef70047a91b"
  proof_hash: "bfe686d092f0"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, equipped with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n',r`$ be finite index sets, with sign functions $`s:n\to\{\pm1\}`$, $`s':n'\to\{\pm1\}`$, and $`t:r\to\{\pm1\}`$. Let $`W,W',V`$ be the corresponding framed Hermitian spaces over $`E`$. Such a space $`S`$ has a rational Gram matrix $`J_S`$ and an invertible adelic frame $`P_S`$ satisfying $`P_S^*\iota(J_S)P_S=J_{s_S,\mathbb A}`$, where $`\iota:E\to\mathbb A_E`$ is the [diagonal embedding](../definitions/grh_to_adele_2.md), applied entrywise to matrices. The [standard form](../definitions/grh_std_form_2.md) $`J_{s_S,\mathbb A}`$ is diagonal with signs $`s_S`$ at every infinite place and is the identity at the finite places.

Let $`A`$ be a [splitting](../definitions/grh_splitting.md) of $`W'`$ over $`W`$ with singleton splitting index, and let $`a,b\in\widehat{[U(1)]}`$ be [continuous circle-valued characters of the norm-one adeles that are trivial on rational points](../definitions/grh_aut_char.md). For every $`x\in\mathrm{Mat}_{r\times 1}(E)`$ and $`f\in\mathcal S(\mathrm{Hom}(W',V))`$, with $`\mathcal S`$ denoting the Banach Weil model of the indicated framed Hom space, one has

```math
\mathrm{CT}_A(x,f)=\int_{\mathrm{Mat}_{n\times1}(\mathbb A_E)\times\mathrm{Mat}_{1\times1}(\mathbb A_E)}
\theta^{A}_{a,b}\bigl(x;\mathsf n_A(q),1\bigr)\,d\nu^{\mathrm{rad}}_n(q).
```

Here $`\theta^A_{a,b}`$ is the [theta kernel term](../definitions/grh_theta_term.md) for the splitting $`A`$, the target $`V`$, the characters $`a,b`$ and the fixed vector $`f`$, and $`1`$ is the identity in the adelic unitary group for $`V`$. For $`q=(y,z)`$, the [radical element](../definitions/grh_line_radical.md) $`\mathsf n_A(q)=\mathsf n_A(y,z)`$ is the unipotent radical element of the stabilizer of the isotropic frame at the standard coordinates $`(P_W^{-1}y,\iota(2)z)`$. The measure $`\nu^{\mathrm{rad}}_n`$ is the [product measure for the constant term](../definitions/grh_radical_measure.md), the product of the ambient [cutoff-weighted measures](../definitions/grh_subgroup_qms.md) associated with the diagonally embedded rational column matrices and rational $`1\times1`$ matrices, respectively. Each has total mass one. The left side, the [constant-term contribution](../definitions/grh_const_term_at.md) $`\mathrm{CT}_A(x,f)`$, is zero if $`x^*J_Vx\ne0`$ and otherwise is the mean of $`\theta^A_{1,1}(x;\mathsf n_A(y,0),1)`$ in the column coordinate against its cutoff-weighted measure. The integral uses the Bochner convention that a nonintegrable integrand has integral zero.

## Proof

Write $`\mu_1`$ and $`\mu_2`$ for the column and scalar measures in $`\nu^{\mathrm{rad}}_n`$. Put $`u=P_V^{-1}\iota(x)`$, $`M=x^*J_Vx`$, and $`\varepsilon_V=J_{t,\mathbb A}`$. Let $`H=f[u]_{A,V}`$ be the mixed-model term along the source splitting, in $`\mathcal S(\mathrm{Hom}(W,V))`$, and let $`\theta`$ be the theta functional on this latter model. For an adelic column $`y`$, set

```math
F(y)=\theta\!\left(\varrho\!\left(\mathrm{vec}\bigl(u(P_W^{-1}y)^*J_{s,\mathbb A}\bigr)\right)H\right).
```

By the definition of the theta term, the theta term in the integral is obtained by applying $`\theta`$ to the source term of the transformed datum. Apply [the formula for the source term of a radical translate](grh_gap_source_term_radical_elt.md) with column parameter $`P_W^{-1}y`$ and central parameter $`\iota(2)z`$. The resulting source term is the translate used in $`F(y)`$ multiplied by the scalar

```math
\psi_E\!\left(\iota(2^{-1})\mathrm{tr}\bigl((\iota(2)z)(u^*\varepsilon_Vu)\bigr)\right).
```

The functional $`\theta`$ is complex-linear. By [the adelic Gram matrix in standard coordinates](grh_gram_at_point_eq_map.md), $`u^*\varepsilon_Vu=\iota(M)`$. The trace of a $`1\times1`$ matrix is its sole entry. Since $`\iota`$ is a ring homomorphism and $`2\ne0`$ in the number field $`E`$, the factors $`\iota(2^{-1})`$ and $`\iota(2)`$ cancel. Commutativity of adelic scalar multiplication gives the character

```math
\chi_M(z)=\psi_E\bigl(\mathrm{tr}(\iota(M)z)\bigr).
```

Here $`\psi_E`$ is the [standard additive character](../definitions/grh_std_add_char.md). Thus the integrand is $`F(y)\chi_M(z)`$. The same radical-action identity with trivial characters and $`z=0`$ gives $`F(y)`$ as the integrand in the isotropic branch of $`\mathrm{CT}_A`$, since an additive character takes the value $`1`$ at zero. Since $`E`$ is totally complex with the chosen embeddings, it has a measurable [volume-one adelic fundamental domain](grh_exists_has_fund_domain_to_adele.md). Taking finite products over the matrix entries gives, for each of the two rational matrix lattices $`L`$ (in $`\mathrm{Mat}_{n\times 1}(\mathbb A_E)`$ and $`\mathrm{Mat}_{1\times 1}(\mathbb A_E)`$), a measurable fundamental domain $`D`$ of additive Haar volume $`1`$: for every $`x`$ in the ambient matrix space, there is a unique $`\gamma\in L`$ with $`x+\gamma\in D`$. Hence the indicator $`\mathbf 1_D`$ is measurable and satisfies $`\sum_{\gamma\in L}\mathbf 1_D(x+\gamma)=1`$ for every $`x`$, so $`\mathbf 1_D`$ is a measurable cutoff for counting measure on $`L`$. Because a measurable cutoff exists, the density $`\beta`$ chosen in the definition of the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) is itself a measurable cutoff, satisfying $`\sum_{\gamma\in L}\beta(x+\gamma)=1`$ for every $`x`$. Partitioning the ambient matrix space into the countably many disjoint translates $`D+\gamma`$ ($`\gamma\in L`$, as $`L`$ is countable) and applying Tonelli's theorem together with translation invariance of the ambient additive Haar measure $`d\lambda`$ gives total mass $`\int\beta\,d\lambda=\sum_{\gamma\in L}\int_{D+\gamma}\beta(y)\,d\lambda(y)=\int_D\sum_{\gamma\in L}\beta(x+\gamma)\,d\lambda(x)=\lambda(D)=1`$. Thus the normalized column mean equals $`\int F\,d\mu_1`$. Unfolding $`\mathrm{CT}_A`$ therefore gives $`\mathbf 1_{\{M=0\}}\int F\,d\mu_1`$.

For the scalar coordinate, the characters $`\psi_E(\mathrm{tr}(\iota(M)\,\cdot\,))`$ form a [dual family](../definitions/grh_is_dual_family_2.md) for the rational matrix lattice ([trace characters form a dual family](grh_gap_is_dual_family_rat_matrices.md)), which identifies $`\chi_M`$ as the continuous periodic character of frequency $`M`$. The scalar lattice is discrete, has compact quotient, and its cutoff-weighted measure has mass one, again because the lattice has covolume one. Hence [the identification of the average of a periodic function with its quotient Haar mean](grh_average_quot_measure_eq_quot_mean.md) identifies $`\int\chi_M\,d\mu_2`$ with the compact quotient mean. At $`M=0`$ the character is identically $`1`$, so its quotient Haar mean is $`1`$. At $`M\ne0`$, the dual-family condition gives a class $`a`$ with $`\chi_M(a)\ne1`$. Translation by $`a`$ leaves the quotient Haar mean unchanged and, by multiplicativity of the character, multiplies it by $`\chi_M(a)`$. Hence the mean is zero.

The two probability measures are $`\sigma`$-finite. For the separated product, the Bochner integral factors by Fubini when the product is integrable, using linearity under multiplication by a complex constant in each integral. If the product is nonintegrable, at least one factor is nonintegrable, since the product of two integrable functions in separate variables is integrable for the product measure. Then both sides of the factorization are zero by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Substituting the two factor integrals gives

```math
\int F(y)\chi_M(z)\,d(\mu_1\otimes\mu_2)(y,z)
=\left(\int F\,d\mu_1\right)\left(\int\chi_M\,d\mu_2\right)
=\mathrm{CT}_A(x,f).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Tower/ConstantTerm.lean#L31-L36)

```lean
lemma constTermAt_eq_integral x f : constTermAt A x f = ∫ q,
  A.thetaTerm V a b f (lineRadical A q) x 1 ∂radicalMeasure := by
  erw [constTermAt, ← mul_boole, ← isDualFamily_ratMatrices.quotMean_eq_ite,
    ← average_quotMeasure_eq_quotMean _ volume (isDualFamily_ratMatrices.1 _), ← integral_prod_mul]
  simp [↓gram_at_point_eq_map, ← mul_assoc, ← map_mul, -coe_units_inv]
  simp [trace, entrywise, mul_comm]
```

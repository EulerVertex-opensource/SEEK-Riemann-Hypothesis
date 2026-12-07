---
type: lemma
title: "Admissible expansion of a finite Weil translate of a shifted vacuum"
status: draft
source:
  kind: note
depends_on: [grh_norm_fin_multiplier_sq, grh_fin_multiplier_ne_zero, grh_omega_vac_elem_sum, grh_fin_heis_op_fin_heis_op, grh_space_omega_u3f1, grh_mul_vec_fin_vec]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_fin_multiplier, grh_integral_away, grh_is_admissible_comb, grh_fin_heis_op, grh_vac_elem, grh_space_omega, grh_std_lattice_psi0, grh_trace_one_adele, grh_formalization_conventions, grh_semichar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isAdmissibleComb_weil_vacElem"
  module: "New.Seesaw.MovedVacuumComb"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/MovedVacuumComb.lean"
  lines: "12-22"
  statement_hash: "b48d758309b1"
  proof_hash: "5281e4ca6ba9"
---

## Statement

Let $`E`$ be a CM number field with a chosen [CM type](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, let $`n`$ be a finite index set, and let $`s\colon n\to\mathbb Z^\times`$ be a vector of signs. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$, given by a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`P`$ such that $`P^*JP`$, with $`J`$ embedded entrywise in the adeles, is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Write $`X=\mathbb A_{E,f}^n`$ and $`L=\widehat{\mathcal O}_E^{\,n}\subseteq X`$ for the standard lattice of integral finite adelic vectors. Write $`\varphi^\circ_V`$ for the [vacuum](../definitions/grh_vac_elem.md) in $`\mathcal S(V)`$, $`\varrho_f(z)`$ for the normalized [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) of $`V`$ at $`z`$, and $`\omega_V`$ for the [Weil representation](../definitions/grh_space_omega.md) of $`V`$.

Let $`q\in\mathbb N`$, $`g\in G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$, $`x\in X`$, $`A\subseteq X`$, $`p`$ be a proposition, $`d\in\mathbb N`$, and $`C,c\in\mathbb C`$. Put $`\Delta=\Delta_f(g)`$, the [finite multiplier](../definitions/grh_fin_multiplier.md) of $`g`$. Let $`\mathbb C^{\mathrm{int},q}`$ be the [subring of complex numbers integral away](../definitions/grh_integral_away.md) from $`q`$, the complex numbers $`a`$ such that $`|\iota(a)|_\ell\le 1`$ for every prime $`\ell`$ coprime to $`q`$ and every ring homomorphism $`\iota\colon\mathbb C\to\mathbb C_\ell`$, where $`\mathbb C_\ell`$ is the field of $`\ell`$-adic complex numbers. Assume

```math
cC=\Delta,\qquad g(x+y)\in A\quad\text{for every }y\in L,\qquad d\,\frac{c}{|\Delta|^2}\in \mathbb C^{\mathrm{int},q},
```

and assume that if $`p`$ holds, then $`|\sigma(c)|\le 1`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$. Then there exists a finitely supported function $`r\colon X\to\mathbb C`$ with $`\mathrm{supp}(r)\subseteq A`$ and $`d\,r(z)\in \mathbb C^{\mathrm{int},q}`$ for every $`z\in X`$, such that

```math
\omega_V(1,g)\varrho_f(x)\varphi^\circ_V=\sum_{z\in\mathrm{supp}(r)} r(z)\,\bigl(C\varrho_f(z)\varphi^\circ_V\bigr).
```

If $`p`$ holds, the same $`r`$ satisfies $`\sum_{z\in\mathrm{supp}(r)}|\sigma(r(z))|\le 1`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$.

## Proof

Let $`H=L\cap g^{-1}L`$ and $`Q=L/H`$. [The identity of the squared modulus of the finite multiplier with a lattice index](grh_norm_fin_multiplier_sq.md) identifies the natural-valued relative index $`[L:H]`$ with $`|\Delta|^2`$. By [the nonvanishing of the finite multiplier](grh_fin_multiplier_ne_zero.md) this index is positive. Since $`[L:H]`$ is the natural-number cardinality of $`Q`$ and is positive, $`Q`$ is finite by item 13 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Put $`M=\#Q=|\Delta|^2`$. For each $`t\in Q`$, take the representative $`y_t\in L`$ used in [the finite coset expansion of the Weil action on the vacuum](grh_omega_vac_elem_sum.md).

Put $`\gamma=(1,g)`$ and write $`\lambda_f(x)=(0,\alpha x)`$, where $`\alpha`$ is the finite idele of the Weil datum. The normalized operator is $`\varrho_f(x)=\mathrm{sc}(x)\varrho_V(\lambda_f(x))`$, where $`\varrho_V`$ is the adelic Heisenberg operator. Apply the [adelic intertwining identity](grh_space_omega_u3f1.md) to the adelic unitary element $`\gamma`$ and the vector $`\lambda_f(x)`$. Since the finite component of $`\gamma`$ is $`g`$, [matrix multiplication on embedded finite vectors](grh_mul_vec_fin_vec.md) gives $`\gamma\lambda_f(x)=\lambda_f(gx)`$. The [semicharacter](../definitions/grh_semichar.md) $`\mathrm{sc}(x)`$ depends on $`x`$ only through $`x^*x`$, and $`(gx)^*(gx)=x^*g^*gx=x^*x`$, so $`\mathrm{sc}(gx)=\mathrm{sc}(x)`$. By complex linearity of $`\omega_V(\gamma)`$, the intertwining identity therefore gives $`\omega_V(\gamma)\varrho_f(x)=\varrho_f(gx)\omega_V(\gamma)`$. Applying the vacuum expansion and using the complex linearity of $`\varrho_f(gx)`$ gives

```math
\omega_V(1,g)\varrho_f(x)\varphi^\circ_V
=\frac{\Delta}{M}\sum_{t\in Q}\varrho_f(gx)\varrho_f(gy_t)\varphi^\circ_V.
```

[The composition law for finite Heisenberg operators](grh_fin_heis_op_fin_heis_op.md) rewrites each product on the right as $`\zeta_t\varrho_f(g(x+y_t))\varphi^\circ_V`$, using $`gx+gy_t=g(x+y_t)`$. Here the scalar is

```math
\zeta_t=\psi_f\!\left(j\alpha\bar\alpha\,\bar c_0\sum_{i\in n}\overline{(gy_t)_i}(gx)_i\right),
```

viewed in $`\mathbb C`$, where $`c_0=(1-j^{-1})/2`$ and $`j,c_0`$ are viewed in the finite adeles. This is the scalar from the composition law, by the definitions of the [additive character](../definitions/grh_std_lattice_psi0.md) $`\psi_0`$ and of the [finite adele](../definitions/grh_trace_one_adele.md) $`\tau_{\mathcal W}`$ of $`c_0`$. Every finite adele $`u\in\mathbb A_{E,f}`$ has only finitely many components outside the local rings of integers, so there is a positive integer $`k`$ (clearing each of the finitely many local denominators by a power of the underlying rational prime) such that $`ku\in\widehat{\mathcal O}_E`$; because $`\psi_f`$ is an additive character trivial on $`\widehat{\mathcal O}_E`$, we have $`\psi_f(u)^k=\psi_f(ku)=1`$, and therefore each $`\zeta_t`$ is a root of unity. Put $`z_t=g(x+y_t)`$ for $`t\in Q`$. Using $`\Delta=cC`$ and distributing the scalar factor into the finite sum, the expansion becomes

```math
\omega_V(1,g)\varrho_f(x)\varphi^\circ_V
=\sum_{t\in Q}\frac{\zeta_t c}{M}\,\bigl(C\varrho_f(z_t)\varphi^\circ_V\bigr).
```

The map $`t\mapsto z_t=g(x+y_t)`$ on $`Q`$ is injective: if $`g(x+y_t)=g(x+y_{t'})`$, then multiplying on the left by $`g^{-1}`$ yields $`x+y_t=x+y_{t'}`$, hence $`y_t=y_{t'}`$, and since $`y_t`$ and $`y_{t'}`$ represent the cosets $`t`$ and $`t'`$ in $`Q=L/H`$, it follows that $`t=t'`$. Let $`S=\{z_t:t\in Q\}\subseteq X`$. Because $`Q`$ is finite of cardinality $`M`$ and each $`y_t`$ lies in $`L`$, the set $`S`$ is finite of cardinality $`M`$, and the hypothesis on $`g(x+L)`$ gives $`S\subseteq A`$. Define $`r\colon X\to\mathbb C`$ by setting $`r(z_t)=\zeta_t c/M`$ for each $`t\in Q`$ and $`r(z)=0`$ for $`z\notin S`$; this is well defined by injectivity of $`t\mapsto z_t`$. Then $`\mathrm{supp}(r)\subseteq S\subseteq A`$, so $`r`$ is finitely supported. Since $`r(z)=0`$ for all $`z\in S\setminus\mathrm{supp}(r)`$ and $`t\mapsto z_t`$ is a bijection from $`Q`$ onto $`S`$, substituting these coefficients into the expansion gives

```math
\omega_V(1,g)\varrho_f(x)\varphi^\circ_V
=\sum_{t\in Q}\frac{\zeta_t c}{M}\,\bigl(C\varrho_f(z_t)\varphi^\circ_V\bigr)
=\sum_{z\in S}r(z)\,\bigl(C\varrho_f(z)\varphi^\circ_V\bigr)
=\sum_{z\in\mathrm{supp}(r)}r(z)\,\bigl(C\varrho_f(z)\varphi^\circ_V\bigr).
```

It remains to verify the integrality and conditional size bounds for $`r`$. Fix $`t\in Q`$ and choose a positive integer $`k_t`$ with $`\zeta_t^{k_t}=1`$. For every prime $`\ell`$ coprime to $`q`$ and every unital ring homomorphism $`\iota\colon\mathbb C\to\mathbb C_\ell`$, we have $`\iota(\zeta_t)^{k_t}=\iota(\zeta_t^{k_t})=\iota(1)=1`$, so $`|\iota(\zeta_t)|_\ell^{k_t}=|1|_\ell=1`$ and hence $`|\iota(\zeta_t)|_\ell=1`$. Since $`M=|\Delta|^2`$ and $`d(c/|\Delta|^2)\in\mathbb C^{\mathrm{int},q}`$ by hypothesis, multiplicativity of the $`\ell`$-adic norm gives

```math
|\iota(d\,r(z_t))|_\ell
=|\iota(\zeta_t)|_\ell\,\left|\iota\!\left(d\,\frac{c}{M}\right)\right|_\ell
=\left|\iota\!\left(d\,\frac{c}{|\Delta|^2}\right)\right|_\ell\le 1,
```

so $`d\,r(z_t)\in\mathbb C^{\mathrm{int},q}`$. For $`z\notin S`$, we have $`d\,r(z)=0\in\mathbb C^{\mathrm{int},q}`$ since $`|\iota(0)|_\ell=0\le 1`$. Thus $`d\,r(z)\in\mathbb C^{\mathrm{int},q}`$ for every $`z\in X`$. Finally, suppose $`p`$ holds and let $`\sigma`$ be any field automorphism of $`\mathbb C`$. Then $`\sigma(\zeta_t)^{k_t}=\sigma(\zeta_t^{k_t})=1`$ gives $`|\sigma(\zeta_t)|=1`$, and $`\sigma`$ fixes the positive integer $`M`$, so $`|\sigma(r(z_t))|=|\sigma(\zeta_t)|\,|\sigma(c)|/M=|\sigma(c)|/M`$ for every $`t\in Q`$. Using $`\mathrm{supp}(r)\subseteq S`$, $`\sigma(r(z))=0`$ for $`z\in S\setminus\mathrm{supp}(r)`$, and $`\#Q=M`$, we obtain

```math
\sum_{z\in\mathrm{supp}(r)}|\sigma(r(z))|
=\sum_{z\in S}|\sigma(r(z))|
=\sum_{t\in Q}\frac{|\sigma(c)|}{M}
=M\,\frac{|\sigma(c)|}{M}
=|\sigma(c)|\le 1.
```

Thus $`r`$ exhibits $`\omega_V(1,g)\varrho_f(x)\varphi^\circ_V`$ as an [admissible combination](../definitions/grh_is_admissible_comb.md) of the family $`z\mapsto C\varrho_f(z)\varphi^\circ_V`$ on $`A`$ with denominator parameter $`d`$ and bound $`1`$, fulfilling all claims of the statement.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/MovedVacuumComb.lean#L12-L22)

```lean
/-- Let g be finite, cC = Δ_f(g), and g(x + Ô^n) ⊂ A. If dc/|Δ_f(g)|² is integral away from q
and, under p, all |σc| ≤ 1, then ω(g)ϱ_f(x)vac is an admissible combination of the
Cϱ_f(z)vac, z ∈ A, of denominator d and size 1. -/
lemma isAdmissibleComb_weil_vacElem {E n : Type} [Field E] [CMType E] [WeilData E] [Fintype n]
  {s} (V : Space E n s) {q g x A p d C c} (e : c * C = finMultiplier g) (I : ∀ y ∈ stdLattice E n,
  g *ᵥ (x + y) ∈ A) (hc : (d : ℕ) * (c / ‖finMultiplier g‖ ^ 2) ∈ integralAway q) (hp : p →
  ∀ σ : ℂ ≃+* ℂ, ‖σ c‖ ≤ 1) : IsAdmissibleComb (C • V.finHeisOp
  · V.vacElem) A q d p 1 (V.ω (1, g) (V.finHeisOp x V.vacElem)) := by
  have := fintypeOfIndexNeZero
    (mod_cast norm_finMultiplier_sq g ▸ pow_ne_zero 2 (by simp [finMultiplier_ne_zero]))
  simp [V.omega_vacElem_sum, e ▸ mul_div_right_comm .., mul_smul, smul_sum, V.finHeisOp_finHeisOp,
    ← mulVec_add]
  refine .of_eq_isOfFinOrder_smul (.of_sum ?_ ?_) fun y _ ↦ ⟨_, isOfFinOrder_ψf _, _, I _ y.out.2,
    smul_comm ..⟩ <;> simp_all [relIndex, index, ← ofReal_pow, norm_finMultiplier_sq, field]
```

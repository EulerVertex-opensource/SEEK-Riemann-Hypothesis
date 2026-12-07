---
type: lemma
title: "Harish-Chandra’s formal degree and the symmetrized orbital integral on the compact torus"
status: draft
source:
  kind: note
depends_on: [grh_two_mul_param_add_rho, grh_weyl_character_k_type_char, grh_exists_laurent_orbital_integral, grh_orbital_eq_char_sub_off_orbit_integral, grh_formal_degree_pos, grh_weyl_dimension_formula, grh_weyl_denominator, grh_coeff_eq_zero_of_low_level, grh_k_type_norm_sq_pos, grh_gap_is_k_dominant_lowest_k_type]
uses_definitions: [grh_hc_param_2, grh_has_large_gap, grh_formal_degree, grh_weyl_dimension_poly, grh_ds_kernel, grh_compact_form, grh_hc_param_has_gap, grh_to_hc_param, grh_is_cone_series_multiple, grh_leading_monomials, grh_haar_u, grh_haar_k, grh_weight_minors, grh_ds_coeff, grh_k_type_char, grh_root_cone, grh_off_orbit_integral, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Orbital.harish_chandra_degree_and_orbital"
  module: "Lib.DiscreteSeries.Character.FormalDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/FormalDegree.lean"
  lines: "265-342"
  statement_hash: "76c5ee3d868f"
  proof_hash: "b1f07539eb2c"
---

## Statement

Let $`I`$ be a nonempty finite index set of cardinality $`m`$, let $`\varepsilon:I\to\{+1,-1\}`$, and let $`l:I\to\mathbb Z`$. Write $`\lambda_i=l_i/2`$, and let $`p`$ and $`q`$ be the numbers of positive and negative signs. Assume that $`l`$ is injective, that $`l_i+m-1`$ is even for every $`i\in I`$, and that

```math
|\lambda_i-\lambda_j|\ge 500m^3+10m^5\qquad\text{whenever }\varepsilon_i\ne\varepsilon_j.
```

Put $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$, the diagonal sign matrix, and $`U(J_\varepsilon)=\{g\in\mathrm{GL}_I(\mathbb C):g^*J_\varepsilon g=J_\varepsilon\}`$. Use the [Cayley-chart measure](../definitions/grh_haar_u.md) $`d\mu_{J_\varepsilon}`$, written $`dg`$, for integration on $`U(J_\varepsilon)`$. For any sign vector $`\eta`$, write $`K_\eta=U(J_\eta)\cap U(I)`$ for the maximal compact subgroup and use the [probability Haar measure](../definitions/grh_haar_k.md) $`dk`$ on $`K_\eta`$. Let $`\rho`$ be half the sum of the roots $`e_i-e_j`$ with $`l_i>l_j`$, and let $`\rho_\varepsilon`$ be half the sum restricted to pairs with $`\varepsilon_i=\varepsilon_j`$. Set $`\mu=\lambda+\rho`$, $`\nu_\varepsilon=\mu-2\rho_\varepsilon`$, and $`\nu_1=\lambda-\rho`$. These are integral weights under the parity hypothesis.

For an integral weight $`\omega`$ and a complex matrix $`A`$, let $`m_\omega(A)`$ be the [weight minors](../definitions/grh_weight_minors.md), the finite product over $`t\in\mathbb Z`$ of the principal minor on $`\{i:\omega_i\ge t\}`$, divided by $`\det A`$ in each factor with $`t\le 0`$. This product is $`1`$ when infinitely many factors differ from $`1`$. Let $`c_\eta(\omega)=\int_{K_\eta}|m_\omega(k)|^2\,dk`$, and let $`B_\varepsilon(A)`$ retain the entries $`A_{ij}`$ with $`\varepsilon_i=\varepsilon_j`$ and set the other entries to zero. The [coefficient](../definitions/grh_ds_coeff.md) $`\psi_\lambda`$ and the [normalized compact character](../definitions/grh_k_type_char.md) $`\chi_{\nu_1}`$ used here are

```math
\begin{aligned}
\psi_\lambda(A)&=\frac{1}{c_\varepsilon(\nu_\varepsilon)}\int_{K_\varepsilon}
\frac{m_{\nu_\varepsilon}(B_\varepsilon(A)k)\,\overline{m_{\nu_\varepsilon}(k)}}{m_{-\mu}(k^* B_\varepsilon(A)^{-1}A k)}\,dk,\\
\chi_{\nu_1}(u)&=\frac{1}{c_1(\nu_1)}\int_{U(I)}m_{\nu_1}(k^{-1}uk)\,dk\qquad (u\in U(I)).
\end{aligned}
```

Here $`1`$ denotes the all-positive sign vector. Scalar inverses, scalar divisions and Bochner integrals use items 1, 2 and 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The matrix inverse of a singular matrix is zero. Define the [formal degree](../definitions/grh_formal_degree.md) $`\deg_\lambda`$ and kernel $`e_l`$ by

```math
\deg_\lambda=\left(\int_{U(J_\varepsilon)}|\psi_\lambda(g)|^2\,dg\right)^{-1},\qquad e_l(g)=\deg_\lambda\,\overline{\psi_\lambda(g)}.
```

Then

```math
\deg_\lambda=\frac{\displaystyle\prod_{i,j\in I:\,\lambda_j<\lambda_i}(\lambda_i-\lambda_j)}{\displaystyle\prod_{r=0}^{m-1}r!}.
```

Moreover, for every injective $`x:I\to S^1`$, where $`S^1`$ is the unit circle in $`\mathbb C`$,

```math
(-1)^{pq}\sum_{\tau\in\mathrm{Sym}(I)}\int_{U(J_\varepsilon)} e_l\!\left(g^{-1}\mathrm{diag}(x\circ\tau)g\right)\,dg
=p!q!\,\overline{\chi_{\nu_1}(\mathrm{diag}(x))}.
```

## Proof

Write $`h=500m^3+10m^5`$, $`N=4m^2`$, $`s=(-1)^{pq}`$, and $`W=\{w\in\mathrm{Sym}(I):\varepsilon\circ w=\varepsilon\}`$. For a vector with integer entries, composition with a permutation acts on its indices. Write $`X^\gamma=\prod_i X_i^{\gamma_i}`$ and denote the coefficient of this Laurent monomial in $`F`$ by $`[X^\gamma]F`$. For a sign vector $`\eta`$ and an integer vector $`u`$, put the alternant

```math
a_{\eta,u}=\sum_{\eta\circ w=\eta}\mathrm{sgn}(w)X^{u\circ w}.
```

Let $`L_i=\#\{j:l_j< l_i\}`$, $`L_i^\varepsilon=\#\{j:l_j< l_i,\ \varepsilon_j=\varepsilon_i\}`$, $`o_i=\#\{j:l_j>l_i\}`$, and $`\delta_i=\#\{j:l_j>l_i,\ \varepsilon_j\ne\varepsilon_i\}`$. The identities $`L_i+o_i=m-1`$ and $`2\rho_i=L_i-o_i`$ give $`\kappa_i:=\mu_i+o_i=(l_i+m-1)/2`$. In particular $`\kappa`$ is integral and strictly ordered by $`l`$. The same-sign root count gives $`2(\rho_\varepsilon)_i=L_i^\varepsilon-(o_i-\delta_i)`$. Consequently

```math
\nu_\varepsilon+L^\varepsilon=\kappa-\delta,\qquad \nu_1+L=\kappa.
```

These are the weights used in the Laurent expansion and in the compact Weyl character formula. They also give the integrality of the weights in the statement.

Let $`\mathcal V_{l,=}`$ be the root product of $`X_i-X_j`$ over $`l_i>l_j`$ with equal signs, let $`R`$ be the product over $`l_i>l_j`$ with opposite signs, and put $`V=\mathcal V_{l,=}R`$ and $`D=\mathcal V_{-l,\ne}`$, the root product for $`-l`$ and the relation of opposite signs. Thus $`V`$ is the product over every pair ordered by $`l_i>l_j`$, and $`D`$ has the factors of $`R`$ with their signs reversed. There is one such factor for each of the $`pq`$ pairs of opposite signs, so $`D=sR`$ and $`\mathcal V_{l,=} D=sV`$. Also $`D`$ is invariant under $`W`$. Indeed, it is a constant sign times the product of $`X_i-X_j`$ over all $`i`$ of positive sign and $`j`$ of negative sign, and $`W`$ permutes those pairs.

Write $`\ell(\gamma)=o\cdot\gamma`$. For $`l_i>l_j`$ one has $`o_i< o_j`$. In the corresponding factor $`X_j-X_i`$ of $`D`$, the term $`X_j`$ therefore has strictly larger $`\ell`$ than the other term. For every natural number $`k`$, the unique term of maximal $`\ell`$ in $`D^k`$ is $`X^{k\delta}`$ with coefficient $`1`$. This follows by choosing the larger-level term from every factor, and includes the empty product. Put $`b=\kappa+N\delta`$. This vector is strictly ordered by $`l`$ as well. To see this, fix $`l_i>l_j`$. If $`\kappa_i-\kappa_j>Nm`$, then $`b_i>b_j`$ since $`0\le\delta_i,\delta_j\le m`$. Otherwise, $`Nm< h`$ forces $`\varepsilon_i=\varepsilon_j`$, since opposite signs give $`|\kappa_i-\kappa_j|=|\lambda_i-\lambda_j|\ge h`$. There can be no opposite-sign index with coordinate strictly between $`l_j`$ and $`l_i`$, since its difference from $`l_j`$ alone would give a difference of at least $`h`$ in the $`\kappa`$ coordinates. Thus $`\delta_i=\delta_j`$ and again $`b_i>b_j`$.

Let $`C_l`$ be the integer [root cone](../definitions/grh_root_cone.md) of $`l`$. Its defining inequalities imply $`\ell(u)\le 0`$ for $`u\in C_l`$, because $`o_i< o_j`$ whenever $`l_i>l_j`$. We use the following consequence for a polynomial $`F`$ that is a [cone-series multiple](../definitions/grh_is_cone_series_multiple.md) of $`D^k`$. Suppose that, for some $`\alpha`$ and $`k`$ with $`\alpha+k\delta=b`$, its coefficients have the form

```math
[X^\gamma]F=\sum_\beta [X^\beta]D^k\,t(\gamma-\beta),\qquad t(\alpha)=1,
```

and that each exponent in the support of $`t`$ occurs in $`a_{\varepsilon,u}`$ for some $`u`$ with $`u-\alpha\in C_l`$. A nonzero summand gives $`\gamma-\beta=u\circ v`$ for some $`v\in W`$, by the definition of the alternant. Set $`w=v^{-1}`$. The $`W`$-invariance of $`D^k`$ puts $`\beta\circ w`$ in its support, and hence

```math
\ell(\gamma\circ w)=\ell(\beta\circ w)+\ell(u)\le\ell(k\delta)+\ell(\alpha)=\ell(b).
```

The inequality is strict if $`\beta\circ w\ne k\delta`$. It follows that every exponent in the support of $`F`$ has some $`W`$-translate of level at most $`\ell(b)`$. To quantify the gain under permutation, let $`x`$ be any integer vector such that $`x_j< x_k`$ implies $`o_k< o_j`$. Fix a permutation $`w`$ and an index $`i`$, and let $`e_i`$ be the $`i`$th coordinate vector. For either $`t\in\{-1,1\}`$, the vector $`o+t e_i`$ is weakly oppositely ordered to $`x`$. Indeed, when $`x_j< x_k`$, the integer difference $`o_j-o_k`$ is at least one, and changing a single coordinate by one can reduce this difference by at most one. Ordinary rearrangement therefore gives

```math
(o+t e_i)\cdot x\le (o+t e_i)\cdot(x\circ w).
```

Expanding gives $`\ell(x\circ w)-\ell(x)\ge t(x_i-x_{w(i)})`$. Taking the larger of the two bounds gives $`\ell(x\circ w)\ge\ell(x)+|x_i-x_{w(i)}|`$. Both $`b`$ and $`\kappa`$ satisfy the ordering hypothesis, since they increase strictly with $`l`$ while $`o`$ decreases strictly. At $`\gamma=b`$, applying the bound to $`x=b`$ gives $`\ell(b\circ w)\ge\ell(b)+|b_i-b_{w(i)}|`$ for every $`i`$. Thus any contributing summand at $`b`$ must have $`w=1`$ by injectivity of $`b`$, and then $`\beta=k\delta`$ by the strictness criterion. This summand contributes $`1`$, so $`[X^b]F=1`$.

Set $`M=c_1(\nu_1)`$, and for $`x\in(S^1)^I`$ put $`I_l(x)=\int_{U(J_\varepsilon)}\psi_\lambda(g^{-1}\mathrm{diag}(x)g)\,dg`$ and $`\chi_x=\chi_{\nu_1}(\mathrm{diag}(x))`$. By the [Laurent polynomial regularization of the orbital integral](grh_exists_laurent_orbital_integral.md) there is a Laurent polynomial $`P`$ with $`W`$-antisymmetric coefficients satisfying, for every $`x`$,

```math
P(x)=\mathcal V_{l,=}(x)D(x)^{N+1}\deg_\lambda I_l(x).
```

The same lemma gives a cone-series multiple with $`\alpha=\nu_\varepsilon+L^\varepsilon=\kappa-\delta`$ and $`k=N+1`$. Define $`E_\eta=D^N a_{\eta,\kappa}`$ for $`\eta=\varepsilon,1`$. For $`E_\varepsilon`$ the cone-series property holds with $`\alpha=\kappa`$, $`k=N`$, and $`t`$ the coefficient function of $`a_{\varepsilon,\kappa}`$. Injectivity of $`\kappa`$ makes its coefficient at $`\kappa`$ equal to $`1`$, and the support condition holds with $`u=\kappa`$ because $`0\in C_l`$. In both cases $`\alpha+k\delta=b`$. The preceding argument therefore gives $`[X^b]P=[X^b]E_\varepsilon=1`$ and the level bound up to $`W`$-translation on the support of each polynomial.

The compact parameter retains injectivity and parity, and its all-positive sign vector has no opposite-sign pairs. It therefore has gap $`h`$. Its injectivity and the [dominance of the lowest](grh_gap_is_k_dominant_lowest_k_type.md) $`K`$-type for a parameter with a gap allow the [Weyl character formula](grh_weyl_character_k_type_char.md) to be applied to its lowest $`K`$-type $`\nu_1`$. The resulting identity, using $`\nu_1+L=\kappa`$, is $`V(x)\chi_x=a_{1,\kappa}(x)`$ for every $`x`$. Next, [the orbital integral as a compact character term minus an off-orbit integral](grh_orbital_eq_char_sub_off_orbit_integral.md) gives a complex number $`\zeta`$ of modulus $`1`$ such that for $`x`$ with $`J_\varepsilon\mathrm{diag}(x)`$ accretive,

```math
\zeta I_l(x)=M\chi_x-\mathrm{off}_l(J_\varepsilon\mathrm{diag}(x)),
```

where $`\mathrm{off}_l(A)`$ is the [off-orbit integral](../definitions/grh_off_orbit_integral.md). Substituting in the evaluation of $`P`$ and using $`\mathcal V_{l,=} D=sV`$ yields

```math
(P-cE_1)(x)=Q(x)\,\mathrm{off}_l(J_\varepsilon\mathrm{diag}(x)),\qquad
c=\frac{\deg_\lambda M s}{\zeta},\qquad Q=-\frac{\deg_\lambda s}{\zeta}VD^N.
```

This is the evaluation hypothesis of the [vanishing of Laurent coefficients below the off-orbit threshold](grh_coeff_eq_zero_of_low_level.md) with gap $`h`$. Every exponent $`\beta`$ occurring in $`Q`$ is coordinatewise nonnegative, since $`V`$ and $`D`$ are products of differences of variables. For any $`\gamma`$ with $`\ell(\gamma)\le\ell(b)`$, we have

```math
\ell(\gamma)-\ell(\mu)-\ell(\beta)
\le \ell(o+N\delta)\le (N+1)m^3\le 5m^5< h.
```

Here the bound uses $`0\le o_i,\delta_i\le m`$, $`m\ge1`$, and $`\ell(\beta)\ge0`$. The coefficient lemma therefore gives $`[X^\gamma](P-cE_1)=0`$ at every such $`\gamma`$.

At these same exponents the coefficients of $`E_1`$ and $`E_\varepsilon`$ agree. Indeed, in $`E_1`$ a coefficient at $`\gamma`$ is a sum over monomials $`X^\beta`$ occurring in $`D^N`$ and permutations $`v`$ with $`\gamma=\beta+\kappa\circ v`$. If $`v`$ sends some $`i`$ to an index of opposite sign, then $`|\kappa_i-\kappa_{v(i)}|\ge h`$. Applying the rearrangement inequality with a gain to $`o`$ and $`\kappa`$ gives $`\ell(\kappa\circ v)\ge\ell(\kappa)+h`$. Since $`\ell(\beta)\ge0`$ and $`\ell(N\delta)\le Nm^3< h`$, this would give $`\ell(\gamma)>\ell(b)`$. Thus every contributing permutation belongs to $`W`$, and the coefficient sum is exactly the one defining $`E_\varepsilon`$.

It follows that $`P-cE_\varepsilon`$ has zero coefficients at level at most $`\ell(b)`$. Both $`P`$ and $`E_\varepsilon`$ have $`W`$-antisymmetric coefficients. For $`E_\varepsilon`$ this follows by reindexing the alternant sum and using the invariance of $`D^N`$. If the coefficient of the difference at $`\gamma`$ were nonzero, at least one of $`P`$ and $`E_\varepsilon`$ would have a nonzero coefficient there. Its support bound would give $`w\in W`$ with $`\ell(\gamma\circ w)\le\ell(b)`$. Antisymmetry would then make the coefficient of the difference at $`\gamma\circ w`$ nonzero, a contradiction. Hence $`P=cE_\varepsilon`$.

Comparison at $`X^b`$ gives $`c=1`$. Taking absolute values gives $`\deg_\lambda M=1`$, since $`|s|=|\zeta|=1`$, $`\deg_\lambda>0`$ by the [positivity of the formal degree](grh_formal_degree_pos.md), and $`M>0`$ by the [positivity of the squared](grh_k_type_norm_sq_pos.md) $`K`$-type norm. The compact [Weyl dimension formula](grh_weyl_dimension_formula.md) gives $`M^{-1}=\prod_i\prod_{j:l_j< l_i}((l_i-l_j)/2)/\prod_{r=0}^{m-1}r!`$, the [Weyl dimension polynomial](../definitions/grh_weyl_dimension_poly.md) of $`l`$, because the compact form has the same vector $`l`$. Unfolding the polynomial gives the stated product for $`\deg_\lambda`$.

For injective $`x`$, every root factor is nonzero. Evaluating $`P=E_\varepsilon`$ at $`x`$ and cancelling $`D(x)^N`$ from the Laurent expansion gives

```math
s\,\deg_\lambda I_l(x)=\frac{a_{\varepsilon,\kappa}(x)}{V(x)}.
```

The full product $`V`$ is the Vandermonde product in the order determined by $`l`$, so $`V(x\circ\tau)=\mathrm{sgn}(\tau)V(x)`$. This is also the all-positive case of the [Weyl denominator formula](grh_weyl_denominator.md) and alternant antisymmetry. In the sum of $`\mathrm{sgn}(\tau)a_{\varepsilon,\kappa}(x\circ\tau)`$ over all $`\tau`$, the term for $`w\in W`$ and $`\tau`$ is the monomial of exponent $`\kappa\circ w\circ\tau^{-1}`$ evaluated at $`x`$, with sign $`\mathrm{sgn}(w\circ\tau^{-1})`$. For each fixed $`w`$, the permutation $`w\circ\tau^{-1}`$ runs through the full symmetric group. Thus

```math
s\,\deg_\lambda\sum_{\tau}I_l(x\circ\tau)
=|W|\frac{a_{1,\kappa}(x)}{V(x)}
=|W|\chi_x.
```

Finally, complex conjugation commutes with the Bochner integral, and $`s`$ and $`\deg_\lambda`$ are real. Conjugating the last identity and using $`e_l=\deg_\lambda\overline{\psi_\lambda}`$ proves the kernel formula. The group $`W`$ permutes the two sign classes independently, so $`|W|=p!q!`$, with $`0!=1`$ if a sign class is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/FormalDegree.lean#L265-L342)

```lean
/-- Harish-Chandra: for λ of gap 500n³+10n⁵ and signature (p,q), deg_λ =
∏_{λ_j<λ_i}(λ_i−λ_j)/∏_{i<n} i!; for x in the torus with distinct entries, (−1)^{pq}
Σ_{σ∈S_n} ∫_G e_λ(g⁻¹(x∘σ)g) dg = p!q!·conj χ(x), χ the character of U(n) of highest weight
λ−ρ.

Known result: Discrete series character on the compact Cartan by orbital integrals; formal
degree. -/
lemma Orbital.harish_chandra_degree_and_orbital {n : Type} [Fintype n] {ε} {l : HCParam ε} [Nonempty
  n] (hg : l.HasLargeGap (10 * Fintype.card n ^ 5)) : l.formalDegree = weylDimensionPoly l ∧ ∀ x,
  x.Injective → (-1) ^ #(oppositePairs ε) * ∑ σ : Perm n, ∫ g, l.dsKernel (g⁻¹ * diagTorus ε (x ∘ σ)
  * g) = #{σ : Perm n | ε ∘ σ = ε} * star (l.compactForm.lowestKType.kTypeChar (diagTorusK x)) := by
  let h := 500 * Fintype.card n ^ 3 + 10 * Fintype.card n ^ 5; have g : l.HasGap h := by lia
  let o := (-l).compactForm.lowerCount Eq; let κ := paramAddRho l + o
  have hκ a : l a + Fintype.card n - 1 = 2 * κ a := by
    simp [κ, o, lowerCount]; grind [two_mul_paramAddRho, twoRho, card_lt_add_card_gt_add_one g.1 a]
  have k s : (toHCParam s l).lowestKType + (toHCParam s l).lowerCount Eq =
    κ - (-toHCParam s l).lowerCount Ne := by simp [κ, o, lowestKType, twoRho, lowerCount,
    filter_and, filter_not, sdiff_inter_right_comm, funext_iff]; grind
  have vt : l.rootProd Eq * l.rootProd Ne =
    l.compactForm.rootProd Eq := by simp [rootProd, prod_filter, ← prod_mul_distrib]; grind
  obtain ⟨W, G, ⟨P, aP, eP, ht⟩, σ, s1, lk⟩ := by simpa [↓k, lowerCount, Pi.sub_def] using
    (weyl_character_kTypeChar g.signs_one.1
    g.signs_one.isKDominant_lowestKType).2, by exact_mod_cast g.3, exists_laurent_orbital_integral l
    hg, orbital_eq_char_sub_offOrbitIntegral g; set N := 4 * Fintype.card n ^ 2
  set D := (-l).rootProd Ne; let δ := (-l).lowerCount Ne; let s : ℂ := (-1) ^ #(oppositePairs ε)
  have e : D = s • l.rootProd Ne := eq_of_torusEval_eq fun x ↦ by
    simp [D, s, torusEval_rootProd_noncompact, g.1, g.neg.1, ← mul_assoc,
      ← prod_neg]; left; congr! 1; grind [HasGap, oppositePairs]
  let c := l.formalDegree * l.compactForm.lowestKType.kTypeNormSq * s / σ; let E ε :=
    D ^ N * alternant ε κ; let b := κ + N • δ
  have nn r [DecidableRel r] x γ (c : (l.compactForm.rootProd r * D ^ N).1 γ ≠ 0) :
      o ⬝ᵥ (x + (-l).compactForm.lowerCount r + N • δ) < o ⬝ᵥ x + o ⬝ᵥ γ + h := by
    simp [add_assoc, ↓dotProduct_add, dotProduct, δ, o,
      lowerCount]; grw [← ((mul_mem (rootProd_mem_leadingMonomials l.compactForm r l) (pow_mem
      (rootProd_mem_leadingMonomials l Ne l) N)).2 γ (by simpa [e, smul_pow, s] using c)).1 _]
    (repeat grw [card_le_univ]); simp [N, h]; rw [← sub_pos]; ring_nf; positivity
  have m i j (p : l j < l i) : o i < o j ∧ b j < b i :=
    ⟨by grind [two_mul_paramAddRho g, Pi.add_apply], by
    simp [b, δ, lowerCount]; by_cases N * Fintype.card n < κ i - κ j; grw [card_le_univ]; lia
    apply add_lt_add_of_lt_of_le <;> (try gcongr 3) <;> grind⟩
  -- levels of `D ^ k` times a function supported in the Weyl translates of the cone
  have lev {k a} P : IsConeSeriesMultiple l a (D ^ k) P → a + k • δ = b → P.1 b = 1 ∧ ∀ γ,
    P.1 γ ≠ 0 → ∃ w : Perm n, ε ∘ w = ε ∧ o ⬝ᵥ γ ∘ w ≤ o ⬝ᵥ b := fun ⟨t, hf, ht⟩ d ↦ by
    simp [hf]; clear * - m g ht d
    have := by simpa [leadingMonomials] using pow_mem (rootProd_mem_leadingMonomials (-l) Ne o) k
    have e γ β (c : (D ^ k).1 β * t (-β + γ) ≠ 0) : ∃ w : Perm n, ε ∘ w = ε ∧ o ⬝ᵥ γ ∘ w +
        ite (β ∘ w = k • δ) 0 1 ≤ o ⬝ᵥ b := (ht.2 _ (right_ne_zero_of_mul c)).elim fun μ ⟨j, p⟩ ↦ by
      obtain ⟨w, q, rfl⟩ := by simpa [comp_symm_eq] using inv_surjective.exists.1 (
        exists_ne_zero_of_sum_ne_zero (j ∘ (alternant_apply _).trans))
      simp [rootCone, Pi.add_comp, Pi.neg_comp, ← d] at *
      grind [(@torusEval_comp_eq_mul_iff _ _ (D ^ k) w 1).1 (by simp [D,
        torusEval_rootProd_noncompact_comp g.neg.1, ← q])]
    refine ⟨(Finset.sum_eq_single (k • δ) (fun _ _ n ↦ by_contra (e _ _ · |>.elim fun w _ ↦ ?_))
      (by grind)).trans (by grind), by grind [exists_ne_zero_of_sum_ne_zero, Finsupp.sum]⟩
    simp [imp_iff_not_or] at m; simp_all [show ⇑w = id by ext i; grind [m i (w i), m (w i) i,
      HasGap, dotProduct_add_gain_le_comp_perm o b (fun i j ↦ by grind [m j i, HasGap]) w i]]
  obtain ⟨⟨p1, p2⟩, q1, q2⟩ := lev _ ht (by grind), lev (E ε) ⟨_,
    AddMonoidAlgebra.coeff_mul_apply_left _ _, by
    rw [alternant_apply, Fintype.sum_eq_single 1] <;> simp [funext_iff, Perm.ext_iff]
    grind [HasGap], by simp [rootCone]; grind⟩ rfl
  suffices R : P = c • E ε by
    simp [*] at p1
    refine ⟨by simpa [c, s, abs_of_pos, formalDegree_pos hg, s1,
      ← weyl_dimension_formula g.signs_one, field, ne_of_gt] using congr(‖$p1‖), fun x u ↦
      star_injective (mul_left_cancel₀ (torusEval_rootProd_ne_zero l.compactForm Eq u) ?_)⟩
    have a τ := congr(Perm.sign τ * torusEval (x ∘ τ) $R)
    have := @torusEval_rootProd_ne_zero
    simp [↓eP, *, E, pow_succ', ← mul_assoc, ← Int.cast_mul, mul_comm s, field,
      s, weyl_denominator g.signs_one.1 ▸ (torusEval_comp_eq_mul_iff
      _).2 (isWeylAntisymm_alternant _ rfl)] at a
    simp [dsKernel, integral_conj, mul_sum, ← mul_assoc, *, mul_left_comm _ (#_ : ℂ)]
    simp [alternant, torusEval, mul_sum, ← sum_filter, mul_left_comm, sum_comm,
      ← by simpa [det_apply', mul_sum] using (fun w ↦
      (det_transpose _).trans (det_permute' w⁻¹ (Matrix.of fun a b ↦ (x a).1 ^ κ (w b))))]
  ext γ; by_contra z; have ⟨w, hw, u⟩ := by_cases (fun _ ↦ q2 γ <| by simp_all) (p2 γ)
  have y : (E 1).1 (γ ∘ w) = w.sign * (E ε).1 γ := .trans ?_ ((torusEval_comp_eq_mul_iff w).1
    (by simp [E, *, torusEval_rootProd_noncompact_comp g.1, (torusEval_comp_eq_mul_iff w).2,
    isWeylAntisymm_alternant w, field]) _)
  apply z; simpa [aP w, *, field] using coeff_eq_zero_of_low_level g (P :=
    P - c • E 1) (Q := -(l.formalDegree * s / σ) • _) (by
    simp_all [E]; grind [norm_zero]) (m · · · |>.1) _ (u.trans_lt ∘ nn _ _ · ∘ right_ne_zero_of_mul)
  simp [E, AddMonoidAlgebra.coeff_mul_apply_left, alternant_apply, Finsupp.sum]; congr! with β B v
  specialize nn Ne κ β; simp [rootProd, lowerCount.eq_unfold] at nn ⊢; intro; funext i
  grind [dotProduct_add_gain_le_comp_perm o κ (by grind [Pi.add_apply]) v i, dotProduct_add,
    dotProduct_neg]
```

---
type: lemma
title: "Schur orthogonality for the discrete-series coefficient"
status: draft
source:
  kind: note
depends_on: [grh_integral_mul_ds_coeff_translate, grh_integral_conj_weight_minors_mul_ds_coeff, grh_formal_degree_pos, grh_ds_coeff_inv, grh_gap_integrable_norm_pow_smul, grh_gap_is_k_dominant_lowest_k_type, grh_compact_dual_haar_measure, grh_is_haar_measure_haar_u, grh_measure_preserving_haar_u, lib_haar_measure_uniqueness, grh_ds_coeff_one]
uses_definitions: [grh_formal_degree, grh_ds_coeff, grh_ds_generator, grh_haar_u, grh_lowest_k_type, grh_weight_minors, grh_u_sign, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "dsCoeff_schur_orthogonality"
  module: "Lib.DiscreteSeries.CuspKernel.SchurOrthogonality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/SchurOrthogonality.lean"
  lines: "116-122"
  statement_hash: "efc073153006"
  proof_hash: "5231bcb119a9"
---

## Statement

Let $`I`$ be a finite nonempty index set of cardinality $`N`$, let $`\varepsilon\colon I\to\{1,-1\}`$, let $`A\in\mathbb N`$, and let $`l\colon I\to\mathbb Z`$. Assume that $`l`$ is injective, that $`l_i+N-1`$ is even for every $`i\in I`$, and that $`|l_i-l_j|\ge 2(500N^3+A)`$ whenever $`\varepsilon_i\ne\varepsilon_j`$. Put $`\lambda=l/2`$ and $`J=J_\varepsilon=\mathrm{diag}(\varepsilon)`$. Let $`G=U(J)=\{g\in\mathrm{GL}_I(\mathbb C):g^*Jg=J\}`$ be the indefinite unitary group, with the compact-dual [Haar measure](../definitions/grh_haar_u.md) $`\mu_J`$. Write $`\psi_\lambda`$ for the restriction to $`G`$ of the [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md), and define the [formal degree](../definitions/grh_formal_degree.md)

```math
 \deg_\lambda=\left(\int_G |\psi_\lambda(g)|^2\,d\mu_J(g)\right)^{-1}.
```

The inverse and the Bochner integral use items 1 and 16, respectively, of the [total-function conventions](../definitions/grh_formalization_conventions.md). Then for every $`x,a\in G`$,

```math
 \deg_\lambda\int_G \psi_\lambda(xya)\,\overline{\psi_\lambda(y)}\,d\mu_J(y)
 =\psi_\lambda(x)\psi_\lambda(a),
```

where $`\deg_\lambda`$ is viewed as a complex scalar.

## Proof

Write $`\psi=\psi_\lambda`$, let $`e`$ be the identity of $`G`$, and set $`w(g)=\psi(g^{-1})`$. At exponent $`0`$, [the integrability of polynomially weighted elements of the module generated](grh_gap_integrable_norm_pow_smul.md) by $`\psi_\lambda`$ for a parameter with a large gap, applied to the [generator](../definitions/grh_ds_generator.md) $`\psi_\lambda\in\mathcal U(\mathfrak g)\psi_\lambda`$, gives integrability of $`\psi`$. Indeed, the generator represents the smooth restriction of the coefficient, the norm factor is $`1`$, and the exponent bound is $`0\le A+1`$. The sign matrix satisfies $`J^*=J`$ and $`J^2=1`$, so the [volume](grh_compact_dual_haar_measure.md) on $`G`$, by part 1, is the [left Haar measure](grh_is_haar_measure_haar_u.md) $`\mu_J`$. For each $`h\in G`$, apply [measure preservation under two-sided multiplication](grh_measure_preserving_haar_u.md) with $`J'=J`$, scalar $`1`$, and multipliers $`(h,e)`$ and $`(e,h)`$. Both translations are bijections, and the right multiplier $`b`$ satisfies $`b^*Jb=J`$ in each case because $`b\in G`$. Thus both left and right translations preserve $`\mu_J`$. Inversion is a homeomorphism exchanging right and left translations, so it sends $`\mu_J`$ to another left Haar measure on the locally compact Hausdorff group $`G`$. By [Haar uniqueness](../library/deitmar_harmonic_analysis/assets/lib_haar_measure_uniqueness.md), this image is $`c\mu_J`$ for some $`c>0`$. Inverting twice gives $`\mu_J=c^2\mu_J`$. A compact identity neighborhood has positive finite measure, so $`c^2=1`$ and $`c=1`$. Hence $`w`$ is integrable, and since [inversion conjugates the Flensted–Jensen coefficient](grh_ds_coeff_inv.md), $`w(g)=\overline{\psi(g)}`$.

Let $`K=G\cap U(N)`$ with its probability Haar measure $`dk`$. Let $`\Lambda`$ be the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$, let $`m_\Lambda`$ be the [weight-minor function](../definitions/grh_weight_minors.md) of $`\Lambda`$, and set $`c_\Lambda=\int_K|m_\Lambda(k)|^2\,dk`$. Since $`l`$ has a large gap, $`\Lambda`$ is $`K`$-dominant [for the order determined](grh_gap_is_k_dominant_lowest_k_type.md) by $`-l`$. Apply the [lowest](grh_integral_conj_weight_minors_mul_ds_coeff.md) $`K`$-type projection of the Flensted–Jensen coefficient with weight $`\Lambda`$, left argument $`g^{-1}`$, and right argument $`e`$. The weight equals the lowest $`K`$-type, so the equality case applies. Using the [normalization](grh_ds_coeff_one.md) $`\psi(e)=1`$, which holds for every parameter $`l`$ and $`(k^{-1}g)^{-1}=g^{-1}k`$, we obtain, for every $`g\in G`$,

```math
 \int_K\overline{m_\Lambda(k)}\,w(k^{-1}g)\,dk
 =c_\Lambda w(g).
```

This is the projection identity required by the [translation identity for the discrete-series coefficient](grh_integral_mul_ds_coeff_translate.md). Applying that identity to $`w`$ at $`(x,a)`$ and then at $`(a,e)`$ gives

```math
 \begin{aligned}
 \int_G w(y)\psi(xya)\,d\mu_J(y)
 &=\psi(x)\int_G w(y)\psi(ya)\,d\mu_J(y),\\
 \int_G w(g)\psi(ag)\,d\mu_J(g)
 &=\psi(a)\int_G w(g)\psi(g)
 \,d\mu_J(g).
 \end{aligned}
```

The map $`y\mapsto a^{-1}y^{-1}`$ preserves $`\mu_J`$ by inversion invariance and left Haar invariance. Under this substitution, $`w(g)\psi(ag)`$ becomes $`\psi(ya)w(y)`$, since $`(a^{-1}y^{-1})^{-1}=ya`$. The two integrals of these expressions are therefore equal. Also, $`w(g)\psi(g)=|\psi(g)|^2`$ by the inversion identity. If $`D=\int_G|\psi(g)|^2\,d\mu_J(g)`$, the two translation identities now give

```math
 \int_G \psi(xya)\,\overline{\psi(y)}\,d\mu_J(y)
 =\psi(x)\psi(a)D,
```

with $`D`$ viewed as a complex scalar. The [positivity of the formal degree](grh_formal_degree_pos.md) gives $`\deg_\lambda>0`$. Since $`\deg_\lambda=D^{-1}`$ and the inverse of zero is zero, $`D\ne0`$. Multiplying the last identity by $`\deg_\lambda`$ proves the formula.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/CuspKernel/SchurOrthogonality.lean#L116-L122)

```lean
/-- Product formula (Schur orthogonality): for n ≥ 1, a parameter λ of gap 500n³ + A and x, a in
G = U(diag ε), deg_λ ∫_G ψ_λ(xya) · conj(ψ_λ(y)) dy = ψ_λ(x) ψ_λ(a). -/
lemma _root_.dsCoeff_schur_orthogonality (x a : USign ε) : l.formalDegree * ∫ y,
  l.dsCoeff (x * y * a :) * conj (l.dsCoeff y) = l.dsCoeff x * l.dsCoeff a := by
  have k := integral_mul_dsCoeff_translate hg (hg.integrable_norm_pow_smul l.dsGenerator 0).comp_inv
    (by simpa using integral_conj_weightMinors_mul_dsCoeff hg ·⁻¹ 1 hg.isKDominant_lowestKType)
  rcases (integral_div_left_eq_self _ _ a⁻¹).trans (k a 1), formalDegree_pos hg
  simp_all [by simpa using dsCoeff_inv hg, mul_div, mul_comm _ (conj _), formalDegree, ← ofReal_pow,
    field]
```

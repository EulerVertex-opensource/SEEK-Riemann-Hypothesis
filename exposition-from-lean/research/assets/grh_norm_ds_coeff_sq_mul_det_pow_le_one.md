---
type: lemma
title: "Determinant decay of the Flensted–Jensen coefficient"
status: draft
source:
  kind: note
depends_on: [grh_weight_minors_add_ite, grh_weight_minors_neg, grh_weight_minors_unitary_inv, lib_jacobi_complementary_minor, grh_weight_minors_eq_det_zpow_mul_prod, grh_fischer_inequality, grh_k_type_norm_sq_pos, grh_exists_polar, grh_ds_coeff_polar, grh_is_accretive_block_diag_part_inv_mul, grh_principal_minor_of_forall, grh_integrable_of_compact_space]
uses_definitions: [grh_weight_minors, grh_haar_k, grh_ds_coeff, grh_u_sign]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "norm_dsCoeff_sq_mul_det_pow_le_one"
  module: "Lib.DiscreteSeries.FlenstedJensen.PsiDecay"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/PsiDecay.lean"
  lines: "20-48"
  statement_hash: "b466f98fc613"
  proof_hash: "dd37717c1f6b"
---

## Statement

Let $`I`$ be a finite index set, let $`\varepsilon\colon I\to\{-1,1\}`$, and let $`l\colon I\to\mathbb Z`$ and $`h\in\mathbb R`$. Assume that $`l`$ is injective, that $`l_i+|I|-1`$ is even for every $`i\in I`$, and that $`2h\le |l_i-l_j|`$ whenever $`\varepsilon_i\ne\varepsilon_j`$, with the absolute difference viewed as a real number. Let $`c\in\mathbb N`$ satisfy $`c\le h`$ in $`\mathbb R`$. Put $`J=\mathrm{diag}(\varepsilon)`$, let $`U(J)=\{g\in\mathrm{GL}_I(\mathbb C)\mid g^*Jg=J\}`$ be the indefinite unitary group, and let $`K_\varepsilon=\{u\in U(J)\mid u^*u=1\}`$, with [probability Haar measure](../definitions/grh_haar_k.md) $`du`$. For $`g\in U(J)`$, let $`a_g=\mathrm{pr}_{\mathfrak k_{\mathbb C}}(g)`$ be the block-diagonal part of $`g`$, obtained by retaining the entries with $`\varepsilon_i=\varepsilon_j`$ and setting the others to zero.

For $`S\subseteq I`$, write $`\Delta_S(X)`$ for the principal minor of $`X`$ on $`S`$, with $`\Delta_\varnothing(X)=1`$. For an integer weight $`w\colon I\to\mathbb Z`$ and an invertible matrix $`X`$, the [weight minor](../definitions/grh_weight_minors.md) is given by

```math
m_w(X)=(\det X)^a\prod_{\substack{t\in\mathbb Z\\a< t\le b}}\Delta_{\{i\in I\mid w_i\ge t\}}(X),
```

where $`a,b\in\mathbb Z`$ are any bounds with $`a\le b`$ and $`a\le w_i\le b`$ for every $`i`$. For a relation $`R`$ on $`I`$, set $`r_R(i)=\#\{j\mid R(i,j),\ l_j< l_i\}-\#\{j\mid R(i,j),\ l_i< l_j\}`$, with the difference taken in $`\mathbb Z`$. Let $`r`$ denote this vector for the relation containing all pairs and $`r_\varepsilon`$ the vector for the relation $`\varepsilon_i=\varepsilon_j`$. Define the rounded shift $`\mu=\lambda+\rho`$ by $`\mu_i=\lfloor(l_i+r(i))/2\rfloor`$, $`\Lambda_i=\mu_i-r_\varepsilon(i)`$, and $`C_\Lambda=\int_{K_\varepsilon} |m_\Lambda(u)|^2\,du`$. The [normalized Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md) for $`l=2\lambda`$ is

```math
\psi_\lambda(g)=\frac{1}{C_\Lambda}\int_{K_\varepsilon}
\frac{m_\Lambda(a_gu)\,\overline{m_\Lambda(u)}}{m_{-\mu}(u^*a_g^{-1}g u)}\,du.
```

Then for every $`g\in U(J)`$,

```math
|\psi_\lambda(g)|^2\,|\det a_g|^c\le 1.
```

## Proof

Write $`A(X)=\mathrm{pr}_{\mathfrak k_{\mathbb C}}(X)`$ for the operation that retains the two sign blocks, so that $`A(X)=(X+JXJ)/2`$. First take $`X\in U(J)`$ Hermitian positive definite, and put $`A=A(X)`$. The average formula makes $`A`$ positive definite, since $`J`$ is unitary. All principal minors of $`X`$, $`X^{-1}`$, and $`A`$ are positive real numbers, including the empty minor. Also $`|\det X|=1`$ since $`X\in U(J)`$, so positivity gives $`\det X=1`$.

Set $`v_i=\mu_i+c`$. If $`L_i=\#\{j\in I\mid l_j< l_i\}`$, injectivity gives $`r(i)=2L_i-(|I|-1)`$. The parity assumption makes the numerator in the definition of $`\mu_i`$ even. Thus

```math
\mu_i=\frac{l_i-(|I|-1)}2+L_i.
```

If $`l_i>l_j`$, then $`L_i-L_j\ge 1`$. If in addition $`\varepsilon_i\ne\varepsilon_j`$, the gap assumption and $`c\le h`$ give $`(l_i-l_j)/2\ge c`$, hence $`\mu_i-\mu_j\ge c+1`$. By exchanging $`i`$ and $`j`$ when necessary, weights at indices of opposite signs differ in absolute value by at least $`c+1`$.

For an integer $`t`$, let $`S_t=\{i\mid \mu_i\ge t\}`$, $`T_t=\{i\mid v_i\ge t\}`$, and $`E_t=T_t\setminus S_t`$. Then $`S_t\subseteq T_t`$, and the $`\mu_i`$ for $`i\in E_t`$ lie in the integer interval $`t-c\le\mu_i< t`$. If $`c=0`$, this interval is empty. If $`c>0`$, the separation just proved ensures that any two indices in $`E_t`$ have the same sign. Therefore $`A`$ and $`X`$ have the same principal submatrix on $`E_t`$. [Fischer’s inequality](grh_fischer_inequality.md) for the partition $`T_t=S_t\sqcup E_t`$ gives

```math
\Delta_{T_t}(A)\le \Delta_{S_t}(A)\Delta_{E_t}(A)
=\Delta_{S_t}(A)\Delta_{E_t}(X).
```

The complementary principal minor identity for $`U(J)`$ gives $`\Delta_{E_t}(X)=\Delta_{E_t^c}(X)`$, since $`\det X=1`$ and the minors are real. Now $`E_t^c=S_t\sqcup T_t^c`$. Applying Fischer’s inequality to this partition and then [Jacobi’s complementary-minor identity](../library/horn_matrix_analysis/assets/lib_jacobi_complementary_minor.md) yields

```math
\Delta_{E_t}(X)\le \Delta_{S_t}(X)\Delta_{T_t^c}(X)
=\Delta_{S_t}(X)\Delta_{T_t}(X^{-1}).
```

Choose common integer bounds $`a\le b`$ for $`\mu`$ and $`v`$. Multiply the resulting inequalities for $`a< t\le b`$ and multiply both sides by $`(\det A)^a>0`$. The [finite product formula for weight minors](grh_weight_minors_eq_det_zpow_mul_prod.md) and $`\det X=\det X^{-1}=1`$ give

```math
m_v(A)\le m_\mu(A)m_\mu(X)m_v(X^{-1}).
```

The constant-shift case of the [effect of raising the weights on an upper set](grh_weight_minors_add_ite.md) gives $`m_v(A)=m_\mu(A)(\det A)^c`$ and $`m_v(X^{-1})=m_\mu(X^{-1})`$. [Negating the weight](grh_weight_minors_neg.md) gives $`m_\mu(X^{-1})=m_{-\mu}(X)`$, and the [identity for weight minors of a sign-unitary inverse](grh_weight_minors_unitary_inv.md) gives $`m_\mu(X^{-1})=\overline{m_\mu(X)}`$. Cancelling the positive factor $`m_\mu(A)`$ proves

```math
|\det A(X)|^c\le |m_{-\mu}(X)|^2
\qquad(X\in U(J)\text{ Hermitian positive definite}).
```

For arbitrary $`g\in U(J)`$, the [polar decomposition](grh_exists_polar.md) gives $`g=kz`$ with $`k\in K_\varepsilon`$ and $`z\in U(J)`$ Hermitian positive definite. Every $`u\in K_\varepsilon`$ commutes with $`J`$, by multiplying $`u^*Ju=J`$ on the left by $`u`$. The average formula therefore gives $`a_g=kA(z)`$ and $`A(u^*zu)=u^*A(z)u`$. By unitarity of $`k`$ and $`u`$,

```math
|\det a_g|=\det A(z)=|\det A(u^*zu)|>0.
```

Put $`D=|\det a_g|^c`$. For each $`u\in K_\varepsilon`$, the matrix $`u^*zu`$ is in $`U(J)`$ and is Hermitian positive definite, since $`x^*u^*zu x=(ux)^*z(ux)>0`$ for $`x\ne0`$. The bound just proved gives $`|m_{-\mu}(u^*zu)|\ge\sqrt D`$.

The coefficient in the statement is well defined in this setting. [Invertibility and accretivity for the sign-block diagonal part](grh_is_accretive_block_diag_part_inv_mul.md) gives invertibility of $`a_g`$ and accretivity of $`a_g^{-1}g`$. Accretivity, meaning positive definiteness of the sum with the adjoint, is preserved by conjugation by $`u\in K_\varepsilon`$. Thus, since weight minors of an accretive matrix are nonzero, the denominator is nonzero throughout the defining integral. By [strict positivity of the squared](grh_k_type_norm_sq_pos.md) $`K`$-type norm, $`C_\Lambda>0`$. The defining and polar integrands are continuous by the continuity of weight minors and the nonvanishing denominators, so they are integrable on the compact group $`K_\varepsilon`$.

Apply the [Flensted–Jensen integral formula at a polar product](grh_ds_coeff_polar.md) with the compact factors $`k`$ and $`1`$. Taking the modulus of that integral and using $`2ab\le a^2+b^2`$ for the two numerator moduli gives

```math
|\psi_\lambda(g)|\le \frac{1}{2C_\Lambda\sqrt D}
\int_{K_\varepsilon}\bigl(|m_\Lambda(ku)|^2+|m_\Lambda(u)|^2\bigr)\,du.
```

Left invariance of Haar measure makes the first integral equal to the second, and the second is $`C_\Lambda`$ by definition. Hence $`|\psi_\lambda(g)|\le D^{-1/2}`$. Squaring and multiplying by $`D>0`$ gives the asserted inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/PsiDecay.lean#L20-L48)

```lean
/-- For l = 2λ of gap h, a natural number c ≤ h and g in U(diag ε): |ψ_λ(g)|²·|det a_g|^c ≤ 1, where
a_g is the block diagonal part of g. -/
lemma norm_dsCoeff_sq_mul_det_pow_le_one : ‖l.dsCoeff g‖ ^ 2 * ‖(blockDiagPart ε g).det‖ ^
  c ≤ 1 := by
  have d (g : USign ε) (p :
    g.1.1.PosDef) : ‖(blockDiagPart ε g).det‖ ^ c ≤ ‖weightMinors (-paramAddRho l) g‖ ^ 2 := by
    let v i := paramAddRho l i + ite True ↑c 0
    have q : (blockDiagPart ε g).PosDef :=
      p.1 ▸ by simp [blockDiagPart_eq, ← inv_mat, p, PosDef.add, PosDef.smul]
    suffices ‖weightMinors v (blockDiagPart ε g)‖ ≤ ‖_ * weightMinors (paramAddRho l) g *
      weightMinors v g⁻¹‖ by simpa [v, principalMinor_of_forall, ↓weightMinors_add_ite,
      weightMinors_neg, weightMinors_unitary_inv, q.isAccretive, field]
    obtain ⟨⟨⟩, ⟨B⟩⟩ := hg.mono hc, Finite.exists_le (|paramAddRho l| ⊔ |v|)
    norm_cast at *
    simp_all [abs_le, jacobi_complementary_minor, weightMinors_eq_det_zpow_mul_prod _ (-B) B,
      mul_assoc, ← prod_mul_distrib]
    gcongr
    grw [← fischer_inequality p.posSemidef (e := fun _ ↦ not_not), principalMinor_compl]; simp
    apply (fischer_inequality q.posSemidef ..).trans_eq
      congr(_ * ‖$(ext fun _ _ ↦ ite_eq_left _).det‖)
    repeat grind [paramAddRho]
  obtain ⟨I, k, z, ⟨p⟩⟩ := Integrable.of_integral_ne_zero (kTypeNormSq_pos l.lowestKType).ne',
    exists_polar g
  simp [*, by simpa using dsCoeff_polar hg k 1 p, ← maxCompactU.coe_inv]
  grw [norm_integral_le_of_norm_le (((I.comp_mul_left k).add I).div_const (2 * √(‖(blockDiagPart ε
    g).det‖ ^ c))) (.of_forall fun x ↦ ?_), integral_div, integral_add' integrable_of_compactSpace,
    ← integral_mul_left_eq_self _ k⁻¹, ← div_div] <;> simp [field, *, div_self_le_one]
  grw [← mul_rotate, two_mul_le_add_sq, sqrt_le_iff.2]; swap; simpa [← mem_maxCompactU] using
      d (x⁻¹ *
    z * x) (by simp [maxCompactU.coe_inv, p.conjTranspose_mul_mul_same, mulVec_injective_of_isUnit])
  repeat simp [← mem_maxCompactU]
```

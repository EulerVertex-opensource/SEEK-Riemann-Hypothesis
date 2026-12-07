---
type: lemma
title: "The definite real Weil action on Schur coefficient vectors"
status: draft
source:
  kind: note
depends_on: [grh_real_pair_weil_poly_vector, grh_eval_schur_coeff_poly, grh_schur_mul_right, grh_schur_mul_left, grh_is_vacuum_ext]
uses_definitions: [grh_weyl_index, grh_real_pair_weil, grh_schur_coeff_poly, grh_conj_weyl_matrix, grh_conj_weyl_rep, grh_weyl_rep, grh_schur_det_exp, grh_fits_ranks]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realPairWeil_schurCoeffPoly"
  module: "Lib.Weil.CompactLift.BranchingPeriod"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/BranchingPeriod.lean"
  lines: "110-120"
  statement_hash: "fe301cacd094"
  proof_hash: "1ab1ba959b8f"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place, and let $`\Phi`$ be its set of infinite places. Let $`n,n'`$ be finite index sets, with $`r=|n|`$ and $`r'=|n'|`$. Fix $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$ and $`e_b,e\colon\Phi\to\mathbb Z`$. Assume that $`r< r'`$, that $`\kappa_\tau(h)=0`$ for every $`\tau\in\Phi`$ and $`h\in\mathbb N`$ with $`r< h< r'`$, and that $`e_\tau=(e_b)_\tau+\kappa_\tau(r)`$ for every $`\tau`$, with the natural number viewed as an integer.

For $`m=n`$ or $`n'`$, write $`I_{m,\kappa}`$ for the [index set](../definitions/grh_weyl_index.md) of families choosing at each $`\tau`$ a filling from the fixed standard tableau set with rows indexed by $`m`$ and $`\kappa_\tau(h)`$ columns of each height $`h<|m|`$. Write $`S_\kappa`$ for the Schur matrix in these coordinates. For a row $`A\in\mathbb C^{I_{n',\kappa}}`$ and a column $`\xi\in\mathbb C^{I_{n,\kappa}}`$, set $`P_{A,\xi}(Z)=A S_\kappa(Z)\xi`$, where $`Z=(Z_\tau)_{\tau\in\Phi}`$ consists of generic $`n'\times n`$ matrices and the pairing is bilinear. In the all-positive pair Fock model, write $`v_P`$ for the polynomial vector attached to $`P`$, given by $`v_P(w)=P(\overline w)\exp(-\|w\|^2/2)`$ on the space of complex matrix families, with $`\|w\|^2`$ the sum of squared moduli of all entries.

For a family $`g`$ of unitary matrices of a fixed size indexed by $`n`$ or $`n'`$, and $`a\colon\Phi\to\mathbb Z`$, put
```math
\overline\rho_{\kappa,a}(g)=\left(\prod_{\tau\in\Phi}\det(\overline{g_\tau})^{a_\tau}\right)S_\kappa(\overline g),
```
where the bar denotes entrywise conjugation. This is the [matrix](../definitions/grh_conj_weyl_matrix.md) of $`\overline\rho_{\kappa,a}(g)`$ in the Weyl basis, and its action on columns is the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) $`\overline\rho_{\kappa,a}`$. For every $`e_a\colon\Phi\to\mathbb Z`$, every $`x\in\prod_{\tau\in\Phi}U(n)`$ and $`y\in\prod_{\tau\in\Phi}U(n')`$ for the standard positive Hermitian forms, and every $`A\in\mathbb C^{I_{n',\kappa}}`$ and $`\xi\in\mathbb C^{I_{n,\kappa}}`$, the [real pair Weil representation](../definitions/grh_real_pair_weil.md) $`\omega^\infty_{e_a,e_b}`$ of weights $`(e_a,e_b)`$ satisfies
```math
\omega^\infty_{e_a,e_b}(x,y)v_{P_{A,\xi}}
= v_{P_{\,A \overline\rho_{\kappa,e_a}(y^{-1}),\, \overline\rho_{\kappa,e}(x)\xi}}.
```

## Proof

Write $`P=P_{A,\xi}`$. Every matrix commutes with the identity sign matrix, so $`x`$ and $`y`$ satisfy both block-diagonal hypotheses of [the archimedean Weil action on polynomial vectors](grh_real_pair_weil_poly_vector.md). For the positive sign, each principal minor in that formula is the full determinant, and the opposite-sign counts are zero. For the negative sign, the principal minors are empty and equal to $`1`$. Thus the scalar in the formula is
```math
D=\prod_{\tau\in\Phi}\det(y_\tau)^{(e_a)_\tau}\det(x_\tau)^{-(e_b)_\tau}.
```
The same formula gives $`\omega^\infty_{e_a,e_b}(x,y)v_P=Dv_Q`$, where $`Q`$ is obtained by a polynomial substitution that fixes constants. At a place $`\tau`$, for $`b\in n'`$ and $`c\in n`$, the substitution sends $`Z_{\tau,bc}`$ to
```math
\sum_{i\in n'}\sum_{j\in n}(y_\tau)_{ib}(x_\tau^{-1})_{cj}Z_{\tau,ij}
= (y_\tau^{\mathsf T}Z_\tau(x_\tau^{-1})^{\mathsf T})_{bc}.
```
For a unitary matrix $`u`$, $`u^{-1}=\overline u^{\mathsf T}`$, so $`\overline{u^{-1}}=u^{\mathsf T}`$. Set $`L_\tau=\overline{y_\tau^{-1}}=y_\tau^{\mathsf T}`$ and $`R_\tau=\overline{x_\tau}=(x_\tau^{-1})^{\mathsf T}`$. For every complex matrix family $`z`$, evaluation of the substitution gives $`Q(z)=P(LzR)`$, with products taken place by place. By [evaluation of the Schur coefficient polynomial](grh_eval_schur_coeff_poly.md), this equals $`A S_\kappa(LzR)\xi`$.

The lift-weight hypotheses imply that $`n'`$ [fits](../definitions/grh_fits_ranks.md) $`n`$ for $`\kappa`$, since $`r< r'`$ gives the weak rank inequality and the required intermediate values of $`\kappa`$ vanish. They also give $`d_\tau=e^{\mathrm{sch}}_\tau=\kappa_\tau(r)`$, the [Schur determinant exponent](../definitions/grh_schur_det_exp.md). Apply [left multiplication of Schur matrices](grh_schur_mul_left.md) to $`L(zR)`$ and [right multiplication of Schur matrices](grh_schur_mul_right.md) to $`zR`$. The result is
```math
S_\kappa(LzR)=\left(\prod_{\tau\in\Phi}\det(R_\tau)^{d_\tau}\right)S_\kappa(L)S_\kappa(z)S_\kappa(R).
```
Here $`\det(L_\tau)=\det(y_\tau)`$ and $`\det(R_\tau)=\det(x_\tau)^{-1}`$ by transpose invariance of the determinant and the unitary identities. These determinants are nonzero. Consequently, multiplying the scalar from right Schur multiplication by $`D`$ gives
```math
D\prod_{\tau\in\Phi}\det(R_\tau)^{d_\tau}
=\left(\prod_{\tau\in\Phi}\det(L_\tau)^{(e_a)_\tau}\right)
 \left(\prod_{\tau\in\Phi}\det(R_\tau)^{e_\tau}\right),
```
where the exponents on the right use $`e_\tau=(e_b)_\tau+d_\tau`$. By associativity of matrix multiplication and bilinearity, the two products of determinant powers can now be placed on the left row and the right column, respectively. Thus
```math
D Q(z)=\bigl(A \overline\rho_{\kappa,e_a}(y^{-1})\bigr)S_\kappa(z)\bigl(\overline\rho_{\kappa,e}(x)\xi\bigr).
```
By [evaluation of the Schur coefficient polynomial](./grh_eval_schur_coeff_poly.md) again, the right side is the evaluation of the claimed coefficient polynomial at $`z`$. Evaluate this identity at $`z=\overline w`$ and multiply by $`\exp(-\|w\|^2/2)`$. The resulting identity is equality of the two Fock vectors at every $`w`$, so [pointwise extensionality of the vacuum model](grh_is_vacuum_ext.md) gives their equality in the model.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/BranchingPeriod.lean#L110-L120)

```lean
/-- For definite signs and κ satisfying `IsLiftWeight`, the real Weil representation of weights ea,
eb at (x,y) sends the Fock vector of Aᵀ S_κ(z) ξ to that with A·conjWeylMatrix(y⁻¹) (twist ea) and
conjWeylRep(x)ξ (twist eb + `schurDetExp`) in place of A, ξ. -/
lemma realPairWeil_schurCoeffPoly {ea} x y (A : WeylIndex n' κ → ℂ) (ξ : WeylIndex n κ → ℂ) :
  realPairWeil (s := 1) (s' := 1) ea eb (x, y)
  (schurCoeffPoly A ξ) = schurCoeffPoly (A ᵥ* conjWeylMatrix κ ea y⁻¹) (conjWeylRep κ e x ξ) := by
  obtain ⟨⟨_, ⟨⟩⟩, h, l, ⟨⟩⟩ := inv_surjective x, id hκ; ext
  simp [-smul_mulVec, realPairWeil_polyVector, ↓aeval_def, ← eval_assoc, eval_schurCoeffPoly hκ,
    conjWeylRep, weylRep, -map_inv, mul_smul, coe_map_conj_inv_eq_transpose,
    Units.smul_def, -val_map_apply, _root_.zpow_add, -det_transpose,
    -map_smul, h, dotProduct_mulVec, ← by simpa [schurDetExp, l] using schur_mul_right h (R := ℂ)]
  simp [vecMul_smul, field, ← submatrix_id_id (_ * _), submatrix, mul_apply, mul_sum, mul_comm]
```

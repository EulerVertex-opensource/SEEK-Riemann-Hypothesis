---
type: lemma
title: "Hecke polynomial sums on the two factors of the Weil representation at a split place"
status: draft
source:
  kind: note
depends_on: [grh_name_box_indicator, grh_pair_weil_name_on, grh_smul_name, grh_det_on_eq_prod, grh_char_unramified_at_upsilon, grh_q_binomial_submodule, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_name, grh_residue_datum, grh_trivial_hecke, grh_hecke_poly_coeff, grh_pair_weil, grh_basic_coset_rep, grh_frob_value, grh_space_char, grh_at_unif, grh_mat_to_vec, grh_aut_char, grh_weil_data, grh_space_2, grh_proj_on, grh_det_on_2, grh_gf_at_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sum_heckePolyCoeff_smul_pairWeil"
  module: "Lib.Weil.Unramified.HeckeTransfer"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/HeckeTransfer.lean"
  lines: "61-77"
  statement_hash: "c681d6610b84"
  proof_hash: "e9af36b17999"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, and let $`n`$ and $`m`$ be finite index sets. Fix a finite place $`w`$ of $`E`$ and characters $`a,b\in\widehat{[U(1)]}`$, the [continuous circle-valued characters of the norm-one adeles](../definitions/grh_aut_char.md) that are trivial on the rational norm-one points. Assume that the finite parts of the base changes of $`a`$ and $`b`$ are unramified at $`w`$, meaning that each is trivial on the local units embedded at $`w`$. Assume also that $`w`$ is split, so $`\bar w\ne w`$.

Equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, with splitting character $`\upsilon`$. Let $`s:n\to\mathbb Z^\times`$ and $`t:m\to\mathbb Z^\times`$ be sign vectors, and let $`S`$ and $`T`$ be the corresponding [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,m,t)`$. Put $`V=\mathrm{Hom}(S,T)`$ and take $`f\in\mathcal S(V)`$ such that $`P^{\{w\}}_Vf=f`$, where $`P^{\{w\}}_V`$ is the [finite-place averaging operator](../definitions/grh_proj_on.md). Write $`\rho=\omega_{a,b}`$ for the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) on $`\mathcal S(V)`$, and write $`\mathcal N_{\{w\}}(\Psi)`$ for the [naming operator](../definitions/grh_name.md) attached to a complex-valued function $`\Psi`$ on finite adelic $`m\times n`$ matrices.

Let $`k_w`$ be the residue field at $`w`$, $`q=|k_w|`$, and $`\varpi_w`$ the chosen local uniformizer. Let $`\chi_{a,|n|}=a^{\mathrm{BC}}\upsilon^{-|n|}`$ and $`\chi_{b,|m|}=b^{\mathrm{BC}}\upsilon^{-|m|}`$ be the [twisted base changes](../definitions/grh_space_char.md), where $`a^{\mathrm{BC}}(z)=a(z/\bar z)`$ and likewise for $`b`$. Define the [Frobenius values](../definitions/grh_frob_value.md) $`\nu_a=\chi_{a,|n|}(\varpi_w)(\sqrt q)^{|n|}`$ and $`\nu_b=\chi_{b,|m|}(\varpi_w)(\sqrt q)^{|m|}`$, evaluating at the idele equal to $`\varpi_w`$ at $`w`$ and $`1`$ elsewhere. For a subspace $`U`$ of $`k_w^m`$ or $`k_w^n`$, write $`g_U`$ for the [basic coset representative](../definitions/grh_basic_coset_rep.md), a chosen local general linear matrix. It is integral, $`\varpi_w g_U^{-1}`$ is integral, its determinant has order $`\dim_{k_w}U`$, and its reduction has kernel $`U`$. Write $`\iota_w`$ for the split-place embedding in the finite adelic unitary group in the appropriate size. Its $`w`$-component is the input matrix, and its components outside $`\{w,\bar w\}`$ are the identity. In each argument of $`\rho`$, the inner pairs give the archimedean and finite components of the $`S`$ and $`T`$ factors, respectively.

For every $`X\in\mathbb C`$, let $`c_X(U)=(-X)^{\dim_{k_w}U}q^{\binom{\dim_{k_w}U}{2}}`$ be the [Hecke polynomial coefficient](../definitions/grh_hecke_poly_coeff.md). For $`d\in\mathbb N`$ and $`c\in\mathbb C`$, define $`N_X(d,c)=\mathcal N_{\{w\}}(\Psi_{d,c})f`$, where $`\Psi_{d,c}(x)=0`$ if the $`w`$-component $`x_w`$ has a nonintegral entry. Otherwise, writing $`\widetilde x_w`$ for its entrywise reduction, set

```math
\Psi_{d,c}(x)=\prod_{\ell=0}^{d\mathbin{\dot-}\mathrm{rank}_{k_w}(\widetilde x_w)-1}(1-q^\ell Xc).
```

Here $`\dot-`$ is truncated natural subtraction, and the product has one factor for each natural number $`\ell< d\mathbin{\dot-}\mathrm{rank}_{k_w}(\widetilde x_w)`$, so it is $`1`$ when this bound is zero. Then both identities hold:

```math
\sum_{U\le k_w^m} c_X(U)\,\rho\bigl((1,1),(1,\iota_w(g_U^{\mathsf T}))\bigr)f
=N_X(|m|,\nu_a),
```

```math
\sum_{U\le k_w^n} c_X(U)\,\rho\bigl((1,\iota_w(g_U^{-1})),(1,1)\bigr)f
=N_X(|n|,\nu_b).
```

## Proof

Write $`A=\{w\}`$ and let $`B(x)`$ be the indicator that every entry of $`x_w`$ lies in the local ring of integers. By the membership criterion for the integral box and the integrality of the product of a finite adele with the idempotent of a set of places, this is the integral-box indicator $`\mathbf 1_{\Lambda_A}`$ on the matrix coordinates. The set $`A`$ is disjoint from its conjugate because $`w`$ is split. Thus [the naming of the adelic projection by the integral-box indicator](grh_name_box_indicator.md) and the fixed-vector hypothesis give $`f=\mathcal N_{\{w\}}(B)f`$. As the integral-box indicator on the finite index set $`m\times n`$, the function $`B`$ is Schwartz–Bruhat above $`A`$ by part 2 of [completeness of the vacuum model and Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md). Each embedded local matrix used in the sums is supported on $`A\cup\bar A`$ by the support of the split-place embedding, and the identity is supported there as well. These facts give the hypotheses of [the finite adelic action of the twisted Weil representation on a Schwartz–Bruhat name](grh_pair_weil_name_on.md).

For finite group elements $`g`$ and $`h`$ in the $`S`$ and $`T`$ factors, respectively, this action formula expresses $`\rho((1,g),(1,h))f`$ as the name, evaluated on $`f`$, of $`x\mapsto B(h^{-1}xg)`$ multiplied by the scalar

```math
\frac{\chi_{a,|n|}(D_h)}{\chi_{b,|m|}(D_g)}\,
\frac{(\sqrt{|D_g|_{\mathbb A}})^{|m|}}{(\sqrt{|D_h|_{\mathbb A}})^{|n|}},
```

where $`D_g=\det_A(g)`$ and $`D_h=\det_A(h)`$ are the [determinant ideles supported](../definitions/grh_det_on_2.md) on $`A`$, and $`|\cdot|_{\mathbb A}`$ is the idele norm. Here the characters are the twisted base changes $`\chi_{a,|n|}`$ and $`\chi_{b,|m|}`$. By [the factorization of the determinant idele](grh_det_on_eq_prod.md) for the singleton $`A`$, each determinant idele has its indicated local determinant at $`w`$ and $`1`$ elsewhere. The local component of $`\iota_w`$ follows by evaluating at $`w`$ the two factors in its definition: the first factor has component the input matrix at $`w`$ by definition, and the conjugate transpose of a local adelic matrix is the identity away from the conjugate place. The latter factor contributes the identity at $`w`$ because $`\bar w\ne w`$. Transposition preserves the determinant, and inversion inverts it.

The splitting character is unramified at $`w`$ by [the unramifiedness of the splitting character at every finite place](grh_char_unramified_at_upsilon.md). Together with the hypotheses on $`a`$ and $`b`$, this makes both $`\chi_{a,|n|}`$ and $`\chi_{b,|m|}`$ trivial on the local units. For a local element of order $`r\in\mathbb Z`$, its associated idele therefore has character value $`\chi(\varpi_w)^r`$, as in the evaluation of an unramified Hecke character on a local idele. Its adelic absolute value is $`q^{-r}`$ by the absolute value of an idele supported at one finite place and the norm of a nonzero element in a finite-place completion. Indeed, the chosen uniformizer has multiplicative valuation $`\exp(-1)`$ by the valuation of the chosen uniformizer, so an element of order $`r`$ has valuation $`\exp(-r)`$. For $`j=\dim_{k_w}U`$, the definition of $`g_U`$ gives $`\mathrm{ord}_w(\det g_U)=j`$. In the first sum $`D_g=1`$ and $`D_h`$ has order $`j`$, giving the scalar $`\chi_{a,|n|}(\varpi_w)^j q^{j|n|/2}=\nu_a^j`$. In the second sum $`D_h=1`$ and $`D_g`$ has order $`-j`$, giving $`\chi_{b,|m|}(\varpi_w)^j q^{j|m|/2}=\nu_b^j`$. The character values are nonzero and $`q>0`$, so these evaluations use ordinary division. Multiplying by $`c_X(U)`$ gives $`c_{X\nu_a}(U)`$ in the first sum and $`c_{X\nu_b}(U)`$ in the second.

We claim that for any basic coset representative $`g=g_U`$ (with $`U`$ a subspace of $`k_w^m`$ or $`k_w^n`$) and any matrix $`Y`$ over $`E_w`$ with the matching number of columns, $`Yg^{-1}`$ is integral if and only if $`Y`$ is integral and $`U\le\ker(\widetilde Y)`$, where $`\widetilde Y`$ denotes the entrywise reduction of $`Y`$ modulo $`\varpi_w`$. Recall from the definition of $`g_U`$ that $`g`$ and $`C=\varpi_w g^{-1}`$ are both integral and that $`\ker(\widetilde g)=U`$. If $`Yg^{-1}`$ is integral, then $`Y=(Yg^{-1})g`$ is a product of integral matrices and hence integral; reducing modulo $`\varpi_w`$ gives $`\widetilde Y=\widetilde{Yg^{-1}}\,\widetilde g`$, so $`U=\ker(\widetilde g)\le\ker(\widetilde Y)`$. Conversely, suppose $`Y`$ is integral and $`U\le\ker(\widetilde Y)`$. Since $`g`$ and $`C`$ are integral and $`gC=\varpi_w I`$, reducing modulo $`\varpi_w`$ yields $`\widetilde g\,\widetilde C=0`$, so every column of $`\widetilde C`$ lies in $`\ker(\widetilde g)=U\le\ker(\widetilde Y)`$. Therefore $`\widetilde{YC}=\widetilde Y\,\widetilde C=0`$, meaning that every entry of $`YC=\varpi_w(Yg^{-1})`$ has valuation strictly less than $`1`$ and is thus divisible by $`\varpi_w`$ in $`\mathcal O_w`$; dividing by $`\varpi_w`$ shows that $`Yg^{-1}`$ is integral.

For the first sum, the transformed indicator is $`1`$ exactly when $`(g_U^{\mathsf T})^{-1}x_w`$ is integral, which by transposition is equivalent to $`x_w^{\mathsf T}g_U^{-1}`$ being integral. Applying the claim with $`Y=x_w^{\mathsf T}`$ shows that this holds if and only if $`x_w`$ is integral and $`U\le\ker(\widetilde x_w^{\mathsf T})`$. For the second sum, the transformed indicator is $`1`$ exactly when $`x_wg_U^{-1}`$ is integral; applying the claim with $`Y=x_w`$ gives the equivalent conditions that $`x_w`$ is integral and $`U\le\ker(\widetilde x_w)`$.

The naming map and evaluation at $`f`$ are complex-linear, so each sum is the name evaluated on $`f`$ of the corresponding finite sum of weighted indicators. At a nonintegral $`x_w`$, every indicator vanishes. At an integral $`x_w`$, the first sum of functions runs over all subspaces of $`W=\ker(\widetilde x_w^{\mathsf T})`$ with parameter $`Y=X\nu_a`$, and the second runs over all subspaces of $`W=\ker(\widetilde x_w)`$ with parameter $`Y=X\nu_b`$. The $`q`$-binomial [theorem for subspaces](grh_q_binomial_submodule.md), with $`|k_w|=q`$ by the cardinality of the residue field, gives in each case

```math
\sum_{U\le W}c_Y(U)=\prod_{0\le\ell<\dim_{k_w}W}(1-q^\ell Y).
```

By the nullity formula for a matrix with finitely many columns and invariance of rank under transpose, the kernel dimension in the first case is $`|m|\mathbin{\dot-}\mathrm{rank}_{k_w}(\widetilde x_w)`$, and in the second it is $`|n|\mathbin{\dot-}\mathrm{rank}_{k_w}(\widetilde x_w)`$. Hence the two functions agree at every point with $`\Psi_{|m|,\nu_a}`$ and $`\Psi_{|n|,\nu_b}`$, respectively. Applying their naming operators to $`f`$ gives the two claimed identities.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/HeckeTransfer.lean#L61-L77)

```lean
/-- Let w be split, f vacuum at w, a, b unramified there. The Hecke sum at X of U(T), or U(S),
sends f to f named at w by `trivialHecke`(d − rk(x mod w), νX) on integral x; (d, ν) = (m,
a.frobValue n w), or (n, b.frobValue m w) (`AutChar.frobValue`). -/
lemma sum_heckePolyCoeff_smul_pairWeil X : let N d c :=
    (name _ {w} (residueDatum (fun _ ↦ w) fun x ↦ trivialHecke w.q (d - (x ()).rank)
    (X * c)) f); ∑ U, heckePolyCoeff X U • pairWeil S T a b ((1, 1), 1, atSplit hw (transposeGL
    (basicCosetRep U))) f = N (card m) (a.frobValue n w) ∧ ∑ U, heckePolyCoeff X U • pairWeil S T a
    b ((1, atSplit hw (basicCosetRep U)⁻¹), 1, 1) f = N (card n) (b.frobValue m w) := by
  nth_rw 2 3 [← hf]
  simp (disch := simp [*]) only [← name_boxIndicator, pairWeil_name_on, smul_name,
    ← _root_.sum_apply, ← map_sum, ← coe_singleton, detOn_eq_prod, frobValue, AutChar.spaceChar]
  constructor <;> congr with <;> simp [*, apply_locFullIdele, atUnif, ideleAbs_locFullIdele,
    charUnramifiedAt_upsilon, norm_locField_eq_q_zpow, basicCosetRep_spec, (basicCosetRep_spec
    _).1.2, -coe_units_inv, Real.sqrt_eq_rpow, ← Real.rpow_pow_comm, mem_integralBox,
    Real.inv_rpow, idem_mul_mem_Ô, ← evalAt_apply, matToVec, RingHom.map_matrix_mul, ite_and,
    ← transpose_apply (_ * Matrix.map _ _), -transpose_apply, @forall_comm m, ← card_ResField,
    residueDatum, v_mul_inv_le_one_iff
    (basicCosetRep_spec _).1, -rank_transpose, -mulVecLin_transpose, sum_filter, ↓card_sub_rank,
    ← rank_transpose (.map _ _), ← q_binomial_submodule, atSplit, Gf.atPlace, evalAt_star_locGL,
    ← GeneralLinearGroup.val_map_apply, -Units.coe_star] <;> congr! 3 <;> ring
```

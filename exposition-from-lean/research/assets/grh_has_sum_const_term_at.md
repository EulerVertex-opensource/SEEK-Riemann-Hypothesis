---
type: lemma
title: "The sum of the rational-vector contributions to the theta constant term"
status: draft
source:
  kind: note
depends_on: [grh_const_term_at_eq_integral, grh_space_norm_apply_le, grh_u3f1_apply, grh_gap_source_term_radical_elt, grh_gap_tsum_enorm_mixed_term_le, grh_gap_has_sum_theta_mixed_term, grh_source_term_eq_adapted_mixed_term, grh_continuous_pair_weil]
uses_definitions: [grh_const_term_at, grh_pair_theta, grh_line_radical, grh_radical_measure, grh_theta_term, grh_weil_data, grh_subgroup_qms, grh_pair_weil, grh_adapted_hom_basis, grh_mat_to_vec]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "hasSum_constTermAt"
  module: "Lib.SiegelWeil.Tower.ConstantTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Tower/ConstantTerm.lean"
  lines: "38-45"
  statement_hash: "50aefc830c36"
  proof_hash: "68f320839422"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n',r`$ be finite index sets with sign functions $`s,s',t`$ taking values in $`\mathbb Z^\times=\{\pm1\}`$. Let $`W,W',V`$ be the corresponding pointed Hermitian spaces over $`E`$. Thus each space $`S`$ has a rational Gram matrix $`J_S`$ and an adelic frame $`P_S`$ for which $`P_S^*J_{S,\mathbb A}P_S`$ is the diagonal sign matrix at every infinite place and the identity at the finite adeles. Here $`\mathbb A=\mathbb A_E`$, the subscript $`\mathbb A`$ denotes entrywise diagonal embedding, and $`*`$ denotes conjugate transpose.

Fix a splitting $`A`$ of $`W'`$ over $`W`$ indexed by the singleton $`\mathbf 1`$, and fix continuous circle-valued characters $`a,b`$ of the adelic norm-one group that are trivial on its rational points. For every $`f\in\mathcal S(\mathrm{Hom}(W',V))`$, where $`\mathcal S`$ is the Weil model, write $`X_x`$ for the single column with entries $`x\in E^r`$. The [contribution](../definitions/grh_const_term_at.md) $`\mathrm{CT}_A(X_x,f)`$ is zero if $`X_x^*J_VX_x\ne0`$. If $`X_x^*J_VX_x=0`$, it is the mean of the split [theta term](../definitions/grh_theta_term.md) $`\theta^A_{1,1}(X_x;\mathsf n_A(c,0),1)`$, for the target $`V`$, trivial characters and the vector $`f`$, against the normalized measure for the quotient of $`\mathrm{Mat}_{n,\mathbf 1}(\mathbb A)`$ by its diagonally embedded rational matrices.

Put $`Q=\mathrm{Mat}_{n,\mathbf 1}(\mathbb A)\times\mathrm{Mat}_{\mathbf 1,\mathbf 1}(\mathbb A)`$. Let $`\mu=\nu^{\mathrm{rad}}_n`$ be the [product measure for the constant term](../definitions/grh_radical_measure.md), the product on $`Q`$ of the two normalized quotient measures, realized on the ambient matrix spaces by [cutoff-weighted measures](../definitions/grh_subgroup_qms.md). For $`q=(c,d)`$, the [radical element](../definitions/grh_line_radical.md) $`g_q=\mathsf n_A(q)`$ is the unipotent radical element of the stabilizer of the isotropic frame at the standard coordinates $`(P_W^{-1}c,2d)`$. Then the family $`\bigl(\mathrm{CT}_A(X_x,f)\bigr)_{x\in E^r}`$ has unordered sum
```math
\int_Q \theta^{W',V}_{a,b}(f)(g_q,1)\,d\mu(q),
```
where $`\theta^{W',V}_{a,b}`$ is the [pair theta kernel](../definitions/grh_pair_theta.md) and $`1`$ in the kernel argument is the identity of the adelic unitary group of $`V`$. The sum is the limit of the finite partial sums directed by inclusion.

## Proof

Write $`F_q=\omega_{a,b}(g_q,1)f`$, with $`\omega_{a,b}`$ the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md), and $`H=\mathrm{Hom}(W,V)`$, $`H'=\mathrm{Hom}(W',V)`$. Let $`Y_x=P_V^{-1}(X_x)_{\mathbb A}`$. With $`S_y`$ the mixed-model map $`h\mapsto h[y]_{A,V}`$ along the source splitting and $`\theta_H`$ the theta functional of $`H`$, the definition of the theta term gives the integrand
```math
u_x(q)=\theta_H(S_{Y_x}F_q).
```
The [integral formula for the constant-term contribution](grh_const_term_at_eq_integral.md) gives $`\mathrm{CT}_A(X_x,f)=\int_Q u_x\,d\mu`$ for every $`x`$, including the case $`X_x^*J_VX_x\ne0`$.

Each $`u_x`$ is continuous. The map $`q=(c,d)\mapsto(P_W^{-1}c,2d)`$ is continuous by the continuity of matrix operations over the topological ring $`\mathbb A`$. The adelic unitary group $`G(E,s')`$ carries the subspace topology induced by $`g\mapsto(g,g^{-1})`$ into the ambient matrix spaces at the infinite places and the finite adeles. Write $`C=P_W^{-1}c`$ and $`Z=2d`$ for the standard radical coordinates of $`g_q`$. Both its matrix and its inverse $`J_{s',\mathbb A}g_q^*J_{s',\mathbb A}`$ (since $`g_q^*J_{s',\mathbb A}g_q=J_{s',\mathbb A}`$ and $`J_{s',\mathbb A}^2=I_{n'}`$) are polynomial in $`(C,Z)`$ and their adjoints, so $`q\mapsto g_q`$ is continuous. By [joint continuity of the determinant-twisted Weil representation](grh_continuous_pair_weil.md) (with the second group element fixed at $`1`$ and the vector fixed at $`f`$), $`q\mapsto F_q`$ is continuous, and $`S_{Y_x}`$ and $`\theta_H`$ are bounded linear maps. In particular, each $`u_x`$ is measurable.

To bound $`u_x`$ uniformly in $`q`$, apply the [formula for the source term of a radical translate](grh_gap_source_term_radical_elt.md) with radical inputs $`C=P_W^{-1}c`$ and $`Z=2d`$. It expresses $`S_{Y_x}F_q`$ as a scalar of modulus one times $`\rho_H(v)S_{Y_x}f`$, where $`v`$ is the vector of entries of $`Y_x C^*J_{s,\mathbb A}`$ and $`\rho_H`$ is the Heisenberg operator on the model of $`H`$. The scalar has modulus one because it is a value of the circle-valued standard additive character. By the definitions of the theta functional and model evaluation, $`\theta_H(h)=h(0)`$. Evaluating the [pointwise formula for the Heisenberg action](grh_u3f1_apply.md) at $`0`$, where the Heisenberg bicharacter equals $`1`$, gives $`\theta_H(\rho_H(v)h)=h(v)`$. Thus the [pointwise bound by the norm of the theta functional](grh_space_norm_apply_le.md) yields
```math
|u_x(q)|\le \|\theta_H\|\,\|S_{Y_x}f\|.
```
Let $`D=\mathrm{Hom}(A,V)`$ be the splitting of $`H'`$ over $`H`$ indexed by $`r\times\mathbf 1`$ induced by $`A`$, with zero term $`Z_D`$, standard-coordinate $`l`$-frame $`\tilde\ell_D`$, and mixed-model terms $`Z_D(w)h=Z_D(\rho_{H'}(\tilde\ell_D w)h)`$ for $`w\in\mathbb A^{r\times\mathbf 1}`$ and $`h\in\mathcal S(H')`$. Let $`B_V=(P_V^{-1})^*\otimes I_{\mathbf 1}`$ be the [adapted Hom basis matrix](../definitions/grh_adapted_hom_basis.md) on $`r\times\mathbf 1`$, and write $`\mathrm{vec}`$ for [the vectorization of a matrix](../definitions/grh_mat_to_vec.md). By [the source-term identity in adapted Hom coordinates](grh_source_term_eq_adapted_mixed_term.md), applied to $`A`$, $`V`$ and $`Y_x`$, we have $`S_{Y_x}=Z_D((B_V^{-1})^*\mathrm{vec}(Y_x))`$ as operators $`\mathcal S(H')\to\mathcal S(H)`$. Since $`B_V^{-1}=P_V^*\otimes I_{\mathbf 1}`$, its conjugate transpose is $`(B_V^{-1})^*=P_V\otimes I_{\mathbf 1}`$, which acts on any $`M\in\mathrm{Mat}_{r,\mathbf 1}(\mathbb A)`$ by
```math
\bigl((P_V\otimes I_{\mathbf 1})\mathrm{vec}(M)\bigr)(i,a)=\sum_{(j,b)\in r\times\mathbf 1}(P_V)_{ij}(I_{\mathbf 1})_{ab}M_{jb}=(P_VM)_{ia}=\mathrm{vec}(P_VM)(i,a).
```
Taking $`M=Y_x=P_V^{-1}(X_x)_{\mathbb A}`$ gives $`(B_V^{-1})^*\mathrm{vec}(Y_x)=\mathrm{vec}((X_x)_{\mathbb A})`$, the coordinatewise diagonal image of $`\mathrm{vec}(X_x)\in E^{r\times\mathbf 1}`$, and therefore
```math
S_{Y_x}=Z_D\bigl(\mathrm{vec}((X_x)_{\mathbb A})\bigr).
```
The map $`x\mapsto\mathrm{vec}(X_x)`$ is a bijection from $`E^r`$ onto $`E^{r\times\mathbf 1}`$ since the column index $`\mathbf 1`$ has one element. Consequently, applying the [absolute summability of the mixed terms over rational vectors](grh_gap_tsum_enorm_mixed_term_le.md) to the splitting $`D`$ and $`f`$ and reindexing along this bijection gives $`\sum_{x\in E^r}\|S_{Y_x}f\|<\infty`$. Set $`M_x=\|\theta_H\|\,\|S_{Y_x}f\|`$ and $`M=\sum_x M_x`$. The measure $`\mu`$ is a probability measure because each rational matrix subgroup has covolume one, so each of the two factor measures in $`\mu`$ has total mass one. Hence each $`u_x`$ is integrable and the constant function $`M`$ is integrable.

For fixed $`q`$, the identity $`S_{Y_x}=Z_D(\mathrm{vec}((X_x)_{\mathbb A}))`$ gives $`u_x(q)=\theta_H\bigl(Z_D(\rho_{H'}(\tilde\ell_D\mathrm{vec}((X_x)_{\mathbb A}))F_q)\bigr)`$. Applying the [theta expansion along the source splitting](grh_gap_has_sum_theta_mixed_term.md) to $`D`$ and $`F_q`$ and reindexing $`E^{r\times\mathbf 1}`$ by $`E^r`$ via the bijection $`x\mapsto\mathrm{vec}(X_x)`$ gives the pointwise unordered sum $`\sum_{x\in E^r} u_x(q)=\theta_{H'}(F_q)`$, which is the kernel $`\theta^{W',V}_{a,b}(f)(g_q,1)`$ on the right-hand side by definition. The field $`E`$ is countable and $`r`$ is finite, so take an increasing sequence of finite subsets exhausting $`E^r`$. The corresponding pointwise partial sums converge to the kernel and are bounded in absolute value by $`M`$. Dominated convergence therefore identifies the integral of the kernel with the limit of the integrals of those partial sums. Each such integral is the finite sum of the individual integrals. Moreover, $`\bigl|\int_Q u_x\,d\mu\bigr|\le M_x`$, so the family of individual integrals is absolutely summable and the limit along the exhaustion equals its unordered sum. Substituting the integral formula for $`\mathrm{CT}_A(X_x,f)`$ gives the asserted sum.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Tower/ConstantTerm.lean#L38-L45)

```lean
lemma hasSum_constTermAt {f} : HasSum (fun x ↦ constTermAt A (replicateCol _ x) f)
    (∫ q, pairTheta _ V a b f (lineRadical A q, 1) ∂radicalMeasure) := by
  simp_rw [constTermAt_eq_integral A a b, Splitting.thetaTerm]
  exact (piCongrRight fun _ ↦ funUnique ..).hasSum_iff.1 (hasSum_integral_of_dominated_convergence _
    (by fun_prop)
    (by simpa [↓sourceTerm_radicalElt, ↓sourceTerm_eq_mixedTerm] using fun _ ↦ .of_forall fun _ ↦
    norm_apply_le ..) (.of_forall fun _ ↦ ((summable_norm_mixedTerm ..).mul_left _).comp_injective
    uncurry_injective) (by simp) (.of_forall fun _ ↦ hasSum_theta_sourceTerm ..))
```

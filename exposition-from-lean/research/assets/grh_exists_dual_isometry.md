---
type: lemma
title: "Integral Gram isometry for complementary Weyl data"
status: draft
source:
  kind: note
depends_on: [grh_exists_int_duality_matrix, grh_diagram_weight_apply, grh_weyl_gram_pos_def, grh_scalar_of_commute_schur, grh_weyl_gram_mul_schur, grh_eval_weyl_kernel_perm_array, grh_fits_ranks_refl, grh_schur_mul_left, grh_eval_to_poly, grh_schur_square_part_mul_vec, grh_ext_weyl_eval, grh_to_poly_weyl_eval]
uses_definitions: [grh_weyl_index_fam, grh_weyl_gram, grh_weyl_eval, grh_perm_array, grh_schur_2, grh_weyl_rep, grh_rank_at, grh_det_pow_2, grh_square_part]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_dual_isometry"
  module: "Lib.GLn.Branching.Branching"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Branching/Branching.lean"
  lines: "102-120"
  statement_hash: "26f40a00e0ba"
  proof_hash: "fb6db2fc072f"
---

## Statement

Let $`\Phi`$ be a finite set, let $`n_\tau`$ be a finite row set for each $`\tau\in\Phi`$, and put $`N_\tau=|n_\tau|`$. Let $`\kappa,\kappa'\colon\Phi\to(\mathbb N\to\mathbb N)`$, and let $`e_\tau,e'_\tau\colon n_\tau\to\mathrm{Fin}(N_\tau)`$ be bijections, where $`\mathrm{Fin}(N_\tau)=\{0,\ldots,N_\tau-1\}`$. Assume that $`e'_\tau`$ is $`e_\tau`$ followed by reversal of the zero-based indices in $`\mathrm{Fin}(N_\tau)`$, and that

```math
\kappa'_\tau(h)=\kappa_\tau(N_\tau-h)\qquad(\tau\in\Phi,\ 1\le h< N_\tau).
```

For $`\lambda\in\{\kappa,\kappa'\}`$, write $`I_{n,\lambda}`$ for the finite set of [families of chosen standard fillings](../definitions/grh_weyl_index_fam.md) and $`G_{n,\lambda}`$ for its integral [Weyl Gram matrix](../definitions/grh_weyl_gram.md). Over a field $`R`$, let $`v_{\lambda,f}^{R}=b^{n,\lambda}(\delta_f)`$, the [vector of basis minor products](../definitions/grh_weyl_eval.md) evaluated at the [indicator array](../definitions/grh_perm_array.md) $`\delta_f`$, whose entry in row $`(\tau,a)`$ and column $`i\in\mathbb N`$ is $`1`$ if $`f_\tau(a)=i`$ and $`0`$ otherwise. Write $`S_\lambda(g)`$ for the [Schur matrix](../definitions/grh_schur_2.md) of a family of matrices $`g=(g_\tau)_\tau`$.

There exist integral matrices $`J\in\mathbb Z^{I_{n,\kappa}\times I_{n,\kappa'}}`$ and $`J'\in\mathbb Z^{I_{n,\kappa'}\times I_{n,\kappa}}`$ such that

```math
JJ'=1_{I_{n,\kappa}},\qquad J'J=1_{I_{n,\kappa'}},\qquad J^{\mathsf T}G_{n,\kappa} J=G_{n,\kappa'}.
```

For every characteristic-zero field $`R`$, let $`j`$ be the entrywise image of $`J`$ in $`R`$. Then

```math
jv_{\kappa',e}^{R}=v_{\kappa,e'}^{R},
```

and for every $`g\in\prod_{\tau\in\Phi}\mathrm{GL}(n_\tau,R)`$,

```math
S_\kappa\bigl((g_\tau^{-\mathsf T})_\tau\bigr)j
=\left(\prod_{\tau\in\Phi}\det(g_\tau)^{-\sum_{1\le h< N_\tau}\kappa_\tau(h)}\right)jS_{\kappa'}(g).
```

Here $`\mathrm{GL}(n_\tau,R)`$ consists of invertible matrices with rows and columns indexed by $`n_\tau`$. Empty sums are $`0`$ and empty products and empty determinants are $`1`$.

## Proof

Put $`d_\tau=\sum_{1\le h< N_\tau}\kappa_\tau(h)`$. On the indicated range, $`h\mapsto N_\tau-h`$ is an involution, so the reflection hypothesis gives $`\sum_{1\le h< N_\tau}\kappa'_\tau(h)=d_\tau`$. The same involution gives the reflection hypothesis with $`\kappa`$ and $`\kappa'`$ exchanged, and reversal of the enumerations is also involutive. These assertions include the case of empty ranges. For a family $`g`$ of invertible matrices, write $`\theta g=(g_\tau^{-\mathsf T})_\tau`$ and $`D(g)=\prod_\tau\det(g_\tau)^{d_\tau}`$. The map $`\theta`$ is a group automorphism with $`\theta^2=1`$, since inversion and transposition both reverse multiplication. The determinant identities give $`D(\theta g)=D(g)^{-1}`$, $`D(g^{\mathsf T})=D(g)`$, and $`D(gh)=D(g)D(h)`$.

Apply the [integral duality matrix for Schur evaluation vectors](grh_exists_int_duality_matrix.md) first to $`(e,e',\kappa,\kappa')`$ to obtain $`J'`$, and then to $`(e',e,\kappa',\kappa)`$ to obtain $`J`$. Fix a characteristic-zero field $`R`$ and write $`A(g)=S_\kappa(g)`$, $`B(g)=S_{\kappa'}(g)`$, $`v=v_{\kappa,e'}^R`$, and $`w=v_{\kappa',e}^R`$. In calculations over $`R`$, use $`J,J'`$ also for their entrywise images. By the [coordinate formula for the diagram weight](grh_diagram_weight_apply.md), the weight at $`(\tau,0)`$ is the sum over $`1\le h< N_\tau`$, so it is $`d_\tau`$ for either set of data. Every determinant in the two applications is a unit because the matrices are invertible. The two identities furnished by the lemma are therefore

```math
J'A(g)v=D(g)B(\theta g)w,\qquad JB(g)w=D(g)A(\theta g)v.
```

Taking $`g=1`$ and using that the Schur matrix of the identity family is the identity gives $`J'v=w`$ and $`Jw=v`$. Applying both identities successively gives

```math
JJ'A(g)v=D(g)D(\theta g)A(g)v=A(g)v,\qquad
J'JB(g)w=D(g)D(\theta g)B(g)w=B(g)w.
```

We first establish that linear maps out of either coordinate space are determined by the Schur orbit of the evaluation vector: for $`(\lambda,f)\in\{(\kappa,e'),(\kappa',e)\}`$, any free $`R`$-module $`M`$, and any $`R`$-linear maps $`L,L'\colon R^{I_{n,\lambda}}\to M`$ agreeing on $`S_\lambda(g)b^{n,\lambda}(\delta_f)`$ for every $`g\in\prod_{\tau\in\Phi}\mathrm{GL}(n_\tau,R)`$, one has $`L=L'`$. Indeed, let $`\Delta_n^1`$ be the [product of powers of block determinants](../definitions/grh_det_pow_2.md) with exponent $`1`$ at every $`\tau\in\Phi`$, and let $`\rho_\tau\colon\{0,\ldots,N_\tau-1\}\to n_\tau`$ be the fixed enumeration used in $`\Delta_n^1`$. Take any array $`y\colon(\coprod_{\tau\in\Phi}n_\tau)\times\mathbb N\to R`$ with $`\Delta_n^1(y)\ne 0`$. Then in the field $`R`$ each factor $`\det\bigl(y((\tau,\rho_\tau(a)),c)\bigr)_{0\le a,c< N_\tau}`$ is nonzero, so the $`N_\tau\times N_\tau`$ matrix formed by the first $`N_\tau`$ columns of block $`\tau`$ is invertible. Let $`y^{\square}=(y^{\square}_\tau)_{\tau\in\Phi}`$ be the $`f`$-indexed [square part](../definitions/grh_square_part.md) of $`y`$, whose $`(a,b)`$ entry is $`y((\tau,a),f_\tau(b))`$. Reindexing the rows of $`y^{\square}_\tau`$ by $`\rho_\tau`$ and its columns by $`f_\tau^{-1}`$ produces the matrix $`\bigl(y((\tau,\rho_\tau(a)),c)\bigr)_{0\le a,c< N_\tau}`$; since this is a simultaneous reindexing by $`\rho_\tau`$ followed by a column permutation, it changes the determinant only by a sign, so each $`y^{\square}_\tau`$ is invertible and $`y^{\square}\in\prod_{\tau\in\Phi}\mathrm{GL}(n_\tau,R)`$. By [the Schur matrix of the square part sending the permutation-array evaluation to the original evaluation](grh_schur_square_part_mul_vec.md), $`b^{n,\lambda}(y)=S_\lambda(y^{\square})b^{n,\lambda}(\delta_f)`$, whence $`L(b^{n,\lambda}(y))=L'(b^{n,\lambda}(y))`$. Because $`R`$ is a field of characteristic zero, $`R`$ is an integral domain and the entry set $`s=R`$ is infinite, so [Weyl evaluations with nonzero determinant product determine linear maps](grh_ext_weyl_eval.md), applied with $`s=R`$ and determinant exponents identically $`1`$, yields $`L=L'`$. Applying this principle to the coordinate spaces (which are free $`R`$-modules), with $`(\lambda,f)=(\kappa,e')`$ for $`JJ'`$ and $`1`$ and with $`(\lambda,f)=(\kappa',e)`$ for $`J'J`$ and $`1`$, gives $`JJ'=1`$ and $`J'J=1`$ over $`R`$. Matrix equality follows from equality of the induced linear maps by applying them to the coordinate vectors. Taking $`R=\mathbb C`$ and using injectivity of the entrywise integer cast gives the two integral inverse identities.

For fixed $`g`$, compare $`A(\theta g)J`$ and $`D(g)^{-1}JB(g)`$ on $`B(h)w`$ for every invertible family $`h`$. In equal ranks, [reflexivity of the rank-fit condition](grh_fits_ranks_refl.md) and [compatibility of Schur matrices with left multiplication](grh_schur_mul_left.md) give multiplicativity of $`A`$ and $`B`$. Thus the first map sends $`B(h)w`$ to $`D(h)A(\theta(gh))v`$. The second sends it to $`D(g)^{-1}JB(gh)w=D(g)^{-1}D(gh)A(\theta(gh))v`$, which is the same vector. The same determination of linear maps by the Schur orbit now gives

```math
A(\theta g)J=D(g)^{-1}JB(g).
```

Expanding the definition of the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md) $`\rho_{\kappa',-d}`$ identifies the right-hand side with $`J\rho_{\kappa',-d}(g)`$, the Schur matrix twisted by the determinant exponents $`-d_\tau`$. The field $`R`$ was arbitrary and the integral matrices were chosen before it.

To prove the Gram identity, work over $`\mathbb C`$ and put $`G=G_{n,\kappa}`$, $`G'=G_{n,\kappa'}`$, and $`H=J^{\mathsf T}GJ`$, with the integral matrices interpreted by entrywise cast. All transposes in the following calculation are ordinary transposes. By [adjointness of Schur matrices for the Weyl Gram form](grh_weyl_gram_mul_schur.md), $`GA(\theta g)=A(g^{-1})^{\mathsf T}G`$. Applying the intertwining identity at $`g^{\mathsf T}`$ also gives $`A(g^{-1})J=D(g)^{-1}JB(g^{\mathsf T})`$. Consequently,

```math
\begin{aligned}
HB(g)&=D(g)J^{\mathsf T}GA(\theta g)J\\
&=D(g)J^{\mathsf T}A(g^{-1})^{\mathsf T}GJ\\
&=B(g^{\mathsf T})^{\mathsf T}H.
\end{aligned}
```

The same Gram covariance lemma gives $`G'B(g)=B(g^{\mathsf T})^{\mathsf T}G'`$. By [positive definiteness of the Weyl Gram matrix](grh_weyl_gram_pos_def.md), $`G'`$ is invertible. Set $`T=(G')^{-1}H`$. Then $`G'TB(g)=B(g^{\mathsf T})^{\mathsf T}G'T=G'B(g)T`$, so $`T`$ commutes with $`B(g)`$ for every invertible family. In particular, it commutes for every family satisfying $`g_\tau^*g_\tau=1`$, since a square complex matrix with a left inverse is invertible. Thus [Schur's lemma for tuples of unitary matrices](grh_scalar_of_commute_schur.md), applied to $`\kappa'`$, gives $`T=c1`$ for some $`c\in\mathbb C`$, and hence $`H=cG'`$.

For either choice of data $`(\lambda,f)`$, let $`y=\delta_f`$ and $`u=b^{n,\lambda}(y)`$. [Evaluating the Weyl polynomial in Gram matrix coordinates](grh_eval_to_poly.md) for $`u`$ at $`y`$ identifies the resulting value with $`u^{\mathsf T}G_{n,\lambda} u`$. Since [the Gram polynomial of a Weyl evaluation vector is the Weyl kernel](grh_to_poly_weyl_eval.md), this is the Weyl kernel with parameter $`y`$ evaluated at $`y`$, which [equals](grh_eval_weyl_kernel_perm_array.md) $`1`$ on its defining permutation array. Use this first for $`v`$ and then for $`w`$. Since $`Jw=v`$,

```math
1=v^{\mathsf T}Gv=w^{\mathsf T}Hw=c\,w^{\mathsf T}G'w=c.
```

It follows that $`J^{\mathsf T}GJ=G'`$ over $`\mathbb C`$. Entrywise injectivity of the integer cast gives the integral Gram identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Branching/Branching.lean#L102-L120)

```lean
/-- Duality: for e' reversing the enumerations e and κ'_τ(h) = κ_τ(|n_τ|−h), 1≤h<|n_τ|, some
unimodular integer matrix J has JᵀG_κJ = G_κ' and, over characteristic zero fields, J ev_e =
ev_e' and S_κ(g^{−T})J = ∏det(g_τ)^{−Σ_{1≤i<|n_τ|}κ_τ(i)}·J·S_κ'(g) for invertible g.

Known result: Dual of a Weyl module by Jacobi's complementary minors; Cartan component. -/
lemma exists_dual_isometry : ∃ (J : Matrix ..) (J' :
  Matrix (WeylIndexFam n κ') (WeylIndexFam n κ) ℤ), J * J' = 1 ∧ J' * J = 1 ∧
  Jᵀ * weylGram n κ * J = weylGram n κ' ∧ ∀ R [Field R] [CharZero R], let j := J.map (@Int.cast R _)
  j *ᵥ weylEval n _ (permArray e) = weylEval n κ (permArray e') ∧ ∀ g : ∀ τ, GL (n τ) R, schur κ
    (fun τ ↦ (g τ)⁻¹.1ᵀ) * j = j * weylRep κ' (fun τ ↦ -(Ico 1 (rankAt n τ)).sum (κ τ ·)) g := by
  simp [← (map_injective (algebraMap _ ℂ).injective_int).eq_iff, -algebraMap_int_eq, -Nat.cast_sum]
  refine (exists_int_duality_matrix _ _ he hκ).elim fun K _ ↦ (exists_int_duality_matrix e' e
    (by bound) (by grind)).imp fun J H ↦ ⟨K, toLin'.injective (ext_schur_weylEval e' ?_),
    toLin'.injective (ext_schur_weylEval e ?_), (fun A ↦ ⟨?_, A⟩) fun R ↦ ⟨by simpa using H R 1,
    fun _ ↦ toLin'.injective (ext_schur_weylEval e ?_)⟩⟩ <;> simp +contextual [*, -he,
    sum_Ico_reflect, diagramWeight_apply, ← Ico_add_one_left_eq_Ioo, Units.smul_def]
  refine weylGram_posDef.isUnit.dvd.elim fun T q ↦ q.trans ?_
  obtain ⟨_, rfl⟩ := scalar_of_commute_schur (T := T) fun g h ↦
    weylGram_posDef.isUnit.mul_left_cancel (by simp [← q, weylGram_mul_schur,
    det_ne_zero_of_left_inverse (h _), ← transpose_mul, ← fun (g h : ∀ _, _) ↦ by
                     simpa using (A ℂ).2 fun τ ↦ .mk'' (g τ) (h τ), Units.smul_def,
                     Matrix.mul_assoc _ _ (schur _ _), ← Matrix.mul_assoc, mul_assoc])
  simp [← by simpa [← mulVec_mulVec, ← toBilin'_comp, toBilin'_apply', A, eval_weylKernel_permArray]
    using congr((toBilin' $q).toQuadraticMap (weylEval _ _ (permArray e)))]
```

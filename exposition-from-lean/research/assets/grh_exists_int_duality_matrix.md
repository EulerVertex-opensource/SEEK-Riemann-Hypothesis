---
type: lemma
title: "An integral duality matrix for Schur evaluation vectors"
status: draft
source:
  kind: note
depends_on: [grh_tableau_col_injective, grh_sum_coords_nabla_basis, grh_map_nabla_basis, grh_schur_square_part_mul_vec]
uses_definitions: [grh_schur_2, grh_weyl_eval, grh_perm_array, grh_diagram_weight, grh_rank_at, grh_minor_2, grh_square_part, grh_nabla_2, grh_nabla_fam, grh_nabla_basis, grh_tableau_poly, grh_weyl_index_fam, grh_borel_mul]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.exists_int_duality_matrix"
  module: "Lib.GLn.Branching.Branching"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Branching/Branching.lean"
  lines: "70-95"
  statement_hash: "3263ed380267"
  proof_hash: "61cdd2123f16"
---

## Statement

Let $`\Phi`$ be a finite set, and for each $`\tau\in\Phi`$ let $`n_\tau`$ be a finite set of cardinality $`d_\tau`$. Let $`\kappa,\kappa'\colon\Phi\times\mathbb N\to\mathbb N`$ be column multiplicity functions. Let $`e_\tau,e'_\tau\colon n_\tau\xrightarrow{\sim}\mathrm{Fin}(d_\tau)`$ be bijections, where $`\mathrm{Fin}(d)=\{r\in\mathbb N:r< d\}`$. Assume that $`e'_\tau=\mathrm{rev}_{d_\tau}\circ e_\tau`$ for every $`\tau`$, where $`\mathrm{rev}_d(r)=d-1-r`$ on $`\mathrm{Fin}(d)`$, and that $`\kappa'_\tau(h)=\kappa_\tau(d_\tau-h)`$ for every $`\tau`$ and every natural number $`h`$ with $`1\le h< d_\tau`$.

For $`\mu=\kappa`$ or $`\kappa'`$, let $`I_{n,\mu}`$ be the finite set of [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md), with $`\mu_\tau(h)`$ columns of height $`h`$ in block $`\tau`$ for each $`0\le h< d_\tau`$. For an array $`y\colon(\coprod_\tau n_\tau)\times\mathbb N\to R`$, let $`v_\mu(y)=b^{n,\mu}(y)\in R^{I_{n,\mu}}`$ be the [vector of evaluations](../definitions/grh_weyl_eval.md) of the corresponding standard products of minors. Each tableau column of height $`h`$ contributes the determinant in its ordered rows and the first $`h`$ array columns. The empty determinant is $`1`$. Write $`S_\mu(g)`$ for the [Schur matrix](../definitions/grh_schur_2.md) in these coordinates. For a family of enumerations $`f`$, let $`\delta_f`$ be the [indicator array](../definitions/grh_perm_array.md) with entry $`1`$ at $`((\tau,a),r)`$ when $`f_\tau(a)=r`$, and $`0`$ otherwise.

There exists a matrix $`J\in\mathrm{Mat}_{I_{n,\kappa'}\times I_{n,\kappa}}(\mathbb Z)`$ such that for every commutative ring $`R`$ with identity and every family $`g=(g_\tau)_{\tau\in\Phi}`$ with $`g_\tau\in\mathrm{Mat}_{n_\tau\times n_\tau}(R)`$ and $`\det(g_\tau)\in R^\times`$ for all $`\tau`$, one has

```math
J_R\bigl(S_\kappa(g)v_\kappa(\delta_{e'})\bigr)
=\left(\prod_{\tau\in\Phi}\det(g_\tau)^{\sum_{1\le h< d_\tau}\kappa'_\tau(h)}\right)
 S_{\kappa'}(g^{-\mathsf T})v_{\kappa'}(\delta_e).
```

Here $`J_R`$ is obtained by applying $`\mathbb Z\to R`$ entrywise, and $`(g^{-\mathsf T})_\tau=(g_\tau^{-1})^{\mathsf T}`$. Empty sums are $`0`$ and empty products are $`1`$.

## Proof

Fix a block $`\tau`$ and a height $`1\le h< d_\tau`$. Put $`d=d_\tau`$, $`L=\mathrm{Fin}(h)`$ and $`U=\mathrm{Fin}(d-h)`$. Define a bijection $`\rho\colon L\sqcup U\to n_\tau`$ by its restrictions $`\rho_L(s)=e_\tau^{-1}(s)`$ and $`\rho_U(t)=e_\tau^{-1}(d-1-t)=(e'_\tau)^{-1}(t)`$. Under $`e_\tau`$ these two lists cover the first $`h`$ and the last $`d-h`$ indices, respectively. For any injective column $`C\colon L\to n_\tau`$, choose a permutation $`\pi`$ of $`n_\tau`$ with $`\pi\circ\rho_L=C`$. Such a permutation exists because the specified bijection from $`\rho_L(L)`$ to $`C(L)`$ extends by a bijection between their complements, which both have size $`d-h`$.

In the integer polynomial ring on the array variables $`X_{(\sigma,a),r}`$, let $`D_{\tau,h,C}`$ be the [minor](../definitions/grh_minor_2.md) in the ordered rows $`(\tau,\pi\rho_U(t))`$ for $`t\in U`$ and the first $`d-h`$ columns, multiplied by $`\mathrm{sgn}(\pi)`$. Make these choices over $`\mathbb Z`$ once for all. For $`i\in I_{n,\kappa'}`$, put

```math
F_i=\prod_{\tau\in\Phi}\prod_{1\le h< d_\tau}\prod_{j\in\mathrm{Fin}(\kappa'_\tau(h))}D_{\tau,h,C_{i,\tau,h,j}},
```

where $`C_{i,\tau,h,j}`$ is the corresponding column of $`i`$. The [injectivity of each column of a standard tableau family](grh_tableau_col_injective.md) gives the injectivity required above. Height-zero columns contribute empty determinants, hence can be omitted.

To see that each factor $`D_{\tau,h,C}`$ lies in the [module of Borel semi-invariant polynomials](../definitions/grh_nabla_2.md) $`\nabla_c(\ell)`$ whose weight $`\ell`$ is $`1`$ at $`(\tau,r)`$ for $`0\le r< d_\tau-h`$ and $`0`$ elsewhere, where $`c`$ is the row colouring $`(\sigma,a)\mapsto\sigma`$, set $`k=d_\tau-h`$ and write $`A=\bigl(X_{(\tau,\pi\rho_U(t)),r}\bigr)_{0\le t,r< k}`$ for the $`k\times k`$ matrix of the minor. All $`k`$ selected rows $`(\tau,\pi\rho_U(t))`$ have colour $`\tau`$, and the columns are the first $`k`$ columns $`0\le r< k`$. Under the [row-coloured Borel product](../definitions/grh_borel_mul.md) $`(X\cdot_c\beta)_{(\tau,a),r}=\sum_{i=0}^r X_{(\tau,a),i}\,\beta_{\tau,i,r}`$, the $`(t,r)`$-entry of the substituted matrix is $`\sum_{i=0}^{k-1} X_{(\tau,\pi\rho_U(t)),i}\,u_{i,r}`$, where $`U_{\tau,k}=(u_{i,r})_{0\le i,r< k}`$ is the leading $`k\times k`$ upper-triangular block of $`\beta_\tau`$ ($`u_{i,r}=\beta_{\tau,i,r}`$ for $`i\le r`$ and $`0`$ for $`i>r`$). Thus the Borel substitution sends $`A`$ to $`A\,U_{\tau,k}`$, and multiplicativity of the determinant together with upper triangularity of $`U_{\tau,k}`$ yields

```math
\det(A\,U_{\tau,k})=\det(A)\det(U_{\tau,k})=\Bigl(\prod_{r=0}^{k-1}\beta_{\tau,r,r}\Bigr)\det(A).
```

Multiplying by the constant sign $`\mathrm{sgn}(\pi)`$ preserves membership in $`\nabla_c(\ell)`$ because $`\nabla_c(\ell)`$ is a $`\mathbb Z`$-submodule. Since the Borel substitution is a ring homomorphism, products of semi-invariants multiply their scaling factors and hence add their weights (the graded-monoid property). Thus the weight of the piece containing $`F_i`$ has value at $`(\tau,r)`$ given by

```math
\sum_{\substack{1\le h< d_\tau\r< d_\tau-h}}\kappa'_\tau(h)
=\sum_{r< k< d_\tau}\kappa_\tau(k)
=\lambda_{d,\kappa}(\tau,r).
```

In the middle sum $`k`$ ranges over natural numbers. The first equality uses the bijection $`k=d_\tau-h`$ on the positive heights below $`d_\tau`$ and the assumed relation between the multiplicities. The second follows from the definition of the [diagram weight](../definitions/grh_diagram_weight.md) $`\lambda_{d,\kappa}`$. Consequently $`F_i\in\nabla_{\mathbb Z,n,\kappa}`$, the [module of Borel semi-invariant polynomials of the family](../definitions/grh_nabla_fam.md). Write $`b_a^{R,n,\mu}`$ for the [standard minor product](../definitions/grh_nabla_basis.md) indexed by $`a\in I_{n,\mu}`$ over $`R`$. By the [coordinate expansion of Borel semi-invariant polynomials](grh_sum_coords_nabla_basis.md), take the integer coefficients $`J_{ia}`$ satisfying

```math
F_i=\sum_{a\in I_{n,\kappa}}J_{ia}b_a^{\mathbb Z,n,\kappa}.
```

These coefficients give the rows of $`J`$ before any choice of $`R`$ or $`g`$.

Now fix $`R`$ and $`g`$ as in the statement. Each $`g_\tau`$ is invertible by the adjugate identity and the unit determinant hypothesis. Define the array $`y`$ by taking column $`r< d_\tau`$ of its block $`\tau`$ to be the column of $`g_\tau`$ labelled by $`(e'_\tau)^{-1}(r)`$, and setting the remaining columns to zero. Define $`z`$ the same way using $`(g_\tau^{-1})^{\mathsf T}`$ and $`e_\tau`$. Then the [square parts](../definitions/grh_square_part.md) satisfy $`y^{\square}_\tau=g_\tau`$, taken with respect to $`e'`$, and $`z^{\square}_\tau=(g_\tau^{-1})^{\mathsf T}`$, taken with respect to $`e`$, for every $`\tau`$.

For one column $`C`$ of positive height, retain the notation $`L,U,\rho,\pi`$ above and write $`G=g_\tau`$ and $`Z=(G^{-1})^{\mathsf T}`$. Use the index set $`L\sqcup U`$ for the following square matrices. Set $`B_{rs}=G^{\mathsf T}_{\rho(r),\pi\rho(s)}`$. Let the upper rows of $`A`$ have entries $`A_{rs}=Z_{C(r),\rho(s)}`$ for $`r\in L`$, and take the lower block row of $`A`$ to be $`(0,\mathrm{Id}_U)`$. For $`r\in L`$ and $`s\in L\sqcup U`$, bijectivity of $`\rho`$ gives

```math
(AB)_{rs}=\sum_{b\in n_\tau}Z_{C(r),b}G^{\mathsf T}_{b,\pi\rho(s)}
=(ZG^{\mathsf T})_{C(r),\pi\rho(s)}
=\delta_{C(r),\pi\rho(s)}.
```

Since $`C(r)=\pi\rho_L(r)`$, these upper rows form the block row $`(\mathrm{Id}_L,0)`$. The lower rows of $`AB`$ are the lower rows of $`B`$. Hence $`\det(AB)=\det B_{UU}`$ by the block triangular determinant formula. The same formula applied to $`A`$ gives $`\det A=\det(Z_{C(r),\rho_L(s)})_{r,s\in L}`$. To compute $`\det B`$, first reindex both axes of $`G^{\mathsf T}`$ by $`\rho`$, which preserves the determinant, and then permute its columns by $`\rho^{-1}\pi\rho`$. Thus $`\det B=\mathrm{sgn}(\pi)\det G`$. These determinant identities hold over $`R`$ by multiplicativity, invariance under transpose and the sign rule for column permutations.

By construction of $`y`$, the block $`B_{UU}`$ is the transpose of the matrix defining the complementary minor at $`y`$, since $`\rho_U(t)=(e'_\tau)^{-1}(t)`$. By construction of $`z`$, the upper-left block of $`A`$ is the matrix in the rows $`C`$ and the first $`h`$ columns of $`z`$ in block $`\tau`$. Taking determinants of $`AB`$ and using $`\mathrm{sgn}(\pi)^2=1`$ therefore yields

```math
D_{\tau,h,C}(y)=\det(g_\tau)\det\bigl(z((\tau,C(r)),s)\bigr)_{r,s\in L}.
```

Here evaluation of an integer polynomial at an $`R`$-valued array uses the canonical map $`\mathbb Z\to R`$. Multiplying this identity over the positive-height columns of $`i`$ gives

```math
F_i(y)=\left(\prod_{\tau\in\Phi}\det(g_\tau)^{\sum_{1\le h< d_\tau}\kappa'_\tau(h)}\right)b_i^{R,n,\kappa'}(z).
```

On the other hand, evaluating the expansion of $`F_i`$ over $`R`$ gives $`F_i(y)=(J_Rv_\kappa(y))_i`$. The standard minor products specialize from $`\mathbb Z`$ to $`R`$ because their determinants and products commute with the coefficient map, as expressed by the [change of coefficients for tableau basis polynomials](grh_map_nabla_basis.md). Finally, the [Schur matrix of the square part sends the indicator-array evaluation to the original evaluation](grh_schur_square_part_mul_vec.md), which gives $`v_\kappa(y)=S_\kappa(g)v_\kappa(\delta_{e'})`$ and $`v_{\kappa'}(z)=S_{\kappa'}(g^{-\mathsf T})v_{\kappa'}(\delta_e)`$. Substituting in the coordinate identity for every $`i`$ proves the asserted formula.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Branching/Branching.lean#L70-L95)

```lean
/-- Let e' be the reversal of the enumerations e, and κ'_τ(h) = κ_τ(|n_τ|−h) for 1 ≤ h < |n_τ|.
Some integer matrix J satisfies J·S_κ(g)·ev_{e'} = ∏_τ det(g_τ)^{Σ_{1≤h<|n_τ|}
κ'_τ(h)}·S_κ'(g^{−T})·ev_e over every commutative ring, for all invertible g; ev_e is
evaluation at the permutation array of e. -/
lemma PolyRep.exists_int_duality_matrix : ∃ J, ∀ R [CommRing R] g, (∀ τ, @IsUnit R _ (g τ).det) →
  map J Int.cast *ᵥ schur κ g *ᵥ weylEval n _ (permArray e') = (∏ τ, (g τ).det ^ diagramWeight
  (rankAt n) κ' (τ, 0)) • (schur κ' fun τ ↦ (g⁻¹ τ)ᵀ) *ᵥ weylEval n _ (permArray e) := by
  let ρ {τ} {h : Fin _} := (Perm.sumCongr 1 Fin.revPerm).trans (finSumFinEquiv.trans
    ((finCongr (Nat.add_sub_of_le h.is_le')).trans (e τ).symm))
  choose π q using fun {τ h} ↦ Perm.exists_smul_eq_embedding (.trans .inl (@ρ τ h).toEmbedding)
  let D {τ h} I := (π I).sign • minor ℤ (Sigma.mk τ ∘ @π τ h I ∘ @ρ τ h ∘ .inr)
  constructor; intro R _ g _; ext i
  have p p : (@squarePart _ R n _ p).Surjective :=
    (⟨fun (a, k) ↦ ∑ b with p _ b = k, · _ a.2 b, by bound⟩)
  obtain ⟨⟨y, w⟩, ⟨z, hz⟩, M⟩ := p e' g, p e fun τ ↦ (g⁻¹ τ)ᵀ, (flip cast (by repeat apply_rules
    [prod_mem_graded, pow_mem_graded, zsmul_mem, minor_mem_nabla] <;> intros) congr(_ ∈ nabla _ _ (∑
    _, $((sum_equiv (.neg _) (by simp) (by rintro ⟨⟨⟩⟩ <;> simp [*, Fin.neg_def])).trans (sum_range
    _).symm))) : ∏ τ, ∏ h, ∏ j, D ⟨_, tableau_col_injective i τ h j⟩ ^ min 1 ↑h ∈ nablaFam ℤ n κ)
  have H τ h I : aeval y (@D τ h I) = (g τ).det * aeval z (minor R (⟨τ, I ·⟩)) := by
    convert congr((π I).sign * $((((squarePart e z τ).submatrix I ρ).fromRows
      (fromCols 0 1)).det_mul_comm (((g τ)ᵀ.submatrix _root_.id (π I)).submatrix ρ ρ))) using 1
    rw [(?_ : _ * _ = fromBlocks 1 0 _ _ᵀ)]
    any_goals rw [det_mul, det_submatrix_equiv_self, ← (submatrix _ I _).fromCols_toCols]
    any_goals simp [D, -squarePart, det_permute', ← zsmul_eq_mul, AlgHom.map_det, -fromCols_toCols]
    any_goals ext ⟨⟩ ⟨⟩ <;> simp [*, -squarePart, -q, ← DFunLike.congr_fun (q I)] <;> rfl
    all_goals congr 2 with; simp [ρ, mul_apply, ← w, *] <;> grind
  convert congr(aeval y $(sum_coords_nablaBasis M)); simp [← w, aeval_def, ← eval_map]; rfl
  simp [↓← hz, nablaBasis, tableauPoly, H, weylEval, ↓prod_pow_eq_pow_sum, diagramWeight,
    Finsupp.single_apply, sum_range]
  congr with <;> congr with ⟨⟨⟩⟩ <;> simp
```

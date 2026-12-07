---
type: lemma
title: "A bound for the squared Weyl norm of a Schur matrix"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gram_pos_def, grh_weyl_gram_mul_schur, grh_schur_diagonal_eq_prod, grh_schur_conj_transpose_weyl_gram_schur, grh_diagram_weight_eq_of_fits_ranks, grh_tableau_col_injective, grh_schur_mul_left, grh_fits_ranks_refl]
uses_definitions: [grh_fits_ranks, grh_rank_at, grh_weyl_norm_sq, grh_schur_2, grh_diagram_weight, grh_weyl_index_fam, grh_weyl_gram, grh_schur_det_exp]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylNormSq_schur_le"
  module: "Lib.Adelic.CuspForms.DeltaForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/DeltaForms.lean"
  lines: "46-71"
  statement_hash: "571eb950871f"
  proof_hash: "f707749301dd"
---

## Statement

Let $`\Phi`$ be a finite set. For each $`\tau\in\Phi`$, let $`n_\tau`$ and $`n'_\tau`$ be finite sets, and let $`\kappa_\tau\colon\mathbb N\to\mathbb N`$. Write $`r_\tau=|n_\tau|`$ and $`r'_\tau=|n'_\tau|`$. Assume that $`n'`$ [fits](../definitions/grh_fits_ranks.md) $`n`$ for $`\kappa`$, meaning that for every $`\tau`$ one has $`r_\tau\le r'_\tau`$ and $`\kappa_\tau(h)=0`$ for every natural number $`h`$ with $`r_\tau< h< r'_\tau`$.

For every family of complex matrices $`z_\tau`$ with row set $`n'_\tau`$ and column set $`n_\tau`$, there exists a family $`\rho\colon\Phi\to\mathbb N\to\mathbb R_{\ge0}`$ such that for every $`\tau\in\Phi`$,
```math
\sum_{0\le i< r_\tau}\rho_\tau(i)\le \sum_{a\in n'_\tau}\sum_{b\in n_\tau}|z_\tau(a,b)|^2,
```
and for every complex coordinate vector $`\xi`$ indexed by the [Weyl index set](../definitions/grh_weyl_index_fam.md) $`I_{n,\kappa}`$,
```math
\|S_\kappa(z)\xi\|_{G_{n',\kappa}}^2\le
\left(\prod_{\tau\in\Phi}\prod_{0\le i< r_\tau}\rho_\tau(i)^{\lambda_\tau(i)}\right)\|\xi\|_{G_{n,\kappa}}^2,
\qquad
\lambda_\tau(i)=\sum_{\substack{h\in\mathbb N\\ i< h< r'_\tau}}\kappa_\tau(h).
```
Here $`\lambda_\tau(i)=\lambda_{r',\kappa}(\tau,i)`$ is the [diagram weight](../definitions/grh_diagram_weight.md), and $`S_\kappa(z)`$ is the [Schur matrix](../definitions/grh_schur_2.md), with columns indexed by $`I_{n,\kappa}`$ and rows by $`I_{n',\kappa}`$. A source index is a family of chosen standard tableaux, one at each $`\tau`$, with entries in $`n_\tau`$ and $`\kappa_\tau(h)`$ columns of height $`h`$ for each $`0\le h< r_\tau`$. The target indices use $`n'_\tau`$ and $`r'_\tau`$ instead. The [Weyl squared norm](../definitions/grh_weyl_norm_sq.md) is $`\|\xi\|_{G_{n,\kappa}}^2=\mathrm{Re}(\xi^*G_{n,\kappa}\xi)`$, where $`G_{n,\kappa}`$ is the integer [Weyl Gram matrix](../definitions/grh_weyl_gram.md) with its entries cast to $`\mathbb C`$. The target squared norm uses $`G_{n',\kappa}`$. Empty sums and products are $`0`$ and $`1`$, respectively, and every zeroth power is $`1`$.

## Proof

Set $`A_\tau=z_\tau^*z_\tau`$. Each $`A_\tau`$ is positive semidefinite. By the Hermitian spectral theorem, choose a unitary matrix $`U_\tau`$ and a real diagonal matrix $`D_\tau=\mathrm{diag}(d_\tau(b))_{b\in n_\tau}`$, viewed over $`\mathbb C`$, such that $`A_\tau=U_\tau D_\tau U_\tau^*`$ and all $`d_\tau(b)\ge0`$. Let $`\rho_\tau(0),\dots,\rho_\tau(r_\tau-1)`$ be these eigenvalues in nonincreasing order, counted with multiplicity, and set $`\rho_\tau(i)=0`$ for $`i\ge r_\tau`$. The trace identity gives
```math
\sum_{0\le i< r_\tau}\rho_\tau(i)=\mathrm{tr}(A_\tau)
=\sum_{b\in n_\tau}\sum_{a\in n'_\tau}|z_\tau(a,b)|^2.
```
Interchanging the finite sums proves the first inequality, with equality.

For any subset $`E\subseteq n_\tau`$ of size $`h`$, list the positions of its elements in the ordering used to define $`\rho_\tau`$ as $`p_0<\cdots< p_{h-1}`$. Since $`p_j\ge j`$, monotonicity gives $`\rho_\tau(p_j)\le\rho_\tau(j)`$ for every $`j`$. All factors are nonnegative, so
```math
\prod_{b\in E}d_\tau(b)\le\prod_{0\le i< h}\rho_\tau(i).
```
This includes the empty subset. For the full set the two products are equal, and their common value is $`\det A_\tau`$ by unitary diagonalization.

Write $`S(g)=S_\kappa(g)`$ for matrix families of the indicated sizes and set $`B=S(D)`$ on the source coordinates. By [the description of the Schur matrix of a family of diagonal matrices](grh_schur_diagonal_eq_prod.md), $`B`$ is diagonal and its entry at a Weyl index $`t`$ is the product, over all entries of all columns of the tableaux $`t_\tau`$, of the corresponding eigenvalues. By [injectivity of each column of a standard tableau family](grh_tableau_col_injective.md), the entries in a column of height $`h`$ are distinct. Its contribution is therefore bounded by $`\prod_{0\le i< h}\rho_\tau(i)`$. Multiplying over the $`\kappa_\tau(h)`$ columns of each height $`h< r_\tau`$ and regrouping the factors gives
```math
0\le B_{tt}\le\prod_{\tau\in\Phi}\prod_{0\le i< r_\tau}
\rho_\tau(i)^{\sum_{i< h< r_\tau}\kappa_\tau(h)}.
```
Let $`e_\tau=e^{\mathrm{sch}}_\tau`$ be the [Schur determinant exponent](../definitions/grh_schur_det_exp.md), which equals $`\kappa_\tau(r_\tau)`$ when $`r_\tau< r'_\tau`$ and $`0`$ otherwise. Set $`c=\prod_{\tau\in\Phi}(\det A_\tau)^{e_\tau}`$. The full eigenvalue product gives $`c\ge0`$ and
```math
c=\prod_{\tau\in\Phi}\prod_{0\le i< r_\tau}\rho_\tau(i)^{e_\tau}.
```
For $`i< r_\tau`$, the rank hypothesis gives $`\sum_{i< h< r_\tau}\kappa_\tau(h)+e_\tau=\lambda_\tau(i)`$. If the ranks are equal the sums coincide and $`e_\tau=0`$. If the target rank is larger, the term at $`h=r_\tau`$ contributes $`e_\tau`$ and all terms with $`r_\tau< h< r'_\tau`$ vanish. This is the componentwise identity for the [diagram weight under a compatible increase in ranks](grh_diagram_weight_eq_of_fits_ranks.md). Thus, with $`L=\prod_\tau\prod_{0\le i< r_\tau}\rho_\tau(i)^{\lambda_\tau(i)}`$, every diagonal entry of $`cB`$ is at most $`L`$.

The diagonal matrix $`H=LI-cB`$ is positive semidefinite. The [adjointness of Schur matrices for the Weyl Gram form](grh_weyl_gram_mul_schur.md) gives $`G_{n,\kappa}B=B^{\mathsf T}G_{n,\kappa}=BG_{n,\kappa}`$, since both $`D_\tau`$ and $`B`$ are diagonal. Hence $`G_{n,\kappa}`$ commutes with $`H`$. The Gram matrix $`G_{n,\kappa}`$ is [positive definite](grh_weyl_gram_pos_def.md), so $`G_{n,\kappa}H`$, a product of commuting positive semidefinite matrices, is positive semidefinite. Indeed, commutation makes each eigenspace of $`H`$ invariant under $`G_{n,\kappa}`$. On the eigenspace with eigenvalue $`a\ge0`$, the quadratic form of $`G_{n,\kappa}H`$ is $`a`$ times that of $`G_{n,\kappa}`$, and the orthogonal eigenspaces have no cross terms.

Let $`T=S(z)`$. The [Weyl Gram identity for rectangular Schur matrices](grh_schur_conj_transpose_weyl_gram_schur.md), applied with both arguments equal to $`z`$, gives $`T^*G_{n',\kappa}T=cG_{n,\kappa}S(A)`$. To apply the diagonal bound, use the [compatibility of Schur matrices with left multiplication by square matrices](grh_schur_mul_left.md), with the [reflexivity of the rank-fit condition](grh_fits_ranks_refl.md) on the source ranks. Together with the fact that the Schur matrix of the identity family is the identity, it gives $`S(A)=S(U)BS(U^*)`$ and $`S(U)S(U^*)=I`$, where $`U^*`$ is the family of adjoints. Also, the same Gram identity applied to the square unitary family $`U`$ gives $`S(U)^*G_{n,\kappa}S(U)=G_{n,\kappa}`$. Here $`U_\tau^*U_\tau=I`$ at every place, and the Schur matrix sends the family of identities to the identity.

For any source vector $`\xi`$, put $`\eta=S(U^*)\xi`$. Then $`\xi=S(U)\eta`$ and $`S(A)\xi=S(U)B\eta`$. Substitution into the quadratic forms gives
```math
\begin{aligned}
L\|\xi\|_{G_{n,\kappa}}^2-\|T\xi\|_{G_{n',\kappa}}^2
&=\mathrm{Re}\bigl(L\xi^*G_{n,\kappa}\xi-c\xi^*G_{n,\kappa}S(A)\xi\bigr)\\
&=\mathrm{Re}\bigl(\eta^*G_{n,\kappa}(LI-cB)\eta\bigr)\ge0.
\end{aligned}
```
The final inequality is positive semidefiniteness of $`G_{n,\kappa}H`$. The family $`\rho`$ was chosen from $`z`$ alone, so it gives the bound for every $`\xi`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/DeltaForms.lean#L46-L71)

```lean
/-- If the sizes fit κ (`FitsRanks`), there are reals ρ_{τ,i} ≥ 0 with ∑_{i<|n_τ|} ρ_{τ,i} ≤
∑_{a,b}|z_τ(a,b)|² and ‖S_κ(z)ξ‖² ≤ ∏_τ∏_{i<|n_τ|} ρ_{τ,i}^{λ(τ,i)}·‖ξ‖² for all ξ, where
λ(τ,i) = ∑_{i<h<|n'_τ|} κ_τ(h) and the norms come from the Gram matrices. -/
lemma weylNormSq_schur_le (hF : FitsRanks n n' κ) (z : ∀ τ, Matrix (n' τ) (n τ) ℂ) : ∃ ρ :
  Φ → ℕ → NNReal, (∀ τ, (range (rankAt n τ)).sum (ρ τ) ≤ ∑ a, ∑ b, ‖z τ a b‖ ^ 2) ∧ ∀ ξ, weylNormSq
    (schur κ z *ᵥ ξ) ≤
  (∏ τ, ∏ i ∈ range (rankAt n τ), ρ τ i ^ diagramWeight (rankAt n') κ (τ, i)) * weylNormSq ξ := by
  let := Prop.linearOrder
  have hA τ := (z τ).posSemidef_conjTranspose_mul_self
  choose d h2 using (NNReal.canLift.1 _ <| hA · |>.eigenvalues_nonneg ·)
  choose ρ hρ P using fun τ ↦ univ.induction_on_max_value (d τ) (motive := fun S ↦ ∃ ρ, (range
    #S).sum ρ = S.sum (d τ) ∧ ∀ A ⊆ S, A.prod (d τ) ≤ (range #A).prod ρ) (by simp) fun a s h _ ⟨ρ,
    _⟩ ↦ ⟨(·.casesOn (d τ a) ρ), by simp_all [sum_range_succ', add_comm], (·.induction_on_max_value
    (Eq a) (by simp) (by simp_all [prod_range_succ', mul_comm]; grind [mul_le_mul']))⟩
  use ρ, (hρ · ▸ by simpa [← real_le_real, h2, conj_mul'] using
    (hA _).1.trace_eq_sum_eigenvalues.ge.trans_eq sum_comm)
  have k (M : ℝ) (c : ℂ) h ξ := (Commute.mul_nonneg weylGram_posDef.posSemidef.nonneg (b :=
    M • 1 - c • schur κ fun τ ↦ diagonal (ofReal ∘ (hA τ).1.eigenvalues)) h (by
    simp [commute_iff_eq, mul_sub, sub_mul, weylGram_mul_schur]; simp [schur_diagonal_eq_prod])
    ).posSemidef.re_dotProduct_nonneg (schur κ (star (hA · |>.1.eigenvectorUnitary.1)) *ᵥ ξ)
  simp [weylNormSq, star_mulVec_dotProduct, schur_conjTranspose_weylGram_schur, hF, mul_assoc,
    ← star_eq_conjTranspose (star _), mul_sub,
    sub_mul, ← by simpa [mul_assoc] using (hA · |>.1.spectral_theorem)] at k ⊢; apply k
  simp [schur_diagonal_eq_prod, ← diagonal_one, le_iff, ← diagonal_smul, ← h2,
    (hA _).1.det_eq_prod_eigenvalues]
  norm_cast; grw (transparency := default) [diagramWeight_eq_of_fitsRanks hF, P,
    (prod_map _ ⟨_, tableau_col_injective ..⟩ _).ge, P] <;> simp +contextual [pow_add,
    diagramWeight, ← prod_pow_eq_pow_sum, ite_and, prod_pow, field,
    Finsupp.single_apply, prod_comm, -mem_range]; simp [prod_range (n := rankAt ..)]
```

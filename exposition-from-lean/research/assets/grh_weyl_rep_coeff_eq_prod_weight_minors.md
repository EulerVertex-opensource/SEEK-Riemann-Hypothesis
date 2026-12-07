---
type: lemma
title: "Weyl representation coefficient at permutation arrays as a product of weight minors"
status: draft
source:
  kind: note
depends_on: [lib_gl_highest_weight_coefficient_minors, grh_schur_mul_vec_weyl_eval, grh_eval_to_poly, grh_weight_minors_add_ite, grh_to_poly_weyl_eval]
uses_definitions: [grh_rank_at, grh_weyl_eval, grh_perm_array, grh_weyl_gram_over, grh_weyl_rep, grh_weight_minors, grh_diagram_weight, grh_weyl_kernel, grh_minor_2, grh_highest_poly, grh_tableau_poly, grh_to_poly]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "weylRep_coeff_eq_prod_weightMinors"
  module: "Lib.GLn.SchurModule.SchurOrthogonality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurOrthogonality.lean"
  lines: "78-89"
  statement_hash: "4b89ec080631"
  proof_hash: "0a2daddc4f60"
---

## Statement

Let $`\Phi`$ be a finite set, let $`\kappa:\Phi\to(\mathbb N\to\mathbb N)`$ and $`e:\Phi\to\mathbb Z`$, and let $`(n_\tau)_{\tau\in\Phi}`$ be a family of finite sets. Put $`N_\tau=|n_\tau|`$. For any family of bijections $`p_\tau:n_\tau\to\{0,\ldots,N_\tau-1\}`$ and any $`g=(g_\tau)_{\tau\in\Phi}\in\prod_{\tau\in\Phi}\mathrm{GL}(n_\tau,\mathbb C)`$, define the complex array $`Y`$ by $`Y_{(\tau,a),j}=\mathbf 1_{p_\tau(a)=j}`$ for $`a\in n_\tau`$ and $`j\in\mathbb N`$; this is the [indicator array](../definitions/grh_perm_array.md) $`\delta_p`$. Here $`\mathrm{GL}(n_\tau,\mathbb C)`$ consists of the invertible complex matrices with rows and columns indexed by $`n_\tau`$.

Let $`v=b^{n,\kappa}(Y)`$ be the [Weyl evaluation vector](../definitions/grh_weyl_eval.md) obtained by evaluating the chosen tableau basis polynomials at $`Y`$, and let $`G=G_{n,\kappa}`$ be the integer [Weyl Gram matrix](../definitions/grh_weyl_gram_over.md) with its entries viewed in $`\mathbb C`$. Write $`\rho_{\kappa,e}`$ for the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md), the Schur representation twisted by the determinant powers $`e_\tau`$. Define the integer weight on $`n_\tau`$ by

```math
w_\tau(a)=e_\tau+\sum_{p_\tau(a)< h< N_\tau}\kappa(\tau)(h),
```

where the sum is over natural numbers and its value is viewed as an integer. Then

```math
v^{\mathsf T}G\rho_{\kappa,e}(g)v
=\prod_{\tau\in\Phi}m_{w_\tau}(g_\tau).
```

The transpose in this coefficient gives the bilinear dot product. For an invertible matrix $`A`$ on a finite index set $`I`$ and a weight $`w:I\to\mathbb Z`$, write $`A[S,S]`$ for the submatrix with rows and columns in $`S\subseteq I`$. The [weight-minor factor](../definitions/grh_weight_minors.md) is

```math
m_w(A)
=\prod_{t\in\mathbb Z}
\frac{\det A[\{a:w(a)\ge t\},\{a:w(a)\ge t\}]}
{\begin{cases}\det A,&t\le 0,\\1,&t>0.\end{cases}}
```

The empty principal minor is $`1`$. The product has only finitely many factors different from $`1`$. For $`t`$ at or below the minimum of $`\{0\}\cup w(I)`$ the numerator and denominator both equal $`\det A`$, and for $`t`$ above its maximum both equal $`1`$. Empty sums and products are $`0`$ and $`1`$, respectively.

## Proof

The identity is the formula of the [highest-weight matrix coefficient](../library/goodman_symmetry_representations_invariants/assets/lib_gl_highest_weight_coefficient_minors.md) of $`\mathrm{GL}_n`$ as a product of principal minors, read in the coordinates of this project: the numbering $`p`$ replaces the standard order of the coordinates, the Gram pairing replaces the invariant inner product, and the twist by $`\det^{e_\tau}`$ allows negative exponents. We compute it directly.

**Reduction to a kernel value.** By definition of the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md), $`\rho_{\kappa,e}(g)=\bigl(\prod_{\tau\in\Phi}\det(g_\tau)^{e_\tau}\bigr)\,S_\kappa(g)`$. For equal row families $`n'=n`$ over the commutative ring $`\mathbb C`$, the rank-compatibility condition holds vacuously and the Schur determinant exponent vanishes at every $`\tau\in\Phi`$, so [the Schur matrix action on Weyl evaluation vectors](grh_schur_mul_vec_weyl_eval.md) gives $`S_\kappa(g)v=b^{n,\kappa}(gY)`$, where $`(gY)_{(\tau,b),c}=\sum_{a\in n_\tau}g_\tau(b,a)Y_{(\tau,a),c}`$. Writing $`\mathrm{poly}_\kappa`$ for the [map from Weyl coordinates to polynomials](../definitions/grh_to_poly.md) over $`\mathbb C`$, [the evaluation of a Weyl polynomial in Gram matrix coordinates](grh_eval_to_poly.md) applied at $`y=Y`$ and $`\xi=b^{n,\kappa}(gY)`$, together with [the Gram polynomial of a Weyl evaluation vector](grh_to_poly_weyl_eval.md) applied over $`\mathbb C`$ to the array $`y=gY`$, gives $`\mathrm{poly}_\kappa(b^{n,\kappa}(gY))=f^+_\kappa((gY)^{\mathsf T}X)`$ and therefore

```math
v^{\mathsf T}G\,S_\kappa(g)v=\mathrm{ev}_Y\Bigl(\mathrm{poly}_\kappa\bigl(b^{n,\kappa}(gY)\bigr)\Bigr)=f^+_\kappa\bigl((gY)^{\mathsf T}X\bigr)\big|_{X=Y}.
```

**The kernel value.** By the definition of the [Weyl kernel](../definitions/grh_weyl_kernel.md), the right side is the product over $`\tau`$ and $`h< N_\tau`$ of the $`\kappa(\tau)(h)`$-th powers of the leading $`h\times h`$ minors of the matrix with entries

```math
\sum_{a\in n_\tau}(gY)_{(\tau,a),i}\,Y_{(\tau,a),j}=(gY)_{(\tau,p_\tau^{-1}(j)),i}=g_\tau\bigl(p_\tau^{-1}(j),p_\tau^{-1}(i)\bigr),\qquad i,j< N_\tau .
```

For each $`0\le h< N_\tau`$, the bijection $`p_\tau`$ restricts to a bijection between $`S_h=\{a\in n_\tau:p_\tau(a)< h\}`$ and $`\{0,\ldots,h-1\}`$. Reindexing both rows and columns of the leading $`h\times h`$ block by $`p_\tau|_{S_h}`$ produces $`(g_\tau(b,a))_{a,b\in S_h}=g_\tau[S_h,S_h]^{\mathsf T}`$, whose determinant equals $`\det g_\tau[S_h,S_h]`$ since simultaneous row-and-column reindexing by a bijection and transposition preserve determinants. When $`N_\tau\ge 1`$, the $`h=0`$ factor is $`\det g_\tau[\varnothing,\varnothing]^{\kappa(\tau)(0)}=1^{\kappa(\tau)(0)}=1`$ and drops out (while for $`N_\tau=0`$ both products over $`h`$ are empty and equal $`1`$). Multiplying by $`\prod_{\tau\in\Phi}\det(g_\tau)^{e_\tau}`$ from $`\rho_{\kappa,e}(g)`$ gives

```math
v^{\mathsf T}G\rho_{\kappa,e}(g)v=\prod_{\tau\in\Phi}\left(\det(g_\tau)^{e_\tau}\prod_{1\le h< N_\tau}\det g_\tau[S_h,S_h]^{\kappa(\tau)(h)}\right).
```

**Comparison with the weight minors.** Fix $`\tau\in\Phi`$ and write $`A=g_\tau`$; since $`g_\tau\in\mathrm{GL}(n_\tau,\mathbb C)`$, we have $`\det A\ne 0`$. First consider the constant weight $`w^{(0)}(a)=e_\tau`$ on $`n_\tau`$. In the [weight-minor factor](../definitions/grh_weight_minors.md) $`m_{w^{(0)}}(A)`$, the threshold set $`\{a\in n_\tau:w^{(0)}(a)\ge t\}`$ is $`n_\tau`$ for $`t\le e_\tau`$ (principal minor $`\det A`$) and $`\varnothing`$ for $`t>e_\tau`$ (principal minor $`1`$), while the denominator is $`\det A`$ for $`t\le 0`$ and $`1`$ for $`t>0`$. Since $`\det A\ne 0`$, every factor cancels to $`1`$ except on $`0< t\le e_\tau`$ when $`e_\tau\ge 0`$ (contributing $`e_\tau`$ factors of $`\det A`$) or on $`e_\tau< t\le 0`$ when $`e_\tau<0`$ (contributing $`-e_\tau`$ factors of $`(\det A)^{-1}`$). In all cases, including $`n_\tau=\varnothing`$ (where $`\det A=1`$), $`m_{w^{(0)}}(A)=\det(A)^{e_\tau}`$.

Next, since $`p_\tau(a)\ge 0`$ for every $`a\in n_\tau`$, the condition $`p_\tau(a)< h< N_\tau`$ holds if and only if $`1\le h< N_\tau`$ and $`a\in S_h`$, so

```math
w_\tau(a)=e_\tau+\sum_{1\le h< N_\tau}\kappa(\tau)(h)\,\mathbf 1_{a\in S_h}.
```

If $`N_\tau=0`$, then $`w_\tau=w^{(0)}`$ and the product over $`1\le h< N_\tau`$ is empty, giving $`m_{w_\tau}(A)=\det(A)^{e_\tau}\prod_{1\le h< N_\tau}\det A[S_h,S_h]^{\kappa(\tau)(h)}`$. If $`N_\tau\ge 1`$, put $`w^{(m)}(a)=e_\tau+\sum_{1\le r\le m}\kappa(\tau)(r)\,\mathbf 1_{a\in S_r}`$ for $`0\le m< N_\tau`$, so that $`w^{(N_\tau-1)}=w_\tau`$. Because each indicator $`\mathbf 1_{a\in S_r}=\mathbf 1_{p_\tau(a)< r}`$ is non-increasing in $`p_\tau(a)`$ and each $`\kappa(\tau)(r)\ge 0`$, every $`w^{(h-1)}`$ is non-increasing in $`p_\tau`$. Hence for $`1\le h< N_\tau`$, every $`a\in S_h`$ and $`b\in n_\tau\setminus S_h`$ satisfy $`p_\tau(a)< h\le p_\tau(b)`$ and therefore $`w^{(h-1)}(b)\le w^{(h-1)}(a)`$. Since $`\det A\ne 0`$ and $`\kappa(\tau)(h)\ge 0`$, [the effect of raising weights on an upper set of indices](grh_weight_minors_add_ite.md) yields

```math
m_{w^{(h)}}(A)=m_{w^{(h-1)}}(A)\,\det A[S_h,S_h]^{\kappa(\tau)(h)}.
```

By induction on $`h`$ from $`0`$ to $`N_\tau-1`$, we obtain $`m_{w_\tau}(g_\tau)=\det(g_\tau)^{e_\tau}\prod_{1\le h< N_\tau}\det g_\tau[S_h,S_h]^{\kappa(\tau)(h)}`$. Taking the product over $`\tau\in\Phi`$ gives the value computed above.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurOrthogonality.lean#L78-L89)

```lean
/-- Let v be the evaluation vector of weight κ at the permutation matrices of orderings p_τ. For
g in ∏_τ GL(n_τ, ℂ), the coefficient ⟨v, ρ(g)v⟩ of weight (κ, e) is ∏_τ m(g_τ), m = `weightMinors`
for the weight e_τ + λ(τ, p_τ(i)). -/
lemma weylRep_coeff_eq_prod_weightMinors {n} [∀ τ, Fintype (n τ)] (p : ∀ τ, n τ ≃ Fin (rankAt n τ))
  g : let v := weylEval n κ (permArray p); v ⬝ᵥ weylGramOver *ᵥ weylRep κ e g *ᵥ v = ∏ τ,
    weightMinors (e τ + diagramWeight (rankAt n) κ ⟨τ, p τ ·⟩) (g τ) := by
  simp [-mulVec_smul, weylKernel, eval_rowSubst, minor, highestPoly, tableauPoly, diagramWeight,
    RingHom.map_det,
    Units.smul_def, ← prod_mul_distrib, Finsupp.single_apply, ite_and, sum_range (n := rankAt ..)]
  congr!; induction @univ (Fin _) _ using cons_induction <;> simp [*,
    mul_left_comm (_ ^ e _), add_comm (ite ..), ← add_assoc]
  rename_i h _ _ _
  rw [weightMinors_add_ite, mul_comm, ← det_reindex_self (.trans (castLEquiv h.is_le')
    ((p _).subtypeEquiv fun _ ↦ .rfl).symm), ← det_transpose] <;>
    rcongr <;> simp_intro .. [permArray]; gcongr; lia
```

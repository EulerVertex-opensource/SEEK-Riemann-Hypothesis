---
type: lemma
title: "Schur’s lemma for tuples of unitary matrices"
status: draft
source:
  kind: note
depends_on: [lib_schur_module_irreducible, grh_ext_weyl_eval, grh_schur_diagonal, grh_fock_pairing_to_poly_nabla_basis, grh_map_nabla_basis_eq_mul_weyl_eval, grh_schur_square_part_mul_vec, grh_row_subst_weyl_kernel_perm_array, grh_to_poly_weyl_eval, grh_is_std_tableau_set_epsilon, grh_schur_map]
uses_definitions: [grh_schur_2, grh_weyl_eval, grh_perm_array, grh_row_pos, lib_fischer_pairing, grh_to_poly, grh_weyl_index_fam, grh_std_tableau, grh_is_std_tableau_set, grh_hook_number, grh_highest_poly]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "scalar_of_commute_schur"
  module: "Lib.GLn.Branching.Branching"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Branching/Branching.lean"
  lines: "40-53"
  statement_hash: "3913db0480be"
  proof_hash: "afd46b99df77"
---

## Statement

Let $`\Phi`$ be a finite set, and for each $`\tau\in\Phi`$ let $`n_\tau`$ be a finite row set and $`\kappa_\tau\colon\mathbb N\to\mathbb N`$ a function. Put $`N_\tau=|n_\tau|`$ and let $`I_{n,\kappa}=\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(n_\tau,N_\tau,\kappa_\tau)`$ be the [Weyl index set](../definitions/grh_weyl_index_fam.md). The factor at $`\tau`$ is the set of [chosen standard tableaux](../definitions/grh_std_tableau.md) with entries in $`n_\tau`$ and $`\kappa_\tau(h)`$ columns of height $`h`$ for each $`0\le h< N_\tau`$. For a tuple $`g=(g_\tau)_{\tau\in\Phi}`$ of complex square matrices with row and column sets $`n_\tau`$, write $`S_\kappa(g)`$ for the [Schur matrix](../definitions/grh_schur_2.md), indexed by $`I_{n,\kappa}\times I_{n,\kappa}`$.

Let $`T`$ be a complex matrix indexed by $`I_{n,\kappa}\times I_{n,\kappa}`$. Suppose that for every such tuple $`g`$ satisfying $`g_\tau^*g_\tau=\mathbf 1_{n_\tau}`$ for every $`\tau\in\Phi`$, one has $`TS_\kappa(g)=S_\kappa(g)T`$. Then there exists $`c\in\mathbb C`$ such that $`T=c\,\mathbf 1_{I_{n,\kappa}}`$, where $`\mathbf 1`$ denotes an identity matrix.

## Proof

This is Schur's lemma for the irreducible representation $`g\mapsto S_\kappa(g)`$, the matrix model of the outer tensor product of the Schur modules in [Schur modules are irreducible for the general linear and unitary groups](../library/fulton_harris_representation_theory/assets/lib_schur_module_irreducible.md). We prove it directly in the matrix model, with a highest weight vector. Let $`p_\tau=\mathrm{num}_\tau`$ be the [fixed numbering of rows](../definitions/grh_row_pos.md), $`\delta_p`$ its [indicator array](../definitions/grh_perm_array.md), and $`v=b^{n,\kappa}(\delta_p)`$ the [Weyl evaluation vector](../definitions/grh_weyl_eval.md) at it. Write $`\lambda(\tau,r)=\sum_{r< h< N_\tau}\kappa_\tau(h)`$ and $`\mathrm{wt}_i(\tau,a)`$ for the number of entries equal to $`a`$ in $`i_\tau`$.

**Step 1: commutation on $`v`$.** Let $`G`$ be a generic tuple of square matrices and $`A`$ the complex polynomial ring in their entries. For each finite row set $`n_\tau`$, the [theorem on the chosen standard tableaux](grh_is_std_tableau_set_epsilon.md) gives a [standard tableau set](../definitions/grh_is_std_tableau_set.md) for $`(n_\tau,N_\tau,\kappa_\tau)`$. By Cauchy–Binet, each substituted minor product $`b_i(GY)`$ is an $`A`$-linear combination of products of tableau polynomials of the same block shapes. Applying the spanning property over $`A`$ in each block and multiplying the expansions gives $`b_i(GY)=\sum_j c_{ij}b_j(Y)`$ with $`c_{ij}\in A`$. Over $`A`$ or $`\mathbb C`$, the products $`b_j`$ are independent: in a relation, group terms by the tableau in one block and use its independence over the polynomial ring in the remaining blocks' variables. Each grouped coefficient vanishes, and repeating over the remaining blocks forces every scalar coefficient to vanish. Thus the defining expansion of the Schur matrix gives $`c_{ij}=S_\kappa(G)_{ij}`$. Evaluation at a complex tuple $`g`$ sends this row to row $`i`$ of $`S_\kappa(g)`$ by [Schur base change](grh_schur_map.md), since evaluation is a unital ring homomorphism and the source and target ranks coincide in every block. Each coordinate of $`(S_\kappa(G)T-TS_\kappa(G))v`$ is therefore a polynomial vanishing on every unitary tuple by hypothesis. Zariski density of the product of the unitary groups gives $`S_\kappa(g)Tv=TS_\kappa(g)v`$ for every complex tuple $`g`$.

**Step 2: $`v`$ is a weight vector.** Fix $`\tau`$ and $`a\in n_\tau`$, and let $`D`$ be the family of diagonal matrices with entry $`2`$ at the row $`a`$ of block $`\tau`$ and $`1`$ elsewhere. By [the Schur matrix of a diagonal tuple](grh_schur_diagonal.md), $`S_\kappa(D)`$ is diagonal with entries $`2^{\mathrm{wt}_i(\tau,a)}`$. A minor of $`\delta_p`$ on rows $`r_0,\dots,r_{h-1}`$ of block $`\tau`$ and columns $`0,\dots,h-1`$ is nonzero only if $`\{p_\tau(r_s)\}=\{0,\dots,h-1\}`$. So $`v_i\ne0`$ forces every column of height $`h`$ of $`i_\tau`$ to consist of the rows $`b`$ with $`p_\tau(b)< h`$. Then $`\mathrm{wt}_i(\tau,a)=\sum_{p_\tau(a)< h< N_\tau}\kappa_\tau(h)=\lambda(\tau,p_\tau(a))`$. Hence $`S_\kappa(D)v=2^{\lambda(\tau,p_\tau(a))}v`$.

**Step 3: $`Tv`$ is a multiple of $`v`$.** Put $`u=Tv`$. For any $`\tau\in\Phi`$ and $`a\in n_\tau`$, taking $`D`$ as in Step 2 gives $`S_\kappa(D)u=TS_\kappa(D)v=2^{\lambda(\tau,p_\tau(a))}u`$ by Step 1; comparing $`i`$-th coordinates with Step 2 shows $`2^{\mathrm{wt}_i(\tau,a)}u_i=2^{\lambda(\tau,p_\tau(a))}u_i`$, so $`u_i\ne0`$ implies $`\mathrm{wt}_i(\tau,a)=\lambda(\tau,p_\tau(a))`$ for all $`\tau`$ and $`a`$. Let $`\varphi(P)=\langle\mathrm{poly}_\kappa(u),P\rangle_F`$ be the [Fock pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md) with the polynomial of $`u`$ under the [map from Weyl coordinates to polynomials](../definitions/grh_to_poly.md); since the Fock pairing is $`\mathbb C`$-bilinear, $`\varphi`$ is $`\mathbb C`$-linear. By [the Fock pairing with a standard minor product](grh_fock_pairing_to_poly_nabla_basis.md), $`\varphi(b_i)=Hu_i`$, where $`H=\langle f^+_{\kappa,N},f^+_{\kappa,N}\rangle_F`$ is the integer [hook number](../definitions/grh_hook_number.md) of the [highest polynomial](../definitions/grh_highest_poly.md) $`f^+_{\kappa,N}`$ over $`\mathbb Z`$. Evaluating $`f^+_{\kappa,N}`$ at the integer array $`E`$ with $`E_{(\tau,r),c}=1`$ if $`r=c`$ and $`0`$ otherwise (the identity matrix in the first $`N_\tau`$ columns of each block $`\tau`$) makes every leading principal $`h\times h`$ minor ($`0\le h< N_\tau`$) the determinant of an $`h\times h`$ identity matrix, hence $`1`$; thus $`f^+_{\kappa,N}(E)=1\ne0`$, so $`f^+_{\kappa,N}`$ has at least one nonzero integer coefficient in its monomial expansion $`f^+_{\kappa,N}=\sum_d c_d X^d`$. By the monomial formula for the Fock pairing,

```math
H=\sum_d d!\,c_d^2
```

is a sum of nonnegative integers with at least one strictly positive term (since $`d!=\prod_w d(w)!\ge1`$ and $`c_d^2\ge1`$ whenever $`c_d\ne0`$), so $`H`$ is a positive integer and hence nonzero in $`\mathbb C`$. From $`\varphi(b_i)=Hu_i`$, the condition $`\varphi(b_i)\ne0`$ implies $`u_i\ne0`$ and therefore $`\lambda(\tau,p_\tau(a))=\mathrm{wt}_i(\tau,a)`$ for all $`\tau`$ and $`a`$. The [factorization of a linear form on a tableau minor product at a row permutation](grh_map_nabla_basis_eq_mul_weyl_eval.md) then gives $`\varphi(b_i)=\varphi\bigl(f^+_\kappa(\delta_p^{\mathsf T}X)\bigr)v_i`$ for every $`i`$. Dividing by $`H\ne0`$ gives $`u=cv`$ with $`c=\varphi\bigl(f^+_\kappa(\delta_p^{\mathsf T}X)\bigr)/H`$.

**Step 4: conclusion.** Let $`y`$ be an array with $`\Delta_n^{1}(y)\ne0`$, so that every square part $`y^\square_\tau`$ is invertible. By [the Schur matrix of the square part](grh_schur_square_part_mul_vec.md), $`b^{n,\kappa}(y)=S_\kappa(y^\square)v`$, and by Steps 1 and 3,

```math
T\,b^{n,\kappa}(y)=S_\kappa(y^\square)\,Tv=c\,S_\kappa(y^\square)v=c\,b^{n,\kappa}(y).
```

The linear maps $`T`$ and $`c\mathbf 1`$ thus agree on every Weyl evaluation vector with nonzero determinant product, so they are equal, by [Weyl evaluations with nonzero determinant product determine linear maps](grh_ext_weyl_eval.md) (over $`\mathbb C`$, with entry set $`\mathbb C`$ and determinant exponents identically $`1`$).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Branching/Branching.lean#L40-L53)

```lean
/-- Schur's lemma: a complex matrix commuting with the Schur matrix S_κ(g) for every tuple g of
unitary matrices g_τ is scalar.

Known result: Contravariant form on Weyl's lattice, Fischer product, irreducibility under U(n). -/
lemma scalar_of_commute_schur {T} (h : ∀ g : ∀ τ, Matrix (n τ) _ ℂ, (∀ τ, (g τ)ᴴ * g τ = 1) →
  Commute T (schur κ g)) : T ∈ Set.range (scalar _) := by
  let v : _ → ℂ := weylEval n κ (permArray (rowPos n)); have H g i := by
    simpa +contextual [Ring.lie_def, ↓map_mulVec, Matrix.map_sub, (h ..).eq, Function.comp_def,
      ← mulVec_mulVec] using
      zariski_dense_unitary (n := n) g ((⁅schur κ (genericMatrixAt ℂ n), T.map C⁆ *ᵥ C ∘ v) i)
  have p i :=
    map_nablaBasis_eq_mul_weylEval (rowPos n) i (fockPairing ℂ (toPoly n κ (T *ᵥ v))) fun k τ a ↦ by
    have := (toPoly_injective (by simp [v, rowSubst_weylKernel_permArray]; rfl) : schur κ (fun σ ↦
      diagonal (if σ = τ ∧ · ≍ a then 2 else 1)) *ᵥ v = (_ : ℂ) • v) ▸ congr(‖$(H _ i)‖)
    simp_all [schur_diagonal, ite_and]
  use ?_, toLin'.injective (ext_schur_weylEval (rowPos n) (by
    simp_all [← funext (H _), -mulVec_mulVec, ← mulVec_smul, v, ← toPoly_weylEval, mul_assoc]
    rw [funext p]; tauto))
```

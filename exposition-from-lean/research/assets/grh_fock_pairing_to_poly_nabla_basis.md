---
type: lemma
title: "The Fock pairing with a standard minor product recovers a coordinate times the hook number"
status: draft
source:
  kind: note
depends_on: [grh_map_nabla_basis_eq_mul_weyl_eval, grh_row_subst_weyl_kernel_perm_array, grh_schur_diagonal, grh_ext_weyl_eval, grh_schur_square_part_mul_vec, grh_sum_schur_smul_nabla_basis, grh_fits_ranks_refl, grh_to_poly_weyl_eval]
uses_definitions: [lib_fischer_pairing, grh_to_poly, grh_nabla_basis, grh_hook_number, grh_rank_at, grh_row_pos, grh_weyl_kernel, grh_perm_array, grh_row_subst, grh_weyl_index_fam, grh_std_tableau, grh_weyl_gram, grh_highest_poly, grh_weyl_eval, grh_schur_2, grh_diagram_weight, grh_tableau_weight, grh_square_part, grh_schur_det_exp]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "fockPairing_toPoly_nablaBasis"
  module: "Lib.GLn.SchurModule.Gram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Gram.lean"
  lines: "135-147"
  statement_hash: "f03202b17462"
  proof_hash: "33028cc08f95"
---

## Statement

Let $`\Phi`$ be a finite set, let $`R`$ be a commutative ring, and let $`n=(n_\tau)_{\tau\in\Phi}`$ be a family of finite row sets. Put $`N_\tau=|n_\tau|`$. Let $`\kappa\colon\Phi\to\mathbb N\to\mathbb N`$ be arbitrary. Write $`I_{n,\kappa}`$ for the finite set of [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md), choosing at each $`\tau`$ a filling from the set $`\mathcal T^{\mathrm{std}}(n_\tau,N_\tau,\kappa_\tau)`$ of [chosen standard tableaux](../definitions/grh_std_tableau.md) for rows $`n_\tau`$, heights $`h< N_\tau`$, and column multiplicities $`\kappa_\tau(h)`$. For $`i\in I_{n,\kappa}`$, let $`b_i=b_i^{R,n,\kappa}`$ be the [product of the minors](../definitions/grh_nabla_basis.md) specified by the columns of these fillings. Each column of height $`h`$ specifies an ordered tuple of rows in its block, and the minor uses those rows and the first $`h`$ columns. These polynomials lie in $`R[X_{(\tau,a),c}\mid \tau\in\Phi,\ a\in n_\tau,\ c\in\mathbb N]`$, with columns numbered from zero.

Let $`G_{n,\kappa}`$ be the integer [Weyl Gram matrix](../definitions/grh_weyl_gram.md) of coefficients of the Weyl kernel in the minor-product basis; we write $`G_{n,\kappa}`$ also for its entrywise image in $`R`$. Let $`\mathrm{poly}_\kappa(\xi)=\sum_{i\in I_{n,\kappa}}(G_{n,\kappa}\xi)_i b_i`$ be the [map from Weyl coordinates to polynomials](../definitions/grh_to_poly.md). Write $`\langle P,Q\rangle_F=P(\partial)Q(0)`$ for the [Fock pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md) over the relevant coefficient ring. Let $`f^+_{\kappa,N}`$ be the [highest polynomial](../definitions/grh_highest_poly.md) over $`\mathbb Z`$: the product, over $`\tau\in\Phi`$ and $`h< N_\tau`$, of the leading $`h\times h`$ minors in block $`\tau`$, raised to the powers $`\kappa_\tau(h)`$, with rows in each block numbered by $`\{0,\ldots,N_\tau-1\}`$. Put $`H=H_{\kappa,N}=\langle f^+_{\kappa,N},f^+_{\kappa,N}\rangle_F`$, the integer [hook number](../definitions/grh_hook_number.md).

Given any $`\xi\colon I_{n,\kappa}\to R`$, assume $`R`$ is an integral domain of characteristic zero. Then for every $`k\in I_{n,\kappa}`$,
```math
\big\langle \mathrm{poly}_\kappa(\xi),b_k\big\rangle_F=(H\cdot 1_R)\xi_k.
```

## Proof

Fix $`k\in I_{n,\kappa}`$. Let $`e_\tau=\mathrm{num}_\tau\colon n_\tau\to\{0,\ldots,N_\tau-1\}`$ be the [fixed numbering of rows](../definitions/grh_row_pos.md). Let $`p=\delta_e`$ be the [indicator array](../definitions/grh_perm_array.md), with $`p_{(\tau,a),c}=1`$ if $`e_\tau(a)=c`$ and $`0`$ otherwise. For any array $`y`$ over $`R`$ on the same indices, let $`b^{n,\kappa}(y)=(b_i(y))_{i\in I_{n,\kappa}}`$ be the [Weyl evaluation vector](../definitions/grh_weyl_eval.md) and let $`K_y=f^+_\kappa(y^{\mathsf T}X)`$ denote the [Weyl kernel](../definitions/grh_weyl_kernel.md) at $`y`$. Write $`S_\kappa(A)`$ for the [Schur matrix](../definitions/grh_schur_2.md) at a family $`A`$ of square matrices on the row sets. Denote [row substitution](../definitions/grh_row_subst.md) by $`U_A`$, so that $`U_A f(X)=f(AX)`$ blockwise: $`U_A`$ is the $`R`$-algebra endomorphism sending $`X_{(\tau,b),c}`$ to $`\sum_{a\in n_\tau}(A_\tau)_{b,a}X_{(\tau,a),c}`$, and $`U_{A^{\mathsf T}}`$ sends $`X_{(\tau,a),c}`$ to $`\sum_{b\in n_\tau}(A_\tau)_{b,a}X_{(\tau,b),c}`$. We check that $`U_A`$ and $`U_{A^{\mathsf T}}`$ are adjoint for the Fock pairing, i.e., $`\langle U_A f,g\rangle_F=\langle f,U_{A^{\mathsf T}}g\rangle_F`$ for all polynomials $`f`$ and $`g`$. For any polynomial $`g`$, any $`\tau\in\Phi`$, $`b\in n_\tau`$, and $`c\in\mathbb N`$, the formal chain rule gives
```math
\frac{\partial}{\partial X_{(\tau,b),c}}\bigl(U_{A^{\mathsf T}}g\bigr)=\sum_{a\in n_\tau}(A_\tau)_{b,a}\,U_{A^{\mathsf T}}\!\left(\frac{\partial g}{\partial X_{(\tau,a),c}}\right).
```
Indeed, both sides vanish on constants; for a variable $`g=X_{(\tau',a'),c'}`$, both sides equal $`(A_\tau)_{b,a'}`$ if $`(\tau',c')=(\tau,c)`$ and $`0`$ otherwise; both sides are $`R`$-linear in $`g`$; and the product rule together with multiplicativity of $`U_{A^{\mathsf T}}`$ preserves the identity under products. Since the variables generate the polynomial ring as an $`R`$-algebra, this identity holds for all $`g`$. Next, from $`\langle f,g\rangle_F=(f(\partial)g)(0)`$ we have $`\langle r,g\rangle_F=r\,g(0)`$ for any constant $`r\in R`$, and $`\langle f\cdot X_u,g\rangle_F=\langle f,\partial g/\partial X_u\rangle_F`$ for every variable $`X_u`$ because partial derivatives commute. We now prove $`\langle U_A f,g\rangle_F=\langle f,U_{A^{\mathsf T}}g\rangle_F`$ for all $`g`$ by induction on $`f`$. For a constant $`f=r\in R`$, $`U_A r=r`$ and $`(U_{A^{\mathsf T}}g)(0)=g(0)`$ since $`U_{A^{\mathsf T}}`$ maps every variable to a homogeneous linear combination of variables, so $`\langle U_A r,g\rangle_F=r\,g(0)=\langle r,U_{A^{\mathsf T}}g\rangle_F`$. Sums follow by $`R`$-linearity of $`U_A`$ and bilinearity of $`\langle\cdot,\cdot\rangle_F`$. Finally, if the identity holds for $`f`$ and every polynomial in the second argument, then for any variable $`X_{(\tau,b),c}`$,
```math
\begin{aligned}
\langle U_A(f\cdot X_{(\tau,b),c}),g\rangle_F
&=\sum_{a\in n_\tau}(A_\tau)_{b,a}\langle (U_A f)\cdot X_{(\tau,a),c},g\rangle_F
=\sum_{a\in n_\tau}(A_\tau)_{b,a}\left\langle U_A f,\frac{\partial g}{\partial X_{(\tau,a),c}}\right\rangle_F\\
&=\sum_{a\in n_\tau}(A_\tau)_{b,a}\left\langle f,U_{A^{\mathsf T}}\!\left(\frac{\partial g}{\partial X_{(\tau,a),c}}\right)\right\rangle_F
=\left\langle f,\frac{\partial}{\partial X_{(\tau,b),c}}\bigl(U_{A^{\mathsf T}}g\bigr)\right\rangle_F
=\langle f\cdot X_{(\tau,b),c},U_{A^{\mathsf T}}g\rangle_F.
\end{aligned}
```
Since every polynomial is built from constants by addition and multiplication by variables, the adjoint of $`U_A`$ for the Fock pairing is $`U_{A^{\mathsf T}}`$.

Let $`f_R`$ be the polynomial obtained from $`f^+_{\kappa,N}`$ by mapping coefficients to $`R`$; it is the highest polynomial over $`R`$. The definition of the kernel gives $`K_p=f_R(QX)`$, where $`(Q_\tau X_\tau)_{i,c}=X_{(\tau,e_\tau^{-1}(i)),c}`$. This renaming preserves monomial exponents up to permutation of the variables. The monomial formula for the Fock pairing pairs distinct monomials to zero and gives each monomial the product of its exponent factorials as its self-pairing. Thus the renaming preserves the pairing. Since the Fock pairing commutes with coefficient maps, applied to the integer coefficient map, we get
```math
\langle K_p,K_p\rangle_F=\langle f_R,f_R\rangle_F=H\cdot1_R.
```

For each $`j\in I_{n,\kappa}`$, put $`L(b_j)=\langle K_p,b_j\rangle_F`$, using the linear functional $`L(f)=\langle K_p,f\rangle_F`$. To apply the [factorization of a linear form on a tableau minor product at a row permutation](grh_map_nabla_basis_eq_mul_weyl_eval.md), suppose $`L(b_j)\ne0`$ and fix a row $`a\in n_\tau`$. Let $`D`$ be the diagonal matrix family with diagonal entry $`2`$ in row $`(\tau,a)`$ and $`1`$ in every other row. Put $`d=\sum_{e_\tau(a)< h< N_\tau}\kappa_\tau(h)`$, the [diagram weight](../definitions/grh_diagram_weight.md) $`\lambda_{N,\kappa}(\tau,e_\tau(a))`$ at that row position, and let $`w=\mathrm{wt}_j(\tau,a)`$ be the [number of entries](../definitions/grh_tableau_weight.md) equal to $`a`$ in the filling $`j_\tau`$. The transpose of $`D`$ is diagonal and hence block triangular in the numbering $`e`$. By [triangular row substitution on a Weyl kernel at a permutation array](grh_row_subst_weyl_kernel_perm_array.md) we have $`U_D K_p=2^d K_p`$. Each minor in $`b_j`$ acquires a factor of $`2`$ for each occurrence of the scaled row, by multilinearity of the determinant, so $`U_D b_j=2^w b_j`$. Since $`D^{\mathsf T}=D`$, adjointness gives
```math
2^d L(b_j)=\langle U_D K_p,b_j\rangle_F
=\langle K_p,U_D b_j\rangle_F=2^w L(b_j).
```
Cancellation in the domain gives equality of the two powers in $`R`$. Characteristic zero makes the map $`\mathbb N\to R`$ injective, and powers of $`2`$ are strictly increasing on $`\mathbb N`$. Hence $`d=w`$, which gives the weight inequality required by that factorization in every row whenever $`L(b_j)\ne0`$. The factorization now gives, for every $`j\in I_{n,\kappa}`$,
```math
L(b_j)=\langle K_p,K_p\rangle_F\,b^{n,\kappa}(p)_j=(H\cdot1_R)\,b^{n,\kappa}(p)_j.
```

Take any array $`y`$ and form its [square part](../definitions/grh_square_part.md) $`A`$ by $`A_\tau(a,b)=y_{(\tau,a),e_\tau(b)}`$. The coefficient of $`X_{(\tau,a),c}`$ in row $`i`$, column $`c`$ of $`Q_\tau A_\tau^{\mathsf T}X_\tau`$ is $`A_\tau(a,e_\tau^{-1}(i))=y_{(\tau,a),i}`$. Thus the defining substitution for $`K_y`$ is the one for $`U_{A^{\mathsf T}}K_p`$. By the [Schur matrix expansion of a basis polynomial after row substitution](grh_sum_schur_smul_nabla_basis.md), with [reflexivity of the rank-fit condition](grh_fits_ranks_refl.md) and the vanishing of the [Schur determinant exponent](../definitions/grh_schur_det_exp.md) for equal row families, the substitution $`U_A b_k`$ is $`\sum_{j\in I_{n,\kappa}} S_\kappa(A)_{kj}b_j`$. The determinant factor in that expansion is $`1`$ because all its exponents are zero. Adjointness, linearity, and the formula for $`L(b_j)`$ therefore give
```math
\langle K_y,b_k\rangle_F=L(U_A b_k)
=(H\cdot1_R)\sum_{j\in I_{n,\kappa}}S_\kappa(A)_{kj}\,b^{n,\kappa}(p)_j
=(H\cdot1_R)\,b^{n,\kappa}(y)_k.
```
The last equality holds because [the Schur matrix of the square part sends the permutation-array evaluation to the original evaluation](grh_schur_square_part_mul_vec.md): $`S_\kappa(A)b^{n,\kappa}(p)=b^{n,\kappa}(y)`$.

Since $`R`$ is a commutative ring and $`\Phi`$ and each $`n_\tau`$ are finite, [the Gram polynomial of a Weyl evaluation vector is the Weyl kernel](grh_to_poly_weyl_eval.md) gives $`\mathrm{poly}_\kappa(b^{n,\kappa}(y))=K_y`$ for every array $`y`$ over $`R`$. Hence the two $`R`$-linear maps $`\zeta\mapsto\langle\mathrm{poly}_\kappa(\zeta),b_k\rangle_F`$ and $`\zeta\mapsto(H\cdot1_R)\zeta_k`$ agree on every $`b^{n,\kappa}(y)`$. Apply the fact that [Weyl evaluations with nonzero determinant product determine linear maps](grh_ext_weyl_eval.md), with the entry set equal to all of $`R`$ and the determinant exponent family identically zero. The entry set is infinite because $`\mathbb N`$ embeds in $`R`$, and the evaluated determinant factor is always $`1\ne0`$. The codomain $`R`$ is free of rank one over itself. That result identifies the two linear maps, and evaluating them at $`\xi`$ proves the claimed formula.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L135-L147)

```lean
/-- Over a domain of characteristic zero, the Fock pairing of the polynomial Σ_i (Gξ)_i b_i, G
the Gram matrix, with the basis element b_k equals the hook number times the coordinate ξ_k. -/
@[simp] lemma fockPairing_toPoly_nablaBasis k : fockPairing R (toPoly n κ ξ) (nablaBasis R n κ k) =
  hookNumber κ (rankAt n) * ξ k := by
  have H j := map_nablaBasis_eq_mul_weylEval (rowPos n) j (fockPairing R
    (weylKernel n κ (permArray (rowPos n)))) fun k τ a ↦ by
    have := fockPairing_rowSubst (fun _ ↦ diagonal (if mk _ · = ⟨τ, a⟩ then 2 else 1))
      (weylKernel n κ (permArray (rowPos n))) (nablaBasis R n κ j)
    simp_all [rowSubst_weylKernel_permArray, schur_diagonal, diagonal_apply]
    norm_cast at *; simp_all
  erw [fockPairing_rowSubst, rowSubst_rowSubst] at H
  simp [rowSubst, ← eq_symm_apply] at H
  exact congr($((ext_weylEval 0 fun y _ ↦ schur_squarePart_mulVec (rowPos n)
    y ▸ by simp [fockPairing_rowSubst, H, hookNumber, map_fockPairing, -eq_intCast, mul_left_comm] :
    (fockPairing _).flip _ ∘ₗ toPoly .. = algebraMap ℤ R _ • .proj k)) ξ)
```

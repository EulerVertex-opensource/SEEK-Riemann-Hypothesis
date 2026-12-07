---
type: lemma
title: "Rapid decay of the unitary theta kernel under a right-invertibility condition"
status: draft
source:
  kind: note
depends_on: [grh_exists_norm_name_le, grh_vac_elem_mem_finite_part, grh_space_one_le_height, grh_space_height_pos, grh_exists_short_isotropic, grh_exists_short_basis_matrix, grh_vec_at_point_hom, grh_coord_matrix_mul_ne_zero, grh_u3f1_apply, grh_theta_kernel_moderate_growth, grh_apply_vec_at_point_add, grh_is_theta_functional_raw_theta]
uses_definitions: [grh_vec_to_mat, grh_weighted_norm, grh_pair_theta, grh_integrated, grh_name, grh_vac_elem, grh_space_height, grh_pair_theta_ker, grh_weil_data, grh_space_2, grh_is_schwartz_bruhat_2, grh_schrodinger_comb, grh_real_heis, grh_space_move, grh_rat_map, grh_vec_at_point, grh_space_theta, grh_coord_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairTheta_decay_of_onto"
  module: "Lib.Weil.DualPair.KernelDecay"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/KernelDecay.lean"
  lines: "141-148"
  statement_hash: "7c728d4c0215"
  proof_hash: "dad5be46ebf5"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_{E,f}`$ and $`\mathbb A_E`$ for its finite and full adele rings. Let $`n,n'`$ be finite index sets with sign functions $`s:n\to\{\pm1\}`$ and $`s':n'\to\{\pm1\}`$. Let $`S`$ and $`T`$ be [pointed Hermitian spaces](../definitions/grh_space_2.md) of signs $`s`$ and $`s'`$, respectively. A pointed space $`V`$ consists of a Gram matrix $`J_V`$ over $`E`$ and an invertible adelic matrix $`x_V`$ such that $`x_V^*J_Vx_V`$ is the diagonal sign matrix at each infinite place and the identity at the finite adeles. Write $`G(E,s)`$ and $`G(E,s')`$ for the corresponding standard adelic unitary groups, with these same local forms. Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$ that are trivial on the rational norm-one elements.

Let $`R`$ be a commutative ring with $`1\ne0`$ and let $`\phi:\mathbb A_{E,f}\to R`$ be a unital ring homomorphism. Let $`P`$ be a set of finite places of $`E`$ with $`P\cap\overline P=\varnothing`$. Let $`\Psi:\mathbb A_{E,f}^{n'\times n}\to\mathbb C`$ be [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`P`$. This means that $`\Psi(e_Py)=\Psi(y)`$ for every $`y`$, that $`\Psi`$ is locally constant, and that all $`e_Py`$ with $`\Psi(y)\ne0`$ lie in a single compact set. Here $`e_P`$ has component $`1`$ at places in $`P`$ and $`0`$ elsewhere. For $`y`$ in this domain, put $`\mathrm{vec}^{-1}(y)=(y_{ij})_{i\in n',\,j\in n}`$, the [matrix](../definitions/grh_vec_to_mat.md) of $`y`$. Assume that for every $`y`$ with $`\Psi(y)\ne0`$, the transpose of $`\phi(\mathrm{vec}^{-1}(y))`$ has a left inverse over $`R`$, where $`\phi`$ acts entrywise. Equivalently, $`\phi(\mathrm{vec}^{-1}(y))`$ has a right inverse over $`R`$.

Put $`V=\mathrm{Hom}(S,T)`$, with Gram matrix $`J_T\otimes J_S^{-\mathsf T}`$ and adelic frame $`x_T\otimes x_S^{-\mathsf T}`$. Let $`\theta^{S,T}_{a,b}(f)(g,h)=\theta_V(\omega_{a,b}(g,h)f)`$ be the [pair theta kernel](../definitions/grh_pair_theta.md), where $`\theta_V`$ is the theta functional of $`V`$ and $`\omega_{a,b}`$ is the pair Weil representation with character twist $`a(\det h)b(\det g)^{-1}`$. Put $`F_v=I_V(v)\bigl(\mathcal N_P(\Psi)\varphi^\circ_V\bigr)`$. Here $`\varphi^\circ_V`$ is the [vacuum vector](../definitions/grh_vac_elem.md), $`\mathcal N_P(\Psi)`$ is the operator given by the [naming map](../definitions/grh_name.md), formed by applying the finite Heisenberg combination to the chosen generalized-inverse coefficients of the [Schrödinger combination map](../definitions/grh_schrodinger_comb.md) $`C^{\mathrm{Sch}}_P`$, and the [integrated action](../definitions/grh_integrated.md) $`I_V`$ integrates the archimedean Heisenberg action against $`v`$.

The variable $`v`$ belongs to the Fock space on $`\mathbb C^I`$, where $`I=V_E^\infty\times(n'\times n)`$ and the sign at $`(w,(i,j))`$ is $`s'(i)s(j)`$. This is the space of integrable functions satisfying the pointwise reproducing identity with the Gaussian $`e(z)=\exp(-\sum_{k\in I}|z_k|^2/2)`$ and the bicharacter of the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_\varepsilon`$ for those signs $`\varepsilon`$. For $`M\in\mathbb N`$ define the extended nonnegative moment, the [weighted norm](../definitions/grh_weighted_norm.md),

```math
\|v\|_{(M)}=\int_{\mathbb C^I}(1+\|z\|_\infty)^M|v(z)|\,d\mu(z),
```

where $`\mu`$ is Lebesgue measure divided by $`\pi^{|I|}`$. Write $`\mathrm{ht}_V(k)`$ for the [height](../definitions/grh_space_height.md), the inverse of the first lattice minimum of the pointed space with frame $`x_Vk`$, capped at $`1`$ before inversion. The capped minimum is the infimum of the set containing $`1`$ and all lengths of nonzero lattice vectors.

For every $`N\in\mathbb N`$ there exist $`B,M\in\mathbb N`$ and $`C\in\mathbb R`$ such that for every such $`v`$, every $`g\in G(E,s)`$, and every $`h\in G(E,s')`$, if $`\|v\|_{(M)}<\infty`$, then

```math
\bigl|\theta^{S,T}_{a,b}(F_v)(g,h)\bigr|\,\mathrm{ht}_T(h)^N
\le C\,\|v\|_{(M)}\,\mathrm{ht}_S(g)^B,
```

with the finite moment on the right viewed as a real number.

## Proof

Fix $`N\in\mathbb N`$. By definition of the [theta kernel](../definitions/grh_pair_theta_ker.md) $`\mathcal K^{S,T}_{a,b}`$, the space $`\mathcal S(V)`$ is a complex Banach space and $`\mathcal K^{S,T}_{a,b}\in\mathcal K^{S,T}(\mathcal S(V))`$ is a theta kernel for the pair $`(S,T)`$ with representation $`\omega_{a,b}`$ and functional $`\theta_V`$. Applying [joint moderate growth of a theta kernel](grh_theta_kernel_moderate_growth.md) to $`\mathcal K^{S,T}_{a,b}`$ therefore yields constants $`K\in\mathbb R`$ and $`A\in\mathbb N`$ such that, with $`\rho=\mathrm{ht}_S(g)`$, $`H=\mathrm{ht}_T(h)`$, and $`L=\theta_V\circ\omega_{a,b}(g,h)`$, one has

```math
|L(f)|\le K\|f\|(\rho H)^A
```

for every $`g,h`$ and every $`f\in\mathcal S(V)`$. Also $`\rho\ge1`$ and $`H>0`$, since [the adelic height is at least one](grh_space_one_le_height.md) and is [positive](grh_space_height_pos.md).

Let $`Z`$ be the uniform real bound coefficient supplied by the [uniform height bound for short basis matrices](grh_exists_short_basis_matrix.md) for $`S`$. Apply the [weighted Fock moment bound for the adelic Weil kernel](grh_exists_norm_name_le.md) with the column index sets $`p=\{*\}`$ and $`q=n`$, the input vector $`f_0=\varphi^\circ_V`$, the functional $`\ell=\theta_V`$, and parameters $`N,A,K,Z`$. The input vector belongs to the finite part of $`\mathcal S(V)`$, since [the vacuum element lies in the finite part](grh_vac_elem_mem_finite_part.md). The estimate supplies one constant $`C`$ before $`v,g,h`$ are chosen. The moderate-growth bound and the two height inequalities verify its analytic hypotheses. For $`H>2`$ it additionally requires short column matrices on both sides, isotropy on one side, invariance of $`\ell`$ under the specified rational Heisenberg translations, and one of two alternatives. We verify the alternative given by nonvanishing on the nonzero locus of $`\Psi`$.

Suppose $`H>2`$. By the existence of [a short nonzero isotropic vector at height greater than two](grh_exists_short_isotropic.md) for $`T`$ at $`h`$, choose a nonzero one-column matrix $`d`$ over $`E`$ with $`d^*J_Td=0`$. Its column belongs to the lattice ball of the [moved space](../definitions/grh_space_move.md) $`T\cdot h`$ of radius $`2/H`$. By the uniform height bound for short basis matrices for $`S`$ at $`g`$, choose an invertible matrix $`c`$ over $`E`$ whose columns belong to the lattice ball of $`S\cdot g`$ of radius $`Z\rho`$. The product of the two radii is $`(2/H)(Z\rho)=Z\rho(2/H)`$, as required by the estimate. The isotropy condition holds on the $`T`$ side.

For the translation-invariance condition, let $`z\in\mathrm{Mat}_{n'\times n}(E)`$ and $`Q=zc^*J_S`$. By the [adelic coordinates of a rational matrix in the Hom space](grh_vec_at_point_hom.md), the translation vector $`u=\mathrm{vec}(\widetilde Q)`$, where $`\widetilde Q`$ is the [adelic matrix](../definitions/grh_rat_map.md) of $`Q`$ in the chosen frames of $`T`$ and $`S`$, is the [adelic coordinate vector](../definitions/grh_vec_at_point.md) $`x_V^{-1}\mathrm{vec}(Q)`$ of a rational vector of $`V`$. In the function realization $`f(x)=\theta^{\mathrm{raw}}_V(\varrho_V(x)f)`$ for $`f\in\mathcal S(V)`$, $`\theta_V(f)=f(0)`$ by the definition of the [theta functional](../definitions/grh_space_theta.md) ($`\theta_V=\theta^{\mathrm{raw}}_V\circ\varrho_V(0)`$). The [pointwise formula for the Heisenberg action](grh_u3f1_apply.md) at $`0`$, together with $`\beta(0,u)=1`$, gives $`(\varrho_V(u)f)(0)=f(u)`$. Applying [quasi-periodicity of theta functions under rational translations](grh_apply_vec_at_point_add.md) to $`\gamma=\mathrm{vec}(Q)`$ and $`x=0`$, together with $`\beta(u,0)=1`$, yields $`f(u)=f(0)`$. Behind this identity lies [invariance of the raw theta functional](grh_is_theta_functional_raw_theta.md) on the rational-vector subgroup: $`\theta^{\mathrm{raw}}_V(\varrho_V(u)f)=\theta^{\mathrm{raw}}_V(f)`$ holds in the untransported branch by definition, and in the transported branch by moving $`\varrho_V(u)`$ past the transporting Weil operator via Weil–Heisenberg covariance and applying rational invariance of the signed-space theta functional at the transported rational vector. Thus $`\ell(\varrho_V(u)f)=f(u)=f(0)=\ell(f)`$ for every such $`z`$ and every $`f\in\mathcal S(V)`$.

To verify nonvanishing, let $`c_{\mathbb A}`$ denote the entrywise adelic image of $`c`$. The invertible adelic matrix $`X=g^{-1}x_S^{-1}c_{\mathbb A}`$ has underlying matrix the [coordinate matrix](../definitions/grh_coord_matrix.md) $`g^{-1}\tilde c`$. For each $`y`$ with $`\Psi(y)\ne0`$, apply the [nonvanishing of a product with the adjoint of a finite adelic coordinate matrix](grh_coord_matrix_mul_ne_zero.md) for $`T`$ with the nonzero column matrix $`d`$, the point $`h`$, the invertible matrix $`X`$, and the finite adelic matrix $`\mathrm{vec}^{-1}(y)`$. The required left inverse of $`\phi(\mathrm{vec}^{-1}(y))^{\mathsf T}`$ is the assumed one. Writing a subscript $`f`$ for the finite adelic component, the lemma gives

```math
\bigl((h^{-1}\tilde d)_f\bigr)^*\,\mathrm{vec}^{-1}(y)\,(g^{-1}\tilde c)_f\ne0.
```

This is the required nonvanishing for every $`y`$ with $`\Psi(y)\ne0`$. The entire lattice-matrix condition in the weighted Fock moment bound is conditional on $`H>2`$, so the same estimate applies when $`H\le2`$.

Set $`M=N+A`$ and $`B=N+2A`$. For every $`v,g,h`$ with finite $`\|v\|_{(M)}`$, the estimate now yields

```math
|L(F_v)|H^N\le C\,\|v\|_{(N+A)}\,\rho^{N+2A}.
```

The equality $`L(F_v)=\theta^{S,T}_{a,b}(F_v)(g,h)`$ follows from the definition of $`\theta^{S,T}_{a,b}`$. Substituting $`H`$, $`\rho`$, $`B`$, and $`M`$ gives the stated bound.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/KernelDecay.lean#L141-L148)

```lean
/-- Let P ∩ P̄ = ∅, Ψ Schwartz–Bruhat above P, supported on matrices right invertible after a
ring map φ: 𝔸_f → R ≠ 0. Each N has B, M, C with |θ_{a,b}(v⊗Ψ⊗vac)(g,h)|·ht(h)^N ≤
C·mom_M(v)·ht(g)^B for all g, h and v with mom_M(v) finite.

Known result: Theta kernels of unitary dual pairs: functoriality, seesaw, growth, rapid decay. -/
lemma pairTheta_decay_of_onto (h : ∀ y, Ψ y ≠ 0 → HasLeftInv ((vecToMat y).map φ)ᵀ) N : ∃ B M C,
  ∀ v g h, weightedNorm M v ≠ ⊤ → ‖pairTheta S T a b (integrated _ v (name _ P Ψ (vacElem _))) (g,
  h)‖ * T.height h ^ N ≤ C * (weightedNorm M v).toReal * S.height g ^
  B := (pairThetaKer ..).moderate_growth.elim fun _ ⟨_, H⟩ ↦ ⟨_, _,
  (exists_norm_name_le a b hP' vacElem_mem_finitePart ..).imp fun _ D v g k ↦ (D v g k (θ _) _
  _ · (one_le_height g) (height_pos k) (H g k) (T.exists_short_isotropic · |>.imp fun x ⟨o, i, e⟩ ↦
  (S.exists_short_basis_matrix.choose_spec g).rec fun Y u ↦ ⟨_, _, _, e, u, (mul_comm ..).le, .inl
  i, by simp [← vecAtPoint_hom], .inl (T.coordMatrix_mul_ne_zero o (_ * (_ * Y.map _)) ∘ h · :)⟩))⟩
```

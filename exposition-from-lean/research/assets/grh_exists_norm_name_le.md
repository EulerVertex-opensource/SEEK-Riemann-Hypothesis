---
type: lemma
title: "A weighted Fock moment bound for the adelic Weil kernel"
status: draft
source:
  kind: note
depends_on: [grh_exists_enorm_le_mul_weighted_norm_of_sub, grh_is_locally_constant_rho_fin_vec, grh_name_mem_finite_part, grh_exists_has_fund_domain_to_adele, grh_mat_preserves_std_form, grh_gram_at_point_eq_map, grh_map_j, grh_integrated_name, grh_name_eq_zero_of_invariant, grh_move_vec_at_point, grh_rho_integrated_real_coord, lib_adele_fundamental_domain_volume, grh_space_omega_u3f1]
uses_definitions: [grh_space_finite_part, grh_weighted_norm, grh_space_move, grh_mat_to_vec, grh_rat_map, grh_coord_matrix, grh_vec_to_mat, grh_std_form_2, grh_integrated, grh_name, grh_space_hom, grh_adelic_heis, grh_g_mat, grh_heisenberg_rep, grh_to_adele_2, grh_quot_mean, grh_fin_vec_2, grh_base_lattice, grh_arch_coords, grh_real_coord, grh_scale_idele, grh_space_2, grh_weil_data, grh_fock_space, grh_is_schwartz_bruhat_2, grh_real_heis_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_norm_name_le"
  module: "Lib.Weil.DualPair.KernelDecay"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/KernelDecay.lean"
  lines: "80-132"
  statement_hash: "a3277da95eb5"
  proof_hash: "c451d42f41ee"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place. Write $`\mathbb A_E`$ and $`\mathbb A_{E,f}`$ for its adeles and finite adeles, $`\widehat{\mathcal O}_E`$ for its integral finite adeles, and $`u_{\mathbb A}`$ for the diagonal image of a rational vector or matrix $`u`$. Let $`n,n',p,q`$ be finite index sets, and let $`s\colon n\to\{\pm1\}`$ and $`s'\colon n'\to\{\pm1\}`$ be sign functions. Write $`J_{s,\mathbb A}`$ for the [standard adelic form](../definitions/grh_std_form_2.md), with matrix $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places, and let $`G(E,s)`$ be its adelic unitary group, whose elements we identify with their [adelic matrices](../definitions/grh_g_mat.md). Use the analogous notation for $`s'`$. Let $`S=(J_S,x_S)`$ and $`T=(J_T,x_T)`$ be [spaces with adelic frames](../definitions/grh_space_2.md) of signs $`s`$ and $`s'`$. Thus $`J_S`$ is a matrix over $`E`$, $`x_S`$ is invertible over $`\mathbb A_E`$, and $`x_S^*(J_S)_{\mathbb A}x_S=J_{s,\mathbb A}`$, with the corresponding identity for $`T`$.

Fix continuous circle-valued characters $`a,b`$ of the norm-one adelic group that are trivial on its rational points, and fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Put $`V=\mathrm{Hom}(S,T)`$, the [Hom space](../definitions/grh_space_hom.md), with Gram matrix $`J_T\otimes (J_S^{-1})^{\mathsf T}`$, frame $`x_T\otimes(x_S^{-1})^{\mathsf T}`$, and signs $`s'(i)s(j)`$ on $`n'\times n`$. Write $`\mathcal S(V)`$ for the adelic vacuum model with its $`L^1`$ norm, $`\varrho`$ for its Heisenberg operators, and $`I_V(v)f`$ for its [integrated archimedean action](../definitions/grh_integrated.md). The pair Weil action $`\omega_{a,b}(g,h)`$ on this model is the Weil operator for the action $`u\mapsto hug^{-1}`$ on adelic matrices, multiplied by $`a(\det h)b(\det g)^{-1}`$. Put $`\iota=V_E^\infty\times(n'\times n)`$ and let $`\mathcal F_\varepsilon`$ be the Gaussian [Fock model](../definitions/grh_fock_space.md) on $`\mathbb C^\iota`$, with sign $`\varepsilon(w,i,j)=s'(i)s(j)`$ and its $`L^1`$ norm. For $`m\in\mathbb N`$, define its extended nonnegative moment, the [weighted norm](../definitions/grh_weighted_norm.md), by

```math
\|v\|_{(m)}=\int_{\mathbb C^\iota}(1+\|u\|_\infty)^m|v(u)|\,d\mu_\iota(u),
\qquad d\mu_\iota=\pi^{-|\iota|}\,d\mathrm{Leb}.
```

Let $`P`$ be a set of finite places satisfying $`P\cap\overline P=\varnothing`$. Let $`\Psi\colon\mathbb A_{E,f}^{n'\times n}\to\mathbb C`$ be [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`P`$. This means that $`\Psi(e_Py)=\Psi(y)`$, where $`e_P`$ has component $`1`$ on $`P`$ and $`0`$ elsewhere, that $`\Psi`$ is locally constant, and that the vectors $`e_Py`$ for which $`\Psi(y)\ne0`$ lie in a compact subset of $`\mathbb A_{E,f}^{n'\times n}`$. Write $`\mathcal N=\mathcal N_P(\Psi)`$ for the bounded operator assigned by the [naming map](../definitions/grh_name.md) of $`V`$. Fix $`f_0\in\mathcal W_f(V)`$, the [finite part](../definitions/grh_space_finite_part.md), that is, the complex span of the finite Heisenberg translates of the vacuum.

For every $`N,A\in\mathbb N`$ and $`Y,Z\in\mathbb R`$, there exists $`C\in\mathbb R`$ with the following property. Take any $`v\in\mathcal F_\varepsilon`$, $`g\in G(E,s)`$, $`h\in G(E,s')`$, continuous complex-linear functional $`\ell\colon\mathcal S(V)\to\mathbb C`$, and $`\rho,H\in\mathbb R`$. Put $`L=\ell\circ\omega_{a,b}(g,h)`$. Assume $`\|v\|_{(N+A)}<\infty`$, $`1\le\rho`$, $`0< H`$, and

```math
|L(f)|\le Y\|f\|(\rho H)^A\qquad(f\in\mathcal S(V)).
```

Assume also that whenever $`H>2`$, there are matrices $`d\in\mathrm{Mat}_{n'\times p}(E)`$ and $`c\in\mathrm{Mat}_{n\times q}(E)`$ and real radii $`x,y`$ satisfying all of the following conditions. Set $`d'=h^{-1}x_T^{-1}d_{\mathbb A}`$ and $`c'=g^{-1}x_S^{-1}c_{\mathbb A}`$, the [coordinate matrices](../definitions/grh_coord_matrix.md) $`h^{-1}\tilde d`$ and $`g^{-1}\tilde c`$.

1. Every column of $`d`$ lies in the lattice ball of radius $`x`$ for the [moved space](../definitions/grh_space_move.md) $`T\cdot h=(J_T,x_T h)`$, and every column of $`c`$ lies in the lattice ball of radius $`y`$ for $`S\cdot g=(J_S,x_S g)`$. For a space with frame $`F`$, its lattice ball of radius $`r`$ consists of the rational vectors $`u`$ for which $`(F^{-1}u_{\mathbb A})_f`$ is integral in every coordinate and the Euclidean norm of all archimedean coordinates of $`F^{-1}u_{\mathbb A}`$ is at most $`r`$. The radii satisfy $`xy\le Z\rho(2/H)`$.
2. Either $`d^*J_Td=0`$ or $`c^*J_Sc=0`$.
3. For every $`z\in\mathrm{Mat}_{n'\times q}(E)`$ and $`f\in\mathcal S(V)`$, one has

   $`\displaystyle \ell\bigl(\varrho(\mathrm{vec}(x_T^{-1}(zc^*J_S)_{\mathbb A}x_S))f\bigr)=\ell(f).`$

4. Either for every $`u\in\mathbb A_{E,f}^{n'\times n}`$ with $`\Psi(u)\ne0`$ one has $`(d'_f)^*\mathrm{vec}^{-1}(u)c'_f\ne0`$, or the following implication holds for every $`f\in\mathcal S(V)`$ and $`B\in\mathbb R`$. If

```math
\big|L\big(f-\varrho(\mathrm{vec}(d'zc'^*J_{s,\mathbb A}))f\big)\big|\le B
\qquad\text{for every }z\in\mathrm{Mat}_{p\times q}(\mathbb A_E),
```

then $`|L(f)|\le B`$. Here $`\mathrm{vec}`$ [↗](../definitions/grh_mat_to_vec.md) and $`\mathrm{vec}^{-1}`$ [↗](../definitions/grh_vec_to_mat.md) identify matrices with vectors indexed by their row and column pairs, and the subscript $`f`$ on a matrix denotes its finite-adelic component.

Under these hypotheses,

```math
|L(I_V(v)\mathcal N f_0)|\,H^N\le C\,\|v\|_{(N+A)}\,\rho^{N+2A},
```

where the finite moment on the right is regarded as a real number.

## Proof

Put $`f_1=\mathcal N f_0`$ and $`m=N+A`$. Since [the naming operator preserves the finite part](grh_name_mem_finite_part.md), $`f_1`$ belongs to the finite part. Let $`\alpha`$ be the finite idele in the Weil datum. By [local constancy of finite adelic Heisenberg orbits on the finite part](grh_is_locally_constant_rho_fin_vec.md), the map sending a finite-adelic vector $`u`$ to $`\varrho(\lambda_f(u))f_1`$ is locally constant, where $`\lambda_f(u)`$ is the [finite-place vector embedding](../definitions/grh_fin_vec_2.md), with coordinates $`(0,\alpha u_i)`$. Since $`\lambda_f(0)=0`$, its value at zero is $`f_1`$, so there is a neighborhood $`U`$ of $`0`$ in $`\mathbb A_{E,f}^{n'\times n}`$ on which $`\varrho(\lambda_f(u))f_1=f_1`$. Each local ring of integers $`\mathcal O_v`$ is compact (as the valuation ring of a complete discretely valued field with finite residue field), so $`\widehat{\mathcal O}_E`$, whose subspace topology is the product topology on $`\prod_v\mathcal O_v`$, is a compact topological additive group by Tychonoff's theorem, and $`\widehat{\mathcal O}_E^{n'\times n}`$ is compact in the product topology. Since scalar multiplication $`\mathbb A_{E,f}\times\mathbb A_{E,f}^{n'\times n}\to\mathbb A_{E,f}^{n'\times n}`$ is continuous, the scaled set $`K=\alpha^{-1}\widehat{\mathcal O}_E^{n'\times n}`$ is compact. Because scalar multiplication sends $`\{0\}\times K`$ to $`\{0\}\subseteq U`$, each $`x\in K`$ has an open neighborhood $`V_x`$ paired with a neighborhood $`W_x`$ of $`0`$ in $`\mathbb A_{E,f}`$ satisfying $`W_x V_x\subseteq U`$; covering $`K`$ by finitely many $`V_x`$ and intersecting the corresponding $`W_x`$ yields a neighborhood $`W`$ of $`0`$ in $`\mathbb A_{E,f}`$ such that $`cK\subseteq U`$ for every $`c\in W`$. Since $`W\cap\widehat{\mathcal O}_E`$ is a neighborhood of $`0`$ in the compact topological additive group $`\widehat{\mathcal O}_E`$, continuity of subtraction gives an open neighborhood $`W_0`$ of $`0`$ in $`\widehat{\mathcal O}_E`$ with $`W_0-W_0\subseteq W\cap\widehat{\mathcal O}_E`$. Finitely many translates $`x+W_0`$ cover $`\widehat{\mathcal O}_E`$, so by the pigeonhole principle two integers $`0\le a< b`$ have images in $`\widehat{\mathcal O}_E`$ lying in the same translate; their difference $`M=b-a`$ is then a positive integer whose image in $`\mathbb A_{E,f}`$ belongs to $`W_0-W_0\subseteq W`$. Consequently, for every $`w\in\widehat{\mathcal O}_E^{n'\times n}`$ we have $`\alpha^{-1}w\in K`$ and hence $`M(\alpha^{-1}w)=\alpha^{-1}Mw\in U`$. In $`\lambda_f(\alpha^{-1}Mw)`$ the unit $`\alpha\in\mathbb A_{E,f}^\times`$ cancels $`\alpha^{-1}`$, giving coordinates $`(0,Mw_i)`$, so

```math
\varrho((0,Mw))f_1=\varrho(\lambda_f(\alpha^{-1}Mw))f_1=f_1\qquad(w\in\widehat{\mathcal O}_E^{n'\times n}).
```

By the existence of a [volume-one fundamental domain](grh_exists_has_fund_domain_to_adele.md) for $`E`$ in its adeles, fix $`R>0`$ such that each adele can be moved by addition of a rational element into the product of the archimedean sup-norm ball of radius $`R`$ and $`\widehat{\mathcal O}_E`$. Apply this statement coordinatewise to matrices when needed. Let $`\kappa_w`$ be the archimedean component at $`w`$ of the [scaling idele](../definitions/grh_scale_idele.md) $`\xi_{\mathcal W}`$, and put $`\sigma=\max_w|\kappa_w^{-1}|`$. Set

```math
D_0=\max\{2,\,2M|p\times q|R\sigma|Z|\}.
```

Define $`J\colon\mathcal F_\varepsilon\to\mathcal S(V)`$ by $`J(u)=I_V(u)f_1`$. This is bounded by the bounded bilinearity of $`I_V`$. For fixed $`g,h,\ell,\rho,H`$ satisfying the hypotheses, set $`F=L\circ J`$ and $`t=D_0\rho/H>0`$. The operator norm bound for $`L`$ and submultiplicativity give

```math
\|F\|\le \|J\|\,|Y|(\rho H)^A.
```

The [weighted Fock-space bound from small Heisenberg differences](grh_exists_enorm_le_mul_weighted_norm_of_sub.md) gives a nonnegative constant $`C_m`$ independent of $`t,F,v`$. For $`t\ge0`$ it gives the bound $`|F(v)|\le C_m\|F\|t^m\|v\|_{(m)}`$ for finite moment, provided the following implication holds when $`t<1`$. For every $`u\in\mathcal F_\varepsilon`$ and every real $`B`$, if $`|F(u)-F(\varrho_\varepsilon(w)u)|\le B`$ for every $`w\in\mathbb C^\iota`$ with $`\|w\|_\infty\le t`$, then $`|F(u)|\le B`$. Here $`\varrho_\varepsilon`$ is the [Fock Heisenberg operator](../definitions/grh_real_heis_op.md). The stated real bound follows from the lemma's extended-norm bound by taking real values, since the moment and the other factor are finite. It remains to verify this implication for $`t<1`$.

Suppose $`t<1`$. Then $`H>D_0\rho\ge2`$, so take $`d,c,x,y`$ as in the hypotheses. For adelic $`p\times q`$ matrices $`z`$, define $`W(z)=\mathrm{vec}(d'zc'^*J_{s,\mathbb A})`$ and $`U(z)=\varrho(W(z))`$. In vector coordinates $`W`$ has matrix $`K=d'\otimes(c'^*J_{s,\mathbb A})^{\mathsf T}`$ by Kronecker multiplication and matrix vectorization. Since [the matrix of an adelic unitary element preserves the standard form](grh_mat_preserves_std_form.md), the [adelic Gram matrix in standard coordinates](grh_gram_at_point_eq_map.md) gives

```math
(d')^*J_{s',\mathbb A}d'=(d^*J_Td)_{\mathbb A},\qquad
(c')^*J_{s,\mathbb A}c'=(c^*J_Sc)_{\mathbb A}.
```

Since $`J_{s,\mathbb A}`$ is diagonal, self-adjoint and squares to the identity, the Gram matrix of $`(c'^*J_{s,\mathbb A})^{\mathsf T}`$ for $`J_{s,\mathbb A}^{\mathsf T}`$ is $`((c')^*J_{s,\mathbb A}c')^{\mathsf T}`$. Thus, since the standard form for the product signs is the Kronecker product $`J_{s',\mathbb A}\otimes J_{s,\mathbb A}^{\mathsf T}`$, the Gram matrix of $`K`$ is the Kronecker product of the first displayed Gram matrix with the transpose of the second. This product is zero by the isotropy hypothesis. Consequently the standard Hermitian pairing of any two vectors $`W(z_1),W(z_2)`$ vanishes. In the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) the Heisenberg multiplier on such a pair is the standard additive character evaluated at zero, hence is $`1`$. The representation law gives $`U(z_1)U(z_2)=U(z_1+z_2)`$.

For a rational $`p\times q`$ matrix $`\xi`$, the dual-pair action sends the matrix associated to $`W(\xi_{\mathbb A})`$ to

```math
hd'\xi_{\mathbb A}(c')^*J_{s,\mathbb A} g^{-1}
=x_T^{-1}(d\xi c^*J_S)_{\mathbb A}x_S.
```

Indeed, $`hd'=x_T^{-1}d_{\mathbb A}`$ and $`(g^{-1})^*J_{s,\mathbb A}g^{-1}=J_{s,\mathbb A}`$. The frame identity gives $`(x_S^{-1})^*J_{s,\mathbb A}=(J_S)_{\mathbb A}x_S`$. Since [the adelic Weil representation intertwines the Heisenberg operators](grh_space_omega_u3f1.md), the pair Weil operator intertwines the Heisenberg operators for this change of variables. Its scalar character factor commutes with the Heisenberg action. Applying the rational invariance of $`\ell`$ with $`z=d\xi`$ therefore gives $`LU(\xi_{\mathbb A})=L`$. Together with the additive law just proved, this shows that $`z\mapsto L(U(z)f)`$ is periodic under the diagonal rational matrices for every $`f`$. It is continuous by strong continuity of the Heisenberg action.

Let $`\Lambda(f)=\int_{\mathbb A_E^{p\times q}/E^{p\times q}}L(U(\tilde z)f)\,dz`$ be the [quotient mean](../definitions/grh_quot_mean.md) of $`z\mapsto L(U(z)f)`$ on the quotient by the rational matrices. This quotient is compact, since [the rational matrices form a lattice of covolume one](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md), and the mean uses its Haar probability measure. The descended function is continuous and integrable. Linearity and the Heisenberg isometry give $`|\Lambda(f)|\le\|L\|\|f\|`$, so $`\Lambda`$ is a continuous complex-linear functional. Translation invariance of the quotient mean and the additive law imply $`\Lambda(U(z)f)=\Lambda(f)`$ for every adelic $`z`$.

If the first alternative of condition 4 holds, the [vanishing of an invariant functional on mixed-model operators](grh_name_eq_zero_of_invariant.md), applied with $`d',c'`$ and $`\Lambda`$, gives $`\Lambda(\mathcal N f)=0`$ for every $`f`$. Since [the integrated Fock action commutes with the name operator](grh_integrated_name.md), $`J(u)=\mathcal N I_V(u)f_0`$, so $`\Lambda(J(u))=0`$. Thus if $`|L(J(u)-U(z)J(u))|\le B`$ for all adelic $`z`$, taking the quotient mean gives $`|L(J(u))|\le B`$ by the norm bound for the quotient mean. If the second alternative of condition 4 holds, it gives the same implication directly with $`f=J(u)`$.

Now fix arbitrary $`u\in\mathcal F_\varepsilon`$ and $`B\in\mathbb R`$ satisfying the small-translation premise of the Fock estimate. Multiplication by $`M`$ is bijective on adelic matrices because $`M\in E^\times`$ maps to an adelic unit. To bound the difference $`L(J(u)-U(z)J(u))`$ for every $`z`$, it therefore suffices to consider $`z=Mz_0`$. Choose a rational matrix $`\xi`$ such that $`z_1=z_0+\xi_{\mathbb A}`$ has integral finite entries and every archimedean entry has modulus at most $`R`$. Periodicity gives $`L(U(Mz_0)J(u))=L(U(Mz_1)J(u))`$.

The lattice-ball hypotheses give integral finite entries for $`d'`$ and $`c'`$. Since $`\widehat{\mathcal O}_E`$ is a subring stable under the involution and $`(J_{s,\mathbb A})_f`$ is the identity, each entry of $`W(z_1)_f`$ is integral. Hence the pure finite translation by $`W(Mz_1)_f`$ fixes $`f_1`$. At every infinite place, each entry in column $`i`$ of $`d'`$ has modulus at most $`x`$, and each entry in column $`j`$ of $`c'`$ has modulus at most $`y`$, by the respective Euclidean column bounds. In the matrix product for $`W(z_1)`$, each summand indexed by $`(i,j)\in p\times q`$ therefore has modulus at most $`Rxy\le 2R|Z|\rho/H`$. For each such summand the column bounds ensure $`x,y\ge0`$. When there are no such pairs, the sum is zero. Summing and applying the scaling in the [archimedean Fock coordinates](../definitions/grh_real_coord.md) $`c_\infty`$ gives

```math
\|c_\infty(W(Mz_1))\|_\infty
\le 2M|p\times q|R\sigma|Z|\,\rho/H\le t.
```

By the [archimedean and finite actions on the integrated Heisenberg representation](grh_rho_integrated_real_coord.md) and the finite stabilizer identity, if $`w=c_\infty(W(Mz_1))`$, then $`U(Mz_1)J(u)=J(\varrho_\varepsilon(w)u)`$. The small-translation premise bounds the absolute value of the difference under $`L`$ by $`B`$. By periodicity and bijectivity of multiplication by $`M`$, this gives the required bound for every adelic $`z`$. The preceding quotient-mean argument or the second alternative of condition 4 now gives $`|F(u)|\le B`$. This proves the implication required by the Fock estimate.

Applying that estimate and the operator norm bound yields

```math
|L(I_V(v)f_1)|H^N
\le C_m\|J\||Y|D_0^{N+A}\|v\|_{(N+A)}\rho^{N+2A},
```

since $`(\rho H)^A(\rho/H)^{N+A}H^N=\rho^{N+2A}`$ for $`H>0`$. The coefficient $`C_m\|J\||Y|D_0^{N+A}`$ depends only on the data fixed before $`v,g,h,\ell,\rho,H`$, so it supplies the required $`C`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/KernelDecay.lean#L80-L132)

```lean
/-- Decay estimate. For P ∩ P̄ = ∅, Ψ Schwartz–Bruhat above P, f₀ in 𝒲_f, some C gives
|L(v⊗Ψ⊗f₀)|·H^N ≤ C·mom_{N+A}(v)·ρ^{N+2A}, L = ℓ∘ω_{a,b}(g,h), whenever the moment is
finite, ρ ≥ 1, H > 0, ‖L‖ ≤ Y(ρH)^A and, if H > 2, there are matrices d, c with columns in
L_h, L_g, one of them isotropic, |d_i||c_j|H ≤ 2Zρ, ℓ invariant under the rational maps z
c*J_S, and, for d′ = h⁻¹x_T⁻¹d, c′ = g⁻¹x_S⁻¹c, either d′_f* y c′_f ≠ 0 whenever Ψ(y) ≠ 0,
or |Lf| ≤ sup_z |L(f − ϱ(d′zc′*ε)f)| (z adelic, ε the standard form) for all f. -/
lemma exists_norm_name_le {f₀} (hf : f₀ ∈ finitePart _) N A Y Z : ∃ C, ∀ v g h (ℓ : _ →L[ℂ] ℂ) ρ H,
  let L := ℓ ∘L pairWeil S T a b (g, h); weightedNorm (N + A) v ≠ ⊤ → 1 ≤ ρ → 0 < H → (∀ f, ‖L f‖ ≤
    Y * ‖f‖ * (ρ * H) ^ A) → (2 < H → ∃ d c x y, (∀ i : p, d.col i ∈ (T.move h).latticeBall x) ∧
    (∀ j : q, c.col j ∈ (S.move g).latticeBall y) ∧ x * y ≤ Z * ρ * (2 / H) ∧ (dᴴ * T.J * d = 0 ∨
    cᴴ * S.J * c = 0) ∧ (∀ (z : Matrix _ q E) f, ℓ (ϱ _ (matToVec (T.ratMap S (z * cᴴ * S.J))) f) =
    ℓ f) ∧ ((∀ y, Ψ y ≠ 0 → ((T.coordMatrix h d).map snd)ᴴ * (vecToMat y * (S.coordMatrix g c).map
    snd) ≠ 0) ∨ ∀ f B, (∀ z, ‖L (f - ϱ _ (T.coordMatrix h d ⊗ₖ ((S.coordMatrix g c)ᴴ *
  stdForm E s)ᵀ *ᵥ z) f)‖ ≤ B) → ‖L f‖ ≤ B)) → ‖L (integrated _ v (name _ P Ψ f₀))‖ * H ^ N ≤
    C * (weightedNorm (N + A) v).toReal * ρ ^ (N + 2 * A) := by
  obtain ⟨⟨C, hC⟩, ⟨M, hM, hL⟩, R, _, -, _, hb, -, -, hA⟩ :=
    @exists_enorm_le_mul_weightedNorm_of_sub .., exists_natCast_smul_mem_of_isCompact E
    (stdLattice.isCompact_stdLattice.smul (α (E := E))⁻¹.1) ((isLocallyConstant_rho_finVec
    (name_mem_finitePart P Ψ hf)).eventually_eq 0), exists_hasFundDomain_toAdele (E := E)
  use ?_
  intro v g h ℓ ρ t L hv hρ _ hY H; grw [le_abs_self Y, (mul_right_comm ..).le] at hY
  grw (transparency := .default) [← toReal_enorm, toReal_mono (mul_ne_top ofReal_ne_top hv) (hC
    (max 2 _ * ρ / t) (L ∘L (integrated _).flip _) (by positivity) fun l v B o ↦ ?_),
    toReal_ofReal_mul, L.opNorm_comp_le, L.opNorm_le_bound (by positivity) hY]
  simp [field, mul_pow, pow_add, div_pow, two_mul]; rw [mul_comm]; congr!; positivity
  obtain ⟨d, c, _, _, h₀, h₁, h₅, h₂, h₃, h₄⟩ := H (by grw [hρ] at l; field_simp at l; grind)
  set K := T.coordMatrix h d ⊗ₖ _
  have mul x y f : ϱ _ (K *ᵥ x) (ϱ _ (K *ᵥ y) f) = (S.hom T).ϱ (K *ᵥ (x + y)) f := by
    simp [adelicHeis, star_mulVec, dotProduct_mulVec, K, -Matrix.mul_assoc]
    cases h₂ <;> simp only [coordMatrix, gram_mul (mat _), mat_preserves_stdForm,
      gram_at_point_eq_map, *] <;> simp
  have hp f : IsContPeriodic (_root_.ratVectors ..) fun d ↦ L (ϱ _ (K *ᵥ d) f) := ⟨by fun_prop, by
    rintro _ ⟨ξ, ⟨⟩⟩ _; simpa [↓← mul, K, L, ↓kronecker_mulVec_eq_matToVec, pairWeil, ω_ϱ, -Rep.mul,
      coordMatrix, Space.ratMap, ← h.mat.mul_assoc, ← mat_mul, S.map_J,
      g⁻¹.mat_preserves_stdForm] using! h₃ (d * vecToMat ξ) _⟩
  clear_value L
  have e := by simpa using strongIntegral_apply _ (fun _ ↦ L ∘L _) (hp · |>.integrable_out)
  refine h₄.elim (fun h₄ k ↦ ?_) (· _ B)
    (((by simpa : (M : E) ≠ 0).isUnit.map toAdele).smul_bijective.2.forall.2 fun d ↦ ?_)
  simpa [quotMean, integral_sub, (hp _).integrable_out, ← e, integrated_name,
    name_eq_zero_of_invariant hP' _ _
    (fun z f ↦ (e _).trans (by simpa [e, ↓← mul] using! quotMean_translate (hp f) z))
    h₄] using norm_quotMean_le (_root_.ratVectors ..) k
  choose a hc _ using hA ∘' d
  have b i := hb (hc i)
  simp [-mulVec_add, -mulVec_smul, IsContPeriodic, finVec.eq_unfold, Set.mem_smul_set, baseLattice,
    archCoords, move_vecAtPoint,
    forall_and, Nat.cast_smul_eq_nsmul, -nsmul_eq_mul] at hL hp h₀ h₁ b ⊢
  erw [← hp.2 _ _ ⟨_, map_nsmul _ M a⟩, ← smul_add, mulVec_smul, rho_integrated_realCoord, hL,
    Rep.rho_zero_apply]
  refine o _ ((pi_norm_le_iff_of_nonneg (by positivity)).2 ?_)
  all_goals simp_intro .. [↓mulVec_eq_sum, fst_sum, snd_sum, K, stdForm, realCoord]
  grw [norm_sum_le, division_def, ← norm_inv, ← Pi.inv_apply, norm_le_pi_norm _⁻¹]
  simp; grw (transparency := .default) [(norm_le_pi_norm ..).trans (b.1 ..), (norm_mul ..).ge,
    norm_mul_le_of_le ((PiLp.norm_apply_le _ (_, _)).trans (h₀.2 _)) ((PiLp.norm_apply_le _
    (_, _)).trans (h₁.2 _)), h₅]
  exact .trans (b := (M * ∑ _ : p × q, Z * 2 * R) * ‖(scaleIdele E).1.1⁻¹‖ * ρ / t)
    (le_of_eq (by simp; ring)) (by gcongr; exact le_max_right ..)
  intro; apply sum_mem; intros; apply_rules [mul_mem, star_mem_Ô, b.2, h₀.1, h₁.1]
```

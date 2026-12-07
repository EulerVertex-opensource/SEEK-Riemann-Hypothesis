---
type: lemma
title: "Multiplication by a modular theta kernel preserves rapid decay and principal level"
status: draft
source:
  kind: note
depends_on: [grh_apply_det_eq_char_of_tame_part, grh_mem_principal_level_iff, grh_is_open_principal_level, grh_mod_kernel_mul_kf_left]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_has_weight, grh_rapid_of_level, grh_modulus_places, grh_mod_kernel, grh_pair_theta, grh_pair_theta_ker, grh_aut_char, grh_char_of_tame_part, grh_fin_place, grh_mod_datum, grh_modulus_2, grh_pair_weil, grh_poly_vector, grh_principal_level, grh_reduce_at_2, grh_space_height, grh_space_hom, grh_space_is_moderate, grh_space_is_rapid, grh_space_theta, grh_u1d4ae]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "mul_modKernel_mem_rapidOfLevel"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "170-179"
  statement_hash: "4c7877b691f8"
  proof_hash: "c57c92fb6d65"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with Weil data $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets and let $`s:n\to\{\pm1\}`$ and $`s':n'\to\{\pm1\}`$ be sign functions. Write $`G_s=G(E,s)`$ for the product of one copy of $`U(\mathrm{diag}s)`$ at each infinite place with the finite adelic unitary group $`G_{f,n}`$ of the identity form, and define $`G_{s'}`$ using $`n',s'`$. Let $`S`$ and $`T`$ be Hermitian spaces with adelic frames carrying their forms to these standard forms, indexed by $`(n,s)`$ and $`(n',s')`$, respectively.

Let $`a,b`$ be continuous circle-valued characters of the norm-one adeles of $`E`$, trivial on the diagonally embedded norm-one elements of $`E`$. Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ coprime to its complex conjugate. Let $`N\in\mathcal O_E`$ and $`F:G_s\to\mathbb C`$, and assume that $`\mathfrak m=(N)`$. Let $`e:\Sigma_\infty(E)\to\mathbb Z`$, where $`\Sigma_\infty(E)`$ is the set of infinite places, and let $`\psi=(\psi_w)_w`$ be a family of complex multiplicative characters of the residue fields $`\kappa(w)`$ at the finite places. Here the characters are extended by zero at zero, and $`1`$ denotes the trivial character on the units with that extension. Assume that $`b`$ has weight $`e`$ and tame part $`\psi`$. This means that only finitely many $`\psi_w`$ differ from $`1`$ and that, for every norm-one adele $`u`$ with integral finite part $`u_f`$,

```math
b(u)=\left(\prod_{v\in\Sigma_\infty(E)}u_v^{e(v)}\right)\left(\prod_{w:\,\psi_w\ne 1}\psi_w(\mathrm{red}_w(u_f))\right).
```

The reductions in this formula are units because $`u_f^{-1}`$ is the CM conjugate of $`u_f`$ and is integral as well.

Assume $`F\in R^{\mathrm{lev}}(S,N)`$. A function belongs to this space if it is continuous, left invariant under the embedded rational unitary group $`\Gamma_S`$, right invariant under some open subgroup of $`G_{f,n}`$, rapidly decaying with respect to the height $`H_S`$ associated with $`S`$, and right invariant under the principal level $`K(N)`$. Rapid decay means that for each $`B\in\mathbb N`$ there is $`C\in\mathbb R`$ such that $`|F(g)|H_S(g)^B\le C`$ for every $`g\in G_s`$. The group $`K(N)`$ consists of the elements of $`K_0=G_{f,n}\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ whose entries agree with those of the identity modulo $`N\widehat{\mathcal O}_E`$, where $`\widehat{\mathcal O}_E`$ is the ring of integral finite adeles. Right invariance under $`K(N)`$ means invariance under $`g\mapsto g(1,k)`$ for every $`k\in K(N)`$.

For every function $`\Psi:\mathrm{Mat}_{n'\times n}(\mathcal O_E/\mathfrak m)\to\mathbb C`$, complex polynomial $`Q`$ with variables indexed by $`\Sigma_\infty(E)\times(n'\times n)`$, and $`h\in G_{s'}`$, assume that $`\psi_w=1`$ for every finite place $`w`$ not dividing $`\mathfrak m`$. Then

```math
\bigl[g\mapsto F(g)\,\theta^{\mathrm{mod}}(S,T,a,b,\mathfrak m,\Psi,Q,g,h)\bigr]\in R^{\mathrm{lev}}(S,N).
```

Here the modular kernel is the theta kernel of the pair $`(S,T)`$ with twists $`a,b`$, evaluated on the Schwartz datum attached to the modulus built from the archimedean Fock vector $`v_Q`$ and the finite datum $`\Psi`$, as in [Definition A.273](../definitions/grh_mod_kernel.md): the lift of $`\Psi`$ reduces entries at the set $`D`$ of places dividing $`\mathfrak m`$, its naming operator acts on the full adelic vacuum with finite translations and averaging confined to $`D\cup\overline D`$, and outside $`D\cup\overline D`$ the vacuum is unchanged. In the coordinate $`(v,i,j)`$, the Fock vector uses the conjugated variable when $`s'(i)s(j)=1`$ and the original variable when $`s'(i)s(j)=-1`$. It is the polynomial evaluated in these coordinates times the Gaussian $`\exp(-\sum_{v,i,j}|z_{v,i,j}|^2/2)`$.

## Proof

Fix $`\Psi,Q,h`$. Put $`V=\mathrm{Hom}(S,T)`$ and $`X=\mathcal S(V)`$. By [Definition A.273](../definitions/grh_mod_kernel.md), the modulus construction gives a vector $`\phi\in X`$ for $`\Psi`$ and $`v_Q`$. Write

```math
M(g)=\theta^{\mathrm{mod}}(S,T,a,b,\mathfrak m,\Psi,Q,g,h)
=\theta_V\bigl(\omega_{a,b}(g,h)\phi\bigr).
```

The pair kernel uses the complex Banach space $`X`$, as in [Theta kernel for a pair of adelic unitary groups](../definitions/grh_pair_theta_ker.md). Joint continuity of evaluation and boundedness of the linear functional $`\theta_V`$ give continuity of $`M`$. Rational invariance, applied with the identity in the second rational subgroup, gives $`M(\gamma g)=M(g)`$ for $`\gamma\in\Gamma_S`$. Hence $`FM`$ is continuous and left $`\Gamma_S`$-invariant.

We show that $`|M(g)|\le C_M H_S(g)^A`$ for some $`C_M\ge0`$ and $`A\in\mathbb N`$ independent of $`g`$. If $`n`$ is empty, $`G_s`$ is a point and the height is $`1`$, so take $`A=0`$ and $`C_M=|M(1)|`$. For the growth argument in positive dimension, write $`S=(J,x)`$, $`D_s=\mathrm{diag}(s)`$, $`J_0=J_{s,\mathbb A}`$, and $`A_g=(xg)^{-1}`$. With rational vectors embedded diagonally, put

```math
P_g=(xg)_f\widehat{\mathcal O}_E^{\,n},\qquad
L_g=E^n\cap P_g,\qquad
\Lambda_g=\{(A_gy)_\infty:y\in L_g\}.
```

Here the intersection uses the finite embedding. Equip $`W=\prod_{v\mid\infty}\mathbb C^n`$ with its Euclidean norm. By [Height from the First Minimum Capped at One](../definitions/grh_space_height.md), $`H_S(g)=\lambda_g^{-1}`$, where $`\lambda_g`$ is the infimum of $`1`$ and the lengths of the nonzero vectors of $`\Lambda_g`$.

**Compact representatives for $`H_S(g)\le 2`$.**
The lattices $`\Lambda_g`$ in $`W`$ have a common positive covolume. To see this, clear the finite denominators of $`(xg)_f`$ and its inverse to choose a positive integer $`q`$ with

```math
q\widehat{\mathcal O}_E^{\,n}\subseteq P_g\subseteq q^{-1}\widehat{\mathcal O}_E^{\,n}.
```

The Chinese remainder theorem, applied to the prime powers in $`(q^2)`$, identifies $`q^{-1}\mathcal O_E^n/q\mathcal O_E^n`$ with $`q^{-1}\widehat{\mathcal O}_E^{\,n}/q\widehat{\mathcal O}_E^{\,n}`$ via the diagonal embedding. Under this identification $`L_g/q\mathcal O_E^n`$ corresponds to $`P_g/q\widehat{\mathcal O}_E^{\,n}`$. The archimedean embedding identifies $`\mathcal O_E^n`$ with a full lattice in $`W`$ because an integral basis of $`\mathcal O_E`$ is a real basis under $`E\otimes_{\mathbb Q}\mathbb R\simeq\prod_{v\mid\infty}\mathbb C`$. Thus $`L_g`$ is a full lattice there, of covolume $`\mathrm{covol}(\mathcal O_E^n)/\mu_f(P_g)`$, where additive Haar measure $`\mu_f`$ gives $`\widehat{\mathcal O}_E^{\,n}`$ mass one. Indeed, the index and the finite volume use the same ratio relative to $`q\mathcal O_E^n`$ and $`q\widehat{\mathcal O}_E^{\,n}`$, whose covolume and measure scale by $`q^{n_0[E:\mathbb Q]}`$ and $`q^{-n_0[E:\mathbb Q]}`$, respectively, for $`n_0=|n|`$.

The normalized finite absolute values of $`\det g_f`$ have product $`1`$ because $`\overline{\det g_f}\det g_f=1`$ and conjugation permutes the factors. At each finite place the linear change-of-variables factor on additive Haar measure is the normalized absolute value of the determinant, and the adelic factor is their product. At each infinite place $`|\det g_v|=1`$, so $`g_v`$ also preserves real volume. Consequently $`\mu_f(P_g)`$ and the real Jacobian of $`(A_g)_\infty`$ are both independent of $`g`$, proving the covolume assertion. In particular, $`0<\lambda_g\le1`$ and $`H_S(g)\ge1`$.

Write $`d=\dim_{\mathbb R}W`$ and let $`v_0>0`$ be that common covolume. For $`H_S(g)\le2`$, distinct lattice points are separated by at least $`1/2`$. Choose $`R>0`$ with $`\mathrm{vol}(B_R)/v_0>(1+8R)^{d-1}`$, where $`B_R`$ is the Euclidean ball of radius $`R`$. Averaging the lattice-point count of translates of $`B_R`$ over a fundamental parallelepiped gives mean $`\mathrm{vol}(B_R)/v_0`$, by summing the indicator over lattice translates and integrating. If the points of a translate were contained in an affine subspace of dimension $`r\le d-1`$, the disjoint open balls of radius $`1/4`$ in that subspace about the points would all lie within radius $`2R+1/4`$ of one of the points. Volume comparison gives at most $`(1+8R)^r`$ points, with at most one for $`r=0`$. A translate with more than $`(1+8R)^{d-1}`$ points therefore gives lattice differences of length at most $`2R`$ spanning $`W`$ over $`\mathbb R`$. Their rational preimages span $`E^n`$ over $`E`$, since a proper $`E`$-subspace would constrain the coordinates at any one infinite place to a proper complex subspace. Choose an $`E`$-basis from the preimages and write $`Y_g\in\mathrm{GL}_n(E)`$ for the matrix of those columns.

The matrices $`A_gY_g`$ lie in a fixed compact set $`\mathcal C`$ of adelic matrices, with finite entries integral and archimedean entries bounded by $`2R`$. The frame identity $`(xg)^*J_{\mathbb A}(xg)=J_0`$ gives

```math
(Y_g^*JY_g)_{\mathbb A}=(A_gY_g)^*J_0(A_gY_g).
```

Each entry on the left is an element of $`E`$ integral at all finite places, hence in $`\mathcal O_E`$, and bounded in all infinite embeddings. Only finitely many values are possible. For each Gram matrix $`B`$ occurring, choose a rational frame $`Y_B`$ with Gram matrix $`B`$. For $`Y_g`$ with that Gram matrix, $`u=Y_BY_g^{-1}`$ preserves $`J`$. With $`\gamma=x^{-1}ux\in\Gamma_S`$, we have $`(\gamma g)^{-1}=A_gY_gY_B^{-1}x\in \mathcal C Y_B^{-1}x`$. The matrix realization of $`G_s`$ is the closed solution set of $`m^*J_0m=J_0`$. The equation gives the left inverse $`J_0^{-1}m^*J_0`$. Taking determinants and using the adjugate over the commutative adele ring gives the two-sided inverse, which is continuous in $`m`$. Thus the matrix topology agrees with the group topology on $`G_s`$. Intersect the finite union of the compact sets $`\mathcal C Y_B^{-1}x`$ with $`G_s`$ and invert to obtain a compact set $`\Omega\subseteq G_s`$ meeting every rational left orbit of height at most $`2`$.

**Moving to height at most $`2`$.**
For a given $`g`$, let $`U_v`$ be the complex span of the $`v`$-components of the vectors of $`\Lambda_g`$ of length less than $`1`$. For their rational preimages $`y,y'\in L_g`$, the Gram value $`y^*Jy'`$ is integral at every finite place, because the moved frame has finite standard form $`I_n`$ and the two coordinate vectors are integral there. At each infinite place its absolute value is less than $`1`$, by Cauchy–Schwarz and the fact that $`D_s`$ has operator norm $`1`$. The product of the absolute values over all embeddings is therefore less than $`1`$. A nonzero algebraic integer has absolute field norm at least $`1`$, so this Gram value is zero. Thus $`U_v`$ is totally isotropic for $`D_s`$. If $`p_v`$ projects orthogonally onto $`U_v`$, put $`q_v=D_sp_vD_s`$. The projections $`p_v,q_v`$ have orthogonal ranges since $`U_v\perp D_sU_v`$. The matrix

```math
z_v=I+p_v-\tfrac12 q_v
```

preserves $`D_s`$ because it acts by $`2`$ on $`U_v`$, by $`1/2`$ on $`D_sU_v`$, and by $`1`$ on their joint orthogonal complement, while $`D_s`$ interchanges the first two spaces and preserves the complement. Both $`\|z_v\|`$ and $`\|z_v^{-1}\|`$ are at most $`2`$. Let $`z=((z_v)_v,1)`$ and set $`g'=gz^{-1}`$. The finite lattice $`L_g`$ is unchanged, and the archimedean coordinates are multiplied by the $`z_v`$. Lengths less than $`1`$ double. Lengths at least $`1`$ stay at least $`1/2`$. It follows that

```math
\lambda_{g'}\ge\min(2\lambda_g,1/2),\qquad
H_S(g')\le\max(H_S(g)/2,2).
```

All such $`z`$ lie in the compact set of elements with finite component $`1`$ and $`\|z_v\|\le2`$ at every infinite place. This set is compact because each unitary factor is closed in the space of complex matrices and its intersection with the indicated ball is compact. Iterating gives $`g=g_*z_m\cdots z_1`$ with $`H_S(g_*)\le2`$, using $`m\le\lceil\log_2 H_S(g)\rceil`$ factors.

Put $`U(g)=\omega_{a,b}(g,1)`$ and $`\xi=\omega_{a,b}(1,h)\phi`$. By joint continuity of $`(g,f)\mapsto U(g)f`$ at $`(g,0)`$ and linearity in $`f`$, the operator norms are locally bounded. For $`g'`$ in a neighborhood of $`g`$, a common ball about $`0`$ is mapped by $`U(g')`$ into the unit ball. A finite cover gives a common bound $`L\ge2`$ on $`\Omega`$ and on the compact set of moves. Choose $`\gamma\in\Gamma_S`$ with $`\gamma g_*\in\Omega`$. Rational invariance and the representation law give

```math
\begin{aligned}
|M(g)|&=\bigl|\theta_V\bigl(U(\gamma g_*)U(z_m)\cdots U(z_1)\xi\bigr)\bigr|\\
&\le \|\theta_V\|\,\|\xi\|\,L^{m+1}\\
&\le \|\theta_V\|\,\|\xi\|\,L^2H_S(g)^{\lceil\log_2 L\rceil}.
\end{aligned}
```

This proves the growth bound when $`n`$ is nonempty. In either dimension case, for each $`B\in\mathbb N`$, rapid decay of $`F`$ at exponent $`A+B`$ yields

```math
|F(g)M(g)|H_S(g)^B
\le C_M |F(g)|H_S(g)^{A+B}
\le C_M C_{A+B}
```

for every $`g`$. Thus $`FM`$ has rapid decay.

Take $`k\in K(N)\subseteq K_0=K_f(E,n)`$. Write $`\rho_{\mathfrak m}`$ for entrywise reduction modulo $`\mathfrak m`$. Since $`\mathfrak m=(N)`$, [Principal level membership is equivalent to reduction to the identity](grh_mem_principal_level_iff.md) gives $`\rho_{\mathfrak m}(k)=I`$. Write $`\chi_{\mathfrak m,\psi}`$ for the character of $`\mathcal O_E/\mathfrak m`$ obtained by multiplying the residue characters over the places dividing $`\mathfrak m`$, as in [Multiplicative character attached to the tame part of a modulus](../definitions/grh_char_of_tame_part.md). By the weight and support hypotheses and Evaluation of an automorphic character on the determinant of a finite lattice stabilizer element via the tame-part character modulo $`\mathfrak m`$ [↗](grh_apply_det_eq_char_of_tame_part.md),

```math
b(\det(1,k))
=\chi_{\mathfrak m,\psi}(\det\rho_{\mathfrak m}(k))
=\chi_{\mathfrak m,\psi}(1)=1.
```

Each character takes value $`1`$ on the reduced identity. For the unit ideal the product is empty and has value $`1`$ at the sole element of the quotient. By [Right translation of the modulus theta kernel in the first unitary variable](grh_mod_kernel_mul_kf_left.md), right translation by $`(1,k)`$ in the first variable replaces $`\Psi`$ by

```math
Z\longmapsto b(\det(1,k))^{-1}\Psi\bigl(Z\rho_{\mathfrak m}(k)\bigr),
```

which equals $`\Psi`$ at every $`Z`$. Hence $`M(g(1,k))=M(g)`$. The assumed right $`K(N)`$-invariance of $`F`$ gives the same invariance for $`FM`$.

Since $`(N)=\mathfrak m\ne(0)`$, we have $`N\ne0`$ and $`K(N)`$ is open in $`G_{f,n}`$ by [Openness of the principal congruence subgroup of the finite adelic unitary group](grh_is_open_principal_level.md). Right invariance under $`K(N)`$ supplies both right-invariance requirements. Together with continuity, rational left invariance, and rapid decay, this proves $`FM\in R^{\mathrm{lev}}(S,N)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L170-L179)

```lean
lemma mul_modKernel_mem_rapidOfLevel [Field E] [CMType E] [Fintype n] [Fintype n'] [WeilData E]
  {s s'} {S : Space E n s} {T : Space E n' s'} {a b 𝔪 N F} (h𝔪 : 𝔪.ideal = .span {N}) {e ψ} [hb :
  AutChar.HasWeight b e ψ] (hF : F ∈ rapidOfLevel S N) Ψ Q h (hψ : ∀ w ∉ 𝔪.places,
  ψ w = 1 := by simp) : F * (modKernel S T a b 𝔪 Ψ Q · h) ∈ rapidOfLevel S N := by
  obtain ⟨⟨⟨⟩, q⟩, l⟩ := hF
  refine ⟨⟨⟨by fun_prop [modKernel], by grind [modKernel, pairTheta,
    (pairThetaKer ..).theta_rat_mul, Pi.mul_apply], ⟨_, isOpen_principalLevel (by simpa [*] using
    𝔪.2)⟩, (congrFun <| ?l ⟨·, ·⟩)⟩, mul_comm F _ ▸ q.mul ((pairThetaKer ..).isModerate ..)⟩, ?l⟩
  intro k; simp_all [funext_iff, modKernel_mul_Kf_left (k :=
    ⟨_, k.2.1⟩), ↓hb.apply_det_eq_charOfTamePart hψ, (𝔪.mem_principalLevel_iff h𝔪 _).1]
```

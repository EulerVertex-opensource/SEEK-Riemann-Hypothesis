---
type: lemma
title: "Operator norms of a theta kernel at a rational translate grow polynomially in the height"
status: draft
source:
  kind: note
depends_on: [grh_mahler_criterion, grh_first_minimum_pos, grh_le_first_minimum_iff, grh_space_one_le_height, grh_form_eq_zero_of_norm_mul_lt_one, grh_std_form_vec_at_point, grh_move_vec_at_point, grh_mem_and_norm_le_of_vec_at_point, lib_uniform_boundedness_principle]
uses_definitions: [grh_cm_type_2, grh_space_2, grh_g, grh_theta_kernel, grh_space_gamma, grh_space_height, grh_space_move, grh_first_minimum, grh_base_lattice, grh_arch_coords, grh_vec_at_point, grh_std_form_2, grh_to_unitary, grh_g_mat, grh_g_inf_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "ThetaKernel.exists_rat_norm_le_height"
  module: "Lib.Adelic.CuspForms.Petersson"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/Petersson.lean"
  lines: "61-87"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding inducing each infinite place](../definitions/grh_cm_type_2.md). Let $`n,n'`$ be finite index sets with sign vectors $`s\colon n\to\mathbb Z^\times`$ and $`t\colon n'\to\mathbb Z^\times`$, and let $`S`$ and $`V`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',t)`$, with [adelic unitary groups](../definitions/grh_g.md) $`G(E,s)`$ and $`G(E,t)`$. Let $`X`$ be a complex Banach space and let $`K\in\mathcal K^{S,V}(X)`$ be a [theta kernel](../definitions/grh_theta_kernel.md) with representation $`\omega_K`$. Let $`\Gamma_V\le G(E,t)`$ be the [image of the rational unitary group](../definitions/grh_space_gamma.md) of $`V`$, and let $`\mathrm{ht}_V`$ be the [height](../definitions/grh_space_height.md) attached to $`V`$. Fix $`g_0\in G(E,s)`$. Then there is $`a_0\in\mathbb N`$ such that for every natural number $`a\ge a_0`$ and every $`g\in G(E,t)`$ there exists $`\gamma\in\Gamma_V`$ with

```math
\bigl\|\omega_K(g_0,\gamma g)\bigr\|\le 2^a\mathrm{ht}_V(g)^a,
```

where $`\|\cdot\|`$ is the operator norm on continuous complex-linear endomorphisms of $`X`$.

## Proof

The idea: Mahler's criterion handles the elements of height at most $`2`$. An element $`g`$ of larger height is moved, by right multiplication with a fixed-size archimedean element $`z^{-1}`$, to an element of roughly half the height. Here $`z`$ doubles the archimedean coordinates of the short lattice vectors, which span a totally isotropic subspace at each infinite place, and stretches the other vectors by a factor of at most $`2`$. Each halving step costs one factor $`\|\omega_K(1,z)\|\le 2^a`$, and about $`\log_2\mathrm{ht}_V(g)`$ steps are needed.

**Notation.** Write $`J_t=\mathrm{diag}(t)\in M_{n'}(\mathbb C)`$. Then $`J_t^*=J_t`$ and $`J_t^2=1`$, so $`J_t`$ is unitary. On $`\mathbb C^{n'}`$ we use the Euclidean norm and the inner product $`\langle a,b\rangle=a^*b`$; on complex matrices, $`\|\cdot\|`$ is the operator norm for the Euclidean norms. The group $`U(J_t)=\{y\in M_{n'}(\mathbb C):y^*J_ty=J_t\}`$ carries the topology induced from $`M_{n'}(\mathbb C)`$. (Every $`y`$ with $`y^*J_ty=J_t`$ is invertible, with $`y^{-1}=J_ty^*J_t`$, and inversion is continuous; so this topology agrees with the topology of $`U(J_t)`$ as a subgroup of $`\mathrm{GL}_{n'}(\mathbb C)`$.) The group $`G(E,t)=G_\infty\times G_f`$ carries the product topology, where $`G_\infty=\prod_{w\mid\infty}U(J_t)`$ is the [archimedean unitary group](../definitions/grh_g_inf_2.md). An element $`g\in G(E,t)`$ is identified with its [adelic matrix](../definitions/grh_g_mat.md) under the [group isomorphism](../definitions/grh_to_unitary.md) $`G(E,t)\xrightarrow{\sim}U(J_{t,\mathbb A})`$. This identification is multiplicative: the matrix of $`gh`$ is the product of the matrices of $`g`$ and $`h`$, and the matrix of $`g^{-1}`$ is the inverse of that of $`g`$.

Write $`V=(J,x)`$. For a space $`W=(J_W,x_W)`$ of signs $`t`$ and $`\xi\in E^{n'}`$, write $`u^W(\xi)=x_W^{-1}\xi\in\mathbb A_E^{n'}`$ for its [adelic coordinates at the point](../definitions/grh_vec_at_point.md). Write $`u^W_w(\xi)\in\mathbb C^{n'}`$ for the component of $`u^W(\xi)`$ at the infinite place $`w`$ and $`u^W_f(\xi)`$ for its finite component. Put

```math
\ell_W(\xi)=\|(x_W^{-1}\xi)_\infty\|_2=\Bigl(\sum_{w\mid\infty}\|u^W_w(\xi)\|^2\Bigr)^{1/2},
```

the Euclidean norm of the [archimedean coordinates](../definitions/grh_arch_coords.md). Let $`L_W`$ be the [base lattice](../definitions/grh_base_lattice.md) and $`\lambda_W`$ the [first minimum capped at one](../definitions/grh_first_minimum.md). For $`g\in G(E,t)`$, the [moved space](../definitions/grh_space_move.md) $`V\cdot g=(J,xg)`$ is again a space of signs $`t`$: since $`g\in U(J_{t,\mathbb A})`$, we have $`(xg)^*J_{\mathbb A}(xg)=g^*J_{t,\mathbb A}g=J_{t,\mathbb A}`$. Comparing the definitions of the [height](../definitions/grh_space_height.md) and of the first minimum, the infimum in the height is exactly $`\lambda_{V\cdot g}`$, so $`\mathrm{ht}_V(g)=\lambda_{V\cdot g}^{-1}`$.

**Claim 1 (height and first minimum).** Let $`g\in G(E,t)`$ and $`W=V\cdot g`$. Then $`0<\lambda_W\le1`$ and $`\mathrm{ht}_V(g)=1/\lambda_W\ge1`$. Moreover:

(a) if $`\ell_W(\xi)\ge\frac12`$ for every nonzero $`\xi\in L_W`$, then $`\mathrm{ht}_V(g)\le2`$;

(b) if $`k\in\mathbb N`$ and $`\mathrm{ht}_V(g)<2^{k+1}`$, then $`\ell_W(\xi)\ge2^{-(k+1)}`$ for every nonzero $`\xi\in L_W`$.

*Proof.* We have $`\lambda_W>0`$ by [positivity of the first minimum](grh_first_minimum_pos.md), and $`\lambda_W\le1`$ because $`1`$ belongs to the set whose infimum is taken. Hence $`\mathrm{ht}_V(g)=1/\lambda_W\ge1`$, in accordance with [the lower bound for the height](grh_space_one_le_height.md). (a) Since $`\frac12\le1`$ and $`\frac12\le\ell_W(\xi)`$ for all nonzero $`\xi\in L_W`$, the [characterization of lower bounds for the first minimum](grh_le_first_minimum_iff.md) gives $`\frac12\le\lambda_W`$, hence $`\mathrm{ht}_V(g)=1/\lambda_W\le2`$. (b) From $`1/\lambda_W<2^{k+1}`$ and $`\lambda_W>0`$ we get $`2^{-(k+1)}<\lambda_W`$. The direction "$`\Rightarrow`$" of the same characterization gives $`2^{-(k+1)}\le\ell_W(\xi)`$ for every nonzero $`\xi\in L_W`$. $`\square`$

**Claim 2 (a compact set of archimedean elements).** Let

```math
D=\bigl\{z=((z_w)_w,1)\in G(E,t):\ \|z_w\|\le2\ \text{for every infinite place }w\bigr\},
```

the elements with finite component the identity and archimedean components of operator norm at most $`2`$. Then $`D`$ is compact.

*Proof.* Let $`B=\{y\in U(J_t):\|y\|\le2\}`$. As a subset of $`M_{n'}(\mathbb C)`$, it is the intersection of the closed set $`\{y:y^*J_ty=J_t\}`$ (the equation is continuous in $`y`$) with the closed ball of radius $`2`$. So $`B`$ is closed and bounded in the finite-dimensional space $`M_{n'}(\mathbb C)`$, and hence compact by the Heine-Borel theorem. Since $`U(J_t)`$ carries the induced topology, $`B`$ is compact in $`U(J_t)`$. The set $`D=\bigl(\prod_{w\mid\infty}B\bigr)\times\{1\}`$ is a finite product of compact sets, since $`E`$ has finitely many infinite places. It is therefore compact in $`G_\infty\times G_f`$. $`\square`$

**Claim 3 (uniform operator bound).** By [Mahler's criterion](grh_mahler_criterion.md) with $`R=2`$, there is a compact set $`\Omega\subseteq G(E,t)`$ such that every $`g\in G(E,t)`$ with $`\mathrm{ht}_V(g)\le2`$ admits $`\gamma\in\Gamma_V`$ with $`\gamma g\in\Omega`$. Put $`\mathcal K=\{g_0,1\}\times(\Omega\cup D)\subseteq G(E,s)\times G(E,t)`$. Then there is $`C\in\mathbb R`$ with $`\|\omega_K(h)\|\le C`$ for all $`h\in\mathcal K`$.

*Proof.* $`\mathcal K`$ is compact: $`\{g_0,1\}`$ is finite, $`\Omega`$ and $`D`$ (Claim 2) are compact, and finite unions and products of compact sets are compact. Fix $`\phi\in X`$. By requirement 3 of a [theta kernel](../definitions/grh_theta_kernel.md), the map $`h\mapsto\omega_K(h)\phi`$ is continuous, being the restriction of the jointly continuous evaluation map to the slice $`\phi`$. Its image of the compact set $`\mathcal K`$ is compact, hence bounded: $`\sup_{h\in\mathcal K}\|\omega_K(h)\phi\|<\infty`$. The operators $`\omega_K(h)`$ are bounded complex-linear maps of the Banach space $`X`$ (requirement 1). The [uniform boundedness principle](../library/folland_real_analysis/assets/lib_uniform_boundedness_principle.md) therefore gives $`\sup_{h\in\mathcal K}\|\omega_K(h)\|<\infty`$. If $`\mathcal K`$ is empty the claim is trivial. $`\square`$

**Choice of $`a_0`$.** Since $`2^a\to\infty`$ and $`a\mapsto2^a`$ is increasing, there is $`a_0\in\mathbb N`$ with $`C\le2^a`$ for every $`a\ge a_0`$. From now on fix $`a\ge a_0`$.

**Claim 4 (dilating an isotropic subspace).** Let $`\Lambda\subseteq\mathbb C^{n'}`$ be a complex subspace with $`v^*J_tu=0`$ for all $`u,v\in\Lambda`$. Then there is $`y\in U(J_t)`$ with $`yu=2u`$ for every $`u\in\Lambda`$, $`\|y\|\le2`$ and $`\|y^{-1}\|\le2`$.

*Proof.* Let $`p`$ be the orthogonal projection onto $`\Lambda`$ and put $`q=J_tpJ_t`$. Since $`J_t`$ is unitary and self-adjoint, $`q`$ is the orthogonal projection onto $`J_t\Lambda`$. For any vectors $`a,b`$ we have $`pa,pb\in\Lambda`$, so $`a^*(pJ_tp)b=(pa)^*J_t(pb)=0`$. Hence $`pJ_tp=0`$, and therefore $`pq=(pJ_tp)J_t=0`$ and $`qp=J_t(pJ_tp)=0`$. From $`J_t^2=1`$ we also get $`J_tp=qJ_t`$ and $`J_tq=pJ_t`$. Put

```math
y=1+p-\tfrac12q.
```

Then $`y^*=y`$ and $`J_ty=(1+q-\frac12p)J_t`$. Using $`p^2=p`$, $`q^2=q`$ and $`pq=qp=0`$,

```math
y^*J_ty=\bigl(1+p-\tfrac12q\bigr)\bigl(1+q-\tfrac12p\bigr)J_t=\bigl(1+(q-\tfrac12q-\tfrac12q)+(p-\tfrac12p-\tfrac12p)\bigr)J_t=J_t .
```

So $`y\in U(J_t)`$, and $`y^{-1}=J_ty^*J_t=J_tyJ_t=1+q-\frac12p`$.

Norms: the ranges of $`p`$ and $`q`$ are orthogonal, since $`p^*q=pq=0`$. So for every $`u\in\mathbb C^{n'}`$ we have $`\|(y-1)u\|^2=\|pu\|^2+\frac14\|qu\|^2\le\|pu\|^2+\|qu\|^2\le\|u\|^2`$; the last inequality holds because $`pu`$ and $`qu`$ are orthogonal projections of $`u`$ onto orthogonal subspaces. Hence $`\|y-1\|\le1`$ and $`\|y\|\le\|1\|+\|y-1\|\le1+1=2`$. The same computation with $`p`$ and $`q`$ interchanged gives $`\|y^{-1}-1\|\le1`$ and $`\|y^{-1}\|\le2`$.

Dilation: let $`u\in\Lambda`$. Then $`pu=u`$. For every $`v\in\Lambda`$ we have $`\langle v,J_tu\rangle=v^*J_tu=0`$, so $`J_tu\perp\Lambda`$ and $`pJ_tu=0`$, whence $`qu=J_t(pJ_tu)=0`$. Thus $`yu=u+u-0=2u`$. $`\square`$

**Claim 5 (induction on the height scale).** For every $`k\in\mathbb N`$ the following holds. If $`g\in G(E,t)`$ satisfies $`\ell_{V\cdot g}(\xi)\ge2^{-(k+1)}`$ for every nonzero $`\xi\in L_{V\cdot g}`$, then there is $`\gamma\in\Gamma_V`$ with

```math
\|\omega_K(g_0,\gamma g)\|\le(2^a)^{k+1}.
```

*Proof.* Induction on $`k`$, for all $`g`$ simultaneously.

*Base case $`k=0`$.* The hypothesis says $`\ell_{V\cdot g}(\xi)\ge\frac12`$ for every nonzero $`\xi\in L_{V\cdot g}`$. By Claim 1(a), $`\mathrm{ht}_V(g)\le2`$. By the choice of $`\Omega`$ in Claim 3, there is $`\gamma\in\Gamma_V`$ with $`\gamma g\in\Omega`$. Then $`(g_0,\gamma g)\in\mathcal K`$, so $`\|\omega_K(g_0,\gamma g)\|\le C\le2^a`$.

*Induction step.* Assume the assertion for $`k`$, and let $`g`$ satisfy $`\ell_W(\xi)\ge2^{-(k+2)}`$ for every nonzero $`\xi\in L_W`$, where $`W=V\cdot g=(J,xg)`$. Abbreviate $`u=u^W`$ and $`\ell=\ell_W`$.

(i) *The short vectors are isotropic at each place.* Let $`\Sigma=\{\xi\in L_W:\ell(\xi)<1\}`$, and for each infinite place $`w`$ let $`\Lambda_w\subseteq\mathbb C^{n'}`$ be the complex span of $`\{u_w(\xi):\xi\in\Sigma\}`$. Let $`\xi,\eta\in\Sigma`$. Then $`\ell(\xi)\ell(\eta)\le\ell(\xi)<1`$, since $`0\le\ell(\eta)<1`$. By [vanishing of the form on short lattice vectors](grh_form_eq_zero_of_norm_mul_lt_one.md), applied to the space $`W`$, we get $`\xi^*J\eta=0`$ in $`E`$. By [the standard form at the point](grh_std_form_vec_at_point.md), applied to $`W`$, we have $`u(\xi)^\star\cdot\bigl(J_{t,\mathbb A}u(\eta)\bigr)=\iota(\xi^\star\cdot(J\eta))=\iota(\xi^*J\eta)=0`$ in $`\mathbb A_E`$. The projection $`\mathbb A_E\to\mathbb C`$ onto the component at $`w`$ is a ring homomorphism. It carries the involution of $`\mathbb A_E`$ to complex conjugation and $`J_{t,\mathbb A}`$ to $`J_t`$. Applying it to this identity gives $`u_w(\xi)^*J_tu_w(\eta)=\sum_i\overline{u_w(\xi)_i}\,t_i\,u_w(\eta)_i=0`$. Since $`(u',u)\mapsto u'^*J_tu`$ is sesquilinear, $`v^*J_tu=0`$ for all $`u,v\in\Lambda_w`$.

(ii) *The moving element.* For each $`w`$, Claim 4 applied to $`\Lambda_w`$ gives $`y_w\in U(J_t)`$ with $`y_wv=2v`$ for $`v\in\Lambda_w`$, $`\|y_w\|\le2`$ and $`\|y_w^{-1}\|\le2`$. Put $`z=((y_w)_w,1)\in G(E,t)`$, which lies in $`D`$, and $`g'=gz^{-1}`$, $`W'=V\cdot g'=(J,xgz^{-1})`$. Since the matrix of $`gz^{-1}`$ is the product of the matrices of $`g`$ and $`z^{-1}`$, we have $`W'=W\cdot z^{-1}`$. [Coordinates of a moved space](grh_move_vec_at_point.md), applied to $`W`$ and $`z^{-1}`$, give for every $`\xi\in E^{n'}`$

```math
u^{W'}(\xi)=(z^{-1})^{-1}u(\xi)=z\,u(\xi),\qquad\text{so}\qquad u^{W'}_w(\xi)=y_w\,u_w(\xi)\ \text{ for every }w,\qquad u^{W'}_f(\xi)=u_f(\xi).
```

(iii) *Comparison of the lattices and lengths.* From (ii), $`u(\xi)=1\cdot\bigl(z^{-1}u^{W'}(\xi)\bigr)`$. The matrix $`z^{-1}`$ has archimedean components $`y_w^{-1}`$ with $`\|y_w^{-1}\|\le2`$, and its finite component is the identity matrix, whose entries are integral. So the [comparison of lattice membership and lengths](grh_mem_and_norm_le_of_vec_at_point.md), applied with the spaces $`W`$ (in the role of $`V`$) and $`W'`$, with $`\eta=\xi`$, matrix $`z^{-1}`$, $`N=1`$ and $`c=2`$, gives: if $`\xi\in L_{W'}`$ then $`\xi\in L_W`$, and in all cases $`\ell(\xi)\le2\,\ell_{W'}(\xi)`$.

(iv) *The hypothesis at the scale $`k`$ holds for $`g'`$.* Let $`\xi\in L_{W'}`$ be nonzero. By (iii), $`\xi\in L_W`$. If $`\ell(\xi)<1`$, then $`\xi\in\Sigma`$, so $`u_w(\xi)\in\Lambda_w`$ and $`u^{W'}_w(\xi)=y_wu_w(\xi)=2u_w(\xi)`$ for every $`w`$. Hence $`\ell_{W'}(\xi)=2\ell(\xi)\ge2\cdot2^{-(k+2)}=2^{-(k+1)}`$, using the hypothesis on $`g`$. If $`\ell(\xi)\ge1`$, then (iii) gives $`\ell_{W'}(\xi)\ge\frac12\ell(\xi)\ge\frac12\ge2^{-(k+1)}`$. In both cases $`\ell_{V\cdot g'}(\xi)\ge2^{-(k+1)}`$.

(v) *Conclusion of the step.* By the induction hypothesis applied to $`g'`$, there is $`\gamma\in\Gamma_V`$ with $`\|\omega_K(g_0,\gamma g')\|\le(2^a)^{k+1}`$. In $`G(E,s)\times G(E,t)`$ we have $`(g_0,\gamma g')(1,z)=(g_0,\gamma gz^{-1}z)=(g_0,\gamma g)`$. Since $`\omega_K`$ is a monoid homomorphism into the operators with composition (requirement 1), and the operator norm is submultiplicative,

```math
\|\omega_K(g_0,\gamma g)\|=\|\omega_K(g_0,\gamma g')\,\omega_K(1,z)\|\le\|\omega_K(g_0,\gamma g')\|\,\|\omega_K(1,z)\|\le(2^a)^{k+1}\,C\le(2^a)^{k+2}.
```

Here $`\|\omega_K(1,z)\|\le C\le2^a`$, because $`(1,z)\in\{g_0,1\}\times D\subseteq\mathcal K`$ (Claim 3), and both factors are nonnegative. This completes the induction. $`\square`$

**Conclusion.** Let $`a\ge a_0`$ and $`g\in G(E,t)`$. By Claim 1, $`h:=\mathrm{ht}_V(g)\ge1`$. Since the powers of $`2`$ are unbounded, there is a largest $`k\in\mathbb N`$ with $`2^k\le h`$, and then $`2^k\le h<2^{k+1}`$. By Claim 1(b), $`\ell_{V\cdot g}(\xi)\ge2^{-(k+1)}`$ for every nonzero $`\xi\in L_{V\cdot g}`$. Claim 5 then gives $`\gamma\in\Gamma_V`$ with

```math
\|\omega_K(g_0,\gamma g)\|\le(2^a)^{k+1}=2^a\,(2^k)^a\le2^a\,\mathrm{ht}_V(g)^a,
```

where the last inequality uses $`0\le2^k\le\mathrm{ht}_V(g)`$. This holds for every $`a\ge a_0`$ and every $`g`$, which is the statement. $`\blacksquare`$

## Formalization

```lean
lemma exists_rat_norm_le_height g₀ : ∀ᶠ a in .atTop, ∀ g,
  ∃ γ ∈ V.Γ, ‖Θ.ω (g₀, γ * g)‖ ≤ 2 ^ a * V.height g ^ a := by
```

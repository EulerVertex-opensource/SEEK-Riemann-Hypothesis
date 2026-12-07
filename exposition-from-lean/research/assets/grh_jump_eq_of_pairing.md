---
type: lemma
title: "Hodge–Tate jumps of a representation in perfect duality with a twist"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_hodge_tate_frame, lib_infinite_galois_theory, lib_tate_cp_galois_invariants]
uses_definitions: [grh_over_gp, grh_is_pot_crys, grh_jump, grh_hodge_tate_maps, grh_is_hodge_tate_frame]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "jump_eq_of_pairing"
  module: "Lib.PadicHodge.Crystalline.Jumps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Jumps.lean"
  lines: "119-128"
---

## Statement

Let $`p`$ be a prime and let $`\Gamma`$ be a [group](../definitions/grh_over_gp.md) over $`G_p`$, with homomorphism $`j\colon\Gamma\to G_p`$ of open image, and let $`\chi\colon\Gamma\to\mathbb Z_p^\times`$ be the $`p`$-adic cyclotomic character composed with $`j`$. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra that is algebraic over $`\mathbb Z_p`$, and let $`\gamma\colon R\to\mathbb C_p`$ be a $`\mathbb Z_p`$-algebra homomorphism. Let $`T`$ be an $`R`$-module with a compatible $`\mathbb Z_p`$-module structure, finite and free over $`R`$, and let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$ that is [potentially crystalline](../definitions/grh_is_pot_crys.md). Let $`T'`$ be an $`R`$-module with an $`R`$-linear representation $`\sigma`$ of $`\Gamma`$, let $`c\in\mathbb Z`$, and let $`b\colon T'\to\mathrm{Hom}_R(T,R)`$ be an $`R`$-linear isomorphism with

```math
b(\sigma(g)x)(\rho(g)y)=\chi(g)^c\,b(x)(y)\qquad\text{for all }g\in\Gamma,\ x\in T',\ y\in T .
```

Then for every $`u\in\mathbb Z`$ the [Hodge–Tate jump multiplicities](../definitions/grh_jump.md) satisfy $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\sigma,\gamma)=\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_{-u-c}(\rho,\gamma)`$.

## Proof

Throughout, "for almost all $`g`$" means: for all $`g\in\Gamma`$ with $`j(g)`$ in some neighborhood of $`1`$ in $`G_p`$. A finite intersection of such conditions is again such a condition. The group $`G_p`$ acts on $`\mathbb C_p`$ by continuous ring automorphisms fixing $`\mathbb Q_p`$; in particular $`j(g)`$ commutes with multiplication by elements of $`\mathbb Z_p`$, such as the powers of $`\chi(g)`$. For an integer $`n`$ we view $`\chi(g)^n\in\mathbb Z_p^\times`$ as a scalar in $`R`$ (through $`\mathbb Z_p\to R`$) or in $`\mathbb C_p`$; since $`\gamma`$ is a $`\mathbb Z_p`$-algebra homomorphism, $`\gamma(\chi(g)^n\cdot r)=\chi(g)^n\gamma(r)`$.

**Setup.** Since $`T`$ is finite and free over $`R`$, choose an $`R`$-basis $`(v_l)_{l\in I}`$ of $`T`$ with $`I`$ finite, and let $`(v_i^*)_{i\in I}`$ be the dual family in $`\mathrm{Hom}_R(T,R)`$, $`v_i^*(v_l)=\delta_{il}`$. It is an $`R`$-basis of $`\mathrm{Hom}_R(T,R)`$: every $`f`$ equals $`\sum_if(v_i)v_i^*`$ (both sides agree on the basis $`v`$), and $`\sum_ir_iv_i^*=0`$ gives $`r_l=0`$ on evaluating at $`v_l`$. Put $`w_i=b^{-1}(v_i^*)`$. Since $`b`$ is an $`R`$-linear isomorphism, $`(w_i)_{i\in I}`$ is an $`R`$-basis of $`T'`$, and

```math
b(w_i)(v_l)=\delta_{il}\qquad(i,l\in I).
```

For $`g\in\Gamma`$ let $`A_g,B_g\in\mathrm{Mat}_I(R)`$ be the matrices of $`\rho(g)`$ in $`v`$ and of $`\sigma(g)`$ in $`w`$, so $`\rho(g)v_l=\sum_m(A_g)_{ml}v_m`$ and $`\sigma(g)w_l=\sum_a(B_g)_{al}w_a`$. Write $`N_g=\gamma(A_g)`$ and $`S_g=\gamma(B_g)`$ (entrywise), and let $`j(g)`$ act on matrices over $`\mathbb C_p`$ entrywise. Because $`j(g)`$ is a ring automorphism of $`\mathbb C_p`$, it is multiplicative on matrices and commutes with transposition.

**Claim 1 (algebraic values).** Every value of $`\gamma`$ lies in $`\overline{\mathbb Q}_p`$, and for every $`a\in\overline{\mathbb Q}_p`$ we have $`j(g)(a)=a`$ for almost all $`g`$.

*Proof.* Let $`r\in R`$. As $`R`$ is algebraic over $`\mathbb Z_p`$, some nonzero $`f\in\mathbb Z_p[X]`$ has $`f(r)=0`$, hence $`f(\gamma(r))=0`$ because $`\gamma`$ is a $`\mathbb Z_p`$-algebra map. So $`\gamma(r)\in\mathbb C_p`$ is algebraic over $`\mathbb Q_p`$, hence over the algebraically closed field $`\overline{\mathbb Q}_p\subset\mathbb C_p`$, so it lies in $`\overline{\mathbb Q}_p`$. For $`a\in\overline{\mathbb Q}_p`$ the extension $`\mathbb Q_p(a)/\mathbb Q_p`$ is finite, so $`\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p(a))`$ is an open subgroup of $`G_p`$ ([infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md)); it is a neighborhood of $`1`$ fixing $`a`$. $`\square`$

**Claim 2 (the pairing in matrices).** For every $`g\in\Gamma`$, $`S_g^{\mathsf T}N_g=\chi(g)^c\,\mathrm{Id}`$ in $`\mathrm{Mat}_I(\mathbb C_p)`$.

*Proof.* Apply the hypothesis to $`x=w_i`$, $`y=v_l`$. Using the $`R`$-linearity of $`b`$ and of each $`b(x)`$,

```math
b(\sigma(g)w_i)(\rho(g)v_l)=\sum_{a,m}(B_g)_{ai}(A_g)_{ml}\,b(w_a)(v_m)=\sum_a(B_g)_{ai}(A_g)_{al}=(B_g^{\mathsf T}A_g)_{il},
```

while the right-hand side is $`\chi(g)^c\cdot b(w_i)(v_l)=\chi(g)^c\delta_{il}`$. So $`B_g^{\mathsf T}A_g=\chi(g)^c\,\mathrm{Id}`$ in $`\mathrm{Mat}_I(R)`$. Applying the ring homomorphism $`\gamma`$ entrywise, which sends the scalar $`\chi(g)^c\cdot1_R`$ to $`\chi(g)^c`$, gives the claim. $`\square`$

**Claim 3 (row relation for $`\sigma`$).** By [Hodge–Tate frames for potentially crystalline representations](grh_exists_is_hodge_tate_frame.md), applied to the potentially crystalline $`\rho`$, the finite $`R`$-basis $`v`$ and $`\gamma`$, there are $`P\in\mathrm{GL}_I(\mathbb C_p)`$ and $`k\colon I\to\mathbb Z`$ such that, with $`D_g=\mathrm{diag}_{i\in I}(\chi(g)^{k(i)})`$,

```math
N_g\,j(g)(P)\,D_g=P\qquad\text{for almost all }g, \qquad\text{(3.1)}
```

and $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_s(\rho,\gamma)=\#\{i\in I:k(i)=s\}`$ for every $`s\in\mathbb Z`$. Put $`Q=P^{\mathsf T}\in\mathrm{GL}_I(\mathbb C_p)`$ (inverse $`(P^{-1})^{\mathsf T}`$) and $`m(i)=-c-k(i)`$. Then for almost all $`g`$ (namely those satisfying (3.1)) and all $`i,l\in I`$,

```math
(Q\,S_g)_{il}=\chi(g)^{-m(i)}\,j(g)(Q_{il}).
```

*Proof.* Fix $`g`$ satisfying (3.1) and multiply (3.1) on the left by $`S_g^{\mathsf T}`$. By Claim 2, $`\chi(g)^c\,j(g)(P)\,D_g=S_g^{\mathsf T}P`$. Transposing, and using that $`D_g`$ is diagonal and $`j(g)(P)^{\mathsf T}=j(g)(P^{\mathsf T})`$, we get $`Q\,S_g=P^{\mathsf T}S_g=\chi(g)^c\,D_g\,j(g)(Q)`$. Its $`(i,l)`$ entry is $`\chi(g)^{c+k(i)}j(g)(Q_{il})=\chi(g)^{-m(i)}j(g)(Q_{il})`$. $`\square`$

**Claim 4 (a basis of Hodge–Tate maps for $`\sigma`$).** Let $`V'`$ be the $`\mathbb C_p`$-space of $`\gamma`$-semilinear maps $`T'\to\mathbb C_p`$. There is a $`\mathbb C_p`$-basis $`(\beta_i)_{i\in I}`$ of $`V'`$ with $`\beta_i(w_l)=Q_{il}`$, and $`\beta_i\in\mathrm{HT}_{m(i)}(\sigma,\gamma)`$ for every $`i`$.

*Proof.* Evaluation on $`w`$, $`E\colon V'\to\mathbb C_p^I`$, $`f\mapsto(f(w_l))_l`$, is $`\mathbb C_p`$-linear and bijective: a semilinear map vanishing on the basis $`w`$ vanishes on every $`\sum_lr_lw_l`$, and for $`z\in\mathbb C_p^I`$ the map $`\sum_lr_lw_l\mapsto\sum_l\gamma(r_l)z_l`$ is well defined and $`\gamma`$-semilinear. The rows of the invertible matrix $`Q`$ form a basis of $`\mathbb C_p^I`$, so $`\beta_i=E^{-1}((Q_{il})_l)`$ is a basis of $`V'`$ with $`\beta_i(w_l)=Q_{il}`$.

For $`g`$ as in Claim 3, semilinearity gives

```math
\beta_i(\sigma(g)w_l)=\sum_a\gamma((B_g)_{al})\,Q_{ia}=(Q\,S_g)_{il}=\chi(g)^{-m(i)}\,j(g)(\beta_i(w_l)).
```

Let $`x=\sum_lr_lw_l\in T'`$. By Claims 1 and 3, for almost all $`g`$ this display holds for all $`l`$ and $`j(g)`$ fixes each $`\gamma(r_l)\in\overline{\mathbb Q}_p`$. For such $`g`$, as $`\sigma(g)`$ is $`R`$-linear,

```math
\beta_i(\sigma(g)x)=\sum_l\gamma(r_l)\,\chi(g)^{-m(i)}j(g)(\beta_i(w_l))=\chi(g)^{-m(i)}\,j(g)\Bigl(\sum_l\gamma(r_l)\beta_i(w_l)\Bigr)=\chi(g)^{-m(i)}\,j(g)(\beta_i(x)).
```

This is the defining condition of $`\beta_i\in\mathrm{HT}_{m(i)}(\sigma,\gamma)`$. $`\square`$

**Claim 5 (jump multiplicities of $`\sigma`$).** For every $`s\in\mathbb Z`$, $`\mathrm{HT}_s(\sigma,\gamma)`$ is the $`\overline{\mathbb Q}_p`$-span of the $`\beta_i`$ with $`m(i)=s`$, and these are $`\overline{\mathbb Q}_p`$-linearly independent. Hence $`\mathrm{HT}_s(\sigma,\gamma)`$ is finite-dimensional and $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_s(\sigma,\gamma)=\#\{i\in I:m(i)=s\}`$.

*Proof.* The $`\beta_i`$ are $`\mathbb C_p`$-linearly independent, hence $`\overline{\mathbb Q}_p`$-linearly independent, and those with $`m(i)=s`$ lie in the $`\overline{\mathbb Q}_p`$-subspace $`\mathrm{HT}_s(\sigma,\gamma)`$ by Claim 4, so their span is contained in it.

Conversely let $`\varphi\in\mathrm{HT}_s(\sigma,\gamma)`$ and write $`\varphi=\sum_ic_i\beta_i`$ with $`c_i\in\mathbb C_p`$ (Claim 4). Intersecting finitely many neighborhoods, there is a neighborhood $`U`$ of $`1`$ in $`G_p`$ such that for all $`g`$ with $`j(g)\in U`$ and all $`i,l`$: $`\varphi(\sigma(g)w_l)=\chi(g)^{-s}j(g)(\varphi(w_l))`$ and $`\beta_i(\sigma(g)w_l)=\chi(g)^{-m(i)}j(g)(\beta_i(w_l))`$. For such $`g`$,

```math
\varphi(\sigma(g)w_l)=\chi(g)^{-s}\sum_ij(g)(c_i)\,j(g)(\beta_i(w_l))=\sum_i\chi(g)^{m(i)-s}j(g)(c_i)\,\beta_i(\sigma(g)w_l).
```

So the $`\gamma`$-semilinear maps $`\varphi\circ\sigma(g)`$ and $`\bigl(\sum_i\chi(g)^{m(i)-s}j(g)(c_i)\beta_i\bigr)\circ\sigma(g)`$ agree on the basis $`w`$, hence are equal. Since $`\sigma(g)`$ is bijective (with inverse $`\sigma(g^{-1})`$), $`\varphi=\sum_i\chi(g)^{m(i)-s}j(g)(c_i)\beta_i`$, and comparing coordinates in the basis $`(\beta_i)`$,

```math
j(g)(c_i)=\chi(g)^{s-m(i)}\,c_i\qquad\text{for all }i\text{ and all }g\text{ with }j(g)\in U .
```

Fix $`i`$, put $`n=s-m(i)`$, and let $`\chi_{\mathrm{cyc}}`$ be the cyclotomic character of $`G_p`$, so $`\chi=\chi_{\mathrm{cyc}}\circ j`$. The set $`H=\{\tau\in G_p:\tau(c_i)=\chi_{\mathrm{cyc}}(\tau)^nc_i\}`$ is a subgroup of $`G_p`$: if $`\tau,\tau'\in H`$ then $`\tau\tau'(c_i)=\chi_{\mathrm{cyc}}(\tau')^n\tau(c_i)=\chi_{\mathrm{cyc}}(\tau\tau')^nc_i`$, and applying $`\tau^{-1}`$ to $`\tau(c_i)=\chi_{\mathrm{cyc}}(\tau)^nc_i`$ gives $`\tau^{-1}\in H`$. It contains $`U\cap j(\Gamma)`$, which is a neighborhood of $`1`$ because $`j(\Gamma)`$ is open ($`\Gamma`$ is a [group](../definitions/grh_over_gp.md) over $`G_p`$). A subgroup containing a neighborhood of $`1`$ is open, hence closed, so by [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md) $`H=\mathrm{Gal}(\overline{\mathbb Q}_p/K)=G_K`$ for a finite extension $`K`$ of $`\mathbb Q_p`$ inside $`\overline{\mathbb Q}_p`$. Here $`\overline K=\overline{\mathbb Q}_p`$, its completion is $`\mathbb C_p`$, and the cyclotomic character of $`G_K`$ is the restriction of $`\chi_{\mathrm{cyc}}`$. The relation $`\chi_{\mathrm{cyc}}(\tau)^{-n}\tau(c_i)=c_i`$ for $`\tau\in G_K`$ says $`c_i\in\mathbb C_p(-n)^{G_K}`$. By [Tate's theorem](../library/tate_p_divisible_groups/assets/lib_tate_cp_galois_invariants.md), $`c_i=0`$ if $`n\neq0`$, that is, if $`m(i)\neq s`$; and $`c_i\in\mathbb C_p^{G_K}=K\subseteq\overline{\mathbb Q}_p`$ if $`m(i)=s`$. Hence $`\varphi=\sum_{m(i)=s}c_i\beta_i`$ with $`c_i\in\overline{\mathbb Q}_p`$. $`\square`$

**Conclusion.** Let $`u\in\mathbb Z`$. By Claim 5 with $`s=u`$ and the [jump multiplicity](../definitions/grh_jump.md) convention (the space is finite-dimensional),

```math
\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\sigma,\gamma)=\#\{i\in I:-c-k(i)=u\}=\#\{i\in I:k(i)=-u-c\},
```

since over $`\mathbb Z`$ the conditions $`-c-k(i)=u`$ and $`k(i)=-u-c`$ are equivalent. By Claim 3 (the jump count of the cited frame result with $`s=-u-c`$) the right-hand side is $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_{-u-c}(\rho,\gamma)`$. If $`I`$ is empty both sides are $`0`$, which the count covers. $`\blacksquare`$

## Formalization

```lean
lemma jump_eq_of_pairing [Module R T'] {σ} (h : IsPotCrys ρ) (b : T' ≃ₗ[R] T →ₗ[R] R) c (e :
  ∀ g x y, b (σ g x) (ρ g y) = (χ g ^ c).1 • b x y) : jump σ γ u = jump ρ γ (-u - c) := by
```

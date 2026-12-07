---
type: lemma
title: "A finite free quotient of the group ring through which finitely many continuous representations factor"
status: draft
source:
  kind: note
depends_on: [grh_eventually_exists_is_lattice_in, lib_henselian_dvr_finite_extension, lib_submodule_free_module_pid, grh_is_admissible_of_jointly_injective, grh_linear_independent_emb_coords, grh_exists_jump_of_linear_independent]
uses_definitions: [grh_the_prime, grh_over_gp, grh_is_crystalline, grh_jump, grh_coeff_ring, grh_is_admissible_2, grh_fixed_periods, grh_is_pot_crys]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_finite_groupRing_quotient"
  module: "Lib.PadicHodge.Comparison.CrystallineLimit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Comparison/CrystallineLimit.lean"
  lines: "221-239"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md) and put $`K=\overline{\mathbb Q}_p`$ with its $`p`$-adic norm. Let $`G`$ be a compact topological group, and let $`\Delta`$ be a [group](../definitions/grh_over_gp.md) over $`G_p`$, that is, a group with a homomorphism $`j\colon\Delta\to G_p=\mathrm{Gal}(K/\mathbb Q_p)`$ with open image. Let $`\kappa`$ be a finite set. For each $`s\in\kappa`$ let $`I_s`$ be a finite index set and let $`\tau_s\colon G\to\mathrm{GL}_{I_s}(K)`$ be a continuous group homomorphism. Write $`\mathbb Z_p[G]`$ for the group ring, $`[g]`$ for its basis element at $`g\in G`$, and $`\tau_s^\#\colon\mathbb Z_p[G]\to\mathrm{Mat}_{I_s}(K)`$ for the $`\mathbb Z_p`$-algebra homomorphism with $`\tau_s^\#([g])=\tau_s(g)`$.

For a monoid homomorphism $`w\colon\Delta\to(\mathbb Z_p[G],\cdot)`$ and $`s\in\kappa`$, write $`\tau_{s,w}`$ for the $`K`$-linear representation of $`\Delta`$ on $`K^{I_s}`$ given by $`g\cdot v=\tau_s^\#(w(g))v`$. Say that a representation $`\sigma`$ of $`\Delta`$ on a module $`V`$ over a commutative $`\mathbb Z_p`$-algebra $`R`$ is crystalline up to $`h\in\mathbb N`$ if $`\sigma`$ is [crystalline](../definitions/grh_is_crystalline.md) and, for every $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon R\to\mathbb C_p`$ and every $`k\in\mathbb Z`$, the [jump multiplicity](../definitions/grh_jump.md) $`\mathrm{jump}(\sigma,\gamma,k)`$ is nonzero only if $`0\le k\le h`$.

Then there exist a unital (possibly noncommutative) $`\mathbb Z_p`$-algebra $`T`$, a $`\mathbb Z_p`$-algebra homomorphism $`q\colon\mathbb Z_p[G]\to T`$, and for each $`s\in\kappa`$ a $`\mathbb Z_p`$-algebra homomorphism $`u_s\colon T\to\mathrm{Mat}_{I_s}(K)`$, such that:

1. $`T`$ is free and finitely generated as a $`\mathbb Z_p`$-module;
2. $`q`$ is surjective;
3. $`u_s(q(y))=\tau_s^\#(y)`$ for every $`s\in\kappa`$ and $`y\in\mathbb Z_p[G]`$;
4. for every $`y\in\mathbb Z_p[G]`$, $`q(y)=0`$ if and only if $`\tau_s^\#(y)=0`$ for every $`s\in\kappa`$;
5. for every $`h\in\mathbb N`$ and every monoid homomorphism $`w\colon\Delta\to(\mathbb Z_p[G],\cdot)`$: if $`\tau_{s,w}`$ is crystalline up to $`h`$ for every $`s\in\kappa`$, then the $`\mathbb Z_p`$-linear representation of $`\Delta`$ on $`T`$ given by $`g\cdot x=q(w(g))\,x`$ (left multiplication) is crystalline up to $`h`$.

## Proof

Throughout, $`K=\overline{\mathbb Q}_p`$, and for $`s\in\kappa`$ we write $`M_s=\mathrm{Mat}_{I_s}(K)`$ and $`V_s=K^{I_s}`$. Every $`\mathbb Z_p`$-module structure on a $`K`$-vector space below is the one obtained by restricting scalars along the structure map $`\mathbb Z_p\subset\mathbb Q_p\subset K`$. For $`\ell\in I_s`$ let $`e_\ell\in V_s`$ be the coordinate vector with $`1`$ in position $`\ell`$ and $`0`$ elsewhere.

**Step 1 (construction of $`T`$, $`q`$, $`u_s`$).** Let $`P=\prod_{s\in\kappa}M_s`$ be the product $`\mathbb Z_p`$-algebra, with componentwise operations, and let

```math
\Phi\colon\mathbb Z_p[G]\to P,\qquad \Phi(y)=\bigl(\tau_s^\#(y)\bigr)_{s\in\kappa}.
```

Each component $`\tau_s^\#`$ is a $`\mathbb Z_p`$-algebra homomorphism, and operations in $`P`$ are componentwise, so $`\Phi`$ is a $`\mathbb Z_p`$-algebra homomorphism. Let $`T=\Phi(\mathbb Z_p[G])\subseteq P`$ be its image. It contains $`1=\Phi(1)`$ and is closed under addition, multiplication and multiplication by scalars of $`\mathbb Z_p`$, because $`\Phi`$ preserves these operations; so $`T`$ is a unital $`\mathbb Z_p`$-subalgebra of $`P`$. Define $`q\colon\mathbb Z_p[G]\to T`$ by $`q(y)=\Phi(y)`$, and for $`s\in\kappa`$ define $`u_s\colon T\to M_s`$ by $`u_s(t)=t_s`$, the $`s`$-component of $`t\in T\subseteq P`$. The map $`q`$ is a $`\mathbb Z_p`$-algebra homomorphism because $`\Phi`$ is, and $`u_s`$ is one because it is the restriction to a subalgebra of the projection $`P\to M_s`$, which is a $`\mathbb Z_p`$-algebra homomorphism.

*Property 2.* Every element of $`T`$ has the form $`\Phi(y)=q(y)`$, so $`q`$ is surjective.

*Property 3.* For $`s\in\kappa`$ and $`y\in\mathbb Z_p[G]`$, $`u_s(q(y))=\Phi(y)_s=\tau_s^\#(y)`$.

*Property 4.* An element of $`P`$ is zero exactly when all its components are zero. Hence $`q(y)=0`$ if and only if $`\tau_s^\#(y)=\Phi(y)_s=0`$ for every $`s\in\kappa`$.

**Step 2 (property 1: $`T`$ is free and finitely generated over $`\mathbb Z_p`$).**

*Claim 2a (integral forms).* For each $`s\in\kappa`$ there are a finite Galois extension $`K_s`$ of $`\mathbb Q_p`$ inside $`K`$, the ring $`O_s=\{x\in K_s:\|x\|\le1\}`$, a monoid homomorphism $`\nu_s\colon G\to\mathrm{Mat}_{I_s}(O_s)`$ and $`P_s\in\mathrm{GL}_{I_s}(K)`$ such that

```math
P_s^{-1}\tau_s(g)P_s=\iota_s(\nu_s(g))\qquad\text{for all }g\in G,
```

where $`\iota_s`$ applies the inclusion $`O_s\subseteq K`$ entrywise. Indeed, $`\tau_s`$ is a continuous homomorphism from the compact group $`G`$ to $`\mathrm{GL}_{I_s}(K)`$ with $`I_s`$ finite, so [the eventual existence of integral forms](grh_eventually_exists_is_lattice_in.md), applied with $`\ell=p`$, $`n=I_s`$ and $`r=\tau_s`$, gives a [coefficient ring](../definitions/grh_coeff_ring.md) $`O_0`$ such that for every coefficient ring $`O\supseteq O_0`$ an integral form exists. Taking $`O=O_0`$ gives $`\nu_s`$ and $`P_s`$, and by definition of coefficient rings $`O_0=\{x\in K_s:\|x\|\le1\}`$ for a finite Galois intermediate field $`K_s`$ of $`K/\mathbb Q_p`$.

*Claim 2b ($`O_s`$ is a free $`\mathbb Z_p`$-module of finite rank).* The field $`\mathbb Q_p`$ has characteristic $`0`$, its normalized $`p`$-adic valuation is discrete with valuation ring $`\mathbb Z_p`$ and residue field $`\mathbb F_p`$, and it is complete, hence henselian. The restriction to $`K_s`$ of the norm of $`K`$ is a non-archimedean absolute value extending the $`p`$-adic absolute value of $`\mathbb Q_p`$; the corresponding valuation extends the $`p`$-adic valuation, so by uniqueness of the extension it is the unique extension of the $`p`$-adic valuation to $`K_s`$, and $`O_s=\{x\in K_s:\|x\|\le1\}`$ is its valuation ring. By [the structure of finite extensions of henselian discretely valued fields](../library/neukirch_algebraic_number_theory/assets/lib_henselian_dvr_finite_extension.md), applied to $`K_s/\mathbb Q_p`$, this valuation ring is a free $`\mathbb Z_p`$-module of rank $`[K_s:\mathbb Q_p]`$.

*Claim 2c ($`T`$ lies in a free $`\mathbb Z_p`$-module of finite rank).* For $`s\in\kappa`$ define

```math
c_s\colon\mathrm{Mat}_{I_s}(O_s)\to M_s,\qquad c_s(X)=P_s\,\iota_s(X)\,P_s^{-1}.
```

The map $`\iota_s`$ is additive and commutes with multiplication by elements of $`\mathbb Z_p`$ (it is induced by the inclusion of $`\mathbb Z_p`$-algebras $`O_s\subseteq K`$), and multiplication on the left by $`P_s`$ and on the right by $`P_s^{-1}`$ is $`K`$-linear, so $`c_s`$ is $`\mathbb Z_p`$-linear. It is injective: $`\iota_s`$ is injective, and $`Y\mapsto P_sYP_s^{-1}`$ is bijective with inverse $`Y\mapsto P_s^{-1}YP_s`$. Let $`y=\sum_{g}a_g[g]\in\mathbb Z_p[G]`$, a finite sum with $`a_g\in\mathbb Z_p`$. By Claim 2a, $`\tau_s(g)=P_s\,\iota_s(\nu_s(g))\,P_s^{-1}`$, so

```math
\tau_s^\#(y)=\sum_g a_g\,\tau_s(g)=\sum_g a_g\,P_s\,\iota_s(\nu_s(g))\,P_s^{-1}=c_s\Bigl(\sum_g a_g\,\nu_s(g)\Bigr)\in c_s\bigl(\mathrm{Mat}_{I_s}(O_s)\bigr).
```

Hence $`T=\Phi(\mathbb Z_p[G])`$ is contained in the $`\mathbb Z_p`$-submodule $`N=\prod_{s\in\kappa}c_s(\mathrm{Mat}_{I_s}(O_s))`$ of $`P`$. Since each $`c_s`$ is injective and $`\mathbb Z_p`$-linear, $`N\cong\prod_{s\in\kappa}\mathrm{Mat}_{I_s}(O_s)\cong\prod_{s\in\kappa}O_s^{I_s\times I_s}`$ as $`\mathbb Z_p`$-modules. By Claim 2b and finiteness of $`\kappa`$ and of each $`I_s`$, $`N`$ is a free $`\mathbb Z_p`$-module of finite rank $`\sum_{s\in\kappa}|I_s|^2[K_s:\mathbb Q_p]`$.

*Claim 2d (conclusion).* The ring $`\mathbb Z_p`$ is a principal ideal domain: it is a domain, every nonzero $`a\in\mathbb Z_p`$ is $`p^{v(a)}`$ times a unit, and so a nonzero ideal $`J`$ equals $`p^m\mathbb Z_p`$ with $`m`$ the least valuation of a nonzero element of $`J`$. The $`\mathbb Z_p`$-module $`T`$ is a submodule of the free module $`N`$ of finite rank, so by [the theorem on submodules of free modules over a principal ideal domain](../library/lang_algebra/assets/lib_submodule_free_module_pid.md), $`T`$ is free of finite rank, and in particular finitely generated. This is property 1.

**Step 3 (property 5).** Fix $`h\in\mathbb N`$ and a monoid homomorphism $`w\colon\Delta\to(\mathbb Z_p[G],\cdot)`$, and assume that $`\tau_{s,w}`$ is crystalline up to $`h`$ for every $`s\in\kappa`$. Write $`\rho_T`$ for the representation of $`\Delta`$ on $`T`$ given by $`\rho_T(g)x=q(w(g))\,x`$. It is a $`\mathbb Z_p`$-linear representation: left multiplication by an element of the $`\mathbb Z_p`$-algebra $`T`$ is $`\mathbb Z_p`$-linear, and $`g\mapsto q(w(g))`$ is a monoid homomorphism into $`(T,\cdot)`$, so $`\rho_T(gg')=\rho_T(g)\rho_T(g')`$ and $`\rho_T(1)=\mathrm{id}`$. Recall that $`\tau_{s,w}(g)v=\tau_s^\#(w(g))v`$ for $`v\in V_s`$.

*Claim 3a (a jointly injective family).* Let $`\Lambda=\{(s,\ell):s\in\kappa,\ \ell\in I_s\}`$, a finite set. For $`(s,\ell)\in\Lambda`$ define

```math
f_{s,\ell}\colon T\to V_s,\qquad f_{s,\ell}(t)=u_s(t)\,e_\ell,
```

the $`\ell`$-th column of the matrix $`u_s(t)`$. It is $`\mathbb Z_p`$-linear, since $`u_s`$ is $`\mathbb Z_p`$-linear and $`X\mapsto Xe_\ell`$ is $`K`$-linear. If $`f_{s,\ell}(t)=0`$ for all $`(s,\ell)\in\Lambda`$, then every column of every $`u_s(t)`$ vanishes, so every component $`t_s=u_s(t)`$ of $`t\in P`$ vanishes, and $`t=0`$.

*Claim 3b (equivariance).* For $`g\in\Delta`$, $`t\in T`$ and $`(s,\ell)\in\Lambda`$, multiplicativity of $`u_s`$ and property 3 give

```math
f_{s,\ell}(\rho_T(g)t)=u_s\bigl(q(w(g))\,t\bigr)e_\ell=u_s\bigl(q(w(g))\bigr)\,u_s(t)\,e_\ell=\tau_s^\#(w(g))\,f_{s,\ell}(t)=\tau_{s,w}(g)\,f_{s,\ell}(t).
```

*Claim 3c ($`\rho_T`$ is crystalline).* Let $`F=\{\Delta\}`$ be the top filter on $`\Delta`$; a property holds for $`F`$-almost every $`g`$ exactly when it holds for every $`g`$. Its only member $`\Delta`$ equals $`j^{-1}(G_p)`$, with $`G_p`$ a neighbourhood of $`1`$, so $`F`$ satisfies the filter hypothesis of [admissibility from a jointly injective family](grh_is_admissible_of_jointly_injective.md). Apply that lemma with $`\Gamma=\Delta`$, $`R'=\mathbb Z_p`$, $`T'=T`$, $`\rho'=\rho_T`$, $`R=K`$, index set $`\Lambda`$, $`S_{(s,\ell)}=V_s`$ (a $`K`$-module whose $`\mathbb Z_p`$-structure is restricted from $`K`$, so the scalar tower is compatible), $`\tau_{(s,\ell)}=\tau_{s,w}`$ and the maps $`f_{s,\ell}`$. Each $`\tau_{s,w}`$ is crystalline, which by [the definition of crystalline](../definitions/grh_is_crystalline.md) means [admissible](../definitions/grh_is_admissible_2.md) along the top filter. Condition 1 of the lemma holds for every $`g`$ by Claim 3b, and condition 2 is Claim 3a. Hence $`\rho_T`$ is admissible along the top filter, that is, crystalline.

*Claim 3d (crystalline implies potentially crystalline).* Let $`\rho`$ be a crystalline representation of $`\Delta`$ on a module $`S`$ over a commutative $`\mathbb Z_p`$-algebra, and put $`B=B_{\mathrm{cris}}`$. If $`x\in B\otimes_{\mathbb Z_p}S`$ is fixed by $`j(g)\otimes\rho(g)`$ for every $`g\in\Delta`$, then with $`U=G_p`$ it is fixed for every $`g`$ with $`j(g)\in U`$. So the set of [periods fixed along the top filter](../definitions/grh_fixed_periods.md) is contained in the set whose $`B`$-span defines [potential crystallinity](../definitions/grh_is_pot_crys.md). The $`B`$-span of the former is all of $`B\otimes_{\mathbb Z_p}S`$, hence so is the $`B`$-span of the latter, and $`\rho`$ is potentially crystalline. In particular every $`\tau_{s,w}`$ is potentially crystalline.

*Claim 3e (properties of $`K`$ and $`V_s`$).* $`K`$ is a field, hence a commutative integral domain. The structure map $`\mathbb Z_p\to K`$ is injective, being the composite of the inclusion $`\mathbb Z_p\subset\mathbb Q_p`$ with the field embedding $`\mathbb Q_p\to K`$. Every $`x\in K`$ is algebraic over $`\mathbb Z_p`$: it is a root of its monic minimal polynomial over $`\mathbb Q_p`$, and multiplying this polynomial by a sufficiently large power of $`p`$ clears the denominators of its coefficients, giving a nonzero polynomial with coefficients in $`\mathbb Z_p`$ that vanishes at $`x`$. Each $`V_s=K^{I_s}`$ is a free $`K`$-module of finite rank $`|I_s|`$ (with the coordinate vectors as a basis), and its $`\mathbb Z_p`$-structure is restricted from $`K`$.

*Claim 3f (uniqueness of $`\mathbb Z_p`$-algebra maps out of $`\mathbb Z_p`$).* If $`A`$ is a $`\mathbb Z_p`$-algebra and $`\alpha\colon\mathbb Z_p\to A`$ is a $`\mathbb Z_p`$-algebra homomorphism, then $`\alpha(a)=\alpha(a\cdot1)=a\cdot\alpha(1)=a\cdot1_A`$ for all $`a\in\mathbb Z_p`$, so $`\alpha`$ is the structure map. Write $`\gamma_0\colon\mathbb Z_p\to\mathbb C_p`$ for the structure map. For every $`\mathbb Z_p`$-algebra homomorphism $`\delta\colon K\to\mathbb C_p`$, the composite of $`\delta`$ with the structure map $`\mathbb Z_p\to K`$ is a $`\mathbb Z_p`$-algebra homomorphism $`\mathbb Z_p\to\mathbb C_p`$, hence equals $`\gamma_0`$.

*Claim 3g (linear independence).* By Step 2, $`T`$ has a $`\mathbb Z_p`$-basis $`(b_a)_{a\in A}`$ indexed by a finite set $`A`$; fix one. Let $`H=\mathrm{Hom}_{\mathbb Z_p\text{-alg}}(K,\mathbb C_p)`$, and for each $`s`$ let $`c_{V_s,m}`$ ($`0\le m<|I_s|`$) be the coordinate functionals of the basis of $`V_s`$ fixed once and for all as in the lemmas cited below. Put

```math
L=\{(((s,\ell),\delta),m):(s,\ell)\in\Lambda,\ \delta\in H,\ 0\le m<|I_s|\},\qquad v_a(((s,\ell),\delta),m)=\delta\bigl(c_{V_s,m}(f_{s,\ell}(b_a))\bigr).
```

Apply [linear independence of embedded coordinates](grh_linear_independent_emb_coords.md) with $`R=K`$ (a domain, algebraic over $`\mathbb Z_p`$, with injective structure map, by Claim 3e), $`T'=T`$ with basis $`(b_a)_{a\in A}`$, index set $`\Lambda`$, modules $`S_{(s,\ell)}=V_s`$ (finite free over $`K`$ with compatible $`\mathbb Z_p`$-structure, Claim 3e), and the $`\mathbb Z_p`$-linear, jointly injective maps $`f_{s,\ell}`$ (Claim 3a). It gives that the vectors $`v_a\in\mathbb C_p^{L}`$, $`a\in A`$, are linearly independent over $`\mathbb C_p`$.

*Claim 3h (the jump bound).* Let $`\gamma\colon\mathbb Z_p\to\mathbb C_p`$ be a $`\mathbb Z_p`$-algebra homomorphism and $`k\in\mathbb Z`$ with $`\mathrm{jump}(\rho_T,\gamma,k)\ne0`$. By Claim 3f, $`\gamma=\gamma_0`$. Apply [the jump lemma for linearly independent coordinates](grh_exists_jump_of_linear_independent.md) with $`\Gamma=\Delta`$, $`R=K`$, $`R'=\mathbb Z_p`$, $`T'=T`$, $`\sigma=\rho_T`$, $`\gamma'=\gamma_0`$, $`\varphi`$ the structure map $`\mathbb Z_p\to K`$, $`u=k`$, and index set $`\Lambda\times H`$, where for $`i=((s,\ell),\delta)`$ one takes $`S_i=V_s`$, $`\tau_i=\tau_{s,w}`$, $`\delta_i=\delta`$ and $`f_i=f_{s,\ell}`$. The hypotheses hold:

- $`K`$ is a commutative domain algebraic over $`\mathbb Z_p`$ (Claim 3e), and each $`S_i=V_s`$ is finite free over $`K`$ with compatible $`\mathbb Z_p`$-structure (Claim 3e);
- each $`\tau_i=\tau_{s,w}`$ is potentially crystalline (Claim 3d);
- $`\delta_i\circ\varphi=\gamma_0`$ (Claim 3f);
- each $`f_i=f_{s,\ell}`$ is $`\varphi`$-semilinear: it is additive, and for $`a\in\mathbb Z_p`$, $`f_{s,\ell}(at)=a\cdot f_{s,\ell}(t)=\varphi(a)f_{s,\ell}(t)`$ because the $`\mathbb Z_p`$-structure of $`V_s`$ is restricted from $`K`$;
- the equivariance holds with $`U_i=G_p`$, since by Claim 3b it holds for every $`g\in\Delta`$;
- $`(b_a)_{a\in A}`$ is a basis of $`T`$ over $`R'=\mathbb Z_p`$ indexed by a finite set;
- the coordinate vectors of the lemma are $`\delta_i(c_{S_i,m}(f_i(b_a)))=\delta(c_{V_s,m}(f_{s,\ell}(b_a)))`$, indexed by the pairs $`(i,m)`$ with $`i\in\Lambda\times H`$ and $`0\le m<\mathrm{rank}_KV_s=|I_s|`$, which is exactly the index set $`L`$; so they are the vectors $`v_a`$ of Claim 3g, which are linearly independent over $`\mathbb C_p`$.

Since $`\mathrm{jump}(\rho_T,\gamma_0,k)\ne0`$, the lemma provides $`i=((s,\ell),\delta)`$ with $`\mathrm{jump}(\tau_{s,w},\delta,k)\ne0`$. Here $`\delta\colon K\to\mathbb C_p`$ is a $`\mathbb Z_p`$-algebra homomorphism, and $`\tau_{s,w}`$ is crystalline up to $`h`$, so $`0\le k\le h`$.

*Conclusion of Step 3.* By Claim 3c, $`\rho_T`$ is crystalline, and by Claim 3h every $`(\gamma,k)`$ with nonzero [jump multiplicity](../definitions/grh_jump.md) $`\mathrm{jump}(\rho_T,\gamma,k)`$ has $`0\le k\le h`$. So $`\rho_T`$ is crystalline up to $`h`$, which is property 5.

Steps 1, 2 and 3 establish properties 1 to 5 for $`T`$, $`q`$ and $`(u_s)_{s\in\kappa}`$. $`\square`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Comparison/CrystallineLimit.lean#L221-L239)

```lean
lemma exists_finite_groupRing_quotient [Finite κ] {τ : κ → PadicRep G p} (hτ : ∀ s, Continuous
  (τ s).rep) : ∃ (T : AlgCat ℤ_[p]) (q : _ →ₐ[ℤ_[p]] T) (u : ∀ _, T →ₐ[ℤ_[p]] _), Free ℤ_[p] T ∧
  Module.Finite ℤ_[p] T ∧ (⇑q).Surjective ∧ (∀ s y, u s (q y) = groupRingHom (τ s) y) ∧ (∀ y,
  q y = 0 ↔ ∀ s, groupRingHom (τ s) y = 0) ∧ ∀ {h w}, (∀ s, IsCrystallineUpTo (Γ := Δ) h
  (viaGroupRing w (τ s))) → IsCrystallineUpTo h (actionRep ℤ_[p] T (q.toMonoidHom.comp w))
```

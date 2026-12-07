---
type: lemma
title: "Crystalline cocycles are divisible by any power of p near the identity"
status: draft
source:
  kind: note
depends_on: [grh_is_admissible_extension_rep, grh_exists_is_hodge_tate_frame, lib_continuity_galois_action_cp_cyclotomic]
uses_definitions: [grh_over_gp, grh_is_pot_crys, grh_crys_cocycles, grh_is_admissible_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "crysCocycles.eventually_eq_pow_smul"
  module: "Lib.PadicHodge.BlochKato.CocycleContinuity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/BlochKato/CocycleContinuity.lean"
  lines: "70-82"
---

## Statement

Let $`p`$ be a prime and let $`\Gamma`$ be a [group](../definitions/grh_over_gp.md) over $`G_p`$, with homomorphism $`j\colon\Gamma\to G_p`$ of open image. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra and let $`T`$ be an $`R`$-module with a compatible $`\mathbb Z_p`$-module structure, finite and free over $`\mathbb Z_p`$. Let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$ that is [potentially crystalline](../definitions/grh_is_pot_crys.md). Let $`c\in Z^1_f(T)`$ be a [crystalline cocycle](../definitions/grh_crys_cocycles.md) and let $`m\in\mathbb N`$. Then there is a neighbourhood $`U`$ of $`1`$ in $`G_p`$ such that for every $`g\in\Gamma`$ with $`j(g)\in U`$ there is $`y\in T`$ with

```math
c(g)=p^m y .
```

## Proof

Fix $`m\in\mathbb N`$. Throughout, "for almost all $`g`$" means "for all $`g\in\Gamma`$ with $`j(g)`$ in some neighbourhood of $`1`$ in $`G_p`$". A finite intersection of such conditions is again such a condition, because a finite intersection of neighbourhoods of $`1`$ is a neighbourhood of $`1`$. Write $`\chi_{\mathrm{cyc}}\colon G_p\to\mathbb Z_p^\times`$ for the $`p`$-adic cyclotomic character and $`\chi(g)=\chi_{\mathrm{cyc}}(j(g))`$. Let $`|\cdot|`$ be the absolute value of $`\mathbb C_p`$. It extends the $`p`$-adic absolute value $`|\cdot|_p`$ of $`\mathbb Q_p\supseteq\mathbb Z_p`$, normalized by $`|p|_p=p^{-1}`$.

**Claim 1 (the extension by $`c`$ is potentially crystalline).** Let $`E=T\times\mathbb Z_p`$ and define $`\rho_c(g)(x,t)=(\rho(g)x+t\,c(g),\,t)`$ for $`g\in\Gamma`$. Then $`\rho_c`$ is a $`\mathbb Z_p`$-linear representation of $`\Gamma`$ on $`E`$, and it is potentially crystalline.

*Proof.* Let $`\rho_0`$ be $`\rho`$ viewed as a $`\mathbb Z_p`$-linear representation: each $`\rho(g)`$ is $`R`$-linear, so it is $`\mathbb Z_p`$-linear by the compatibility of the scalar actions. The tensor product $`B\otimes_{\mathbb Z_p}T`$ and the operators $`D_g=j(g)\otimes\rho(g)`$ are the same for $`\rho`$ and for $`\rho_0`$, and both the definition of [crystalline cocycles](../definitions/grh_crys_cocycles.md) and that of [potential crystallinity](../definitions/grh_is_pot_crys.md) involve only these data. Hence $`c`$ is a crystalline cocycle of $`\rho_0`$, and $`\rho_0`$ is potentially crystalline. In other words, $`\rho_0`$ is [admissible](../definitions/grh_is_admissible_2.md) along the filter $`\mathcal N_\Gamma`$ of sets containing all $`g`$ with $`j(g)`$ near $`1`$.

Apply [admissibility of extensions defined by crystalline cocycles](grh_is_admissible_extension_rep.md) with coefficient ring $`\mathbb Z_p`$, the representation $`\rho_0`$ on $`T`$ (free over $`\mathbb Z_p`$ by hypothesis), $`C=\mathbb Z_p`$ with its own module structure, and the $`\mathbb Z_p`$-linear map $`a\colon\mathbb Z_p\to Z^1_f(T)`$, $`a(t)=t\,c`$. This map lands in $`Z^1_f(T)`$ because $`Z^1_f(T)`$ is a submodule containing $`c`$. Take the filter $`F=\mathcal N_\Gamma`$. The extension representation of that lemma is $`\rho_a(g)(x,t)=(\rho(g)x+a(t)(g),t)=\rho_c(g)(x,t)`$. The lemma says that $`\rho_c`$ is admissible along $`\mathcal N_\Gamma`$, that is, potentially crystalline. $`\square`$

Fix a $`\mathbb Z_p`$-basis $`(e_i)_{i\in I}`$ of $`T`$ with $`I`$ finite, and write $`x=\sum_ix_ie_i`$ ($`x_i\in\mathbb Z_p`$) for coordinates; in particular $`c(g)=\sum_ic_i(g)e_i`$. Let $`J=I\sqcup\{*\}`$ and give $`E`$ the basis $`f_i=(e_i,0)`$ ($`i\in I`$), $`f_*=(0,1)`$. Let $`M(g)\in\mathrm{Mat}_J(\mathbb Z_p)`$ be the matrix of $`\rho_c(g)`$ in this basis, so that $`\rho_c(g)f_l=\sum_{a\in J}M(g)_{al}f_a`$. Let $`N(g)\in\mathrm{Mat}_J(\mathbb C_p)`$ be its image under the inclusion $`\gamma\colon\mathbb Z_p\hookrightarrow\mathbb C_p`$.

**Claim 2 (the column of $`c`$).** For every $`g\in\Gamma`$ and $`i\in I`$: $`N(g)_{i*}=c_i(g)`$.

*Proof.* $`\rho_c(g)f_*=(\rho(g)0+1\cdot c(g),1)=(c(g),0)+(0,1)=\sum_ic_i(g)f_i+f_*`$. Reading off the coefficient of $`f_i`$ gives $`M(g)_{i*}=c_i(g)`$. $`\square`$

**Claim 3 (frame and row relation).** There are $`P\in\mathrm{GL}_J(\mathbb C_p)`$ and $`k\colon J\to\mathbb Z`$ such that for almost all $`g`$ and all $`i\in I`$,
```math
c_i(g)=\sum_{a\in J}P_{ia}\,\chi(g)^{-k(a)}\,j(g)\bigl(Q_{a*}\bigr),\qquad Q=P^{-1}.
```

*Proof.* Apply [Hodge–Tate frames for potentially crystalline representations](grh_exists_is_hodge_tate_frame.md) to $`\rho_c`$ (Claim 1), with coefficient ring $`R=\mathbb Z_p`$. It is trivially algebraic over $`\mathbb Z_p`$, and the $`\mathbb Z_p`$-structure on $`E`$ is compatible with itself. Use the finite basis $`(f_a)_{a\in J}`$ and the $`\mathbb Z_p`$-algebra homomorphism $`\gamma`$. This gives $`P\in\mathrm{GL}_J(\mathbb C_p)`$ and $`k\colon J\to\mathbb Z`$ such that for almost all $`g`$
```math
N(g)\,j(g)(P)\,\Delta(g)=P,\qquad \Delta(g)=\mathrm{diag}_{a\in J}\bigl(\chi(g)^{k(a)}\bigr),
```
where $`j(g)`$ acts entrywise. Fix such a $`g`$. Since $`j(g)`$ acts on $`\mathbb C_p`$ by a ring automorphism, it acts multiplicatively on matrices entrywise. Hence $`j(g)(P)\,j(g)(Q)=j(g)(1)=1`$, so $`j(g)(P)`$ is invertible with inverse $`j(g)(Q)`$. Multiplying the frame identity on the right by $`\Delta(g)^{-1}j(g)(Q)`$ gives $`N(g)=P\,\Delta(g)^{-1}\,j(g)(Q)`$. Its $`(i,*)`$ entry is $`\sum_aP_{ia}\chi(g)^{-k(a)}j(g)(Q_{a*})`$, and it equals $`c_i(g)`$ by Claim 2. $`\square`$

For $`i\in I`$ define $`F_i\colon G_p\to\mathbb C_p`$ by
```math
F_i(s)=\sum_{a\in J}P_{ia}\,\chi_{\mathrm{cyc}}(s)^{-k(a)}\,s\bigl(Q_{a*}\bigr).
```
By Claim 3, $`c_i(g)=F_i(j(g))`$ for almost all $`g`$.

**Claim 4 (vanishing and continuity at $`1`$).** For each $`i\in I`$ there is a neighbourhood $`U_i`$ of $`1`$ in $`G_p`$ with $`|F_i(s)|\le p^{-m}`$ for all $`s\in U_i`$.

*Proof.* At $`s=1`$, $`\chi_{\mathrm{cyc}}(1)=1`$ and $`1`$ acts trivially, so $`F_i(1)=\sum_aP_{ia}Q_{a*}=(PQ)_{i*}=0`$, because $`PQ=1`$ and $`i\ne*`$. Now $`F_i`$ is continuous, by [continuity of the Galois action](../library/fontaine_padic_galois_representations/assets/lib_continuity_galois_action_cp_cyclotomic.md) on $`\mathbb C_p`$ and of the cyclotomic character. Part 2 there makes $`\chi_{\mathrm{cyc}}`$ continuous. On the topological group $`\mathbb Z_p^\times`$, the map $`u\mapsto u^{-k(a)}`$ is continuous (products and inversion are continuous), and so is the inclusion $`\mathbb Z_p^\times\subset\mathbb Z_p\subset\mathbb C_p`$. Part 1 makes $`s\mapsto s(Q_{a*})`$ continuous, as the restriction of the action map to $`G_p\times\{Q_{a*}\}`$. Products and finite sums of continuous $`\mathbb C_p`$-valued functions are continuous. Hence $`s\mapsto|F_i(s)|`$ is continuous at $`1`$ with value $`0< p^{-m}`$. So there is a neighbourhood $`U_i`$ of $`1`$ on which $`|F_i(s)|< p^{-m}`$, and in particular $`|F_i(s)|\le p^{-m}`$. $`\square`$

**Claim 5 (small $`p`$-adic integers are divisible).** If $`x\in\mathbb Z_p`$ and $`|x|_p\le p^{-m}`$, then $`x=p^my'`$ for some $`y'\in\mathbb Z_p`$.

*Proof.* If $`x=0`$, take $`y'=0`$. Otherwise write $`x=p^vu`$ with $`v\in\mathbb N`$ and $`u\in\mathbb Z_p^\times`$. Then $`|x|_p=p^{-v}\le p^{-m}`$ gives $`v\ge m`$, and $`y'=p^{v-m}u`$ works. $`\square`$

**Conclusion.** Let $`U_0`$ be a neighbourhood of $`1`$ such that the identity $`c_i(g)=F_i(j(g))`$ of Claim 3 holds for all $`g`$ with $`j(g)\in U_0`$ and all $`i\in I`$. Put $`U=U_0\cap\bigcap_{i\in I}U_i`$. This is a neighbourhood of $`1`$ because $`I`$ is finite; if $`I=\varnothing`$, then $`U=U_0`$. Let $`g\in\Gamma`$ with $`j(g)\in U`$. For each $`i\in I`$, Claims 3 and 4 give $`|c_i(g)|_p=|F_i(j(g))|\le p^{-m}`$, using that $`|\cdot|`$ extends $`|\cdot|_p`$. By Claim 5, $`c_i(g)=p^my_i`$ with $`y_i\in\mathbb Z_p`$. Put $`y=\sum_{i\in I}y_ie_i\in T`$. Then $`c(g)=\sum_ic_i(g)e_i=\sum_ip^my_ie_i=p^my`$. $`\blacksquare`$

## Formalization

```lean
lemma crysCocycles.eventually_eq_pow_smul [Module.Finite ℤ_[p] T] (h : IsPotCrys ρ)
    {c} (hc : c ∈ crysCocycles ρ) m : ∀ᶠ g in nearOne Γ, ∃ y, c g = p ^ m • y := by
```

---
type: lemma
title: "One polynomial bounds twisted Selmer lengths at every point, sharply at a chosen point"
status: draft
source:
  kind: note
depends_on: [grh_exists_corepresenting_coords, lib_valuation_ring_elementary_divisor, lib_length_additive_submodule_quotient, lib_submodule_free_module_pid]
uses_definitions: [grh_selmer_module, grh_obeying, grh_cocycle_rels]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_sharp_fitting_poly"
  module: "New.Selmer.LinePointPowers"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/LinePointPowers.lean"
  lines: "64-86"
---

## Statement

Let $`\ell,M,q\in\mathbb N`$ with $`\ell\ne0`$. Let $`E`$ be a number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$, and put $`G=\mathrm{Gal}(\Omega/E)`$ with its profinite topology. Let $`n`$ and $`\sigma`$ be finite index sets, $`O_0`$ a commutative ring, and $`O`$ a discrete valuation ring of characteristic $`0`$. Let $`\rho\colon G\to\mathrm{Mat}_n(O_0)`$ be a monoid homomorphism and $`e_0\colon O_0\to O`$ a ring homomorphism. Let $`S`$ be a finite set of finite places of $`E`$, and let $`h=(h_j)_{j\in\sigma}`$ be group homomorphisms $`h_j\colon G\to\mathbb Z/q\mathbb Z`$, each locally constant. Assume that the reduction $`g\mapsto\rho(g)\bmod\ell^MO_0`$, with values in $`\mathrm{Mat}_n(O_0/\ell^MO_0)`$, is locally constant. Let $`\mathcal L`$ be a set of finitely supported functions $`G\to\mathrm{Mat}_n(O_0)`$ and let $`y_0\in O^\sigma`$.

For a commutative ring $`R`$, a ring homomorphism $`f\colon O_0\to R`$ and $`y\in R^\sigma`$, write
```math
r_{y,f}(g)=\Bigl(\prod_{j\in\sigma}y_j^{\,[h_j(g)]}\Bigr)\,f(\rho(g))\qquad(g\in G),
```
where $`[a]\in\mathbb N`$ is the canonical representative of $`a\in\mathbb Z/q\mathbb Z`$ (the least nonnegative residue if $`q>0`$, the absolute value if $`q=0`$) and $`f(\cdot)`$ applies $`f`$ to every entry; write $`f(\mathcal L)`$ for the set of relations obtained by applying $`f`$ to every matrix entry of every element of $`\mathcal L`$.

Then there is a polynomial $`F\in O[X_j:j\in\sigma]`$ such that
```math
\mathrm{ord}_O F(y_0)\le\mathrm{length}_O\mathrm{Sel}\bigl(r_{y_0,e_0},\ S,\ e_0(\mathcal L),\ O/\ell^MO\bigr),
```
and such that for every discrete valuation ring $`O'`$, every ring homomorphism $`e\colon O\to O'`$ and every $`y\in O'^\sigma`$,
```math
\mathrm{length}_{O'}\mathrm{Sel}\bigl(r_{y,e\circ e_0},\ S,\ (e\circ e_0)(\mathcal L),\ O'/\ell^MO'\bigr)\le\mathrm{ord}_{O'}\bigl(F^e(y)\bigr),
```
where $`F^e\in O'[X_j:j\in\sigma]`$ is obtained by applying $`e`$ to the coefficients of $`F`$. Here $`\mathrm{Sel}`$ is the [Selmer module](../definitions/grh_selmer_module.md), lengths are lengths of modules in $`\mathbb N\cup\{\infty\}`$, and $`\mathrm{ord}`$ is the normalized additive valuation of a discrete valuation ring, with $`\mathrm{ord}(0)=\infty`$.

## Proof

The idea: twist $`\rho`$ by the universal point, that is by the variables $`X_j`$ themselves, over the polynomial ring $`\Lambda=O[X_j:j\in\sigma]`$. The [corepresentability lemma](grh_exists_corepresenting_coords.md) then describes every specialized Selmer module as the annihilator in $`(O'/\ell^MO')^\iota`$ of one fixed submodule $`R\subseteq\Lambda^\iota`$ of relations, specialized at the point. At $`y_0`$ the specialized relations form a lattice. We choose a square matrix of relations whose specialization at $`y_0`$ has rows forming a basis of that lattice, and take $`F`$ to be its determinant. Elementary divisors give equality of $`\mathrm{ord}F(y_0)`$ with the Selmer length at $`y_0`$. At any other point the same matrix still kills the Selmer coordinates, which gives the upper bound.

Throughout, for a discrete valuation ring $`D`$ we write $`v_D=\mathrm{ord}_D`$. Lengths are taken in $`\mathbb N\cup\{\infty\}`$ as in the [additivity of length](../library/eisenbud_commutative_algebra/assets/lib_length_additive_submodule_quotient.md), which we use in the following form: isomorphic modules have equal length, a submodule or a quotient of $`X`$ has length at most $`\mathrm{length}X`$, and $`\mathrm{length}X=\mathrm{length}X'+\mathrm{length}X/X'`$ for $`X'\subseteq X`$. For a ring homomorphism $`\psi`$ and a matrix or vector $`Z`$, $`\psi(Z)`$ means $`\psi`$ applied to every entry. Since the determinant is a polynomial with integer coefficients in the entries, $`\psi(\det Z)=\det\psi(Z)`$ for every square matrix $`Z`$.

**Step 0 (the universal twist).** Let $`\Lambda=O[X_j:j\in\sigma]`$ and let $`C\colon O\to\Lambda`$ be the inclusion of constants. Define $`\rho_X\colon G\to\mathrm{Mat}_n(\Lambda)`$ and the relation set $`\mathcal L_X`$ by

```math
\rho_X(g)=\Bigl(\prod_{j\in\sigma}X_j^{\,[h_j(g)]}\Bigr)\,(C\circ e_0)(\rho(g)),\qquad \mathcal L_X=(C\circ e_0)(\mathcal L),
```

so $`\rho_X=r_{X,C\circ e_0}`$ in the notation of the statement. For a commutative ring $`O'`$, a ring homomorphism $`e\colon O\to O'`$ and $`y\in O'^\sigma`$, let $`\psi_{e,y}\colon\Lambda\to O'`$ be the unique ring homomorphism with $`\psi_{e,y}\circ C=e`$ and $`\psi_{e,y}(X_j)=y_j`$. Thus $`\psi_{e,y}(P)=P^e(y)`$ for $`P\in\Lambda`$, and in particular $`\psi_{\mathrm{id},y_0}(P)=P(y_0)`$. Put $`B_{O'}=O'/\ell^MO'`$. We write $`B_{e,y}`$ for the abelian group $`B_{O'}`$ made into a $`\Lambda`$-module through $`\psi_{e,y}`$, that is $`\lambda\cdot b=\psi_{e,y}(\lambda)b`$. Finally put

```math
\mathrm{Sel}_{e,y}=\mathrm{Sel}\bigl(r_{y,e\circ e_0},\ S,\ (e\circ e_0)(\mathcal L),\ B_{O'}\bigr),
```

an $`O'`$-submodule of the module of functions $`G\to B_{O'}^n`$. For $`O'=O`$, $`e=\mathrm{id}_O`$ and $`y=y_0`$ this is the Selmer module $`\mathrm{Sel}(r_{y_0,e_0},S,e_0(\mathcal L),O/\ell^MO)`$ of the first assertion. For general $`(O',e,y)`$ it is the Selmer module of the second assertion.

**Claim 1 (specialization).** For every commutative ring $`O'`$, every $`e`$ and every $`y`$, the $`\Lambda`$-module [Selmer module](../definitions/grh_selmer_module.md) $`\mathrm{Sel}(\rho_X,S,\mathcal L_X,B_{e,y})`$ and $`\mathrm{Sel}_{e,y}`$ are the same set of functions $`G\to B_{O'}^n`$.

*Proof.* Write $`\psi=\psi_{e,y}`$. For $`Z\in\mathrm{Mat}_n(\Lambda)`$ and $`b\in B_{e,y}^n`$, the action of $`Z`$ is $`(Zb)_i=\sum_kZ_{ik}\cdot b_k=\sum_k\psi(Z_{ik})b_k=(\psi(Z)b)_i`$, where $`\psi(Z)\in\mathrm{Mat}_n(O')`$ acts on $`B_{O'}^n`$. We compare the four defining conditions of the Selmer module for a function $`c\colon G\to B_{O'}^n`$.

- Local constancy is a condition on $`c`$ as a map of sets, so it is the same on both sides.
- Cocycle condition. Since $`\psi`$ is a ring homomorphism with $`\psi\circ C=e`$ and $`\psi(X_j)=y_j`$, we get $`\psi(\rho_X(g))=\bigl(\prod_jy_j^{[h_j(g)]}\bigr)(e\circ e_0)(\rho(g))=r_{y,e\circ e_0}(g)`$. Hence $`c(gh)=c(g)+\rho_X(g)c(h)`$ holds if and only if $`c(gh)=c(g)+r_{y,e\circ e_0}(g)c(h)`$.
- The condition $`c(g)=0`$ for $`g`$ in the inertia groups at the places off $`S`$ does not involve the coefficients.
- Relations. The elements of $`\mathcal L_X`$ are the $`f_X=(C\circ e_0)\circ f`$ with $`f\in\mathcal L`$, and $`(e\circ e_0)(f)=\psi\circ f_X`$ is the corresponding element of $`(e\circ e_0)(\mathcal L)`$. Sums over supports may be taken over $`\mathrm{supp}f`$, because zero matrices contribute nothing. So $`\sum_{\gamma}f_X(\gamma)c(\gamma)=\sum_\gamma(e\circ e_0)(f(\gamma))\,c(\gamma)`$, and the relation $`f_X`$ holds for $`c`$ exactly when $`(e\circ e_0)(f)`$ does.

So the two sets coincide. $`\square`$

**Claim 2 (the hypotheses of corepresentability).** Let

```math
W=\{g\in G:\ \rho(g)\equiv1\pmod{\ell^MO_0}\text{ entrywise, and }h_j(g)=0\text{ for all }j\in\sigma\}.
```

Then $`W`$ is a neighbourhood of $`1`$ in $`G`$. Moreover, for every commutative ring $`O'`$, every $`e`$ and every $`y`$: $`\ell^Mb=0`$ for all $`b\in B_{e,y}`$, and $`\rho_X(g)b=b`$ for all $`g\in W`$ and $`b\in B_{e,y}^n`$.

*Proof.* A locally constant map is constant on a neighbourhood of each point, so each of its fibres is open. Let $`\bar\rho`$ be the reduction of $`\rho`$ modulo $`\ell^MO_0`$; it is locally constant by hypothesis. Since $`\rho`$ is a monoid homomorphism, $`\rho(1)=1`$, so $`\bar\rho(1)=1`$ and $`\bar\rho^{-1}(1)`$ is an open set containing $`1`$. Each $`h_j`$ is locally constant with $`h_j(1)=0`$, so $`h_j^{-1}(0)`$ is open and contains $`1`$. Hence $`W`$, the intersection of these finitely many open sets ($`\sigma`$ is finite), is an open neighbourhood of $`1`$.

Every element of $`B_{O'}`$ is $`\bar s`$ with $`s\in O'`$, and $`\ell^M\bar s=\overline{\ell^Ms}=0`$. Now let $`g\in W`$. Then $`[h_j(g)]=[0]=0`$ for every $`j`$ (both for $`q>0`$ and for $`q=0`$), so the product of the $`X_j^{[h_j(g)]}`$ equals $`1`$ and $`\rho_X(g)=(C\circ e_0)(\rho(g))`$. Write $`\rho(g)_{ik}=\delta_{ik}+\ell^Mt_{ik}`$ with $`t_{ik}\in O_0`$. Then $`\psi_{e,y}(\rho_X(g)_{ik})=e(e_0(\rho(g)_{ik}))=\delta_{ik}+\ell^M\,e(e_0(t_{ik}))`$, which is congruent to $`\delta_{ik}`$ modulo $`\ell^MO'`$. By the computation at the start of the proof of Claim 1, $`(\rho_X(g)b)_i=\sum_k\psi_{e,y}(\rho_X(g)_{ik})b_k=b_i`$. $`\square`$

**Step 3 (corepresenting coordinates).** Since $`\ell\neq0`$, also $`m=\ell^M\neq0`$ in $`\mathbb N`$. Apply the [corepresentability lemma](grh_exists_corepresenting_coords.md) to the ring $`\Lambda`$, the integer $`m=\ell^M`$, the function $`\rho_X`$, the neighbourhood $`W`$ of Claim 2, the finite set $`S`$ and the relations $`\mathcal L_X`$. It gives a finite index set $`\iota`$, pairs $`\gamma_i=(g_i,k_i)\in G\times n`$ for $`i\in\iota`$, and a $`\Lambda`$-submodule $`R\subseteq\Lambda^\iota`$ with the following two properties. First, $`\ell^Mv\in R`$ for all $`v\in\Lambda^\iota`$. Second, for every $`\Lambda`$-module $`B`$ satisfying the two conditions of Claim 2, the map $`\mathrm{ev}(c)=(c(g_i)_{k_i})_{i\in\iota}`$ is a bijection from $`\mathrm{Sel}(\rho_X,S,\mathcal L_X,B)`$ onto $`\{w\in B^\iota:\sum_ir_i w_i=0\text{ for all }r\in R\}`$.

For $`(O',e,y)`$ as above put

```math
T_{e,y}=\Bigl\{w\in B_{O'}^\iota:\ \sum_{i\in\iota}\psi_{e,y}(r_i)\,w_i=0\ \text{ for all } r\in R\Bigr\}.
```

In $`B_{e,y}`$ we have $`\sum_ir_i\cdot w_i=\sum_i\psi_{e,y}(r_i)w_i`$. So by Claims 1 and 2 the second property, applied with $`B=B_{e,y}`$, gives:

(★) *for every commutative ring $`O'`$, every $`e\colon O\to O'`$ and every $`y\in O'^\sigma`$, the map $`\mathrm{ev}`$ is a bijection from $`\mathrm{Sel}_{e,y}`$ onto $`T_{e,y}`$.*

The map $`\mathrm{ev}`$ is $`O'`$-linear, since the operations on functions $`G\to B_{O'}^n`$ are pointwise. Also $`T_{e,y}`$ is an $`O'`$-submodule of $`B_{O'}^\iota`$: it is the intersection of the kernels of the $`O'`$-linear maps $`w\mapsto\sum_i\psi_{e,y}(r_i)w_i`$. Hence $`\mathrm{ev}`$ is an isomorphism of $`O'`$-modules $`\mathrm{Sel}_{e,y}\cong T_{e,y}`$, and

```math
\mathrm{length}_{O'}\mathrm{Sel}_{e,y}=\mathrm{length}_{O'}T_{e,y}.\qquad\text{(1)}
```

**Step 4 (the lattice at $`y_0`$).** Put $`a=\ell^M\in O`$. Since $`O`$ has characteristic $`0`$ and $`\ell^M\ne0`$ in $`\mathbb N`$, $`a\neq0`$. Let $`\varepsilon=\psi_{\mathrm{id},y_0}`$ be evaluation at $`y_0`$, and let

```math
N=\{(\varepsilon(r_i))_{i\in\iota}:\ r\in R\}\subseteq O^\iota .
```

$`\Lambda`$ is an $`O`$-algebra through $`C`$, so $`R`$ is an $`O`$-submodule of $`\Lambda^\iota`$. The map $`r\mapsto\varepsilon(r)`$ is $`O`$-linear, since $`\varepsilon(C(t)P)=t\,\varepsilon(P)`$. Hence $`N`$ is an $`O`$-submodule of $`O^\iota`$. It contains $`aO^\iota`$: for $`v\in O^\iota`$ put $`Cv=(C(v_i))_i\in\Lambda^\iota`$. Then $`\ell^M\,Cv\in R`$ by the first property of $`R`$, and $`\varepsilon(\ell^MCv)=\ell^Mv=av`$. Since every element of $`N`$ is of the form $`\varepsilon(r)`$ with $`r\in R`$, and every $`\varepsilon(r)`$ lies in $`N`$,

```math
T_{\mathrm{id},y_0}=\Bigl\{w\in(O/aO)^\iota:\ \sum_iv_iw_i=0\ \text{ for all } v\in N\Bigr\}.\qquad\text{(2)}
```

**Claim 3 (length of a quotient $`D/dD`$).** Let $`D`$ be a discrete valuation ring and $`0\ne d\in D`$. Then $`\mathrm{length}_D(D/dD)=v_D(d)`$.

*Proof.* Let $`\pi`$ be a uniformizer and $`k=v_D(d)`$, so $`dD=\pi^kD`$. The submodules of $`D/dD`$ are the $`J/dD`$ for the ideals $`J\supseteq dD`$. The nonzero ideals of $`D`$ are the $`\pi^jD`$, $`j\ge0`$, and $`\pi^jD\supseteq\pi^kD`$ exactly when $`j\le k`$. So the submodules of $`D/dD`$ are $`\pi^jD/\pi^kD`$ for $`0\le j\le k`$. They are pairwise distinct and totally ordered, $`D/dD=\pi^0D/\pi^kD\supsetneq\pi^1D/\pi^kD\supsetneq\dots\supsetneq\pi^kD/\pi^kD=0`$. A strictly increasing chain of submodules consists of distinct members of this list of $`k+1`$ modules, so it has length at most $`k`$, and the displayed chain has length exactly $`k`$. $`\square`$

**Claim 4 (lengths of finite products).** For modules $`Y_1,\dots,Y_s`$ over a commutative ring, $`\mathrm{length}(Y_1\times\dots\times Y_s)=\sum_t\mathrm{length}Y_t`$.

*Proof.* Induction on $`s`$; the case $`s\le1`$ is clear. For $`s\ge2`$, the submodule $`Y_1\times\dots\times Y_{s-1}\times0`$ is isomorphic to $`Y_1\times\dots\times Y_{s-1}`$, and the quotient by it is isomorphic to $`Y_s`$. Now apply [additivity of length](../library/eisenbud_commutative_algebra/assets/lib_length_additive_submodule_quotient.md) and the induction hypothesis. $`\square`$

**Claim 5 (elementary divisors over a DVR).** Let $`D`$ be a discrete valuation ring and $`Y\in\mathrm{Mat}_\iota(D)`$. There are $`P,Q\in\mathrm{GL}_\iota(D)`$ and a diagonal matrix $`\Delta=\mathrm{diag}(d_i)_{i\in\iota}`$ with $`PYQ=\Delta`$, and then $`v_D(\det Y)=\sum_iv_D(d_i)`$.

*Proof.* Choose a uniformizer $`\pi`$ of $`D`$. $`D`$ is a domain, and for nonzero $`s=u\pi^k`$, $`s'=u'\pi^{k'}`$ (with $`u,u'`$ units) the one with the smaller exponent divides the other, while $`0`$ is divisible by everything. So $`D`$ is a valuation ring. After ordering $`\iota`$, [valuation rings are elementary divisor rings](../library/kaplansky_elementary_divisors_modules/assets/lib_valuation_ring_elementary_divisor.md) gives $`P,Q,\Delta`$. Then $`\det P\det Y\det Q=\prod_id_i`$. Moreover $`\det P`$ and $`\det Q`$ are units, so they have valuation $`0`$, and $`v_D`$ is additive on products (also when a factor is $`0`$, with value $`\infty`$). $`\square`$

For a $`D`$-module $`Y`$ and $`d\in D`$ write $`Y[d]=\{x\in Y:dx=0\}`$. If $`\Delta=\mathrm{diag}(d_i)`$, then $`\{w\in Y^\iota:\Delta w=0\}=\prod_iY[d_i]`$.

**Claim 6 (the matrix at $`y_0`$).** There is $`A\in\mathrm{Mat}_\iota(O)`$ whose rows lie in $`N`$ and such that

```math
v_O(\det A)\le\mathrm{length}_O T_{\mathrm{id},y_0}.
```

*Proof.* A discrete valuation ring is a principal ideal domain. By the [theorem on submodules of free modules over a principal ideal domain](../library/lang_algebra/assets/lib_submodule_free_module_pid.md), $`N\subseteq O^\iota`$ is free of some finite rank $`r\le|\iota|`$; let $`b_1,\dots,b_r`$ be a basis. Let $`K`$ be the fraction field of $`O`$. Each $`ae_k`$ ($`k\in\iota`$, $`e_k`$ the standard basis vectors) lies in $`N`$, so it is an $`O`$-combination of the $`b`$'s. Since $`a\ne0`$, the $`K`$-span of $`b_1,\dots,b_r`$ in $`K^\iota`$ contains every $`e_k`$, so it is all of $`K^\iota`$ and $`r\ge|\iota|`$. Hence $`r=|\iota|`$, and we index the basis by $`\iota`$ as $`(b_i)_{i\in\iota}`$. Let $`A`$ be the matrix with rows $`b_i`$. Then the rows lie in $`N`$, and $`N=\{x^{\mathsf T}A:x\in O^\iota\}`$.

Write $`T=T_{\mathrm{id},y_0}`$ and use (2). If $`w\in T`$, then $`(Aw)_i=\sum_kA_{ik}w_k=0`$ for each $`i`$, because the row $`b_i`$ lies in $`N`$. Conversely, if $`Aw=0`$ and $`v=x^{\mathsf T}A\in N`$, then $`\sum_kv_kw_k=\sum_ix_i(Aw)_i=0`$. So $`T=\{w\in(O/aO)^\iota:Aw=0\}`$.

By Claim 5 write $`PAQ=\Delta=\mathrm{diag}(d_i)`$, so that $`A=P^{-1}\Delta Q^{-1}`$. First, $`d_i\mid a`$ for each $`i`$. Indeed, as $`x`$ runs through $`O^\iota`$ so does $`z^{\mathsf T}=x^{\mathsf T}P^{-1}`$, hence $`N=\{z^{\mathsf T}\Delta Q^{-1}:z\in O^\iota\}`$. Since $`aO^\iota\subseteq N`$, the vector $`a\,e_i^{\mathsf T}Q^{-1}`$ equals $`z^{\mathsf T}\Delta Q^{-1}`$ for some $`z`$. Multiplying on the right by $`Q`$ gives $`ae_i^{\mathsf T}=z^{\mathsf T}\Delta`$, that is, $`a=z_id_i`$. In particular $`d_i\neq0`$ and $`z_i\ne0`$, because $`a\ne0`$.

Next, $`P^{-1}`$ acts invertibly on $`(O/aO)^\iota`$, so $`Aw=0`$ if and only if $`\Delta Q^{-1}w=0`$. The automorphism $`w\mapsto Q^{-1}w`$ of $`(O/aO)^\iota`$ therefore carries $`T`$ isomorphically onto $`\{w':\Delta w'=0\}=\prod_i(O/aO)[d_i]`$.

Finally, $`(O/aO)[d_i]\cong O/d_iO`$. Consider $`\mu\colon O\to O/aO`$, $`t\mapsto\overline{z_it}`$. Its image lies in $`(O/aO)[d_i]`$, since $`d_iz_it=at`$. It is onto $`(O/aO)[d_i]`$: if $`d_is\in aO=z_id_iO`$, then $`s\in z_iO`$ after cancelling $`d_i\ne0`$ in the domain $`O`$. Its kernel is $`\{t:z_it\in z_id_iO\}=d_iO`$, after cancelling $`z_i\neq0`$.

By Claims 4, 3 and 5,

```math
\mathrm{length}_OT=\sum_i\mathrm{length}_O(O/d_iO)=\sum_iv_O(d_i)=v_O(\det A),
```

which in particular gives the inequality. $`\square`$

**Claim 7 (kernels of square matrices).** Let $`D`$ be a discrete valuation ring, $`Y\in\mathrm{Mat}_\iota(D)`$ and $`p\in D`$. Then the kernel of $`Y`$ acting on $`(D/pD)^\iota`$ satisfies

```math
\mathrm{length}_D\ker\bigl(Y\colon(D/pD)^\iota\to(D/pD)^\iota\bigr)\le v_D(\det Y).
```

*Proof.* If $`\det Y=0`$, the right side is $`\infty`$. Otherwise write $`PYQ=\Delta=\mathrm{diag}(d_i)`$ by Claim 5. Then $`\prod_id_i=\det P\det Y\det Q\ne0`$, so every $`d_i\ne0`$. As in the proof of Claim 6, $`Yw=0`$ if and only if $`\Delta Q^{-1}w=0`$, so $`w\mapsto Q^{-1}w`$ maps the kernel isomorphically onto $`\prod_i(D/pD)[d_i]`$. Fix $`i`$ and put $`J=\{s\in D:d_is\in pD\}`$, an ideal containing $`pD`$. Then $`(D/pD)[d_i]=J/pD`$. Since $`D`$ is a principal ideal domain, $`J=tD`$, so $`(D/pD)[d_i]`$ is generated by $`\bar t`$. Hence it is a quotient of $`D`$ by the annihilator $`I`$ of $`\bar t`$, and $`d_i\in I`$ because $`d_i\bar t=0`$. So it is a quotient of $`D/d_iD`$, and by additivity of length and Claim 3 its length is at most $`v_D(d_i)`$. By Claims 4 and 5 the kernel has length at most $`\sum_iv_D(d_i)=v_D(\det Y)`$. $`\square`$

**Step 5 (the polynomial).** Take $`A`$ as in Claim 6. Each row $`A_i`$ lies in $`N`$, so $`A_i=(\varepsilon(u_{ik}))_{k\in\iota}`$ for some $`u_i=(u_{ik})_k\in R`$. Let $`U\in\mathrm{Mat}_\iota(\Lambda)`$ be the matrix with rows $`u_i`$, so that $`\varepsilon(U)=A`$, and set

```math
F=\det U\in O[X_j:j\in\sigma].
```

Then $`F(y_0)=\varepsilon(\det U)=\det\varepsilon(U)=\det A`$. For every $`(O',e,y)`$, $`F^e(y)=\psi_{e,y}(\det U)=\det\psi_{e,y}(U)`$.

**Step 6 (the bound at $`y_0`$).** By Claim 6 and (1) with $`O'=O`$, $`e=\mathrm{id}_O`$, $`y=y_0`$ (so $`e\circ e_0=e_0`$),

```math
\mathrm{ord}_OF(y_0)=v_O(\det A)\le\mathrm{length}_OT_{\mathrm{id},y_0}=\mathrm{length}_O\mathrm{Sel}\bigl(r_{y_0,e_0},S,e_0(\mathcal L),O/\ell^MO\bigr).
```

**Step 7 (the bound at every point).** Let $`O'`$ be a discrete valuation ring, $`e\colon O\to O'`$ a ring homomorphism and $`y\in O'^\sigma`$; write $`\psi=\psi_{e,y}`$. Let $`w\in T_{e,y}`$. Each row $`u_i`$ of $`U`$ lies in $`R`$, so $`(\psi(U)w)_i=\sum_k\psi(u_{ik})w_k=0`$ by the definition of $`T_{e,y}`$. Hence $`T_{e,y}`$ is contained in the kernel of $`\psi(U)`$ acting on $`(O'/\ell^MO')^\iota`$. By (1), monotonicity of length, Claim 7 (with $`D=O'`$, $`Y=\psi(U)`$, $`p=\ell^M`$) and Step 5,

```math
\mathrm{length}_{O'}\mathrm{Sel}_{e,y}=\mathrm{length}_{O'}T_{e,y}\le\mathrm{length}_{O'}\ker\psi(U)\le v_{O'}(\det\psi(U))=\mathrm{ord}_{O'}\bigl(F^e(y)\bigr).
```

Since $`\mathrm{Sel}_{e,y}`$ is the Selmer module of the second assertion, Steps 6 and 7 prove both assertions for the polynomial $`F`$. $`\blacksquare`$

## Formalization

```lean
lemma exists_sharp_fitting_poly {ℓ M q E n σ O₀ O} [NeZero ℓ] [Field E] [EmbeddedNumberField E]
  [Fintype n] [Fintype σ] [CommRing O₀] [CommRing O] [DVR O] [CharZero O] {ρ : Gal(Ω/E) →* Matrix n
  n O₀} e₀ (S : Finset (FinPlace E)) {h} (hh : ∀ j : σ, IsLocallyConstant (h j)) (hρ :
  IsLocallyConstant (reduceModPow ℓ M ρ)) L y₀ : ∃ F, addVal O (MvPolynomial.eval y₀ F) ≤ length O
  (selmerModule (twistAtPoint (q := q) h y₀ e₀ ρ) S (mapRel e₀ '' L) (QuotSpan (ℓ ^ M : O))) ∧
  ∀ O' [CommRing O'] [DVR O'] e y, length O' (selmerModule (twistAtPoint h y (e.comp e₀) ρ) S
  (mapRel (e.comp e₀) '' L) (QuotSpan (ℓ ^ M : O'))) ≤ addVal O' (eval₂Hom e y F) := by
```

---
type: lemma
title: "Existence of a Hodge frame over the positive de Rham ring"
status: draft
source:
  kind: note
depends_on: [lib_bdr_plus_complete_dvr, lib_tate_cp_galois_invariants, lib_infinite_galois_theory, grh_period_ring_actions, grh_smul_t_unit_zpow]
uses_definitions: [grh_over_gp, lib_bdr, lib_bdr_plus, grh_bd_r_plus_2, grh_t_period, grh_t_unit_2, grh_theta_bd_r, grh_int_qp_bar]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_hodge_frame"
  module: "Lib.PadicHodge.WachKisin.HodgeFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/HodgeFrame.lean"
  lines: "327-354"
---

## Statement

Let $`p`$ be prime, let $`\iota`$ be a finite index set, let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$, and write $`B_{\mathrm{dR}}^+`$ for the [positive de Rham period ring](../definitions/grh_bd_r_plus_2.md) and $`B_{\mathrm{dR}}`$ for its fraction field, the [de Rham period field](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr.md), with their $`G_p`$-actions and the $`G_p`$-equivariant embedding $`\overline{\mathbb Q}_p\subset B_{\mathrm{dR}}^+`$ of [the ring](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md) $`B_{\mathrm{dR}}^+`$. Let $`t\in B_{\mathrm{dR}}^\times`$ be [Fontaine's period as a unit](../definitions/grh_t_unit_2.md), and for $`k\colon\iota\to\mathbb Z`$ put $`D(k)=\mathrm{diag}_{i\in\iota}(t^{k(i)})\in\mathrm{Mat}_\iota(B_{\mathrm{dR}})`$, with integer powers taken in $`B_{\mathrm{dR}}^\times`$. Let $`A`$ be a commutative ring with ring homomorphisms $`A\to\overline{\mathbb Q}_p`$ and $`A\to B_{\mathrm{dR}}`$ such that the second is the first followed by $`\overline{\mathbb Q}_p\subset B_{\mathrm{dR}}`$. Matrices are mapped entrywise along these maps and along $`B_{\mathrm{dR}}^+\subset B_{\mathrm{dR}}`$, and $`\sigma\in G_p`$ acts on matrices entrywise.

Let $`\Gamma`$ be a group with a homomorphism $`j\colon\Gamma\to G_p`$ with [open image](../definitions/grh_over_gp.md), and let $`\mathcal N_\Gamma=j^{-1}(\mathcal N_{G_p}(1))`$ be the pullback of the identity-neighborhood filter of $`G_p`$. Let $`\mathcal F`$ be a filter on $`\Gamma`$ every member of which belongs to $`\mathcal N_\Gamma`$. Let $`U\in\mathrm{GL}_\iota(B_{\mathrm{dR}})`$ and $`N\colon\Gamma\to\mathrm{Mat}_\iota(A)`$, and assume that for $`\mathcal F`$-almost all $`g\in\Gamma`$

```math
N(g)\,j(g)(U)=U .
```

Then there exist $`Y\in\mathrm{SL}_\iota(\overline{\mathbb Q}_p)`$, $`W\in\mathrm{Mat}_\iota(B_{\mathrm{dR}}^+)`$ and $`k\colon\iota\to\mathbb Z`$ such that:

1. $`W`$ is invertible in $`\mathrm{Mat}_\iota(B_{\mathrm{dR}}^+)`$;
2. $`j(g)(Y)=Y`$ for $`\mathcal F`$-almost all $`g`$;
3. $`UY=W\,D(k)`$ in $`\mathrm{Mat}_\iota(B_{\mathrm{dR}})`$;
4. for $`\mathcal F`$-almost all $`g`$,

   $`\displaystyle N(g)\,j(g)\bigl(W\,D(k)\bigr)=W\,D(k);`$

5. $`|Y_{i\ell}|_p\le1`$ for all $`i,\ell\in\iota`$.

## Proof

**Notation and standing facts.** Write $`R=B_{\mathrm{dR}}^+`$, $`B=B_{\mathrm{dR}}`$, $`L=\overline{\mathbb Q}_p`$, $`C=\mathbb C_p`$ (the completion of $`L`$, with its absolute value $`|\cdot|_p`$ extending that of $`L`$), and $`\mathcal O=\{x\in L:|x|_p\le1\}`$. Let $`\chi\colon G_p\to\mathbb Z_p^\times`$ be the $`p`$-adic cyclotomic character. The group $`G_p`$ acts on $`C`$ by continuity. We use the following facts.

- (F1) By [the DVR structure](../library/fontaine_corps_periodes_padiques/assets/lib_bdr_plus_complete_dvr.md) of $`B_{\mathrm{dR}}^+`$, $`R`$ is a discrete valuation ring. Its residue map is the surjection $`\theta=\theta_{\mathrm{dR}}\colon R\to C`$, which is the [theta map](../definitions/grh_theta_bd_r.md), identified with Fontaine's $`\theta`$ there. So the maximal ideal of $`R`$ is $`\ker\theta`$. Moreover $`B=\mathrm{Frac}R`$. By the relation section of [Fontaine's period as a unit](../definitions/grh_t_unit_2.md), the project's $`t`$ is a uniformizer of $`R`$, so $`\ker\theta=tR`$ and $`B=R[1/t]`$. For $`0\ne x\in R`$ write $`v_t(x)\in\mathbb N`$ for the unique $`n`$ with $`x\in t^nR^\times`$. Then $`v_t(xy)=v_t(x)+v_t(y)`$.
- (F2) By [the ring](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md) $`B_{\mathrm{dR}}^+`$, $`G_p`$ acts on $`R`$ by ring automorphisms, and this action extends to $`B`$ by [the de Rham period field](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr.md). The map $`\theta`$ is a $`G_p`$-equivariant ring homomorphism. The embedding $`L\subset R`$ is $`G_p`$-equivariant, and $`\theta`$ restricted to $`L`$ is the inclusion $`L\subset C`$. In particular $`\theta`$ is $`\mathbb Q_p`$-linear and $`G_p`$ fixes $`\mathbb Q_p`$.
- (F3) By parts 1, 3, 4 and 5 of [Frobenius, Galois actions, and scalar structures on the period rings](grh_period_ring_actions.md), the product monoid $`\mathbb N\times G_p`$ acts by unital ring endomorphisms on $`A_{\max}`$ and on $`B^+=A_{\max}[1/p]`$, and the action on $`B^+`$ is compatible with both $`A_{\max}`$-scalars and $`A_{\inf}`$-scalars. Restricting to $`G_p`$ via $`g\mapsto(0,g)`$ (parts 7 and 8 of [the same result](grh_period_ring_actions.md)) gives $`G_p`$-actions by unital ring endomorphisms on $`A_{\inf}`$, $`A_{\max}`$ and $`B^+`$ (agreeing on $`A_{\inf}`$ with the standard $`G_p`$-action) with the same scalar compatibilities. By part 9 of [the same result](grh_period_ring_actions.md), $`G_p`$ acts on $`R=(B^+)^\wedge_{(\xi)}`$ by unital ring endomorphisms (hence ring automorphisms, since $`G_p`$ is a group), and by part 10 applied to the $`A_{\max}`$- and $`A_{\inf}`$-algebra structures on $`B^+`$ this action is compatible with $`A_{\max}`$-scalars and $`A_{\inf}`$-scalars on $`R`$ through $`B^+`$. Evaluating scalar compatibility at $`1\in R`$ shows that the canonical maps $`A_{\max}\to B^+\to R`$ and $`A_{\inf}\to B^+\to R`$ are $`G_p`$-equivariant for this action; since each $`\sigma\in G_p`$ fixes $`p`$, the map $`A_{\inf}[1/p]\to R`$ is $`G_p`$-equivariant as well. Under the canonical identification $`R=(B^+)^\wedge_{(\xi)}\cong(A_{\inf}[1/p])^\wedge_{(\xi)}`$ of [the positive de Rham period ring](../definitions/grh_bd_r_plus_2.md) and [the ring](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md) $`B_{\mathrm{dR}}^+`$, the standard action of (F2) also extends the $`G_p`$-action on $`A_{\inf}[1/p]`$. For each $`\sigma\in G_p`$, both ring automorphisms of the discrete valuation ring $`R`$ preserve its unique maximal ideal $`\ker\theta=\xi R=tR`$ (by (F1) and [the ring](../library/fontaine_corps_periodes_padiques/definitions/lib_bdr_plus.md) $`B_{\mathrm{dR}}^+`$) and every power $`\xi^nR`$. Since $`\theta\colon A_{\inf}[1/p]\to C`$ is surjective and factors through $`\theta\colon R\to C`$ with kernel $`\xi R`$, the image of $`A_{\inf}[1/p]`$ surjects onto $`R/\xi R`$, and hence by induction onto $`R/\xi^nR`$ for every $`n\ge1`$ (writing $`x-a_n=\xi^ny`$ and choosing $`b`$ in the image of $`A_{\inf}[1/p]`$ with $`y-b\in\xi R`$ gives $`x-(a_n+\xi^nb)\in\xi^{n+1}R`$ with $`a_n+\xi^nb`$ in the image of $`A_{\inf}[1/p]`$). Thus the two automorphisms agree modulo $`\xi^nR`$ for all $`n\ge1`$, and since $`\bigcap_{n\ge1}\xi^nR=\bigcap_{n\ge1}t^nR=0`$ in the DVR $`R`$ (F1), the two $`G_p`$-actions coincide on $`R`$. On the fraction field $`B=\mathrm{Frac}R`$ (part 13 of [the same result](grh_period_ring_actions.md)), the extension of this $`G_p`$-action to $`B`$ (part 15, matching (F2)) acts by $`\sigma(a/b)=\sigma(a)/\sigma(b)`$, making $`R\to B`$ $`G_p`$-equivariant. Transporting the defining identity $`\sigma(t_A)=\chi(\sigma)t_A`$ of [Fontaine's period](../definitions/grh_t_period.md) along the $`G_p`$-equivariant $`\mathbb Z_p`$-algebra map $`A_{\max}\to B^+\to R`$ (whose $`\mathbb Z_p`$-algebra structure extends to the $`\mathbb Q_p`$-algebra structures on $`B^+`$, $`R`$ and $`B`$ by parts 6, 11 and 12 of [the same result](grh_period_ring_actions.md)) gives $`\sigma(t)=\chi(\sigma)t`$ in $`R`$, and hence in $`B`$, for all $`\sigma\in G_p`$. Since $`\sigma`$ is a ring automorphism of the field $`B`$ fixing $`\mathbb Q_p`$ (F2) (and hence $`\mathbb Z_p`$), it follows that $`\sigma(t^m)=\chi(\sigma)^mt^m`$ for every $`m\in\mathbb Z`$ (also [Galois action on integer powers of Fontaine's period](grh_smul_t_unit_zpow.md)).

Every ring homomorphism used here is applied entrywise to matrices, so it respects sums, products and determinants of matrices. The same holds for each $`\sigma\in G_p`$: $`\sigma(XZ)=\sigma(X)\sigma(Z)`$. The maps $`R\to B`$ and $`L\to C`$ are injective. For $`k\colon\iota\to\mathbb Z`$ put $`\Lambda_\sigma(k)=\mathrm{diag}_i(\chi(\sigma)^{k(i)})`$, a matrix with entries in $`\mathbb Q_p`$. For $`r\in\iota`$ let $`e_r\colon\iota\to\mathbb Z`$ be the indicator function of $`r`$.

Call a triple $`(Y,W,k)`$ with $`Y\in\mathrm{SL}_\iota(L)`$, $`W\in\mathrm{Mat}_\iota(R)`$ and $`k\colon\iota\to\mathbb Z`$ **admissible** if it satisfies three conditions: all entries of $`Y`$ lie in $`\mathcal O`$; $`j(g)(Y)=Y`$ for $`\mathcal F`$-almost all $`g`$; and $`UY=WD(k)`$ in $`\mathrm{Mat}_\iota(B)`$. These are conclusions 2, 3 and 5.

**Claim 1 (an admissible triple exists).** The matrix $`U`$ has finitely many entries in $`B=R[1/t]`$ (F1). So there is $`d\in\mathbb N`$ such that $`t^dU`$ has all entries in $`R`$. Let $`W_0\in\mathrm{Mat}_\iota(R)`$ be this matrix. Then $`(I,W_0,k_0)`$ with $`k_0\equiv-d`$ is admissible. Indeed $`I`$ has determinant $`1`$ and entries $`0,1\in\mathcal O`$, and it is fixed by every $`j(g)`$. Also $`W_0D(k_0)=t^dU\cdot t^{-d}=U=UI`$.

**Claim 2 (determinants; choice of a minimal triple).** For an admissible triple, take determinants in $`UY=WD(k)`$: $`\det U=\det W\cdot t^{\sum_ik(i)}`$, since $`\det Y=1`$. Since $`U`$ is invertible, $`\det U\ne0`$, so $`\det W\ne0`$ in $`R`$. By Claim 1 we may fix an admissible triple $`(Y,W,k)`$ for which the natural number $`v_t(\det W)`$ is minimal among all admissible triples. Put $`T=WD(k)=UY`$.

**Claim 3 (invariance of $`T`$; conclusion 4).** Let $`E_U\in\mathcal F`$ be the set of $`g`$ with $`N(g)\,j(g)(U)=U`$, and let $`E_Y\in\mathcal F`$ be the set of $`g`$ with $`j(g)(Y)=Y`$. Put $`E=E_U\cap E_Y\in\mathcal F`$. Let $`g\in E`$ and $`\sigma=j(g)`$. The embedding $`L\subset B`$ is equivariant (F2), so $`\sigma`$ applied to $`Y`$ viewed in $`B`$ is the image of $`\sigma(Y)=Y`$. Hence

```math
N(g)\,\sigma(T)=N(g)\,\sigma(U)\,\sigma(Y)=U\,Y=T .
```

Thus $`N(g)\,j(g)(WD(k))=WD(k)`$ for all $`g\in E`$, and in particular for $`\mathcal F`$-almost all $`g`$.

**Claim 4 (invertibility criterion).** Let $`P=\theta(W)\in\mathrm{Mat}_\iota(C)`$. Then $`W`$ is invertible in $`\mathrm{Mat}_\iota(R)`$ if and only if $`\det P\ne0`$. Indeed, $`W`$ is invertible over the commutative ring $`R`$ if and only if $`\det W\in R^\times`$, by the adjugate formula. Since $`R`$ is local with maximal ideal $`\ker\theta`$ (F1), this holds if and only if $`\theta(\det W)\ne0`$. Finally $`\theta(\det W)=\det\theta(W)=\det P`$.

**Claim 5 (the Hodge–Tate identity over $`C`$).** For $`g\in\Gamma`$ let $`N_C(g)\in\mathrm{Mat}_\iota(C)`$ be the image of $`N(g)`$ under $`A\to L\subset C`$. Then for every $`g\in E`$, with $`\sigma=j(g)`$,

```math
N_C(g)\,\sigma(P)\,\Lambda_\sigma(k)=P .
```

Proof. By (F3), $`\sigma(D(k))=\mathrm{diag}_i(\chi(\sigma)^{k(i)}t^{k(i)})=\Lambda_\sigma(k)D(k)`$. By (F2), $`\sigma`$ applied to $`W`$ viewed in $`B`$ is the image of $`\sigma(W)\in\mathrm{Mat}_\iota(R)`$. Claim 3 then gives $`N(g)\,\sigma(W)\,\Lambda_\sigma(k)\,D(k)=W\,D(k)`$ in $`\mathrm{Mat}_\iota(B)`$. Multiply on the right by $`D(-k)=D(k)^{-1}`$. This gives $`N(g)\,\sigma(W)\,\Lambda_\sigma(k)=W`$. All factors here are images of matrices over $`R`$. For $`N(g)`$ this holds because $`A\to B`$ factors through $`L\subset R`$; for $`\Lambda_\sigma(k)`$ because its entries lie in $`\mathbb Q_p\subset R`$. Since $`R\to B`$ is injective, the identity holds in $`\mathrm{Mat}_\iota(R)`$. Now apply $`\theta`$. By (F2), $`\theta(N(g))=N_C(g)`$, $`\theta(\sigma(W))=\sigma(\theta(W))=\sigma(P)`$ and $`\theta(\Lambda_\sigma(k))=\Lambda_\sigma(k)`$.

**Claim 6 (twisted stability of $`\ker P`$).** Let $`K=\{v\in C^\iota:Pv=0\}`$. For $`v\in C^\iota`$ and $`\sigma\in G_p`$ put $`v^\sigma=(\chi(\sigma)^{-k(i)}\sigma(v_i))_{i\in\iota}`$. Then $`v^{j(g)}\in K`$ for every $`v\in K`$ and every $`g\in E`$.

Proof. Let $`\sigma=j(g)`$. Then $`\Lambda_\sigma(k)v^\sigma=\sigma(v)`$, so by Claim 5, $`Pv^\sigma=N_C(g)\,\sigma(P)\,\sigma(v)=N_C(g)\,\sigma(Pv)=N_C(g)\,\sigma(0)=0`$.

**Claim 7 (a good kernel vector).** Suppose $`\det P=0`$. Then there are $`a\in L^\iota`$ and $`r\in\iota`$ with the following properties: the image $`v`$ of $`a`$ in $`C^\iota`$ lies in $`K`$; $`a_r=1`$; $`|a_i|_p\le1`$ for all $`i`$; $`a_i=0`$ whenever $`k(i)\ne k(r)`$; and $`j(g)(a_i)=a_i`$ for all $`i`$ and all $`g\in E`$.

Proof. Since $`\det P=0`$, $`K\ne0`$. Choose $`v\in K\setminus\{0\}`$ whose support $`S=\{i:v_i\ne0\}`$ has the smallest possible cardinality. Choose $`r\in S`$ with $`|v_r|_p`$ maximal, and replace $`v`$ by $`v_r^{-1}v`$. This vector lies in $`K`$ and has the same support, with $`v_r=1`$ and $`|v_i|_p\le1`$ for all $`i`$.

Let $`g\in E`$ and $`\sigma=j(g)`$. By Claim 6, the vector $`w=v^\sigma-\chi(\sigma)^{-k(r)}v`$ lies in $`K`$. Its $`r`$-th coordinate is $`\chi(\sigma)^{-k(r)}(\sigma(1)-1)=0`$. For $`i\notin S`$ its $`i`$-th coordinate is $`\chi(\sigma)^{-k(i)}\sigma(0)-0=0`$. So the support of $`w`$ is strictly contained in $`S`$, and by minimality $`w=0`$. Multiplying the $`i`$-th coordinate by $`\chi(\sigma)^{k(i)}`$ gives the relation $`(*)`$:

```math
\sigma(v_i)=\chi(\sigma)^{k(i)-k(r)}\,v_i\qquad\text{for all }i\in\iota,\ \text{all }\sigma\in j(E).
```

Next we find an open subgroup inside $`j(E)`$. Since $`E\in\mathcal F`$ and every member of $`\mathcal F`$ lies in $`\mathcal N_\Gamma=j^{-1}(\mathcal N_{G_p}(1))`$, there is a neighbourhood $`V`$ of $`1`$ in $`G_p`$ with $`j^{-1}(V)\subseteq E`$. The image $`j(\Gamma)`$ is an open subgroup of $`G_p`$ ([groups](../definitions/grh_over_gp.md) over $`G_p`$), so $`V\cap j(\Gamma)`$ is a neighbourhood of $`1`$. By [infinite Galois theory](../library/neukirch_algebraic_number_theory/assets/lib_infinite_galois_theory.md), the subgroups $`\mathrm{Gal}(L/M)`$ with $`M/\mathbb Q_p`$ finite form a basis of neighbourhoods of $`1`$. So there is a finite extension $`M/\mathbb Q_p`$ inside $`L`$ with $`H=\mathrm{Gal}(L/M)\subseteq V\cap j(\Gamma)`$. Every $`\sigma\in H`$ has the form $`\sigma=j(g)`$ with $`j(g)\in V`$, hence $`g\in E`$. So $`(*)`$ holds for all $`\sigma\in H=G_M`$.

Now apply [Tate's theorem](../library/tate_p_divisible_groups/assets/lib_tate_cp_galois_invariants.md) to the finite extension $`M`$ of $`\mathbb Q_p`$. Here $`L`$ is an algebraic closure of $`M`$, its completion is $`C`$, and the cyclotomic character of $`G_M`$ is the restriction of $`\chi`$.
- If $`k(i)\ne k(r)`$, then $`(*)`$ says $`\chi(\sigma)^{k(r)-k(i)}\sigma(v_i)=v_i`$ for all $`\sigma\in G_M`$. So $`v_i\in C(k(r)-k(i))^{G_M}=0`$.
- If $`k(i)=k(r)`$, then $`(*)`$ says $`\sigma(v_i)=v_i`$ for $`\sigma\in G_M`$. So $`v_i\in C^{G_M}=M\subseteq L`$.

Hence $`v`$ is the image of a unique $`a\in L^\iota`$, by injectivity of $`L\to C`$. Its coordinates satisfy $`a_r=1`$, $`|a_i|_p=|v_i|_p\le1`$, and $`a_i=0`$ when $`k(i)\ne k(r)`$. Finally let $`g\in E`$ and $`\sigma=j(g)`$. If $`k(i)\ne k(r)`$, then $`\sigma(a_i)=0=a_i`$. If $`k(i)=k(r)`$, then $`(*)`$ gives $`\sigma(v_i)=v_i`$. Since $`L\to C`$ is equivariant and injective, $`\sigma(a_i)=a_i`$.

**Claim 8 (descent).** If $`\det P=0`$, there is an admissible triple $`(Y',W',k')`$ with $`v_t(\det W')=v_t(\det W)-1`$.

Proof. Take $`a`$ and $`r`$ from Claim 7. Let $`E_a\in\mathrm{Mat}_\iota(L)`$ be the identity matrix with its $`r`$-th column replaced by $`a`$. Subtracting $`a_i`$ times column $`i`$ (which is the $`i`$-th unit vector) from column $`r`$, for each $`i\ne r`$, turns $`E_a`$ into the identity matrix with $`(r,r)`$ entry $`a_r=1`$. So $`\det E_a=1`$.

*The new $`Y`$.* Put $`Y'=YE_a`$. Then $`\det Y'=1`$. Each entry of $`Y'`$ is a sum of products of elements of $`\mathcal O`$, so it lies in $`\mathcal O`$ by the ultrametric inequality. For $`g\in E`$ we have $`j(g)(Y')=j(g)(Y)\,j(g)(E_a)=YE_a=Y'`$. Here $`j(g)(Y)=Y`$ because $`g\in E_Y`$, and $`E_a`$ is fixed because its entries are $`0`$, $`1`$ or some $`a_i`$ (Claim 7).

*The new $`W`$.* View $`a`$ in $`R^\iota`$ via $`L\subset R`$. For each $`m`$, $`\theta((Wa)_m)=\sum_iP_{mi}a_i=(Pv)_m=0`$, using (F2). So by (F1) every entry of $`Wa`$ lies in $`\ker\theta=tR`$. Write $`Wa=tc`$ with $`c\in R^\iota`$. Let $`W'`$ be $`W`$ with its $`r`$-th column replaced by $`c`$. Let $`D_r=\mathrm{diag}(t^{e_r(i)})`$. The columns of $`WE_a`$ are the columns of $`W`$ in positions $`\ne r`$, and $`Wa=tc`$ in position $`r`$. Hence $`WE_a=W'D_r`$ in $`\mathrm{Mat}_\iota(R)`$. Taking determinants gives $`\det W=\det W\cdot\det E_a=\det W'\cdot t`$. Since $`\det W\ne0`$, also $`\det W'\ne0`$, and $`v_t(\det W')=v_t(\det W)-1`$.

*$`E_a`$ commutes with $`D(k)`$.* We have $`(E_aD(k))_{m\ell}=(E_a)_{m\ell}t^{k(\ell)}`$ and $`(D(k)E_a)_{m\ell}=t^{k(m)}(E_a)_{m\ell}`$. If $`(E_a)_{m\ell}\ne0`$, then either $`\ell\ne r`$ and $`m=\ell`$, or $`\ell=r`$ and $`a_m\ne0`$. In the second case $`k(m)=k(r)`$ by Claim 7. In both cases $`k(m)=k(\ell)`$, so the two products agree.

*The relation.* In $`\mathrm{Mat}_\iota(B)`$, with $`E_a`$ mapped along $`L\subset R\subset B`$ (equal to $`L\subset B`$),

```math
UY'=(UY)E_a=WD(k)E_a=WE_aD(k)=W'D_rD(k)=W'D(k+e_r).
```

So $`(Y',W',k+e_r)`$ is admissible.

**Conclusion.** Claim 8 contradicts the minimality in Claim 2, so $`\det P\ne0`$. By Claim 4, $`W`$ is invertible in $`\mathrm{Mat}_\iota(R)`$, which is conclusion 1. The triple $`(Y,W,k)`$ chosen in Claim 2 is admissible, so $`Y\in\mathrm{SL}_\iota(L)`$ satisfies conclusion 2 ($`j(g)(Y)=Y`$ for $`\mathcal F`$-almost all $`g`$), conclusion 3 ($`UY=WD(k)`$) and conclusion 5 ($`|Y_{i\ell}|_p\le1`$). Conclusion 4 is Claim 3. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/HodgeFrame.lean#L327-L354)

```lean
/-- Hodge frame: let j have open image, F be coarser than the near-1 filter, U in GL(B_dR) with
N(g)·gU = U for F-almost all g, N(g) over Q̄_p. Then UY = W·diag(t^k_i), again invariant,
with W in GL(B_dR^+) and Y in SL(Z̄_p) fixed for F-almost all g. -/
lemma exists_hodge_frame Γ [Group Γ] [OverGp Γ p] {F} (hF : nearOne Γ ≤ F) {U} {N : Γ → Matrix ι ι
  A} (hU : IsUnit U) (h : ∀ᶠ g in F, (N g).map ((↑) : A → BdR) * U.map (toGp g • ·) = U) : ∃ Y :
  SpecialLinearGroup ι _, ∃ W k, IsUnit W ∧ (∀ᶠ g in F, Y.1.map (toGp g) = Y) ∧ U * Y.1.map (↑) =
  hodgeMatrix W k ∧ (∀ᶠ g in F, (N g).map (↑) * toGp g • hodgeMatrix W k = hodgeMatrix W k) ∧
  ∀ i l, ‖Y i l‖ ≤ 1 := by
```

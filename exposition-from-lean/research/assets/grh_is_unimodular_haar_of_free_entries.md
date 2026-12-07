---
type: lemma
title: "A subgroup of the Bessel unipotent group parametrized by free entries carries a unimodular Haar measure with a cutoff"
status: draft
source:
  kind: note
depends_on: [grh_measure_preserving_conj_bessel, grh_mem_unitri_group_of_mem_bessel_u, lib_haar_measure_uniqueness, lib_uniqueness_invariant_measures]
uses_definitions: [grh_shape_2, grh_shape_j1, grh_shape_n, grh_bessel_index, grh_fi_level, grh_floor_of, grh_bessel_u, grh_free_entries, grh_has_cutoff]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsUnimodularHaar.of_freeEntries"
  module: "Lib.DiscreteSeries.Bessel.RealMeasures"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/RealMeasures.lean"
  lines: "88-104"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a [shape](../definitions/grh_shape_2.md), $`n=\varrho+1`$ its [frame length](../definitions/grh_shape_n.md), $`I_{\mathrm{Bessel}}`$ the [Bessel index set](../definitions/grh_bessel_index.md) with indices $`e_a`$, the middle indices and $`e_a^*`$ ($`0\le a<\varrho`$), and $`G_1=U(J_{T_1})`$ the unitary group of the [Gram matrix](../definitions/grh_shape_j1.md) $`J_{T_1}`$, with the subspace topology from the matrix space. Let $`\mathrm{lev}`$ be the [level function](../definitions/grh_fi_level.md), $`\mathrm{fl}`$ the [floor function](../definitions/grh_floor_of.md), $`\mathsf U\le G_1`$ the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md), and $`\mathsf S=\{g\in G_1: g_{ij}=\delta_{ij}\text{ whenever }\mathrm{lev}(j)\le\mathrm{lev}(i)\text{ and }\max(\mathrm{fl}(j),\mathrm{lev}(j))< n\}`$ the Bessel subgroup.

Let $`S\le G_1`$ be a subgroup and $`P`$ a relation on $`I_{\mathrm{Bessel}}`$ such that $`u\in S`$ if and only if $`u_{ij}=\delta_{ij}`$ for all $`i,j`$ with $`P(i,j)`$. Let $`p`$ be a predicate on $`\{0,\dots,\varrho-1\}\times I_{\mathrm{Bessel}}`$ with

```math
p(a,i)\iff\neg P(e_a,i)\ \text{and}\ \mathrm{lev}(i)<2\varrho-a
```

for all $`a,i`$. Assume that $`\mathsf S`$ is contained in the normalizer of $`S`$ in $`G_1`$ and that $`S\le\mathsf U`$. Let $`\nu`$ be a measure on $`S`$ (with the Borel $`\sigma`$-algebra of its subspace topology), and let $`\mathrm{ent}_p`$ be the [free-entry map](../definitions/grh_free_entries.md) for $`p`$. Assume that $`u\mapsto\mathrm{ent}_p(u)`$ is injective on $`S`$ and is measure preserving from $`\nu`$ to Lebesgue measure on $`\mathbb C^{Q}\times\mathbb R^{\{0,\dots,\varrho-1\}}`$, where $`Q=\{(a,i):p(a,i)\}`$ and each complex factor carries planar Lebesgue measure. Then:

1. $`\nu`$ is a left Haar measure on the topological group $`S`$: it is invariant under left translations, finite on compact sets and positive on nonempty open sets;
2. $`\nu`$ is invariant under right translations and under inversion;
3. $`\nu`$ is $`\sigma`$-finite;
4. the action of $`S`$ on $`G_1`$ by left multiplication [admits a cutoff](../definitions/grh_has_cutoff.md) with respect to $`\nu`$.

## Proof

Write $`A=\{0,\dots,\varrho-1\}`$, $`V=\mathbb C^{Q}\times\mathbb R^{A}`$, $`\lambda`$ for Lebesgue measure on $`V`$ (as in the statement), and $`\mathrm{ent}=\mathrm{ent}_p`$. All $`\sigma`$-algebras are Borel. For $`g\in S`$ write $`L_g(u)=gu`$ and $`R_g(u)=ug`$ on $`S`$.

**Step 0 (topology).** Let $`M=\mathbb C^{I_{\mathrm{Bessel}}\times I_{\mathrm{Bessel}}}`$, a finite-dimensional real vector space. The matrix $`J=J_{T_1}`$ satisfies $`J^2=1`$, so it is invertible. If $`g^*Jg=J`$, then $`\det(g^*)\det(g)\det J=\det J\neq0`$, so $`g`$ is invertible. Hence $`G_1=\{g\in M:g^*Jg=J\}`$ is a closed subset of $`M`$. Multiplication on $`G_1`$ is polynomial in the entries, and inversion $`g\mapsto J^{-1}g^*J`$ is continuous. So $`G_1`$ is a Hausdorff, locally compact, $`\sigma`$-compact, second countable topological group, and it is Polish as a closed subset of $`M`$. The set $`S=\{u\in G_1:u_{ij}=\delta_{ij}\text{ for all }(i,j)\text{ with }P(i,j)\}`$ is an intersection of $`G_1`$ with zero sets of continuous entry functions. So $`S`$ is a closed subgroup of $`G_1`$ and has the same properties. Since these spaces are second countable, the Borel $`\sigma`$-algebra of $`S\times S`$ (resp. $`S\times G_1`$) is the product of the Borel $`\sigma`$-algebras. So multiplication $`S\times S\to S`$, the action $`S\times G_1\to G_1`$, $`(h,x)\mapsto hx`$, and inversion are measurable. The map $`\mathrm{ent}`$ is continuous and $`\mathbb R`$-linear ([free-entry map](../definitions/grh_free_entries.md)), so its restriction to $`S`$ is continuous.

**Step 1 (a bi-invariant Haar measure on $`S`$).** By the [existence of Haar measure](../library/deitmar_harmonic_analysis/assets/lib_haar_measure_uniqueness.md) there is a nonzero left-invariant Radon measure $`\mu_S`$ on $`S`$. It is finite on compact sets. It is also positive on nonempty open sets: if $`\mu_S(W)=0`$ for an open $`W\neq\varnothing`$, then finitely many left translates of $`W`$ cover any compact set, so all compact sets are null, and inner and outer regularity then give $`\mu_S=0`$. Since $`S`$ is $`\sigma`$-compact, $`\mu_S`$ is $`\sigma`$-finite.

We claim $`\mu_S`$ is right invariant. Let $`g\in S`$ and $`s=g^{-1}\in S`$. Since $`S\le\mathsf U`$, $`s\in\mathsf U`$. By [unipotent elements lie](grh_mem_unitri_group_of_mem_bessel_u.md) in $`Q_l`$ with $`l=n=\varrho+1`$, we get $`s\in Q_n`$. For $`l=n`$ the alternative "$`\varrho+1< l`$" in the definition of $`Q_l`$ is false, so $`Q_n`$ is exactly the Bessel subgroup $`\mathsf S`$ of the statement. (Directly: every entry constrained in $`\mathsf S`$ has $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$, so it is an identity entry of every element of $`\mathsf U`$.) The subgroup $`S`$ is cut out by the entry conditions $`P`$ and satisfies $`\mathsf S\le N_{G_1}(S)`$. So [Bessel conjugation preserves Haar measure](grh_measure_preserving_conj_bessel.md), applied with $`L=S`$ and the Haar measure $`\mu_S`$, shows that $`C_s(u)=sus^{-1}=g^{-1}ug`$ satisfies $`(C_s)_*\mu_S=\mu_S`$. Left invariance gives $`(L_g)_*\mu_S=\mu_S`$. Since $`L_g\circ C_s(u)=gg^{-1}ug=ug=R_g(u)`$,

```math
(R_g)_*\mu_S=(L_g)_*(C_s)_*\mu_S=\mu_S .
```

Thus $`\mu_S(Eg^{-1})=\mu_S(E)`$ for all Borel $`E\subseteq S`$ and all $`g\in S`$.

**Step 2 ($`\nu`$ is $`\sigma`$-finite and right invariant).** *$`\sigma`$-finiteness.* Write $`V=\bigcup_kB_k`$ with $`\lambda(B_k)<\infty`$. Then $`S=\bigcup_k\mathrm{ent}|_S^{-1}(B_k)`$ and $`\nu(\mathrm{ent}|_S^{-1}(B_k))=\lambda(B_k)<\infty`$, by the hypothesis that $`\mathrm{ent}|_S`$ carries $`\nu`$ to $`\lambda`$. This proves item 3.

*Pushforward along $`\mathrm{ent}`$ is injective.* The map $`\mathrm{ent}|_S\colon S\to V`$ is continuous and, by hypothesis, injective, and $`S`$ and $`V`$ are Polish. By the Lusin–Souslin theorem (Kechris, *Classical Descriptive Set Theory*, Theorem 15.1), $`\mathrm{ent}(E)`$ is Borel for every Borel $`E\subseteq S`$. By injectivity, $`\mathrm{ent}|_S^{-1}(\mathrm{ent}(E))=E`$. Hence every measure $`\nu'`$ on $`S`$ satisfies $`\nu'(E)=(\mathrm{ent}|_S)_*\nu'(\mathrm{ent}(E))`$, so two measures on $`S`$ with the same pushforward under $`\mathrm{ent}|_S`$ are equal.

*Claim A (right translation by an element of $`\mathsf U`$ acts on free entries by a measure-preserving map).* Let $`g\in\mathsf U`$. Then there is a measurable map $`T\colon V\to V`$ with $`T_*\lambda=\lambda`$ and $`\mathrm{ent}(ug)=T(\mathrm{ent}(u))`$ for every $`u\in S`$.

*Proof of Claim A.* Put $`D=g-1`$. Since $`g\in\mathsf U`$, $`g_{kj}=\delta_{kj}`$ whenever $`\mathrm{lev}(k)\ge\mathrm{lev}(j)`$, so $`D_{kj}=0`$ whenever $`\mathrm{lev}(k)\ge\mathrm{lev}(j)`$.

(i) *A vanishing pattern.* Let $`u\in S`$, $`v=u-1`$, $`a\in A`$, and let $`j\in I_{\mathrm{Bessel}}`$ with $`\mathrm{lev}(j)\le2\varrho-a`$. If $`v_{e_ak}D_{kj}\neq0`$ for some $`k`$, then $`p(a,k)`$. Indeed, $`D_{kj}\neq0`$ gives $`\mathrm{lev}(k)<\mathrm{lev}(j)\le2\varrho-a`$. Also $`v_{e_ak}\neq0`$ means $`u_{e_ak}\neq\delta_{e_ak}`$, so $`\neg P(e_a,k)`$ by the entry description of $`S`$. By the relation between $`p`$ and $`P`$, $`p(a,k)`$ holds. Since $`vg=v+vD`$, we get

```math
(vg)_{e_aj}=v_{e_aj}+\sum_{k:\,p(a,k)}D_{kj}\,v_{e_ak}.
```

(ii) *The map $`T`$.* Define $`F\colon V\to V`$ by $`F(w,t)=(Yw,\ t+\varphi(w))`$, where for $`(a,j)\in Q`$ and $`a\in A`$

```math
(Yw)_{(a,j)}=w_{(a,j)}+\sum_{k:\,(a,k)\in Q}D_{kj}\,w_{(a,k)},\qquad \varphi(w)_a=\mathrm{Im}\sum_{k:\,(a,k)\in Q}D_{k\,e_a^*}\,w_{(a,k)} .
```

$`F`$ is $`\mathbb R`$-linear and continuous. Let $`u\in S`$ and $`v=u-1`$, and write $`\mathrm{ent}(v)=(w,t)`$, so $`w_{(a,k)}=v_{e_ak}`$ and $`t_a=\mathrm{Im}v_{e_ae_a^*}`$. For $`(a,j)\in Q`$ we have $`\mathrm{lev}(j)<2\varrho-a`$, and $`\mathrm{lev}(e_a^*)=2\varrho-a`$. So (i) applies to both kinds of entries and gives $`(vg)_{e_aj}=(Yw)_{(a,j)}`$ and $`\mathrm{Im}(vg)_{e_ae_a^*}=t_a+\varphi(w)_a`$, that is, $`\mathrm{ent}(vg)=F(\mathrm{ent}(v))`$. Since $`ug=g+vg`$ and $`\mathrm{ent}`$ is $`\mathbb R`$-linear,

```math
\mathrm{ent}(ug)=\mathrm{ent}(g)+F\bigl(\mathrm{ent}(u)-\mathrm{ent}(1)\bigr).
```

Put $`T(x)=F(x-\mathrm{ent}(1))+\mathrm{ent}(g)`$. It is continuous, hence measurable, and $`\mathrm{ent}(ug)=T(\mathrm{ent}(u))`$ for $`u\in S`$.

(iii) *$`T_*\lambda=\lambda`$.* Translations of $`V`$ preserve $`\lambda`$, so it suffices to show $`F_*\lambda=\lambda`$. Write $`\lambda_Q`$ and $`\lambda_A`$ for Lebesgue measure on $`\mathbb C^Q`$ and $`\mathbb R^A`$, so $`\lambda=\lambda_Q\otimes\lambda_A`$. The map $`Y`$ is $`\mathbb C`$-linear on $`\mathbb C^Q`$. Its matrix entry $`Y_{(a,j),(b,k)}-\delta_{(a,j),(b,k)}`$ equals $`D_{kj}`$ if $`b=a`$ and $`0`$ otherwise, so it is nonzero only if $`\mathrm{lev}(k)<\mathrm{lev}(j)`$. Choose a total order on $`Q`$ in which $`(b,k)`$ precedes $`(a,j)`$ whenever $`\mathrm{lev}(k)<\mathrm{lev}(j)`$. Then $`Y`$ is lower unitriangular. With respect to the real basis $`\varepsilon_q,\ i\varepsilon_q`$ ($`q\in Q`$, in this order), the real matrix of $`Y`$ is block lower triangular with $`2\times2`$ identity diagonal blocks, so $`\det_{\mathbb R}Y=1`$. In particular $`Y`$ is invertible, and by the linear change of variables formula (Rudin, *Real and Complex Analysis*, 3rd ed., Theorem 2.20(e)), $`\lambda_Q(Y^{-1}(B))=\lambda_Q(B)`$ for Borel $`B`$, that is, $`Y_*\lambda_Q=\lambda_Q`$. Now let $`E\subseteq V`$ be Borel, with fibres $`E_w=\{t:(w,t)\in E\}`$. By Tonelli, translation invariance of $`\lambda_A`$ (with $`\varphi`$ continuous, so all functions below are measurable), and $`Y_*\lambda_Q=\lambda_Q`$,

```math
\lambda(F^{-1}(E))=\int\lambda_A\bigl(E_{Yw}-\varphi(w)\bigr)\,d\lambda_Q(w)=\int\lambda_A(E_{Yw})\,d\lambda_Q(w)=\int\lambda_A(E_{w'})\,d\lambda_Q(w')=\lambda(E).
```

So $`F_*\lambda=\lambda`$ and hence $`T_*\lambda=\lambda`$. This proves Claim A.

*Right invariance.* Let $`g\in S`$. Then $`g\in\mathsf U`$ because $`S\le\mathsf U`$. By Claim A there is a measure-preserving $`T\colon(V,\lambda)\to(V,\lambda)`$ with $`\mathrm{ent}(ug)=T(\mathrm{ent}(u))`$ for all $`u\in S`$, that is, $`\mathrm{ent}|_S\circ R_g=T\circ\mathrm{ent}|_S`$. Therefore

```math
(\mathrm{ent}|_S)_*\bigl((R_g)_*\nu\bigr)=(T\circ\mathrm{ent}|_S)_*\nu=T_*\lambda=\lambda=(\mathrm{ent}|_S)_*\nu,
```

and by injectivity of the pushforward, $`(R_g)_*\nu=\nu`$. So $`\nu(Eg^{-1})=\nu(E)`$ for all Borel $`E\subseteq S`$ and all $`g\in S`$.

**Step 3 ($`\nu`$ is a multiple of $`\mu_S`$).** Let $`E_0`$ be a compact neighbourhood of $`1`$ in $`S`$. By Step 1, $`0<\mu_S(E_0)<\infty`$. Now $`\nu`$ and $`\mu_S`$ are $`\sigma`$-finite and right invariant on $`S`$, where multiplication and inversion are measurable (Steps 0–2). The right-invariant form of the [uniqueness of invariant measures](../library/halmos_measure_theory/assets/lib_uniqueness_invariant_measures.md) gives

```math
\nu(E)=c\,\mu_S(E)\quad\text{for every Borel }E\subseteq S,\qquad c=\frac{\nu(E_0)}{\mu_S(E_0)}\in[0,\infty].
```

So $`\nu=c\,\mu_S`$ and $`\int f\,d\nu=c\int f\,d\mu_S`$ for measurable $`f\colon S\to[0,\infty]`$, with $`0\cdot\infty=0`$.

**Step 4 ($`0< c<\infty`$).** Let $`\varphi\colon V\to(0,1]`$, $`\varphi(z,t)=\exp\bigl(-\pi(\sum_{q\in Q}|z_q|^2+\sum_{a\in A}t_a^2)\bigr)`$. Planar Lebesgue measure on $`\mathbb C`$ is the product of Lebesgue measures in the real and imaginary parts. So by Tonelli, $`\int_V\varphi\,d\lambda`$ is a product of $`2|Q|+|A|`$ factors $`\int_{\mathbb R}e^{-\pi t^2}\,dt=1`$ (the Gaussian integral $`\int_{\mathbb R}e^{-bt^2}dt=\sqrt{\pi/b}`$ at $`b=\pi`$), and $`\int_V\varphi\,d\lambda=1`$. By the change of variables for image measures and Step 3,

```math
1=\int_V\varphi\,d\bigl((\mathrm{ent}|_S)_*\nu\bigr)=\int_S\varphi(\mathrm{ent}(u))\,d\nu(u)=c\int_S\varphi(\mathrm{ent}(u))\,d\mu_S(u).
```

If $`c=0`$ the right side is $`0`$. If $`c=\infty`$ it lies in $`\{0,\infty\}`$. Hence $`0< c<\infty`$.

**Step 5 (items 1–3).** By Steps 3 and 4, $`\nu=c\mu_S`$ with $`0< c<\infty`$. So $`\nu`$ is left invariant, finite on compact sets, and positive on nonempty open sets, because $`\mu_S`$ is (Step 1). This is item 1. Right invariance was shown in Step 2, and $`\sigma`$-finiteness (item 3) as well.

For inversion invariance, let $`\iota(u)=u^{-1}`$ and $`\check\nu=\iota_*\nu`$, so $`\check\nu(E)=\nu(E^{-1})`$. Since $`\iota`$ is a homeomorphism, $`\check\nu`$ is finite on compact sets, hence $`\sigma`$-finite ($`S`$ is $`\sigma`$-compact). It is left invariant: $`\check\nu(gE)=\nu(E^{-1}g^{-1})=\nu(E^{-1})=\check\nu(E)`$ by right invariance of $`\nu`$. Let $`K`$ be a compact neighbourhood of $`1`$ and $`E_1=K\cap K^{-1}`$, a symmetric compact neighbourhood of $`1`$, so $`0<\nu(E_1)<\infty`$. The left-invariant form of the [uniqueness of invariant measures](../library/halmos_measure_theory/assets/lib_uniqueness_invariant_measures.md), applied to $`\check\nu`$ and $`\nu`$ with $`E_0=E_1`$, gives

```math
\check\nu(E)=\frac{\check\nu(E_1)}{\nu(E_1)}\,\nu(E)=\frac{\nu(E_1^{-1})}{\nu(E_1)}\,\nu(E)=\nu(E)
```

for every Borel $`E`$. So $`\nu`$ is inversion invariant, which completes item 2.

**Step 6 (cutoff, item 4).** Since $`G_1`$ is $`\sigma`$-compact, choose compact sets $`K_0\subseteq K_1\subseteq\cdots`$ with $`\bigcup_kK_k=G_1`$. For $`x\in G_1`$ put

```math
m_k(x)=\nu\bigl(\{h\in S:hx\in K_k\}\bigr)=\int_S\mathbf 1_{K_k}(hx)\,d\nu(h).
```

(a) *Measurability.* $`(h,x)\mapsto\mathbf 1_{K_k}(hx)`$ is Borel on $`S\times G_1`$ (Step 0), and $`\nu`$ is $`\sigma`$-finite, so $`m_k`$ is Borel by Tonelli.

(b) *Finiteness.* $`\{h\in S:hx\in K_k\}=S\cap K_kx^{-1}`$ is a closed subset of the compact set $`K_kx^{-1}`$, hence compact in $`S`$. So $`m_k(x)<\infty`$ by item 1.

(c) *Positivity for large $`k`$.* The sets $`\{h:hx\in K_k\}`$ increase to $`S`$, so $`m_k(x)\uparrow\nu(S)>0`$, and some $`m_k(x)`$ is positive.

(d) *Invariance.* For $`s\in S`$, $`\{h:hsx\in K_k\}=\{h':h'x\in K_k\}s^{-1}`$, so $`m_k(sx)=m_k(x)`$ by right invariance of $`\nu`$.

Let $`k(x)=\min\{k:m_k(x)>0\}`$. The set $`\{k(x)=k\}=\{m_k>0\}\cap\bigcap_{j< k}\{m_j=0\}`$ is Borel, and $`k(sx)=k(x)`$ for $`s\in S`$ by (d). Define

```math
\beta(x)=\frac{\mathbf 1_{K_{k(x)}}(x)}{m_{k(x)}(x)}=\sum_{k\ge0}\mathbf 1_{\{k(\cdot)=k\}}(x)\,\mathbf 1_{K_k}(x)\,m_k(x)^{-1}\in[0,\infty),
```

a Borel function $`G_1\to[0,\infty]`$. Fix $`x`$ and put $`k=k(x)`$. For every $`h\in S`$, (d) gives $`k(hx)=k`$ and $`m_k(hx)=m_k(x)`$, so $`\beta(hx)=\mathbf 1_{K_k}(hx)/m_k(x)`$. The integrand is measurable, so the lower integral is the ordinary integral, and

```math
\int_S\beta(hx)\,d\nu(h)=\frac{1}{m_k(x)}\int_S\mathbf 1_{K_k}(hx)\,d\nu(h)=\frac{m_k(x)}{m_k(x)}=1,
```

using $`0< m_k(x)<\infty`$ from (b) and (c). Thus $`\beta`$ is a cutoff for the action of $`S`$ on $`G_1`$ by left multiplication, and the action [admits a cutoff](../definitions/grh_has_cutoff.md) with respect to $`\nu`$. $`\qquad\blacksquare`$

## Formalization

```lean
/-- Let S ≤ 𝖴 be defined by prescribing entries of the identity matrix and be normalised by the
Bessel subgroup. If the remaining free entries are injective on S and carry ν to Lebesgue
measure, ν is a σ-finite Haar measure, bi-invariant and inversion invariant. -/
lemma IsUnimodularHaar.of_freeEntries (hp : ∀ a i, p (a, i) ↔ ¬P (.inl a) i ∧ level i < 2 * 𝔰.ϱ - a)
    (n : besselS ≤ normalizer S.carrier) (l : S ≤ besselU) {ν : Measure S} (hi : Injective fun u :
  S ↦ freeEntries p u) (v : MeasurePreserving (freeEntries p ·.1) ν) : IsUnimodularHaar ν := by
```

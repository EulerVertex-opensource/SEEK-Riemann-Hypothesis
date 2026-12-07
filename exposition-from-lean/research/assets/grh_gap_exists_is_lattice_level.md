---
type: lemma
title: "Existence of a lattice level of prescribed modulus at an integral place"
status: draft
source:
  kind: note
depends_on: [grh_is_unimodular_lat_middle_gram, grh_gram_floor_basis, grh_form_flat_chart, grh_mem_floor_group, grh_measurable_set_floor_group, grh_mem_unitri_group_of_mem_floor_group, grh_bessel_s_le_normalizer_bessel_u, grh_mem_unitary_level_of_bessel_u_mul]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_integral_place_r, grh_shape_2, grh_shape_k, grh_lat_middle_gram, grh_split_gram, grh_level_2, grh_is_lattice_level, grh_middle_index, grh_bessel_index, grh_bessel_frame, grh_shape_top, grh_floor_of, grh_bessel_u, grh_is_adelic, grh_integral_place_int_units, grh_place_2, grh_hyperbolic_basis, grh_floor_basis, grh_flat_chart, grh_quadric_measure]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.exists_isLatticeLevel"
  module: "New.Filling.StandardLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/StandardLevel.lean"
  lines: "95-142"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with an involution and an [integral place](../definitions/grh_integral_place.md) structure, with [integer subring](../definitions/grh_integral_place_r.md) $`R`$. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a [shape](../definitions/grh_shape_2.md) with [number of indices](../definitions/grh_shape_k.md) $`k=|\kappa|`$, let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`g\in A^\times`$ and $`N\in A`$. Let $`T=T^{\mathrm{lat}}_{\mathfrak s}(N)`$ be the [lattice-basis middle Gram matrix](../definitions/grh_lat_middle_gram.md) and assume that its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit. Assume further that

```math
N\in R,\quad \overline N=N,\qquad g\in R,\quad \overline g=g,\qquad k=|\iota|+2m+1.
```

Then there is a [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$ that is a [lattice level](../definitions/grh_is_lattice_level.md) at the given [integral place](../definitions/grh_integral_place.md) and whose unit is $`g`$.

## Proof

**Step 0 (notation and standing facts).** Write $`K=\kappa\sqcup\{z\}`$ for the [middle index set](../definitions/grh_middle_index.md) and $`I=[\varrho]\sqcup K\sqcup[\varrho]`$ for the [Bessel index set](../definitions/grh_bessel_index.md), with $`[r]=\{0,\dots,r-1\}`$. Put $`T=T^{\mathrm{lat}}_{\mathfrak s}(N)`$, $`J=J_T`$, $`h(v,w)=v^*Jw`$ on $`A^I`$, and $`G=\{\gamma\in\mathrm{GL}_I(A):\gamma^*J\gamma=J\}`$. Let $`l=f_{\mathfrak s}(\varrho)`$ be the [Bessel frame](../definitions/grh_bessel_frame.md) index at the [top index](../definitions/grh_shape_top.md); it is the index of $`z`$. Let $`f\in A^I`$ be the coordinate vector at $`l`$. For a unit $`a`$ let $`\Gamma_J(a)=\{k\in G: k,k^{-1}\text{ have entries in }R,\ a^{-1}(k-1)\text{ has entries in }R\}`$, as in the definition of a [lattice level](../definitions/grh_is_lattice_level.md). For $`r\in\mathbb N`$ let $`H_r=\{\gamma\in G:\gamma_{ij}=\delta_{ij}\text{ whenever }\mathrm{fl}(j)< r\}`$ be the floor subgroup, with $`\mathrm{fl}`$ the [floor](../definitions/grh_floor_of.md); so $`\mathrm{fl}(i)<\varrho`$ exactly for the indices $`i`$ of the two outer blocks. Write $`n=\varrho+1`$, so $`H_n`$ is the Bessel middle subgroup of the [level](../definitions/grh_level_2.md) definition. Let $`\mathsf U`$ be the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md).

(a) *Facts on $`R`$.* By the [integral place](../definitions/grh_integral_place.md) structure, $`R`$ is [adelic](../definitions/grh_is_adelic.md). So $`R`$ is stable under the involution, open and compact, and there is $`d\in R`$ with $`\bar dd=-1`$. Moreover $`\mathrm{vol}_A(R)=1`$, $`\tau\in R`$ (hence $`\bar\tau\in R`$), and $`\mathrm{vol}_{A^-}(A^-\cap R)=1`$. Since $`A`$ is Hausdorff, the compact set $`R`$ is closed. For a finite set $`X`$ put $`R^X=\{v\in A^X: v_i\in R\ \forall i\}`$. It is open, compact (a finite product of compact sets), closed, contains $`0`$, and $`\mathrm{vol}(R^X)=\prod_{i\in X}\mathrm{vol}_A(R)=1`$ for the product volume. The set of units $`R^\times`$ of the [definition](../definitions/grh_integral_place_int_units.md) equals $`R\cap A^\times\cap\{a:a^{-1}_{\mathrm r}\in R\}`$. By the [place structure](../definitions/grh_place_2.md), $`A`$ is a Polish topological ring with its Borel $`\sigma`$-algebra. In the pair topology, $`u\mapsto(u,u^{-1})`$ identifies the units with $`C=\{(a,b)\in A\times A:ab=1\}`$, since $`A`$ is commutative. Multiplication is continuous and $`\{1\}`$ is closed, so $`C`$ is closed in $`A\times A`$ and hence Polish. The first projection $`p_1\colon C\to A`$ is continuous and injective by uniqueness of the inverse. By Lusin–Souslin its image $`A^\times`$ is Borel and $`p_1^{-1}\colon A^\times\to C`$ is Borel. Composing $`p_1^{-1}`$ with the second projection and extending by $`0`$ off $`A^\times`$ gives the Borel ring inverse $`a\mapsto a^{-1}_{\mathrm r}`$. Finally, $`R^\times=p_1(C\cap(R\times R))`$ is compact, since $`C\cap(R\times R)`$ is closed in the compact set $`R\times R`$. Thus $`R^\times`$ is Borel in $`A`$.

(b) *Unimodularity.* By [unimodularity of the middle Gram matrix](grh_is_unimodular_lat_middle_gram.md), applied with $`N\in R`$ and $`\bar N=N`$, we get $`T^*=T`$, and $`T`$ is invertible with $`T`$ and $`T^{-1}`$ having entries in $`R`$. Hence $`J`$ is Hermitian unimodular over $`R`$. Indeed, $`J^*=J`$ because $`T^*=T`$ and the outer blocks of $`J`$ are $`0/1`$ matrices, symmetric under the transpose. The block product of $`J_T=\begin{pmatrix}0&0&1\\0&T&0\\1&0&0\end{pmatrix}`$ with $`J_{T^{-1}}`$ is $`\mathrm{diag}(1,TT^{-1},1)=1`$, so $`J^{-1}=J_{T^{-1}}`$, and both have entries in $`R`$. Also $`\mathrm{mod}_A(\det T)=1`$. Indeed, $`\det T`$ is a unit, so by the [place structure](../definitions/grh_place_2.md) the map $`v\mapsto Tv`$ pushes $`\mathrm{vol}^K`$ forward to $`\mathrm{mod}_A(\det T)^{-1}\mathrm{vol}^K`$. Since $`T`$ and $`T^{-1}`$ have entries in $`R`$, $`\{v:Tv\in R^K\}=R^K`$. Evaluating both measures at the measurable set $`R^K`$ gives $`1=\mathrm{mod}_A(\det T)^{-1}`$, so $`\mathrm{mod}_A(\det T)=1`$.

(c) *Integral isometries.* If $`k\in G`$ has all entries in $`R`$, then $`k\in\Gamma_J(1)`$. Indeed, $`k^{-1}=J^{-1}k^*J`$ has entries in $`R`$ by (a) and (b), and $`1^{-1}(k-1)`$ has entries in $`R`$.

(d) *Topology.* $`G`$ carries the topology of $`\mathrm{GL}_I(A)`$, that is, of the pair $`(\gamma,\gamma^{-1})`$. On $`G`$ we have $`\gamma^{-1}=J^{-1}\gamma^*J`$, a continuous function of $`\gamma`$, because the involution is continuous. Moreover every $`M`$ with $`M^*JM=J`$ is invertible, because $`J`$ is. Hence $`\gamma\mapsto\gamma`$ identifies $`G`$ homeomorphically with the closed subset $`\{M:M^*JM=J\}`$ of $`\mathrm{Mat}_I(A)=A^{I\times I}`$. Since $`A`$ is locally compact and Polish, $`G`$ is a locally compact, second countable, Hausdorff topological group with its Borel $`\sigma`$-algebra. Each $`H_r`$ is cut out by the closed conditions $`\gamma_{ij}=\delta_{ij}`$ (compare the [entrywise criterion](grh_mem_floor_group.md)), so it is a closed subgroup, hence measurable ([measurability of floor subgroups](grh_measurable_set_floor_group.md)), and again a locally compact second countable group. For every unit $`a`$, $`\Gamma_J(a)`$ is open in $`G`$: it is the set where the entries of $`\gamma`$, of $`\gamma^{-1}`$, and of $`a^{-1}(\gamma-1)`$ lie in the open set $`R`$, and all three depend continuously on $`\gamma`$. Also $`\Gamma_J(1)`$ is compact: it equals $`\{\gamma\in G:\gamma,\gamma^{-1}\text{ have entries in }R\}`$, whose image in $`\mathrm{Mat}_I(A)`$ is the subset of the compact set $`R^{I\times I}`$ cut out by the closed conditions $`M^*JM=J`$ and $`J^{-1}M^*J\in R^{I\times I}`$. Finally, $`\Gamma_J(a)`$ is a subgroup (in particular closed under inverses): $`1\in\Gamma_J(a)`$, and for $`k,k'\in\Gamma_J(a)`$ the matrices $`kk'`$, $`(kk')^{-1}=k'^{-1}k^{-1}`$, $`a^{-1}(kk'-1)=k\,a^{-1}(k'-1)+a^{-1}(k-1)`$, and $`a^{-1}(k^{-1}-1)=-k^{-1}\,a^{-1}(k-1)`$ all have entries in $`R`$.

**Step 1 (the hyperbolic basis $`E`$).** Let $`S=[m]\sqcup\iota\sqcup[m]`$ and $`C=[2]\sqcup S`$. Since $`|S|=2m+|\iota|=k-1=|\kappa\setminus\{k_0\}|`$ by the hypothesis $`k=|\iota|+2m+1`$, choose a bijection $`\phi\colon S\to\kappa\setminus\{k_0\}`$. Then $`\pi\colon C\to K`$, $`\pi(0)=k_0`$, $`\pi(1)=z`$, $`\pi(s)=\phi(s)`$, is a bijection. Let $`\Pi\in\mathrm{Mat}_{K\times C}(A)`$ be the matrix whose column $`j`$ is the coordinate vector at $`\pi(j)`$. Define

```math
P=\begin{pmatrix}-1&-N\tau\\0&1\end{pmatrix},\qquad
B'=\begin{pmatrix}1&0&\tau\cdot1\\0&1&0\\d\cdot1&0&-\bar\tau d\cdot1\end{pmatrix}\ \ (\text{blocks }[m],\iota,[m]),\qquad
E=\Pi\begin{pmatrix}P&0\\0&B'\end{pmatrix}.
```

Row $`\pi(j)`$ of $`E`$ is row $`j`$ of $`\mathrm{diag}(P,B')`$.

*Gram identity.* $`E^*TE=\mathrm{diag}(P,B')^*\,(\Pi^*T\Pi)\,\mathrm{diag}(P,B')`$, and $`(\Pi^*T\Pi)_{ij}=T_{\pi(i)\pi(j)}`$. From the definition of the [lattice-basis middle Gram matrix](../definitions/grh_lat_middle_gram.md): $`T_{k_0k_0}=0`$, $`T_{k_0z}=T_{zk_0}=-1`$, $`T_{zz}=-N`$, $`T_{\phi(s)\phi(s')}=\delta_{ss'}`$, and $`T_{k_0\phi(s)}=T_{\phi(s)k_0}=T_{z\phi(s)}=T_{\phi(s)z}=0`$. So $`\Pi^*T\Pi=\mathrm{diag}(Q,1_S)`$ with $`Q=\begin{pmatrix}0&-1\\-1&-N\end{pmatrix}`$. Using $`\bar N=N`$ and $`\tau+\bar\tau=1`$,

```math
QP=\begin{pmatrix}0&-1\\1&N\tau-N\end{pmatrix},\qquad
P^*QP=\begin{pmatrix}-1&0\\-N\bar\tau&1\end{pmatrix}\begin{pmatrix}0&-1\\1&N\tau-N\end{pmatrix}=\begin{pmatrix}0&1\\1&N(\tau+\bar\tau)-N\end{pmatrix}=\begin{pmatrix}0&1\\1&0\end{pmatrix}.
```

The columns of $`B'`$ are $`a_j=e^{(1)}_j+d\,e^{(2)}_j`$ (first copy of $`[m]`$), $`e_i`$ ($`i\in\iota`$), and $`b_j=\tau e^{(1)}_j-\bar\tau d\,e^{(2)}_j`$ (second copy). Here $`e^{(1)}_j`$ and $`e^{(2)}_j`$ are the coordinate vectors at $`j`$ in the first and second copies of $`[m]`$ in $`S`$, and $`e_i`$ is the coordinate vector at $`i`$ in the middle summand. With the standard form on $`A^S`$ and $`\bar dd=-1`$:

```math
a_j^*a_{j'}=\delta_{jj'}(1+\bar dd)=0,\quad a_j^*b_{j'}=\delta_{jj'}(\tau-\bar\tau\bar dd)=\delta_{jj'}(\tau+\bar\tau)=\delta_{jj'},\quad b_j^*b_{j'}=\delta_{jj'}(\bar\tau\tau+\tau\bar\tau\bar dd)=0.
```

The $`e_i`$ are orthonormal and orthogonal to all $`a_j,b_j`$. So $`B'^*B'=\begin{pmatrix}0&0&1\\0&1&0\\1&0&0\end{pmatrix}`$, the Gram matrix pairing the two copies of $`[m]`$ with middle block $`1_\iota`$. Hence $`E^*TE`$ is the block sum of $`\begin{pmatrix}0&1\\1&0\end{pmatrix}`$ and that matrix. Together with $`k+1=|\iota|+2m+2`$ and $`\mathrm{mod}_A(\det T)=1`$ (Step 0(b)), $`E`$ is a [hyperbolic basis](../definitions/grh_hyperbolic_basis.md) in $`\mathrm{Hyp}(\iota,T,m)`$.

*Integrality.* All entries of $`E`$ are among $`0,\pm1,-N\tau,\tau,d,-\bar\tau d`$, which lie in $`R`$ by Step 0(a) and $`N\in R`$.

**Step 2 (the chart $`\varphi`$ and the isotropic vector).** Let $`B=B_{E,\varrho}`$ be the [floor basis matrix](../definitions/grh_floor_basis.md) of $`E`$ at the top. At $`b=\varrho`$ the set $`S_\varrho`$ is empty, so the pair index set is $`\mathcal Q=[m]`$, and every column of $`B`$ is $`j_*v`$ for a column $`v`$ of $`E`$. Thus $`B`$ vanishes on the outer rows, its middle rows are those of $`E`$ (columns relabelled), and its entries lie in $`R`$. Let $`T'=J_{\mathcal Q,1_\iota}`$ (Hermitian, entries $`0/1`$) and $`\beta_0=\delta J_{ll}`$, the skew parameter of the level's floor quadric; here $`J_{ll}=T_{zz}=-N`$ is self-adjoint and $`\delta`$ is the skew unit. Let $`\chi=\varphi_{T',\beta_0}`$ be the [flat chart](../definitions/grh_flat_chart.md) on $`Y=(A\times A^{\iota'})\times A^-`$, with $`\iota'=\mathcal Q\sqcup\iota\sqcup\mathcal Q`$, and put $`\varphi(p)=B\chi(p)\in A^I`$. The flat chart is measurable (ring operations, the continuous involution and the measurable ring inverse), and so is $`\varphi`$.

(i) *Outer coordinates vanish:* $`\varphi(p)_i=0`$ whenever $`\mathrm{fl}(i)<\varrho`$, because $`B`$ vanishes on the outer rows.

(ii) *The $`z`$-coordinate.* Row $`z=\pi(1)`$ of $`E`$ is row $`1`$ of $`\mathrm{diag}(P,B')`$, namely $`(0,1,0,\dots,0)`$. Hence, for $`p=((t,w),a)`$, $`\varphi(p)_l=\chi(p)_1=t`$.

(iii) *Quadric property.* If $`t`$ is a unit, then [the Gram matrix of the floor basis](grh_gram_floor_basis.md) gives $`B^*JB=\begin{pmatrix}0&1\\1&0\end{pmatrix}\oplus T'`$. Then [the form of the flat chart](grh_form_flat_chart.md) (with $`T'^*=T'`$) gives

```math
h(\varphi(p),\varphi(p))=\chi(p)^*(B^*JB)\chi(p)=\delta^{-1}\beta_0=J_{ll}=h(f,f).
```

(iv) *Isotropic vector.* Let $`x_0\in A^I`$ have entry $`-1`$ at the index of $`k_0`$ and $`0`$ elsewhere. Since $`J`$ has middle block $`T`$ and $`T_{k_0,\cdot}=(0\text{ on }\kappa,\ -1\text{ at }z)`$, we get $`(x_0^*J)_j=-J_{k_0j}=\delta_{jl}`$, so $`x_0^*J=f^{\mathsf T}`$, and $`(x_0)_l=0`$.

(v) *Integrality on the box.* Let $`Y_R=(R^\times\times R^{\iota'})\times(A^-\cap R)`$. For $`p=((t,w),a)\in Y_R`$ we have $`\bar t^{-1}=\overline{t^{-1}}\in R`$, and $`\delta^{-1}\beta_0=-N\in R`$. So $`\chi(p)_0=\bar t^{-1}\tau(-N-w^*T'w)+ta\in R`$, $`\chi(p)_1=t\in R`$, and the $`w`$-coordinates lie in $`R`$. Since $`B`$ has entries in $`R`$, $`\varphi(p)\in R^I`$.

**Step 3 (the Eichler map).** Put $`u=x_0`$; by (iv), $`u^*J=f^{\mathsf T}`$ and $`u_l=0`$. For $`e\in A^I`$ put $`\beta=e_l`$, let $`\beta^{-1}_{\mathrm r}`$ be the ring inverse ($`\beta^{-1}`$ if $`\beta`$ is a unit, $`0`$ otherwise), $`v=e-f`$, $`\varsigma=h(v,e)-\tau\bigl(h(e,e)-h(f,f)\bigr)`$, and

```math
M_e=1+\beta^{-1}_{\mathrm r}\Bigl((\beta u)\,\bigl(v^*J\bigr)-(v+\varsigma u)\,\bigl(u^*J\bigr)\Bigr),
```

where a column times a row is their outer product.

*Claim 3.1 (Eichler isometry).* For every $`e\in A^I`$: (1) $`M_e^*JM_e=J`$, so $`M_e`$ is invertible and defines $`g_e\in G`$; (2) if $`e_i=0`$ whenever $`\mathrm{fl}(i)<\varrho`$, then $`g_e\in H_\varrho`$; (3) if $`h(e,e)=h(f,f)`$ and $`\beta`$ is a unit, then $`g_ee=f`$, i.e. $`g_e^{-1}f=e`$.

*Proof of Claim 3.1.* $`A`$ is commutative. Write $`c=\beta^{-1}_{\mathrm r}`$, $`\lambda(x)=h(u,x)=u^*Jx=f^{\mathsf T}x=x_l`$, $`\alpha(x)=h(v,x)`$ and $`w=v+\varsigma u`$. Then $`M_ex=x+c\beta\,\alpha(x)\,u-c\,\lambda(x)\,w`$ for $`x\in A^I`$. Since $`J^*=J`$, $`h(y,x)=\overline{h(x,y)}`$; in particular $`h(x,u)=\overline{x_l}`$, $`h(u,u)=u_l=0`$, and $`h(e,e),h(f,f)`$ are self-adjoint.

If $`\beta`$ is not a unit, then $`c=0`$ and $`M_e=1`$, so (1) and (2) are trivial and (3) is vacuous. Assume now that $`\beta`$ is a unit, so $`c\beta=1`$ and $`M_ex=x+\alpha(x)u-c\lambda(x)w`$.

(1) We use $`h(u,v)=v_l=\beta-1`$, $`h(u,w)=\beta-1`$, $`h(x,w)=\overline{\alpha(x)}+\varsigma\overline{\lambda(x)}`$, $`h(w,y)=\alpha(y)+\bar\varsigma\lambda(y)`$, $`h(w,u)=\bar\beta-1`$, and $`h(w,w)=h(v,v)+\varsigma(\bar\beta-1)+\bar\varsigma(\beta-1)`$. Expanding $`h(M_ex,M_ey)`$ sesquilinearly and using $`h(u,u)=0`$ gives $`h(x,y)`$ plus three groups of terms:

- coefficient of $`\overline{\lambda(x)}\alpha(y)`$: $`1-\bar c-\bar c(\bar\beta-1)=1-\bar c\bar\beta=0`$;
- coefficient of $`\overline{\alpha(x)}\lambda(y)`$: $`1-c-c(\beta-1)=1-c\beta=0`$;
- coefficient of $`\overline{\lambda(x)}\lambda(y)`$: $`-c\varsigma-\bar c\bar\varsigma+\bar cc\bigl(h(v,v)+\varsigma(\bar\beta-1)+\bar\varsigma(\beta-1)\bigr)=\bar cc\bigl(h(v,v)-\varsigma-\bar\varsigma\bigr)`$, using $`\bar cc\varsigma\bar\beta=c\varsigma`$ and $`\bar cc\bar\varsigma\beta=\bar c\bar\varsigma`$.

With $`D=h(e,e)-h(f,f)`$ self-adjoint and $`\tau+\bar\tau=1`$, $`\varsigma+\bar\varsigma=h(v,e)+h(e,v)-D`$. Substituting $`e=v+f`$, $`h(v,e)+h(e,v)=2h(v,v)+h(v,f)+h(f,v)`$ and $`D=h(v,v)+h(v,f)+h(f,v)`$, so $`\varsigma+\bar\varsigma=h(v,v)`$ and the third coefficient vanishes too. Hence $`h(M_ex,M_ey)=h(x,y)`$ for all $`x,y`$, i.e. $`M_e^*JM_e=J`$. Then $`(J^{-1}M_e^*J)M_e=1`$, and a square matrix over a commutative ring with a left inverse is invertible, so $`M_e\in G`$.

(2) Let $`\mathrm{fl}(j)<\varrho`$, so $`j`$ lies in an outer block, and let $`f_j`$ be the coordinate vector at $`j`$. Column $`j`$ of $`M_e`$ is $`M_ef_j=f_j+c\beta\,\alpha(f_j)u-c\lambda(f_j)w`$. First, $`\lambda(f_j)=\delta_{jl}=0`$, because $`\mathrm{fl}(l)=\varrho`$ ([floor](../definitions/grh_floor_of.md) of the $`z`$-index). Second, $`\alpha(f_j)=\sum_i\bar v_iJ_{ij}`$. In the [split Gram matrix](../definitions/grh_split_gram.md) $`J`$ the only nonzero entry of column $`j`$ is at the partner $`j'`$ of $`j`$ in the other outer block, and $`\mathrm{fl}(j')<\varrho`$. So $`\alpha(f_j)=\bar v_{j'}=\bar e_{j'}-\bar f_{j'}=0`$, using the hypothesis and $`j'\ne l`$. Hence $`M_ef_j=f_j`$, i.e. $`(M_e)_{ij}=\delta_{ij}`$ whenever $`\mathrm{fl}(j)<\varrho`$, so $`g_e\in H_\varrho`$.

(3) With $`\lambda(e)=\beta`$ and $`c\beta=1`$: $`M_ee=e+h(v,e)u-(v+\varsigma u)=f+\bigl(h(v,e)-\varsigma\bigr)u=f+\tau\bigl(h(e,e)-h(f,f)\bigr)u=f`$. $`\square`$

For $`p\in Y`$ let $`\gamma_p=g_{\varphi(p)}\in G`$ be the element of Claim 3.1 for $`e=\varphi(p)`$, with matrix $`M_{\varphi(p)}`$.

(a) For every $`p`$, $`\gamma_p\in H_\varrho`$, by Claim 3.1(2) and (i).

(b) If $`t`$ is a unit, then $`\gamma_p^{-1}f=\varphi(p)`$, by Claim 3.1(3): here $`h(\varphi(p),\varphi(p))=h(f,f)`$ by (iii), and $`\varphi(p)_l=t`$ is a unit by (ii).

(c) *Measurability.* The entries of $`M_{\varphi(p)}`$ are polynomial in the coordinates of $`\varphi(p)`$, their conjugates, $`\tau`$, and $`\varphi(p)_l^{-1}{}_{\mathrm r}`$. So they are measurable in $`p`$. By Step 0(d), $`G\to\mathrm{Mat}_I(A)`$ is a closed, hence measurable, embedding, so $`p\mapsto\gamma_p`$ is measurable.

(d) *Integrality.* Let $`p\in Y_R`$ and $`e=\varphi(p)\in R^I`$ (by (v)), with $`e_l=t\in R^\times`$. Since $`u^*J=f^{\mathsf T}`$,

```math
M_e-1=u\,\bigl((e-f)^*J\bigr)-t^{-1}(e-f+\varsigma u)f^{\mathsf T},\qquad \varsigma=h(e-f,e)-\tau\bigl(h(e,e)-h(f,f)\bigr).
```

Here $`u`$, $`e-f`$, $`J`$ and $`\tau`$ have entries in $`R`$, $`R`$ is stable under the involution, and $`t^{-1}\in R`$. Hence $`\varsigma\in R`$ and $`M_e-1`$ has entries in $`R`$, so $`\gamma_p`$ has entries in $`R`$. By Step 0(c), $`\gamma_p\in\Gamma_J(1)`$.

**Step 4 (the measure $`\theta`$).** Let $`\mu=(\mathrm{vol}_A\otimes\mathrm{vol}_{A^{\iota'}})\otimes\mathrm{vol}_{A^-}`$ on $`Y`$, and $`\theta=(p\mapsto\gamma_p)_*\mu`$. Haar measures on the locally compact second countable groups $`A`$, $`A^{\iota'}`$, $`A^-`$ are $`\sigma`$-finite, so $`\mu`$ is $`\sigma`$-finite and $`\theta`$ is s-finite.

- $`\theta`$-a.e. $`\gamma`$ lies in $`H_\varrho`$: $`H_\varrho`$ is measurable and $`\gamma_p\in H_\varrho`$ for every $`p`$ (Step 3(a)).
- The pushforward of $`\theta`$ by $`\gamma\mapsto\gamma^{-1}f`$ (continuous on $`G`$) is $`(p\mapsto\gamma_p^{-1}f)_*\mu`$. The set of $`p`$ with $`t`$ a nonunit is the preimage of a $`\mathrm{vol}_A`$-null set (the units have full measure, by the place structure) under the first coordinate, so it is $`\mu`$-null. By Step 3(b), $`\gamma_p^{-1}f=\varphi(p)`$ for $`\mu`$-a.e. $`p`$. Hence the pushforward equals $`\varphi_*\mu=(v\mapsto Bv)_*\bigl(\chi_*\mu\bigr)=(v\mapsto Bv)_*\delta_{T',\beta_0}`$, which is the floor quadric measure $`\mathsf q_\varrho`$ of the level definition: the pushforward by $`B=B_{E,\varrho}`$ of the [quadric measure](../definitions/grh_quadric_measure.md) with Gram matrix $`T'`$ and skew parameter $`\delta J_{ll}`$.
- *Mass of the box:* Since $`\Gamma_J(1)`$ is open (Step 0(d)), hence Borel, and $`p\mapsto\gamma_p`$ is measurable (Step 3(c)), we have $`\theta(\Gamma_J(1))=\mu(\{p:\gamma_p\in\Gamma_J(1)\})\ge\mu(Y_R)`$ by Step 3(d) and monotonicity. Since $`R^\times`$, $`R^{\iota'}`$ and $`A^-\cap R`$ are measurable, Step 0(a) gives $`\mu(Y_R)=\mathrm{vol}_A(R^\times)\cdot\mathrm{vol}(R^{\iota'})\cdot\mathrm{vol}_{A^-}(A^-\cap R)=\mathrm{vol}_A(R^\times)`$. Hence $`\mathrm{vol}_A(R^\times)\le\theta(\Gamma_J(1))`$.

**Step 5 (the measure $`\mu_H`$).** Let $`\iota_H\colon H_n\to G`$ be the inclusion; since $`H_n`$ is closed (Step 0(d)), it is a closed topological (hence Borel measurable) embedding. Put $`K_0=\iota_H^{-1}(\Gamma_J(1)^{-1})=\iota_H^{-1}(\Gamma_J(1))`$. It is compact, as the preimage of the compact set $`\Gamma_J(1)`$ under a closed embedding, and it is an open neighbourhood of $`1`$ in $`H_n`$ by Step 0(d), so it has nonempty interior. Let $`\nu_0`$ be the left Haar measure on the locally compact Hausdorff group $`H_n`$ normalized by $`\nu_0(K_0)=1`$ (which exists and is unique because any left Haar measure gives $`K_0`$ positive finite mass). Define the Borel measure $`\nu`$ on $`H_n`$ by $`\nu(E)=\nu_0(E^{-1})`$ for Borel $`E\subseteq H_n`$ (the pushforward of $`\nu_0`$ by the homeomorphism $`\eta\mapsto\eta^{-1}`$); then $`\nu`$ is right-invariant. Set $`\mu_H=(\iota_H)_*\nu`$. Since $`H_n`$ is locally compact and second countable (Step 0(d)), it is $`\sigma`$-compact, so $`\nu_0`$ and $`\nu`$ are $`\sigma`$-finite and $`\mu_H`$ is s-finite. By definition of the pushforward, $`\mu_H(E)=\nu(\iota_H^{-1}(E))`$ for every Borel subset $`E\subseteq G`$.

- Since $`\Gamma_J(1)`$ is open (Step 0(d)), hence Borel, $`\mu_H(\Gamma_J(1))=\nu(K_0)=\nu_0(K_0^{-1})=\nu_0(K_0)=1`$, using $`K_0^{-1}=K_0`$ because $`\Gamma_J(1)`$ is a subgroup. In particular $`\mu_H\ne0`$.
- Since $`H_n`$ is closed (Step 0(d)), $`G\setminus H_n`$ is open (hence Borel) and $`\mu_H(G\setminus H_n)=\nu(\iota_H^{-1}(G\setminus H_n))=\nu(\varnothing)=0`$; thus $`\mu_H`$-a.e. element lies in $`H_n`$.
- For $`s\in H_n`$, multiplicative convolution with a Dirac mass is a right translate: $`\mu_H*\delta_s=(\gamma\mapsto\gamma s)_*\mu_H`$. Since $`\iota_H(\eta s)=\iota_H(\eta)s`$, this equals $`(\iota_H)_*\bigl((\eta\mapsto\eta s)_*\nu\bigr)=(\iota_H)_*\nu=\mu_H`$ by right invariance of $`\nu`$.
- Let $`y\in G`$ and $`X=\{\eta\in G:\exists u\in\mathsf U,\ u(\eta y)\in\Gamma_J(1)\}`$, and $`X'=\iota_H^{-1}(X)`$. Writing $`X=\bigcup_{u\in\mathsf U}\{\eta\in G:u\eta y\in\Gamma_J(1)\}`$, each set in the union is open in $`G`$ because $`\eta\mapsto u\eta y`$ is continuous on the topological group $`G`$ and $`\Gamma_J(1)`$ is open by Step 0(d). Hence $`X`$ is open (and therefore Borel) in $`G`$, so $`X'=\iota_H^{-1}(X)`$ is open (and Borel) in $`H_n`$ and $`\mu_H(X)=\nu(X')`$. Now let $`\xi,\kappa'\in X'`$, with $`u_1\xi y\in\Gamma_J(1)`$ and $`u_2\kappa'y\in\Gamma_J(1)`$, where $`u_1,u_2\in\mathsf U`$. Put $`\varepsilon=\kappa'\xi^{-1}\in H_n`$. By [floor groups are unitriangular](grh_mem_unitri_group_of_mem_floor_group.md) (with $`l=n`$), $`\varepsilon\in Q_n`$, the Bessel subgroup $`\mathsf S`$. By [the normalizer lemma](grh_bessel_s_le_normalizer_bessel_u.md), $`\varepsilon u_1^{-1}\varepsilon^{-1}\in\mathsf U`$, so $`u'=u_2\varepsilon u_1^{-1}\varepsilon^{-1}\in\mathsf U`$. Then $`u'\varepsilon=u_2\kappa'\xi^{-1}u_1^{-1}=(u_2\kappa'y)(u_1\xi y)^{-1}\in\Gamma_J(1)`$. So [descent of level membership](grh_mem_unitary_level_of_bessel_u_mul.md), with subring $`R`$ and unit $`1`$, gives $`\varepsilon\in\Gamma_J(1)`$, i.e. $`\kappa'\xi^{-1}\in K_0`$. Hence, if $`X'\ne\varnothing`$, fixing $`\xi\in X'`$ gives $`X'\subseteq K_0\xi`$. Since $`K_0\xi`$ is compact (hence Borel) in $`H_n`$, monotonicity and right invariance of $`\nu`$ give $`\mu_H(X)=\nu(X')\le\nu(K_0\xi)=\nu(K_0)=1`$. If $`X'=\varnothing`$, then $`\mu_H(X)=\nu(\varnothing)=0\le1`$.

**Step 6 (the level).** Take the hyperbolic basis $`E`$ (Step 1), the measures $`\theta`$ (Step 4) and $`\mu_H`$ (Step 5), the unit $`g`$ (self-conjugate by hypothesis), the ball $`\mathcal B=R^I`$, the box $`B_{\mathrm{box}}=\Gamma_J(1)`$, and the positions $`C_{\mathrm{pos}}=\{y^{-1}uy:y\in G,\ u\in\mathsf U\}\,\Gamma_J(g)`$. The level axioms hold.

- $`\theta,\mu_H`$ are s-finite and $`\mu_H\ne0`$ (Steps 4 and 5).
- The $`\theta`$ conditions hold by Step 4, and the three $`\mu_H`$ conditions by Step 5.
- $`R^I`$ is open, contains $`0`$, and has compact closure $`R^I`$ (Step 0(a)).
- $`\Gamma_J(1)`$ is compact (Step 0(d)).
- $`C_{\mathrm{pos}}`$ is the union of the left translates $`c\,\Gamma_J(g)`$ of the open set $`\Gamma_J(g)`$, with the translating element ranging over the conjugates in the definition of the positions. It is therefore open, hence measurable.

This defines $`F\in\mathcal L(\iota,T,m)`$ with unit $`g`$.

**Step 7 ($`F`$ is a lattice level).** Integrality: $`J`$ is Hermitian unimodular (Step 0(b)), $`E`$ has entries in $`R`$ (Step 1), and $`g\in R`$ with $`\bar g=g`$ (hypothesis). Box, ball and positions: $`\mathrm{vol}_A(R^\times)\le\theta(B_{\mathrm{box}})`$ (Step 4), $`B_{\mathrm{box}}=\Gamma_J(1)`$, $`\mu_H(B_{\mathrm{box}})=1`$ (Step 5), $`\mathcal B=R^I`$, and $`C_{\mathrm{pos}}=\{y^{-1}uy\}\,\Gamma_J(g)`$, the last four by construction. Isotropic vector: $`v=x_0`$ satisfies $`v^*J=f^{\mathsf T}`$ and $`v_l=0`$ (Step 2(iv)). Hence $`F`$ is a lattice level at the given [integral place](../definitions/grh_integral_place.md), and its unit is $`g`$. $`\square`$

## Formalization

```lean
lemma IntegralPlace.exists_isLatticeLevel {N} [IsHermUnit (latMiddleGram 𝔰 N).splitGram] (hN :
  N ∈ R ∧ star N = N) (hg : g.1 ∈ R ∧ star g.1 = g) (hm : 𝔰.k = card ι + 2 * m + 1) : ∃ F :
  Level ι (latMiddleGram 𝔰 N) m, P.IsLatticeLevel F ∧ F.g = g :=
```

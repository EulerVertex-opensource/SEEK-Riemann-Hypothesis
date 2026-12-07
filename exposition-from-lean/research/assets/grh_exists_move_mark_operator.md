---
type: lemma
title: "Moving mark operators into the lift datum of one stage"
status: draft
source:
  kind: note
depends_on: [grh_exists_hecke_transfer, grh_mem_raises, grh_max_compact_at_le_column_level, grh_smul_mem_raises, grh_kernel_omega_omega, grh_hecke_gl_eq_sum]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_twist, grh_is_good_datum, grh_is_marked, grh_data_lift_kernel, grh_translate_datum, grh_data_translations, grh_chain_2, grh_kernel_lift, grh_raises, grh_column, grh_data_x, grh_hecke_split, grh_ceil_log_m, grh_tops, grh_data_a, grh_data_phi, grh_data_kappa, grh_data_n, grh_boxes, grh_data_f, grh_data_place_of_int, lib_unitary_group_hermitian_adelic, lib_spherical_hecke_operators_gln, grh_alg_form, grh_last_entry, grh_column_level, grh_supported_on]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.IsGoodDatum.exists_move_markOperator"
  module: "New.Columns.LocalStatement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/LocalStatement.lean"
  lines: "148-180"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) with prime $`d`$ and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, with $`m`$ theta lifts, CM field $`E`$, group $`\Phi`$ of [infinite places](../definitions/grh_data_phi.md) of $`E`$ and [basis index sets](../definitions/grh_data_x.md) $`X_i`$. Let $`p`$ be a prime number and fix a $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$. Write $`\mathcal O_{\iota_p}`$ for its [valuation subring](../definitions/grh_emb_val_ring.md) of $`\mathbb C`$. Let $`\vartheta`$ be a [twist](../definitions/grh_data_twist.md) for $`D`$ with support $`Q`$, and assume that $`p`$ is coprime to $`\prod_{w\in Q}q_w`$, where $`q_w`$ is the absolute norm of $`w`$. Let $`\Psi`$ be a [good datum](../definitions/grh_is_good_datum.md) for $`\vartheta`$. Let $`\Lambda`$ be a finite set of finite places of $`E`$ that is [marked](../definitions/grh_is_marked.md) for $`D`$ at $`p`$; in particular $`\overline{\mathfrak l}\notin\Lambda`$ for every $`\mathfrak l\in\Lambda`$, so every $`\mathfrak l\in\Lambda`$ is split.

For $`i\in\mathbb N`$ write $`G_i=G_f(E,X_i)`$ for the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) on $`X_i`$ and $`K_f(E,X_i)\le G_i`$ for the stabilizer of the standard integral lattice, that is, the elements of $`G_i`$ lying in $`\mathrm{GL}_{X_i}(\widehat{\mathcal O}_E)`$. Let $`k_i=\mathcal K^X_{\vartheta,i}`$ be the [lift kernel](../definitions/grh_data_lift_kernel.md) from stage $`i`$ to stage $`i+1`$, with datum space $`S_i`$, representation $`\omega_i`$ of $`G_i\times G_{i+1}`$ on $`S_i`$, and theta lift $`\Theta_{k_i}`$ ([theta lift of a kernel](../definitions/grh_kernel_lift.md)). For a [translation family](../definitions/grh_data_translations.md) $`x`$ let $`v_{x,i}=x\cdot\Upsilon_i\in S_i`$ be the [finite Heisenberg translate of the normalized vacuum](../definitions/grh_translate_datum.md), and let $`C_{x,i}`$ be the [chain](../definitions/grh_chain_2.md) of the first $`i`$ theta lifts with the kernels $`k_0,k_1,\ldots`$ and the data $`v_{x,0},v_{x,1},\ldots`$, so that $`C_{x,0}=\mathrm{id}`$ and $`C_{x,i+1}=\Theta_{k_i}(v_{x,i})\circ C_{x,i}`$.

For $`\mathfrak l\in\Lambda`$ let $`A_{\mathfrak l}=a\cdot\#\{\tau\in\mathrm{Tops}:\mathfrak P_\tau=\mathfrak l\}`$ be the mark exponent, where $`a`$ is the [rounded weight scale](../definitions/grh_data_a.md), $`\mathrm{Tops}`$ the set of [tops](../definitions/grh_tops.md) and $`\mathfrak P_\tau`$ the prime of $`E`$ above $`p`$ induced by $`\iota_p\circ\Phi_\tau`$. Let $`T_{\mathfrak l}=p^{A_{\mathfrak l}}\,T_{\mathfrak l,r_p}`$ be the mark operator of $`\mathfrak l`$, the $`\mathcal O_{\iota_p}`$-linear endomorphism of the [column space](../definitions/grh_column.md) $`\mathcal C_D`$ given by $`p^{A_{\mathfrak l}}`$ times the [Hecke operator at the split place](../definitions/grh_hecke_split.md) $`\mathfrak l`$ of index $`r_p`$ restricted to $`\mathcal C_D`$, where $`r_p`$ is the [ceiling logarithm](../definitions/grh_ceil_log_m.md) of $`m`$ to base $`p`$. Put $`\delta_p=r_p\,f\,(n_m+r_p)\in\mathbb N`$, where $`f`$ is the [number of infinite places](../definitions/grh_data_f.md) of $`E`$ and $`n_i`$ the [rank at stage](../definitions/grh_data_n.md) $`i`$.

Define the lift loss $`\lambda_j`$ for $`j\in\mathbb N`$ as follows. Put $`\mathrm{ev}=\{\sigma\in\Phi:\mathfrak P_\sigma\in\Lambda\}`$, let $`\kappa_\sigma(h)`$ be the [number of columns](../definitions/grh_data_kappa.md) of height $`h`$ at $`\sigma`$, and

```math
r_j(\sigma)=\sum_{\substack{h< n_{j+1}\\ h\ne1}}\kappa_\sigma(h).
```

Let

```math
J_{p,j}(\mathrm{ev})=\Bigl(\frac1{p-1}-w_{\mathrm{ns}}(p)\Bigr)N+\frac{\chi_K(p)-1}{2}\sum_{\substack{e\le\lfloor\log_pN\rfloor\\ e\text{ odd or }p=d}}\ \sum_{\sigma\in\Phi}c_e\bigl(\sigma,\sigma_{-(p^e)}\sigma\bigr)-f\,n_{j+1}^3\bigl(\lfloor\log_pN\rfloor+1\bigr),
```

where $`N=|\kappa|_{< n_{j+1}}`$ is the [number of boxes](../definitions/grh_boxes.md) in the columns of height below $`n_{j+1}`$, $`\lfloor\log_pN\rfloor`$ is the natural-number logarithm, $`\chi_K(p)=(p/d)`$ is the Legendre symbol, $`w_{\mathrm{ns}}(p)=\frac{(1+\chi_K(p)^2)/2}{N_K(p)-1}`$ with $`N_K(p)=p^2`$ if $`\chi_K(p)=-1`$ and $`N_K(p)=p`$ otherwise, $`\sigma_{-(p^e)}`$ is the [place attached to the integer](../definitions/grh_data_place_of_int.md) $`-(p^e)`$, and for $`\sigma,\sigma'\in\Phi`$

```math
c_e(\sigma,\sigma')=\min\Bigl(\frac{t(\sigma)}{p^e},\,r_j(\sigma')+t(\sigma')\Bigr)+\frac{r_j(\sigma)}{p^e}+\min\Bigl(\frac{B(\sigma)}{p^e},\,B(\sigma')\Bigr),
```

with $`t(\sigma)=\sum_{h< n_{j+1},\,h=1,\,\sigma\notin\mathrm{ev}}\kappa_\sigma(h)`$ and $`B(\sigma)=\sum_{h< n_{j+1},\,h\ne1}h\,\kappa_\sigma(h)`$. All quantities are read in $`\mathbb R`$, with division by zero equal to $`0`$. Then $`\lambda_j=r_p\sum_{\sigma\in\mathrm{ev}}r_j(\sigma)-J_{p,j}(\mathrm{ev})`$.

For $`\mathfrak l\in\Lambda`$ let $`\iota_{\mathfrak l}\colon\mathrm{GL}_{X_{j+1}}(E_{\mathfrak l})\to G_{j+1}`$ be the split-place embedding of the definition of the Hecke operator at a split place, and for a family $`g=(g_{\mathfrak l})_{\mathfrak l\in\Lambda}`$ with $`g_{\mathfrak l}\in\mathrm{GL}_{X_{j+1}}(E_{\mathfrak l})`$ put $`\iota_\Lambda(g)=\prod_{\mathfrak l\in\Lambda}\iota_{\mathfrak l}(g_{\mathfrak l})`$; the factors commute because their supports $`\{\mathfrak l,\overline{\mathfrak l}\}`$ are pairwise disjoint. For $`i\in\mathbb N`$ let $`D_{\mathfrak l,i}\subseteq\mathrm{GL}_{X_{j+1}}(E_{\mathfrak l})`$ be the [basic double coset](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) of level $`i`$, as in the definition of the Hecke operator at a split place.

Let $`j\in\mathbb N`$ and let $`L=(\mathfrak l_1,\ldots,\mathfrak l_k)`$ be a finite list of elements of $`\Lambda`$ without repetitions, and put $`Y_L=T_{\mathfrak l_1}\circ\cdots\circ T_{\mathfrak l_k}`$ (the identity for the empty list). Then there is a complex-linear endomorphism $`t`$ of $`S_j`$ such that for every $`x\in\mathrm{supp}\Psi`$, with $`\Phi_x=t(v_{x,j})`$:

1. for every $`a\in G_j`$ and every $`b\in K_f(E,X_{j+1})`$,

   $`\displaystyle \omega_j(a,b)\,\Phi_x=t\bigl(\omega_j(a,b)\,v_{x,j}\bigr);`$

2. for every column $`y\in\mathcal C_D`$,

   $`\displaystyle \Theta_{k_j}(\Phi_x)\bigl(C_{x,j}(y)\bigr)=C_{x,j+1}\bigl(Y_L\,y\bigr);`$

3. if $`j< m`$, then for every family $`g=(g_{\mathfrak l})_{\mathfrak l\in\Lambda}`$ such that $`g_{\mathfrak l}=1`$ for every $`\mathfrak l`$ occurring in $`L`$, and such that for every $`\mathfrak l`$ not occurring in $`L`$ there is $`i\le r_p`$ with $`g_{\mathfrak l}\in D_{\mathfrak l,i}`$, the datum $`\omega_j(1,\iota_\Lambda(g))\,\Phi_x`$ belongs to the set $`S^{\le c}_{k_j}(1,1)`$ of [kernel data raising the gauge by at most](../definitions/grh_raises.md) $`c`$ from $`1`$ to $`1`$, where

```math
c=p^{\sum_{i=1}^{k}(\delta_p-A_{\mathfrak l_i})+\sum_{\mathfrak l\in\Lambda}A_{\mathfrak l}+\lambda_j},
```

a real power of $`p`$.

## Proof

Throughout, $`j`$ is fixed. All representations below are complex-linear, $`\omega_j`$ is a representation, so $`\omega_j(a,b)\omega_j(a',b')=\omega_j(aa',bb')`$ ([composition of kernel operators](grh_kernel_omega_omega.md)), and we write $`\rho(b)=\omega_j(1,b)`$ for $`b\in G_{j+1}`$; $`\rho`$ is a representation of $`G_{j+1}`$ on $`S_j`$. Let $`A_i`$ be the space of [algebraic forms](../definitions/grh_alg_form.md) on $`X_i`$ of weight $`(\kappa,e_i)`$, $`e_i`$ the [determinant exponent](../definitions/grh_last_entry.md), so that $`C_{x,i}\colon A_0\to A_i`$; $`G_i`$ acts on $`A_i`$ by right translation $`(R(b)\varphi)(g)=\varphi(gb)`$, and the Hecke operators $`T_{\mathfrak l,i}`$ on forms are those of $`R`$. Since $`e_0=0`$, a column $`y\in\mathcal C_D`$ is an element of $`A_0`$ with $`R(k)y=y`$ for all $`k`$ in the [column congruence subgroup](../definitions/grh_column_level.md) $`K^{\mathrm{col}}_0`$. For a finite place $`\mathfrak l`$ and $`i\in\mathbb N`$ let $`G_{i,\{\mathfrak l\}}\le G_i`$ be the [subgroup supported](../definitions/grh_supported_on.md) on $`\{\mathfrak l\}`$ and its conjugate and put $`M_{i,\mathfrak l}=K_f(E,X_i)\cap G_{i,\{\mathfrak l\}}`$.

### Step 0. Hecke operators at a split place

In this step $`n`$ is a finite index set, $`G=G_f(E,n)`$, $`\mathfrak l`$ is a finite place with $`\overline{\mathfrak l}\ne\mathfrak l`$, $`K_{\mathfrak l}=\mathrm{GL}_n(\mathcal O_{\mathfrak l})`$, $`D_i=D_{\mathfrak l,i}\subseteq\mathrm{GL}_n(E_{\mathfrak l})`$ is the basic double coset of level $`i`$, and $`\iota=\iota_{\mathfrak l}`$. Let $`c\colon E_{\mathfrak l}\to E_{\overline{\mathfrak l}}`$ be the isomorphism induced by complex conjugation; the involution of $`\mathbb A_{E,f}`$ sends an adele with component $`a`$ at $`\mathfrak l`$ to one with component $`c(a)`$ at $`\overline{\mathfrak l}`$.

**(F1) The split-place embedding.** By the [definition of the Hecke operator at a split place](../definitions/grh_hecke_split.md), $`\iota(h)=h^{(\mathfrak l)}\bigl((h^{-1})^{(\mathfrak l)}\bigr)^*`$. The first factor has component $`h`$ at $`\mathfrak l`$ and the identity elsewhere; the second has component $`c\bigl((h^{-1})^{\mathsf T}\bigr)`$ at $`\overline{\mathfrak l}`$ and the identity elsewhere. Since $`\mathfrak l\ne\overline{\mathfrak l}`$ and adelic matrices multiply componentwise, the two factors commute, $`\iota(h)_{\mathfrak l}=h`$, $`\iota(h)_{\overline{\mathfrak l}}=c((h^{-1})^{\mathsf T})`$ and $`\iota(h)_u=1`$ for $`u\notin\{\mathfrak l,\overline{\mathfrak l}\}`$. Both $`h\mapsto h^{(\mathfrak l)}`$ and $`h\mapsto((h^{-1})^{(\mathfrak l)})^*`$ are multiplicative (the second because inversion and $`^*`$ both reverse products), and the factors commute, so $`\iota`$ is a group homomorphism. In particular $`\iota(h)\in G_{\{\mathfrak l\}}`$.

**(F2)** If $`h\in K_{\mathfrak l}`$ then $`\iota(h)\in M_{\mathfrak l}:=K_f(E,n)\cap G_{\{\mathfrak l\}}`$. Indeed $`h,h^{-1}`$ have entries in $`\mathcal O_{\mathfrak l}`$, and $`c`$ maps $`\mathcal O_{\mathfrak l}`$ onto $`\mathcal O_{\overline{\mathfrak l}}`$, so the components $`c((h^{-1})^{\mathsf T})`$ and its inverse $`c(h^{\mathsf T})`$ at $`\overline{\mathfrak l}`$ are integral; all other components are the identity. So $`\iota(h)`$ and $`\iota(h)^{-1}`$ have entries in $`\widehat{\mathcal O}_E`$.

**(F3)** Let $`b\in K_f(E,n)`$. Its component $`b_{\mathfrak l}`$ lies in $`K_{\mathfrak l}`$, because $`b`$ and $`b^{-1}`$ have integral entries. Put $`b'=b\,\iota(b_{\mathfrak l})^{-1}\in G`$. Then $`b'_{\mathfrak l}=b_{\mathfrak l}b_{\mathfrak l}^{-1}=1`$ by (F1). As $`b'`$ is unitary, $`(b'^*)_{\overline{\mathfrak l}}\,b'_{\overline{\mathfrak l}}=1`$, and $`(b'^*)_{\overline{\mathfrak l}}=c(b'_{\mathfrak l})^{\mathsf T}=1`$, so $`b'_{\overline{\mathfrak l}}=1`$. Hence $`b'`$ commutes with every $`\iota(h)`$: at each finite place $`u`$ one of the components $`b'_u`$, $`\iota(h)_u`$ is the identity.

**Claim 1 (finite sum).** Let $`Q_i`$ be the set of left cosets $`q\in\mathrm{GL}_n(E_{\mathfrak l})/K_{\mathfrak l}`$ contained in $`D_i`$. Then $`Q_i`$ is finite and for every representation $`\pi`$ of $`G`$,

```math
T^{\pi}_{\mathfrak l,i}=\sum_{q\in Q_i}\pi\bigl(\iota(\tilde q)\bigr),
```

with $`\tilde q\in D_i`$ the chosen representative of $`q`$. *Proof.* If $`n`$ is empty, both local groups are trivial. The entrywise conditions defining $`D_i`$ are vacuous, and the empty determinant is $`1`$, of valuation order $`0`$. Thus $`Q_0`$ consists of the identity coset and $`Q_i`$ is empty for $`i>0`$, as in the rank-zero case of the [coset parametrization for the local Hecke sum](grh_hecke_gl_eq_sum.md). If $`n`$ is nonempty, the [basic double coset description](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) gives $`D_i=\varnothing`$ for $`i>|n|`$ and $`D_i=K_{\mathfrak l}\varpi^{(i)}K_{\mathfrak l}`$ otherwise. This double coset is compact as the image of the compact group $`K_{\mathfrak l}\times K_{\mathfrak l}`$ under $`(k,k')\mapsto k\varpi^{(i)}k'`$. Since $`K_{\mathfrak l}`$ is open, the coset space is discrete, so the image $`Q_i`$ of $`D_i`$ is finite. In every case $`D_i`$ is left and right $`K_{\mathfrak l}`$-invariant. If $`q\notin Q_i`$ then $`\tilde q\notin D_i`$, since $`\tilde q\in D_i`$ would give $`q=\tilde qK_{\mathfrak l}\subseteq D_i`$. So the family $`q\mapsto\mathbf 1_{D_i}(\tilde q)\,\pi(\iota(\tilde q))`$ vanishes outside the finite set $`Q_i`$ and equals $`\pi(\iota(\tilde q))`$ on $`Q_i`$. A finitary sum of a family supported in a finite set equals its sum over that set, which gives the formula.

**Claim 2 (intertwining).** Let $`\pi,\pi'`$ be representations of $`G`$ on $`W,W'`$ and $`L\colon W\to W'`$ an additive map with $`L(\pi(\iota(h))u)=\pi'(\iota(h))L(u)`$ for all $`h\in\mathrm{GL}_n(E_{\mathfrak l})`$ and $`u\in W`$. Then $`L(T^{\pi}_{\mathfrak l,i}u)=T^{\pi'}_{\mathfrak l,i}(Lu)`$. *Proof.* By Claim 1, $`L(T^\pi_{\mathfrak l,i}u)=\sum_{q\in Q_i}L(\pi(\iota(\tilde q))u)=\sum_{q\in Q_i}\pi'(\iota(\tilde q))L(u)=T^{\pi'}_{\mathfrak l,i}(Lu)`$.

**Claim 3 (invariance).** Let $`\pi`$ be a representation of $`G`$ on $`W`$ and $`u\in W`$ with $`\pi(\iota(k))u=u`$ for all $`k\in K_{\mathfrak l}`$. Then $`\pi(\iota(k))T^\pi_{\mathfrak l,i}u=T^\pi_{\mathfrak l,i}u`$ for all $`k\in K_{\mathfrak l}`$. *Proof.* Write $`\sigma=\pi\circ\iota`$. By Claim 1, $`\sigma(k)T^\pi_{\mathfrak l,i}u=\sum_{q\in Q_i}\sigma(k\tilde q)u`$. Since $`D_i`$ is left $`K_{\mathfrak l}`$-invariant, $`q\mapsto kq`$ is a bijection of $`Q_i`$ (with inverse $`q\mapsto k^{-1}q`$). Since $`k\tilde q\in kq`$, we have $`k\tilde q=\widetilde{kq}\,k_q`$ with $`k_q\in K_{\mathfrak l}`$, so $`\sigma(k\tilde q)u=\sigma(\widetilde{kq})\sigma(k_q)u=\sigma(\widetilde{kq})u`$. Reindexing by $`q'=kq`$ gives $`\sum_{q'\in Q_i}\sigma(\tilde q')u=T^\pi_{\mathfrak l,i}u`$.

**Claim 4 (commutation with the integral group).** Let $`\pi`$ be a representation of $`G`$ on $`W`$ and $`u\in W`$ with $`\pi(b)u=u`$ for all $`b\in M_{\mathfrak l}`$. Then for every $`b\in K_f(E,n)`$ and $`i\in\mathbb N`$, $`T^\pi_{\mathfrak l,i}(\pi(b)u)=\pi(b)\,T^\pi_{\mathfrak l,i}u`$. *Proof.* By (F2), $`u`$ is fixed by $`\pi(\iota(k))`$ for $`k\in K_{\mathfrak l}`$, hence so is $`T^\pi_{\mathfrak l,i}u`$ by Claim 3. Write $`b=b'\iota(b_{\mathfrak l})`$ as in (F3), with $`b_{\mathfrak l}\in K_{\mathfrak l}`$. Since $`\pi(b')`$ commutes with every $`\pi(\iota(h))`$, Claim 2 with $`L=\pi(b')`$ and $`\pi'=\pi`$ applies, and

```math
T^\pi_{\mathfrak l,i}(\pi(b)u)=T^\pi_{\mathfrak l,i}\bigl(\pi(b')\pi(\iota(b_{\mathfrak l}))u\bigr)=T^\pi_{\mathfrak l,i}(\pi(b')u)=\pi(b')T^\pi_{\mathfrak l,i}u=\pi(b')\pi(\iota(b_{\mathfrak l}))T^\pi_{\mathfrak l,i}u=\pi(b)T^\pi_{\mathfrak l,i}u.
```

**Claim 5 (equivariance of the theta lift).** For $`b\in G_{j+1}`$, $`\Phi\in S_j`$ and $`\varphi\in A_j`$, $`\Theta_{k_j}(\rho(b)\Phi)\varphi=R(b)\bigl(\Theta_{k_j}(\Phi)\varphi\bigr)`$. *Proof.* By the [definition of the theta lift](../definitions/grh_kernel_lift.md), $`(\Theta_{k_j}(\Phi')\varphi)(h)`$ is the class integral of $`F^{\Phi'}_h(g)=\mathcal J_{k_j}(\omega_j(g,h)\Phi')(\varphi(g))`$, and the class integral depends only on the function $`F^{\Phi'}_h`$. For $`\Phi'=\rho(b)\Phi`$ we have $`\omega_j(g,h)\omega_j(1,b)\Phi=\omega_j(g,hb)\Phi`$, so $`F^{\rho(b)\Phi}_h=F^\Phi_{hb}`$ and $`(\Theta_{k_j}(\rho(b)\Phi)\varphi)(h)=(\Theta_{k_j}(\Phi)\varphi)(hb)=(R(b)\Theta_{k_j}(\Phi)\varphi)(h)`$.

**Claim 6 (preservation of the column space).** For every $`\mathfrak l'\in\Lambda`$, the operator $`p^{A_{\mathfrak l'}}\,T_{\mathfrak l',r_p}`$ preserves $`\mathcal C_D`$, so $`T_{\mathfrak l'}`$ is a well-defined endomorphism of $`\mathcal C_D`$; consequently $`Y_L(\mathcal C_D)\subseteq\mathcal C_D`$ for every finite list $`L`$ of elements of $`\Lambda`$. *Proof.* Fix $`\mathfrak l'\in\Lambda`$ and $`z\in\mathcal C_D`$. Since $`\Lambda`$ is marked, $`\overline{\mathfrak l'}\notin\Lambda\ni\mathfrak l'`$, so $`\overline{\mathfrak l'}\ne\mathfrak l'`$. By [the inclusion of the integral group at a marked prime in the column level](grh_max_compact_at_le_column_level.md), $`M_{0,\mathfrak l'}\subseteq K^{\mathrm{col}}_0`$; since $`z\in\mathcal C_D`$ is fixed by $`R(K^{\mathrm{col}}_0)`$, it is fixed by $`R(M_{0,\mathfrak l'})`$. By the [definition of the column congruence subgroup](../definitions/grh_column_level.md), every $`b\in K^{\mathrm{col}}_0`$ lies in $`G_0\cap\mathrm{GL}_{X_0}(\widehat{\mathcal O}_E)=K_f(E,X_0)`$. Applying Claim 4 with $`n=X_0`$, place $`\mathfrak l'`$, $`\pi=R`$, $`u=z`$, and $`i=r_p`$ therefore gives, for every $`b\in K^{\mathrm{col}}_0`$,

```math
R(b)\,T_{\mathfrak l',r_p}z=T_{\mathfrak l',r_p}\bigl(R(b)z\bigr)=T_{\mathfrak l',r_p}z.
```

By $`\mathbb C`$-linearity of $`R(b)`$, scaling by $`p^{A_{\mathfrak l'}}`$ preserves this invariance: $`R(b)\bigl(p^{A_{\mathfrak l'}}T_{\mathfrak l',r_p}z\bigr)=p^{A_{\mathfrak l'}}T_{\mathfrak l',r_p}z`$. Thus $`p^{A_{\mathfrak l'}}T_{\mathfrak l',r_p}z\in\mathcal C_D`$. Because $`p^{A_{\mathfrak l'}}T_{\mathfrak l',r_p}`$ is $`\mathbb C`$-linear (hence $`\mathcal O_{\iota_p}`$-linear), its restriction $`T_{\mathfrak l'}`$ is an endomorphism of $`\mathcal C_D`$. Induction on the length of $`L`$ (with $`Y_\varnothing=\mathrm{id}_{\mathcal C_D}`$) gives $`Y_L(\mathcal C_D)\subseteq\mathcal C_D`$.

### Step 1. Induction on the list

We prove the statement for all lists $`L`$ of elements of $`\Lambda`$ without repetitions by induction on the length of $`L`$. For a list $`L=(\mathfrak l_1,\ldots,\mathfrak l_k)`$ write $`\Sigma_L=\sum_{i=1}^k(\delta_p-A_{\mathfrak l_i})`$ and $`c_L=p^{\Sigma_L+\sum_{\mathfrak l\in\Lambda}A_{\mathfrak l}+\lambda_j}>0`$.

### Step 2. The empty list

Take $`t=\mathrm{id}_{S_j}`$, so $`\Phi_x=v_{x,j}`$. Property 1 is trivial. For property 2, $`Y_\varnothing=\mathrm{id}`$ and by the [definition of the chain](../definitions/grh_chain_2.md), $`\Theta_{k_j}(v_{x,j})(C_{x,j}(y))=C_{x,j+1}(y)`$. For property 3, no $`\mathfrak l`$ occurs in the empty list, so the hypothesis says that for every $`\mathfrak l\in\Lambda`$ there is $`i\le r_p`$ with $`g_{\mathfrak l}\in D_{\mathfrak l,i}`$. By [the gauge bound for Hecke translates of a lift datum](grh_mem_raises.md) (for $`x\in\mathrm{supp}\Psi`$, the stage $`j`$ and the family $`g`$), $`\omega_j(1,\iota_\Lambda(g))v_{x,j}\in S^{\le c}_{k_j}(1,1)`$ with $`c=p^{\sum_{\mathfrak l\in\Lambda}A_{\mathfrak l}+\lambda_j}=c_\varnothing`$, since $`\Sigma_\varnothing=0`$.

### Step 3. Adding one prime

Let $`L'=(\mathfrak l,\mathfrak l_1,\ldots,\mathfrak l_k)`$ be without repetitions, and $`L=(\mathfrak l_1,\ldots,\mathfrak l_k)`$; then $`L`$ has no repetitions and $`\mathfrak l`$ does not occur in $`L`$. We have $`Y_{L'}=T_{\mathfrak l}\circ Y_L`$ and $`\Sigma_{L'}=(\delta_p-A_{\mathfrak l})+\Sigma_L`$, so $`c_{L'}=p^{\delta_p-A_{\mathfrak l}}c_L`$.

By induction there is a complex-linear $`t\colon S_j\to S_j`$ such that for all $`x\in\mathrm{supp}\Psi`$, with $`w_x=t(v_{x,j})`$:

- (1$`_L`$) $`\omega_j(a,b)w_x=t(\omega_j(a,b)v_{x,j})`$ for $`a\in G_j`$, $`b\in K_f(E,X_{j+1})`$;
- (2$`_L`$) $`\Theta_{k_j}(w_x)(C_{x,j}(y))=C_{x,j+1}(Y_Ly)`$ for every column $`y`$;
- (3$`_L`$) if $`j< m`$, then $`\omega_j(1,\iota_\Lambda(g))w_x\in S^{\le c_L}_{k_j}(1,1)`$ for every family $`g`$ with $`g_{\mathfrak l'}=1`$ for $`\mathfrak l'`$ in $`L`$ and, for $`\mathfrak l'`$ not in $`L`$, $`g_{\mathfrak l'}\in D_{\mathfrak l',i}`$ for some $`i\le r_p`$.

Since $`\Lambda`$ is marked, $`\overline{\mathfrak l}\notin\Lambda\ni\mathfrak l`$, so $`\overline{\mathfrak l}\ne\mathfrak l`$. Apply the [Hecke transfer through the chain](grh_exists_hecke_transfer.md) to $`\mathfrak l`$ and $`j`$: there is $`(c_i)_{i\in\mathbb N}`$ in $`\mathbb C`$ with (H1) $`c_i\in\mathcal O_{\iota_p}`$, i.e. $`\lVert\iota_p(c_i)\rVert_p\le1`$, for all $`i`$ if $`j< m`$; and for every $`x\in\mathrm{supp}\Psi`$: (H2) $`\rho(b)v_{x,j}=v_{x,j}`$ for $`b\in M_{j+1,\mathfrak l}`$; (H3) $`\sum_{i=0}^{r_p}c_iT_{\mathfrak l,i}(C_{x,j+1}\varphi)=p^{\delta_p}C_{x,j+1}(T_{\mathfrak l,r_p}\varphi)`$ for every $`\varphi\in A_0`$ fixed by $`R(M_{0,\mathfrak l})`$.

Put $`s=p^{A_{\mathfrak l}}/p^{\delta_p}\in\mathbb C`$ and define the complex-linear endomorphism

```math
t'=\Bigl(\sum_{i=0}^{r_p}c_i\,s\,T^{\rho}_{\mathfrak l,i}\Bigr)\circ t
```

of $`S_j`$, where $`T^\rho_{\mathfrak l,i}`$ is the Hecke operator at $`\mathfrak l`$ for the representation $`\rho`$ of $`G_{j+1}`$ on $`S_j`$. It does not depend on $`x`$. Fix $`x\in\mathrm{supp}\Psi`$; then $`\Phi'_x=t'(v_{x,j})=\sum_ic_is\,T^\rho_{\mathfrak l,i}w_x`$.

**(a) $`w_x`$ is spherical at $`\mathfrak l`$.** For $`b\in M_{j+1,\mathfrak l}\subseteq K_f(E,X_{j+1})`$, (1$`_L`$) with $`a=1`$ and (H2) give $`\rho(b)w_x=t(\rho(b)v_{x,j})=t(v_{x,j})=w_x`$.

**(b) Property 1.** Let $`a\in G_j`$ and $`b\in K_f(E,X_{j+1})`$. We show $`\omega_j(a,b)T^\rho_{\mathfrak l,i}w_x=T^\rho_{\mathfrak l,i}(\omega_j(a,b)w_x)`$. First, $`\omega_j(a,1)\rho(h)=\omega_j(a,h)=\rho(h)\omega_j(a,1)`$ for all $`h\in G_{j+1}`$, so Claim 2 with $`L=\omega_j(a,1)`$ and $`\pi=\pi'=\rho`$ gives $`\omega_j(a,1)T^\rho_{\mathfrak l,i}=T^\rho_{\mathfrak l,i}\omega_j(a,1)`$. Second, by (a) and Claim 4 (for $`\pi=\rho`$, $`n=X_{j+1}`$), $`\rho(b)T^\rho_{\mathfrak l,i}w_x=T^\rho_{\mathfrak l,i}(\rho(b)w_x)`$. As $`\omega_j(a,b)=\omega_j(a,1)\rho(b)`$,

```math
\omega_j(a,b)T^\rho_{\mathfrak l,i}w_x=\omega_j(a,1)T^\rho_{\mathfrak l,i}(\rho(b)w_x)=T^\rho_{\mathfrak l,i}(\omega_j(a,b)w_x)=T^\rho_{\mathfrak l,i}\bigl(t(\omega_j(a,b)v_{x,j})\bigr),
```

the last step by (1$`_L`$). Multiplying by $`c_is`$ and summing over $`i\le r_p`$ gives $`\omega_j(a,b)\Phi'_x=t'(\omega_j(a,b)v_{x,j})`$, by linearity of $`\omega_j(a,b)`$.

**(c) Property 2.** Let $`y\in\mathcal C_D`$ and $`\varphi=C_{x,j}(y)\in A_j`$. The map $`L_\varphi\colon S_j\to A_{j+1}`$, $`\Phi\mapsto\Theta_{k_j}(\Phi)\varphi`$, is linear and satisfies $`L_\varphi(\rho(h)\Phi)=R(h)L_\varphi(\Phi)`$ for $`h\in G_{j+1}`$ by Claim 5, in particular for $`h=\iota_{\mathfrak l}(h')`$. By Claim 2, $`L_\varphi(T^\rho_{\mathfrak l,i}w_x)=T_{\mathfrak l,i}(L_\varphi w_x)`$. Hence, using linearity of $`\Theta_{k_j}`$ in the datum and (2$`_L`$),

```math
\Theta_{k_j}(\Phi'_x)(C_{x,j}y)=s\sum_{i=0}^{r_p}c_i\,T_{\mathfrak l,i}\bigl(\Theta_{k_j}(w_x)(C_{x,j}y)\bigr)=s\sum_{i=0}^{r_p}c_i\,T_{\mathfrak l,i}\bigl(C_{x,j+1}(Y_Ly)\bigr).
```

By Claim 6, $`Y_Ly\in\mathcal C_D`$, so $`R(k)Y_Ly=Y_Ly`$ for every $`k\in K^{\mathrm{col}}_0`$, and $`M_{0,\mathfrak l}\subseteq K^{\mathrm{col}}_0`$ by [the inclusion of the integral group at a marked prime in the column level](grh_max_compact_at_le_column_level.md). Thus $`Y_Ly`$ is fixed by $`R(M_{0,\mathfrak l})`$, so (H3) applies to $`Y_Ly`$, and the right side equals

```math
s\,p^{\delta_p}\,C_{x,j+1}\bigl(T_{\mathfrak l,r_p}Y_Ly\bigr)=C_{x,j+1}\bigl(p^{A_{\mathfrak l}}T_{\mathfrak l,r_p}Y_Ly\bigr)=C_{x,j+1}(T_{\mathfrak l}Y_Ly)=C_{x,j+1}(Y_{L'}y),
```

by linearity of $`C_{x,j+1}`$, $`sp^{\delta_p}=p^{A_{\mathfrak l}}`$, and the definition $`T_{\mathfrak l}=p^{A_{\mathfrak l}}T_{\mathfrak l,r_p}`$ on $`\mathcal C_D`$.

**(d) Property 3.** Let $`j< m`$ and let $`g`$ be a family with $`g_{\mathfrak l'}=1`$ for $`\mathfrak l'`$ in $`L'`$ and $`g_{\mathfrak l'}\in D_{\mathfrak l',i_{\mathfrak l'}}`$, $`i_{\mathfrak l'}\le r_p`$, for $`\mathfrak l'`$ not in $`L'`$; in particular $`g_{\mathfrak l}=1`$. By Claim 1 (for $`n=X_{j+1}`$),

```math
\omega_j(1,\iota_\Lambda(g))\Phi'_x=\sum_{i=0}^{r_p}\sum_{q\in Q_i}(c_is)\,\omega_j\bigl(1,\iota_\Lambda(g)\,\iota_{\mathfrak l}(\tilde q)\bigr)w_x,
```

with $`Q_i`$ the finite set of cosets in $`D_{\mathfrak l,i}`$ and $`\tilde q\in D_{\mathfrak l,i}`$. For $`q\in Q_i`$ let $`g^{q}`$ be the family equal to $`g`$ except that $`g^q_{\mathfrak l}=\tilde q`$. Since the factors $`\iota_{\mathfrak l'}(g_{\mathfrak l'})`$ commute and $`\iota_{\mathfrak l}(g_{\mathfrak l})=\iota_{\mathfrak l}(1)=1`$,

```math
\iota_\Lambda(g)\,\iota_{\mathfrak l}(\tilde q)=\Bigl(\prod_{\mathfrak l'\ne\mathfrak l}\iota_{\mathfrak l'}(g_{\mathfrak l'})\Bigr)\iota_{\mathfrak l}(\tilde q)=\iota_\Lambda(g^q).
```

The family $`g^q`$ satisfies the hypothesis of (3$`_L`$): if $`\mathfrak l'`$ occurs in $`L`$, then $`\mathfrak l'\ne\mathfrak l`$ and $`\mathfrak l'`$ occurs in $`L'`$, so $`g^q_{\mathfrak l'}=g_{\mathfrak l'}=1`$; if $`\mathfrak l'`$ does not occur in $`L`$, then either $`\mathfrak l'=\mathfrak l`$ and $`g^q_{\mathfrak l}=\tilde q\in D_{\mathfrak l,i}`$ with $`i\le r_p`$, or $`\mathfrak l'`$ does not occur in $`L'`$ and $`g^q_{\mathfrak l'}=g_{\mathfrak l'}\in D_{\mathfrak l',i_{\mathfrak l'}}`$. Hence $`\omega_j(1,\iota_\Lambda(g^q))w_x\in S^{\le c_L}_{k_j}(1,1)`$. Next, $`\iota_p`$ is a ring homomorphism with $`\lVert\iota_p(p)\rVert_p=p^{-1}`$, so $`\lVert\iota_p(s)\rVert_p=p^{-A_{\mathfrak l}}/p^{-\delta_p}=p^{\delta_p-A_{\mathfrak l}}`$, and by (H1) ($`j< m`$) $`\lVert\iota_p(c_is)\rVert_p\,c_L\le p^{\delta_p-A_{\mathfrak l}}c_L=c_{L'}`$. By [scaling kernel data raising the gauge](grh_smul_mem_raises.md), each term $`(c_is)\,\omega_j(1,\iota_\Lambda(g^q))w_x`$ lies in $`S^{\le c_{L'}}_{k_j}(1,1)`$. This set is an additive submonoid of $`S_j`$ (the [definition of kernel data raising the gauge](../definitions/grh_raises.md)), so the finite sum $`\omega_j(1,\iota_\Lambda(g))\Phi'_x`$ lies in it. As $`c_{L'}=p^{\sum_{\mathfrak l''\in L'}(\delta_p-A_{\mathfrak l''})+\sum_{\mathfrak l''\in\Lambda}A_{\mathfrak l''}+\lambda_j}`$, this is property 3 for $`L'`$.

This completes the induction, and the statement holds for every list $`L`$ without repetitions. $`\blacksquare`$

## Formalization

```lean
lemma Data.IsGoodDatum.exists_move_markOperator j {L : List Λ} (hn : L.Nodup) : ∃ t : End ℂ _,
  ∀ x ∈ Ψ.support, let Φ := t (translateDatum x
    j); let k := D.liftKernel ϑ j; let C := chain (D.liftKernel ϑ) (translateDatum x)
      (∀ a, ∀ b ∈ Kf .., k.ω (a, b) Φ = t (k.ω (a, b) (translateDatum x j))) ∧
        (∀ y, k.lift Φ (C j y.1) = C _ ((L.map hΛ.markOperator).prod y)) ∧ ∀ g, j < D.m →
        (∀ l, ite (l ∈ L) (g l = 1) (∃ i ≤ D.ceilLogM p, g l ∈ basicDoubleCoset _ l.1 i)) →
        k.ω (1, atSplits hΛ.1 g) Φ ∈ k.raises 1 1 (p ^ ((L.map fun l ↦ (D.deltaP p -
        markExponent l.1 : ℝ)).sum + ∑ l ∈ Λ, markExponent l + liftLoss Λ j))
```

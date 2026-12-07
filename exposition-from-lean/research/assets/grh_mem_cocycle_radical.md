---
type: lemma
title: "Triviality of the finite Weil cocycle"
status: draft
source:
  kind: note
depends_on: [grh_is_vacuum_fin_vac, grh_weil_op_mul, grh_gap_integrated_eq_smul, grh_conj_model_inner, grh_lattice_measure_inter_eq_gl_multiplier, grh_psi0_congr, grh_forall_psi0_mul_eq_one_iff, grh_fin_multiplier_ne_zero, grh_fin_multiplier_eq_one_of_mem, grh_v_det_saturating_elem, grh_gl_multiplier_mul, grh_fin_multiplier_eq_of_supported_on, grh_exists_i_c0]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_weil_data, grh_fin_proj_action, grh_fin_multiplier, grh_gl_multiplier, grh_chi_fin, grh_saturating_elem, grh_sat, grh_supported_on, grh_component_on, grh_cut_gl, grh_std_lattice_psi0, lib_standard_additive_character_adeles, grh_fin_vac, grh_fin_heis, grh_lattice_measure, grh_std_lattice_2, grh_trace_one, grh_semichar, grh_norm_neg_one, grh_stably_unram, grh_heisenberg_is_vacuum, grh_is_vacuum_model, grh_is_vacuum_vac_elem, grh_is_vacuum_heis_op, grh_model_inner, grh_loc_int_2, grh_chi_adelic, grh_std_lattice_half]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "stdLattice.mem_cocycleRadical"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "80-116"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, and let $`\iota`$ be a finite index set. Let $`G_f=G_f(E,\iota)`$ be the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), and let $`(c_f,\widetilde{\mathcal A}_f)`$ be the [finite adelic unitary multiplier action for the standard lattice vacuum](../definitions/grh_fin_proj_action.md), with multiplier the [finite multiplier](../definitions/grh_fin_multiplier.md) $`\Delta_f`$ and cocycle $`c_f`$. Since $`c_f(g,1)=1`$ for every $`g\in G_f`$, the cocycle radical of this action is defined: it is the subgroup of those $`s\in G_f`$ with $`c_f(g,s)=1`$ for every $`g\in G_f`$. Every $`s\in G_f`$ lies in the cocycle radical; that is, for all $`g,s\in G_f`$,

```math
c_f(g,s)=1.
```

## Proof

**Notation.** Write $`A=\mathbb A_{E,f}`$, $`\widehat{\mathcal O}=\widehat{\mathcal O}_E`$, $`W=A^\iota`$ and $`L=\widehat{\mathcal O}^{\,\iota}`$ (the [standard lattice](../definitions/grh_std_lattice_2.md)). For $`u,v\in W`$ put $`\langle u,v\rangle=u^*v=\sum_{i\in\iota}\overline{u_i}v_i`$. For a finite place $`w`$ write $`E_w`$, $`\mathcal O_w`$, $`v_w`$ and $`q_w=|\mathcal O_E/w|`$ for the completion, its valuation ring, its multiplicative valuation and the residue cardinality, and $`x_w`$ for the $`w`$-component of an adelic matrix or vector $`x`$. Put $`K_w=\mathrm{GL}_\iota(\mathcal O_w)`$, the matrices $`y`$ with $`y,y^{-1}`$ integral. Let $`K_f=G_f\cap\mathrm{GL}_\iota(\widehat{\mathcal O})`$ be the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md); since $`\widehat{\mathcal O}=\prod_w\mathcal O_w`$, an element $`g\in G_f`$ lies in $`K_f`$ exactly when $`g_w\in K_w`$ for every $`w`$. For a set $`S`$ of finite places, $`G_{f,S}`$ is the [subgroup supported](../definitions/grh_supported_on.md) on $`S`$, and $`g\mapsto g_S`$ is the [component map](../definitions/grh_component_on.md). Write $`\Delta=\Delta_f`$, $`c=c_f`$, $`\mu=\mu_f`$, $`\beta=\beta_f`$ and $`e=\varphi^\circ_f`$. Let $`\psi_0(u)=\psi_f(j\alpha\bar\alpha u)`$ be the [additive character attached to the Weil datum](../definitions/grh_std_lattice_psi0.md), $`\tau=(1-j^{-1})/2`$ the [trace-one element](../definitions/grh_trace_one.md), and $`\mathrm{sc}(x)=\psi_0(\tfrac12\tau\langle x,x\rangle)`$ the [semicharacter](../definitions/grh_semichar.md). Unwinding the definitions of the [finite Heisenberg datum](../definitions/grh_fin_heis.md) and the [finite vacuum](../definitions/grh_fin_vac.md),

```math
\beta(x,y)=\psi_0\bigl(\tfrac12\langle y,x\rangle\bigr),\qquad e(x)=\begin{cases}\mathrm{sc}(x),&x\in L,\\0,&x\notin L.\end{cases}
```

Finally let $`H=\{s\in G_f:c(g,s)=1\text{ for all }g\in G_f\}`$. We must show $`H=G_f`$.

**Step 0 (standing facts).**

(a) *Unitary invariance.* For $`g\in G_f`$ and $`x,y\in W`$, $`\langle gx,gy\rangle=x^*g^*gy=\langle x,y\rangle`$; hence $`\mathrm{sc}(gx)=\mathrm{sc}(x)`$.

(b) *The character.* $`\psi_0`$ is additive with values of modulus one, so $`\psi_0(0)=1`$ and $`\psi_0(-u)=\overline{\psi_0(u)}`$. By [the annihilator criterion](grh_forall_psi0_mul_eq_one_iff.md) with $`z=1\in\widehat{\mathcal O}`$, $`\psi_0(u)=1`$ for every $`u\in\widehat{\mathcal O}`$. By [the trace congruence](grh_psi0_congr.md), $`\psi_0(b+(t+\bar t)+o)=\psi_0(b)`$ for $`b,t\in A`$ and $`o\in\widehat{\mathcal O}`$. Every value $`\psi_0(u)`$ is a root of unity: put $`z=j\alpha\bar\alpha u\in A`$; only finitely many components of $`z`$ are nonintegral, so some integer $`N\ge1`$ has $`Nz\in\widehat{\mathcal O}`$, and since the [standard character](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md) $`\psi_f`$ is additive and trivial on $`\widehat{\mathcal O}`$, $`\psi_0(u)^N=\psi_f(Nz)=1`$.

(c) *The trace-one element.* Since $`\bar j=-j`$, $`\bar\tau=(1+j^{-1})/2`$, so $`\tau+\bar\tau=1`$. The Weil datum makes $`\tau`$ integral over $`\mathbb Z`$, hence $`\tau\in\mathcal O_E`$, and so is its conjugate $`\bar\tau`$; their diagonal images lie in $`\widehat{\mathcal O}`$. Also $`\langle x,y\rangle\in\widehat{\mathcal O}`$ for $`x,y\in L`$.

(d) *Semicharacter identity.* For all $`x,y\in W`$,

```math
\mathrm{sc}(x)\mathrm{sc}(y)\beta(x,y)=\psi_0\bigl(\bar\tau\langle y,x\rangle\bigr)\mathrm{sc}(x+y).
```

Indeed, with $`P=\langle x,x\rangle`$, $`Q'=\langle y,y\rangle`$, $`X=\langle x,y\rangle`$ and $`Y=\langle y,x\rangle=\overline X`$, the argument of $`\psi_0`$ on the right minus that on the left is $`\bar\tau Y+\tfrac12\tau(P+Q'+X+Y)-\tfrac12\tau P-\tfrac12\tau Q'-\tfrac12Y=\tfrac12\tau X+\tfrac12\bar\tau Y`$ (using $`\tau=1-\bar\tau`$), which is $`t+\bar t`$ for $`t=\tfrac12\tau X`$; apply (b). If $`x,y\in L`$, then $`\bar\tau\langle y,x\rangle\in\widehat{\mathcal O}`$ by (c), so $`\mathrm{sc}(x)\mathrm{sc}(y)\beta(x,y)=\mathrm{sc}(x+y)`$. Taking $`x=-y`$ with $`y\in L`$, and using $`\mathrm{sc}(-y)=\mathrm{sc}(y)`$, $`\mathrm{sc}(0)=1`$ and $`\beta(-y,y)=\beta(y,y)^{-1}=1`$, we get $`\mathrm{sc}(y)^2=1`$ for $`y\in L`$.

(e) *Topology and measure.* $`\widehat{\mathcal O}=\prod_w\mathcal O_w`$ is compact and open in $`A`$, so $`L`$ is compact and open in $`W`$; $`W`$ is a second-countable locally compact abelian group, $`\mu`$ is an additive Haar measure (finite on compact sets, $`\sigma`$-finite), and $`G_f`$, with the subspace topology of $`\mathrm{GL}_\iota(A)`$ (item 2 of the definition of $`G_f`$), acts jointly continuously on $`W`$ by $`x\mapsto gx`$, which is additive. Each $`x\mapsto gx`$ preserves $`\mu`$, and $`\Delta(g^{-1})=\overline{\Delta(g)}`$, $`\Delta(1)=1`$, by the definition of the [multiplier action](../definitions/grh_fin_proj_action.md).

(f) *Congruence for $`\chi_f`$.* If $`a,a'`$ are finite ideles with $`v_w(a_w)=v_w(a'_w)`$ at every finite place $`w`$, then $`\chi_f(a)=\chi_f(a')`$ for the [norm-normalized character](../definitions/grh_chi_fin.md). Indeed $`b=a/a'`$ has every component in $`\mathcal O_w^\times`$, so $`b\in\widehat{\mathcal O}^\times`$; by the Weil datum $`\upsilon((1,b))=\prod_{w\mid\infty}1/|1|=1`$, and $`|(1,b)|_{\mathbb A}=1`$, so $`\chi_f(b)=1`$ and $`\chi_f(a)=\chi_f(a')\chi_f(b)=\chi_f(a')`$.

(g) *Localizing saturation.* If $`u`$ [saturates](../definitions/grh_sat.md) $`b\in\mathrm{GL}_\iota(A)`$ relative to $`\mathrm M_\iota(\widehat{\mathcal O})`$, with $`u^{-1}=l+mb`$, then taking $`w`$-components shows that $`u_w`$ saturates $`b_w`$ relative to $`\mathrm M_\iota(\mathcal O_w)`$. This applies to the [chosen saturating matrix](../definitions/grh_saturating_elem.md) $`u_b`$, and $`\Delta_{\mathrm{GL}}(b)=\chi_f(\det u_b)`$ by the definition of the [multiplier](../definitions/grh_gl_multiplier.md).

**Step 1 (the cocycle as a Gauss sum).** *For $`g,s\in G_f`$ there are a finite $`\widehat{\mathcal O}`$-module $`Q`$ and a map $`\gamma\colon Q\to A`$ such that*

```math
c(g,s)\,\Delta(s^{-1})\,\Delta(gs)=\Delta(g)\sum_{q\in Q}\psi_0(\gamma(q)),\qquad\text{(1.1)}
```

*and for all $`t\in\widehat{\mathcal O}`$ and $`q\in Q`$: $`\psi_0(\gamma(tq))=\psi_0(\bar tt\,\gamma(q))`$ (1.2), and $`tq=0`$ whenever the matrix $`ts^{-1}`$ has entries in $`\widehat{\mathcal O}`$ (1.3).*

Put $`h=gs`$ and

```math
M=\{(x,y)\in W\times W:\ x+y\in L,\ sx\in L,\ hy\in L\},\qquad N=M\cap(L\times L).
```

Both are $`\widehat{\mathcal O}`$-submodules of $`W\times W`$, as preimages of $`L`$ under $`\widehat{\mathcal O}`$-linear maps. $`M`$ is a closed subset (the conditions are preimages of the closed set $`L`$ under continuous maps) of the compact set $`s^{-1}L\times h^{-1}L`$, hence compact, and $`N`$ is open in $`M`$ because $`L\times L`$ is open. The cosets of $`N`$ in $`M`$ form an open cover of $`M`$ by disjoint sets, so there are finitely many; let $`Q=M/N`$, a finite $`\widehat{\mathcal O}`$-module, and fix representatives $`(x_q,y_q)\in M`$.

Let $`F(x,y)=\psi_0(\bar\tau\langle y,x\rangle)`$ on $`M`$. *$`F`$ is constant on cosets of $`N`$:* if $`(x,y),(x',y')\in M`$ and $`(a,b)=(x'-x,y'-y)\in L\times L`$, then

```math
\langle y',x'\rangle-\langle y,x\rangle=\langle x'+y',a\rangle-\langle sx',sa\rangle+\langle b,x+y\rangle-\langle hb,hy\rangle,
```

using (a). In each of the four pairings both arguments lie in $`L`$ (note $`sa=sx'-sx`$ and $`hb=hy'-hy`$), so the difference is in $`\widehat{\mathcal O}`$, and multiplying by $`\bar\tau\in\widehat{\mathcal O}`$ and applying (b) gives $`F(x',y')=F(x,y)`$. Put $`\gamma(q)=\bar\tau\langle y_q,x_q\rangle`$, so $`F=\psi_0(\gamma(q))`$ on the coset $`q`$.

*The integrand.* The integrand of the cocycle formula in the definition of the multiplier action, $`I(x,y)=e(sx)e(hy)\beta(x,y)e(x+y)`$, vanishes off $`M`$. On $`M`$, by (a) and (d), $`I=\mathrm{sc}(x)\mathrm{sc}(y)\beta(x,y)\mathrm{sc}(x+y)=F(x,y)\mathrm{sc}(x+y)^2=F(x,y)`$, since $`x+y\in L`$. So $`I=\mathbf 1_MF`$, a bounded Borel function supported on the compact set $`M`$, which is integrable for $`\mu\otimes\mu`$. By Fubini's theorem (Folland, *Real Analysis*, 2nd ed., Theorem 2.37) the iterated integral equals $`\int_M F\,d(\mu\otimes\mu)`$. Each coset is a translate of the Borel set $`N`$ and has measure $`(\mu\otimes\mu)(N)`$, so

```math
\int_W\!\int_W I\,d\mu(y)\,d\mu(x)=(\mu\otimes\mu)(N)\sum_{q\in Q}\psi_0(\gamma(q)).
```

For $`x,y\in L`$ the condition $`x+y\in L`$ is automatic, so $`N=\{x\in L:sx\in L\}\times\{y\in L:hy\in L\}`$, and by [the lattice volume formula](grh_lattice_measure_inter_eq_gl_multiplier.md) $`(\mu\otimes\mu)(N)=|\Delta(s)|^{-2}|\Delta(h)|^{-2}`$; here $`\Delta(s),\Delta(h)\ne0`$ by [nonvanishing](grh_fin_multiplier_ne_zero.md). The cocycle formula now reads $`c(g,s)=\Delta(g)\Delta(s)\Delta(h^{-1})|\Delta(s)|^{-2}|\Delta(h)|^{-2}\sum_q\psi_0(\gamma(q))`$. Multiplying by $`\Delta(s^{-1})\Delta(h)=\overline{\Delta(s)}\Delta(h)`$ and using $`\Delta(h^{-1})\Delta(h)=|\Delta(h)|^2`$ gives (1.1).

For (1.2): $`(tx_q,ty_q)\in M`$ represents $`tq`$, so $`\psi_0(\gamma(tq))=F(tx_q,ty_q)=\psi_0(\bar\tau\bar tt\langle y_q,x_q\rangle)=\psi_0(\bar tt\gamma(q))`$. For (1.3): if $`ts^{-1}`$ is integral, then $`tx_q=(ts^{-1})(sx_q)\in L`$ and $`ty_q=t(x_q+y_q)-tx_q\in L`$, so $`(tx_q,ty_q)\in N`$ and $`tq=0`$.

**Step 2 ($`K_f\subseteq H`$).** First, *$`\Delta_{\mathrm{GL}}(bk)=\Delta_{\mathrm{GL}}(b)`$ for $`b\in\mathrm{GL}_\iota(A)`$ and $`k\in\mathrm{GL}_\iota(\widehat{\mathcal O})`$.* Fix $`w`$ and let $`u=u_b`$ with $`u^{-1}=l+mb`$. The matrix $`y=k_w^{-1}u_w`$ saturates $`(bk)_w`$ relative to $`\mathrm M_\iota(\mathcal O_w)`$: it is integral, $`(bk)_wy=b_wu_w`$ is integral, and $`y^{-1}=u_w^{-1}k_w=l_wk_w+m_w(bk)_w`$ by (g). By [the local determinant valuation](grh_v_det_saturating_elem.md) applied to $`bk`$, $`v_w((\det u_{bk})_w)=v_w(\det y)=v_w(\det k_w)^{-1}v_w((\det u_b)_w)=v_w((\det u_b)_w)`$, because $`\det k_w\in\mathcal O_w^\times`$. By (f) and (g), $`\Delta_{\mathrm{GL}}(bk)=\Delta_{\mathrm{GL}}(b)`$.

Now let $`s\in K_f`$ and $`g\in G_f`$, and take $`Q,\gamma`$ from Step 1. Since $`s^{-1}`$ is integral, (1.3) with $`t=1`$ gives $`Q=\{0\}`$, and (1.2) with $`t=0`$ gives $`\psi_0(\gamma(0))=\psi_0(0)=1`$; so the sum in (1.1) is $`1`$. Since $`s^{-1}\in K_f`$, $`\Delta(s^{-1})=1`$ by [triviality](grh_fin_multiplier_eq_one_of_mem.md) on $`K_f`$, and $`\Delta(gs)=\Delta(g)`$ by the claim above. Thus $`c(g,s)\Delta(g)=\Delta(g)`$, and $`\Delta(g)\ne0`$ gives $`c(g,s)=1`$. In particular $`c(g,1)=1`$ for all $`g`$.

**Step 3 (Weil operators; $`|c|=1`$; $`H`$ is a subgroup).** By [the vacuum property of the finite vacuum](grh_is_vacuum_fin_vac.md), $`e`$ is a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(\mathsf H_f,\mu)`$. Let $`\mathcal M`$ be the [vacuum model](../definitions/grh_is_vacuum_model.md) with the form $`\langle\cdot,\cdot\rangle_H`$ of [the model](../definitions/grh_model_inner.md), $`\varphi^\circ`$ the [vacuum element](../definitions/grh_is_vacuum_vac_elem.md), $`\varrho`$ the [Heisenberg operators](../definitions/grh_is_vacuum_heis_op.md), and $`\omega(g)v=\Delta(g)\int_Wv(y)\varrho(gy)\varphi^\circ\,d\mu(y)`$. By Step 0(e) and Step 2, the hypotheses of [the multiplication law](grh_weil_op_mul.md) hold, so

```math
\omega(g)\omega(h)=c(g,h)\,\omega(gh)\qquad(g,h\in G_f).\qquad\text{(3.1)}
```

(i) $`\omega(1)=\mathrm{id}`$: by [the integrated action](grh_gap_integrated_eq_smul.md), $`\int_Wv(y)\varrho(y)\varphi^\circ\,d\mu(y)=e(0)v=v`$, and $`\Delta(1)=1`$.

(ii) *$`c(k^{-1},k)=1`$ for $`k\in G_f`$.* By the cocycle formula, $`c(k^{-1},k)=\overline{\Delta(k)}\Delta(k)\Delta(1)\int_We(kx)J(x)\,d\mu(x)`$ with $`J(x)=\int_We(y)\beta(x,y)e(x+y)\,d\mu(y)`$. The vacuum identity with its parameters $`y=0`$ and $`x`$ replaced by $`-x`$, together with $`\beta(z,0)=1`$, $`\beta(z,-x)=\beta(z,x)^{-1}=\beta(x,z)`$ (from $`1=\beta(x+z,x+z)=\beta(x,z)\beta(z,x)`$) and evenness of $`e`$, gives $`J(x)=e(-x)=e(x)`$. On $`\{x\in L:kx\in L\}`$ we have $`e(kx)e(x)=\mathrm{sc}(x)^2=1`$ by (a) and (d), and $`e(kx)e(x)=0`$ elsewhere; so by [the lattice volume formula](grh_lattice_measure_inter_eq_gl_multiplier.md), $`\int_We(kx)e(x)\,d\mu=|\Delta(k)|^{-2}`$, and $`c(k^{-1},k)=1`$.

(iii) *Adjointness.* For $`w\in\mathcal M`$ and $`a\in W`$, $`\overline{\langle w,\varrho(a)\varphi^\circ\rangle_H}=\int_Ww(x)\overline{\beta(a,x)}e(x-a)\,d\mu(x)=\int_Ww(x)\beta(x,a)e(a-x)\,d\mu(x)=w(a)`$, by $`|\beta|=1`$, $`\beta(a,x)\beta(x,a)=1`$, $`e`$ real and even, and the reproducing identity of $`w`$. The functional $`u\mapsto\langle w,u\rangle_H`$ is bounded and linear on $`\mathcal M`$, so it commutes with the Bochner integral defining $`\omega(g)v`$: $`\langle w,\omega(g)v\rangle_H=\Delta(g)\int_Wv(y)\overline{w(gy)}\,d\mu(y)`$. By [conjugate symmetry](grh_conj_model_inner.md), $`\langle\omega(g)v,w\rangle_H=\overline{\Delta(g)}\int_W\overline{v(y)}w(gy)\,d\mu(y)`$, while the same formula with $`v,w,g`$ replaced by $`w,v,g^{-1}`$, $`\Delta(g^{-1})=\overline{\Delta(g)}`$ and the $`\mu`$-preserving substitution $`y\mapsto gy`$ give $`\langle v,\omega(g^{-1})w\rangle_H=\overline{\Delta(g)}\int_Ww(gy)\overline{v(y)}\,d\mu(y)`$. Hence $`\langle\omega(g)v,w\rangle_H=\langle v,\omega(g^{-1})w\rangle_H`$.

(iv) *Isometry.* By (3.1), (ii) and (i), $`\omega(g^{-1})\omega(g)=c(g^{-1},g)\omega(1)=\mathrm{id}`$, so by (iii) $`\langle\omega(g)v,\omega(g)v\rangle_H=\langle v,v\rangle_H`$. Also $`\langle\varphi^\circ,\varphi^\circ\rangle_H=\overline{e(0)}=1`$, by (iii) with $`a=0`$ and $`\varrho(0)=\mathrm{id}`$.

(v) *$`|c(g,h)|=1`$.* Apply (3.1) to $`\varphi^\circ`$ and take $`\langle u,u\rangle_H`$ of both sides: by (iv) the left side gives $`\langle\varphi^\circ,\varphi^\circ\rangle_H=1`$ and the right side gives $`|c(g,h)|^2\langle\varphi^\circ,\varphi^\circ\rangle_H=|c(g,h)|^2`$.

(vi) *$`H`$ is a subgroup.* By (iv), $`\omega(x)\varphi^\circ\ne0`$ for all $`x`$. Expanding $`\omega(g)\omega(h)\omega(k)\varphi^\circ`$ in the two ways allowed by (3.1) gives $`c(g,h)c(gh,k)=c(h,k)c(g,hk)`$. If $`s,s'\in H`$, the identity with $`(h,k)=(s,s')`$ and $`c(s,s')=1`$ gives $`c(g,ss')=c(g,s)c(gs,s')=1`$. If $`s\in H`$, the identity with $`(h,k)=(s^{-1},s)`$ gives $`c(g,s^{-1})c(gs^{-1},s)=c(s^{-1},s)c(g,1)`$, so $`c(g,s^{-1})=1`$. With $`1\in H`$ (Step 2), $`H`$ is a subgroup.

**Step 4 (reduction to one place).** *If $`G_{f,\{w\}}\subseteq H`$ for every finite place $`w`$, then $`H=G_f`$.* For $`g\in G_f`$ let $`B(g)`$ be the set of $`w`$ with $`g_w\notin K_w`$; it is finite, because the finitely many entries of $`g`$ and $`g^{-1}`$ are integral at almost all places. Induct on $`|B(g)|`$. If $`B(g)=\varnothing`$, then $`g\in K_f\subseteq H`$. Otherwise pick $`w\in B(g)`$, let $`a=g_{\{w\}}`$ and $`b=a^{-1}g`$. Then $`a\in G_{f,\{w\}}\subseteq H`$, while $`b_v=1`$ for $`v\in\{w,\bar w\}`$ and $`b_v=g_v`$ otherwise, so $`B(b)\subseteq B(g)\setminus\{w\}`$ and $`b\in H`$ by induction. Hence $`g=ab\in H`$ by Step 3(vi).

Fix a finite place $`w`$ for the rest of the proof.

**Step 5 (split reduction).** Suppose $`\bar w\ne w`$, and assume that every $`s'\in G_{f,\{w\}}`$ with $`(s'^{-1})_w`$ integral lies in $`H`$. Let $`s\in G_{f,\{w\}}`$ and $`u=(u_{s^{-1}})_w`$; by (g), $`u`$ and $`(s^{-1})_wu`$ are integral. Let $`\sigma\colon E_w\to E_{\bar w}`$ be the isomorphism induced by CM conjugation, so that $`(\bar a)_{\bar w}=\sigma(a_w)`$ for $`a\in A`$. Define $`k\in\mathrm{GL}_\iota(A)`$ by $`k_w=u^{-1}`$, $`k_{\bar w}=\sigma(u)^{\mathsf T}`$ and $`k_v=1`$ otherwise; only two components differ from $`1`$, so $`k`$ and $`k^{-1}`$ have adelic entries. Componentwise, $`(k^*)_w=\sigma^{-1}(k_{\bar w})^{\mathsf T}=u`$ and $`(k^*)_{\bar w}=\sigma(k_w)^{\mathsf T}=\sigma(u^{-1})^{\mathsf T}`$, so $`(k^*k)_w=uu^{-1}=1`$, $`(k^*k)_{\bar w}=(\sigma(u)^{-1})^{\mathsf T}\sigma(u)^{\mathsf T}=1`$, and $`k^*k=1`$. Thus $`k\in G_{f,\{w\}}`$ with $`(k^{-1})_w=u`$ integral, and $`ks\in G_{f,\{w\}}`$ with $`((ks)^{-1})_w=(s^{-1})_wu`$ integral. By assumption $`k,ks\in H`$, so $`s=k^{-1}(ks)\in H`$ by Step 3(vi).

Hence it suffices to show: *if $`s\in G_{f,\{w\}}`$, and $`(s^{-1})_w`$ is integral in case $`\bar w\ne w`$, then $`c(g,s)=1`$ for every $`g\in G_f`$.* Fix such $`s`$ and $`g`$, put $`C=c(g,s)`$, take $`Q,\gamma`$ from Step 1 for $`(g,s)`$, and write $`F(q)=\psi_0(\gamma(q))`$ and $`S=\sum_{q\in Q}F(q)`$. By (1.2) with $`t=0`$, $`F(0)=1`$.

**Step 6 (common reductions).** Let $`a=g_{\{w\}}\in G_{f,\{w\}}`$ and $`R=a^{-1}g`$, so $`R_v=1`$ for $`v\in\{w,\bar w\}`$. Componentwise $`Rs=sR`$ (at each place one of $`R_v,s_v`$ is $`1`$), so $`gs=(as)R`$. For both pairs $`(a,R)`$ and $`(as,R)`$, at every place one factor has component $`1`$, so by [multiplicativity for disjoint supports](grh_gl_multiplier_mul.md) $`\Delta(g)=\Delta(a)\Delta(R)`$ and $`\Delta(gs)=\Delta(as)\Delta(R)`$. Cancelling $`\Delta(R)\ne0`$ in (1.1),

```math
C\,\Delta(s^{-1})\,\Delta(as)=S\,\Delta(a).\qquad\text{(6.1)}
```

Let $`t\in\widehat{\mathcal O}`$ have $`t_{\bar w}=0`$ and $`t_v=1`$ for $`v\ne\bar w`$. Then $`ts^{-1}`$ is integral: its component is $`0`$ at $`\bar w`$, $`1`$ at $`v\notin\{w,\bar w\}`$, and $`(s^{-1})_w`$ at $`w`$ if $`w\ne\bar w`$. By (1.3), $`tq=0`$ for all $`q\in Q`$.

**Step 7 (split case $`\bar w\ne w`$).** The idempotent $`1-t`$ is supported at $`\bar w`$ and $`\overline{1-t}`$ at $`w`$, so $`\overline{(1-t)}(1-t)=0`$. Since $`(1-t)q=q`$, (1.2) gives $`F(q)=\psi_0(0)=1`$ for all $`q`$, so $`S=|Q|`$. The set $`\{w\}`$ is disjoint from its conjugate, so [the multiplier formula for disjoint support](grh_fin_multiplier_eq_of_supported_on.md) gives, for $`x\in G_{f,\{w\}}`$, $`\Delta(x)=P(x)\overline{\chi_f(D(x))}`$, where $`c_x=e_{\{w\}}x+(1-e_{\{w\}})`$ is the [cut matrix](../definitions/grh_cut_gl.md), $`P(x)=|\Delta_{\mathrm{GL}}(c_x)|^2\ge0`$ and $`D(x)=\det c_x`$. The cut is multiplicative and determinants commute, so $`D(s^{-1})D(as)=D(s^{-1})D(a)D(s)=D(a)`$. Substituting in (6.1) with $`x=s^{-1},as,a\in G_{f,\{w\}}`$, the factors $`\overline{\chi_f(\cdot)}`$ cancel (they are nonzero values of a character), leaving $`C\,P(s^{-1})P(as)=|Q|\,P(a)`$. Since $`\Delta(x)\ne0`$, $`P(s^{-1}),P(as)>0`$, so $`C`$ is a nonnegative real number. As $`|C|=1`$ by Step 3(v), $`C=1`$.

**Step 8 (inert case $`\bar w=w`$).**

(i) *Residue field.* By [the existence](grh_exists_i_c0.md) of $`i`$ and $`\omega`$ (applicable since the Weil datum makes $`E`$ [stably unramified](../definitions/grh_stably_unram.md)) there are $`i,\omega_0\in\mathcal O_E`$ with $`i^2=-1`$, $`\bar i=-i`$, $`\omega_0+\bar\omega_0=1`$, $`\omega_0\bar\omega_0=2`$. Let $`\kappa=\mathcal O_E/w`$; since $`\bar w=w`$, conjugation induces an automorphism $`\theta`$ of $`\kappa`$ with $`\theta^2=1`$. We have $`2\notin w`$: otherwise $`\omega_0\bar\omega_0\in w`$ puts $`\omega_0`$ or $`\bar\omega_0`$ in $`w`$, hence both (as $`\bar w=w`$), hence $`1\in w`$. Let $`\bar\imath`$ be the image of $`i`$; then $`\bar\imath^2=-1`$ and $`\theta(\bar\imath)=-\bar\imath\ne\bar\imath`$. Let $`\kappa_0`$ be the fixed field of $`\theta`$ and $`r=|\kappa_0|`$. The map $`\kappa_0\times\kappa_0\to\kappa`$, $`(x,y)\mapsto x+\bar\imath y`$, is bijective, with inverse $`z\mapsto\bigl(\tfrac{z+\theta z}2,\tfrac{z-\theta z}{2\bar\imath}\bigr)`$; so $`q_w=r^2`$, and $`r`$ is odd. If $`-1=b^2`$ with $`b\in\kappa_0`$, then $`b=\pm\bar\imath`$, which is not fixed by $`\theta`$; so $`-1`$ is not a square in $`\kappa_0`$. Since $`\kappa_0^\times`$ is cyclic of even order $`r-1`$ (Lang, *Algebra*, Ch. IV, Theorem 1.9), $`-1`$ is its unique element of order $`2`$, which is a square exactly when $`4\mid r-1`$. Hence $`r\equiv3\pmod 4`$.

(ii) *Multiplier on $`G_{f,\{w\}}`$.* Let $`x\in G_{f,\{w\}}`$, so $`x_v=1`$ for $`v\ne w`$. Let $`y=(u_x)_w`$; by (g) it saturates $`x_w`$ relative to $`\mathrm M_\iota(\mathcal O_w)`$, so $`\det y\in\mathcal O_w\setminus\{0\}`$; let $`n(x)\ge0`$ be its order, so $`v_w(\det y)=v_w(\varpi_w^{n(x)})`$ for the chosen uniformizer $`\varpi_w`$. For $`v\ne w`$ the identity saturates $`x_v=1`$. By [the local determinant valuation](grh_v_det_saturating_elem.md), $`\det u_x`$ and the finite idele $`\tilde\varpi^{n(x)}`$, where $`\tilde\varpi`$ has component $`\varpi_w`$ at $`w`$ and $`1`$ elsewhere, have equal valuations everywhere. By (f), $`\Delta(x)=\chi_f(\tilde\varpi)^{n(x)}`$, and $`\chi_f(\tilde\varpi)=\upsilon((1,\tilde\varpi))\,|\varpi_w|_w^{-1/2}=(-1)\sqrt{q_w}=-r`$ by the Weil datum at the self-conjugate place $`w`$. So $`\Delta(x)=\rho^{n(x)}`$ with $`\rho=-r\in\mathbb Z`$, $`\rho\equiv1\pmod4`$, $`\rho\ne0`$. Then (6.1) becomes

```math
C\rho^{m}=S\rho^{n},\qquad m=n(s^{-1})+n(as),\quad n=n(a).\qquad\text{(8.1)}
```

(iii) *Structure of $`Q`$.* Write $`i`$ also for its diagonal image in $`\widehat{\mathcal O}`$. Since $`\bar ii=1`$, (1.2) gives $`F(iq)=F(q)`$; and $`i(iq)=-q`$. If $`-q=q`$ then $`2q=0`$, and $`tq=0`$ (Step 6); here $`t_w=0`$, so $`t-2`$ has component $`-2`$ at $`w`$ and $`-1`$ elsewhere, a unit at every place since $`2\notin w`$; hence $`t-2\in\widehat{\mathcal O}^\times`$ and $`(t-2)q=0`$ gives $`q=0`$. So $`-q=q`$ iff $`q=0`$. Next, let $`\varepsilon\in\widehat{\mathcal O}^\times`$ be the [integral unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$, $`\bar\varepsilon\varepsilon=-1`$. Multiplication by $`\varepsilon`$ permutes $`Q`$ and, by (1.2) and (b), $`F(\varepsilon q)=\psi_0(-\gamma(q))=\overline{F(q)}`$; so $`S=\overline S`$ is real.

(iv) *Orbits.* For $`q\ne0`$ the set $`\{q,iq,-q,-iq\}`$ has four elements: $`q\ne-q`$; $`iq=\pm q`$ would give $`-q=i(iq)=\pm iq=q`$; and $`iq\ne-iq`$ since $`iq\ne0`$. Multiplication by $`i`$ is a bijection of order $`4`$, so these sets partition $`Q\setminus\{0\}`$, and $`F`$ is constant on each (as $`F(iq)=F(q)`$). Hence $`S=1+4\Lambda`$, where $`\Lambda`$ is a sum of values of $`F`$, i.e. of roots of unity by (b), and so an algebraic integer.

(v) *Conclusion.* Conjugating (8.1) and using that $`S`$ and $`\rho`$ are real gives $`\overline C\rho^m=C\rho^m`$, so $`C`$ is real, and $`|C|=1`$ (Step 3(v)) gives $`C=\pm1`$. Suppose $`C=-1`$. Then $`(1+4\Lambda)\rho^n=-\rho^m`$, so $`\Lambda\rho^n=-(\rho^m+\rho^n)/4`$ is a rational algebraic integer, hence an integer $`k`$, and $`4k=-(\rho^m+\rho^n)`$. But $`\rho\equiv1\pmod 4`$ gives $`\rho^m+\rho^n\equiv2\pmod 4`$, a contradiction. Hence $`C=1`$.

**Conclusion.** Steps 5 to 8 show $`G_{f,\{w\}}\subseteq H`$ for every finite place $`w`$ (in the split case through the reduction of Step 5). By Step 4, $`H=G_f`$, that is, $`c_f(g,s)=1`$ for all $`g,s\in G_f`$.

## Formalization

```lean
/-- Triviality of the finite cocycle: every s in G_f lies in the subgroup
`Heisenberg.IsVacuum.cocycleRadical` for the action `stdLattice.finProjAction` on the finite vacuum,
that is, c(g,s) = 1 for all g in G_f. -/
lemma stdLattice.mem_cocycleRadical :
  s ∈ cocycleRadical finProjAction.2 (finProjAction_cocycle_eq_one_of_mem (by simp))
```

---
type: lemma
title: "An invariant branching pairing whose periods over definite U(n) are class integrals"
status: draft
source:
  kind: note
depends_on: [grh_has_gap, grh_has_gap_neg, grh_exists_is_hc_param_of_has_gap, grh_exists_decr_position_eq, grh_exists_branching_matrix, grh_exists_dual_pairing_of_is_hc_param, grh_weyl_gram_pos_def, grh_is_automorphic_alg_form_coeff, grh_integral_alg_form_coeff_block_emb, grh_diagram_weight_apply, grh_fits_ranks_refl, grh_gram_form_apply, grh_sum_diagram_weight_eq_boxes]
uses_definitions: [grh_cm_type_2, grh_is_hc_param_2, grh_weyl_index_fam, grh_weyl_rep, grh_boxes, grh_weyl_norm_sq, grh_space_2, grh_space_is_std, grh_alg_form, grh_of_alg_form, grh_g, grh_reindex, grh_space_quot_measure, grh_std_level_index, grh_class_integral, grh_hc_parameter, grh_alg_form_coeff, grh_is_level_2, grh_block_scalar, grh_conj_weyl_rep, grh_std_space_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_branching_pairing"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "22-58"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md), and let $`\Phi=V_E^\infty`$. Let $`n,n'`$ be finite index sets with $`n`$ nonempty, and $`\sigma\colon n\sqcup\{*\}\to n'`$ a bijection. Let $`\kappa,\kappa'\colon\Phi\to(\mathbb N\to\mathbb N)`$, $`e,e'\colon\Phi\to\mathbb Z`$, $`l\colon\Phi\to(n\to\mathbb Z)`$ and $`l'\colon\Phi\to(n'\to\mathbb Z)`$. Let $`s\colon n\to\mathbb Z^\times`$, $`r\colon\{*\}\to\mathbb Z^\times`$ and $`t\colon n'\to\mathbb Z^\times`$ be sign vectors with $`(s\sqcup r)\circ\sigma^{-1}=t`$ and $`t=\mathbf 1`$. Assume that $`l'`$ is [twice the Harish-Chandra parameter](../definitions/grh_is_hc_param_2.md) of $`(\kappa,e)`$, that $`-l`$ is twice the Harish-Chandra parameter of $`(\kappa',e')`$, and that for every $`w\in\Phi`$ and $`x\in\mathbb Z`$,

```math
\#\{j\in n':x< l'(w,j)\}-\#\{i\in n:x< l(w,i)\}\in\{0,1\}.
```

Write $`I_{m,\lambda}`$ for the [Weyl index set](../definitions/grh_weyl_index_fam.md), $`\rho_{\lambda,d}`$ for the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md), $`\|\cdot\|^2_{G_{m,\lambda}}`$ for the [Weyl squared norm](../definitions/grh_weyl_norm_sq.md), $`\mathrm{diag}_\sigma`$ for the block-diagonal homomorphism of unitary groups relabelled along $`\sigma`$, and $`|\kappa|_{<|n'|}`$ for the [number of boxes](../definitions/grh_boxes.md) in the columns of height below $`|n'|`$. For a ring $`S`$ with involution, $`U_m(S)`$ denotes the matrices $`g\in\mathrm{GL}_m(S)`$ with $`g^*g=1`$.

Then there is an integer matrix $`B`$ with rows indexed by $`I_{n,\kappa'}`$ and columns indexed by $`I_{n',\kappa}`$, with image $`B_R`$ in a ring $`R`$, such that the following hold.

1. There is $`N\colon\Phi\to\mathbb Z`$ such that for every commutative ring $`S`$ with involution, every field $`R`$ of characteristic zero, every family of ring homomorphisms $`f_w\colon S\to R`$ ($`w\in\Phi`$), every $`g\in U_n(S)`$, $`u\in U_{\{*\}}(S)`$, $`v'\in R^{I_{n,\kappa'}}`$ and $`v\in R^{I_{n',\kappa}}`$,

   $`\displaystyle \bigl(\rho_{\kappa',e'}((f_w(g))_w)v'\bigr)^{T}B_R\,\rho_{\kappa,e}\bigl((f_w(\mathrm{diag}_\sigma(g,u)))_w\bigr)v=\Bigl(\prod_{w\in\Phi}\det f_w(u)^{N(w)}\Bigr)\,v'^{T}B_Rv,`$

   with $`f_w`$ applied entrywise; moreover $`|N(w)|\le|\kappa|_{<|n'|}+|e(w)|`$ for every $`w`$, and for every $`M\in\mathbb N`$ with $`|\kappa|_{<|n'|}\le M`$ and all complex $`v',v`$,

   $`\displaystyle |v'^{T}B_{\mathbb C}v|\le (M^M)^3\,\|v'\|_{G_{n,\kappa'}}\,\|v\|_{G_{n',\kappa}},`$

   with $`0^0=1`$.

2. For every $`g`$ in the archimedean factor $`G_\infty(E,t)`$ there is $`c\in\mathbb C`$ such that for every [standard](../definitions/grh_space_is_std.md) [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`V`$ of signs $`s`$, every pair of [algebraic forms](../definitions/grh_alg_form.md) $`\eta\in\mathcal A^{\mathrm{sm}}_{\kappa',e'}(n)`$ and $`\phi\in\mathcal A^{\mathrm{sm}}_{\kappa,e}(n')`$, every $`u\in G_f(E,\{*\})`$ and every level subgroup $`K\le G_f(E,n)`$,

```math
\int_{G(E,s)}F^{-l,s}_\eta(x)\,F^{l',t}_\phi\bigl(\sigma_*(\mathrm{diag}(x,(1,u)))\,(g,1)\bigr)\,d\mu_V(x)=\frac{c}{[K_0:K\cap K_0]}\int_{\Gamma_{I_n,f}\backslash G_f}\eta(h)^{T}B_{\mathbb C}\,\phi(\mathrm{diag}_\sigma(h,u))\,dh_K.
```

Here $`G(E,s)`$ is the [adelic unitary group](../definitions/grh_g.md), $`F^{l,s}_\phi`$ is the [highest-vector coefficient](../definitions/grh_of_alg_form.md) of $`\phi`$ for the parameter $`l`$ and signs $`s`$, $`\mathrm{diag}`$ is the block diagonal homomorphism of adelic unitary groups, $`\sigma_*\colon G(E,s\sqcup r)\to G(E,t)`$ is the [reindexing isomorphism](../definitions/grh_reindex.md), $`\mu_V`$ is the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) of $`V`$, $`[K_0:K\cap K_0]`$ is the [standard level index](../definitions/grh_std_level_index.md), and the right side is the [class integral](../definitions/grh_class_integral.md) normalized at $`K`$ over the finite-adelic image of the rational unitary group $`\Gamma_{I_n,f}`$. The integral on the left is zero when its integrand is not integrable, and division by zero gives zero.

## Proof

Put $`m=|n|\ge1`$; the bijection $`\sigma`$ gives $`|n'|=m+1`$. Evaluating $`(s\sqcup r)\circ\sigma^{-1}=t=\mathbf 1`$ at the images of $`n`$ and of $`*`$ gives $`s=\mathbf 1`$ and $`r=\mathbf 1`$.

**Step 1: a weight for $`l`$.** Since $`-l`$ is twice the Harish-Chandra parameter of $`(\kappa',e')`$, [it has gap](grh_has_gap.md) $`0`$ for the constant signs at every place, hence so does $`l`$ by [negation](grh_has_gap_neg.md). By [the existence of a weight from a gap](grh_exists_is_hc_param_of_has_gap.md) (with $`c=0`$) there are $`\kappa_0\colon\Phi\to(\mathbb N\to\mathbb N)`$ and $`e_0\colon\Phi\to\mathbb Z`$ such that $`l`$ is twice the Harish-Chandra parameter of $`(\kappa_0,e_0)`$.

**Step 2: interlacing.** Fix $`w\in\Phi`$ and write, with the [integer Harish-Chandra parameters](../definitions/grh_hc_parameter.md),

```math
a_p=l_{\kappa,e}(w,p)\ \text{(rank }{m+1}\text{)},\quad 0\le p\le m,\qquad b_q=l_{\kappa_0,e_0}(w,q)\ \text{(rank }{m}\text{)},\quad 0\le q< m .
```

From the formula, $`a_p-a_{p+1}=2\kappa(w,p+1)+2`$ and $`b_q-b_{q+1}=2\kappa_0(w,q+1)+2`$, so both lists are strictly decreasing; moreover every $`a_p`$ has the parity of $`m`$ and every $`b_q`$ the parity of $`m-1`$. As $`l'(w,\cdot)`$ is injective on a set of $`m+1`$ elements with values in $`\{a_0,\dots,a_m\}`$, it is a bijection onto this list, and likewise $`l(w,\cdot)`$ is a bijection onto $`\{b_0,\dots,b_{m-1}\}`$ (this is also the content of [the decreasing positions](grh_exists_decr_position_eq.md)). Hence for every $`x\in\mathbb Z`$,

```math
\#\{j\in n':x< l'(w,j)\}=\#\{p:x< a_p\},\qquad \#\{i\in n:x< l(w,i)\}=\#\{q:x< b_q\}.
```

Let $`0\le q< m`$. If $`b_q>a_q`$, then at $`x=a_q`$ the first count is $`q`$ and the second is at least $`q+1`$, contradicting the lower bound $`0`$ in the interlacing hypothesis. If $`b_q< a_{q+1}`$, then at $`x=b_q`$ the first count is at least $`q+2`$ and the second is $`q`$, contradicting the upper bound $`1`$. By parity $`b_q\ne a_q,a_{q+1}`$, so

```math
a_q>b_q>a_{q+1}\qquad(0\le q< m).
```

**Step 3: splitting $`\kappa`$.** For $`0\le q< m`$ put $`d_w(q)=(b_q-a_{q+1}-1)/2`$. The number $`b_q-a_{q+1}`$ is odd, positive, and at most $`a_q-a_{q+1}-1=2\kappa(w,q+1)+1`$, so $`d_w(q)`$ is an integer with $`0\le d_w(q)\le\kappa(w,q+1)`$. Substituting the formulas,

```math
d_w(q)=e_0(w)-e(w)+\sum_{q< h< m}\kappa_0(w,h)-\sum_{q+1< h\le m}\kappa(w,h).
```

Thus $`d_w(m-1)=e_0(w)-e(w)`$, and $`d_w(h-1)-d_w(h)=\kappa_0(w,h)-\kappa(w,h+1)`$ for $`0< h< m`$. Define $`\beta(w,h)=d_w(h-1)`$ for $`1\le h\le m`$ and $`\beta(w,h)=0`$ for all other $`h`$, and $`\gamma=\kappa-\beta`$. Then $`0\le\beta,\gamma\le\kappa`$, $`\gamma+\beta=\kappa`$, and

```math
\kappa_0(w,h)=\beta(w,h)+\gamma(w,h+1)\quad(0< h< m),\qquad e_0(w)=e(w)+\beta(w,m).
```

**Step 4: the matrix.** Apply [the branching matrix](grh_exists_branching_matrix.md) with $`n_\tau=n`$, $`N_\tau=n'`$, $`\iota_\tau=\sigma`$ at every place, the decomposition $`\gamma+\beta=\kappa`$ (so $`\beta`$ plays the role of $`\kappa'`$ there), cutoff $`q=0`$, and the weights $`(\kappa_0,e_0)`$ and $`(\kappa,e)`$; Step 3 gives its hypotheses. It yields an integer matrix $`b`$ with rows indexed by $`I_{n,\kappa_0}`$ and columns by $`I_{n',\kappa}`$ which is equivariant with the character exponents

```math
N(w)=e(w)+\sum_{0< h\le m}\gamma(w,h),
```

satisfies $`\|b_{\mathbb C}\xi\|^2_{G_{n,\kappa_0}}\le(L^L)^6\|\xi\|^2_{G_{n',\kappa}}`$ whenever $`L\ge\sum_{w}\sum_{h< m}h\,\kappa_0(w,h)`$, and spans the branching maps for $`\sigma,e_0,e`$. Apply [the dual pairing](grh_exists_dual_pairing_of_is_hc_param.md) to $`l`$ for $`(\kappa_0,e_0)`$ and $`-l`$ for $`(\kappa',e')`$; it gives an integer matrix $`A`$ with rows indexed by $`I_{n,\kappa'}`$ and columns by $`I_{n,\kappa_0}`$. Put $`B=Ab`$.

**Equivariance.** Fix $`S,R,(f_w),g,u,v',v`$ and write $`g_R=(f_w(g))_w`$ and $`s_w=\det f_w(u)=f_w(u)\in R^\times`$ (the block $`u`$ is $`1\times1`$, and $`f_w(g)`$ is invertible with inverse $`f_w(g^*)`$). For a matrix $`X`$ over $`S`$, write $`f(X)=(f_w(X))_{w\in\Phi}`$, with each map applied entrywise. Ring homomorphisms commute with block sums and relabelling, so $`f_w(\mathrm{diag}_\sigma(g,u))=\mathrm{diag}_\sigma(f_w(g),s_w)`$. Part 1 of the branching matrix and then part 1 of the dual pairing give

```math
\bigl(\rho_{\kappa',e'}(g_R)v'\bigr)^TA_Rb_R\,\rho_{\kappa,e}\bigl(f(\mathrm{diag}_\sigma(g,u))\bigr)v=\prod_w s_w^{N(w)}\bigl(\rho_{\kappa',e'}(g_R)v'\bigr)^TA_R\,\rho_{\kappa_0,e_0}(g_R)\,b_Rv=\prod_w s_w^{N(w)}\,v'^TA_Rb_Rv ,
```

which is the asserted identity since $`B_R=A_Rb_R`$.

**Exponent bound.** Since $`0\le\gamma\le\kappa`$,

```math
|N(w)|\le|e(w)|+\sum_{0< h\le m}h\,\kappa(w,h)\le|e(w)|+|\kappa|_{< m+1}=|e(w)|+|\kappa|_{<|n'|}.
```

**Norm bound.** At each place, using Step 3,

```math
\sum_{0< h< m}h\,\kappa_0(w,h)=\sum_{0< h< m}h\,\beta(w,h)+\sum_{2\le h\le m}(h-1)\gamma(w,h)\le\sum_{0< h\le m}h\bigl(\beta(w,h)+\gamma(w,h)\bigr)=\sum_{h\le m}h\,\kappa(w,h),
```

and the term $`h=0`$ vanishes; summing over $`w`$, the threshold of the branching estimate is at most $`|\kappa|_{<|n'|}`$. Let $`M\ge|\kappa|_{<|n'|}`$ and $`v',v`$ be complex, and put $`y=b_{\mathbb C}v`$. Part 4 of the dual pairing gives $`z\in\mathbb C^{I_{n,\kappa'}}`$ with $`\|z\|^2_{G_{n,\kappa'}}=\|y\|^2_{G_{n,\kappa_0}}`$ and $`v'^TA_{\mathbb C}y=\langle z,v'\rangle_{G_{n,\kappa'}}`$. The Gram pairing is [positive definite](grh_weyl_gram_pos_def.md), so the Cauchy-Schwarz inequality and the branching estimate with $`L=M`$ give

```math
|v'^TB_{\mathbb C}v|=|\langle z,v'\rangle_{G_{n,\kappa'}}|\le\|z\|_{G_{n,\kappa'}}\|v'\|_{G_{n,\kappa'}}=\|b_{\mathbb C}v\|_{G_{n,\kappa_0}}\|v'\|_{G_{n,\kappa'}}\le(M^M)^3\|v'\|_{G_{n,\kappa'}}\|v\|_{G_{n',\kappa}} .
```

**Step 5: periods.** A standard space $`V`$ with index set $`n`$ has signs $`\mathbf 1`$ and adelic point $`1`$, so its Gram matrix is $`I_n`$ (compare the finite components); thus all [standard spaces](../definitions/grh_space_is_std.md) coincide with the standard space $`V_0=I_n`$, and it suffices to produce $`c`$ for $`V_0`$. Fix $`g\in G_\infty(E,t)`$, put $`z_0=v^+_{\kappa_0,l}`$, and define the linear functional

```math
T_g(v)=\bigl\langle v^+_{\kappa,l'},\ \overline\rho_{\kappa,e}(g^{-1})v\bigr\rangle_{G_{n',\kappa}}\qquad(v\in\mathbb C^{I_{n',\kappa}}).
```

For $`y\in G(E,t)`$ we have $`(y(g,1))_\infty^{-1}=g^{-1}y_\infty^{-1}`$, so by the definition of the [highest-vector coefficient](../definitions/grh_of_alg_form.md), $`F^{l',t}_\phi(y(g,1))=T_g\bigl(\overline\rho_{\kappa,e}(y_\infty^{-1})\phi(y_f)\bigr)`$, which is the [coefficient](../definitions/grh_alg_form_coeff.md) $`F^{T_g}_\phi(y)`$. On the other side put $`\Phi=F^{-l,\mathbf 1}_\eta`$ and $`L_h(v)=\eta(h)^TA_{\mathbb C}v`$. Part 2 of the dual pairing gives $`\Phi(x,h)=L_h\bigl(\overline\rho_{\kappa_0,e_0}(x)z_0\bigr)`$, and $`\Phi`$ is the coefficient of $`\eta`$ along the functional $`\langle v^+_{\kappa',-l},\cdot\rangle_{G_{n,\kappa'}}`$, hence [automorphic](grh_is_automorphic_alg_form_coeff.md) for $`V_0`$: continuous, left invariant under $`\Gamma(V_0)`$ and right invariant under an open subgroup of $`G_f(E,n)`$.

Apply [the period of a coefficient along the block embedding](grh_integral_alg_form_coeff_block_emb.md) to $`V_0`$, the bijection $`\sigma`$ (the sign condition holds as $`s=r=t=\mathbf 1`$), the matrix $`b_{\mathbb C}`$ which spans the branching maps, the functional $`T_g`$ and the vector $`z_0`$. It gives a constant $`c`$, depending only on $`g`$, such that for all $`\phi`$, $`u`$ and every level subgroup $`K`$ (an open subgroup of $`K_0`$, so that $`[K_0:K\cap K_0]=[K_0:K]`$), with the data $`\Phi`$ and $`(L_h)_h`$ just constructed,

```math
\int_{G(E,\mathbf 1)}\Phi(x)\,F^{T_g}_\phi\bigl(\sigma_*(\mathrm{diag}(x,(1,u)))\bigr)\,d\mu_{V_0}(x)=\frac{c}{[K_0:K]}\int_{\Gamma_{I_n,f}\backslash G_f}L_h\bigl(b_{\mathbb C}\,\phi(\mathrm{diag}_\sigma(h,u))\bigr)\,dh_K ,
```

because the block embedding is $`\sigma_*\circ\mathrm{diag}`$ and the finite component of $`\sigma_*(\mathrm{diag}((1,h),(1,u)))`$ is $`\mathrm{diag}_\sigma(h,u)`$. By the identities above, the left side is the period in part 2 and the integrand on the right is $`\eta(h)^TA_{\mathbb C}b_{\mathbb C}\phi(\mathrm{diag}_\sigma(h,u))=\eta(h)^TB_{\mathbb C}\phi(\mathrm{diag}_\sigma(h,u))`$. This proves part 2 and the lemma.

## Formalization

```lean
lemma exists_branching_pairing [Nonempty n] {l l' s t r} {σ : _ ⊕ Unit ≃ n'} (hσ :
  (s ⊕ᵥ r) ∘ σ.symm = t) (ht : t = 1) (h : IsHCParam κ e l') (h' : IsHCParam κ' e' (-l)) (hi :
  ∀ w x, (#{j | x < l' w j} - #{i | x < l w i} : ℤ) ∈ Icc 0 1) : ∃ B : Matrix _ _ ℤ, (∃ N : _ → ℤ,
  (∀ (S R : Type) [CommRing S] [StarRing S] [Field R] [CharZero R] (f : _ → S →+* R) g u v' v,
  weylRep κ' e' (g.1.map <| f ·) *ᵥ v' ⬝ᵥ B.map (↑) *ᵥ weylRep κ e ((U.block σ (g, u)).1.map <|
  f ·) *ᵥ v = (∏ τ, (u.1.map (f τ)).det ^ N τ : Rˣ) * v' ⬝ᵥ B.map (↑) *ᵥ v) ∧ (∀ τ, (N τ).natAbs ≤
  boxes κ (card n') + (e τ).natAbs) ∧ ∀ M, boxes κ (card n') ≤ M → ∀ v' v, ‖v' ⬝ᵥ B.map (↑) *ᵥ v‖ ≤
  ((M ^ M) ^ 3 :) * √(weylNormSq v') * √(weylNormSq v)) ∧ ∀ g, ∃ c, ∀ (V : Space E n s) [V.IsStd]
  (η : AlgForm n _ e') (φ : AlgForm _ _ e) u K [IsLevel K], ∫ x, ofAlgForm (-l) s η x *
  ofAlgForm l' t φ (G.reindex σ hσ (.sum (x, 1, u)) * (g, 1)) ∂V.quotMeasure = c / stdLevelIndex K *
  classIntegral stdRatPoints K fun h ↦ η.1 h ⬝ᵥ B.map (↑) *ᵥ φ.1 (U.block σ (h, u)) :=
```

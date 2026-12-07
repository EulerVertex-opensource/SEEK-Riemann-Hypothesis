---
type: lemma
title: "Factorization of the pairing of Heisenberg combinations"
status: draft
source:
  kind: note
depends_on: [grh_is_schwartz_bruhat_integrable_on, grh_data_inner_rho, grh_fin_heis_op_proj_on, grh_schrodinger_act_box_indicator, grh_proj_on_fin_heis_op, grh_proj_on_union, grh_data_inner_proj_on, grh_schrodinger_act_schrodinger_act, grh_weil_model_complete_schwartz_bruhat, grh_psi0_congr, grh_mem_std_lattice_iff_psi0]
uses_definitions: [grh_data_inner, grh_heisenberg_comb, grh_local_inner, grh_schrodinger_comb, grh_proj_on, grh_fin_vec_2, grh_schrodinger_act, grh_weil_data, grh_space_2, grh_std_lattice_psi0, grh_fin_heis_op, grh_is_schwartz_bruhat_2, grh_fin_heis, grh_adelic_sum, grh_semichar, grh_lattice_measure, grh_std_lattice_2, grh_integral_box_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.dataInner_heisenbergComb"
  module: "Lib.Weil.MixedModel.Names"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/Names.lean"
  lines: "65-79"
  statement_hash: "f3e3a6244903"
  proof_hash: "31de68f22ce8"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$, and let $`S`$ be a subset of the finite places of $`E`$. Assume $`S\cap\overline S=\varnothing`$, where $`\overline S`$ is the conjugate of $`S`$. For every [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`V`$ for $`(E,n,s)`$, every pair of finitely supported functions $`c,c':X\to\mathbb C`$ on $`X=(\mathbb A_{E,f})^n`$, and every $`f,f'\in\mathcal S(V)`$, one has

```math
\big\langle C^{\mathrm H}_{V,S}(c)f,C^{\mathrm H}_{V,S}(c')f'\big\rangle_V
=\big\langle C^{\mathrm{Sch}}_S(c),C^{\mathrm{Sch}}_S(c')\big\rangle_S\,\big\langle P^S_V f,P^S_V f'\big\rangle_V.
```

Here $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`g`$ such that $`g^*Jg`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. In this equation $`J`$ is embedded diagonally using the chosen CM type. The space $`\mathcal S(V)`$ is the adelic Heisenberg vacuum model of signs $`s`$, and $`\langle\cdot,\cdot\rangle_V`$ is its [data pairing](../definitions/grh_data_inner.md). Both pairings are conjugate-linear in the first variable. For a set $`R`$ of finite places, write $`e_R`$ for the finite adele with components $`1`$ on $`R`$ and $`0`$ elsewhere. Let $`\Lambda_R\subseteq X`$ be the integral box, the subgroup of vectors integral at every place of $`R`$, let $`\mathbf 1_{\Lambda_R}`$ be its indicator, and let $`\mu_f`$ be the additive Haar measure on $`X`$ assigning mass $`1`$ to the everywhere integral lattice. The [local pairing](../definitions/grh_local_inner.md) is

```math
\langle\Phi,\Psi\rangle_S=\int_{\Lambda_{S^c}}\overline{\Phi(x)}\,\Psi(x)\,d\mu_f(x).
```

Write $`T=S\cup\overline S`$ for the conjugation closure of $`S`$ and let $`\psi_0`$ be the [character](../definitions/grh_std_lattice_psi0.md) $`a\mapsto\psi_f(j\alpha\overline\alpha\,a)`$ from the Weil datum. With $`y^*v=\sum_{i\in n}\overline{y_i}v_i`$, the [Schrödinger translation above](../definitions/grh_schrodinger_act.md) $`S`$ is $`\sigma_S(y)\Phi(x)=\psi_0(\tfrac12 y^*(e_S(2x+y)))\Phi(x+y)`$. Write $`P^S_V`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md), the strong average of the [finite Heisenberg operators](../definitions/grh_fin_heis_op.md) $`\varrho_f(e_Tu)`$ over the everywhere integral lattice with respect to $`\mu_f`$. The [Heisenberg combination](../definitions/grh_heisenberg_comb.md) and the [Schrödinger combination](../definitions/grh_schrodinger_comb.md) are

```math
C^{\mathrm H}_{V,S}(c)f=\sum_{y\in\mathrm{supp}(c)}c(y)\,\varrho_V(\lambda_f(e_Ty))P^S_Vf,
\qquad
C^{\mathrm{Sch}}_S(c)=\sum_{y\in\mathrm{supp}(c)}c(y)\,\sigma_S(y) \mathbf 1_{\Lambda_S},
```

where the [finite-place vector embedding](../definitions/grh_fin_vec_2.md) $`\lambda_f(a)`$ has zero infinite part and finite part $`\alpha a`$.

## Proof

Put $`P=P^S_V`$, $`u=Pf`$, $`u'=Pf'`$, and $`U_y=\varrho_V(\lambda_f(e_Ty))`$. For each $`y`$, the function $`\sigma_S(y) \mathbf 1_{\Lambda_S}`$ is [Schwartz–Bruhat](../definitions/grh_is_schwartz_bruhat_2.md) above $`S`$: the box indicator $`\mathbf 1_{\Lambda_S}`$ and its translate $`x\mapsto\mathbf 1_{\Lambda_S}(x+y)`$ are Schwartz–Bruhat above $`S`$ by parts 2 and 3 of [Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md), and multiplying by the continuous phase $`x\mapsto\psi_0(\tfrac12 y^*e_S(2x+y))`$ preserves invariance under $`x\mapsto e_Sx`$ (as $`e_S^2=e_S`$), local constancy (since $`\psi_0`$ is trivial on the open subgroup $`\widehat{\mathcal O}_E`$ by [invariance of the finite adelic character under integral adeles and conjugate sums](grh_psi0_congr.md) with $`b=t=0`$, hence locally constant), and compact projected support. Its local constancy makes its complex conjugate continuous. Thus the [integrability of a continuous function times a Schwartz–Bruhat function on an integral box](grh_is_schwartz_bruhat_integrable_on.md) makes every product $`\overline{\sigma_S(y) \mathbf 1_{\Lambda_S}}\,\sigma_S(w) \mathbf 1_{\Lambda_S}`$ integrable on $`\Lambda_{S^c}`$. We may expand the local pairing by linearity of integration over finite sums. Expanding the model pairing by sesquilinearity gives the same coefficient $`\overline{c(y)}c'(w)`$ for each $`(y,w)`$. It therefore suffices to prove

```math
\langle U_yu,U_{y+z}u'\rangle_V
=\langle \sigma_S(y) \mathbf 1_{\Lambda_S},\sigma_S(y+z)\mathbf 1_{\Lambda_S}\rangle_S\,\langle u,u'\rangle_V
```

for all $`y,z\in X`$, since any $`w`$ can be written as $`y+z`$.

Let $`b=\beta_f(-e_Ty,e_T(y+z))`$, where $`\beta_f`$ is the bicharacter of the [finite Heisenberg datum](../definitions/grh_fin_heis.md) $`\mathsf H_f`$. The [orthogonal-sum coordinates](../definitions/grh_adelic_sum.md) $`\Sigma_s`$ send $`(0,a)`$ to $`\lambda_f(a)`$. Their bicharacter identity identifies the adelic bicharacter on these vectors with $`\beta_f`$, because the infinite factor at $`(0,0)`$ is $`1`$. Since [Heisenberg operators preserve the adelic sesquilinear pairing](grh_data_inner_rho.md), applying $`U_{-y}`$ simultaneously to both entries preserves the pairing. The Heisenberg multiplication law gives $`U_{-y}U_y=1`$, since $`\beta_f(-e_Ty,e_Ty)=1`$ by alternation and multiplicativity, and the operator at zero is the identity. The same multiplication law gives $`U_{-y}U_{y+z}=b U_z`$. Hence

```math
\langle U_yu,U_{y+z}u'\rangle_V=b\,\langle u,U_z u'\rangle_V.
```

To compute the local factor, set $`t_w(x)=\tfrac12 w^*e_S(2x+w)`$ and $`C=(\sigma_S(-y)\sigma_S(y+z)\mathbf 1_{\Lambda_S})(0)`$. Directly from the definition of the action,

```math
C=\psi_0\big(t_{y+z}(-y)-t_y(-y)\big)\mathbf 1_{\Lambda_S}(z),
```

because $`t_{-y}(0)=-t_y(-y)`$. The difference of phases at $`x`$ is $`t_{y+z}(x)-t_y(x)=t_{y+z}(-y)-t_y(-y)+z^*e_S(x+y)`$. Also $`\mathbf 1_{\Lambda_S}(x+y)\mathbf 1_{\Lambda_S}(x+y+z)=\mathbf 1_{\Lambda_S}(x+y)\mathbf 1_{\Lambda_S}(z)`$ since $`\Lambda_S`$ is an additive subgroup. Using the unit modulus of $`\psi_0`$ and $`\mathbf 1_{\Lambda_S}(z)^2=\mathbf 1_{\Lambda_S}(z)`$ now gives the pointwise identity

```math
\overline{(\sigma_S(y) \mathbf 1_{\Lambda_S})(x)}(\sigma_S(y+z)\mathbf 1_{\Lambda_S})(x)
= \mathbf 1_{\Lambda_S}(x+y)\,\psi_0\big(z^*e_S(x+y)\big)\,C\,\mathbf 1_{\Lambda_S}(z).
```

Integrating this identity over $`\Lambda_{S^c}`$ with respect to the [additive Haar measure](../definitions/grh_lattice_measure.md) $`\mu_f`$ gives

```math
\langle \sigma_S(y) \mathbf 1_{\Lambda_S},\sigma_S(y+z)\mathbf 1_{\Lambda_S}\rangle_S
= \int_{\Lambda_{S^c}} \mathbf 1_{\Lambda_S}(x+y)\,\psi_0\big(z^*e_S(x+y)\big)\,C\,\mathbf 1_{\Lambda_S}(z)\,d\mu_f(x).
```

Since $`e_S`$ vanishes at every place in $`S^c`$, we have $`-e_Sy\in\Lambda_{S^c}`$, so translating $`x\mapsto x-e_Sy`$ preserves the additive subgroup $`\Lambda_{S^c}`$ and the additive Haar measure $`\mu_f`$. Because $`e_S^2=e_S`$, we have $`e_S(x-e_Sy+y)=e_Sx`$, and since membership in $`\Lambda_S`$ depends only on the components at $`S`$, $`\mathbf 1_{\Lambda_S}(x-e_Sy+y)=\mathbf 1_{\Lambda_S}(x)`$. Pulling out the constant $`C\,\mathbf 1_{\Lambda_S}(z)`$ yields

```math
\langle \sigma_S(y) \mathbf 1_{\Lambda_S},\sigma_S(y+z)\mathbf 1_{\Lambda_S}\rangle_S
= \left(\int_{\Lambda_{S^c}} \mathbf 1_{\Lambda_S}(x)\,\psi_0(z^*e_Sx)\,d\mu_f(x)\right) C\,\mathbf 1_{\Lambda_S}(z).
```

The subgroup $`\Lambda_S`$ is open—being the preimage of the open [standard lattice](../definitions/grh_std_lattice_2.md) $`\widehat{\mathcal O}_E^{\,n}`$ under the continuous map $`x\mapsto e_Sx`$—and therefore Borel measurable. Multiplying by $`\mathbf 1_{\Lambda_S}`$ restricts the integral to $`\Lambda_{S^c}\cap\Lambda_S=\widehat{\mathcal O}_E^{\,n}`$. Set $`w=\overline{e_S}\,z=e_{\overline S}z`$, where $`\overline{e_S}=e_{\overline S}`$ because CM conjugation permutes the finite places by $`v\mapsto\overline v`$. Then $`w^*x=\sum_{i\in n}\overline{(\overline{e_S}\,z_i)}\,x_i=\sum_{i\in n}e_S\,\overline{z_i}\,x_i=z^*e_Sx`$ for all $`x\in X`$. Let $`I=\int_{\widehat{\mathcal O}_E^{\,n}}\psi_0(w^*x)\,d\mu_f(x)`$; this integral is well defined since $`x\mapsto\psi_0(w^*x)`$ is continuous on the compact subgroup $`\widehat{\mathcal O}_E^{\,n}`$. For any $`v\in\widehat{\mathcal O}_E^{\,n}`$, translating $`x\mapsto x+v`$ on $`\widehat{\mathcal O}_E^{\,n}`$ gives $`I=\psi_0(w^*v)I`$ by additive invariance of $`\mu_f`$ and additivity of $`\psi_0`$. Hence $`I=0`$ if $`\psi_0(w^*v)\ne 1`$ for some $`v\in\widehat{\mathcal O}_E^{\,n}`$, and $`I=\mu_f(\widehat{\mathcal O}_E^{\,n})=1`$ if $`\psi_0(w^*v)=1`$ for all $`v\in\widehat{\mathcal O}_E^{\,n}`$. Now $`\overline{w^*v}=v^*w`$, and [invariance of the finite adelic character under integral adeles and conjugate sums](grh_psi0_congr.md) (applied with $`a=\overline u`$, $`b=-u`$, $`t=u`$, and $`o=0\in\widehat{\mathcal O}_E`$) gives $`\psi_0(\overline u)=\psi_0(-u)=\psi_0(u)^{-1}`$ for all $`u\in\mathbb A_{E,f}`$. Thus $`\psi_0(w^*v)=1`$ for all $`v\in\widehat{\mathcal O}_E^{\,n}`$ if and only if $`\psi_0(v^*w)=1`$ for all $`v\in\widehat{\mathcal O}_E^{\,n}`$. By [self-duality of the standard finite adelic lattice](grh_mem_std_lattice_iff_psi0.md), whose hypotheses on $`E`$, its CM type, $`\mathcal W_E`$, and the finite index set $`n`$ are satisfied, this holds if and only if $`w\in\widehat{\mathcal O}_E^{\,n}`$, that is, $`e_{\overline S}z\in\widehat{\mathcal O}_E^{\,n}`$, or equivalently $`z\in\Lambda_{\overline S}`$. Consequently $`I=\mathbf 1_{\Lambda_{\overline S}}(z)`$, and since $`T=S\cup\overline S`$ we obtain $`\langle \sigma_S(y) \mathbf 1_{\Lambda_S},\sigma_S(y+z)\mathbf 1_{\Lambda_S}\rangle_S=\mathbf 1_{\Lambda_{\overline S}}(z)\mathbf 1_{\Lambda_S}(z)C=\mathbf 1_{\Lambda_T}(z)C`$. By the [composition law for the Schrödinger operators](grh_schrodinger_act_schrodinger_act.md), using $`S\cap\overline S=\varnothing`$, we have $`C=b(\sigma_S(z) \mathbf 1_{\Lambda_S})(0)`$.

Write $`a=e_Tz`$ and $`q=\mathrm{sc}(a)`$, where $`\mathrm{sc}`$ is the [semicharacter](../definitions/grh_semichar.md). The definition of the finite Heisenberg operator gives $`\varrho_f(a)=qU_z`$, since $`e_Ta=a`$. The scalar $`q`$ is nonzero by the nonvanishing of the semicharacter. If $`z\in\Lambda_T`$, then $`a`$ lies in the everywhere integral lattice by the definition of $`\Lambda_T`$. By the [invariance of the finite Heisenberg average under lattice translations](grh_fin_heis_op_proj_on.md), $`qU_z u'=u'`$. Evaluating the [Schrödinger invariance of the box indicator after semicharacter correction](grh_schrodinger_act_box_indicator.md) at zero gives $`q(\sigma_S(z) \mathbf 1_{\Lambda_S})(0)=\mathbf 1_{\Lambda_S}(0)=1`$. The model coefficient is consequently $`bq^{-1}\langle u,u'\rangle_V`$, and the local coefficient is $`bq^{-1}`$.

If $`z\notin\Lambda_T`$, the local coefficient is zero. On the model side, the [projection on a union of finite places](grh_proj_on_union.md) and $`S\cup S=S`$ imply $`P^2=P`$, so $`Pu'=u'`$. Apply the [projection of a finite Heisenberg translate of a fixed vector](grh_proj_on_fin_heis_op.md) to $`u'`$ and $`a`$. It gives $`P(qU_z u')=\mathbf 1_{\Lambda_T}(a)qU_z u'`$. The definition of $`\Lambda_T`$ and $`e_Ta=a`$ give $`\mathbf 1_{\Lambda_T}(a)=\mathbf 1_{\Lambda_T}(z)=0`$. Linearity of $`P`$ and $`q\ne0`$ imply $`PU_z u'=0`$. By the [self-adjointness of the averaging operator](grh_data_inner_proj_on.md), $`\langle u,U_z u'\rangle_V=\langle f,PU_z u'\rangle_V=0`$. This proves the coefficient identity in both cases, and summing it with the weights $`\overline{c(y)}c'(w)`$ gives the claimed factorization.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/Names.lean#L65-L79)

```lean
lemma dataInner_heisenbergComb c c' f f' :
  V.dataInner (V.heisenbergComb S c f) (V.heisenbergComb S c' f') = localInner S
  (schrodingerComb S c) (schrodingerComb S c') * V.dataInner (V.projOn S f) (V.projOn S f') := by
  simp [mul_mul_mul_comm,
    (integrableOn (continuous_conj.comp' (locally_constant S).continuous)).const_mul]
  congr! 2 with z - y
  obtain ⟨z, rfl⟩ := add_left_surjective y z
  rw [← dataInner_rho _ (finVec (idem S.conjClosure • -y)), fourier_boxIndicator y z
    (schrodingerAct S (-y) (schrodingerAct S (y + z) (boxIndicator n S)) 0)]
  by_cases hy : z ∈ integralBox n S.conjClosure
  nth_rw 4 [← V.finHeisOp_projOn hy]; have :=
    congrFun (schrodingerAct_boxIndicator hS hy) 0; simp_all; grind
  have := V.projOn_finHeisOp (S.union_self ▸ V.projOn_union f').symm (idem S.conjClosure • z)
  any_goals simp_all [dataInner_projOn, schrodingerAct, integralBox, -mem_stdLattice, apply_ite]
  grind [add_mem_cancel_left]
```

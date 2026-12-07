---
type: definition
title: "Theta descent from $T$ to $S$ with polynomial and modulus data"
status: draft
depends_on: [grh_form_lift, grh_pair_theta_ker, grh_mod_datum, grh_poly_vector, grh_weil_data, grh_std_form_2, grh_modulus_lift_fn, grh_vec_to_mat, grh_name, grh_heisenberg_comb, grh_schrodinger_comb, grh_vac_elem, grh_integrated, grh_rapid_functions, grh_lift_bilin, grh_space_lift]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "modDescent"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "369-370"
  statement_hash: "6eebf459617e"
  proof_hash: "c307501057f8"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Equip $`E`$ with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. This includes a primitive $`5040`$th root of unity in $`E`$ and a continuous unitary Hecke character $`\upsilon`$ of $`E`$, trivial on $`E^\times`$, with $`\upsilon(\bar z)=\upsilon(z)^{-1}`$. When the finite part of $`z`$ is a unit of the integral finite adeles, $`\upsilon(z)=\prod_{w\mid\infty}z_w/|z_w|`$. The data also include $`j\in E`$ and a finite idele $`\alpha`$ with $`\bar j=-j`$, $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place, and $`(1-j^{-1})/2`$ integral over $`\mathbb Z`$. At every finite place $`w`$, the multiplicative valuation of $`(j\alpha\bar\alpha)_w`$ is the value corresponding to the multiplicity of $`w`$ in the different of $`E/\mathbb Q`$. At each finite place fixed by conjugation, $`\upsilon`$ takes the value $`-1`$ on the idele of the chosen local uniformizer.

Let $`n,n'`$ be finite index sets with sign functions $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$. Let $`S`$ and $`T`$ be Hermitian spaces with adelic frames for these signs, respectively. For a space $`V`$ on index set $`I`$ with signs $`\sigma`$, the data are a matrix $`J_V`$ over $`E`$ and a frame $`x_V\in\mathrm{GL}_I(\mathbb A_E)`$. They satisfy $`x_V^*J_{V,\mathbb A}x_V=J_{\sigma,\mathbb A}`$, where $`J_{V,\mathbb A}`$ is the entrywise adelic image of $`J_V`$ and the [standard form](grh_std_form_2.md) $`J_{\sigma,\mathbb A}`$ is $`\mathrm{diag}(\sigma)`$ at every infinite place and the identity at the finite places. Let $`a`$ assign to each finite index set $`I`$ a continuous circle-valued character $`a(I)`$ of the adelic norm-one group, trivial on its rational points.

Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ such that for every finite place $`w`$ dividing $`\mathfrak m`$, the conjugate place $`\bar w`$ does not divide $`\mathfrak m`$. Write $`R=\mathcal O_E/\mathfrak m`$ and $`\mathcal I=V_E^\infty\times(n'\times n)`$. Take a complex polynomial $`P`$ in the variables indexed by $`\mathcal I`$ and a function $`\Psi\colon\mathrm{Mat}_{n'\times n}(R)\to\mathbb C`$. Finally, take arbitrary functions $`e'\colon G_\infty(E,s')\to\mathbb C`$ and $`e\colon G_\infty(E,s)\to\mathbb C`$, in that order. Here $`G_\infty(E,\sigma)=\prod_{w\mid\infty}U(\mathrm{diag}\sigma)`$ and $`G(E,\sigma)=G_\infty(E,\sigma)\times G_f(E,I)`$, with $`G_f(E,I)`$ the unitary group of the identity form on finite adelic matrices. The space $`\mathcal A(V,b)`$ consists of the bounded complex-valued functions $`F`$ on $`G(E,\sigma)`$ that are automorphic for $`V`$, with $`R_\infty(b)F=F`$ required whenever $`b`$ is integrable, where $`R_\infty(b)`$ is the right convolution by $`b`$.

Put $`H=\mathrm{Hom}(S,T)`$ and $`X=\mathcal S(H)`$, the adelic Heisenberg model of $`H`$. Its matrix and frame are $`J_T\otimes J_S^{-\mathsf T}`$ and $`x_T\otimes x_S^{-\mathsf T}`$. The Fock coordinate $`(w,i,j)\in\mathcal I`$ has sign $`\epsilon_{w,i,j}=s'(i)s(j)`$. The archimedean datum is the [polynomial Fock vector](grh_poly_vector.md)

```math
v(P)(z)=P(\zeta(z))\exp\!\left(-\tfrac12\sum_{k\in\mathcal I}|z_k|^2\right),\qquad
\zeta_k(z)=\begin{cases}\overline{z_k},&\epsilon_k=1,\\ z_k,&\epsilon_k=-1.\end{cases}
```

Let $`D`$ be the set of finite places dividing $`\mathfrak m`$. Let $`\widetilde\Psi=\mathrm{infl}_{\mathfrak m}(\Psi\circ\mathrm{vec}^{-1})`$ be the [inflation](grh_modulus_lift_fn.md) of $`\Psi`$, read on [index pairs](grh_vec_to_mat.md). On a finite adelic vector indexed by $`n'\times n`$, this evaluates $`\Psi`$ on the matrix of coordinatewise reductions modulo $`\mathfrak m`$ when all coordinates are integral at every place in $`D`$, and is zero otherwise. The datum in $`X`$ is the [modulus datum](grh_mod_datum.md) $`v(P)\otimes\Psi\otimes\varphi^\circ`$, namely

```math
\phi=I_H(v(P))\bigl(\mathcal N_D(\widetilde\Psi)\,\varphi^\circ_H\bigr).
```

The [naming operator](grh_name.md) $`\mathcal N_D`$ uses the [Heisenberg combination map](grh_heisenberg_comb.md) $`C^{\mathrm H}_{H,D}`$ at the places in $`D`$ with the coefficients selected by the chosen generalized inverse of the [Schrödinger combination map](grh_schrodinger_comb.md) $`C^{\mathrm{Sch}}_D`$. Thus the named finite datum acts on the [vacuum vector](grh_vac_elem.md) $`\varphi^\circ_H`$, with the vacuum used away from $`D`$. The [integrated Heisenberg operator](grh_integrated.md) $`I_H(v(P))`$ integrates the archimedean Heisenberg action in Fock coordinates against $`v(P)`$ with measure $`\pi^{-|\mathcal I|}`$ times Lebesgue measure.

Let $`K=\mathcal K^{S,T}_{a(n),a(n')}`$ be the [pair theta kernel](grh_pair_theta_ker.md). Its representation on $`X`$ sends $`(g,h)`$ to the Weil operator of the action $`Y\mapsto hYg^{-1}`$ on $`H`$, multiplied by $`a(n)(\det h)a(n')(\det g)^{-1}`$. Its functional is the theta functional $`\theta_H`$. The swapped kernel $`K^{\mathrm{sw}}`$ for $`(T,S)`$ uses the representation $`(h,g)\mapsto\omega_K(g,h)`$ and the same functional on $`X`$. We write $`\Theta^{T\to S}_{P,\Psi}`$ (for fixed $`e',e`$) for the descent, the complex-linear map

```math
\Theta^{T\to S}_{P,\Psi}=\Theta^{\mathrm{form}}_{K^{\mathrm{sw}}}(\phi,\,\cdot\,)\colon \mathcal A(T,e')\longrightarrow \mathcal A(S,e),
```

given by the [chosen bilinear theta lift on spaces of forms](grh_form_lift.md). Explicitly, let $`r_T`$ be the chosen linear left inverse of the inclusion of the space $`\mathcal A^{\mathrm{rd}}(T)`$ of [rapidly decreasing automorphic functions](grh_rapid_functions.md) into the space of all functions on $`G(E,s')`$. Let $`r_S`$ be the chosen linear left inverse of the inclusion of $`\mathcal A(S,e)`$ into the space of all functions on $`G(E,s)`$. These are the left inverses used by $`\Theta^{\mathrm{form}}`$. For $`F\in\mathcal A(T,e')`$ with underlying function $`\underline F`$, the defining value is

```math
\Theta^{T\to S}_{P,\Psi}(F)=r_S\bigl(\Theta_{K^{\mathrm{sw}}}(\phi,r_T(\underline F))\bigr).
```

Here $`\Theta_{K^{\mathrm{sw}}}`$ is the [bilinear theta lift](grh_lift_bilin.md), the [theta lift](grh_space_lift.md) for the swapped kernel on rapidly decaying automorphic functions. When $`\underline F`$ is rapidly decaying and its lift belongs to $`\mathcal A(S,e)`$, the two left inverses recover the corresponding included elements, so the defining value is that lift.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L369-L370)

```lean
/-- The descent: the theta lift of forms of type e′ on T to forms of type e on S, for the same
kernel and datum as `modLift`. -/
abbrev modDescent e' e :=
  formLift (pairThetaKer S T (a n) (a n')).swap e' e (modDatum S T 𝔪 Ψ (polyVector _ P))
```

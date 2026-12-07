---
type: definition
title: "Theta lift with polynomial and residue-ring data"
status: draft
depends_on: [grh_form_lift, grh_pair_theta_ker, grh_mod_datum, grh_poly_vector, grh_weil_data, grh_space_2, grh_name, grh_heisenberg_comb, grh_schrodinger_comb, grh_vac_elem, grh_integrated]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "modLift"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "364-365"
  statement_hash: "9ca467f1ee55"
  proof_hash: "4d61146afb67"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and equip $`E`$ with fixed [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets with sign functions $`s:n\to\{\pm1\}`$ and $`s':n'\to\{\pm1\}`$. Take [spaces](grh_space_2.md) $`S`$ for $`(n,s)`$ and $`T`$ for $`(n',s')`$. Each space consists of a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ such that $`x^*Jx`$, with $`J`$ embedded in the adeles, is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places, using $`s'`$ for $`T`$.

For every finite index set $`I`$, let $`a(I)`$ be a continuous circle-valued character of the norm-one ideles of $`E`$ that is trivial on the rational norm-one points. Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ such that no finite prime and its conjugate both divide $`\mathfrak m`$. Put $`A=V_E^\infty\times(n'\times n)`$. Take a complex polynomial $`P`$ in variables indexed by $`A`$ and a function $`\Psi:\mathrm{Mat}_{n'\times n}(\mathcal O_E/\mathfrak m)\to\mathbb C`$. Finally, take arbitrary functions $`e:G_\infty(E,s)\to\mathbb C`$ and $`e':G_\infty(E,s')\to\mathbb C`$, where $`G_\infty(E,s)`$ is the product over the infinite places of the complex unitary group of $`\mathrm{diag}(s)`$.

Write $`V=\mathrm{Hom}(S,T)`$ for the framed Hermitian space with Gram matrix $`J_T\otimes J_S^{-\mathsf T}`$ and frame $`x_T\otimes x_S^{-\mathsf T}`$. Use the [pair theta kernel](grh_pair_theta_ker.md) $`K=\mathcal K^{S,T}_{a(n),a(n')}`$ on $`\mathcal S(V)`$ with characters $`a(n),a(n')`$ in that order. Its value on $`g`$ in the adelic unitary group of $`S`$, $`h`$ in that of $`T`$, and $`\phi\in\mathcal S(V)`$ is $`\theta_V(\omega_{a(n),a(n')}(g,h)\phi)`$. Here $`\theta_V`$ is the theta functional of $`V`$, and the pair Weil action is the Weil operator for $`X\mapsto hXg^{-1}`$ multiplied by $`a(n)(\det h)\,a(n')(\det g)^{-1}`$.

For $`z\in\mathbb C^A`$, let $`\zeta(z)_{w,i,j}=\overline{z_{w,i,j}}`$ when $`s'(i)s(j)=1`$ and $`\zeta(z)_{w,i,j}=z_{w,i,j}`$ when $`s'(i)s(j)=-1`$. The archimedean Fock vector is the [polynomial vector](grh_poly_vector.md)
```math
v(P)(z)=P(\zeta(z))\exp\!\left(-\tfrac12\sum_{q\in A}|z_q|^2\right).
```
Let $`D`$ be the set of finite places dividing $`\mathfrak m`$. On finite adelic vectors indexed by $`n'\times n`$, let $`f_\Psi`$ be $`\Psi`$ evaluated at the entrywise reduction modulo $`\mathfrak m`$ if every entry is integral at every place in $`D`$, and zero otherwise. The reduction uses only the components at $`D`$, with the vector read as a matrix. The datum in $`\mathcal S(V)`$ is the [modulus datum](grh_mod_datum.md) $`v(P)\otimes\Psi\otimes\varphi^\circ`$, namely
```math
\phi=I_V(v(P))\bigl(\mathcal N_D(f_\Psi)\,\varphi^\circ_V\bigr).
```
Here the [naming operator](grh_name.md) $`\mathcal N_D`$ applies the [Heisenberg combination map](grh_heisenberg_comb.md) $`C^{\mathrm H}_{V,D}`$ to the coefficients obtained from the chosen generalized inverse of the [Schrödinger combination map](grh_schrodinger_comb.md) $`C^{\mathrm{Sch}}_D`$. It acts on the [vacuum vector](grh_vac_elem.md) $`\varphi^\circ_V`$, providing the finite datum at $`D`$ with vacuum elsewhere. The [integrated Heisenberg operator](grh_integrated.md) $`I_V(v(P))`$ integrates the archimedean Heisenberg action against $`v(P)`$ in Fock coordinates.

For a framed space $`U`$, its type-$`b`$ form space $`\mathcal A(U,b)`$ consists of the bounded automorphic functions $`F`$ on its adelic unitary group satisfying $`R_\infty(b)F=F`$ whenever $`b`$ is integrable, where $`R_\infty(b)`$ is the right convolution by $`b`$. Let $`i_S`$ be the inclusion of $`\mathcal A(S,e)`$ into the space of all complex-valued functions on the adelic unitary group of $`S`$. Let $`r_S`$ be the chosen linear left inverse to the inclusion of its rapidly decaying automorphic functions into that same function space. Let $`r_T`$ be the chosen linear left inverse to the inclusion of $`\mathcal A(T,e')`$ into the corresponding function space for $`T`$. Write $`B_K(\phi,y)`$ for the bilinear theta lift of a rapidly decaying automorphic function $`y`$ with datum $`\phi`$, taking values in functions on the adelic unitary group of $`T`$. We write $`\Theta^{S\to T}_{P,\Psi}`$ (for fixed $`a,\mathfrak m,e,e'`$) for the complex-linear map, the [chosen bilinear theta lift on spaces of forms](grh_form_lift.md) with datum $`\phi`$:
```math
\Theta^{S\to T}_{P,\Psi}:\ \mathcal A(S,e)\longrightarrow \mathcal A(T,e'),\qquad
F\longmapsto r_T\!\left(B_K\!\left(\phi,r_S(i_S F)\right)\right).
```
If $`F`$ is rapidly decaying and its theta lift with datum $`\phi`$ belongs to $`\mathcal A(T,e')`$, the two left inverses recover $`F`$ and its lifted form at their respective steps.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L364-L365)

```lean
/-- The theta lift of forms of type e on S to type e′ on T, with characters a(n), a(n′) and
datum the polynomial P at infinity, Ψ modulo 𝔪. -/
abbrev modLift e e' :=
  formLift (pairThetaKer S T (a n) (a n')) e e' (modDatum S T 𝔪 Ψ (polyVector _ P))
```

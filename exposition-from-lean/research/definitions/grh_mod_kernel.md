---
type: definition
title: "Theta kernel for a residue-matrix function and a polynomial"
status: draft
depends_on: [grh_pair_theta, grh_poly_vector, grh_mod_datum, grh_weil_data, grh_name, grh_heisenberg_comb, grh_schrodinger_comb, grh_vac_elem, grh_integrated, grh_space_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "modKernel"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "71-71"
  statement_hash: "b3185b6685d6"
  proof_hash: "fe6079f25e62"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets with sign functions $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$. Let $`S=(J_S,x_S)`$ and $`T=(J_T,x_T)`$ be the corresponding Hermitian spaces with adelic frames. Thus $`J_S`$ is a square matrix over $`E`$ indexed by $`n`$, and $`x_S`$ is an invertible adelic matrix such that $`x_S^*J_Sx_S`$, with $`J_S`$ embedded diagonally into the adeles, equals $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. The data of $`T`$ satisfy the same conditions with $`n',s'`$.

Choose continuous circle-valued characters $`a,b`$ of the norm-one adelic group $`U(1)(\mathbb A_E)`$ that are trivial on the diagonally embedded $`E`$-points. Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ such that, for every finite place $`w`$, if $`w`$ divides $`\mathfrak m`$ then its conjugate $`\bar w`$ does not. Take any function $`\Psi:\mathrm{Mat}_{n'\times n}(\mathcal O_E/\mathfrak m)\to\mathbb C`$ and any complex polynomial $`P`$ in variables indexed by $`Q=V_E^\infty\times(n'\times n)`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$.

Write $`V=\mathrm{Hom}(S,T)`$ for the space with Gram matrix $`J_T\otimes J_S^{-\mathsf T}`$ and adelic frame $`x_T\otimes x_S^{-\mathsf T}`$, where the exponent denotes inverse transpose. At coordinate $`(w,i,j)\in Q`$ the sign is $`\varepsilon_{w,i,j}=s'(i)s(j)`$. For $`z\in\mathbb C^Q`$, let $`\zeta(z)_{w,i,j}`$ be $`\overline{z_{w,i,j}}`$ if $`\varepsilon_{w,i,j}=1`$ and $`z_{w,i,j}`$ if $`\varepsilon_{w,i,j}=-1`$. The [polynomial vector](grh_poly_vector.md) of $`P`$ in the archimedean Fock space is

```math
v_P(z)=P(\zeta(z))\exp\!\left(-\tfrac12\sum_{k\in Q}|z_k|^2\right).
```

Let $`D`$ be the set of finite places dividing $`\mathfrak m`$. Lift $`\Psi`$ to a function $`F_\Psi`$ on finite adelic $`n'\times n`$ matrices by reducing each entry modulo $`\mathfrak m`$ using its components at $`D`$, then applying $`\Psi`$. Set $`F_\Psi`$ equal to zero if any entry is nonintegral at any place in $`D`$. In the [modulus datum](grh_mod_datum.md) the lift is applied to vectors indexed by $`n'\times n`$, with entry $`(i,j)`$ read as row $`i`$, column $`j`$. Let $`\mathcal N_D(F_\Psi)`$ be the operator that the [naming map](grh_name.md) assigns to this lift on the adelic Heisenberg model $`\mathcal S(V)`$. This operator applies the [Heisenberg combination map](grh_heisenberg_comb.md) $`C^{\mathrm{H}}_{V,D}`$ to the coefficients obtained from the chosen generalized inverse of the [Schrödinger combination map](grh_schrodinger_comb.md) $`C^{\mathrm{Sch}}_D`$. With the adelic [vacuum element](grh_vac_elem.md) $`\varphi^\circ_V`$, the input vector is

```math
f_{\Psi,P}=I_V(v_P)\!\left(\mathcal N_D(F_\Psi)\,\varphi^\circ_V\right)\in\mathcal S(V).
```

Here the [integrated Heisenberg representation](grh_integrated.md) is the bilinear map $`(v,f)\mapsto I_V(v)f=\int_{\mathbb C^Q}v(y)\varrho_V(y)f\,d\mu(y)`$, where $`\varrho_V(y)`$ is the Heisenberg action in archimedean Fock coordinates and $`\mu`$ is Lebesgue measure scaled by $`\pi^{-|Q|}`$. This is the datum denoted $`v_P\otimes\Psi\otimes\varphi^\circ`$: the residue lift $`F_\Psi`$ tests integrality and reduces entries at $`D`$, and the resulting naming operator $`\mathcal N_D(F_\Psi)`$ acts on the full adelic vacuum $`\varphi^\circ_V`$ with finite translations and averaging confined to $`D\cup\overline D`$, where $`\overline D=\{\bar w:w\in D\}`$.

For $`g\in G(E,s)`$ and then $`h\in G(E,s')`$, we write $`\theta^{S,T}_{a,b}[\Psi,P](g,h)`$ for the theta kernel, the complex value

```math
\theta^{S,T}_{a,b}[\Psi,P](g,h)=\theta_V\!\left(a(\det h)\,b(\det g)^{-1}\,\omega_V(L_{g,h})f_{\Psi,P}\right),
\qquad L_{g,h}(X)=hXg^{-1}.
```

Here $`\omega_V`$ is the Weil action on $`\mathcal S(V)`$ and $`\theta_V`$ is its [theta functional](grh_space_theta.md). Each group $`G(E,s)`$ is the product of a copy of the complex unitary group of $`\mathrm{diag}(s)`$ at every infinite place and the finite adelic unitary group of the identity form on coordinates indexed by $`n`$. The group $`G(E,s')`$ uses $`n',s'`$ in the same way.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L71-L71)

```lean
/-- The theta kernel θ^{S,T}_{a,b}[Ψ, P](g, h) = θ(ω_{a,b}(g,h)(v_P ⊗ Ψ ⊗ vac)) of a function Ψ
on matrices modulo 𝔪 and a polynomial P. -/
def _root_.modKernel a b 𝔪 Ψ P := (pairTheta S T a b (modDatum S T 𝔪 Ψ (polyVector _ P)) ⟨·, ·⟩)
```

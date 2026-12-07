---
type: definition
title: "Theta integral over the smaller unitary group with conjugated local data"
status: draft
depends_on: [grh_theta_integral, grh_rank_twist, grh_upsilon_u1, grh_local_datum, grh_weil_data, grh_space_2, grh_name, grh_schrodinger_comb, grh_heisenberg_comb, grh_integrated, grh_space_quot_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "thetaSmall"
  module: "New.Exchange.ExchangeDifference"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/ExchangeDifference.lean"
  lines: "17-18"
  statement_hash: "1c0aec4ce0c7"
  proof_hash: "e795d157395c"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and equip $`E`$ with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Write $`V_E^\infty`$ for the set of infinite places, $`\mathbb A_{E,f}`$ for the finite adeles, and $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$. Let $`n`$ and $`a`$ be finite index sets with sign functions $`s:n\to\mathbb Z^\times`$ and $`t:a\to\mathbb Z^\times`$. Take a [space](grh_space_2.md) $`W`$ for $`(E,n,s)`$ and a space $`V`$ for $`(E,a,t)`$. Each space consists of a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$, with $`x^H J_{\mathbb A_E}x`$ equal to the diagonal matrix of the corresponding signs at every infinite place and the identity at the finite places. Here $`J_{\mathbb A_E}`$ is obtained by applying the diagonal adelic embedding to the entries of $`J`$.

Let $`\mu:V_E^\infty\to\mathbb Z`$ and take a split tame character datum $`\mathfrak c`$ of weight $`\mu`$. It consists of a continuous circle-valued character $`\nu`$ of the norm-one ideles, trivial on rational points, a residue-field multiplicative character $`\psi_w`$ at each finite place $`w`$, and a nonempty finite set $`S`$ of finite places. The requirements are $`\mu(v)>0`$ for every $`v\in V_E^\infty`$, $`S\cap\overline S=\varnothing`$, and $`\psi_w\ne 1`$ exactly when $`w\in S`$. The weight condition also requires that for every norm-one idele $`u`$ with integral finite part, $`\nu(u)`$ equals the product of the archimedean factors $`u_v^{\mu(v)}`$ and the finite residue factors $`\psi_w(u_f\bmod w)`$. Write $`\upsilon_{U(1)}`$ for the [restriction of the Weil splitting character to the norm-one ideles](grh_upsilon_u1.md) and put $`F_S=\prod_{w\in S}E_w`$.

Take $`v`$ in the real vacuum model on $`X=\mathbb C^{V_E^\infty\times(a\times n)}`$. With $`D`$ the diagonal matrix whose entry at $`(q,(i,j))`$ is $`t(i)s(j)`$, the bicharacter is $`\beta(x,y)=\exp((y^H D x-x^H D y)/2)`$. The vacuum is $`e(x)=\exp(-\lVert x\rVert^2/2)`$, and the measure $`m`$ is Lebesgue measure divided by $`\pi^{|V_E^\infty||a||n|}`$. Thus $`v`$ is an $`m`$-integrable complex-valued function satisfying
```math
v(x)=\int_X v(y)\,\beta(y,x)\,e(x-y)\,dm(y)
```
for every $`x\in X`$. Take any function $`\Psi:\mathrm{Mat}_{n\times a}(F_S)\to\mathbb C`$.

Let $`\pi_S:\mathbb A_{E,f}\to F_S`$ be projection to the components in $`S`$ after CM conjugation of the finite adele. This reads the places in $`\overline S`$ through conjugation, with values in the product indexed by $`S`$. Put $`H=\mathrm{Hom}(W,V)`$. In the adelic vacuum model $`\mathcal S(H)`$, apply the [naming map](grh_name.md) $`\mathcal N_{\overline S}`$ at $`\overline S`$ for the function $`Y\mapsto\Psi((\pi_S(Y))^{\mathsf T})`$ to the vacuum vector. Here $`Y`$ is an $`a\times n`$ finite adelic matrix, $`\pi_S`$ is applied entrywise, and $`\mathsf T`$ is ordinary transpose. The naming map uses the chosen generalized inverse of the [Schrödinger combination map](grh_schrodinger_comb.md) $`C^{\mathrm{Sch}}_{\overline S}`$ followed by the [Heisenberg combination map](grh_heisenberg_comb.md) $`C^{\mathrm H}_{H,\overline S}`$. If $`f_0`$ denotes the resulting vector, the datum used in the theta kernel is $`f=I_H(v)f_0`$, given by the integral of $`v(y)\rho(y)f_0`$ against $`m`$, with $`\rho`$ the real Heisenberg action on this model and $`I_H`$ the [integrated Heisenberg representation](grh_integrated.md).

For $`g\in G(E,s)`$, define
```math
\theta^{\mathrm{sm}}_{\mathfrak c}(v,\Psi)(g)
=\int_{G(E,t)}\theta^{W,V}_{\nu\,\upsilon_{U(1)}^{\lfloor |n|/2\rfloor},\,\upsilon_{U(1)}^{|a|}}(f)(g,h)\,d\mu_V(h).
```
For either sign function, $`G`$ is the product of the complex unitary groups of the corresponding diagonal sign matrix over the infinite places and the finite adelic unitary group of the identity matrix. The first character parameter $`\nu\,\upsilon_{U(1)}^{\lfloor |n|/2\rfloor}`$ is the [rank twist](grh_rank_twist.md) of $`\nu`$. The kernel $`\theta^{W,V}_{\chi_1,\chi_2}(f)(g,h)`$ applies the theta functional of $`\mathrm{Hom}(W,V)`$ to the pair Weil action with the ordered character parameters $`(\chi_1,\chi_2)`$ on $`f`$ at $`(g,h)`$. The measure $`d\mu_V`$ is the [cutoff-weighted measure for the adelic unitary quotient](grh_space_quot_measure.md), Haar measure on $`G(E,t)`$ weighted by the chosen cutoff for the rational subgroup, so the integral computes the [integral of the theta kernel](grh_theta_integral.md) over $`[U(V)]`$. The integral is zero for a nonintegrable integrand.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/ExchangeDifference.lean#L17-L18)

```lean
/-- The theta integral over [U(V)], characters νυ^⌊rk W/2⌋ and υ^{rk V}, of the datum with real
part v and y ↦ Ψ(yᵀ), read through conjugation at the places conjugate to 𝔠.S;
υ = `WeilData.upsilonU1`. -/
noncomputable abbrev thetaSmall v (Ψ : _ → ℂ) :=
  thetaIntegral W V (rankTwist 𝔠.ν n) (upsilonU1 ^ card a) (localDatum W V v (Ψ ·ᵀ) 𝔠.readsAt.star)
```

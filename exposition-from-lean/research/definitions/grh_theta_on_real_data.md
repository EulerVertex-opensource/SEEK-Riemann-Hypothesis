---
type: definition
title: "Theta functional on the real data of a Hermitian pair"
status: draft
depends_on: [grh_mat_to_vec, grh_pair_weil, grh_integrated, grh_weil_data, grh_adelic_heis, grh_vacuum_measure, grh_vacuum_fn, grh_space_theta, grh_raw_theta, grh_space_omega, grh_adelic_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "thetaOnRealData"
  module: "New.Exchange.LowRankIdentity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/LowRankIdentity.lean"
  lines: "21-22"
  statement_hash: "cc1e384332e8"
  proof_hash: "a02be63a87a2"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and equip $`E`$ with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. These include a primitive $`5040`$th root of unity in $`E`$, an element $`j\in E`$ with $`\bar j=-j`$, $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place, and $`(1-j^{-1})/2`$ integral over $`\mathbb Z`$. They also include a finite idele $`\eta`$ satisfying the self-duality condition of the Weil data: at each finite place $`w`$, the multiplicative valuation of $`(j\eta\bar\eta)_w`$ is $`\exp(\mathrm{mult}_w(\mathfrak d_{E/\mathbb Q}))`$, in the multiplicative valuation notation. The splitting character $`\upsilon`$ is a continuous circle-valued character of the ideles, trivial on $`E^\times`$, with $`\upsilon(\bar z)=\upsilon(z)^{-1}`$. It equals $`\prod_w z_w/|z_w|`$ over the infinite places when the finite component of $`z`$ is an integral unit, and has value $`-1`$ at the chosen local uniformizer idele at every conjugation-fixed finite place.

Let $`n,a`$ be finite index sets and let $`s\colon n\to\{\pm1\}`$ and $`t\colon a\to\{\pm1\}`$ be sign functions. Take framed Hermitian spaces $`W_1`$ and $`V`$ with these respective indices and signs. A space of signs $`\epsilon`$ has a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`q`$ such that $`q^*J_{\mathbb A}q`$ has matrix $`\mathrm{diag}(\epsilon)`$ at each infinite place and the identity at the finite places. Here $`J_{\mathbb A}`$ is the entrywise image of $`J`$ in $`\mathbb A_E`$. Put $`H=\mathrm{Hom}(W_1,V)`$, with Gram matrix $`J_V\otimes J_{W_1}^{-T}`$ and frame $`q_V\otimes q_{W_1}^{-T}`$, indexed by $`a\times n`$ with signs $`u(i,j)=t(i)s(j)`$.

Take $`\alpha,\gamma`$ to be continuous circle-valued characters of the norm-one adeles that are trivial on rational norm-one elements. Take $`F\in\mathcal S(H)`$, an arbitrary matrix $`x\in\mathrm{Mat}_{a\times n}(\mathbb A_E)`$, and $`p=(g,h)\in G(E,s)\times G(E,t)`$. For signs $`\epsilon`$, the group $`G(E,\epsilon)`$ is the product of the unitary group of $`\mathrm{diag}(\epsilon)`$ at each infinite place and the group of invertible finite adelic matrices satisfying $`k^*k=1`$. The space $`\mathcal S(H)`$ is the $`L^1`$ Banach space of integrable functions on $`(\mathbb A_E)^{a\times n}`$ satisfying the pointwise vacuum reproducing identity for the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,u}`$, the [vacuum Haar measure](grh_vacuum_measure.md) $`\mu_{\mathbb A}`$, and the [vacuum function](grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$.

Write $`\mathcal I=V_E^\infty\times(a\times n)`$ and let $`D`$ be the diagonal matrix with entries $`u(i,j)`$ at $`(w,(i,j))\in\mathcal I`$. The real-data space $`\mathcal M`$ consists of the integrable functions $`v\colon\mathbb C^{\mathcal I}\to\mathbb C`$ with the $`L^1`$ norm that satisfy, for every $`z\in\mathbb C^{\mathcal I}`$,

```math
v(z)=\int_{\mathbb C^{\mathcal I}} v(y)\,\beta(y,z)\,e^{-\|z-y\|^2/2}\,d\mu(y),\qquad
\beta(y,z)=\exp\!\left(\frac{z^*Dy-y^*Dz}{2}\right),
```

where $`\mu`$ is Lebesgue measure on $`\mathbb C^{\mathcal I}`$ scaled by $`\pi^{-|\mathcal I|}`$.

We write $`\theta^{\alpha,\gamma}_{W_1,V}(F,x,p)\colon\mathcal M\to\mathbb C`$ for the continuous complex-linear functional given by

```math
\theta^{\alpha,\gamma}_{W_1,V}(F,x,p)(v)
=\theta_H\!\left(\rho_H(\mathrm{vec}x)\,\omega_{\alpha,\gamma}(g,h)\,I_H(v)F\right),
\qquad (\mathrm{vec}x)(i,j)=x_{ij}.
```

Here $`\rho_H`$ is the adelic Heisenberg operator of $`H`$, $`\mathrm{vec}x`$ is the [matrix](grh_mat_to_vec.md) $`x`$ as a function on row and column pairs, and $`\theta_H`$ is the [theta functional](grh_space_theta.md) of $`H`$, defined as the [raw theta functional](grh_raw_theta.md) $`\theta^{\mathrm{raw}}_H`$ composed with the identity operator $`\rho_H(0)`$. The [pair Weil operator](grh_pair_weil.md) $`\omega_{\alpha,\gamma}(g,h)`$ is the [adelic Weil representation](grh_space_omega.md) operator of $`H`$ for the action $`X\mapsto hXg^{-1}`$, multiplied by $`\alpha(\det h)\gamma(\det g)^{-1}`$. Holding $`F`$ fixed, the first map in the composition is the [integrated real Heisenberg action](grh_integrated.md)

```math
I_H(v)F=\int_{\mathbb C^{\mathcal I}}v(y)\,\rho_H(\iota_{\mathbb R}(y))F\,d\mu(y),
```

where $`\iota_{\mathbb R}(y)=\Sigma_u(y,0)`$ is the image of $`(y,0)`$ under the [real–finite coordinate isomorphism](grh_adelic_sum.md) $`\Sigma_u`$ for $`E`$ and $`u`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/LowRankIdentity.lean#L21-L22)

```lean
/-- The functional v ↦ θ(ϱ(x)ω_{α,γ}(p)(v ⊗ F)) on real data of the pair (W₁,V), for a vector F,
an adelic matrix x and a point p. -/
noncomputable def thetaOnRealData α γ F x p :=
  θ _ ∘L ϱ _ (matToVec x) ∘L pairWeil W₁ V α γ p ∘L (integrated _).flip F
```

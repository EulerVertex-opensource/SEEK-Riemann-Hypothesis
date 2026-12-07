---
type: lemma
title: "A weighted Schur jet bound controls the gauge of a translated theta kernel"
status: draft
source:
  kind: note
depends_on: [grh_exists_mul_mem_integral_above, grh_weyl_gauge_emb_fin, grh_weyl_gauge_mul, grh_schur_diagonal_eq_prod, grh_pair_weil_mem_standard_data]
uses_definitions: [grh_schur_jet, grh_std_space_2, grh_theta_kernel_2, grh_raises, grh_kernel_2, grh_weyl_gauge, grh_weyl_rep, grh_parameters_2, grh_has_weight, grh_is_lift_weight, grh_jet_series, grh_standard_data, grh_int_vacuum, grh_weyl_index, grh_weight_rep, grh_pair_weil_finite, grh_pair_weil]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.mem_raises_of_jet_bound"
  module: "New.Curve.ConjugatesOfJets"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/ConjugatesOfJets.lean"
  lines: "121-133"
  statement_hash: "4e0fe89cbff2"
  proof_hash: "2c1c6527e088"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), with $`N_0,d_P\in\mathbb N`$ satisfying $`18480\mid N_0`$, $`d_P`$ prime, $`N_0\mid 2(d_P+1)`$, and $`N_0\nmid d_P+1`$. Let $`s\in\mathbb N`$, let $`E`$ be the field attached to $`P`$ and $`s`$, put $`F=\mathbb Q(i\sqrt{d_P})`$, and write $`\Sigma`$ for the infinite places of $`E`$. Use the CM type and Weil data attached to $`P,s`$.

Let $`n,n'`$ be finite index sets, $`\kappa:\Sigma\to(\mathbb N\to\mathbb N)`$, $`e,e_a,e_b:\Sigma\to\mathbb Z`$, $`c\in\mathbb C`$, and $`K\le G_f(E,n)`$. Here $`G_f(E,m)`$ is the group of invertible finite adelic matrices preserving the identity Hermitian form on $`m`$ coordinates. Let $`a,b`$ be automorphic characters of the norm-one adeles of $`E`$, and let $`\psi=(\psi_w)_w`$ and $`\psi'=(\psi'_w)_w`$ be families of complex-valued multiplicative characters of the residue fields at the finite places. Assume that $`a`$ [has weight](../definitions/grh_has_weight.md) $`e_a`$ with tame residue characters $`\psi`$, and that $`b`$ has weight $`e_b`$ with tame residue characters $`\psi'`$. For each such weight condition, the residue characters are trivial at all but finitely many places, and on norm-one adeles with integral finite part the character is the product of the archimedean components raised to their prescribed integer weights and the residue characters evaluated on the reductions.

Let $`p\in\mathbb N`$ be prime and choose a $`p`$-adic place $`\iota_p:\mathbb C\to\mathbb C_p`$. Assume that $`(\kappa,e_b,e)`$ is a [lift weight](../definitions/grh_is_lift_weight.md) from $`n`$ to $`n'`$, meaning that $`|n|<|n'|`$, that $`\kappa_\tau(h)=0`$ for every $`\tau\in\Sigma`$ and $`|n|< h<|n'|`$, and that $`e(\tau)=e_b(\tau)+\kappa_\tau(|n|)`$ for every $`\tau`$.

For $`m=n,n'`$, write $`I_m`$ for the standard definite space and $`K_p(m)\le G_f(E,m)`$ for the subgroup integral above $`p`$, the elements with integral invertible components at every place above $`p`$. Put $`V=\mathrm{Hom}(I_n,I_{n'})`$ and $`J_c(f)=\mathcal J_\kappa(T_{V,c}f)`$, the [Schur jet matrix](../definitions/grh_schur_jet.md) of the [scaled theta jet series](../definitions/grh_jet_series.md), that is, the matrix of the scaled series' jets along the entries of the Schur matrix. Let $`\Psi`$ belong to the finite part of $`\mathcal S(V)`$, the complex span of the finite Heisenberg translates of the vacuum. Let $`\delta\in\mathcal O_F`$ and assume that the underlying vector of $`\Psi`$ lies in the [standard data](../definitions/grh_standard_data.md) $`\mathcal S^{\mathrm{std}}_\delta(V)`$. This is the span over $`\{z\in\mathbb C:|\iota_p(z)|_p\le1\}`$ of the finite Heisenberg translates of the [scaled vacuum](../definitions/grh_int_vacuum.md) $`\theta^{\mathrm{vac}}_V`$ by vectors whose coordinates become integral at every place above $`p`$ after multiplication by $`\delta`$.

Let $`x,d,y\in G_f(E,n')`$ with $`x,y\in K_p(n')`$. Let $`u:\Sigma\to(n'\to\mathbb C_p)`$ satisfy $`A_\tau(d)=\mathrm{diag}(u_\tau)`$ for every $`\tau`$, where $`A_\tau`$ denotes entrywise application of the finite adelic extension of the weight embedding $`z\mapsto\iota_p(\Phi_\tau(\bar z))`$. Let $`B\in\mathbb R`$. Assume that for every $`f\in\mathcal S^{\mathrm{std}}_\delta(V)`$, every output Weyl index family $`i'\in I_{n',\kappa}`$, and every input Weyl index family $`i\in I_{n,\kappa}`$, where $`I_{m,\kappa}`$ is the [Weyl index set](../definitions/grh_weyl_index.md),

```math
\left[\prod_{\tau\in\Sigma}\left(\left(\prod_{b\in n'}|u_\tau(b)|_p\right)^{e_a(\tau)}\prod_{h=0}^{|n'|-1}\prod_{j=0}^{\kappa_\tau(h)-1}\prod_{t=0}^{h-1}|u_\tau(i'_\tau(h,j,t))|_p\right)\right]|\iota_p(J_c(f)_{i'i})|_p\le B.
```

Here $`i'_\tau(h,j,t)`$ is the row label in slot $`t`$ of column $`j`$ of height $`h`$ in the chosen standard filling at $`\tau`$. The input fillings are defined with row set $`n`$ and heights below $`|n|`$. Products with empty index sets are $`1`$. The diagonal entries of each $`A_\tau(d)`$ are nonzero because it is invertible, so the integer powers have positive bases.

Let $`k=k^\theta_c`$ be the [theta kernel](../definitions/grh_theta_kernel_2.md) at scale $`c`$ for the lift weight above, the characters $`a,b`$ and the level $`K`$, write $`\omega`$ for its action, and let $`\mathcal J_k(f)`$ denote its jet matrix acting on coordinate vectors. Then $`\omega(1,xdy)\Psi\in S^{\le B}_k(1,1)`$, the set of [kernel data raising the gauge by at most](../definitions/grh_raises.md) $`B`$. Explicitly, for every $`g\in G_f(E,n)`$, $`g'\in G_f(E,n')`$, and $`\xi:I_{n,\kappa}\to\mathbb C`$,

```math
\bigl\lVert\mathcal J_k(\omega(g,g')\omega(1,xdy)\Psi)\xi\bigr\rVert^{e_a}_{\iota_p,g'}
\le \max(B,0)\,\lVert\xi\rVert^{e}_{\iota_p,g}.
```

The [Weyl gauge](../definitions/grh_weyl_gauge.md) $`\lVert v\rVert^{w}_{\iota_p,q}`$ is the $`p`$-adic sup norm of $`\rho_{\kappa,w}((A_\tau(q^{-1}))_\tau)\,\iota_p(v)`$, where $`\rho_{\kappa,w}`$ is the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md), with $`\iota_p`$ applied coordinatewise and the empty vector having norm zero.

## Proof

Fix $`g,g',\xi`$ as in the conclusion. By [weak approximation for simultaneous integrality above a prime](grh_exists_mul_mem_integral_above.md) applied to $`(g,1)`$, choose a rational unitary element $`\gamma`$ such that $`L=\gamma_f g\in K_p(n)`$, where the subscript $`f`$ denotes the standard finite adelic embedding. Apply the same result to $`(g'xd,d)`$ to choose a rational unitary element $`\eta`$ such that $`R=\eta_f g'xd\in K_p(n')`$ and $`dRd^{-1}\in K_p(n')`$. Therefore

```math
\eta_f g'=Rd^{-1}x^{-1}=d^{-1}q,\qquad q=(dRd^{-1})x^{-1}\in K_p(n'),\qquad Ry\in K_p(n').
```

Put $`v=\rho^{I_n}_{\kappa,e}(\gamma)\xi`$, where $`\rho^{I_n}_{\kappa,e}`$ is the [weight representation](../definitions/grh_weight_rep.md), and $`\Psi_0=\omega(L,Ry)\Psi`$. The representation law gives $`\omega(g,g')\omega(1,xdy)\Psi=\omega(g,g'xdy)\Psi`$ and $`\Psi_0=\omega(\gamma_f,\eta_f)\omega(g,g'xdy)\Psi`$. By the equivariance condition in the definition of an [abstract theta kernel](../definitions/grh_kernel_2.md), $`\mathcal J_k(\Psi_0)v`$ is the image of $`\mathcal J_k(\omega(g,g'xdy)\Psi)\xi`$ under $`\rho^{I_{n'}}_{\kappa,e_a}(\eta)`$. Applying the [invariance of the Weyl gauge under the rational unitary group](grh_weyl_gauge_emb_fin.md) to the output and to the input thus replaces their adelic arguments by $`\eta_f g'`$ and $`L`$, respectively, and their vectors by $`\mathcal J_k(\Psi_0)v`$ and $`v`$. By the [right invariance of the Weyl gauge under elements integral above](grh_weyl_gauge_mul.md) $`p`$, right multiplication by $`q\in K_p(n')`$ leaves the output gauge unchanged, and right multiplication by $`L\in K_p(n)`$ leaves the input gauge at the identity unchanged. The required estimate is consequently

```math
\lVert\mathcal J_k(\Psi_0)v\rVert^{e_a}_{\iota_p,d^{-1}}
\le \max(B,0)\,\lVert v\rVert^{e}_{\iota_p,1}.
```

Write $`f_0`$ for the underlying vector of $`\Psi_0`$. The action of $`k^\theta_c`$ is the [finite Weil representation](../definitions/grh_pair_weil_finite.md) $`\omega^f_{a,b}`$, whose underlying action is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{a,b}`$ with identity archimedean components, by definition. Since $`L\in K_p(n)`$, $`Ry\in K_p(n')`$, and the underlying vector of $`\Psi`$ lies in $`\mathcal S^{\mathrm{std}}_\delta(V)`$, the [preservation of standard data by the pair Weil action](grh_pair_weil_mem_standard_data.md), with the weight conditions on $`a`$ and $`b`$, gives $`f_0\in\mathcal S^{\mathrm{std}}_\delta(V)`$.

By the definition of $`k^\theta_c`$, $`\mathcal J_k(\Psi_0)v=J_c(f_0)v`$. Mapping a matrix-vector product through $`\iota_p`$ commutes with the product because its entries are finite sums of products. The output gauge is therefore $`\|M\,\iota_p(v)\|_\infty`$, where

```math
M=\rho_{\kappa,e_a}((A_\tau(d))_\tau)\,\iota_p(J_c(f_0)).
```

The inverse in the gauge gives $`d`$ here. By the [Schur matrix of a family of diagonal matrices](grh_schur_diagonal_eq_prod.md), the Schur matrix of $`(A_\tau(d))_\tau`$ is diagonal, with entry at $`i'`$ equal to the product of $`u_\tau(i'_\tau(h,j,t))`$ over the places and filling slots in the hypothesis. The definition of $`\rho_{\kappa,e_a}`$ multiplies this diagonal matrix by $`\prod_\tau\det(A_\tau(d))^{e_a(\tau)}`$. Each determinant is $`\prod_{b\in n'}u_\tau(b)`$. Hence the norm of $`M_{i'i}`$ is exactly the weighted jet entry in the hypothesis with $`f=f_0`$, by multiplicativity of the $`p`$-adic norm and its compatibility with integer powers of nonzero elements.

Every entry of $`M`$ thus has norm at most $`\max(B,0)`$. The ultrametric matrix-vector estimate gives $`\|M\,\iota_p(v)\|_\infty\le\max(B,0)\|\iota_p(v)\|_\infty`$. This estimate also covers empty coordinate sets, since an empty row sum is zero and an empty vector has norm zero. The Weyl representation sends the identity to the identity, so $`\|\iota_p(v)\|_\infty=\lVert v\rVert^{e}_{\iota_p,1}`$. This proves the inequality for arbitrary $`g,g',\xi`$ and hence gives the stated membership.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/ConjugatesOfJets.lean#L121-L133)

```lean
/-- Theta kernel of scale c, Ψ in Std_δ, x, y integral above p, d equal to diag(u_τ) under
`adeleExtension` at each τ. If all jet entries of all f in Std_δ, weighted by the u_τ, have
p-adic norm ≤ B, then ω(1, xdy)Ψ multiplies gauges by at most max(B, 0). -/
lemma mem_raises_of_jet_bound {Ψ δ} (hΦ : Ψ.1 ∈ standardData _ δ) {x d y} (hx :
  x ∈ integralAbove _ p) (hy : y ∈ integralAbove _ p) {u : _ → _} (hu : ∀ τ, d.1.1.map
  (adeleExtension (weightEmbedding ιₚ τ)) = diagonal (u τ)) {B} (h : ∀ f ∈ standardData _ δ, ∀ i' i,
  (∏ τ, (∏ b, ‖u τ b‖) ^ ea τ * ∏ h, ∏ j, ∏ t, ‖u τ ((i' τ).1 h j t)‖) * ‖ιₚ (schurJet κ
  (((stdSpace _ n).hom (stdSpace ..)).jetSeries c f) i' i)‖ ≤ B) : let k := thetaKernel hκ c ha hb K
  k.ω (1, x * d * y) Ψ ∈ k.raises 1 1 B := fun g g' ξ ↦ by
  obtain ⟨⟨γ, k, -⟩, ε, _, hd⟩ := exists_mul_mem_integralAbove p g 1,
    exists_mul_mem_integralAbove p (g' * x * d) d
  rw [← weylGauge_embFin, ← Kernel.equivariant _ γ ε, ← weylGauge_mul _ (div_mem hx hd),
    ← weylGauge_embFin _ γ, ← weylGauge_mul _ (inv_mem k)]
  simp_all (maxDischargeDepth := 4) [-smul_mulVec, thetaKernel, rep_apply_apply, ιₚ.map_mulVec,
    ← mul_assoc, weylGauge, comp_def, weylRep, norm_mulVec_le, Units.smul_def, mul_mem,
    schur_diagonal_eq_prod, pairWeil_mem_standardData ha hb]
```

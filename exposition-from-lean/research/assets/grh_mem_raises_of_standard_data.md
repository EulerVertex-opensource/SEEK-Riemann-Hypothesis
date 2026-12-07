---
type: lemma
title: "A p-adic Weyl gauge bound for standard theta data"
status: draft
source:
  kind: note
depends_on: [grh_mem_raises_of_jet_bound, grh_norm_jet_jet_series_le_one, grh_map_schur, grh_schur_jet_jet_series_eq_smul]
uses_definitions: [grh_standard_data, grh_theta_kernel_2, grh_boxes, grh_schur_jet, grh_parameters_2, grh_is_lift_weight, grh_has_weight, grh_jet_scale, grh_raises, grh_weyl_index, grh_weyl_gauge, grh_fits_ranks, grh_jet_series, grh_space_is_std]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.mem_raises_of_standardData"
  module: "New.Curve.ConjugatesOfJets"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/ConjugatesOfJets.lean"
  lines: "137-143"
  statement_hash: "9bcc654a7da1"
  proof_hash: "813c1b48b7ca"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$, put $`F=\mathbb Q(i\sqrt d)\subset\mathbb C`$ and let $`E`$ be the cyclotomic extension of $`F`$ of order $`N_1(s)`$, and write $`V_E^\infty`$ for the infinite places of $`E`$. Let $`n,n'`$ be finite index sets, $`\kappa:V_E^\infty\times\mathbb N\to\mathbb N`$, and $`e,e_a,e_b:V_E^\infty\to\mathbb Z`$. Assume $`|n|<|n'|`$ and, for every $`\tau\in V_E^\infty`$, that $`\kappa_\tau(h)=0`$ for $`|n|< h<|n'|`$ and $`e(\tau)=e_b(\tau)+\kappa_\tau(|n|)`$. That is, $`(\kappa,e_b,e)`$ is a [lift weight](../definitions/grh_is_lift_weight.md) from $`n`$ to $`n'`$.

Let $`c\in\mathbb C`$ and let $`K`$ be a subgroup of $`G_f(E,n)`$, where $`G_f(E,m)`$ consists of the invertible $`m\times m`$ matrices over the finite adeles of $`E`$ satisfying $`g^*g=1`$. Let $`a,b`$ be continuous circle-valued characters of the norm-one adelic group of $`E`$, trivial on its rational points. For each finite place $`w`$, let $`\psi_w,\psi'_w`$ be multiplicative characters of its residue field with values in $`\mathbb C`$. Assume $`a`$ [has weight](../definitions/grh_has_weight.md) $`e_a`$ with tame residue characters $`\psi`$, and $`b`$ has weight $`e_b`$ with tame residue characters $`\psi'`$. In each case the residue characters are trivial at all but finitely many places, and on an element with integral finite part the character is the product of the infinite components raised to their prescribed weights and the residue-character values on the reductions of the finite component. Let $`p`$ be prime and fix a ring homomorphism $`\iota_p:\mathbb C\to\mathbb C_p`$.

Put $`V=\mathrm{Hom}(I_n,I_{n'})`$ for the standard definite spaces, $`\mathrm{per}=\mathrm{per}_P(s)`$, the [Taylor expansion scale](../definitions/grh_jet_scale.md), and let $`k=k^\theta_{c\,\mathrm{per}}`$ be the [theta kernel](../definitions/grh_theta_kernel_2.md) at scale $`c\,\mathrm{per}`$ for the lift weight above, the characters $`a,b`$, and the level $`K`$. Let $`\Phi`$ belong to the finite part of $`\mathcal S(V)`$, the complex span of the finite Heisenberg translates of the vacuum. Let $`\delta\in\mathcal O_F`$ satisfy $`\delta\ne0`$, and assume that the underlying vector of $`\Phi`$ belongs to the [standard data](../definitions/grh_standard_data.md) $`\mathcal S^{\mathrm{std}}_\delta(V)`$. This is the span over $`\{z\in\mathbb C:|\iota_p(z)|_p\le1\}`$ of the finite Heisenberg translates of the scaled vacuum by vectors $`x`$ for which every coordinate of $`\delta x`$ is integral at every finite place above $`p`$.

Set

```math
L=\sum_{\tau\in V_E^\infty}\sum_{h=0}^{|n'|-1}h\,\kappa_\tau(h),\qquad B=\left(\frac{|\iota_p(c)|_p}{|\iota_p(\overline\delta\,d)|_p}\right)^L,
```

where $`L=|\kappa|_{<|n'|}`$ is the [number of boxes](../definitions/grh_boxes.md) in columns of height below $`|n'|`$ and $`\overline\delta`$ denotes the complex conjugate of $`\delta`$ viewed in $`\mathbb C`$. Then $`\Phi\in S^{\le B}_k(1,1)`$, the set of [kernel data raising the gauge by at most](../definitions/grh_raises.md) $`B`$. Explicitly, for every $`g\in G_f(E,n)`$, every $`h\in G_f(E,n')`$, and every complex coordinate vector $`\xi`$ indexed by the [Weyl index set](../definitions/grh_weyl_index.md) $`I_{n,\kappa}`$,

```math
\left\lVert\mathcal J_k\bigl(\omega_k(g,h)\Phi\bigr)\xi\right\rVert^{e_a}_{\iota_p,h}
\le \max(B,0)\,\lVert\xi\rVert^{e}_{\iota_p,g},
```

where $`\omega_k`$ and $`\mathcal J_k`$ are the action and the jet matrix of $`k`$, and $`\lVert\cdot\rVert^{w}_{\iota_p,g}`$ is the [Weyl gauge](../definitions/grh_weyl_gauge.md) of weight $`(\kappa,w)`$. Here the Weyl indices are families of chosen standard fillings, one at each infinite place, with rows in the corresponding index set and column multiplicities $`\kappa_\tau(h)`$ at heights below its cardinality. The gauge at an adelic element $`g`$ is the sup norm of the coordinate vector obtained by applying $`\iota_p`$ to the coordinates and acting by $`g^{-1}`$ in the Weyl representation of the specified weight. At $`\tau`$ this action uses the entrywise adelic extension of $`x\mapsto\iota_p(\Phi_\tau(\overline x))`$, where $`\Phi_\tau:E\to\mathbb C`$ is the chosen complex embedding at $`\tau`$.

## Proof

Write $`A=\overline\delta\,d`$ and $`R=\{z\in\mathbb C:|\iota_p(z)|_p\le1\}`$. Since $`\delta\ne0`$ and $`d`$ is prime, $`A\ne0`$. The ring homomorphism $`\iota_p`$ is injective because it is unital and its source is a field. Thus $`|\iota_p(A)|_p>0`$.

Let $`f`$ be any element of $`\mathcal S^{\mathrm{std}}_\delta(V)`$ and fix a target Weyl index $`i'`$ and a source Weyl index $`i`$. Over $`R`$, form the Schur matrix of the family of generic rectangular matrices $`(X_{\tau,b,a})_{b\in n',\,a\in n}`$, with variables indexed by $`(\tau,b,a)\in V_E^\infty\times n'\times n`$. Its $`(i',i)`$ entry is a polynomial $`Q`$ over $`R`$. The rank condition in the lift weight says that $`n'`$ [fits](../definitions/grh_fits_ranks.md) $`n`$ for $`\kappa`$, so the [compatibility of Schur matrices with ring homomorphisms](grh_map_schur.md), applied to the coefficient inclusion from the polynomial ring over $`R`$ to the polynomial ring over $`\mathbb C`$, shows that the image of $`Q`$ is exactly the $`(i',i)`$ entry of the Schur matrix of the same generic matrices over $`\mathbb C`$. Indeed, the coefficient map sends each generic matrix entry to the variable with the same index. By the definition of the [Schur jet matrix](../definitions/grh_schur_jet.md) $`\mathcal J_\kappa`$, applying the jet pairing to this image polynomial and the [scaled theta jet series](../definitions/grh_jet_series.md) $`T_{V,t}f`$ gives the $`(i',i)`$ entry of $`\mathcal J_\kappa(T_{V,t}f)`$.

Write $`J_t=\mathcal J_\kappa(T_{V,t}f)_{i',i}`$. The Hom space of the two [standard spaces](../definitions/grh_space_is_std.md) is [standard](../definitions/grh_space_is_std.md). Hence the [integrality of polynomial jets of scaled theta series](grh_norm_jet_jet_series_le_one.md), applied to $`f`$ and the polynomial $`Q`$ just constructed, gives $`|\iota_p(J_{A\,\mathrm{per}})|_p\le1`$. By the [scaling of Schur jets of the Taylor series](grh_schur_jet_jet_series_eq_smul.md), $`J_t=t^L J_1`$ for each $`t\in\mathbb C`$. Since $`c\,\mathrm{per}=(c/A)(A\,\mathrm{per})`$, this yields $`J_{c\,\mathrm{per}}=(c/A)^L J_{A\,\mathrm{per}}`$. Taking norms and using their multiplicativity gives

```math
|\iota_p(J_{c\,\mathrm{per}})|_p
= B\,|\iota_p(J_{A\,\mathrm{per}})|_p
\le B.
```

This calculation also covers $`c=0`$ and $`L=0`$, with the zeroth power equal to $`1`$.

Apply the [weighted Schur jet bound for translated theta kernels](grh_mem_raises_of_jet_bound.md) at scale $`c\,\mathrm{per}`$, using the assumed standard-data membership of the underlying vector of $`\Phi`$. Take the three target-group elements $`x,d,y`$ of that lemma to be the identity, and take every diagonal entry $`u_\tau(b)`$ to be $`1`$. The identities $`x,y`$ are integral above $`p`$. The adelic ring maps send the identity matrix to the identity matrix, which is diagonal with the prescribed entries. Every factor in the lemma's diagonal weight is then a norm of $`1`$ or an integer power of $`1`$, so its jet-bound hypothesis is precisely the entrywise estimate just proved for every standard datum $`f`$ and every pair of Weyl indices. The lemma therefore gives $`\omega_k(1,1)\Phi\in S^{\le B}_k(1,1)`$. Since $`\omega_k`$ is a representation, $`\omega_k(1,1)\Phi=\Phi`$, giving the conclusion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/ConjugatesOfJets.lean#L137-L143)

```lean
/-- For a theta kernel of scale c·per and δ ≠ 0, a datum Φ ∈ Std_δ multiplies gauges at ι by at
most |ι(c)/ι(δ̄d)|^L, L the number of boxes in columns of κ of height below the rank n'. -/
lemma mem_raises_of_standardData {Φ δ} (h0 : δ ≠ 0) (hΦ : Φ.1 ∈ standardData _ δ) :
  Φ ∈ (thetaKernel hκ (c * P.jetScale s) ha hb K).raises 1 1 ((‖ιₚ c‖ / ‖ιₚ (star ↑δ * P.d)‖) ^
  boxes κ (card n')) := by
  have := ne P.d; convert mem_raises_of_jet_bound hΦ (x := 1) (d := 1) (y := 1) (u := 1) _
    _ _ fun _ hf i' i ↦ .trans _ (mul_le_of_le_one_left (a := ‖ιₚ
    (schurJet κ _ i' i)‖) _ (norm_jet_jetSeries_le_one h0 hf (.trans (map_schur hκ.1 (.X ⟨·, ·,
    ·⟩) _ i' i) _))) <;> simp [field, *, mul_pow, div_pow, schurJet_jetSeries_eq_smul hκ (_ * _)]
```

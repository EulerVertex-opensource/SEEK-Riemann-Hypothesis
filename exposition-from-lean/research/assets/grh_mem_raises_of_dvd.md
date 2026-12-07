---
type: lemma
title: "A divisibility criterion for theta kernels to be nonexpanding in the $p$-adic Weyl gauges"
status: draft
source:
  kind: note
depends_on: [grh_smul_mem_raises, grh_mem_raises_of_standard_data]
uses_definitions: [grh_standard_data, grh_boxes, grh_theta_kernel_2, grh_parameters_2, grh_has_weight, grh_is_lift_weight, grh_jet_scale, grh_raises, grh_weyl_gauge, grh_weyl_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.mem_raises_of_dvd"
  module: "New.Curve.ConjugatesOfJets"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/ConjugatesOfJets.lean"
  lines: "148-153"
  statement_hash: "0141a44157ca"
  proof_hash: "74d89aa3958d"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) with prime $`D`$ (the prime $`d`$ of $`P`$), let $`s\in\mathbb N`$, let $`E`$ be the field attached to $`P`$ and $`s`$, and write $`\Sigma=\mathrm{Inf}(E)`$. Let $`n,n'`$ be finite index sets. Take $`\kappa:\Sigma\times\mathbb N\to\mathbb N`$ and $`e,e_a,e_b:\Sigma\to\mathbb Z`$. Let $`c\in\mathbb C`$ and let $`K`$ be a subgroup of the finite adelic unitary group $`G_f(E,n)`$. Let $`a,b`$ be automorphic characters of the norm-one adeles of $`E`$ such that $`a`$ [has weight](../definitions/grh_has_weight.md) $`e_a`$ with tame residue characters $`\psi`$ and $`b`$ has weight $`e_b`$ with tame residue characters $`\psi'`$, where $`\psi_w,\psi'_w`$ are complex-valued multiplicative characters of the residue field at each finite place $`w`$ of $`E`$. Let $`p`$ be prime and fix a $`p`$-adic place $`\iota_p:\mathbb C\to\mathbb C_p`$, a ring homomorphism. Assume that $`(\kappa,e_b,e)`$ is a [lift weight](../definitions/grh_is_lift_weight.md) from $`n`$ to $`n'`$, meaning that $`|n|<|n'|`$ and, for each $`\tau\in\Sigma`$, $`\kappa(\tau,h)=0`$ when $`|n|< h<|n'|`$ and $`e(\tau)=e_b(\tau)+\kappa(\tau,|n|)`$.

Let $`N,d,M\in\mathbb N`$ with $`N\ne0`$. Write $`I_n,I_{n'}`$ for the standard definite Hermitian spaces over $`E`$, set $`V=\mathrm{Hom}(I_n,I_{n'})`$, and let $`f\in\mathcal W_f(V)`$, the complex span of the finite Heisenberg translates of the vacuum in $`\mathcal S(V)`$. Put

```math
L=\sum_{\tau\in\Sigma}\sum_{h=0}^{|n'|-1} h\,\kappa(\tau,h)=|\kappa|_{<|n'|},\qquad k=k^\theta_{c\,\mathrm{per}_P(s)},
```

where $`|\kappa|_{<|n'|}`$ is the [number of boxes](../definitions/grh_boxes.md) in columns of height below $`|n'|`$, and $`k`$ is the [theta kernel](../definitions/grh_theta_kernel_2.md) at scale $`c\,\mathrm{per}_P(s)`$, with $`\mathrm{per}_P`$ the [Taylor expansion scale](../definitions/grh_jet_scale.md), for the lift weight above, the characters $`a,b`$, and the level $`K`$.

Assume that $`d\,f`$, with $`d`$ viewed in $`\mathbb C`$ and the product viewed in $`\mathcal S(V)`$, belongs to the [standard data](../definitions/grh_standard_data.md) $`\mathcal S^{\mathrm{std}}_N(V)`$, where $`N`$ is viewed in the ring of integers of the quadratic field $`K_P=\mathbb Q(i\sqrt D)`$ of $`P`$. Assume also that $`\|\iota_p(c)\|\le 1`$ and $`d(ND)^L\mid M`$ in $`\mathbb N`$. Then $`M f\in S^{\le 1}_k(1,1)`$, the set of [kernel data raising the gauge by at most](../definitions/grh_raises.md) $`1`$. Explicitly, writing $`\omega`$ and $`J`$ for the action and jet map of $`k`$, and $`\lVert\xi\rVert^{u}_{\iota_p,g}`$ for the [Weyl gauge](../definitions/grh_weyl_gauge.md) at $`g`$ with weight $`(\kappa,u)`$, one has

```math
\bigl\lVert J(\omega(g,h)(M f))\,\xi\bigr\rVert^{e_a}_{\iota_p,h}
\le \lVert\xi\rVert^{e}_{\iota_p,g}
```

for every $`g\in G_f(E,n)`$, $`h\in G_f(E,n')`$, and $`\xi\in\mathbb C^{I_{n,\kappa}}`$, where $`I_{n,\kappa}`$ is the [Weyl index set](../definitions/grh_weyl_index.md).

## Proof

Write $`|z|_p=\|\iota_p(z)\|`$ for $`z\in\mathbb C`$. Divisibility gives $`q\in\mathbb N`$ with $`M=d(ND)^Lq`$. Put $`\Phi=d\,f`$ in the finite part. The image of $`N`$ in the ring of integers of $`K_P`$ is nonzero because that ring has characteristic zero. Its image in $`\mathbb C`$ is fixed by complex conjugation, so the [Weyl gauge bound for standard theta data](grh_mem_raises_of_standard_data.md) applied to $`\Phi`$ gives

```math
\Phi\in S^{\le C}_k(1,1),\qquad C=\left(\frac{|c|_p}{|ND|_p}\right)^L.
```

Here and below natural numbers inside $`|\cdot|_p`$ are viewed in $`\mathbb C`$. Since $`N\ne0`$ and $`D`$ is prime, $`ND`$ is nonzero. The unital ring homomorphism $`\iota_p`$ preserves natural numbers and is injective because its domain is a field. Thus $`|ND|_p>0`$.

Set $`z=(ND)^Lq\in\mathbb C`$. Multiplicativity of the norm gives

```math
|z|_p\left(\frac{|c|_p}{|ND|_p}\right)^L
=|ND|_p^L\,|q|_p\left(\frac{|c|_p}{|ND|_p}\right)^L
=|q|_p\,|c|_p^L\le 1.
```

The bound $`|q|_p\le1`$ holds because the norm is ultrametric, so natural numbers have norm at most $`1`$, and $`\iota_p`$ preserves $`q`$. The other factor is at most $`1`$ because $`0\le |c|_p\le1`$ and $`L`$ is a natural exponent. The calculation also holds for $`L=0`$, with zeroth powers equal to $`1`$.

Since [scalar multiplication of kernel data scales the Weyl-gauge bound](grh_smul_mem_raises.md), the displayed bound implies $`z\Phi\in S^{\le 1}_k(1,1)`$. Products and powers of natural numbers are preserved in $`\mathbb C`$, so $`z\Phi=M f`$. The factorization and this scalar identity also hold when $`d=0`$ or $`M=0`$. Unfolding the definition of $`S^{\le 1}_k(1,1)`$ at the two identity elements gives the stated gauge inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/ConjugatesOfJets.lean#L148-L153)

```lean
/-- If d·f lies in `Parameters.standardData` N, c is p-adically integral, and d(N·P.d)^L divides M,
L = `boxes` κ |n′|, then the theta kernel of scale c·per with datum M·f does not increase
p-adic gauges (`Kernel.raises`). -/
lemma mem_raises_of_dvd {N d M : ℕ} [NeZero N] f (hf :
  (d : ℂ) • f.1 ∈ standardData _ N) (hc : ‖ιₚ c‖ ≤ 1) (hM : d * (N * P.d) ^ boxes κ (card n') ∣ M) :
  (M : ℂ) • f ∈ (thetaKernel hκ (c * P.jetScale s) ha hb K).raises 1 1 1 := by
  rw [hM.choose_spec, mul_rotate, Nat.cast_mul, mul_smul]
  use Kernel.smul_mem_raises _ (mem_raises_of_standardData out hf)
    (by have := @ne ℕ _; grw [hc]; simp [IsUltrametricDist.norm_natCast_le_one, mul_pow, field, *])
```

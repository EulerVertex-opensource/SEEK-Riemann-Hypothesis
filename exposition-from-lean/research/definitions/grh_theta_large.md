---
type: definition
title: "Theta integral with the same source-rank twist in both characters"
status: draft
depends_on: [grh_theta_integral, grh_rank_twist, grh_local_datum, grh_upsilon_u1, grh_schrodinger_comb, grh_heisenberg_comb, grh_space_quot_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "thetaLarge"
  module: "Lib.Weil.DualPair.ThetaIntegralLaws"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/ThetaIntegralLaws.lean"
  lines: "49-50"
  statement_hash: "d48960ee2db3"
  proof_hash: "7476a2580e8c"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with Weil data. Let $`I,I'`$ be finite index sets with sign functions $`s:I\to\{\pm1\}`$ and $`s':I'\to\{\pm1\}`$. Take adelically framed Hermitian spaces $`S`$ and $`T`$ over $`E`$ indexed by $`(I,s)`$ and $`(I',s')`$, respectively. Each frame carries the rational Gram matrix to the diagonal matrix of its signs at every infinite place and to the identity at the finite places.

Fix an integer-valued weight $`\mu`$ on the infinite places and a split tame character datum $`\mathfrak c`$ of weight $`\mu`$. It consists of a continuous circle-valued character $`\nu`$ of the norm-one adeles, trivial on rational points, together with tame residue-field characters $`\psi_w`$ and a nonempty finite set $`P`$ of finite places. The weight is positive at each infinite place, $`P`$ is disjoint from its conjugate, and $`\psi_w\ne1`$ exactly for $`w\in P`$. On norm-one adeles with integral finite part, $`\nu`$ is the product of the archimedean components raised to their weights and the tame characters evaluated on the corresponding residue classes. Set $`a=\nu^{-1}\upsilon_{U(1)}^{\lfloor |I|/2\rfloor}`$, the [rank twist](grh_rank_twist.md) of $`\nu^{-1}`$, where $`\upsilon_{U(1)}`$ is the [restriction to the norm-one ideles](grh_upsilon_u1.md) of the splitting character in the Weil data.

Take $`v`$ in the archimedean vacuum model for $`\mathrm{Hom}(S,T)`$ and an arbitrary function $`\Phi:\mathrm{Mat}_{I'\times I}(\prod_{w\in P}E_w)\to\mathbb C`$, where $`E_w`$ is the completion at $`w`$. The model for $`v`$ is on the complex coordinate space indexed by the triples $`(w,i,j)`$ with $`w`$ infinite, $`i\in I'`$, and $`j\in I`$. Write $`D`$ for the diagonal matrix with entries $`s'(i)s(j)`$, $`d`$ for the number of coordinates, and $`dm_\infty=\pi^{-d}\,d\mathrm{vol}`$ for normalized Lebesgue measure. The model consists of the integrable functions satisfying, for every $`x`$,

```math
v(x)=\int v(y)\exp\!\left(\frac{x^*Dy-y^*Dx}{2}\right)\exp\!\left(-\frac{\|x-y\|^2}{2}\right)\,dm_\infty(y).
```

For a finite adelic matrix $`X`$, put $`q_\Phi(X)=\Phi((X_w)_{w\in P})`$, using entrywise projection to the completions in $`P`$. In the adelic vacuum model of $`\mathrm{Hom}(S,T)`$, let $`N_\Phi`$ be the vector obtained by applying the naming operator at $`P`$ for $`q_\Phi`$ to the vacuum. The naming operator uses the chosen generalized inverse of the [Schrödinger combination map](grh_schrodinger_comb.md) $`C^{\mathrm{Sch}}_P`$ followed by the [Heisenberg combination map](grh_heisenberg_comb.md) $`C^{\mathrm H}_{\mathrm{Hom}(S,T),P}`$. The full datum is the [local datum](grh_local_datum.md) $`\varphi_{v,\Phi}`$, the integrated archimedean Heisenberg action on this vector,

```math
\varphi_{v,\Phi}=\int v(y)\,\rho_\infty(y)N_\Phi\,dm_\infty(y),
```

where $`\rho_\infty`$ acts in the real Fock coordinates.

We write $`\theta^{\mathrm{lg}}_{\mathfrak c}(v,\Phi)`$, with $`S`$ and $`T`$ implicit, for the complex-valued function on $`G(E,s)`$ given by the [theta integral over the second unitary variable](grh_theta_integral.md)

```math
\theta^{\mathrm{lg}}_{\mathfrak c}(v,\Phi)(g)
=\int_{G(E,s')}\theta^{S,T}_{a,a}(\varphi_{v,\Phi})(g,h)\,d\mu_T(h).
```

Here $`G(E,s)`$ is the product of the complex unitary groups for $`\mathrm{diag}(s)`$ at the infinite places and the group of invertible finite adelic matrices satisfying $`g_f^*g_f=1`$. The group $`G(E,s')`$ is defined with $`I',s'`$. The kernel $`\theta^{S,T}_{a,a}(f)(g,h)`$ applies the theta functional of $`\mathrm{Hom}(S,T)`$ to $`\omega_{a,a}(g,h)f`$. The [measure](grh_space_quot_measure.md) $`\mu_T`$ is Haar measure on $`G(E,s')`$ weighted by the chosen cutoff for the rational subgroup of $`T`$, so the integral computes the integral over $`[U(T)]`$. The integral is a Bochner integral, with value zero in the nonintegrable case.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/ThetaIntegralLaws.lean#L49-L50)

```lean
/-- The theta integral over [U(T)] of the datum v ⊗ Φ at the ramified places of 𝔠, both
characters being ν⁻¹υ^⌊n/2⌋, n = rk S. -/
noncomputable abbrev thetaLarge v Φ :=
  thetaIntegral S T (rankTwist 𝔠.ν⁻¹ n) (rankTwist 𝔠.ν⁻¹ n) (localDatum S T v Φ 𝔠.readsAt)
```

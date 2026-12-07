---
type: definition
title: "Fock-space integrand for the cone integral"
status: draft
depends_on: [grh_line_term_real, grh_real_pair_weil, grh_weil_data, grh_space_2, grh_splitting, grh_is_base_adapted, grh_fock_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "coneIntegrand"
  module: "Lib.Weil.MixedModel.EquivariantCoefficients"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/EquivariantCoefficients.lean"
  lines: "29-31"
  statement_hash: "1b7be9fd631d"
  proof_hash: "da6494d06ea8"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Write $`V_E^\infty`$ for its set of infinite places. Let $`n,n',r,r'`$ be finite index sets with sign functions $`s,s',t,t'`$, respectively, valued in $`\mathbb Z^\times=\{\pm1\}`$. Let $`W,W',V,V'`$ be the corresponding [Hermitian spaces with adelic frames](grh_space_2.md). Fix [splittings](grh_splitting.md) $`A`$ of $`W'`$ over $`W`$ and $`X`$ of $`V'`$ over $`V`$, each splitting off one hyperbolic plane. Assume both are [base-adapted](grh_is_base_adapted.md), meaning that their adelic splitting frames have orthonormal columns at every infinite place and integral entries at every finite place. Fix $`\mu\colon V_E^\infty\to\mathbb Z`$.

For sign functions $`a`$ on $`P`$ and $`b`$ on $`Q`$, write $`\mathcal F_E(a,b)`$ for the [Fock space](grh_fock_space.md) with coordinates indexed by $`V_E^\infty\times(Q\times P)`$ and sign $`b(i)a(j)`$ at $`(w,(i,j))`$. Take $`\beta\in\{\mathrm{false},\mathrm{true}\}`$, $`\sigma\in\mathbb R`$, and $`v\in\mathcal F_E(s',t')`$. An input is a pair $`(k,z)`$ with $`k\in K_\infty K_0`$, the maximal compact subgroup for the sign function $`t'`$, and $`z\in(\mathbb C^{V_E^\infty})^\times`$, so $`z_w\ne0`$ for each $`w\in V_E^\infty`$. The group $`K_\infty K_0`$ has archimedean factor $`K_\infty=\prod_{w\in V_E^\infty}\bigl(U(\mathrm{diag}t')\cap U(1_{r'})\bigr)`$, where $`1_{r'}`$ is the identity matrix, and finite factor $`K_0`$ the stabilizer of the standard integral lattice in the finite adelic unitary group. Write $`k_\infty`$ for the archimedean component of $`k`$.

Set $`\gamma(w)=\lfloor |n'|/2\rfloor-\mu(w)`$, with $`|n'|`$ the cardinality of $`n'`$ and the division by two taken in $`\mathbb N`$ before conversion to $`\mathbb Z`$. We write $`F^{\mathrm{cone}}_{\beta,\sigma}(v;k,z)\in\mathcal F_E(s,t)`$ (with $`A,X,\mu`$ fixed) for the cone integrand, whose value is

```math
F^{\mathrm{cone}}_{\beta,\sigma}(v;k,z)
=\left[\prod_{w\in V_E^\infty}\left(\frac{z_w}{|z_w|}\right)^{2\mu(w)}\right]
\left(\prod_{w\in V_E^\infty}|z_w|^2\right)^\sigma
L^\beta_{A,X,\infty}(z)
\bigl(\omega^\infty_{\gamma,0}(1,k_\infty)v\bigr).
```

The phase factors use integer powers in $`\mathbb C`$. The positive real factor is the real power $`\sigma`$ of the idelic module $`\lvert(z,1)\rvert_{\mathbb A}`$ of the idele with archimedean component $`z`$ and finite component $`1`$. It is embedded in $`\mathbb C`$ for scalar multiplication. The operator $`\omega^\infty_{\gamma,0}(1,k_\infty)`$ of the [determinant-twisted real Weil representation](grh_real_pair_weil.md) is the Fock operator for left multiplication by $`k_{\infty,w}`$ on matrices at each infinite place $`w`$, multiplied by $`\prod_{w\in V_E^\infty}\det(k_{\infty,w})^{\gamma(w)}`$. Here $`1`$ is the identity in the first archimedean unitary factor and the second weight is the zero function on $`V_E^\infty`$.

The continuous complex-linear operator $`L^\beta_{A,X,\infty}(z)`$ is the [archimedean line-term operator](grh_line_term_real.md), the slice of the archimedean mixed model associated with the splitting and basis witnesses chosen from [Poisson summation for the two line terms and their adapted frames](../assets/grh_tsum_line_term.md) for $`A,X,\beta`$. At each infinite place $`w`$, its slice parameter is $`z_w`$ in the final one-dimensional summand and zero in all other coordinates.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/EquivariantCoefficients.lean#L29-L31)

```lean
/-- The integrand of the cone integral at (k, t): ∏(t_x/|t_x|)^(2μ(x)) · (∏|t_x|²)^σ times the
real slice `lineTermReal` at t of v moved by the real part of k. -/
noncomputable def coneIntegrand β (σ : ℝ) v (p : maxCompact E t' × (_ → ℂ)ˣ) :=
    ((∏ x, (p.2.1 x / ‖p.2.1 x‖) ^ (2 * μ x)) * (ideleAbs (p.2.map (.inl ..)) ^ σ :)) • lineTermReal
  A X β p.2 (realPairWeil ((card n' / 2 :) + (-μ) ·) 0 (1, p.1.1.1) v)
```

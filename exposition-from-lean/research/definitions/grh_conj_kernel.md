---
type: definition
title: "The conjugated theta kernel as a complex-linear functional"
status: draft
depends_on: [grh_pair_theta, grh_aux_pair_a, grh_aux_pair_b, grh_fock_datum, grh_aux_pair_2, grh_weyl_index, grh_harmonic_poly, grh_aux_datum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.conjKernel"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "155-156"
  statement_hash: "07b341f64184"
  proof_hash: "bf3855c8077e"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with Weil data. Let $`r`$ and $`n`$ be finite index sets, and fix an [auxiliary pair](grh_aux_pair_2.md) $`O`$ for $`E`$, $`r`$, $`n`$. Write $`s=\varepsilon_O`$ for its sign function, $`W`$ for its space, and $`V=I_n`$, the standard definite space whose Gram matrix and adelic frame are both the identity.

Take $`g\in G(E,s)=\bigl(\prod_{\tau\mid\infty}U(\mathrm{diag}s)\bigr)\times G_f(E,r)`$ and $`h\in G_f(E,n)`$. Here $`G_f(E,m)`$ consists of the invertible matrices indexed by $`m`$ over the finite adeles of $`E`$ satisfying $`u^*u=I_m`$, with conjugate transpose taken using the CM involution. In the adelic unitary group of $`V`$, the element $`(1,h)`$ has identity archimedean component and finite component $`h`$.

Put $`N=|n|`$ and define the mixed column multiplicity at each infinite place $`\tau`$ and each $`i\in\mathbb N`$ by

```math
\kappa(\tau,i)=k^+_O(\tau,i)+k^-_O(\tau,\max\{N-i,0\}).
```

Let $`\mathcal I=I_{n,\kappa}`$ be the [set of families of chosen standard fillings](grh_weyl_index.md), one at each infinite place, with row set $`n`$ and the specified column multiplicities. We write $`\overline{\mathcal K}_O(g,h)\colon(\mathcal I\to\mathbb C)\to\mathbb C`$ for the complex-linear functional on the space of all complex-valued functions on $`\mathcal I`$, with pointwise operations, whose value is

```math
\overline{\mathcal K}_O(g,h)(\xi)=\overline{\theta_{\mathrm{Hom}(W,V)}\!\left(\omega^{W,V}_{a,b}\bigl(g,(1,h)\bigr)\bigl(v_{P_{\bar\xi}}\otimes\Upsilon_O\bigr)\right)}.
```

Here $`\bar\xi`$ is coordinatewise complex conjugation, $`P_\eta=P_O^{\mathrm{harm}}(\eta)`$ is the [harmonic polynomial](grh_harmonic_poly.md) of $`\eta`$, and $`v_{P_\eta}\otimes\Upsilon_O`$ is the integrated [Fock datum](grh_fock_datum.md) $`\phi_O(\eta)`$ formed from the Fock vector of $`P_\eta`$ and the underlying vector of the [auxiliary finite datum](grh_aux_datum.md) $`\Upsilon_O`$. The operator $`\omega^{W,V}_{a,b}`$ is the pair Weil representation and $`\theta_{\mathrm{Hom}(W,V)}`$ is the theta functional on its data space; together they form the [theta kernel for the pair](grh_pair_theta.md), so that the value is $`\overline{\theta^{W,V}_{a,b}(\phi_O(\bar\xi))(g,(1,h))}`$. With $`\upsilon_1`$ the restriction of the Weil splitting character to the norm-one ideles, the two characters are the [auxiliary character](grh_aux_pair_a.md) $`a=\upsilon_1^{|\{j\in r:s(j)=-1\}|}`$ and the [rank twist](grh_aux_pair_b.md) $`b=\mu_O\,\upsilon_1^{\lfloor N/2\rfloor}`$, where $`\mu_O`$ is the character of $`O`$. The functional preserves addition and complex scalar multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L155-L156)

```lean
/-- For g in U(W)(𝔸) and finite h in U(V), the linear form ξ ↦ conj θ(ω_{a,b}(g, h)(v_{P_ξ̄} ⊗
Υ)), with ξ̄ the complex conjugate of ξ. -/
def conjKernel g h := IsLinearMap.mk' (R := ℂ) (fun ξ ↦ conj
  (pairTheta _ _ O.a O.b (O.fockDatum (star ξ)) (g, 1, h))) (by constructor <;> simp [pairTheta])
```

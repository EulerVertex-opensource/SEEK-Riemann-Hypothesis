---
type: definition
title: "The adelic Fock datum of an auxiliary pair"
status: draft
depends_on: [grh_integrated, grh_harmonic_poly, grh_aux_datum, grh_weil_data, grh_aux_pair_2, grh_is_conj_apart, grh_has_weight, grh_weyl_index, grh_mixed_cartan, grh_tensor_poly, grh_letter_poly, grh_vacuum_datum, grh_name, grh_adelic_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.fockDatum"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "151-151"
  statement_hash: "76f9e645fb6f"
  proof_hash: "be4c514367af"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`r`$ and $`n`$ be finite index sets, and fix an [auxiliary pair](grh_aux_pair_2.md) $`O`$ for $`E`$, $`r`$, $`n`$. The pair carries two finite indexed families of places that are [conjugate-apart](grh_is_conj_apart.md) on their disjoint union, a sign function $`s=\varepsilon_O:r\to\{\pm1\}`$, a framed hermitian space $`W`$ with signs $`s`$, an injection $`u:r\hookrightarrow n`$, and an indexing function $`\mathrm{ord}_O:r\to\mathbb N`$. It also carries column multiplicities $`k^+_\tau(i),k^-_\tau(i)\in\mathbb N`$ for infinite places $`\tau`$ and heights $`i\in\mathbb N`$, and a continuous circle-valued character $`\mu`$ of the norm-one adeles that is trivial on rational points. It is required that $`\mu`$ have [weight given by the integer weight](grh_has_weight.md) of $`O`$ and tame residue characters $`(\psi_w)_w`$, a family of residue-field multiplicative characters. Each $`\psi_w`$ is trivial outside the two families of places, and $`|r|<|n|`$.

Set $`H=\mathrm{Hom}(W,I_n)`$, where $`I_n`$ has identity Gram matrix and identity adelic frame. The coordinates of $`H`$ are indexed by $`n\times r`$, and the sign at $`(a,b)`$ is $`s_H(a,b)=s(b)`$. At each infinite place $`\tau`$, put

```math
\ell_\tau(i)=k^+_\tau(i)+k^-_\tau\bigl(\max\{|n|-i,0\}\bigr).
```

Let $`\mathcal T_\ell=I_{n,\ell}`$ be the [finite set of families](grh_weyl_index.md) that choose at each infinite place a filling from the chosen standard set on row set $`n`$, with column heights below $`|n|`$ and multiplicities $`\ell_\tau`$. For any function $`\xi:\mathcal T_\ell\to\mathbb C`$, let $`P_\xi=P_O^{\mathrm{harm}}(\xi)`$ be its [harmonic polynomial](grh_harmonic_poly.md). This polynomial in variables indexed by $`\iota=V_E^\infty\times(n\times r)`$ is obtained by multiplying $`\xi`$ by the [chosen integral mixed Cartan matrix](grh_mixed_cartan.md) $`M_{k^+,k^-}`$, viewed over $`\mathbb C`$, and applying the [tensor polynomial map](grh_tensor_poly.md) $`P^{\otimes}_O`$. The latter sends each coordinate basis vector indexed by a pair of fillings to the product of their [letter substitution polynomials](grh_letter_poly.md) $`\mathrm{poly}^{s,c}_\kappa`$, using the signs and indexing function of $`O`$ and the parameters $`c=+1,\kappa=k^+`$ and $`c=-1,\kappa=k^-`$, respectively.

Let $`\Upsilon_O`$ be the underlying vector of the [auxiliary finite datum](grh_aux_datum.md) of $`O`$ in $`\mathcal S(H)`$. It belongs to the complex span of the finite Heisenberg translates of the vacuum. To specify it, let $`M`$ and $`Q`$ be the products of the primes in the chosen and twist families, respectively, and set $`\mathfrak m=M^2Q`$. On $`n\times r`$ matrices modulo $`\mathfrak m`$, reduce the matrix entrywise to $`X_i`$ in the residue field at each indexed place $`i`$. The residue function is zero unless $`X_i`$ is the inclusion matrix of $`u`$ at every chosen place. Otherwise its value is the product over the twist indices $`i`$ of $`\psi_{w_i}(\det(X_i[u,\mathrm{id}_r]))`$, where the square submatrix is taken along the rows selected by $`u`$ and all columns. An empty product is $`1`$. The [vacuum datum](grh_vacuum_datum.md) $`\Psi\otimes\varphi^\circ`$ lifts this function to finite adelic vectors by reading it on the components at places dividing $`\mathfrak m`$ when every coordinate is integral there, and assigning zero otherwise. It then applies the [naming operator](grh_name.md) $`\mathcal N`$ for those places and that lifted function to the vacuum.

Write $`\sigma_{(\tau,a,b)}=s(b)`$. For $`y\in\mathbb C^\iota`$, define $`\zeta(y)_c=\overline{y_c}`$ if $`\sigma_c=+1`$ and $`\zeta(y)_c=y_c`$ if $`\sigma_c=-1`$. The Fock vector of $`P_\xi`$ is

```math
v_{P_\xi}(y)=P_\xi(\zeta(y))\exp\!\left(-\tfrac12\sum_{c\in\iota}|y_c|^2\right).
```

We write $`\phi_O(\xi)`$ for the Fock datum of $`O`$ at $`\xi`$, the element of the adelic Heisenberg vacuum model $`\mathcal S(H)`$ defined by

```math
\phi_O(\xi)=\int_{\mathbb C^\iota}v_{P_\xi}(y)\,\varrho_H\bigl(\Sigma_{s_H}(y,0)\bigr)\Upsilon_O\,d\mu_{\mathbb R}(y).
```

Here $`\varrho_H`$ is the adelic Heisenberg representation on $`\mathcal S(H)`$, $`\Sigma_{s_H}(y,0)`$ inserts $`y`$ through the scaled archimedean [orthogonal-sum coordinates](grh_adelic_sum.md) with zero finite component, and $`\mu_{\mathbb R}`$ is Lebesgue measure on $`\mathbb C^\iota`$ divided by $`\pi^{|\iota|}`$. The integral is the bounded bilinear pairing $`I_H`$, the [integrated Archimedean Heisenberg action](grh_integrated.md), with $`v_{P_\xi}`$ as its first input and the underlying vector $`\Upsilon_O`$ as its second.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L151-L151)

```lean
/-- The datum v_{P_ξ} ⊗ Υ in 𝒮(Hom(W, V)): the Fock vector of the polynomial P_ξ =
`AuxPair.harmonicPoly` ξ tensored with the finite datum `AuxPair.auxDatum`. -/
@[simp] abbrev fockDatum ξ := integrated _ (O.harmonicPoly ξ) O.auxDatum.1
```

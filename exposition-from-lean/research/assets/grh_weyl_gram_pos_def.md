---
type: lemma
title: "Positive definiteness of the complex Weyl Gram matrix"
status: draft
source:
  kind: note
depends_on: [lib_deruyts_standard_basis, grh_weyl_gram_is_symm, grh_fock_pairing_to_poly_nabla_basis]
uses_definitions: [grh_weyl_index_fam, grh_std_tableau, grh_is_std_tableau_set, grh_weyl_gram, grh_to_poly, grh_hook_number, lib_fischer_pairing]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "weylGram_posDef"
  module: "Lib.GLn.SchurModule.Gram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Gram.lean"
  lines: "177-179"
  statement_hash: "02171936f811"
  proof_hash: "9fde600b4e6c"
---

## Statement

Let $`\Phi`$ be a finite set, let $`n_\tau`$ be a finite set for each $`\tau\in\Phi`$, and let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$ be arbitrary. The row and column index set is the set of [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md)

```math
I_{n,\kappa}=\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(n_\tau,|n_\tau|,\kappa(\tau)),
```

where $`\mathcal T^{\mathrm{std}}(m,N,k)`$ is the set of [chosen standard tableaux](../definitions/grh_std_tableau.md), the fillings in the finite set selected by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](../definitions/grh_is_std_tableau_set.md) for $`(m,N,k)`$. Let $`G_{n,\kappa}`$ be the matrix obtained by mapping each entry of the integer [Weyl Gram matrix](../definitions/grh_weyl_gram.md) into $`\mathbb C`$. Then $`G_{n,\kappa}`$ is Hermitian, and for every nonzero vector $`\xi\colon I_{n,\kappa}\to\mathbb C`$ the following scalar is real and strictly positive:

```math
\sum_{i\in I_{n,\kappa}}\overline{\xi_i}\,(G_{n,\kappa}\xi)_i.
```

## Proof

The matrix $`G_{n,\kappa}`$ has integer entries and is [symmetric](grh_weyl_gram_is_symm.md), so it is a real symmetric matrix and in particular Hermitian. It remains to prove positivity.

Let $`N(\tau)=|n_\tau|`$ for each $`\tau\in\Phi`$. Write $`\mathrm{poly}_\kappa(\xi)=\sum_i(G_{n,\kappa}\xi)_ib_i`$ for the [map from Weyl coordinates to polynomials](../definitions/grh_to_poly.md) over $`\mathbb C`$, $`\langle P,Q\rangle_F=P(\partial)Q(0)`$ for the bilinear [Fock pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md), and $`H=\langle f^+_{\kappa,N},f^+_{\kappa,N}\rangle_F`$ for the [hook number](../definitions/grh_hook_number.md). In the monomial basis, $`\langle P,Q\rangle_F=\sum_d d!\,P_dQ_d`$ with $`d!=\prod_i d_i!`$. Hence $`\langle\bar P,P\rangle_F=\sum_dd!\,|P_d|^2>0`$ for every nonzero $`P`$, where $`\bar P`$ has the complex conjugate coefficients. In particular $`H>0`$, because the highest polynomial is a nonzero integer polynomial (a product of nonzero leading minors).

By [the Fock pairing with a standard minor product](grh_fock_pairing_to_poly_nabla_basis.md) over $`\mathbb C`$, $`\langle\mathrm{poly}_\kappa(\eta),b_k\rangle_F=H\eta_k`$ for all $`\eta`$ and $`k`$. Expanding the second argument by bilinearity gives

```math
\langle\mathrm{poly}_\kappa(\eta),\mathrm{poly}_\kappa(\xi)\rangle_F=\sum_k(G_{n,\kappa}\xi)_k\,H\eta_k=H\,\eta^{\mathsf T}G_{n,\kappa}\xi .
```

The minor products $`b_i`$ have integer coefficients and $`G_{n,\kappa}`$ is real, so $`\overline{\mathrm{poly}_\kappa(\xi)}=\mathrm{poly}_\kappa(\bar\xi)`$. Taking $`\eta=\bar\xi`$,

```math
H\sum_i\overline{\xi_i}\,(G_{n,\kappa}\xi)_i=\bigl\langle\overline{\mathrm{poly}_\kappa(\xi)},\mathrm{poly}_\kappa(\xi)\bigr\rangle_F .
```

If $`\xi\ne0`$, then $`\mathrm{poly}_\kappa(\xi)\ne0`$, since $`\langle\mathrm{poly}_\kappa(\xi),b_k\rangle_F=H\xi_k\ne0`$ for some $`k`$. The right-hand side is therefore real and strictly positive, and dividing by $`H>0`$ shows that $`\sum_i\overline{\xi_i}(G_{n,\kappa}\xi)_i`$ is real and strictly positive.

The linear independence of the minor products of semistandard tableaux, [Deruyts' theorem](../library/fulton_young_tableaux/assets/lib_deruyts_standard_basis.md), enters through the formula for the Fock pairing used above.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L177-L179)

```lean
/-- The integer Gram matrix, viewed as a complex matrix, is positive definite. -/
lemma weylGram_posDef : (weylGramOver : Matrix (WeylIndexFam n κ) _ ℂ).PosDef :=
  .of_dotProduct_mulVec_pos (.ext (by simp [weylGram_isSymm.apply])) fun ξ h ↦ by
  simpa [-mul_sum] using fockPairing_star_self_pos ((map_ne_zero_iff _ toPoly_injective).2 h)
```

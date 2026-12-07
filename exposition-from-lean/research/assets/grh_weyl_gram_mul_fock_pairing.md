---
type: lemma
title: "Gram matrix times Fock pairing matrix equals hook number times identity"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gram_is_symm, grh_fock_pairing_to_poly_nabla_basis]
uses_definitions: [lib_fischer_pairing, grh_weyl_gram, grh_nabla_basis, grh_hook_number, grh_rank_at, grh_to_poly, grh_weyl_index_fam, grh_highest_poly, grh_nabla_combination]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylGram_mul_fockPairing"
  module: "Lib.GLn.SchurModule.Gram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Gram.lean"
  lines: "162-164"
  statement_hash: "76e436127f45"
  proof_hash: "c69caef60a64"
---

## Statement

Let $`\Phi`$ be a finite set. For each $`\tau\in\Phi`$ let $`n_\tau`$ be a finite set, with [rank](../definitions/grh_rank_at.md) $`r_\tau=|n_\tau|`$. Let $`\kappa\colon\Phi\to\mathbb N\to\mathbb N`$. Let $`I=I_{n,\kappa}`$ be the finite set of [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md), the families $`(T_\tau)_\tau`$ with $`T_\tau`$ a chosen standard tableau with rows $`n_\tau`$, heights $`h< r_\tau`$ and multiplicities $`\kappa(\tau,h)`$. For $`i\in I`$ let $`b_i=b_i^{\mathbb Z,n,\kappa}`$ be the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md), the product over $`\tau`$ of the minor products of $`i_\tau`$, taken in the variables $`y_{(\tau,a),j}`$. Let $`G=G_{n,\kappa}`$ be the [Weyl Gram matrix](../definitions/grh_weyl_gram.md), the $`I\times I`$ integer matrix with kernel $`\sum_{i,j}G_{ij}\,b_i(x)\,b_j(y)=f^+_\kappa(y^{\mathsf T}x)`$. Let $`\langle p,q\rangle_F`$ be the [Fock pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md) over $`\mathbb Z`$, the bilinear form $`p(\partial)q(0)`$, so $`\langle x^d,x^d\rangle_F=d!`$ and distinct monomials are orthogonal. Let $`f^+_{\kappa,r}`$ be the [highest polynomial](../definitions/grh_highest_poly.md) over $`\mathbb Z`$,

```math
f^+_{\kappa,r}=\prod_{\tau}\prod_{h< r_\tau}(\Delta_{\tau,h})^{\kappa(\tau,h)},
```

where $`\Delta_{\tau,h}`$ is the leading principal $`h\times h`$ minor of the block-$`\tau`$ variable array. Let $`H_{\kappa,r}=\langle f^+_{\kappa,r},f^+_{\kappa,r}\rangle_F\in\mathbb Z`$ be the [hook number](../definitions/grh_hook_number.md). Let $`P`$ be the $`I\times I`$ matrix with $`P_{ij}=\langle b_i,b_j\rangle_F`$. Then

```math
G\,P=H_{\kappa,r}\cdot 1
```

as $`I\times I`$ integer matrices, where $`1`$ is the identity and $`H_{\kappa,r}`$ acts by integer scalar multiplication. Equivalently, for all $`j,k\in I`$, $`\sum_i G_{ji}\langle b_i,b_k\rangle_F=H_{\kappa,r}\,\delta_{jk}`$. All of this holds for any $`\Phi`$, $`n`$, $`\kappa`$, including empty ones, and $`I`$ may be empty.

## Proof

Work over $`R=\mathbb Z`$, which is an integral domain of characteristic zero. The result that [the Fock pairing with a standard minor product recovers a coordinate times the hook number](grh_fock_pairing_to_poly_nabla_basis.md) then applies. It says that for every $`\xi\colon I\to\mathbb Z`$ and every $`k\in I`$,

```math
\langle\mathrm{poly}_\kappa(\xi),b_k\rangle_F=H_{\kappa,r}\,\xi_k,
```

where $`\mathrm{poly}_\kappa`$ is the [linear map from Weyl coordinates to polynomials](../definitions/grh_to_poly.md). Here the canonical map $`\mathbb Z\to\mathbb Z`$ is the identity.

By definition, $`\mathrm{poly}_\kappa(\xi)`$ is the [linear combination of the indexed products of minors](../definitions/grh_nabla_combination.md) with coefficient vector $`G\xi`$, that is, $`\mathrm{poly}_\kappa(\xi)=\sum_i (G\xi)_i b_i`$; the entrywise image of $`G`$ under the identity map $`\mathbb Z\to\mathbb Z`$ is $`G`$ itself.

Fix $`j`$ and take $`\xi=e_j`$, the function equal to $`1`$ at $`j`$ and $`0`$ elsewhere. Then $`(Ge_j)_i=G_{ij}`$, so $`\mathrm{poly}_\kappa(e_j)=\sum_i G_{ij}b_i`$.

The Fock pairing is $`\mathbb Z`$-bilinear, so

```math
\langle\mathrm{poly}_\kappa(e_j),b_k\rangle_F=\sum_i G_{ij}\langle b_i,b_k\rangle_F=\sum_i G_{ij}P_{ik}.
```

The lemma gives the same quantity as $`H_{\kappa,r}\,(e_j)_k=H_{\kappa,r}\,\delta_{jk}`$. So $`\sum_i G_{ij}P_{ik}=H_{\kappa,r}\,\delta_{jk}`$ for all $`j,k`$.

The [symmetry of the integer Weyl Gram matrix](grh_weyl_gram_is_symm.md) says $`G_{ij}=G_{ji}`$. Therefore

```math
(GP)_{jk}=\sum_i G_{ji}P_{ik}=\sum_i G_{ij}P_{ik}=H_{\kappa,r}\,\delta_{jk}.
```

The $`(j,k)`$ entry of $`H_{\kappa,r}\cdot 1`$ is $`H_{\kappa,r}\,\delta_{jk}`$, so comparing entries gives $`GP=H_{\kappa,r}\cdot 1`$. The step is purely formal if $`I`$ is empty.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L162-L164)

```lean
/-- The integer Gram matrix times the matrix of Fock pairings ⟨b_i,b_j⟩ of the basis minor
products equals the hook number times the identity matrix.

Known result: Contravariant form on Weyl's lattice, Fischer product, irreducibility under U(n). -/
lemma weylGram_mul_fockPairing : weylGram n κ * (of fun i j ↦ fockPairing ℤ (nablaBasis ℤ n κ i)
  (nablaBasis ℤ n κ j)) = hookNumber κ (rankAt n) • 1 := ext (by simpa [-zsmul_eq_mul, toPoly,
  weylGram_isSymm.apply, eq_comm] using fockPairing_toPoly_nablaBasis <| Pi.single · (1 : ℤ))
```

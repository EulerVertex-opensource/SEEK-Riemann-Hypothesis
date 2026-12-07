---
type: lemma
title: "Symmetry of the integer Weyl Gram matrix"
status: draft
source:
  kind: note
depends_on: [grh_fock_pairing_to_poly_nabla_basis]
uses_definitions: [grh_weyl_gram, grh_std_tableau, grh_weyl_kernel, grh_nabla_basis, grh_to_poly, lib_fischer_pairing, grh_hook_number, grh_highest_poly]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylGram_isSymm"
  module: "Lib.GLn.SchurModule.Gram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Gram.lean"
  lines: "154-156"
  statement_hash: "8ec107713071"
  proof_hash: "17110a3da50b"
---

## Statement

Let $`\Phi`$ be a finite set, let $`n=(n_\tau)_{\tau\in\Phi}`$ be a family of finite sets, and let $`\kappa\colon\Phi\to\mathbb N\to\mathbb N`$. Write $`N_\tau=|n_\tau|`$ and let $`I=\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(n_\tau,N_\tau,\kappa(\tau,\cdot))`$, where each factor is the finite set of [chosen standard tableaux](../definitions/grh_std_tableau.md), the fillings in the chosen standard set for those rows, heights, and multiplicities. The integer [Weyl Gram matrix](../definitions/grh_weyl_gram.md) $`G_{n,\kappa}`$ of the [Weyl kernel](../definitions/grh_weyl_kernel.md) $`f^+_\kappa(y^{\mathsf T}x)`$ in the chosen minor-product basis is symmetric. That is, $`(G_{n,\kappa})_{ij}=(G_{n,\kappa})_{ji}`$ for all $`i,j\in I`$.

## Proof

Fix $`i,j\in I`$ and work over $`R=\mathbb Z`$, which is an integral domain of characteristic zero. For $`k\in I`$, let $`b_k=b_k^{\mathbb Z,n,\kappa}`$ be the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md) over $`\mathbb Z`$, and let $`\mathrm{poly}_\kappa\colon\mathbb Z^I\to\mathbb Z[X_{(\tau,a),c}\mid \tau\in\Phi,\ a\in n_\tau,\ c\in\mathbb N]`$ be the [linear map from Weyl coordinates to polynomials](../definitions/grh_to_poly.md), given by $`\mathrm{poly}_\kappa(\xi)=\sum_{k\in I}(G_{n,\kappa}\xi)_k\,b_k`$ (the entrywise image of $`G_{n,\kappa}`$ under the identity map $`\mathbb Z\to\mathbb Z`$ being $`G_{n,\kappa}`$ itself). Let $`\langle\cdot,\cdot\rangle_F`$ be the [Fock pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md) over $`\mathbb Z`$, and let $`H_{\kappa,N}=\langle f^+_{\kappa,N},f^+_{\kappa,N}\rangle_F\in\mathbb Z`$ be the [hook number](../definitions/grh_hook_number.md) of the [highest polynomial](../definitions/grh_highest_poly.md) $`f^+_{\kappa,N}`$ over $`\mathbb Z`$.

Since $`\mathbb Z`$ is an integral domain of characteristic zero, the lemma that [the Fock pairing with a standard minor product recovers a coordinate times the hook number](grh_fock_pairing_to_poly_nabla_basis.md) applies and gives $`\langle\mathrm{poly}_\kappa(\xi),b_k\rangle_F=H_{\kappa,N}\,\xi_k`$ for all $`\xi\in\mathbb Z^I`$ and $`k\in I`$. For any $`\xi,\eta\in\mathbb Z^I`$, expanding $`\mathrm{poly}_\kappa(\eta)=\sum_{k\in I}(G_{n,\kappa}\eta)_k\,b_k`$ and using $`\mathbb Z`$-linearity of the Fock pairing in its second argument yields

```math
\langle\mathrm{poly}_\kappa(\xi),\mathrm{poly}_\kappa(\eta)\rangle_F
=\sum_{k\in I}(G_{n,\kappa}\eta)_k\,\langle\mathrm{poly}_\kappa(\xi),b_k\rangle_F
=H_{\kappa,N}\sum_{k\in I}\xi_k\,(G_{n,\kappa}\eta)_k.
```

Let $`e_i,e_j\in\mathbb Z^I`$ be the $`i`$th and $`j`$th standard unit vectors, so $`(e_i)_k=1`$ if $`k=i`$ and $`0`$ otherwise. Then $`(G_{n,\kappa}e_j)_k=(G_{n,\kappa})_{kj}`$, whence $`\sum_{k\in I}(e_i)_k\,(G_{n,\kappa}e_j)_k=(G_{n,\kappa})_{ij}`$, and the identity above gives $`\langle\mathrm{poly}_\kappa(e_i),\mathrm{poly}_\kappa(e_j)\rangle_F=H_{\kappa,N}\,(G_{n,\kappa})_{ij}`$. Exchanging $`i`$ and $`j`$ gives $`\langle\mathrm{poly}_\kappa(e_j),\mathrm{poly}_\kappa(e_i)\rangle_F=H_{\kappa,N}\,(G_{n,\kappa})_{ji}`$. Because the Fock pairing on polynomials is symmetric (by its monomial expansion $`\langle P,Q\rangle_F=\sum_d d!\,[X^d]P\,[X^d]Q`$, with $`d!=\prod_v d(v)!`$), it follows that

```math
H_{\kappa,N}\,(G_{n,\kappa})_{ij}
=\langle\mathrm{poly}_\kappa(e_i),\mathrm{poly}_\kappa(e_j)\rangle_F
=\langle\mathrm{poly}_\kappa(e_j),\mathrm{poly}_\kappa(e_i)\rangle_F
=H_{\kappa,N}\,(G_{n,\kappa})_{ji}.
```

To see that $`H_{\kappa,N}\ne 0`$, evaluate $`f^+_{\kappa,N}`$ at the integer array $`p`$ given by $`p_{(\tau,r),c}=1`$ if $`r=c`$ and $`0`$ otherwise (for $`\tau\in\Phi`$, $`0\le r< N_\tau`$, and $`c\in\mathbb N`$). Each leading principal $`h\times h`$ minor ($`0\le h< N_\tau`$) becomes the determinant of the $`h\times h`$ identity matrix, which equals $`1`$ (and empty products equal $`1`$), so $`f^+_{\kappa,N}(p)=1\ne 0`$ and hence $`f^+_{\kappa,N}\ne 0`$. Writing $`f^+_{\kappa,N}=\sum_d c_d X^d`$, the monomial formula gives $`H_{\kappa,N}=\sum_{d:\,c_d\ne 0} c_d^2\,d!`$, a nonempty sum of strictly positive integers; therefore $`H_{\kappa,N}>0`$ and in particular $`H_{\kappa,N}\ne 0`$. Since $`\mathbb Z`$ is an integral domain, cancelling $`H_{\kappa,N}`$ yields $`(G_{n,\kappa})_{ij}=(G_{n,\kappa})_{ji}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L154-L156)

```lean
/-- The integer Gram matrix of the kernel f(yᵀx) in the basis of minor products is symmetric. -/
lemma weylGram_isSymm : (weylGram n κ).IsSymm := .ext fun i j ↦ by
  simpa using
    (fockPairing_comm ..).trans (fockPairing_toPoly_toPoly (Pi.single i 1) (Pi.single j (1 : ℤ)))
```

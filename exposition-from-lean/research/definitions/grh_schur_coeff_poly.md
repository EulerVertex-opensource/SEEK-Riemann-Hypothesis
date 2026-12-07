---
type: definition
title: "Schur matrix coefficient polynomial"
status: draft
depends_on: [grh_schur_2, grh_weyl_index, grh_is_std_tableau_set, grh_nabla_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schurCoeffPoly"
  module: "Lib.Weil.CompactLift.BranchingPeriod"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/BranchingPeriod.lean"
  lines: "30-30"
  statement_hash: "05be28348c48"
  proof_hash: "6dae95e10773"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place $`\tau`$, of a complex embedding inducing $`\tau`$. Write $`\Phi`$ for its set of infinite places. Let $`n`$ and $`n'`$ be finite index types and let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$ be arbitrary. For $`m=n`$ or $`m=n'`$, let $`W_m=I_{m,\kappa}`$ be the [Weyl index set](grh_weyl_index.md). An element of $`W_m`$ chooses, at every $`\tau\in\Phi`$, a filling in the finite set chosen by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](grh_is_std_tableau_set.md) with row type $`m`$, height bound $`|m|`$, and multiplicities $`\kappa_\tau`$. A filling assigns an ordered $`h`$-tuple in $`m`$ to each of the $`\kappa_\tau(h)`$ columns of every height $`0\le h<|m|`$.

Given $`A\colon W_{n'}\to\mathbb C`$ and $`\xi\colon W_n\to\mathbb C`$, set $`R=\mathbb C[z_{\tau,b,c}\mid(\tau,b,c)\in\Phi\times(n'\times n)]`$. Let $`C\colon\mathbb C\to R`$ be the constant-polynomial embedding and let $`z_\tau`$ be the matrix with rows indexed by $`n'`$ and columns indexed by $`n`$, with entry $`z_\tau(b,c)=z_{\tau,b,c}`$. We write $`A^{\mathsf T}S_\kappa(z)\,\xi`$ for the Schur matrix coefficient polynomial at $`(A,\xi)`$, namely the polynomial

```math
\sum_{i\in W_{n'}} C(A(i))\left(\sum_{j\in W_n}S_\kappa(z)_{i,j}\,C(\xi(j))\right).
```

Here $`S_\kappa(z)`$ is the [Schur matrix](grh_schur_2.md) over $`R`$, with rows indexed by $`W_{n'}`$ and columns by $`W_n`$. Its defining formula uses auxiliary variables $`y^{(m)}_{\tau,a,\ell}`$ indexed by $`\tau\in\Phi`$, $`a\in m`$, and $`\ell\in\mathbb N`$. Put $`B^{(m)}_u=b_u^{R,m,\kappa}`$, the [blockwise product of tableau minors](grh_nabla_basis.md): the product over $`\tau`$ of the tableau minor products for $`u_\tau`$ in the block of rows at $`\tau`$. Let $`D`$ be the product over $`\tau`$ of the determinant in all rows of the $`n`$-block, ordered by a fixed enumeration of $`n`$ by $`\{0,\dots,|n|-1\}`$, and the first $`|n|`$ columns, raised to the exponent $`d_\tau`$. Here $`d_\tau=\kappa_\tau(|n|)`$ if $`|n|<|n'|`$, and $`d_\tau=0`$ otherwise. Define the linear-combination map $`L`$ and the row substitution $`\sigma_z`$ by

```math
L\colon R^{W_n}\to R[y^{(n)}],\qquad L(q)=\sum_{j\in W_n} q(j) B^{(n)}_j D,
```

```math
\sigma_z\colon R[y^{(n')}]\to R[y^{(n)}],\qquad y^{(n')}_{\tau,b,\ell}\longmapsto\sum_{c\in n}z_{\tau,b,c}\,y^{(n)}_{\tau,c,\ell}.
```

The substitution fixes $`R`$. Let $`s_L`$ be a chosen section of $`L`$, so $`L(s_L(p))=p`$ for every $`p`$ in the image of $`L`$. The matrix entry is

```math
S_\kappa(z)_{i,j}=\bigl(s_L(\sigma_z(B^{(n')}_i))\bigr)(j).
```

The section $`s_L`$ selects a preimage under $`L`$ when one exists and takes an arbitrary value otherwise. The coefficient formula is complex bilinear, with ordinary transpose and no complex conjugation. Empty sums are zero and empty products are one.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/BranchingPeriod.lean#L30-L30)

```lean
/-- The bilinear map (A, ξ) ↦ Aᵀ S_κ(z) ξ, with values polynomials in the entries of the n′ × n
matrices z_τ. -/
def schurCoeffPoly := C ∘ A ⬝ᵥ schur κ (fun τ ↦ of fun b c ↦ X (τ, b, c)) *ᵥ C ∘ ξ
```

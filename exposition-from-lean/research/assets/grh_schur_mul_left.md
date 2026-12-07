---
type: lemma
title: "Schur matrices preserve left multiplication by square matrices"
status: draft
source:
  kind: note
depends_on: [grh_schur_eq_of_expansion, grh_sum_schur_smul_nabla_basis, grh_fits_ranks_refl, grh_schur_det_exp_self]
uses_definitions: [grh_schur_2, grh_weyl_index_fam, grh_row_subst, grh_nabla_basis, grh_schur_det_exp, grh_det_pow_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schur_mul_left"
  module: "Lib.GLn.SchurModule.SchurMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurMatrix.lean"
  lines: "163-164"
  statement_hash: "db790285f71d"
  proof_hash: "1d5c9eebaaea"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite index set, and let $`(n_\tau)_{\tau\in\Phi}`$ and $`(n'_\tau)_{\tau\in\Phi}`$ be families of finite sets. Let $`\kappa_\tau\colon\mathbb N\to\mathbb N`$ for each $`\tau\in\Phi`$. Assume that for every $`\tau\in\Phi`$, one has $`|n_\tau|\le |n'_\tau|`$ and $`\kappa_\tau(h)=0`$ for every natural number $`h`$ with $`|n_\tau|< h<|n'_\tau|`$.

For every family $`z=(z_\tau)_{\tau\in\Phi}`$ with $`z_\tau\in\mathrm{Mat}_{n'_\tau,n_\tau}(R)`$ and every family $`g=(g_\tau)_{\tau\in\Phi}`$ with $`g_\tau\in\mathrm{Mat}_{n'_\tau,n'_\tau}(R)`$, the [Schur matrices](../definitions/grh_schur_2.md) satisfy

```math
S_\kappa((g_\tau z_\tau)_{\tau\in\Phi})=S_\kappa(g)S_\kappa(z).
```

Here $`I_{m,\kappa}=\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(m_\tau,|m_\tau|,\kappa_\tau)`$ is the [set of families of chosen standard fillings](../definitions/grh_weyl_index_fam.md). The two sides have rows indexed by $`I_{n',\kappa}`$ and columns indexed by $`I_{n,\kappa}`$, and the product on the right sums over $`I_{n',\kappa}`$.

## Proof

Let $`y'`$ denote the matrix variables $`y'_{(\tau,b),\ell}`$ ($`b\in n'_\tau`$, $`\ell\in\mathbb N`$) and let $`y`$ denote the matrix variables $`y_{(\tau,a),\ell}`$ ($`a\in n_\tau`$, $`\ell\in\mathbb N`$). For each polynomial $`f`$ in $`R[y']`$, [row substitution](../definitions/grh_row_subst.md) by $`g`$ followed by row substitution by $`z`$ sends each generator $`y'_{(\tau,b),\ell}`$ to

```math
\sum_{a\in n'_\tau} g_\tau(b,a)\sum_{u\in n_\tau} z_\tau(a,u)\,y_{(\tau,u),\ell}
=\sum_{u\in n_\tau} (g_\tau z_\tau)(b,u)\,y_{(\tau,u),\ell},
```

so the composite $`R`$-algebra homomorphism $`f\mapsto \bigl(f(gy')\bigr)(zy)`$ agrees on all variables, and hence everywhere, with row substitution $`f\mapsto f\bigl((g_\tau z_\tau)_{\tau\in\Phi}y\bigr)`$.

Write $`b_j^{R,n,\kappa}(y)`$ and $`b_k^{R,n',\kappa}(y')`$ for the [blockwise products of tableau minors](../definitions/grh_nabla_basis.md). Since $`\Phi`$ and all sets $`n'_\tau`$ are finite, applying [reflexivity of the rank-fit condition](grh_fits_ranks_refl.md) to $`n'`$ and $`\kappa`$ shows that $`(n',n')`$ satisfies the rank-fit condition for $`\kappa`$. Hence the [Schur matrix expansion of a basis polynomial after row substitution](grh_sum_schur_smul_nabla_basis.md) applies to $`g`$ with identical row-set families $`(n',n')`$: for every $`i\in I_{n',\kappa}`$,

```math
\sum_{k\in I_{n',\kappa}} S_\kappa(g)_{ik}\,b_k^{R,n',\kappa}(y')\,\Delta_{n'}^{e^{\mathrm{sch}}(n',n',\kappa)}(y') = b_i^{R,n',\kappa}(gy').
```

By [vanishing of the Schur determinant exponent for identical index families](grh_schur_det_exp_self.md), the [Schur determinant exponent](../definitions/grh_schur_det_exp.md) $`e^{\mathrm{sch}}_\tau(n',n',\kappa)`$ vanishes for every $`\tau\in\Phi`$, so the [product of powers of block determinants](../definitions/grh_det_pow_2.md) $`\Delta_{n'}^{e^{\mathrm{sch}}(n',n',\kappa)}(y')`$ is a product of zeroth powers and equals $`1`$. Thus

```math
\sum_{k\in I_{n',\kappa}} S_\kappa(g)_{ik}\,b_k^{R,n',\kappa}(y') = b_i^{R,n',\kappa}(gy').
```

Likewise, because $`\Phi`$ and all $`n_\tau, n'_\tau`$ are finite and the hypotheses $`|n_\tau|\le |n'_\tau|`$ and $`\kappa_\tau(h)=0`$ for $`|n_\tau|< h<|n'_\tau|`$ hold, the [Schur matrix expansion of a basis polynomial after row substitution](grh_sum_schur_smul_nabla_basis.md) applies to $`z`$ and gives, for every $`k\in I_{n',\kappa}`$,

```math
\sum_{j\in I_{n,\kappa}} S_\kappa(z)_{kj}\,b_j^{R,n,\kappa}(y)\,\Delta_n^{e^{\mathrm{sch}}}(y) = b_k^{R,n',\kappa}(zy),
```

where $`e^{\mathrm{sch}}_\tau`$ is the Schur determinant exponent for $`(n,n',\kappa)`$. Applying the $`R`$-algebra homomorphism $`f\mapsto f(zy)`$ to the expansion for $`b_i^{R,n',\kappa}(gy')`$, substituting the expansion of each $`b_k^{R,n',\kappa}(zy)`$, and exchanging the finite sums over the finite index sets $`I_{n',\kappa}`$ and $`I_{n,\kappa}`$ yields, for every $`i\in I_{n',\kappa}`$,

```math
\begin{aligned}
b_i^{R,n',\kappa}\bigl((g_\tau z_\tau)_{\tau\in\Phi}y\bigr)
&=\bigl(b_i^{R,n',\kappa}(gy')\bigr)(zy) \\
&=\sum_{k\in I_{n',\kappa}} S_\kappa(g)_{ik}\,b_k^{R,n',\kappa}(zy) \\
&=\sum_{k\in I_{n',\kappa}} S_\kappa(g)_{ik}\sum_{j\in I_{n,\kappa}} S_\kappa(z)_{kj}\,b_j^{R,n,\kappa}(y)\,\Delta_n^{e^{\mathrm{sch}}}(y) \\
&=\sum_{j\in I_{n,\kappa}} \left(\sum_{k\in I_{n',\kappa}} S_\kappa(g)_{ik}\,S_\kappa(z)_{kj}\right) b_j^{R,n,\kappa}(y)\,\Delta_n^{e^{\mathrm{sch}}}(y) \\
&=\sum_{j\in I_{n,\kappa}} \bigl(S_\kappa(g)S_\kappa(z)\bigr)_{ij}\,b_j^{R,n,\kappa}(y)\,\Delta_n^{e^{\mathrm{sch}}}(y).
\end{aligned}
```

Applying the [identification of the Schur matrix from row expansions](grh_schur_eq_of_expansion.md) to the matrix $`S_\kappa(g)S_\kappa(z)`$ and the matrix family $`(g_\tau z_\tau)_{\tau\in\Phi}`$ concludes that $`S_\kappa\bigl((g_\tau z_\tau)_{\tau\in\Phi}\bigr)=S_\kappa(g)S_\kappa(z)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurMatrix.lean#L163-L164)

```lean
/-- If the sizes fit κ (`FitsRanks`), then S_κ(gz) = S_κ(g) S_κ(z) for square matrices g_τ of
size n'_τ and matrices z_τ of size n'_τ×n_τ over R. -/
@[simp ←] lemma schur_mul_left (g : ∀ τ, Matrix (n' τ) (n' τ) R) : (schur κ fun τ ↦ g τ * z τ) =
    schur κ g * schur κ z := schur_eq_of_expansion fun _ ↦ by simpa [h, -C_mul'] using sum_comm
```

---
type: definition
title: "Complex-conjugate pairs of order-zero cusp kernels"
status: draft
depends_on: [grh_is_cusp_kernel]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsConjKernelPair"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "385-385"
  statement_hash: "9e68a74a9faa"
  proof_hash: "942fe66503b7"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, which chooses for each infinite place $`w`$ a complex embedding of $`E`$ inducing $`w`$. Let $`n`$ be a finite index set and $`s:n\to\mathbb Z^\times=\{1,-1\}`$ a sign vector. Write $`G_\infty=\prod_{w\mid\infty}U(\mathrm{diag}s)`$ for the product over the infinite places of $`E`$ of the complex unitary group for the indicated diagonal Hermitian form. For $`x=(x_w)_w\in G_\infty`$, put $`N(x)=\prod_{w\mid\infty}\|x_w\|`$, where the norm is the $`\ell^2`$ operator norm of the underlying complex matrix. Integrability and integrals below use the measure $`\mu`$ fixed on $`G_\infty`$. The integral of a nonintegrable function is defined to be zero.

For a family $`k:\{\mathrm{false},\mathrm{true}\}\to(G_\infty\to\mathbb C)`$ indexed by the two truth values, we say that $`k`$ is a conjugate kernel pair if for each truth value $`d`$, the function $`e=k(d)`$ is an order-zero [cusp kernel](grh_is_cusp_kernel.md) and $`k(\neg d)(x)=\overline{k(d)(x)}`$ for every $`x\in G_\infty`$, where $`\neg d`$ is the negation of $`d`$.

An order-zero cusp kernel $`e:G_\infty\to\mathbb C`$ satisfies all of the following conditions.

- The function $`e`$ is continuous and integrable.
- For every $`g\in G_\infty`$, $`e(g^{-1})=\overline{e(g)}`$, and $`e(1)\ne 0`$.
- For every $`x,y\in G_\infty`$,

  $`\displaystyle \int_{G_\infty} e(z)e\bigl((zx)^{-1}y\bigr)\,d\mu(z)=\frac{e(x^{-1})}{e(1)}\,e(y).`$

- The function $`x\mapsto |e(x)|N(x)`$ is integrable.
- There exists a continuous, compactly supported function $`\alpha:G_\infty\to\mathbb C`$ such that for every $`y\in G_\infty`$,

  $`\displaystyle \int_{G_\infty}\alpha(x)e(x^{-1}y)\,d\mu(x)=e(y).`$

- There exists a real constant $`C`$ such that $`|e(x)|\le C`$ for every $`x\in G_\infty`$. This is the decay condition at order zero, where $`N(x)^0=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L385-L385)

```lean
/-- The two functions k(false), k(true) on G_∞ are complex conjugates of each other, and each
satisfies `IsCuspKernel` of order 0. -/
def IsConjKernelPair := ∀ d, IsCuspKernel 0 (k d) ∧ k (!d) = star (k d)
```

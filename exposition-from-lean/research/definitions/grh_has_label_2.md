---
type: definition
title: "Having a label at a split finite place"
status: draft
depends_on: [grh_right_regular]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HasLabel"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "147-149"
  statement_hash: "da312983ea02"
  proof_hash: "a8ac1f9885d4"
---

## Statement

Let $`E`$ be a CM number field, $`n`$ a finite index set, and $`M`$ an arbitrary set. Write $`G_f(E,n)`$ for the group of invertible matrices indexed by $`n`$ over the finite adeles of $`E`$ satisfying $`g^*g=I`$, where $`g^*`$ is the conjugate transpose. Fix a function $`f:G_f(E,n)\to(M\to\mathbb C)`$, a finite place $`w`$ of $`E`$ with $`\bar w\ne w`$, and a function $`\Xi:\mathrm{GL}_n(k_w)\to\mathbb C`$, where $`k_w`$ is the residue field of the ring of integers $`\mathcal O_w`$ of the completion $`E_w`$.

Let $`\mathrm{red}_w:\mathrm{GL}_n(\mathcal O_w)\to\mathrm{GL}_n(k_w)`$ be entrywise reduction, with $`\mathrm{GL}_n(\mathcal O_w)`$ viewed as a subgroup of $`\mathrm{GL}_n(E_w)`$. Reduction is surjective; for each $`x\in\mathrm{GL}_n(k_w)`$, let $`s(x)`$ be the lift given by a fixed section $`s`$ of $`\mathrm{red}_w`$, so that $`\mathrm{red}_w(s(x))=x`$. Write $`\iota_w:\mathrm{GL}_n(E_w)\to G_f(E,n)`$ for the split-place embedding, which sends $`a`$ to the unitary element with component $`a`$ at $`w`$ and identity components away from $`w`$ and $`\bar w`$. For $`h\in G_f(E,n)`$, let $`\rho_{\mathrm{reg}}`$ be the right regular representation, $`(\rho_{\mathrm{reg}}(h)f)(g)(m)=f(gh)(m)`$.

We say that $`f`$ has label $`\Xi`$ at $`w`$ if both of the following conditions hold:

- For every $`k\in\mathrm{GL}_n(\mathcal O_w)`$, if $`\mathrm{red}_w(k)=I`$, then $`\rho_{\mathrm{reg}}(\iota_w(k))f=f`$.
- The following inequality holds in the complex vector space of functions $`G_f(E,n)\to(M\to\mathbb C)`$, with pointwise addition and scalar multiplication.

```math
\sum_{x\in\mathrm{GL}_n(k_w)} \overline{\Xi(x)}\,\rho_{\mathrm{reg}}(\iota_w(s(x)))f\ne 0.
```

The sum is taken with the following convention: it sums the nonzero terms when their support is finite and equals zero when their support is infinite. The inequality means that the resulting function has a nonzero value at some $`g\in G_f(E,n)`$ and $`m\in M`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L147-L149)

```lean
/-- At the split place w, GL_n(O_w) translates f through GL_n(k_w), and the element Σ Ξ̄(x) x of
the group algebra does not kill f. -/
def HasLabel {w} (hw : _ ≠ w) (Ξ : _ → ℂ) :=
  (∀ k, reduceGL k = 1 → rightRegular ℂ _ _ (atSplit hw k.1) f = f) ∧ ∑ᶠ x,
  star (Ξ x) • rightRegular ℂ _ _ (atSplit hw (Function.surjInv reduceGL_surjective x).1) f ≠ 0
```

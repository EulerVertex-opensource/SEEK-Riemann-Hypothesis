---
type: definition
title: "Schur bounds for a family of Bessel functions indexed by words"
status: draft
depends_on: [grh_is_bessel_function, grh_shape_n, grh_schur_le, grh_bessel_u, grh_fi_level, grh_simple_root_sum, grh_embed_h, grh_bessel_quot_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HasSchurBound"
  module: "New.Filling.BesselSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BesselSystem.lean"
  lines: "59-62"
  statement_hash: "2ab9972237ef"
  proof_hash: "c417c92940ae"
uses_definitions: []
---

## Statement

Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`n=\varrho+1`$, the [number of frame vectors](grh_shape_n.md), and let $`J=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$ be the full basis index set. Let $`G_1`$ be the complex unitary group for the Hermitian form with $`\varrho`$ hyperbolic pairs, the identity on the summand indexed by $`\kappa`$, and Gram entry $`-1`$ at $`z`$. For a finite index set $`I`$, write $`E=\mathbb C^I`$ with its Euclidean norm. Let $`H=U(1_\kappa)`$ be the unitary group for the identity Gram matrix on $`\mathbb C^\kappa`$, and let $`\rho\colon H\to U(E)`$ be a monoid homomorphism. Take a function $`W\colon G_1\to E`$, a real number $`B`$, and $`D\in[0,\infty]`$.

We say that $`W`$ has Schur bounds with constants $`B`$ and $`D`$ for $`\rho`$ if there exists a family of continuous maps $`V_w\colon G_1\to E`$, indexed by all finite words $`w`$ in the letters $`(a,b)\in J\times J`$, such that $`W=V_{\varnothing}`$ for the empty word and, for every word $`w`$, all three conditions below hold.

1. The map $`V_w`$ is a [Bessel function](grh_is_bessel_function.md) for $`\rho`$: it is strongly measurable and there is a real constant $`C`$ such that $`\|V_w(g)\|\le C`$ for every $`g\in G_1`$. Let $`\mathsf U`$ be the [Bessel unipotent subgroup](grh_bessel_u.md), consisting of elements of $`G_1`$ that are block upper unitriangular for the [levels](grh_fi_level.md) $`\mathrm{lev}`$. Let $`\sigma_{T_1}(u)`$ be the [sum of the entries immediately above the diagonal](grh_simple_root_sum.md) in the block on the ordered frame $`(e_1,\ldots,e_{\varrho},z)`$, where $`T_1=\mathrm{diag}(I_\kappa,-1)`$ is the middle Gram matrix. For every $`u\in\mathsf U`$ and $`g\in G_1`$,

   $`\displaystyle V_w(ug)=\exp\!\bigl(\sigma_{T_1}(u)-\overline{\sigma_{T_1}(u)}\bigr)V_w(g).`$

   For every $`h\in H`$ and $`g\in G_1`$, one has $`V_w(\iota_{\mathfrak s,1}(h)g)=\rho(h)V_w(g)`$, where the [embedding](grh_embed_h.md) $`\iota_{\mathfrak s,1}(h)`$ acts by $`h`$ on the summand indexed by $`\kappa`$ and fixes the other basis vectors.

2. For every curve $`\gamma\colon\mathbb R\to G_1`$, every matrix $`X\in\mathbb C^{J\times J}`$, and every $`t\in\mathbb R`$, suppose the underlying matrix curve $`\widetilde\gamma`$ has derivative $`\widetilde\gamma(t)X`$ at $`t`$. Then $`V_w\circ\gamma`$ has derivative at $`t`$ equal to

   $`\displaystyle \sum_{a\in J}\sum_{b\in J}X_{ab}\,V_{(a,b)w}(\gamma(t)),`$

   where $`(a,b)w`$ is the word obtained by prepending the letter $`(a,b)`$ to $`w`$.

3. If $`|w|\le 2n^2`$, then $`V_w`$ satisfies the [Schur bound](grh_schur_le.md) with constant $`\max(B^{2|w|},0)\,D`$: for every Haar-integrable function $`\phi\colon G_1\to\mathbb C`$,

   $`\displaystyle \int_{G_1}\left\|\int_{G_1}\phi(y)V_w(gy)\,d\mu(y)\right\|_{\mathrm e}^{2}\,d\dot g_{\mathfrak s}(g) \le \bigl(\max(B^{2|w|},0)\,D\bigr) \int_{G_1}\|\phi(y)\|_{\mathrm e}^{2}\,d\mu(y).`$

   Here $`\mu`$ is the default Haar measure on $`G_1`$, and $`d\dot g_{\mathfrak s}`$ is the [Bessel quotient measure](grh_bessel_quot_measure.md), the measure on $`G_1`$ obtained by weighting $`\mu`$ with the chosen cutoff for Haar measure on $`\mathsf U`$ to compute integrals over $`\mathsf U\backslash G_1`$. The inner integral is a Bochner integral. The outer integral and the integral on the right are nonnegative extended-real integrals, with $`\|\cdot\|_{\mathrm e}`$ the norm viewed in $`[0,\infty]`$. The factor $`\max(B^{2|w|},0)`$ is viewed in $`[0,\infty]`$. Products in the bound use extended nonnegative real arithmetic, with $`0\cdot\infty=\infty\cdot0=0`$. The factor $`\max(B^{2|w|},0)`$ is $`1`$ for the empty word, including when $`B=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BesselSystem.lean#L59-L62)

```lean
/-- Bessel functions W_w, w words, with W_{(a,b)w} the right derivative of W_w along E_{ab}, and
‖∫ φ(y)W_w(·y) dy‖₂² ≤ B^{2|w|}D∫|φ|² on 𝖴∖G₁ for |w| ≤ 2(ϱ+1)², φ integrable. -/
def HasSchurBound rep B D := ∃ V : _ → C(_, _), W = V [] ∧ ∀ w, IsBesselFunction rep (V w) ∧
  (∀ (γ : ℝ →
  𝔰.G₁) X t, HasDerivAt (γ · |>.1.1) (γ t * X) t → HasDerivAt (V w ∘ γ) (∑ a, ∑ b, X a b • V ((a, b)
  :: w) (γ t)) t) ∧ (w.length ≤ 2 * 𝔰.n ^ 2 → SchurLe (V w) (.ofReal (B ^ (2 * w.length)) * D))
```

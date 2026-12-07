---
type: lemma
title: "The zeroth Frobenius translate of the Kisin submodule"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frob_kisin_ainf, grh_kisin_ainf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.frobKisinAinf_zero"
  module: "Lib.PadicHodge.WachGamma.Letters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/Letters.lean"
  lines: "84-84"
  statement_hash: "5d98fa3fadce"
  proof_hash: "adfb5190459a"
---

## Statement

Let $`p`$ be a prime and let $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ be a group homomorphism with open image. Fix a Kummer chart $`k`$ for this data, with subgroup $`\Gamma'`$, a coefficient object $`O`$ for $`k`$, and a jump lattice $`L`$ over $`O`$. Write $`T`$ for the underlying lattice of $`L`$ and $`\rho_L`$ for the $`O`$-linear action of $`\Gamma`$ on $`T`$. Set $`X=W(C^\flat)\otimes_{\mathbb Z_p}T`$, where $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$ and $`A_{\inf}=W(\mathcal O^\flat)`$. The $`A_{\inf}`$-module structure on $`X`$ comes from the left tensor factor.

Let $`\mathfrak M_{\inf}=\mathfrak M_{\inf}(L)\subseteq X`$ [↗](../definitions/grh_kisin_ainf.md) be the Kisin submodule. Explicitly, $`x\in\mathfrak M_{\inf}`$ when both of the following hold. Some $`r\in\mathbb N`$ satisfies $`\tau^r x\in\mathrm{span}_{A_{\inf}}\{1\otimes t:t\in T\}`$, where $`\tau=[\varepsilon^{1/p}]-1`$. For every $`n\in\mathbb N`$ and every $`A_{\inf}`$-linear map $`\mu\colon X\to B_{\mathrm{dR}}`$ satisfying $`\mu(1\otimes\rho_L(g)t)=j(g)\cdot\mu(1\otimes t)`$ for all $`t\in T`$ and $`g\in\Gamma'`$, one has $`\mu(\varphi^{n+1}\cdot x)\in\mathrm{Fil}^0 B_{\mathrm{dR}}=B_{\mathrm{dR}}^+`$ inside $`B_{\mathrm{dR}}`$. Here $`\varphi=(\varphi^1,1_\Gamma)`$ in $`\varphi^{\mathbb Z}\times\Gamma`$ acts by Frobenius on the left tensor factor. For $`\ell\in\mathbb N`$, let $`\varphi^\ell(\mathfrak M_{\inf})`$ [↗](../definitions/grh_frob_kisin_ainf.md) be the inverse image of $`\mathfrak M_{\inf}`$ under $`x\mapsto(\varphi^\ell)^{-1}\cdot x`$. Then, as $`A_{\inf}`$-submodules of $`X`$,

```math
\varphi^0(\mathfrak M_{\inf})=\mathfrak M_{\inf}.
```

## Proof

Since $`(\varphi^0)^{-1}`$ is the identity of $`\varphi^{\mathbb Z}\times\Gamma`$, it acts trivially on $`X`$, so the inverse image of $`\mathfrak M_{\inf}`$ is $`\mathfrak M_{\inf}`$ itself.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/Letters.lean#L84-L84)

```lean
lemma frobKisinAinf_zero : L.frobKisinAinf 0 = kisinAinf := Submodule.ext (by simp [frobKisinAinf])
```

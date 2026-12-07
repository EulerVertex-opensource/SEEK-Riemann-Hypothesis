---
type: lemma
title: "Algebraic-form coefficients commute with finite adelic right translation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_alg_form_coeff, grh_weyl_index, grh_weight_rep, grh_conj_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.algFormCoeff_algFormRep"
  module: "Lib.Adelic.CuspForms.AlgebraicForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/AlgebraicForms.lean"
  lines: "21-22"
  statement_hash: "868d95c8d122"
  proof_hash: "14bc027be204"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, let $`n`$ be a finite index set, and write $`P`$ for the set of infinite places of $`E`$. Fix maps $`\kappa\colon P\to(\mathbb N\to\mathbb N)`$ and $`e\colon P\to\mathbb Z`$, and a sign vector $`s\colon n\to\mathbb Z^\times`$. Set $`W=\mathbb C^{I_{n,\kappa}}`$, where the [Weyl index set](../definitions/grh_weyl_index.md) $`I_{n,\kappa}`$ indexes families of chosen standard tableaux, one at each place. Let $`G_f`$ be the group of invertible $`n`$-by-$`n`$ matrices $`x`$ over the finite adeles of $`E`$ satisfying $`x^*x=I`$. Let $`G_\infty`$ be the product, over $`P`$, of the complex unitary groups for $`\mathrm{diag}(s)`$, and set $`G=G_\infty\times G_f`$.

Let $`\phi`$ be an algebraic form of weight $`(\kappa,e)`$ on the standard definite unitary space $`I_n`$. Thus $`\phi\colon G_f\to W`$ has open right stabilizer and satisfies $`\phi(\iota_f(\gamma)x)=\rho(\gamma)\phi(x)`$ for every $`\gamma\in U(I_n)(E)`$ and $`x\in G_f`$, where $`\iota_f`$ is the standard finite embedding and $`\rho=\rho^{I_n}_{\kappa,e}`$ is the [weight representation](../definitions/grh_weight_rep.md) of $`I_n`$. For every complex-linear functional $`L\colon W\to\mathbb C`$, write $`F^L_\phi`$ for the [coefficient](../definitions/grh_alg_form_coeff.md) of $`\phi`$ along $`L`$ (for the sign vector $`s`$), and write $`R_{\kappa,e}`$ for right translation on algebraic forms. For every such $`L`$, every $`a\in G_f`$, and every $`g\in G`$, one has
```math
F^L_{R_{\kappa,e}(a)\phi}(g)
=
F^L_\phi\bigl(g(1,a)\bigr).
```

## Proof

Define $`\phi_a\colon G_f\to W`$ by $`\phi_a(x)=\phi(xa)`$. We first verify that $`\phi_a`$ is an algebraic form of weight $`(\kappa,e)`$, so that $`R_{\kappa,e}(a)\phi=\phi_a`$ lies in the domain of $`F^L`$. For every $`\gamma\in U(I_n)(E)`$ and $`x\in G_f`$, associativity in $`G_f`$ and the left equivariance of $`\phi`$ at $`xa`$ give
```math
\phi_a\bigl(\iota_f(\gamma)x\bigr)=\phi\bigl(\iota_f(\gamma)(xa)\bigr)=\rho(\gamma)\phi(xa)=\rho(\gamma)\phi_a(x).
```
Write $`\mathrm{Stab}_R(f)=\{k\in G_f\mid \forall x\in G_f,\ f(xk)=f(x)\}`$ for the right stabilizer of a function $`f\colon G_f\to W`$. Setting $`y=xa`$ (so that $`x=ya^{-1}`$ ranges over $`G_f`$ as $`y`$ does), we have $`\phi_a(xk)=\phi_a(x)`$ for all $`x\in G_f`$ if and only if $`\phi(y(a^{-1}ka))=\phi(y)`$ for all $`y\in G_f`$, that is, $`a^{-1}ka\in\mathrm{Stab}_R(\phi)`$. Hence
```math
\mathrm{Stab}_R(\phi_a)=\{k\in G_f\mid a^{-1}ka\in\mathrm{Stab}_R(\phi)\}=a\mathrm{Stab}_R(\phi)a^{-1}.
```
In the topological group $`G_f`$, conjugation $`k\mapsto a^{-1}ka`$ is continuous (with inverse $`h\mapsto aha^{-1}`$), so $`\mathrm{Stab}_R(\phi_a)`$ is the preimage of the open set $`\mathrm{Stab}_R(\phi)`$ under a continuous map and is therefore open in $`G_f`$.

Now write $`g=(g_\infty,g_f)\in G_\infty\times G_f`$. Since multiplication in $`G=G_\infty\times G_f`$ is componentwise, we have $`g(1,a)=(g_\infty,g_fa)`$. Applying the definition of the [coefficient map](../definitions/grh_alg_form_coeff.md), where $`\overline\rho_{\kappa,e}`$ denotes the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md), gives
```math
F^L_{R_{\kappa,e}(a)\phi}(g)=L\bigl(\overline\rho_{\kappa,e}(g_\infty^{-1})\phi_a(g_f)\bigr)=L\bigl(\overline\rho_{\kappa,e}(g_\infty^{-1})\phi(g_fa)\bigr)=F^L_\phi(g_\infty,g_fa)=F^L_\phi\bigl(g(1,a)\bigr).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/AlgebraicForms.lean#L21-L22)

```lean
lemma algFormCoeff_algFormRep L a g : algFormCoeff s L (algFormRep κ e a φ) g =
  algFormCoeff s L φ (g * (1, a)) := by aesop
```

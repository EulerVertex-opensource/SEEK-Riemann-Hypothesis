---
type: lemma
title: "Uniform bound for scaled powers of the height on compact translates"
status: draft
source:
  kind: note
depends_on: [grh_exists_height_le_mul, grh_first_minimum_pos]
uses_definitions: [grh_space_gamma, grh_space_height, grh_space_2, grh_rat_embed]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_mul_height_pow_le"
  module: "Lib.Adelic.CuspForms.Definite"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/Definite.lean"
  lines: "41-43"
  statement_hash: "8c1f5b8004ba"
  proof_hash: "48e2ddb6568f"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`n`$ be a finite index set, and let $`s\colon n\to\mathbb Z^\times`$ be a sign vector. Write $`G(E,s)`$ for the adelic unitary group with form $`\mathrm{diag}(s)`$ at each infinite place and identity form on the finite adeles. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ with index set $`n`$ and signs $`s`$. Its data are a matrix $`J`$ over $`E`$ and a point $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^*J_{\mathbb A_E}x`$ equals those standard forms, where $`J_{\mathbb A_E}`$ is obtained by applying the diagonal adelic embedding to each entry. Write $`\Gamma_V=x^{-1}U(J)(E)x\subseteq G(E,s)`$ for the embedded rational unitary group. For $`g\in G(E,s)`$, let $`\mathrm{ht}_V(g)=\lambda_{V\cdot g}^{-1}`$ be the [height](../definitions/grh_space_height.md), the reciprocal of the first minimum for the moved space $`V\cdot g=(J,xg)`$, with the first minimum capped at $`1`$.

Let $`B\in\mathbb N`$ and let $`K\subseteq G(E,s)`$ be compact. For every $`C\in\mathbb R`$ there exists $`D\in\mathbb R`$ such that, for every $`g\in G(E,s)`$ and every $`\gamma\in\Gamma_V`$ with $`\gamma g\in K`$,
```math
C\,\mathrm{ht}_V(g)^B\le D.
```

## Proof

Since $`V`$ is a space over $`(E,n,s)`$ and $`K\subseteq G(E,s)`$ is compact, the [uniform height comparison on a compact subset](grh_exists_height_le_mul.md) applies and gives $`A\ge 1`$ such that $`\mathrm{ht}_V(k_0)\le A\mathrm{ht}_V(g_0)`$ whenever $`g_0^{-1}(x^{-1}\gamma_0 x)k_0\in K`$ with $`\gamma_0\in U(J)(E)`$ and $`g_0,k_0\in G(E,s)`$. Given $`g\in G(E,s)`$ and $`\gamma\in\Gamma_V`$ with $`\gamma g\in K`$, by definition of [the embedded rational unitary group](../definitions/grh_space_gamma.md) as the image of the [rational unitary homomorphism](../definitions/grh_rat_embed.md), we may write $`\gamma=x^{-1}\gamma_0 x`$ for some $`\gamma_0\in U(J)(E)`$. Specializing the comparison at $`g_0=1`$ and $`k_0=g`$ gives $`1^{-1}(x^{-1}\gamma_0 x)g=\gamma g\in K`$, and hence $`\mathrm{ht}_V(g)\le A\mathrm{ht}_V(1)`$. Moreover, applying [positivity of the first minimum](grh_first_minimum_pos.md) to the moved space $`V\cdot g=(J,xg)`$ yields $`\lambda_{V\cdot g}>0`$, so $`\mathrm{ht}_V(g)=\lambda_{V\cdot g}^{-1}>0`$. Using $`C\le |C|`$ together with $`0<\mathrm{ht}_V(g)\le A\mathrm{ht}_V(1)`$ and raising to the power $`B\in\mathbb N`$, we obtain $`C\,\mathrm{ht}_V(g)^B\le |C|\,\mathrm{ht}_V(g)^B\le |C|\bigl(A\mathrm{ht}_V(1)\bigr)^B`$, so $`D=|C|\bigl(A\mathrm{ht}_V(1)\bigr)^B`$ works.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/Definite.lean#L41-L43)

```lean
lemma exists_mul_height_pow_le (h : IsCompact K) C : ∃ D, ∀ᵉ (g) (γ ∈ V.Γ), γ * g ∈ K →
  C * V.height g ^ B ≤ D :=
  ⟨_, fun _ _ ⟨γ, _⟩ ↦ by grw [le_abs_self C, (exists_height_le_mul h).choose_spec.2 γ 1] <;> aesop⟩
```

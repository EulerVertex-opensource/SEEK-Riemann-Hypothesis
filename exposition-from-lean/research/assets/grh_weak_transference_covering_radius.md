---
type: lemma
title: "Weak transference bound for the covering radius"
status: draft
source:
  kind: note
depends_on: [lib_banaszczyk_transference]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "weak_transference_covering_radius"
  module: "Lib.Adelic.QuotientMeasure.Unimodular"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/QuotientMeasure/Unimodular.lean"
  lines: "135-145"
  statement_hash: "1061930e5d3b"
  proof_hash: "0ff4aaae4224"
---

## Statement

Let $`E`$ be a finite-dimensional real inner product space, let $`m=\dim_{\mathbb R}E`$, and let $`\Lambda\subseteq E`$ be a $`\mathbb Z`$-submodule. Define its dual by $`\Lambda^*=\{y\in E: \langle y,z\rangle\in\mathbb Z\text{ for every }z\in\Lambda\}`$. Suppose $`\rho\in\mathbb R`$ satisfies $`\rho>0`$ and every nonzero $`y\in\Lambda^*`$ satisfies $`\rho\le\|y\|`$. Then for every $`u\in E`$ there exists $`x\in\Lambda`$ such that

```math
\|u-x\|\le\frac{m^2}{\rho}.
```

## Proof

The cited [transference bound](../library/banaszczyk_transference_theorems/assets/lib_banaszczyk_transference.md) concerns a full-rank lattice and gives the sharper constant $`m/2`$. Here $`\Lambda`$ is an arbitrary $`\mathbb Z`$-submodule, so we first reduce to a lattice in a subspace, and then use the slack in the constant $`m^2`$ to pass from the closure of $`\Lambda`$ back to $`\Lambda`$. If $`m=0`$, then $`E=0`$ and $`x=0`$ works, so assume $`m\ge1`$.

**$`\Lambda`$ spans $`E`$.** Otherwise there is $`y\ne0`$ orthogonal to $`\Lambda`$. Then $`ty\in\Lambda^*`$ for every real $`t>0`$, and $`\|ty\|<\rho`$ for small $`t`$, contradicting the hypothesis.

**Structure of the closure.** The closure $`\overline\Lambda`$ is a closed subgroup of $`E`$. By the structure theorem for closed subgroups of a finite-dimensional real vector space, $`\overline\Lambda=V\oplus L`$, where $`V`$ is a linear subspace and $`L`$ is a discrete subgroup of $`W=V^\perp`$. Since $`\overline\Lambda`$ spans $`E`$, $`L`$ spans $`W`$, so $`L`$ is a lattice of full rank in $`W`$. Put $`k=\dim W\le m`$. Since the pairing is continuous and $`\mathbb Z`$ is closed, $`\Lambda^*=\overline\Lambda^{\,*}`$. If $`y\in\overline\Lambda^{\,*}`$, then $`\langle y,V\rangle\subseteq\mathbb Z`$ forces $`y\perp V`$, so $`y\in W`$ and $`y`$ lies in the dual lattice $`L^*`$ of $`L`$ in $`W`$. Conversely, $`L^*\subseteq\overline\Lambda^{\,*}`$. Hence $`\Lambda^*=L^*`$, and every nonzero $`y\in L^*`$ has $`\|y\|\ge\rho`$.

**A nearby point of $`\overline\Lambda`$.** Write $`u=v+w`$ with $`v\in V`$ and $`w\in W`$. If $`k=0`$, put $`z=u\in\overline\Lambda`$. If $`k\ge1`$, then, identifying $`W`$ isometrically with $`\mathbb R^k`$, the cited result gives covering radius $`\mu(L)\le k/(2\lambda_1(L^*))\le k/(2\rho)`$. So there is $`\ell\in L`$ with $`\|w-\ell\|\le k/(2\rho)`$; put $`z=v+\ell\in\overline\Lambda`$. In both cases $`\|u-z\|\le m/(2\rho)`$.

**A nearby point of $`\Lambda`$.** Since $`m\ge1`$, we have $`m/(2\rho)< m^2/\rho`$. As $`z\in\overline\Lambda`$, there is $`x\in\Lambda`$ with $`\|z-x\|\le m^2/\rho-m/(2\rho)`$. Then $`\|u-x\|\le m^2/\rho`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/QuotientMeasure/Unimodular.lean#L135-L145)

```lean
/-- Weak transference for the covering radius. Let Λ be a subgroup of a Euclidean space of
dimension m whose dual has no nonzero vector shorter than ρ > 0. Then every vector u is
within m² / ρ of Λ.

Known result: Transference theorem: covering radius of a lattice against the first minimum of its
dual. -/
lemma weak_transference_covering_radius (hρ : 0 < ρ) (h : ∀ y ∈ dualSubmodule (innerₗ E) Λ, y ≠ 0 →
  ρ ≤ ‖y‖) u : ∃ x ∈ Λ, ‖u - x‖ ≤ finrank ℝ E ^ 2 / ρ := by
  induction' c : finrank ℝ E with n ih generalizing E
  simp_all [finrank_zero_iff_forall_zero]
  choose b _ o e using weak_transference Λ hρ h (by lia)
  choose x _ g using by simpa [starProjection_singleton, sub_sub_sub_comm u, ← sub_smul]
    using (ih (Λ.map (.restrictScalars ℤ (ℝ ∙ b)ᗮ.orthogonalProjectionOnto.1)) (fun y o ↦ h y
    (fun z a ↦ by simpa using o _ ⟨z, a, rfl⟩) ∘ by simp)
    (orthogonalProjectionOnto _ u) (finrank_orthogonal_span_singleton (_i := ⟨c⟩) o))
  exact ⟨x + (round _ : ℝ) • b, .symm ⟨by grw [← sub_sub, norm_sub_le_norm_sub_add_norm_sub,
   g, ← sub_smul, norm_smul, (abs_sub_round _ : ‖_‖ ≤ _), e, c]; field; grind, mod_cast by bound⟩⟩
```

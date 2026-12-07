---
type: definition
title: "Attachment of an ℓ-adic representation to a family of polynomials"
status: draft
depends_on: [grh_most_frobenii, grh_is_trace_nondeg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Attached"
  module: "Lib.GaloisRep.Main.AttachedDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/AttachedDefs.lean"
  lines: "16-18"
  statement_hash: "d95704250246"
  proof_hash: "8eabfa500c99"
---

## Statement

Let $`\ell`$ be a prime, let $`K=\overline{\mathbb Q}_{\ell}`$ be the algebraic closure of $`\mathbb Q_\ell`$ with its $`\ell`$-adic norm, and fix a ring isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}K`$. Let $`E`$ be a number field with a chosen embedding into the fixed algebraic closure $`\Omega=\overline{\mathbb Q}`$, and give $`G=\mathrm{Gal}(\Omega/E)`$ the Krull topology. For each finite place $`w`$ of $`E`$, fix a polynomial $`P_w\in\mathbb C[X]`$. Let $`n`$ be a finite index set, let $`H`$ be a group equipped with a topology, and let $`\rho\colon H\to\mathrm{GL}_n(K)`$ be a group homomorphism, where the matrices have rows and columns indexed by $`n`$. Let $`j\colon H\to G`$ be a function. When the domain is $`G`$, the default for $`j`$ is the identity map.

We say that $`\rho`$ is attached to the family $`P=(P_w)_w`$ via $`j`$, and write $`\mathrm{Attached}_{\ell,\iota_\ell}(P,\rho,j)`$, exactly when all four conditions hold.

1. The representation $`\rho`$ is continuous for the matrix topology on $`\mathrm{GL}_n(K)`$.
2. The trace form is [nondegenerate](grh_is_trace_nondeg.md) on $`S=\mathrm{span}_K\{\rho(h)\mid h\in H\}`$, the linear span of the underlying matrices. Explicitly, if $`M\in S`$ satisfies $`\mathrm{tr}(M\rho(h))=0`$ for every $`h\in H`$, then $`M=0`$.
3. The function $`j`$ is open, meaning that $`j(U)`$ is open in $`G`$ for every open subset $`U`$ of $`H`$.
4. For every real $`\eta>0`$ and every nonempty open subset $`V`$ of $`G`$, there is a nonempty open subset $`O\subseteq V`$ with the following property. For all but finitely many finite places $`w`$ of $`E`$, for every Frobenius datum $`(w,A,s)`$ with $`s\in O`$, for every $`x\in H`$ with $`j(x)=s`$, and for every $`i\in\mathbb N`$ (including $`0`$),

```math
\left\|[X^i]\left(\det(XI-\rho(x))-\iota_{\ell,*}P_w\right)\right\|_\ell\leq\eta.
```

Here $`\iota_{\ell,*}P_w`$ is obtained by applying $`\iota_\ell`$ to every coefficient, and $`[X^i]`$ takes the coefficient of $`X^i`$, with absent coefficients equal to zero. In a Frobenius datum $`(w,A,s)`$, the absolute norm $`q_w=|\mathcal O_E/w|`$ is prime, $`A`$ is a valuation subring of $`\Omega`$ whose maximal ideal $`\mathfrak m_A`$ contracts to $`w`$ in $`\mathcal O_E`$, and $`s\in G`$ is geometric Frobenius at $`A`$. This means that $`s^{-1}`$ stabilizes $`A`$ and satisfies $`s^{-1}(a)\equiv a^{q_w}\pmod{\mathfrak m_A}`$ for every $`a\in A`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/AttachedDefs.lean#L16-L18)

```lean
/-- ρ is continuous and semisimple, j is open, and for each η > 0, most Frobenii s at w have
det(X − ρ(x)) coefficientwise within η of ιP_w whenever j(x) = s. -/
def Attached {H} [Group H] [TopologicalSpace H] (ρ : H →* GL n (PadicAlgCl ℓ)) (j : H → Gal(Ω/E) :=
    by exact id) := Continuous ρ ∧ IsTraceNondeg ρ ∧ IsOpenMap j ∧ ∀ η > 0, ∀ᶠ y in mostFrobenii E,
  ∀ x, j x = y.frob → ∀ i, ‖((ρ x).1.charpoly - .map ιℓ.toRingHom (P y.w)).coeff i‖ ≤ η
```

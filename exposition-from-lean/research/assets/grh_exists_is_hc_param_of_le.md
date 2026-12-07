---
type: lemma
title: "Existence of Harish–Chandra parameters with a prescribed tail under an upper bound on the shift"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_to_hc_param, grh_is_hc_param_2, grh_diagram_weight, grh_hc_parameter]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_isHCParam_of_le"
  module: "New.Rows.MemberKernels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/MemberKernels.lean"
  lines: "98-107"
  statement_hash: "10fc1717208b"
  proof_hash: "d9f01566ee15"
---

## Statement

Let $`\Phi`$ and $`n`$ be finite sets, put $`N=|n|`$, and fix $`s:n\to\mathbb Z^\times`$, $`\kappa:\Phi\times\mathbb N\to\mathbb N`$, $`e:\Phi\to\mathbb Z`$, $`c\in\mathbb R`$, and $`l:\Phi\times n\to\mathbb Z`$. Assume that for every $`w\in\Phi`$, the map $`i\mapsto l(w,i)`$ is injective, $`l(w,i)+N-1`$ is even for every $`i\in n`$, and for every $`i,j\in n`$ with $`s(i)\ne s(j)`$ one has $`2c\le |l(w,i)-l(w,j)|`$, with the absolute value viewed as a real number. Assume also that for every $`w\in\Phi`$ and $`i\in n`$,

```math
e(w)\le \left\lfloor\frac{l(w,i)}2\right\rfloor+\left\lfloor\frac N2\right\rfloor.
```

Then there exists $`f:\Phi\times\mathbb N\to\mathbb N`$ such that for every $`w\in\Phi`$, the map $`i\mapsto l(w,i)`$ is injective and for every $`i\in n`$ there exists $`p\in\mathbb N`$ with $`p< N`$ such that

```math
l(w,i)=2\left(e(w)+f(w,N)+\sum_{p< h< N}f(w,h)\right)+N-1-2p.
```

Moreover, $`f(w,k)=\kappa(w,k)`$ for every $`w\in\Phi`$ and every $`k\in\mathbb N`$ with $`k>N`$. The parameter formula is evaluated in $`\mathbb Z`$, with each natural number interpreted as an integer.

## Proof

Evaluating the [diagram weight](../definitions/grh_diagram_weight.md) at $`(w,p)`$ leaves precisely the terms indexed by $`\tau=w`$ and $`p< h< N`$. Indeed, a singleton at $`(\tau,i)`$ contributes at $`(w,p)`$ exactly when $`(\tau,i)=(w,p)`$, and the inner sum includes $`i=p`$ exactly when $`p< h`$. Thus the [integer Harish–Chandra parameter](../definitions/grh_hc_parameter.md) at the shift $`e(w)+f(w,N)`$ is the displayed parameter formula, and the condition that $`l`$ be [twice the Harish–Chandra parameter](../definitions/grh_is_hc_param_2.md) requires that formula for some $`p< N`$ at each entry, together with injectivity.

If $`N=0`$, set $`f(w,0)=0`$ and $`f(w,k)=\kappa(w,k)`$ for $`k>0`$. Each map from the empty set $`n`$ is injective, and the entrywise condition is vacuous. Suppose now that $`N>0`$. For each $`w`$, list the elements of $`n`$ as $`i_{w,0},\ldots,i_{w,N-1}`$ in strictly decreasing order of $`l(w,i)`$. This list exists by finiteness and injectivity. Write

```math
y_{w,p}=\left\lfloor\frac{l(w,i_{w,p})}{2}\right\rfloor,
\qquad g_w=e(w)-\left\lfloor\frac N2\right\rfloor.
```

Let $`r\in\{0,1\}`$ be the remainder of $`N-1`$ modulo $`2`$. The parity hypothesis gives $`l(w,i_{w,p})=2y_{w,p}+r`$ for every $`w,p`$. Since the remainder is common to all entries, the $`y_{w,p}`$ decrease strictly, so $`y_{w,k-1}-y_{w,k}-1\ge0`$ for $`1\le k< N`$. The upper bound on $`e(w)`$ gives $`y_{w,N-1}-g_w\ge0`$.

Define $`f(w,0)=0`$, $`f(w,k)=y_{w,k-1}-y_{w,k}-1`$ for $`1\le k< N`$, $`f(w,N)=y_{w,N-1}-g_w`$, and $`f(w,k)=\kappa(w,k)`$ for $`k>N`$. The nonnegativity just proved makes these natural-number values. For every $`p< N`$, telescoping gives

```math
\begin{aligned}
f(w,N)+\sum_{p< h< N} f(w,h)
&=y_{w,N-1}-g_w+\sum_{h=p+1}^{N-1}(y_{w,h-1}-y_{w,h}-1)\\
&=y_{w,p}-g_w-(N-1-p).
\end{aligned}
```

This also holds at $`p=N-1`$, when the sum is empty. Substituting into the parameter formula yields

```math
2\left(e(w)+f(w,N)+\sum_{p< h< N} f(w,h)\right)+N-1-2p
=2y_{w,p}+2\left\lfloor\frac N2\right\rfloor-N+1.
```

The last three terms after $`2y_{w,p}`$ sum to $`r`$: they give $`1`$ for even $`N`$ and $`0`$ for odd $`N`$. Hence the formula equals $`l(w,i_{w,p})`$. Every entry occurs in the list, so its position supplies the required $`p`$. Injectivity comes from the hypothesis, and the definition of $`f`$ gives the prescribed tail.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/MemberKernels.lean#L98-L107)

```lean
lemma exists_isHCParam_of_le {Φ n : Type} [Fintype Φ] [Fintype n] {s : n → ℤˣ} (κ : Φ → ℕ → ℕ) {e :
  Φ → ℤ} {c : ℝ} {l : Φ → n → ℤ} (hc : ∀ w, (toHCParam s (l w)).HasGap c) (hg : ∀ w i, e w ≤
  l w i / 2 + card n /
  2) : ∃ f, IsHCParam f (fun w ↦ e w + f w (card n)) l ∧ ∀ᵉ (w) (k > card n), f w k = κ w k := by
  choose! f _ p _ using fun w ↦ (induction_on_min_value (l w) · (by aesop) fun a S _ _ ih g f
    _ ↦ (ih (l w a / 2 + 1) (Function.update f (#S + 1) (l w a / 2 - g).toNat) (by grind)).imp
    (by simp; grind [Ioc_self, sum_Ioc_succ_top]) : ∀ S g f, (∀ i ∈ S, g ≤ l .. / 2) → ∃ κ,
    (∀ k > #S, κ k = f k) ∧ ∀ i ∈ S, ∃ p < #S, l .. / 2 + p + 1 = g +
    ↑(#S + (Ioc p #S).sum κ)) univ (e w - card n / 2) (κ w) (by grind)
  use f, fun w ↦ ⟨?_, (⟨p w ·, ?_⟩)⟩ <;> grind [Ioo_insert_right]
```

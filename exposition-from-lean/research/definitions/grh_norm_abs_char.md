---
type: definition
title: "Normalized Absolute Value Character"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "normAbsChar"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "254-255"
  statement_hash: "d0949d5c6c1b"
  proof_hash: "5d38d43ca6f7"
---

## Statement

Let $`F`$ be a field with a valuation $`v`$ taking values in $`\mathbb Z^{\mathrm{mult}}\cup\{0\}`$, the multiplicative copy of $`\mathbb Z`$ with zero adjoined, and assume that its valuation ring $`\mathcal O_F`$ is compact. Let $`\kappa_F`$ be the residue field of $`\mathcal O_F`$ and set $`q=\#\kappa_F`$, its cardinality, with the convention $`q=0`$ if $`\kappa_F`$ is infinite. In this setting the complex image of $`q`$ is nonzero, so it defines a unit $`q_{\mathbb C}\in\mathbb C^\times`$.

We write $`\lvert\cdot\rvert_F\colon F^\times\to\mathbb C^\times`$ for the normalized absolute value character, the monoid homomorphism defined for each $`x\in F^\times`$ by

```math
\lvert x\rvert_F=q_{\mathbb C}^{\log(v(x))}.
```

Here $`v(x)`$ is evaluated on the underlying field element, and $`\log(v(x))`$ is the integer corresponding to the nonzero value $`v(x)`$ under the multiplicative encoding of $`\mathbb Z`$. Thus the exponent is $`-\mathrm{ord}_v(x)`$ when $`\mathrm{ord}_v(x)=-\log(v(x))`$. The power is an integer power in $`\mathbb C^\times`$. The homomorphism preserves the identity and multiplication, so $`\lvert 1\rvert_F=1`$ and $`\lvert xy\rvert_F=\lvert x\rvert_F\lvert y\rvert_F`$ for all $`x,y\in F^\times`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L254-L255)

```lean
/-- The normalised absolute value on F^×, as a character with complex values: x ↦ q^{−ord x}, q
the order of the residue field. -/
def normAbsChar : Fˣ →* ℂˣ := .mk' (fun x ↦ .mk0 (Nat.card 𝓀[F]) NeZero.out ^ (v x.1).log)
    (by simp [_root_.zpow_add])
```

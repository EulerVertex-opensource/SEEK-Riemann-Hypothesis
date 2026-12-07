---
type: definition
title: "Signed frames over a CM field"
status: draft
depends_on: [grh_is_frame_for]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSignedFrameFor"
  module: "Lib.Shimura.Uniformisation.Frames"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/Frames.lean"
  lines: "86-86"
  statement_hash: "61645b4d6ac0"
  proof_hash: "34aeafc6a3ae"
---

## Statement

Let $`E`$ be a CM number field with at least two infinite places, a distinguished infinite place $`v_0`$, and a chosen complex embedding $`\Phi_w\colon E\to\mathbb C`$ inducing each infinite place $`w`$. Let $`n`$ be a finite index set. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ and $`\iota\colon\mathbb A_{\mathbb Q,f}\to\mathbb A_{E,f}`$ for the inclusion induced by $`\mathbb Q\hookrightarrow E`$. For $`x\in\mathrm{GL}_n(\mathbb A_{E,f})`$, $`J\in\mathrm{Mat}_{n\times n}(\mathbb C)`$, and $`\beta\in\mathrm{Mat}_{n\times n}(E)`$, we say that $`x`$ is a signed frame for $`(J,\beta)`$ if both of the following conditions hold.

- There exists a unit $`\varepsilon\in\widehat{\mathbb Z}^{\times}`$ such that

  $`\displaystyle x^*\beta_f x=\iota(\varepsilon)I_n.`$

  Here $`\widehat{\mathbb Z}`$ is the subring of rational finite adeles integral at every finite place, $`\beta_f`$ is obtained from $`\beta`$ by the entrywise map $`E\to\mathbb A_{E,f}`$, and $`x^*`$ is the conjugate transpose for the involution on finite adeles induced by CM conjugation. This is the condition that $`x`$ is a [frame](grh_is_frame_for.md) for $`\beta`$.
- For every infinite place $`w`$ of $`E`$, the complex matrix

  $`\displaystyle \Phi_w(\beta)\begin{cases} J,&w=v_0,\\ I_n,&w\ne v_0 \end{cases}`$

  is positive definite. The embedding $`\Phi_w`$ is applied entrywise, and the displayed factor multiplies the resulting matrix on the right.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/Frames.lean#L86-L86)

```lean
/-- x is a frame for β (`IsFrameFor`), Φ_w(β) is positive definite for every infinite place w ≠ v₀,
and Φ_{v₀}(β)·J is positive definite. -/
abbrev IsSignedFrameFor β := IsFrameFor β x ∧ ∀ w, (β.map (Φ w) * ite (w = v₀) J 1).PosDef
```

---
type: definition
title: "Determinant twist of the pulled-back Weil representation"
status: draft
depends_on: [grh_real_weil, grh_fock_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "detTwist"
  module: "Lib.Weil.Fock.OscillatorPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/OscillatorPair.lean"
  lines: "84-85"
  statement_hash: "4628d62dba15"
  proof_hash: "f6e811fe4b4e"
uses_definitions: []
---

## Statement

Let $`R`$ and $`C`$ be finite index sets, and let $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$ be sign functions, where $`\mathbb Z^\times=\{-1,1\}`$. For a sign function $`\eta`$ on an index set $`I`$, write $`J_\eta=\mathrm{diag}(\eta)`$, viewed as a complex matrix, and let $`U(J_\eta)`$ be the indefinite unitary group of invertible complex matrices indexed by $`I`$ satisfying $`g^*J_\eta g=J_\eta`$, where $`g^*`$ is the conjugate transpose.

Given a monoid homomorphism $`f\colon U(J_\varepsilon)\to U(J_{\varepsilon'})`$ and an integer $`\gamma`$, let $`\mathcal F_{\varepsilon'}`$ denote the [Fock space](grh_fock_space.md) with its $`L^1`$ norm, and let $`\omega^\infty_{\varepsilon'}`$ denote its [Weil representation](grh_real_weil.md). We write $`(\det)^\gamma\,\omega^\infty\circ f`$ for the determinant twist, the monoid homomorphism from $`U(J_\varepsilon)`$ to the monoid of continuous complex-linear endomorphisms of $`\mathcal F_{\varepsilon'}`$ under composition. Its value at $`g`$ is

```math
\bigl((\det)^\gamma\,\omega^\infty\circ f\bigr)(g)=(\det g)^\gamma\,\omega^\infty_{\varepsilon'}(f(g)).
```

Here $`\det g`$ is the determinant of the underlying complex matrix of $`g`$, and the scalar multiplies the output of the Weil operator at every vector. Since $`g`$ is invertible, its determinant is nonzero, and negative exponents use reciprocal powers. The homomorphism sends the identity matrix to the identity operator and sends each product $`gh`$ to the composition $`\bigl((\det)^\gamma\,\omega^\infty\circ f\bigr)(g)\circ\bigl((\det)^\gamma\,\omega^\infty\circ f\bigr)(h)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/OscillatorPair.lean#L84-L85)

```lean
/-- For a homomorphism f: U(ε) → U(ε′) and an integer γ, the representation g ↦ det(g)^γ
ω₀(f(g)) of U(ε) on the Fock space of ε′. -/
@[simps] noncomputable def detTwist := MonoidHom.mk ⟨fun g ↦
  g.1.1.det ^ γ • realWeil (f g), by simp⟩ (by simp [mul_zpow, mul_comm])
```

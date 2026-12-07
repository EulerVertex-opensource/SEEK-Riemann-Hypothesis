---
type: lemma
title: "Computing the modular cyclotomic character from the action on a primitive root of unity"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cyc_char_mod]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "cycCharMod_eq_of_isPrimitiveRoot"
  module: "Lib.ClassField.Places.CyclotomicCharacter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/CyclotomicCharacter.lean"
  lines: "52-54"
---

## Statement

Let $`\Omega`$ be an algebraically closed field of characteristic $`0`$, let $`\Gamma`$ be a group acting on $`\Omega`$ by ring automorphisms, let $`N > 0`$ be a natural number, and let $`\zeta \in \Omega`$ be a primitive $`N`$-th root of unity. If $`g \in \Gamma`$ and $`a \in \mathbb{N}`$ satisfy $`g \cdot \zeta = \zeta^a`$, then the value of the modulo-$`N`$ [cyclotomic character](../definitions/grh_cyc_char_mod.md) $`\mathrm{cycCharMod}_N(g) \in (\mathbb{Z}/N\mathbb{Z})^\times`$ equals the residue class of $`a`$ in $`\mathbb{Z}/N\mathbb{Z}`$.

## Proof

By the definition of the cyclotomic character modulo $`N`$, $`g \cdot \zeta = \zeta^{c}`$ where $`c \in \{0, \dots, N-1\}`$ is the natural-number representative of $`\mathrm{cycCharMod}_N(g)`$. Since $`g \cdot \zeta = \zeta^a = \zeta^{a \bmod N}`$ and $`\zeta`$ is a primitive $`N`$-th root of unity, we obtain $`c = a \bmod N`$, so $`\mathrm{cycCharMod}_N(g) = a`$ in $`\mathbb{Z}/N\mathbb{Z}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/CyclotomicCharacter.lean#L52-L54)

```lean
lemma cycCharMod_eq_of_isPrimitiveRoot (h : IsPrimitiveRoot ζ N) (e : g • ζ = ζ ^ a) :
  (cycCharMod Ω N g).1 = a := val_injective
  N (by grind [h.pow_inj, cycCharMod_spec, pow_eq_pow_mod, val_natCast, h.1])
```

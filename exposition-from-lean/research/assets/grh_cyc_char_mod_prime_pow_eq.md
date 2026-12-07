---
type: lemma
title: "Reduction of the $\\ell$-adic cyclotomic character modulo a power of $\\ell$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cyc_char, grh_cyc_char_mod]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "cycCharMod_prime_pow_eq"
  module: "Lib.ClassField.Places.CyclotomicCharacter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/CyclotomicCharacter.lean"
  lines: "93-94"
---

## Statement

Let $`\Omega`$ be an algebraically closed field of characteristic $`0`$, let $`\Gamma`$ be a group acting on $`\Omega`$ by ring automorphisms, let $`\ell`$ be a prime number, and let $`r \in \mathbb{N}`$. Then the modulo-$`\ell^r`$ [cyclotomic character](../definitions/grh_cyc_char_mod.md) $`\mathrm{cycCharMod}_{\ell^r} \colon \Gamma \to (\mathbb{Z}/\ell^r\mathbb{Z})^\times`$ equals the composition of the $`\ell`$-adic [cyclotomic character](../definitions/grh_cyc_char.md) $`\mathrm{cycChar}_\ell \colon \Gamma \to \mathbb{Z}_\ell^\times`$ with the canonical reduction homomorphism $`\mathbb{Z}_\ell^\times \to (\mathbb{Z}/\ell^r\mathbb{Z})^\times`$.

## Proof

By extensionality of group homomorphisms, it suffices to show that for every $`g \in \Gamma`$, $`\mathrm{cycCharMod}_{\ell^r}(g)`$ equals the reduction modulo $`\ell^r`$ of $`\mathrm{cycChar}_\ell(g)`$ in $`(\mathbb{Z}/\ell^r\mathbb{Z})^\times`$.

If $`r = 0`$, then $`\ell^0 = 1`$ and the unit group $`(\mathbb{Z}/1\mathbb{Z})^\times`$ is trivial, so both sides are equal.

Suppose $`r \ge 1`$. Because $`\Omega`$ is algebraically closed of characteristic $`0`$, the polynomial $`X^{\ell^n} - 1`$ is separable and splits completely over $`\Omega`$ for every $`n \ge 1`$, so $`\Omega`$ contains a primitive $`\ell^n`$-th root of unity for every $`n \ge 1`$. Let $`\zeta \in \Omega^\times`$ be a primitive $`\ell^r`$-th root of unity. By the defining action of $`\mathrm{cycCharMod}_{\ell^r}`$, we have $`g \cdot \zeta = \zeta^a`$, where $`a \in \mathbb{Z}/\ell^r\mathbb{Z}`$ is the image of $`\mathrm{cycCharMod}_{\ell^r}(g)`$. By the defining action of the $`\ell`$-adic cyclotomic character $`\mathrm{cycChar}_\ell`$, we likewise have $`g \cdot \zeta = \zeta^b`$, where $`b \in \mathbb{Z}/\ell^r\mathbb{Z}`$ is the reduction modulo $`\ell^r`$ of $`\mathrm{cycChar}_\ell(g)`$. Since $`\zeta`$ has multiplicative order $`\ell^r`$, the equality $`\zeta^a = \zeta^b`$ forces $`a = b`$ in $`\mathbb{Z}/\ell^r\mathbb{Z}`$. Hence the two unit-group elements agree at every $`g \in \Gamma`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/CyclotomicCharacter.lean#L93-L94)

```lean
lemma cycCharMod_prime_pow_eq r : cycCharMod (Γ := Γ) Ω _ = (Units.map (toZModPow r).1).comp
  (cycChar Ω l) := by ext; symm; apply cyclotomicCharacter.toZModPow
```

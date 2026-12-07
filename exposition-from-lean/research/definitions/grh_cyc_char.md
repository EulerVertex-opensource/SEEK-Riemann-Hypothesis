---
type: definition
title: "The $l$-adic cyclotomic character of a group acting on a field"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "cycChar"
  module: "Lib.ClassField.Places.GaloisDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/GaloisDefs.lean"
  lines: "133-133"
  statement_hash: "3bf2cf38273d"
  proof_hash: "df039d9da803"
---

## Statement

The character $`\chi_{l,\Gamma}`$ is the $`l`$-adic cyclotomic character of a group $`\Gamma`$ acting on a field $`\Omega`$, obtained by composing the action homomorphism $`\Gamma\to\mathrm{Aut}_{\mathrm{ring}}(\Omega)`$ with the $`l`$-adic cyclotomic character of $`\Omega`$.

**Scope and conventions.** Let $`\Gamma`$ be a group acting on a field $`\Omega`$ by ring automorphisms, and let $`l`$ be a prime natural number. Write $`\mathbb{Z}_l`$ for the ring of $`l`$-adic integers.

**Definition.** Let

```math
\rho_\Gamma:\Gamma\to \mathrm{Aut}_{\mathrm{ring}}(\Omega)
```

be the monoid homomorphism induced by the action, sending $`g`$ to the ring automorphism $`x\mapsto g\cdot x`$. Let

```math
\chi_{l}:\mathrm{Aut}_{\mathrm{ring}}(\Omega)\to \mathbb{Z}_l^{\times}
```

be the $`l`$-adic cyclotomic character of $`\Omega`$. If $`\Omega`$ contains a primitive $`l^n`$-th root of unity for every $`n\ge 1`$, then for each ring automorphism $`\sigma`$, the reduction of $`\chi_l(\sigma)`$ modulo $`l^n`$ is the unique unit residue class whose least nonnegative representative $`a_n`$ satisfies $`\sigma(\zeta)=\zeta^{a_n}`$ for every $`l^n`$-th root of unity $`\zeta`$ in $`\Omega`$. If a primitive root is missing at any such level, then $`\chi_l(\sigma)=1`$ for every $`\sigma`$. Then

```math
\chi_{l,\Gamma}:\Gamma\to\mathbb{Z}_l^{\times},\qquad \chi_{l,\Gamma}=\chi_l\circ\rho_\Gamma .
```

It is a monoid homomorphism, so $`\chi_{l,\Gamma}(gh)=\chi_{l,\Gamma}(g)\,\chi_{l,\Gamma}(h)`$ and $`\chi_{l,\Gamma}(1)=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/GaloisDefs.lean#L133-L133)

```lean
def cycChar : Γ →* ℤ_[l]ˣ := (cyclotomicCharacter Ω l).comp (toRingAut ..)
```

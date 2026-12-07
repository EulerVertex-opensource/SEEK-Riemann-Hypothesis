---
type: definition
title: "The cyclic cohomology class of a character and an invariant"
status: draft
depends_on: [grh_h2, grh_frac_rep, grh_qz_carry]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cyclicClass"
  module: "Lib.ClassField.GaloisCohomology.CyclicClass"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/CyclicClass.lean"
  lines: "44-49"
  statement_hash: "c59c2e45927f"
  proof_hash: "aeeff0da60bb"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring, $`G`$ a group equipped with a topology, $`M`$ an $`R`$-module equipped with the discrete topology, and $`\rho`$ an $`R`$-linear representation of $`G`$ on $`M`$. Write $`M^G=\{w\in M\mid \rho(g)w=w\text{ for every }g\in G\}`$. Let $`\mathrm{Hom}_{\mathrm{cts}}(G,\mathbb Q/\mathbb Z)`$ be the additive group of continuous homomorphisms $`\chi:G\to\mathbb Q/\mathbb Z`$, with pointwise addition and the discrete topology on $`\mathbb Q/\mathbb Z`$.

For $`a\in\mathbb Q/\mathbb Z`$, let $`\{a\}`$ be its [unique rational representative](grh_frac_rep.md) in $`[0,1)`$. Define the [carry](grh_qz_carry.md) $`\mathrm{carry}(a,b)=\lfloor \{a\}+\{b\}\rfloor\in\{0,1\}`$. The cyclic class is an additive homomorphism from $`\mathrm{Hom}_{\mathrm{cts}}(G,\mathbb Q/\mathbb Z)`$ to the additive group $`\mathrm{Hom}_{\mathrm{add}}(M^G,H^2(G,M))`$, where homomorphisms are added pointwise. Its value at $`\chi`$ is the additive homomorphism sending each $`w\in M^G`$ to the class denoted $`\delta\chi\cup w`$:

```math
\delta\chi\cup w=[f_{\chi,w}],\qquad f_{\chi,w}(g,h)=\mathrm{carry}(\chi(g),\chi(h))\cdot w\quad(g,h\in G),
```

where the dot denotes integer scalar multiplication in $`M`$. The representative $`f_{\chi,w}`$ is continuous and satisfies the cocycle identity

```math
f_{\chi,w}(gh,k)=f_{\chi,w}(g,hk)-f_{\chi,w}(g,h)+\rho(g)f_{\chi,w}(h,k)\quad(g,h,k\in G).
```

Let $`Z^2(G,M)`$ be the group of continuous maps $`G\times G\to M`$ satisfying this identity, and let $`B^2(G,M)`$ be the subgroup of all functions $`G\times G\to M`$ consisting of the maps $`(g,h)\mapsto\rho(g)c(h)-c(gh)+c(g)`$ for continuous $`c:G\to M`$. Then the [second continuous cohomology](grh_h2.md) is $`H^2(G,M)=Z^2(G,M)/(Z^2(G,M)\cap B^2(G,M))`$, with the intersection taken in the group of all functions $`G\times G\to M`$. Two continuous cocycles represent the same class precisely when their difference belongs to $`B^2(G,M)`$.

For each fixed $`\chi`$, the inner homomorphism preserves zero and addition in $`w`$. The outer homomorphism preserves zero and addition in $`\chi`$, with these identities evaluated pointwise in $`w`$ in the quotient $`H^2(G,M)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/CyclicClass.lean#L44-L49)

```lean
/-- The class δχ ∪ w in H²(G,M) of the cocycle (g,h) ↦ carry(χ(g), χ(h))·w, biadditive in the
character χ: G → ℚ/ℤ and the invariant w. -/
def cyclicClass : QZChar G →+ ρ.invariants →+ H2 ρ := by refine (.mk' (fun χ ↦ .mk' (fun w ↦
  ⟦⟨fun p ↦ (χ.1 p.1).carry (χ.1 p.2) • w, χ.2.imp (by fun_prop) ?_⟩⟧) ?_) fun ⟨χ, _, _⟩ ⟨ψ, _, _⟩ ↦
  AddMonoidHom.ext fun w ↦ QuotientAddGroup.eq_iff_sub_mem.2 ⟨fun g ↦
  (χ g).carry (ψ g) • -w, by fun_prop, ?_⟩) <;> intros <;>
  simp_all [(ρ.mem_invariants _).1 (Subtype.prop _)] <;>
  first | rfl | (match_scalars; qify; grind)
```

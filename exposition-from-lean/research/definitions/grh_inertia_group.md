---
type: definition
title: "Inertia group of a valuation subring under a group action"
status: draft
depends_on: [grh_is_frob_2]
uses_definitions: [grh_is_frob_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "inertiaGroup"
  module: "Lib.ClassField.Places.GaloisDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/GaloisDefs.lean"
  lines: "124-125"
  statement_hash: "58d1b5876a44"
  proof_hash: "19257ace98ce"
---

## Statement

The inertia group of $`A`$ in $`\Gamma`$ is the subgroup of elements of $`\Gamma`$ that stabilise the valuation subring $`A`$ and act trivially on $`A`$ modulo its maximal ideal.

**Scope and conventions.** Let $`\Gamma`$ be a group acting on the field $`\Omega`$ by ring automorphisms. Let $`A\subseteq\Omega`$ be a valuation subring and let $`v_A`$ be its valuation, which takes values in the value group of $`A`$ with zero. The decomposition group is $`D(A)=\mathrm{Stab}_\Gamma(A)=\{\sigma\in\Gamma:\sigma A=A\}`$, where the stabiliser is taken for the action on valuation subrings. For $`q\in\mathbb{N}`$ and $`\sigma\in\Gamma`$, the [Frobenius predicate](grh_is_frob_2.md) $`\mathrm{is\,Frobenius}(A,q,\sigma)`$ holds exactly when

```math
\sigma\in D(A)\ \wedge\ \forall x\in\Omega,\ v_A(x)\le 1\ \Rightarrow\ v_A(\sigma\cdot x-x^{q})<1 .
```

**Definition.**

```math
I(\Gamma,A)=\{\sigma\in\Gamma:\ \mathrm{is\,Frobenius}(A,1,\sigma)\}
=\{\sigma\in D(A):\ \forall x\in\Omega,\ v_A(x)\le 1\Rightarrow v_A(\sigma\cdot x-x)<1\}.
```

Here $`v_A(x)\le 1`$ means $`x\in A`$, and $`v_A(y)<1`$ means $`y`$ lies in the maximal ideal of $`A`$.

Each $`\sigma\in D(A)`$ restricts to a ring automorphism of $`A`$ and therefore preserves its unique maximal ideal $`\mathfrak m_A`$. The induced maps $`\bar x\mapsto\overline{\sigma\cdot x}`$ respect composition, so they define a homomorphism $`D(A)\to\mathrm{Aut}(A/\mathfrak m_A)`$. At exponent $`1`$, the displayed condition says exactly that $`\sigma`$ fixes every residue class. Thus $`I(\Gamma,A)`$ is the kernel of this homomorphism and hence a subgroup of $`D(A)\leq\Gamma`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/GaloisDefs.lean#L124-L125)

```lean
def inertiaGroup : Subgroup Γ :=
  ⟨⟨⟨{σ | IsFrob A 1 σ}, (·.mul_iff.2)⟩, by simp⟩, (·.mul_iff.1 (by simp))⟩
```

---
type: definition
title: "Local retraction at a set of finite places"
status: draft
depends_on: [grh_supported_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsLocalRetraction"
  module: "Lib.GaloisRep.BaseChange.TwistedTraceSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/TwistedTraceSum.lean"
  lines: "18-18"
  statement_hash: "a987da932e45"
  proof_hash: "ac9a8da14bbc"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, so that for each infinite place there is a chosen complex embedding inducing it. Let $`n`$ be a finite index set, and let $`G_f(E,n)`$ be the group of invertible $`n\times n`$ matrices over the finite adeles of $`E`$ satisfying $`g^*g=I`$, where $`g^*`$ is the conjugate transpose for the adelic involution induced by CM conjugation. For a finite place $`w`$, write $`E_w`$ for the completion of $`E`$ at $`w`$, $`\bar w`$ for the conjugate place, and $`x_w\in\mathrm{GL}_n(E_w)`$ for the component of $`x\in G_f(E,n)`$ at $`w`$. Write $`I_w`$ for the identity in $`\mathrm{GL}_n(E_w)`$ and $`1_A`$ for the identity of a group $`A`$.

Given a group $`A`$, homomorphisms $`a\colon A\to G_f(E,n)`$ and $`r\colon G_f(E,n)\to A`$, and a set $`S`$ of finite places of $`E`$, we say that $`(a,r)`$ is a local retraction at $`S`$ exactly when all three conditions hold:

1. For every $`g\in A`$ and every finite place $`w`$ with $`w\notin S`$ and $`\bar w\notin S`$, one has $`(a(g))_w=I_w`$. Thus the image of $`a`$ lies in the [subgroup](grh_supported_on.md) $`G_{f,S}`$ of elements supported on $`S\cup\bar S`$, where $`\bar S=\{\bar w:w\in S\}`$.
2. For every $`g\in A`$, one has $`r(a(g))=g`$.
3. The kernel of $`r`$ equals the subgroup $`G_f^{S}`$ of elements trivial at every place in $`S`$. Equivalently, for every $`x\in G_f(E,n)`$, $`r(x)=1_A`$ if and only if $`x_w=I_w`$ for every $`w\in S`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/TwistedTraceSum.lean#L18-L18)

```lean
/-- The homomorphism a maps into the elements supported on S ∪ S̄, r∘a is the identity, and the
kernel of r consists of the elements trivial at S. -/
def IsLocalRetraction S := (∀ g, a g ∈ supportedOn n S) ∧ (∀ g, r (a g) = g) ∧ r.ker = trivialOn n S
```

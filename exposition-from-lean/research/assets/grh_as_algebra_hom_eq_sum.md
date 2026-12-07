---
type: lemma
title: "A group-algebra element acts through a representation as the coefficient-weighted sum of the group operators (finite group)"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "asAlgebraHom_eq_sum"
  module: "Lib.General.Groups.CentralProjections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/CentralProjections.lean"
  lines: "15-16"
  statement_hash: "20188569ad9a"
  proof_hash: "a8d5b0808efd"
---

## Statement

Let $`H`$ be a group equipped with a finite enumeration, let $`V`$ be a $`\mathbb{C}`$-vector space, and let $`\sigma : H \to \mathrm{GL}(V)`$ be a representation. Via the inclusion of $`\mathrm{GL}(V)`$ into $`\mathrm{End}_{\mathbb{C}}(V)`$, it is a monoid homomorphism into the endomorphism algebra. Let $`\tilde\sigma : \mathbb{C}[H] \to \mathrm{End}_{\mathbb{C}}(V)`$ be the induced $`\mathbb{C}`$-algebra homomorphism, namely the group-algebra extension of $`\sigma`$. Then for every $`e \in \mathbb{C}[H]`$, with coefficient function $`s \mapsto e(s) \in \mathbb{C}`$ on $`H`$,

```math
\tilde\sigma(e) \;=\; \sum_{s \in H} e(s) \cdot \sigma(s) \quad \text{in } \mathrm{End}_{\mathbb{C}}(V).
```

Here $`e(s)\cdot\sigma(s)`$ is the scalar multiple of the linear map $`\sigma(s)`$ by the complex number $`e(s)`$, and the sum runs over all of $`H`$ using the chosen enumeration.

## Proof

**Setup.** The map $`\tilde\sigma`$ is the unique $`\mathbb{C}`$-algebra homomorphism extending $`\sigma`$ on the basis elements $`\delta_s`$, where $`\delta_s`$ is the function with value $`1`$ at $`s`$ and zero elsewhere. Write $`\mathrm{supp}(e)`$ for the finite support of the coefficient function of $`e`$.

1. The function with value $`c`$ at $`s`$ and zero elsewhere equals $`c\cdot\delta_s`$. Thus every $`e\in\mathbb{C}[H]`$ is the finite sum $`e=\sum_{s\in\mathrm{supp}(e)}e(s)\cdot\delta_s`$.
2. The map $`\tilde\sigma`$ is $`\mathbb{C}`$-linear, so $`\tilde\sigma(e)=\sum_{s\in\mathrm{supp}(e)}e(s)\cdot\tilde\sigma(\delta_s)`$.
3. By the defining property of the group-algebra extension, $`\tilde\sigma(\delta_s)=\sigma(s)`$.

Combining these steps gives

```math
\tilde\sigma(e) \;=\; \sum_{s\in\mathrm{supp}(e)} e(s)\cdot\sigma(s).
```

**Extension from the support to all of $`H`$.** For a finitely supported function $`f`$ on the finite set $`H`$ and a function $`g`$ with $`g(i,0)=0`$ for all $`i\in H`$,

```math
\sum_{i\in\mathrm{supp}(f)} g(i,f(i)) \;=\; \sum_{i\in H} g(i,f(i)).
```

Indeed, for $`i\notin\mathrm{supp}(f)`$ we have $`f(i)=0`$, so the added terms are all $`g(i,0)=0`$.

Apply this identity with $`f=e`$ and $`g(s,a)=a\cdot\sigma(s)`$. Since $`g(s,0)=0\cdot\sigma(s)=0`$,

```math
\tilde\sigma(e)=\sum_{s\in\mathrm{supp}(e)}e(s)\cdot\sigma(s)=\sum_{s\in H}e(s)\cdot\sigma(s).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/CentralProjections.lean#L15-L16)

```lean
lemma asAlgebraHom_eq_sum (σ : Representation ℂ H V) {e : ℂ[H]} [Fintype H] :
    σ.asAlgebraHom e = ∑ s, e.coeff s • σ s := Finsupp.sum_fintype _ _ (by simp)
```

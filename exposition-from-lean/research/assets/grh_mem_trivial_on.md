---
type: lemma
title: "Membership in the subgroup of the finite adelic unitary group that is trivial on a set of places"
status: draft
source:
  kind: note
  location: "Appendix A, item A.119 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "Gf.mem_trivialOn"
  module: "Lib.Adelic.Adeles.LocalComponents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/LocalComponents.lean"
  lines: "67-67"
---

## Statement

**Setting.** $`E`$ is a CM number field. $`n`$ is a finite index type. $`\Sigma_f(E)`$ is the type of finite places of $`E`$, that is, the height-one primes of $`\mathcal O_E`$. For $`w\in\Sigma_f(E)`$, $`E_w`$ is the completion of $`E`$ at $`w`$. $`G_f=G_f(E,n)`$ is the finite adelic unitary group, the subtype $`U(1)`$ of the $`n\times n`$ matrices over $`\mathbb A_{E,f}`$. For each $`w`$ the component homomorphism

```math
{r^{G_f}}_w : G_f \to \mathrm{GL}_n(E_w)
```

is the composite of the inclusion $`U(1)\hookrightarrow \mathrm{GL}_n(\mathbb A_{E,f})`$ with the entrywise map induced by the ring homomorphism $`{\mathrm{ev}^{\mathrm{ad}}}_w:\mathbb A_{E,f}\to E_w`$. For $`S\subseteq\Sigma_f(E)`$, the subgroup of $`G_f`$ that is trivial on $`S`$ is

```math
G_f^{\mathrm{triv}}(n,S)=\bigcap_{w\in S}\ker({r^{G_f}}_w)\ \le\ G_f.
```

The intersection is the infimum $`\mathop{⨅}_{w\in S}\ker({r^{G_f}}_w)`$ in the lattice of subgroups of $`G_f`$. In $`G_f^{\mathrm{triv}}(n,S)`$, both $`n`$ and $`S`$ are arguments of the definition.

**Statement.** For every $`S\subseteq\Sigma_f(E)`$ and every $`g\in G_f(E,n)`$,

```math
g\in G_f^{\mathrm{triv}}(n,S)\iff\forall\,w\in S,\ {r^{G_f}}_w(g)=1\ \text{ in }\mathrm{GL}_n(E_w).
```

In the lemma itself $`n`$, $`S`$ and $`g`$ are the parameters. Here $`n`$ is the index type, and $`S`$ and $`g`$ are the set of places and the group element, respectively. No hypothesis on $`S`$ or $`n`$ is needed, so $`S=\varnothing`$ and an empty index type $`n`$ are covered.

## Proof

Fix $`S`$ and $`g\in G_f`$. The argument only unfolds definitions and uses two standard facts about subgroups. It has no non-routine steps.

1. **Unfold the definition.** We unfold the definition of $`G_f^{\mathrm{triv}}(n,S)`$. This gives

   $`\displaystyle G_f^{\mathrm{triv}}(n,S)=\mathop{⨅}_{w\in\Sigma_f(E)}\ \mathop{⨅}_{(h:\,w\in S)}\ker({r^{G_f}}_w),`$

   with the infimum taken in the lattice of subgroups of $`G_f`$. The outer index is $`w`$, and the inner index is a proof of the proposition $`w\in S`$.

2. **Membership in an infimum of subgroups.** In the lattice of subgroups of $`G`$ the underlying set of $`\mathop{⨅}_i H_i`$ is $`\bigcap_i H_i`$. Hence $`g\in\mathop{⨅}_i H_i\iff\forall i,\ g\in H_i`$ (membership in an infimum of subgroups). Applying this to the outer infimum gives

   $`\displaystyle g\in G_f^{\mathrm{triv}}(n,S)\iff\forall w,\ g\in\mathop{⨅}_{(h:\,w\in S)}\ker({r^{G_f}}_w).`$

   Applying it again to the inner infimum gives

   $`\displaystyle g\in G_f^{\mathrm{triv}}(n,S)\iff\forall w,\ \forall(h:\,w\in S),\ g\in\ker({r^{G_f}}_w).`$

   Since $`h`$ does not occur in the body, the right-hand side is $`\forall w\in S,\ g\in\ker({r^{G_f}}_w)`$.

3. **Membership in a kernel.** For a monoid homomorphism $`f:G\to H`$, $`x\in\ker f\iff f(x)=1`$ (by the definition of the kernel). Taking $`f={r^{G_f}}_w`$ and $`x=g`$ gives

   $`\displaystyle g\in\ker({r^{G_f}}_w)\iff{r^{G_f}}_w(g)=1.`$

4. **Combine.** Substituting step 3 into step 2 gives

   $`\displaystyle g\in G_f^{\mathrm{triv}}(n,S)\iff\forall w\in S,\ {r^{G_f}}_w(g)=1.`$

   $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/LocalComponents.lean#L67-L67)

```lean
@[simp low] lemma Gf.mem_trivialOn : g ∈ trivialOn n S ↔ ∀ w ∈ S, g.atPlace w = 1 := by simp
```

---
type: definition
title: "Integral change of basis for the graded adelic lattice"
status: draft
depends_on: [grh_space_2, grh_grading_2, grh_graded_lattice_basis, grh_graded_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.SpansLattice"
  module: "New.Seesaw.LatticeAndTorsionDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LatticeAndTorsionDefs.lean"
  lines: "25-26"
  statement_hash: "2cf12f287b2f"
  proof_hash: "87c44e485233"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`X'`$ be a set, let $`\iota`$ be a finite index set, and let $`\varepsilon\colon\iota\to\mathbb Z^\times`$, $`s\in\mathbb N`$, and $`N\in E`$. Write $`R=\mathbb A_{E,f}`$ for the ring of finite adeles and $`\widehat{\mathcal O}_E\subseteq R`$ for the subring of adeles integral at every finite place. Write $`\bar r`$ for the involution on $`R`$ induced by CM conjugation.

Let $`V`$ be a [space](grh_space_2.md) with sign data $`\varepsilon`$. It consists of a matrix $`J`$ over $`E`$ and a matrix $`x\in\mathrm{GL}_\iota(\mathbb A_E)`$, and it is required that $`x^*Jx`$, formed after mapping $`J`$ to the adeles, has component $`\mathrm{diag}(\varepsilon)`$ at each infinite place and identity at the finite adeles. Let $`x_{V,f}\in\mathrm{GL}_\iota(R)`$ be the finite component of $`x`$. Let $`Y`$ be a [grading](grh_grading_2.md) of $`V`$ with parameters $`N`$, $`X'\sqcup\{\ast\}`$, and $`s`$. It consists of a bijection $`e=e_Y\colon (X'\sqcup\{\ast\})\sqcup\{0,\ldots,s-1\}\to\iota`$ and a scalar $`c\in E`$, and it is required that $`J=J_{e,N}`$ is the [graded Gram matrix](grh_graded_gram.md), that $`N\ne 0`$ and $`\bar N=N`$, and that $`c\ne 0`$ and $`\bar c=c`$. Here $`\{0,\ldots,s-1\}`$ is indexed by the natural numbers $`0\le b< s`$.

Take units $`a,\pi\in R^\times`$ and a unitary element $`u\in R`$, so $`\bar u u=u\bar u=1`$. We say that $`Y`$ spans the graded lattice of $`(a,\pi,u)`$ if there exists $`K\in\mathrm{GL}_\iota(R)`$ such that both $`K`$ and $`K^{-1}`$ have all entries in $`\widehat{\mathcal O}_E`$ and, on underlying matrices over $`R`$,

```math
x_{V,f}=\mathbf B_e(a,\pi,u)K.
```

The [graded lattice basis matrix](grh_graded_lattice_basis.md) $`\mathbf B_e(a,\pi,u)`$ is formed on $`(X'\sqcup\{\ast\})\sqcup\{0,\ldots,s-1\}`$ and reindexed along $`e`$ in both rows and columns. With the first block indexed by $`X'\sqcup\{\ast\}`$ and the second by $`\{0,\ldots,s-1\}`$, the upper-right block is zero. If $`s`$ is odd, the upper-left block is diagonal with entries $`1`$ on $`X'`$ and $`(\bar\pi)^{-1}`$ at $`\ast`$. The lower-right block is $`uI`$, and the lower-left block has the single potentially nonzero entry $`u(\bar\pi\pi)^{-1}`$ in row $`(s-1)/2`$ and column $`\ast`$. If $`s`$ is even, the upper-left block is the identity and the lower-left block is zero. The lower-right block is diagonal with entry $`ua^{-1}`$ at each index $`b`$ with $`2b< s`$ and $`u\bar a`$ at each remaining index. For $`s=0`$ the string blocks have empty index sets. All inverses of $`a`$, $`\pi`$, and their conjugates or products are taken as inverses of units and viewed in $`R`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LatticeAndTorsionDefs.lean#L25-L26)

```lean
/-- The condition that the finite frame x_f of V spans the same Ô-lattice as `gradedLatticeBasis`:
x_f = gradedLatticeBasis·k for some k in GL(Ô). -/
def Grading.SpansLattice [Fintype ι] {ε s N} {V : Space E ι ε} (Y : Grading V N (X' ⊕ _) s) a π u :=
  ∃ k ∈ intGL ι (Ô E), V.xFin.1 = gradedLatticeBasis Y.indexEquiv a π u * k.1
```

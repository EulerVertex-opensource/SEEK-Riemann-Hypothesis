---
type: lemma
title: "Hilbert 90 for the pro-Iwahori subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_pro_p_iwahori_gln, grh_twisted_norm]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_coboundary_proIwahori"
  module: "Lib.GaloisRep.BaseChange.ParahoricColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/ParahoricColumns.lean"
  lines: "35-42"
  statement_hash: "ec125706f88b"
  proof_hash: "6c21d710930b"
---

## Statement

Let $`F`$ be a field with a multiplicative valuation $`v`$ taking values in the ordered multiplicative group of integers with a zero adjoined. Let $`\sigma:F\to F`$ be a unital ring endomorphism such that $`v(\sigma(x))=v(x)`$ for every $`x\in F`$. Write $`\sigma^i`$ for the $`i`$-fold iterate and use the same notation for its entrywise action on matrices.

Let $`N,p\in\mathbb N`$ and assume $`\sigma^p=\mathrm{id}_F`$. Suppose $`c\in F`$ satisfies $`v(c)\le 1`$ and $`\sum_{i=0}^{p-1}\sigma^i(c)=1`$, where the sum is empty for $`p=0`$. Let $`\mathcal O=\{x\in F : v(x)\le 1\}`$ be the valuation ring of $`v`$, which is a local ring with maximal ideal $`\mathfrak p=\{x\in\mathcal O : v(x)<1\}`$ and residue field $`k=\mathcal O/\mathfrak p`$ (allowing the trivial valuation, where $`\mathcal O=F`$ and $`\mathfrak p=\{0\}`$). Identify $`\mathrm{GL}_N(\mathcal O)`$ with the subgroup of $`\mathrm{GL}_N(F)`$ (with rows and columns indexed by $`\{0,\ldots,N-1\}`$, and trivial when $`N=0`$) consisting of matrices $`g`$ such that both $`g`$ and $`g^{-1}`$ have entries in $`\mathcal O`$, and let $`I(1)\subseteq\mathrm{GL}_N(F)`$ be the inverse image of the upper unitriangular subgroup of $`\mathrm{GL}_N(k)`$ under entrywise reduction $`\mathrm{GL}_N(\mathcal O)\to\mathrm{GL}_N(k)`$ modulo $`\mathfrak p`$; when $`v`$ is discrete and $`N\ge 1`$, this is the [pro-Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md). An element $`g\in\mathrm{GL}_N(\mathcal O)`$ lies in $`I(1)`$ if and only if $`v(g_{ij})<1`$ for $`j< i`$ and $`v(g_{ii}-1)<1`$ for every $`i`$, and every $`g\in I(1)`$ satisfies $`v(g_{ij})\le 1`$ for every $`i,j`$, $`v(g_{ij})<1`$ for $`j< i`$, and $`v(g_{ii}-1)<1`$ for every $`i`$. If $`s\in I(1)`$ and

```math
\prod_{i=0}^{p-1}\sigma^i(s)=\mathrm{Id},
```

with factors in increasing index order from left to right and the empty product equal to the identity matrix, then there exists $`t\in I(1)`$ such that $`s\sigma(t)=t`$.

## Proof

For each $`\ell\ge 0`$, set $`a_\ell=\sigma^\ell(c)`$ and let $`P_\ell`$ be the underlying matrix of the ordered product of $`\sigma^i(s)`$ over $`0\le i<\ell`$, that is, of the [twisted norm](../definitions/grh_twisted_norm.md) $`\mathrm{N}_{\sigma,\ell}(s)`$. Thus $`P_0=\mathrm{Id}`$. Since $`\sigma`$ is a unital ring endomorphism preserving $`v`$, entrywise application of $`\sigma`$ commutes with matrix inversion and preserves $`\mathcal O`$, hence preserves $`\mathrm{GL}_N(\mathcal O)`$ as well as the entrywise inequalities $`v(g_{ij})<1`$ for $`j< i`$ and $`v(g_{ii}-1)<1`$ for every $`i`$; thus $`\sigma`$ maps $`I(1)`$ into itself. Every factor in $`P_\ell`$ therefore belongs to $`I(1)`$, and since $`I(1)`$ is a subgroup of $`\mathrm{GL}_N(F)`$ (as the inverse image of a subgroup under a group homomorphism), the product belongs to $`I(1)`$ as well. These are the membership facts given by pro-Iwahori membership under a valuation-preserving endomorphism, subgroup closure under the twisted norm, and the entrywise characterization of the pro-Iwahori subgroup. Iterating the valuation identity gives $`v(a_\ell)=v(c)\le 1`$.

Form the matrix

```math
M=\sum_{\ell=0}^{p-1}a_\ell P_\ell.
```

Each summand in the $`(i,j)`$ entry has valuation at most $`1`$ by multiplicativity. If $`j< i`$, the valuation of $`(P_\ell)_{ij}`$ is strictly less than $`1`$, so the corresponding summand also has valuation strictly less than $`1`$. The nonarchimedean inequality preserves both bounds under finite sums, starting with $`v(0)=0<1`$. For a diagonal entry, the trace identity gives

```math
M_{ii}-1=\sum_{\ell=0}^{p-1}a_\ell\bigl((P_\ell)_{ii}-1\bigr).
```

Each term on the right has valuation strictly less than $`1`$ by the diagonal condition for $`P_\ell`$ and the bound on $`v(a_\ell)`$. The same finite-sum inequality gives $`v(M_{ii}-1)<1`$. To lift $`M`$ to $`I(1)`$, observe that an element $`x\in\mathcal O`$ is a unit of $`\mathcal O`$ if and only if $`v(x)=1`$ (since $`v(0)=0\neq 1`$, $`v(1)=1`$, and $`v(x^{-1})=v(x)^{-1}`$ for $`x\neq 0`$), so the non-units of $`\mathcal O`$ form the maximal ideal $`\mathfrak p=\{x\in\mathcal O : v(x)<1\}`$ (including when $`v`$ is trivial, where $`\mathcal O=F`$ and $`\mathfrak p=\{0\}`$). Since $`v(M_{ij})\le 1`$ for all $`i,j`$, the matrix $`M`$ has entries in $`\mathcal O`$ and defines a matrix $`M_{\mathcal O}\in M_N(\mathcal O)`$. Let $`\overline M\in M_N(k)`$ be its entrywise reduction modulo $`\mathfrak p`$. The bounds $`v(M_{ij})<1`$ for $`j< i`$ and $`v(M_{ii}-1)<1`$ for every $`i`$ mean that $`M_{ij}\in\mathfrak p`$ for $`j< i`$ and $`M_{ii}-1\in\mathfrak p`$ for every $`i`$, so $`\overline M`$ is upper triangular with every diagonal entry equal to $`1`$. Since reduction $`\mathcal O\to k`$ is a ring homomorphism, the residue of $`\det(M_{\mathcal O})`$ in $`k`$ equals $`\det(\overline M)`$, which is the product of the diagonal entries of $`\overline M`$ and hence equals $`1`$ (including the case $`N=0`$, where the empty product is $`1`$). Because $`1\neq 0`$ in $`k`$ (as $`v(1)=1`$), we have $`\det(M_{\mathcal O})\notin\mathfrak p`$, so $`\det(M_{\mathcal O})`$ is a unit in $`\mathcal O`$. By the adjugate formula, $`M_{\mathcal O}^{-1}=\det(M_{\mathcal O})^{-1}\mathrm{adj}(M_{\mathcal O})`$ also has entries in $`\mathcal O`$, giving $`M_{\mathcal O}\in\mathrm{GL}_N(\mathcal O)`$. Passing along the inclusion $`\mathcal O\hookrightarrow F`$ yields an element $`t\in\mathrm{GL}_N(\mathcal O)\subseteq\mathrm{GL}_N(F)`$ whose underlying matrix is $`M`$; since its reduction modulo $`\mathfrak p`$ is the upper unitriangular matrix $`\overline M`$ (trivially the identity of the trivial group when $`N=0`$), we have $`t\in I(1)`$.

Entrywise application of $`\sigma`$ preserves matrix multiplication and sends scalar multiples $`aX`$ to $`\sigma(a)\sigma(X)`$. The ordered products satisfy $`P_{\ell+1}=s\sigma(P_\ell)`$, with $`s`$ viewed as a matrix. Indeed, applying $`\sigma`$ shifts all factors of $`P_\ell`$ forward by one, and left multiplication by $`s`$ restores the initial factor. This is the successor formula for the twisted norm. The additive map $`X\mapsto s\sigma(X)`$ therefore sends $`a_\ell P_\ell`$ to $`a_{\ell+1}P_{\ell+1}`$. The trace hypothesis rules out $`p=0`$ because the empty sum is $`0`$ and $`F`$ is a field. Also, $`P_p=P_0`$ by the twisted norm hypothesis and $`a_p=a_0`$ by $`\sigma^p=\mathrm{id}_F`$. Consequently,

```math
s\sigma(M)=\sum_{\ell=0}^{p-1}a_{\ell+1}P_{\ell+1}=\sum_{\ell=0}^{p-1}a_\ell P_\ell=M.
```

The middle equality follows because the shifted sum replaces the initial term by the equal terminal term. Multiplication and entrywise application of $`\sigma`$ on the general linear group induce the corresponding operations on underlying matrices. Thus $`s\sigma(t)`$ and $`t`$ have the same underlying matrix, so $`s\sigma(t)=t`$ in the general linear group, since an invertible matrix is determined by its underlying matrix.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/ParahoricColumns.lean#L35-L42)

```lean
/-- Hilbert 90 for the pro-unipotent Iwahori subgroup I of GL_n(F): if σ is an isometry with σ^p
= 1 and some integer of F has σ-trace 1, every s in I of twisted norm 1 satisfies sσ(t) = t
for some t in I. -/
lemma exists_coboundary_proIwahori (hσ : σ ^ p = 1) {c} (vc : v c ≤ 1) (hc : ∑ i ∈ range p,
  (σ ^ i) c = 1) {s : GL (Fin N) F} (hs : s ∈ proIwahori) (e : twistedNorm (.map σ) p s = 1) :
  ∃ t ∈ proIwahori, s * t.map σ = t :=
  have := (mem_proIwahori.1 <| twistedNorm_mem (.map σ) · (by simp [*]) hs)
  (exists_proIwahori_coe_eq (∑ l ∈ range p, (σ ^ l) c • (twistedNorm (.map σ) l s).1)
    (by simp_all [v.map_sum_le, mul_le_one']) (by simp_all (maxDischargeDepth := 3) [← hc,
    ← sum_sub_distrib, ← mul_sub_one, v.map_sum_lt, mul_lt_of_le_one_of_lt])).imp fun _ ⟨k, h⟩ ↦
    ⟨k, Units.ext (h ▸ fixed_sum (.comp (.mulLeft s.1) σ.mapMatrix.toAddMonoidHom) _ (by aesop) :)⟩
```

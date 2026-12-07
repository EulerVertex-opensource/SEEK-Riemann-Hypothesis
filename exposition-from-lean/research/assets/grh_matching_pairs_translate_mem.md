---
type: lemma
title: "Preservation of matching pairs under determinant-twisted translation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_matching_pairs, grh_local_section, grh_semilocal_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "matchingPairs.translate_mem"
  module: "New.Exchange.BlockPartners"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/BlockPartners.lean"
  lines: "46-51"
  statement_hash: "5f348307da9e"
  proof_hash: "23dd9ef1a0a4"
---

## Statement

Let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md), let $`a,b,n`$ be finite index sets, let $`\chi`$ be a multiplicative character of $`F`$ with values in $`\mathbb C`$, and let $`e:b\sqcup a\xrightarrow{\sim}n`$ be a bijection. Write $`M_{i,j}(F)`$ for the matrices with rows indexed by $`i`$ and columns indexed by $`j`$. For $`k\in\mathrm{GL}_n(F)`$, let $`X_k\in M_{a,n}(F)`$ consist of the rows of $`k^{-1}`$ indexed by $`e(a)`$ and let $`Y_k\in M_{n,b}(F)`$ consist of the columns of $`k`$ indexed by $`e(b)`$, each indexed through its respective summand of $`e`$.

For $`d=a`$ or $`b`$ and $`Z\in M_{n,d}(F)`$, write $`\mathsf L_{\chi,Z}`$ for the [local section functional](../definitions/grh_local_section.md). Its value on a function $`H:M_{n,d}(F)\to\mathbb C`$ is $`\ell_{d,n}(u\mapsto\chi(\det u)H(Zu))`$, where $`u\in\mathrm{GL}_d(F)`$ and $`\ell_{d,n}`$ is the complex-linear functional selected by the common coset representatives for primitive matrix products for these index sets.

Suppose $`(\Phi,\Psi)\in\mathcal M_{\chi,e}`$, the space of [matching Schwartz–Bruhat pairs](../definitions/grh_matching_pairs.md), with $`\Phi:M_{a,n}(F)\to\mathbb C`$ and $`\Psi:M_{n,b}(F)\to\mathbb C`$. This means that both functions are locally constant and compactly supported, that $`X^{\mathsf T}`$ has a left inverse whenever $`\Phi(X)\ne0`$, that $`Y`$ has a left inverse whenever $`\Psi(Y)\ne0`$, and that for every $`k\in\mathrm{GL}_n(F)`$,

```math
\mathsf L_{\chi,X_k^{\mathsf T}}(\Phi\circ\mathsf T)
=\chi(\det k)\mathsf L_{\chi,Y_k}(\Psi),
```

where $`\mathsf T`$ denotes matrix transpose. Then for every $`g\in\mathrm{GL}_n(F)`$, the pair $`(\Phi_g,\Psi_g)`$ also belongs to $`\mathcal M_{\chi,e}`$, where

```math
\Phi_g(X)=\chi(\det g)\Phi(Xg),\qquad
\Psi_g(Y)=\Psi(g^{-1}Y).
```

## Proof

The maps $`X\mapsto Xg`$ and $`Y\mapsto g^{-1}Y`$ are homeomorphisms with inverses $`X\mapsto Xg^{-1}`$ and $`Y\mapsto gY`$. All four maps are continuous because each entry is a finite sum of products in the topological ring $`F`$. Pullback along either homeomorphism preserves local constancy and compact support. For compact support, the homeomorphism identifies the closure of the nonzero locus of the pullback with the closure of the original nonzero locus. Multiplication by the scalar $`\chi(\det g)`$ preserves local constancy and can only shrink the nonzero locus.

If $`\Phi_g(X)\ne0`$, there is a matrix $`P`$ with $`P(Xg)^{\mathsf T}=I_a`$. Since $`(Xg)^{\mathsf T}=g^{\mathsf T}X^{\mathsf T}`$, the matrix $`Pg^{\mathsf T}`$ is a left inverse of $`X^{\mathsf T}`$. If $`\Psi_g(Y)\ne0`$, there is a matrix $`Q`$ with $`Q(g^{-1}Y)=I_b`$, so $`Qg^{-1}`$ is a left inverse of $`Y`$. These are the support conditions in $`\mathcal M_{\chi,e}`$.

Fix $`k\in\mathrm{GL}_n(F)`$ and put $`h=g^{-1}k`$. Since $`h^{-1}=k^{-1}g`$, selecting the rows indexed by the $`a`$-summand gives $`X_h=X_kg`$. Selecting the columns indexed by the $`b`$-summand gives $`Y_h=g^{-1}Y_k`$, by first-block column selection commuting with left multiplication, with left factor $`g^{-1}`$. For every $`u\in\mathrm{GL}_a(F)`$ and $`v\in\mathrm{GL}_b(F)`$, transpose reversal and associativity give

```math
\begin{aligned}
(\Phi_g\circ\mathsf T)(X_k^{\mathsf T}u)
&=\chi(\det g)\Phi(u^{\mathsf T}X_kg)
=\chi(\det g)(\Phi\circ\mathsf T)(X_h^{\mathsf T}u),\\
\Psi_g(Y_kv)&=\Psi((g^{-1}Y_k)v)=\Psi(Y_hv).
\end{aligned}
```

Multiplying these pointwise identities by the respective character weights $`\chi(\det u)`$ and $`\chi(\det v)`$ and applying the corresponding linear functionals yields

```math
\mathsf L_{\chi,X_k^{\mathsf T}}(\Phi_g\circ\mathsf T)
=\chi(\det g)\mathsf L_{\chi,X_h^{\mathsf T}}(\Phi\circ\mathsf T),\qquad
\mathsf L_{\chi,Y_k}(\Psi_g)=\mathsf L_{\chi,Y_h}(\Psi).
```

The original matching identity at $`h`$ gives

```math
\begin{aligned}
\mathsf L_{\chi,X_k^{\mathsf T}}(\Phi_g\circ\mathsf T)
&=\chi(\det g)\chi(\det h)\mathsf L_{\chi,Y_h}(\Psi)\\
&=\chi(\det k)\mathsf L_{\chi,Y_k}(\Psi_g),
\end{aligned}
```

because $`gh=k`$ and both the determinant and $`\chi`$ are multiplicative. The identity holds for every $`k`$, which completes the membership proof.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/BlockPartners.lean#L46-L51)

```lean
lemma matchingPairs.translate_mem {p} (h : p ∈ matchingPairs χ e) (g : GL n F) :
  (χ g.1.det • (p.1 <| · * g.1), (p.2 <| g⁻¹.1 * ·)) ∈ matchingPairs χ e := ⟨⟨(schwartzBruhat
  _).smul_mem _ (schwartzBruhat.comp h.1.1 (· * g.2) fun _ ↦ .imp' (· * g.1ᵀ) (by simp
  [← transpose_mul])), schwartzBruhat.comp h.1.2 (g.1 * ·) fun _ ↦ .imp' (· * g.2) (by simp)⟩, by
  simpa [↓funext_iff, mul_add, localSection, Pi.mul_def, ← mul_firstCols, ← mul_assoc, ← map_mul,
    ← det_mul] using! congr(χ g.det • $(h.2) ∘ (g⁻¹ * ·))⟩
```

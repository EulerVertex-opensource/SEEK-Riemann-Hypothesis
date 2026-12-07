---
type: lemma
title: "Multiplication of terms over matching double coset classes"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_terms_over, grh_filling_2, grh_filling_classes, grh_g_res, grh_rat_to_fin, grh_incl_h_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.termsOver.mul"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "66-67"
  statement_hash: "4d1e41bc8ff5"
  proof_hash: "e1d8ce2461b9"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak{s}`$ be a shape, consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak{s}`$.

Write $`G=G_S(E)`$ for the group of matrices over $`E`$ preserving the form with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$. Write $`\mathcal C_S`$ for the [double coset set](../definitions/grh_filling_classes.md) of the finite adelic unitary group of the identity form on $`\kappa`$, with the finite image of its $`E`$-rational group on the left and the column level of $`S`$ on the right. Write $`\mathsf G_S`$ for the [product](../definitions/grh_g_res.md), over $`i\in\{0,1\}`$ and $`w\in\mathcal P_i`$, of the general linear groups over the residue fields at $`w`$, with matrices indexed by the basis of the full form. Multiplication in $`\mathsf G_S`$ is componentwise.

Let $`K^{\mathrm{lat}}`$ be the lattice stabilizer, the subgroup of the finite adelic unitary group $`G^{\mathrm{lat}}_f`$ in the lattice basis consisting of matrices whose entries and inverse entries are integral at every finite place. Let $`\mathrm{red}:K^{\mathrm{lat}}\to\mathsf G_S`$ be the entrywise reduction at the chosen places, and let $`\gamma\mapsto\gamma_f`$ be the [finite adelic map](../definitions/grh_rat_to_fin.md) $`G\to G^{\mathrm{lat}}_f`$ in the lattice basis. For $`a\in\mathcal C_S`$, let $`h_a`$ be the image in $`G^{\mathrm{lat}}_f`$ of the fixed representative of $`a`$ under the [finite adelic inclusion](../definitions/grh_incl_h_fin.md). For $`a,a'\in\mathcal C_S`$ and $`r\in\mathsf G_S`$, write $`\mathcal T(a,r,a')`$ for the [set of terms](../definitions/grh_terms_over.md) over $`(a,r,a')`$. Thus $`\eta\in\mathcal T(a,r,a')`$ means that some $`k\in K^{\mathrm{lat}}`$ satisfies $`\mathrm{red}(k)=r`$ and $`k=h_a^{-1}\eta_fh_{a'}`$ in $`G^{\mathrm{lat}}_f`$.

For every $`c\in\mathcal C_S`$, $`s\in\mathsf G_S`$, $`c'\in\mathcal C_S`$, $`t\in\mathsf G_S`$, $`c''\in\mathcal C_S`$, and $`\gamma,\delta\in G`$, if $`\gamma\in\mathcal T(c,s,c')`$ and $`\delta\in\mathcal T(c',t,c'')`$, then $`\gamma\delta\in\mathcal T(c,st,c'')`$.

## Proof

Choose witnesses $`k,\ell\in K^{\mathrm{lat}}`$ for the two memberships. They satisfy $`\mathrm{red}(k)=s`$, $`\mathrm{red}(\ell)=t`$, $`k=h_c^{-1}\gamma_fh_{c'}`$, and $`\ell=h_{c'}^{-1}\delta_fh_{c''}`$.

Since $`K^{\mathrm{lat}}`$ is a subgroup, $`k\ell\in K^{\mathrm{lat}}`$. The map $`\mathrm{red}`$ is a homomorphism, so $`\mathrm{red}(k\ell)=\mathrm{red}(k)\mathrm{red}(\ell)=st`$. In the finite adelic group, associativity and cancellation at the common class $`c'`$ give

```math
\begin{aligned}
k\ell
&=\bigl(h_c^{-1}\gamma_fh_{c'}\bigr)\bigl(h_{c'}^{-1}\delta_fh_{c''}\bigr)\\
&=h_c^{-1}\gamma_f\bigl(h_{c'}h_{c'}^{-1}\bigr)\delta_fh_{c''}\\
&=h_c^{-1}(\gamma\delta)_fh_{c''}.
\end{aligned}
```

The last equality uses multiplicativity of the homomorphism $`\gamma\mapsto\gamma_f`$. Thus $`k\ell`$ has reduction $`st`$ and equals the term position of $`\gamma\delta`$ from $`c`$ to $`c''`$. It is the required witness for $`\gamma\delta\in\mathcal T(c,st,c'')`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L66-L67)

```lean
lemma termsOver.mul : γ ∈ S.termsOver c s c' → δ ∈ S.termsOver c' t c'' →
  γ * δ ∈ S.termsOver c (s * t) c'' | ⟨k, _⟩ => .imp' (k * ·) (by aesop)
```

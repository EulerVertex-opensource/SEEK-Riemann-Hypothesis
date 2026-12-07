---
type: lemma
title: "The source mixed term of a Levi element"
status: draft
source:
  kind: note
depends_on: [grh_gap_hom_source_zero_term_pair_weil, grh_on_hom_mul_vec, grh_space_omega_u3f1]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_aut_char, grh_g, grh_g_mat, grh_splitting_levi, grh_splitting_zero_term, grh_heis_rep, grh_mat_to_vec, grh_space_hom, grh_pair_weil, grh_upsilon_u1, grh_space_char]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.sourceTerm_levi"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "325-328"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md). Let $`V`$, $`V_0`$ and $`T`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) for $`(E,n,s)`$, $`(E,n_0,s_0)`$ and $`(E,n',s')`$, let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md) with [Levi homomorphism](../definitions/grh_splitting_levi.md) $`m_D`$, and let $`a,b\in\widehat{[U(1)]}`$ be [characters of the norm-one adeles](../definitions/grh_aut_char.md). For an adelic matrix $`x\in\mathrm{Mat}_{n'\times p}(\mathbb A_E)`$ and $`f\in\mathcal S(\mathrm{Hom}(V,T))`$ write $`f[x]_{D,T}=Z_{\mathrm{Hom}(D,T)}\bigl(\varrho(\mathrm{vec}(x\tilde k^\vee))f\bigr)`$, where $`Z_{\mathrm{Hom}(D,T)}`$ is the [zero term](../definitions/grh_splitting_zero_term.md) of the splitting of the [Hom space](../definitions/grh_space_hom.md) induced by $`D`$ on the source, $`\varrho`$ the [Heisenberg representation](../definitions/grh_heis_rep.md), $`\mathrm{vec}`$ the [matrix-to-vector map](../definitions/grh_mat_to_vec.md), and $`\tilde k^\vee`$ the $`k`$-coordinate matrix of $`D`$. Then for every $`m\in\mathrm{GL}_p(\mathbb A_E)`$, $`g_0\in G(E,s_0)`$, $`h\in G(E,s')`$ (the [adelic unitary groups](../definitions/grh_g.md)), $`x`$ and $`f`$,

```math
\Bigl(\omega_{a\,\upsilon_{U(1)}^{|p|},\,b}\bigl(m_D(m,g_0),h\bigr)f\Bigr)[x]_{D,T}
=\chi_{b,|n'|}(\det m)^{-1}\Bigl(\sqrt{|\det m|_{\mathbb A}}\Bigr)^{|n'|}\,\omega_{a,b}(g_0,h)\Bigl(f\bigl[h^{-1}x\,m\bigr]_{D,T}\Bigr),
```

where $`h^{-1}`$ stands for its [adelic matrix](../definitions/grh_g_mat.md), $`\omega_{a,b}`$ is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md), $`\upsilon_{U(1)}`$ the [restricted splitting character](../definitions/grh_upsilon_u1.md), $`\chi_{b,k}`$ the [twisted base change](../definitions/grh_space_char.md) of $`b`$, and $`|\cdot|_{\mathbb A}`$ the idèle module.

## Proof

Put $`g=m_D(m,g_0)`$, with adelic matrix $`M=\tilde k\,m\,C_k+\tilde\iota\,g_0\,C_i+\tilde\ell\,(m^{-1})^*C_l`$ as in the definition of the [Levi homomorphism](../definitions/grh_splitting_levi.md), where $`C_k=\tilde k^\vee`$. The splitting relations give $`C_k\tilde k=1`$, $`C_i\tilde\iota=1`$, $`C_l\tilde\ell=1`$, and all other products $`C_\bullet\tilde\bullet`$ vanish (they are the frame relations $`l^*Jk=1`$, $`i^*Ji=J_0`$, $`k^*Jk=l^*Jl=i^*Jk=i^*Jl=0`$ written in the adelic frames). Hence

```math
M\tilde k=\tilde k\,m,\qquad J_{s_0,\mathbb A}\,\tilde\iota^{*}J_{s,\mathbb A}\,M\tilde\iota=C_iM\tilde\iota=g_0,\qquad \tilde k^\vee M=m\,\tilde k^\vee .
```

Let $`F=\omega_{a\upsilon_{U(1)}^{|p|},b}(g,h)f`$. Set $`H=\mathrm{Hom}(V,T)`$ and let $`A=\rho_{\mathrm{Hom}}(g,h)`$ be the adelic unitary element acting on $`H`$. By the [adelic unitary action on Hom matrices](grh_on_hom_mul_vec.md), $`A`$ sends $`U`$ to $`hUM^{-1}`$ in matrix coordinates. Thus for $`z=\mathrm{vec}(x\tilde k^\vee)`$ we have $`A^{-1}z=\mathrm{vec}(h^{-1}x\tilde k^\vee M)`$. Applying [Weil covariance](grh_space_omega_u3f1.md) on $`\mathcal S(H)`$ at $`A^{-1}z`$ gives $`\varrho(z)\omega_H(A)f=\omega_H(A)\varrho(A^{-1}z)f`$. The pair Weil operator is $`\omega_H(A)`$ multiplied by the determinant character, and $`\varrho(z)`$ is complex-linear. Multiplying the covariance identity by this scalar gives $`\varrho(\mathrm{vec}(x\tilde k^\vee))F=\omega_{a\upsilon_{U(1)}^{|p|},b}(g,h)\,\varrho(\mathrm{vec}(h^{-1}x\tilde k^\vee M))f`$, and $`h^{-1}x\tilde k^\vee M=(h^{-1}xm)\tilde k^\vee`$ by the last identity. The first two identities are the hypotheses of [the zero term of the induced splitting on the source](grh_gap_hom_source_zero_term_pair_weil.md) for $`(g,g_0,m)`$. Applying $`Z_{\mathrm{Hom}(D,T)}`$ and that result gives

```math
F[x]_{D,T}=\chi_{b,|n'|}(\det m)^{-1}\Bigl(\sqrt{|\det m|_{\mathbb A}}\Bigr)^{|n'|}\,\omega_{a,b}(g_0,h)\,Z_{\mathrm{Hom}(D,T)}\bigl(\varrho(\mathrm{vec}((h^{-1}xm)\tilde k^\vee))f\bigr),
```

and the last zero term is $`f[h^{-1}xm]_{D,T}`$.

## Formalization

```lean
lemma sourceTerm_levi g₀ h x f :
  D.sourceTerm T x (pairWeil V T (a * upsilonU1 ^ card p) b (D.levi (m, g₀), h) f) =
  (((b.spaceChar (card n')).1 m.det).1⁻¹ * √(ideleAbs m.det) ^ card n') • pairWeil _ T a b (g₀, h)
  (D.sourceTerm T (h⁻¹.mat * x * m.1) f) :=
```

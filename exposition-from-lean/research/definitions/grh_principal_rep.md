---
type: definition
title: "Residue-group representation on principal-level forms"
status: draft
depends_on: [grh_data_g, grh_principal_forms, grh_level_rep, grh_row_index, grh_space_2, grh_chosen_place, grh_data_chosen, grh_bessel_index, grh_data_shape, grh_type_kernel, grh_param_w, grh_level_of_2, grh_lift_residue, grh_is_conj_apart, grh_parameters_2, grh_parameters_k, grh_data_2, grh_data_e, grh_pi_g_bar]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.principalRep"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "111-111"
  statement_hash: "444c775c091b"
  proof_hash: "3ebd366afedc"
uses_definitions: []
---

## Statement

For parameters $`P`$, admissible data $`D`$ for $`P`$ with CM field $`E`$, a sign function $`\varepsilon`$ on the [row index set](grh_row_index.md) $`I_Y`$, and a [Hermitian space with an adelic point](grh_space_2.md) $`V`$ over $`E`$ on $`I_Y`$ with signs $`\varepsilon`$, we write $`\rho_{D,V}`$ for the complex representation on the principal-level forms of $`V`$ obtained by restricting the form representation to chosen lifts of residue-group elements.

Write
```math
I=\bigsqcup_i\mathcal P_i,\qquad
\mathsf G=\prod_{x\in I}\mathrm{GL}_{I_Y}\bigl(k_{w(x)}\bigr),
```
the [product of general linear groups at the chosen places](grh_data_g.md). Here $`\mathcal P_i`$ is the set of [chosen places above](grh_chosen_place.md) $`g_i`$, $`w(x)=w`$ is the [underlying finite place](grh_data_chosen.md) of $`x=(i,w)`$, $`\mathbf w=(w(x))_{x\in I}`$, $`I_Y=I_{\mathrm{Bessel}}`$ is the [Bessel basis index set](grh_bessel_index.md) of the [shape](grh_data_shape.md) attached to $`D`$, and $`k_w`$ is the residue field of the valuation ring $`\mathcal O_w`$. Set
```math
e=e_{l_W,\varepsilon},\qquad
R=R_{V,e},\qquad
K=K(\mathbf w,\{1\}),
```
the [type kernel](grh_type_kernel.md) of the [doubled row parameter](grh_param_w.md) $`l_W`$, the finite-adelic right translation on forms of type $`e`$, and the [level subgroup](grh_level_of_2.md). Here $`\{1\}`$ denotes the trivial subgroup of $`\mathsf G`$. The representation space is the complex subspace of [principal-level forms](grh_principal_forms.md)
```math
M=\mathcal F_D(V)
 =\{v\in\mathcal A(V,e):\ \forall h\in K,\ R(h)v=v\}.
```
Thus the character used in defining this level space is the trivial character, composed with the reduction $`K\to\{1\}`$.

Before using the chosen-lift and level-space representation constructions, we verify that $`I=\bigsqcup_{i\in\{0,1\}}\mathcal P_i`$ is finite and that the family $`\mathbf w=(w(x))_{x\in I}`$ is [conjugate-apart](grh_is_conj_apart.md): $`\mathbf w`$ is injective and $`\overline{w(x)}\ne w(y)`$ for all $`x,y\in I`$ (including $`x=y`$, so no chosen place is self-conjugate). Let $`P=(N_0,d)`$ be the [admissible parameters](grh_parameters_2.md), $`K(P)=\mathbb Q(\mathrm{i}\sqrt d)`$ the [quadratic field](grh_parameters_k.md) of $`P`$, $`D`$ the [admissible data](grh_data_2.md) with [CM field](grh_data_e.md) $`E`$, $`\iota\colon\mathcal O_{K(P)}\to\mathcal O_E`$ the canonical ring map, and $`c_E`$ complex conjugation on $`E`$. For each $`i\in\{0,1\}`$, every $`w\in\mathcal P_i`$ corresponds to a nonzero prime ideal $`\mathfrak p_w\subseteq\mathcal O_E`$ containing both the [complex conjugate of the image](grh_pi_g_bar.md) of $`\pi_G`$, $`\overline{\pi_G}=c_E(\iota(\pi_G))`$, and the image of the rational prime $`g_i`$. Since $`E`$ has characteristic $`0`$ and $`g_i\ne 0`$, only finitely many prime ideals of the Dedekind domain $`\mathcal O_E`$ lie above $`g_i`$; hence each $`\mathcal P_i`$ is finite, and so $`I`$ is finite. Moreover, if $`x=(i,w)`$ and $`y=(j,w')`$ in $`I`$ satisfy $`w(x)=w(y)`$, then $`\mathfrak p_w`$ contains both $`g_i`$ and $`g_j`$. By admissibility of $`D`$, $`g_0`$ and $`g_1`$ are distinct rational primes; if $`i\ne j`$, then $`\gcd(g_i,g_j)=1`$, so Bézout's identity yields $`1\in\mathfrak p_w`$, contradicting that $`\mathfrak p_w`$ is prime. Thus $`i=j`$ and $`x=y`$, so $`\mathbf w`$ is injective.

Next, suppose for contradiction that $`\overline{w(x)}=w(y)`$ for some $`x=(i,w)`$ and $`y=(j,w')`$ in $`I`$, so $`w'=\overline{w}`$ (this includes the self-conjugate case $`x=y`$). Write $`c_K`$ for complex conjugation on $`\mathcal O_{K(P)}`$ and $`\mathfrak q=\iota^{-1}(\mathfrak p_w)\subseteq\mathcal O_{K(P)}`$ for the contraction of $`\mathfrak p_w`$ to $`\mathcal O_{K(P)}`$. Since $`\mathfrak p_w`$ is a prime ideal of $`\mathcal O_E`$ containing $`g_i`$ and $`\mathrm{char} K(P)=0`$, $`\mathfrak q`$ is a nonzero prime ideal of $`\mathcal O_{K(P)}`$ containing $`g_i`$. Since embeddings of CM fields commute with complex conjugation (both the imaginary quadratic field $`K(P)`$ and $`E`$ are CM fields), $`c_E`$ restricts along $`\iota`$ to $`c_K`$, so $`\overline{\pi_G}=c_E(\iota(\pi_G))=\iota(c_K(\pi_G))`$. From $`w\in\mathcal P_i`$ we have $`\iota(c_K(\pi_G))=\overline{\pi_G}\in\mathfrak p_w`$, hence $`c_K(\pi_G)\in\mathfrak q`$. From $`\overline{w}\in\mathcal P_j`$ we have $`\overline{\pi_G}\in\mathfrak p_{\overline{w}}=\{a\in\mathcal O_E:c_E(a)\in\mathfrak p_w\}`$, so $`\iota(\pi_G)=c_E(\overline{\pi_G})\in\mathfrak p_w`$, hence $`\pi_G\in\mathfrak q`$. By admissibility of $`D`$, $`\pi_G\,c_K(\pi_G)=g_0g_1`$ in $`\mathcal O_{K(P)}`$, so $`g_0g_1\in\mathfrak q^2`$, and the normalized discrete valuation $`v_{\mathfrak q}`$ on $`\mathcal O_{K(P)}`$ at $`\mathfrak q`$ satisfies $`v_{\mathfrak q}(g_0g_1)\ge 2`$. On the other hand, the other level prime $`g_{1-i}`$ is distinct from $`g_i`$, so $`\gcd(g_i,g_{1-i})=1`$; since $`g_i\in\mathfrak q`$, Bézout's identity gives $`g_{1-i}\notin\mathfrak q`$, hence $`v_{\mathfrak q}(g_{1-i})=0`$. Furthermore, $`18480\mid N_0`$, $`N_0\mid 2(d+1)`$, and $`N_0\nmid(d+1)`$ by admissibility of $`P`$; since $`16\mid 18480\mid N_0`$, we have $`4\mid(N_0/2)\mid(d+1)`$, so $`d\equiv 3\pmod 4`$ and $`-d\equiv 1\pmod 4`$. Because $`d`$ is prime (hence squarefree) and $`-d\equiv 1\pmod 4`$, the discriminant of $`K(P)=\mathbb Q(\mathrm{i}\sqrt d)`$ is $`-d`$. By admissibility of $`D`$, $`g_i`$ is prime and $`g_i\equiv 1\pmod{N_1 d}`$, whence $`g_i\equiv 1\pmod d`$; if $`g_i\mid d`$, then $`g_i\mid(g_i-1)`$ and hence $`g_i\mid 1`$, contradicting primality of $`g_i`$. Thus $`g_i`$ does not divide the discriminant $`-d`$, so $`g_i`$ is unramified in $`K(P)/\mathbb Q`$ and $`v_{\mathfrak q}(g_i)=1`$. Therefore $`v_{\mathfrak q}(g_0g_1)=v_{\mathfrak q}(g_i)+v_{\mathfrak q}(g_{1-i})=1`$, contradicting $`v_{\mathfrak q}(g_0g_1)\ge 2`$. Hence $`\overline{w(x)}\ne w(y)`$ for all $`x,y\in I`$, so $`\mathbf w`$ is conjugate-apart.

The definition is the monoid homomorphism
```math
\rho_{D,V}:\mathsf G\longrightarrow\mathrm{End}_{\mathbb C}(M),\qquad
\bigl(\rho_{D,V}(g)\bigr)(v)
 =R\bigl(\widetilde g_{\mathbf w}\bigr)v.
```
The lift $`\widetilde g_{\mathbf w}`$ is the [chosen lift](grh_lift_residue.md) of $`g`$ in the integral subgroup $`K_0(E,I_Y)`$, viewed in the finite adelic group when applying $`R`$; the resulting linear operator is restricted to $`M`$. This is precisely the [representation on a level space](grh_level_rep.md) $`\rho^{\mathrm{lev}}_\phi`$ with $`\phi`$ the identity homomorphism on $`\mathsf G`$, the trivial subgroup $`H=\{1\}`$, and the trivial character $`\chi=1`$ (for which the normalization and character-invariance condition holds trivially). Its representation conventions are $`\rho_{D,V}(1)=\mathrm{id}_M`$ and $`\rho_{D,V}(gh)=\rho_{D,V}(g)\circ\rho_{D,V}(h)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L111-L111)

```lean
def principalRep : Representation ℂ D.G (D.principalForms V) := levelRep _ _ (.id _) (by simp)
```

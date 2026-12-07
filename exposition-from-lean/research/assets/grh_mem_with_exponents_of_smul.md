---
type: lemma
title: "Saturation of the exponent submodule under scalars not divisible by any Frobenius iterate of the chart element"
status: draft
source:
  kind: note
depends_on: [grh_mem_letter_part_iff_letter_proj, grh_mul_mem_hodge_fil_iff_of_not_frob_e_dvd]
uses_definitions: [grh_kisin_loc_ainf, grh_with_exponents, grh_frob_e, grh_kisin_ainf, grh_step_back, grh_letter_proj, grh_letter_part, grh_jump_lattice_value_at, grh_jump_lattice, grh_kummer_chart_coeffs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.mem_withExponents_of_smul"
  module: "New.Lift.ExponentLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentLattices.lean"
  lines: "147-150"
  statement_hash: "0bf62aa42237"
  proof_hash: "7522a2248d04"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j_\Gamma\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ of open image, and fix a Kummer chart $`k`$ for this data. Let $`O`$ be coefficient data for $`k`$ and $`L`$ a jump lattice over $`O`$. Write $`T`$ for the underlying module of $`L`$ and set $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$, with $`A_{\inf}=W(O^\flat)`$ acting on the first factor. For each $`a\in\mathbb N`$, view the [Frobenius iterate](../definitions/grh_frob_e.md) $`\varphi^a(E)`$ of the chart element in $`A_{\inf}`$.

Write $`\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ for the [saturated Kisin module](../definitions/grh_kisin_loc_ainf.md) in $`M`$. Thus $`x\in \mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ if some finite product of the $`\varphi^a(E)`$, allowing the empty product, sends $`x`$ into the [Kisin module](../definitions/grh_kisin_ainf.md) $`\mathfrak M_{\inf}(L)`$. The letters of $`k`$ are the elements of $`\mathbb F_{p^f}^{\times}`$ for the chart degree $`f`$. Write $`i^{p^{-a}}`$ for the letter $`a`$ [steps back](../definitions/grh_step_back.md) from $`i`$ under $`i\mapsto i^p`$, let $`\mathrm{pr}_i`$ be the [letter projection](../definitions/grh_letter_proj.md), and let $`U_j\subseteq\mathbb Z`$ be the finite jump set of $`L`$ at a letter $`j`$. A form of type $`u\in\mathbb Z`$ at a letter $`j`$ is an $`A_{\inf}`$-linear map $`\mu\colon M\to B_{\mathrm{dR}}`$ such that $`\mu(1\otimes\rho(g)v)=j_\Gamma(g)\cdot\mu(1\otimes v)`$ for every $`v\in T`$ and $`g\in\Gamma'`$, where $`\rho`$ is the representation of $`L`$, $`\Gamma'`$ is the subgroup in the chart, and $`j_\Gamma`$ denotes the given homomorphism to $`G_p`$. It also satisfies $`\mu(\mathrm{pr}_j(1\otimes v))\in t^{-u}B_{\mathrm{dR}}^+`$ for every $`v\in T`$.

Fix a letter $`i`$ and a function $`c\colon\mathbb N\times\mathbb Z\to\mathbb Z`$. The [letter submodule with prescribed de Rham exponents](../definitions/grh_with_exponents.md) $`X^c_i(L)`$ consists of the $`x\in \mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ in the $`\zeta`$-eigenspace [↗](../definitions/grh_letter_part.md) $`M^{\zeta=[i]}`$ for the Teichmüller lift $`[i]`$ of $`i`$ such that, for every $`a\in\mathbb N`$, every $`u\in U_{i^{p^{-a}}}`$, and every form $`\mu`$ of type $`u`$ at $`i^{p^{-a}}`$,

```math
\mu(\varphi^{-a}x)\in t^{c(a,u)}B_{\mathrm{dR}}^+.
```

For $`x\in M`$ and $`r\in A_{\inf}`$, assume $`\varphi^a(E)\nmid r`$ in $`A_{\inf}`$ for every $`a\in\mathbb N`$, and assume $`x\in \mathfrak M_{\inf}^{\mathrm{loc}}(L)`$. If $`r\cdot x\in X^c_i(L)`$, then $`x\in X^c_i(L)`$.

## Proof

The hypothesis $`x\in \mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ gives the first membership condition. Since $`\varphi^0(E)\mid 0`$, the nondivisibility hypothesis at $`a=0`$ gives $`r\ne 0`$. By [the description of the letter part as the fixed submodule of the letter projection](grh_mem_letter_part_iff_letter_proj.md), the letter condition on $`r\cdot x`$ gives $`\mathrm{pr}_i(r\cdot x)=r\cdot x`$. The projection is $`W(C^\flat)`$-linear and hence $`A_{\inf}`$-linear for the scalar action through $`A_{\inf}\to W(C^\flat)`$. Thus $`r\cdot(\mathrm{pr}_i(x)-x)=0`$. The [jump lattice](../definitions/grh_jump_lattice.md) gives a finite free $`O`$-module $`T`$, and the [coefficient datum](../definitions/grh_kummer_chart_coeffs.md) makes $`O`$ finite free over $`\mathbb Z_p`$. Thus $`T`$ has a finite $`\mathbb Z_p`$-basis, which identifies $`M=W(C^\flat)\otimes_{\mathbb Z_p}T`$ with a finite direct sum of copies of $`W(C^\flat)`$. The map $`A_{\inf}\to W(C^\flat)`$ applies the inclusion $`O^\flat\hookrightarrow C^\flat`$ to each Witt coordinate, so the image of $`r`$ is nonzero. Since $`W(C^\flat)`$ is a domain, multiplication by this image is injective on each summand. Cancelling $`r`$ gives $`\mathrm{pr}_i(x)=x`$. The same projection criterion gives the letter condition on $`x`$.

Now fix $`a\in\mathbb N`$, $`u\in U_{i^{p^{-a}}}`$, and a form $`\mu`$ of type $`u`$ at $`i^{p^{-a}}`$. Put $`v=\mu(\varphi^{-a}x)`$ and let $`s_a=\varphi^{-a}(r)\in B_{\mathrm{dR}}`$ be the image of $`r`$ under the inverse Frobenius map into $`B_{\mathrm{dR}}`$. The semilinearity of the [evaluation](../definitions/grh_jump_lattice_value_at.md) $`\mu\circ\varphi^{-a}`$ gives

```math
\mu\bigl(\varphi^{-a}(r\cdot x)\bigr)=s_a v.
```

The exponent condition on $`r\cdot x`$ gives $`s_a v\in t^{c(a,u)}B_{\mathrm{dR}}^+`$. Apply [the preservation of the filtration under powers of an inverse Frobenius image](grh_mul_mem_hodge_fil_iff_of_not_frob_e_dvd.md) with the hypothesis $`\varphi^a(E)\nmid r`$, filtration index $`c(a,u)`$, and integer power $`1`$. Since $`s_a^1=s_a`$, the equivalence gives $`v\in t^{c(a,u)}B_{\mathrm{dR}}^+`$. This proves the required condition for every such $`a`$, $`u`$, and $`\mu`$. Together with the localization and letter conditions, it gives the claimed membership.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/ExponentLattices.lean#L147-L150)

```lean
/-- Saturation: let r in A_inf be prime to φ^a E for all a, and let x lie in
`Lift.KummerChart.JumpLattice.kisinLocAinf`. If rx has exponents c at the letter i, then so does
x. -/
lemma mem_withExponents_of_smul {r} (hr : ∀ a, ¬(k.frobE a).1 ∣ r) (hx : x ∈ kisinLocAinf) (H :
  r • x ∈ withExponents i c) :
  x ∈ withExponents i c := by simp_all [withExponents, mem_letterPart_iff_letterProj,
  (by aesop : r ≠ 0), zpow_one (phiInvToBdR _ r) ▸ mul_mem_hodgeFil_iff_of_not_frobE_dvd (hr _) 1]
```

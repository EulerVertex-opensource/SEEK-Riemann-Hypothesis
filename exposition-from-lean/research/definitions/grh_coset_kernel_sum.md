---
type: definition
title: "Coset kernel sum of an auxiliary pair at a row-fixing level"
status: draft
depends_on: [grh_cm_type_2, grh_aux_pair_2, grh_aut_char, grh_level_modulus, grh_row_fixing_level, grh_std_class_sum, grh_mod_kernel, grh_std_space_2, grh_char_of_tame_part, grh_letter_poly, grh_weyl_index, grh_g, grh_aux_pair_a, grh_incl_matrix, grh_level_places, grh_space_gamma_f, grh_weil_data]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "cosetKernelSum"
  module: "New.Rows.MemberKernels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/MemberKernels.lean"
  lines: "218-221"
uses_definitions: [grh_mod_kernel_i]
---

## Statement

Let $`E`$ be a CM number field with a [CM type](grh_cm_type_2.md) and Weil data, $`r,n,m`$ finite index sets, $`c`$ an index set, and $`O`$ an [auxiliary pair](grh_aux_pair_2.md) for $`(E,r,n)`$ with signed space $`W`$ (signs $`\varepsilon_O`$ on $`r`$), ordering $`\mathrm{ord}_O`$, plus column counts $`k^+_O`$, and tame residue characters $`(\psi_w)_w`$. Put $`a_O=(\upsilon|_{U(1)(\mathbb A)})^{\#\{i\in r:\varepsilon_O(i)=-1\}}`$, where $`\upsilon`$ is the splitting character supplied by the Weil data. Let $`b`$ be a [character of the norm-one adeles](grh_aut_char.md). Let $`M`$ and $`\mathfrak q`$ be the products of the primes at the chosen and at the twist places of $`O`$, $`\mathfrak m_O(2)`$ the [level modulus](grh_level_modulus.md) with ideal $`M^2\mathfrak q`$, $`R_1=\mathcal O_E/M^2\mathfrak q`$, $`R_0=\mathcal O_E/M^2`$ and $`\pi:R_1\to R_0`$ the quotient map (entrywise on matrices). For an injection $`e`$ let $`\mathrm{Inc}(e)`$ be the matrix whose column $`x`$ is the standard basis vector at $`e(x)`$.

Fix $`w\in\mathrm{Mat}_{c\times m}(R_0)`$, an injection $`e:r\hookrightarrow m`$, and a function $`y:G_f(m)\to\mathbb C^{I_{m,k^+_O}}`$ (with $`I_{m,k^+_O}`$ the [Weyl index set](grh_weyl_index.md)).

*Column datum.* Let $`\chi=\prod_{w\mid\mathfrak m_O(2)}\psi_w`$ be the [character of the tame part](grh_char_of_tame_part.md) on $`R_1`$. The column datum of $`(w,e)`$ is the function on $`\mathrm{Mat}_{m\times r}(R_1)`$
```math
\Psi_{w,e}(\sigma)=\begin{cases}\chi\bigl(\det\sigma[e,\mathrm{id}]\bigr),& w\,\pi(\sigma)=w\mathrm{Inc}(e),\\ 0,&\text{otherwise},\end{cases}
```
where $`\sigma[e,\mathrm{id}]`$ is indexed by $`r\times r`$ and has entry $`\sigma_{e(i),j}`$ at $`(i,j)`$.

*Definition.* For each double coset $`d`$, let $`h_d`$ be the representative fixed for the standard class sum, and put $`\Gamma_d=\Gamma_{I_m,f}\cap h_dK(O,w,e)h_d^{-1}`$. The sum uses the standard class sum's cardinality, inverse-of-zero, and finite-support conventions. For $`g\in G(E,\varepsilon_O)`$ (the [adelic unitary group](grh_g.md) of the signs of $`O`$), the coset kernel sum is
```math
\mathrm{CKS}_O(b,w,e,y)(g)=\sum_{d\in\Gamma_{I_m,f}\backslash G_f(m)/K(O,w,e)}\frac{1}{\#\Gamma_d}\ \theta^{W,I_m}_{a_O,b}\bigl[\Psi_{w,e},\ \mathrm{poly}^{\varepsilon_O,1}_{k^+_O}(y(h_d))\bigr]\bigl(g,(1,h_d)\bigr),
```
the [standard class sum](grh_std_class_sum.md) over $`G_f(m)`$ at the [row-fixing level](grh_row_fixing_level.md) $`K(O,w,e)`$ (for the level places of $`O`$), of the [theta kernel](grh_mod_kernel.md) of the pair $`(W,I_m)`$ for the modulus $`\mathfrak m_O(2)`$, the datum $`\Psi_{w,e}`$ and the [letter polynomial](grh_letter_poly.md) of $`y(h_d)`$ with sign $`+1`$ (for the signs $`\varepsilon_O`$, the ordering $`\mathrm{ord}_O`$ and weight $`k^+_O`$), evaluated at $`g`$ and at the point of $`I_m`$ with identity archimedean component and finite component $`h_d`$.

## Formalization

```lean
noncomputable def columnDatum σ :=
  ite (w * map σ φ = w * inclMatrix S e) (χ (submatrix σ e id).det) 0

noncomputable def cosetKernelSum {c} (w : Matrix c m O'.chosenModulusSq.ResRing) e (y : _ →
  WeylIndex m O'.colsPlus → ℂ) g := stdClassSum (rowFixingLevel _ w
  e) fun h ↦ modKernelI O'.W O'.a b _ (columnDatum (Modulus.charOfTamePart _ O'.ψ) reduceToR₀ w e)
  (letterPoly O'.signs O'.ord 1 _ (y h)) g h
```

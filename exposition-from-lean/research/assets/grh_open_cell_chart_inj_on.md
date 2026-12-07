---
type: lemma
title: "Injectivity of the real-place chart over the open Gram cell"
status: draft
source:
  kind: note
depends_on: [grh_real_frame_gram_mul_invariant, grh_real_frame_gram_gram_section, grh_unipotent_of_mem_bessel_u0, grh_coe_gram_section, grh_diag_last_sqrt_mul_inv, grh_to_bessel_h_mem, grh_compact_dual_haar_measure]
uses_definitions: [grh_shape_2, grh_shape_open_cell, grh_open_cell_chart, grh_unipotent_of, grh_dual_cols, grh_skew_coords, grh_real_frame_gram, grh_frame_cols, grh_diag_last, grh_corner_defect, grh_definite_cols, grh_cayley_chart, grh_embed_h, grh_skew_column_equiv, grh_skew_of_real, grh_gram_section, grh_section_coeff, grh_section_matrix, grh_section_frame, grh_incl_matrix, grh_cayley_denom]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "openCellChart_injOn"
  module: "New.RealPlace.CellNeighbourhood"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/CellNeighbourhood.lean"
  lines: "117-131"
  statement_hash: "3acbcbac3c5a"
  proof_hash: "5a2372d2d791"
---

## Statement

Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`I=\{0,\ldots,\rho-1\}`$, $`n=\rho+1`$, and $`K=\kappa\setminus\{k_0\}`$. The ambient complex Hermitian space has hyperbolic pairs $`e_i,e_i^*`$ indexed by $`I`$, an orthonormal family $`(x_k)_{k\in\kappa}`$ spanning $`X_0`$, and a vector $`z`$ of squared length $`-1`$. The hyperbolic part, $`X_0`$, and $`\mathbb Cz`$ are mutually orthogonal. Let $`G_1`$ be its unitary group, let $`\mathbb D_{\mathfrak s}`$ be the [open cell](../definitions/grh_shape_open_cell.md), and let

```math
\mathbb D_{\mathfrak s}=\{Z\in M_n(\mathbb C):\det Z\ne 0,\ |(Z^{-1})_{n-1,n-1}|<1\},\qquad P=M_{I\times\kappa}(\mathbb C)\times M_{I\times I}(\mathbb R).
```

Write $`u(q)`$ for the [unipotent isometry](../definitions/grh_unipotent_of.md) with parameters $`q\in P`$, $`c(y)=C_{I_\kappa}(y)\in U(X_0)`$ for the [Cayley chart](../definitions/grh_cayley_chart.md) of the identity form at $`y\in M_{\kappa\times\kappa}(\mathbb R)`$, and $`E(h)=\iota_{\mathfrak s,1}(h)`$ for the [embedding](../definitions/grh_embed_h.md) acting as $`h`$ on $`X_0`$ and fixing the other basis vectors. Let $`L=\sigma_{k_0}`$ be the [skew-column equivalence](../definitions/grh_skew_column_equiv.md), so that its inverse sends $`y`$ to the pair consisting of $`(y_{k_0k_0},(\mathrm{sk}(y)_{kk_0})_{k\in K})`$ and the block of $`y`$ indexed by $`K\times K`$, where $`\mathrm{sk}`$ is the [skew-Hermitian matrix of a real matrix](../definitions/grh_skew_of_real.md). Let $`\gamma_Z`$ be the [Gram section](../definitions/grh_gram_section.md), which equals the identity outside $`\mathbb D_{\mathfrak s}`$. Then the map

```math
(Z,\theta,q,\eta,r)\longmapsto u(q)E(c(L(\theta,0)))\,\gamma_Z\,\bigl(u(r)E(c(\eta))\bigr)^{-1}\in G_1
```

is injective on $`\mathbb D_{\mathfrak s}\times(\mathbb R\times\mathbb C^K)\times P\times M_{\kappa\times\kappa}(\mathbb R)\times P`$. Here $`0`$ in $`L(\theta,0)`$ is the zero real matrix on $`K\times K`$, and all four factors after $`\mathbb D_{\mathfrak s}`$ are unrestricted.

## Proof

Write $`X=[e_i]_{i\in I}`$, $`W=[x_k]_{k\in\kappa}`$, and $`D=[e_i^*]_{i\in I}`$ for the corresponding inclusion matrices. Write $`F=[X\;z]`$ and $`F'=[D\;x_{k_0}]`$. All conjugate transposes below use the standard coordinate inner product, in which the listed basis vectors are orthonormal. In particular, the distinct column families have zero cross products, and each family has identity Gram matrix for this coordinate inner product.

For $`q=(a,b)\in P`$, the formula for $`u(q)`$, multiplied on the right by $`D`$ and by $`W`$, gives

```math
u(q)D=D-Wa^*+X\bigl(\mathrm{sk}(b)-\tfrac12aa^*\bigr),\qquad u(q)W=W+Xa.
```

The same formula gives $`u(q)F=F`$. For any square real matrix $`y`$, the [real coordinate map](../definitions/grh_skew_coords.md) $`\mathrm{sc}`$ is a left inverse of $`\mathrm{sk}`$, i.e., $`\mathrm{sc}(\mathrm{sk}(y))=y`$: on the diagonal, $`\mathrm{sk}(y)_{ii}=\mathrm i y_{ii}`$ has real part $`0`$ and imaginary part $`y_{ii}`$, so $`\mathrm{sc}(\mathrm{sk}(y))_{ii}=(0+y_{ii})/1=y_{ii}`$; off the diagonal ($`i\ne j`$), $`\mathrm{sk}(y)_{ij}=((1+\mathrm i)y_{ij}-(1-\mathrm i)y_{ji})/\sqrt 2`$ has real part $`(y_{ij}-y_{ji})/\sqrt 2`$ and imaginary part $`(y_{ij}+y_{ji})/\sqrt 2`$, whose sum divided by $`\sqrt 2`$ is $`y_{ij}`$. In particular, the matrix $`u(q)D`$ determines $`q`$: multiplication on the left by $`W^*`$ gives $`-a^*`$, and multiplication by $`X^*`$ gives $`\mathrm{sk}(b)-\tfrac12aa^*`$; once $`a`$ is known, adding $`\tfrac12aa^*`$ and applying $`\mathrm{sc}`$ recovers $`b=\mathrm{sc}(\mathrm{sk}(b))`$. Also, $`E(h)`$ fixes $`F`$ and $`D`$ and satisfies $`E(h)W=Wh`$ by its block formula.

Suppose two tuples $`(Z,\theta,q,\eta,r)`$ and $`(\widetilde Z,\widetilde\theta,\widetilde q,\widetilde\eta,\widetilde r)`$ in the stated domain have the same image $`g`$. For the first tuple set $`h=c(L(\theta,0))`$, $`A=u(q)E(h)`$, and $`B=u(r)E(c(\eta))`$. Define the corresponding tilded quantities for the second tuple. Both $`A`$ and $`B`$ belong to the join of the frame-fixing Bessel unipotent subgroup $`\mathsf U^0`$ and the Bessel middle subgroup $`\mathsf H`$, because [the unipotent isometry lies](grh_unipotent_of_mem_bessel_u0.md) in $`\mathsf U^0`$ and [the middle unitary group maps](grh_to_bessel_h_mem.md) into $`\mathsf H`$. The join also contains $`B^{-1}`$. Applying the [left and right invariance of the frame Gram matrix](grh_real_frame_gram_mul_invariant.md) $`Z_{\mathfrak s}`$ and then the fact that [the Gram section recovers the frame matrix on the open cell](grh_real_frame_gram_gram_section.md) gives $`Z_{\mathfrak s}(g)=Z`$. Applying the same identities to the second tuple gives $`Z_{\mathfrak s}(g)=\widetilde Z`$, so $`Z=\widetilde Z`$.

Set $`t=\sqrt{1-|(Z^{-1})_{n-1,n-1}|^2}>0`$, let $`\Delta=\mathrm{diag}(1,\ldots,1,t)`$, and put $`Y=\Upsilon(Z,Z^*)`$, the [section coefficient matrix](../definitions/grh_section_coeff.md). The formula for the [section matrix](../definitions/grh_section_matrix.md) $`\gamma_{Z,Z^*,t}`$ gives

```math
\gamma_Z F=(FY+F'\Delta)Z.
```

Indeed, right multiplication of the section matrix by $`F`$ uses $`F^*F=1`$ and $`(F')^*F=0`$, leaving the [section frame](../definitions/grh_section_frame.md) $`\gamma_{Z,Z^*,t}\mathbf f`$. Its formula gives the displayed product, with the square root of the [corner defect](../definitions/grh_corner_defect.md) $`1-|\xi(Z)|^2`$ identified with its last diagonal scalar $`t`$. Here [the description of the underlying matrix of the Gram section](grh_coe_gram_section.md) identifies the underlying matrix of $`\gamma_Z`$ with the section matrix because $`Z\in\mathbb D_{\mathfrak s}`$.

Now $`A\gamma_Z=gB`$, and $`BF=AF=F`$. Multiplying by $`FZ^{-1}\Delta^{-1}`$ on the right and using the displayed formula yields

```math
gFZ^{-1}\Delta^{-1}=FY\Delta^{-1}+AF'.
```

The same identity for the second tuple gives $`AF'=\widetilde A F'`$. Its columns indexed by $`I`$ give $`u(q)D=u(\widetilde q)D`$, since both embedded unitary factors fix $`D`$. The recovery from $`u(q)D`$ gives $`q=\widetilde q`$. Let $`v_0`$ be the standard coordinate vector of $`k_0`$ in $`\mathbb C^\kappa`$. The last column of $`AF'`$ is

```math
A x_{k_0}=u(q)Whv_0=(W+Xa)hv_0.
```

Applying $`W^*`$ to the equality of last columns gives $`hv_0=\widetilde h v_0`$, since $`W^*W=1`$ and $`W^*X=0`$. This is equality of the $`k_0`$-columns of the two Cayley matrices. Write $`\theta=(d,w)`$ and $`y_0=L(\theta,0)`$. By the definition of the [skew-column coordinates](../definitions/grh_skew_column_equiv.md), $`(y_0)_{k_0k_0}=d`$, $`\mathrm{sk}(y_0)_{kk_0}=w_k`$ for $`k\in K`$, and the $`K\times K`$ block of $`y_0`$ is $`0`$. Since $`\mathrm{sk}(y_0)`$ is skew-Hermitian and each entry $`\mathrm{sk}(y_0)_{ij}`$ depends only on $`(y_0)_{ij}`$ and $`(y_0)_{ji}`$, we have $`\mathrm{sk}(y_0)_{k_0k_0}=\mathrm i d`$, $`\mathrm{sk}(y_0)_{k_0k}=-\overline{w_k}`$ for $`k\in K`$, and $`\mathrm{sk}(y_0)_{ij}=0`$ for $`i,j\in K`$; thus, in the block order $`k_0,K`$,
```math
S=\mathrm{sk}(L(\theta,0))=\begin{pmatrix}\mathrm i d&-w^*\\ w&0\end{pmatrix}.
```
The [Cayley denominator](../definitions/grh_cayley_denom.md) $`T=1-S/2`$ is invertible by [part 3 of the Cayley-chart facts](grh_compact_dual_haar_measure.md), applied to the identity form and the real matrix $`L(\theta,0)`$. Since $`h=2T^{-1}-1`$, its distinguished column determines $`v=(hv_0+v_0)/2=T^{-1}v_0`$. Write $`v=(\alpha,\beta)`$ in the same block order. The $`K`$ rows of $`Tv=v_0`$ give $`\beta=w\alpha/2`$. Substituting this into the $`k_0`$ row gives
```math
\left(1-\frac{\mathrm i d}{2}+\frac{w^*w}{4}\right)\alpha=1.
```
Thus $`\alpha\ne0`$, so $`w=2\beta/\alpha`$ and $`d=-2\mathrm{Im}(1/\alpha)`$, since $`w^*w`$ is real. The common column therefore gives $`\theta=\widetilde\theta`$. Thus $`A=\widetilde A`$.

With $`A`$ and $`Z`$ fixed, $`gB=A\gamma_Z=g\widetilde B`$ gives $`B=\widetilde B`$. Multiplying this equality on the right by $`D`$ gives $`u(r)D=u(\widetilde r)D`$, so $`r=\widetilde r`$. Cancelling $`u(r)`$ now gives $`E(c(\eta))=E(c(\widetilde\eta))`$. Compressing to $`X_0`$ by multiplication by $`W^*`$ on the left and $`W`$ on the right recovers the underlying Cayley matrices, so $`c(\eta)=c(\widetilde\eta)`$. For either real parameter $`y\in\{\eta,\widetilde\eta\}`$, the same nonsingularity result applies to the identity form. Hence for $`C=c(y)`$ the chart formula gives $`C+1=2(1-\mathrm{sk}(y)/2)^{-1}`$, so $`C+1`$ is invertible with $`(C+1)^{-1}=\tfrac12(1-\mathrm{sk}(y)/2)`$. Consequently $`2\cdot 1-4(C+1)^{-1}=\mathrm{sk}(y)`$, and applying the left inverse $`\mathrm{sc}`$ established above gives $`y=\mathrm{sc}(2\cdot 1-4(C+1)^{-1})`$. Applying this formula to the common matrix gives $`\eta=\widetilde\eta`$, completing equality of all five coordinates.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/CellNeighbourhood.lean#L117-L131)

```lean
/-- The chart `openCellChart` is injective where Z lies in the open cell. -/
lemma openCellChart_injOn {𝔰 : Shape} : (𝔰.openCell ×ˢ Set.univ).InjOn openCellChart := by
  have u : (fun q ↦ (@unipotentOf 𝔰 q).1.1 * 𝔰.dualCols).Injective := fun _ _ e ↦ by
    simpa [by simpa using congr(𝔰.definiteColsᴴ * $e),
      Prod.ext_iff] using congr(skewCoords (𝔰.isotropicColsᴴ * $e))
  rintro ⟨Z, _, q, _, r⟩ ⟨hZ⟩ ⟨_, _, p, _, s⟩ ⟨⟩ e
  cases by simpa [openCellChart, realFrameGram_mul_invariant, realFrameGram_gramSection,
    Subgroup.mul_mem_sup, unipotentOf_mem_besselU0, *] using congr(realFrameGram $e)
  have c {x g} (e : openCellChart (Z, x) = g) := by
    simpa [coe_gramSection, hZ.1, hZ, diagLast_sqrt_mul_inv] using congr($(eq_mul_of_mul_inv_eq
      e).1.1 * (𝔰.frameCols * Z⁻¹ * @diagLast 𝔰 (√(cornerDefect Z))⁻¹))
  obtain ⟨this, e1⟩ := @u q p, (c e).trans (c rfl).symm
  simp [entrywise, inclMatrix, forall_and] at e1 this
  simp [openCellChart, cayleyChart_col_injective _ (funext e1.2.2), e1.1.elim this] at e ⊢
  simp_all [@u r s, by simpa [Units.val_inj, cayleyChart_injOn.eq_iff] using
    congr(𝔰.definiteColsᴴ * $e.1.1 * 𝔰.definiteCols)]
```

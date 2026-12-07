---
type: lemma
title: "The discrete-series generator is a compact highest-weight vector"
status: draft
source:
  kind: note
depends_on: [grh_ds_coeff_inv, grh_fderiv_eq_of_borel_equivariant, grh_is_accretive_block_diag_part_inv_mul, grh_weight_minors_neg, grh_lowest_k_type_neg, grh_has_gap_neg, grh_ds_coeff_neg, grh_gap_analytic_at_ds_coeff, grh_gap_is_k_dominant_lowest_k_type, grh_weight_minors_eq_det_zpow_mul_prod, grh_ds_coeff_one]
uses_definitions: [grh_hc_param_has_gap, grh_ds_action, grh_lowest_k_type, grh_ds_generator, grh_ds_coeff, grh_weight_minors, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isKHighest_dsGenerator"
  module: "Lib.DiscreteSeries.CuspKernel.SchurOrthogonality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/SchurOrthogonality.lean"
  lines: "35-43"
  statement_hash: "104a21e95efc"
  proof_hash: "18df5fbcc3af"
---

## Statement

Let $`I`$ be a finite index set, let $`\varepsilon:I\to\mathbb Z^\times=\{\pm1\}`$, let $`h\in\mathbb R`$, and let $`l:I\to\mathbb Z`$. Assume that $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$, that is, that $`l`$ is injective, that $`l_i+|I|-1`$ is even for every $`i\in I`$, and that $`2h\le |l_i-l_j|`$ whenever $`\varepsilon_i\ne\varepsilon_j`$, with the last inequality taken in $`\mathbb R`$.

Write $`J=J_\varepsilon=\mathrm{diag}(\varepsilon)`$, $`G=U(J)`$, and $`\lambda=l/2`$. Let $`\psi_\lambda`$ be the restriction of the [Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md) to $`G`$. Let $`\mathcal U(\mathfrak g)\psi_\lambda`$ be the [module generated](../definitions/grh_ds_generator.md) by $`\psi_\lambda`$, the smallest complex subspace of smooth functions on $`G`$ containing $`\psi_\lambda`$ and stable under all complexified right derivatives. Write $`dR(E_{ab})`$ for the [action](../definitions/grh_ds_action.md) on $`\mathcal U(\mathfrak g)\psi_\lambda`$ of the matrix unit $`E_{ab}`$. Define the shifted parameter $`\lambda+\rho`$ and the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type $`\Lambda`$ of $`l`$ by

```math
\begin{aligned}
(\lambda+\rho)_i&=\left\lfloor\frac{l_i+\#\{j:l_j< l_i\}-\#\{j:l_i< l_j\}}{2}\right\rfloor,\\
\Lambda_i&=(\lambda+\rho)_i-\#\{j:\varepsilon_j=\varepsilon_i,\ l_j< l_i\}+\#\{j:\varepsilon_j=\varepsilon_i,\ l_i< l_j\}.
\end{aligned}
```

Then $`\psi_\lambda\in \mathcal U(\mathfrak g)\psi_\lambda`$ is a $`K`$-highest weight vector of weight $`\Lambda`$ for $`l`$, where $`K=G\cap U(|I|)`$. Explicitly, $`dR(E_{aa})\psi_\lambda=\Lambda_a\psi_\lambda`$ for every $`a\in I`$, with $`\Lambda_a`$ acting as a complex scalar, and $`dR(E_{ab})\psi_\lambda=0`$ for all $`a,b\in I`$ such that $`\varepsilon_a=\varepsilon_b`$ and $`l_b< l_a`$.

## Proof

First, the identity matrix $`1`$ belongs to $`G`$, and [the Flensted–Jensen coefficient takes the value one at the identity](grh_ds_coeff_one.md), so $`\psi_\lambda(1)=1\ne0`$. In particular, $`\psi_\lambda`$ is a nonzero element of $`\mathcal U(\mathfrak g)\psi_\lambda`$.

To verify the two explicit highest-weight identities, it suffices to show that for every $`a,b\in I`$ with $`\varepsilon_a=\varepsilon_b`$ and $`l_b\le l_a`$, the vector $`dR(E_{ab})\psi_\lambda`$ equals $`\Lambda_a\psi_\lambda`$ when $`a=b`$ and $`0`$ when $`a\ne b`$: taking $`a=b`$ gives the diagonal identity $`dR(E_{aa})\psi_\lambda=\Lambda_a\psi_\lambda`$, while taking $`\varepsilon_a=\varepsilon_b`$ and $`l_b< l_a`$ gives $`a\ne b`$ and hence $`dR(E_{ab})\psi_\lambda=0`$. Fix such $`a,b\in I`$. Because the action on $`\mathcal U(\mathfrak g)\psi_\lambda`$ is the restriction of the complexified right-derivative action on smooth functions on $`G`$, it suffices to check this equality pointwise at each $`g\in G`$.

Write $`f_s=\psi_{s/2}`$ for the [Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md) of an integer parameter $`s`$, as a function on the ambient matrix space, and define $`F(x)=f_{-l}(x^{-1})`$ on the ambient complex matrix space, with the convention that a singular matrix has inverse zero. [The negated parameter](grh_has_gap_neg.md) $`-l`$ also has gap $`h`$. For every $`u\in G`$, the fact that [inversion conjugates the Flensted–Jensen coefficient](grh_ds_coeff_inv.md), applied at $`-l`$, and [the identity](grh_ds_coeff_neg.md) $`f_{-l}=\overline{f_l}`$ on $`G`$ give

```math
F(u)=\overline{f_{-l}(u)}=\overline{\overline{f_l(u)}}=f_l(u)=\psi_\lambda(u).
```

Fix $`g\in G`$. Since $`g`$ is invertible, matrix inversion is complex analytic at $`g`$, and $`f_{-l}`$ [is complex analytic](grh_gap_analytic_at_ds_coeff.md) at $`g^{-1}`$. By composition, $`F`$ is complex analytic at $`g`$ and therefore has a complex Fréchet derivative $`L`$ at $`g`$. For any $`Y\in\mathfrak u(J)`$ (that is, $`Y^*J+JY=0`$), the smooth curve $`t\mapsto g\exp(tY)`$ lies in $`G`$ with derivative $`gY`$ at $`t=0`$; since $`F=\psi_\lambda`$ on $`G`$, the chain rule gives $`(dR(Y)\psi_\lambda)(g)=\left.\frac{d}{dt}F(g\exp(tY))\right|_{t=0}=L(gY)`$. Writing $`E_{ab}=Y_1+iY_2`$ with $`Y_1=\tfrac12(E_{ab}-JE_{ab}^*J)`$ and $`Y_2=\tfrac{1}{2i}(E_{ab}+JE_{ab}^*J)`$, we have $`Y_1,Y_2\in\mathfrak u(J)`$ (using $`J^*=J`$ and $`J^2=1`$), so complex linearity of $`dR(\cdot)`$ and $`L`$ yields $`(dR(E_{ab})\psi_\lambda)(g)=L(gE_{ab})`$.

To compute this derivative, let $`P=\mathrm{pr}_{\mathfrak k_{\mathbb C}}`$ be the block-diagonal part for the signs $`\varepsilon`$, and put $`A=P(g^{-1})`$ and $`Z=A^{-1}g^{-1}`$. [Invertibility for the sign-block diagonal part](grh_is_accretive_block_diag_part_inv_mul.md), applied to $`g^{-1}\in G`$, gives $`\det A\ne0`$. Let $`B\in\mathfrak k_{\varepsilon,\mathbb C}`$ be a block-diagonal matrix that is invertible and $`(-l)`$-upper triangular, $`B\in\mathsf B_{-l}`$. For $`x=gB`$, the inverse $`B^{-1}`$ is block diagonal, and since the block-diagonal part commutes with left multiplication by block-diagonal matrices,

```math
P(x^{-1})=B^{-1}A,\qquad P(x^{-1})^{-1}x^{-1}=Z.
```

Write $`m_w`$ for the [weight minors](../definitions/grh_weight_minors.md) at weight $`w`$ and $`\mathrm{diag}(B)^{\Lambda}=\prod_{i\in I}B_{ii}^{\Lambda_i}`$ for the diagonal character. Since [negating the parameter negates its lowest](grh_lowest_k_type_neg.md) $`K`$-type, the lowest compact weight at $`-l`$ is $`-\Lambda`$. In the defining Flensted–Jensen integral for $`F(gB)`$, the first numerator factor at the integration variable $`k\in K`$ is therefore $`m_{-\Lambda}(B^{-1}Ak)`$. The other numerator factor is $`\overline{m_{-\Lambda}(k)}`$, the denominator inside the integral is $`m_{-(\lambda+\rho)^{-}}(k^*Zk)`$, where $`(\lambda+\rho)^{-}`$ is the shifted parameter of $`-l`$, and the normalizing divisor is the squared $`K`$-norm of $`m_{-\Lambda}`$. These three quantities are the same for $`F(g)`$ because $`Z`$ is unchanged.

The weight $`\Lambda`$ is $`K`$-dominant for order $`-l`$ [because](grh_gap_is_k_dominant_lowest_k_type.md) $`l`$ has gap $`h`$, and $`-l`$ is injective. Put $`M=k^{-1}A^{-1}`$ and $`S_t=\{i\in I:t\le\Lambda_i\}`$ for each integer $`t`$. If $`p\notin S_t`$ and $`q\in S_t`$, then $`\Lambda_p<\Lambda_q`$. Within one sign block, dominance rules out $`l_q< l_p`$, and injectivity rules out equality. Hence $`l_p< l_q`$, so $`(-l)`$-upper triangularity gives $`B_{pq}=0`$. Across sign blocks $`B_{pq}=0`$ as well. Thus $`(MB)_{S_t,S_t}=M_{S_t,S_t}B_{S_t,S_t}`$. In the order $`-l`$, the restricted matrix $`B_{S_t,S_t}`$ is upper triangular, so

```math
\det (MB)_{S_t,S_t}=\det M_{S_t,S_t}\prod_{i\in S_t}B_{ii}.
```

Likewise $`\det B=\prod_{i\in I}B_{ii}\ne0`$, so $`B_{ii}\ne0`$ for every $`i\in I`$. Choose integers $`r\le0\le s`$ with $`r\le\Lambda_i\le s`$ for every $`i`$. Since $`M`$ and $`MB`$ are invertible, the [finite product formula for weighted principal minors](grh_weight_minors_eq_det_zpow_mul_prod.md) applies to both. Its determinant factor contributes $`(\det B)^r=\prod_{i\in I}B_{ii}^r`$ on passing from $`M`$ to $`MB`$, accounting for the normalization at nonpositive thresholds. The remaining minors contribute $`B_{ii}`$ once for each integer $`r< t\le\Lambda_i`$. Since every $`B_{ii}\ne0`$, the total exponent on $`B_{ii}`$ is $`r+(\Lambda_i-r)=\Lambda_i`$, giving $`m_\Lambda(MB)=m_\Lambda(M)\mathrm{diag}(B)^\Lambda`$. Applying [negation of the weight in the weight minors](grh_weight_minors_neg.md) to the invertible matrices $`B^{-1}Ak`$ and $`Ak`$ now gives

```math
m_{-\Lambda}(B^{-1}Ak)
=m_\Lambda(k^{-1}A^{-1}B)
=m_\Lambda(k^{-1}A^{-1})\mathrm{diag}(B)^{\Lambda}
=m_{-\Lambda}(Ak)\mathrm{diag}(B)^{\Lambda}.
```

Thus the integrand for $`F(gB)`$ is the integrand for $`F(g)`$ multiplied by the constant $`\mathrm{diag}(B)^{\Lambda}`$. Pulling this scalar through the integral and the normalization gives $`F(gB)=\mathrm{diag}(B)^{\Lambda}F(g)`$. These scalar operations use items 2 and 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The identity holds for every such $`B`$, so it supplies the neighborhood equivariance hypothesis of the [directional derivative from local Borel equivariance](grh_fderiv_eq_of_borel_equivariant.md).

Apply that result with order $`l`$, weight $`\Lambda`$, direction $`gE_{ab}`$, and the map $`c(B)=gB`$. Its index hypotheses are exactly $`l_b\le l_a`$ and $`\varepsilon_a=\varepsilon_b`$, and the required affine identity is $`g+t(gE_{ab})=c(1+tE_{ab})`$ for every $`t\in\mathbb C`$. It follows that $`L(gE_{ab})=\Lambda_aF(g)`$ if $`a=b`$, and $`L(gE_{ab})=0`$ otherwise. Since $`F(g)=\psi_\lambda(g)`$ and $`g`$ was arbitrary, this is the required equality of vectors in $`\mathcal U(\mathfrak g)\psi_\lambda`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/CuspKernel/SchurOrthogonality.lean#L35-L43)

```lean
/-- For a parameter l = 2λ of gap h, ψ_λ is K-highest of weight Λ in the module D_λ = U(𝔤)ψ_λ. -/
lemma isKHighest_dsGenerator (hg : l.HasGap h) :
  l.IsKHighest l.dsAction l.lowestKType l.dsGenerator := .of_E_eq_smul fun a b q k ↦ by
  ext g; obtain ⟨d, e⟩ := (((-l).analyticAt_dsCoeff g⁻¹).comp_of_eq (analyticAt_matrix_inv
    g.1.det_ne_zero) (by simp)).differentiableAt.hasFDerivAt, by simpa using dsCoeff_inv hg.neg
  erw [rightDeriv_eq_fderiv d (by simpa), fderiv_eq_of_borel_equivariant ε d k q (g * ·) (.of_forall
    fun _ x m t _ ↦ by simp [*, t.2, by simpa using isAccretive_blockDiagPart_inv_mul g⁻¹, dsCoeff,
    flenstedJensen, ← mul_assoc, weightMinors_neg, hg.isKDominant_lowestKType.weightMinors_mul_borel
    hg.neg.1, ← integral_const_mul, mul_div]; ac_rfl)]
  aesop
```

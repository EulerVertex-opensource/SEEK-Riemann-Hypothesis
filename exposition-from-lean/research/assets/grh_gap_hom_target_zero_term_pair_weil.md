---
type: lemma
title: "Zero term on the target Hom space intertwines the twisted Weil representations"
status: draft
source:
  kind: note
depends_on: [grh_gram_at_point_eq_map, grh_gap_zero_term_omega]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_aut_char, grh_g, grh_g_mat, grh_k_adelic, grh_i_adelic, grh_hom_target, grh_splitting_zero_term, grh_pair_weil, grh_upsilon_u1, grh_space_char, grh_space_hom, grh_chi_adelic]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.homTarget_zeroTerm_pairWeil"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "314-319"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`V`$, $`V_0`$ and $`T`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) for $`(E,n,s)`$, $`(E,n_0,s_0)`$ and $`(E,n',s')`$, let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md), and let $`a,b\in\widehat{[U(1)]}`$ be [characters of the norm-one adeles](../definitions/grh_aut_char.md). Let $`g\in G(E,s)`$ and $`g_0\in G(E,s_0)`$ (the [adelic unitary groups](../definitions/grh_g.md)) and $`m\in\mathrm{GL}_p(\mathbb A_E)`$ satisfy, for the [adelic matrices](../definitions/grh_g_mat.md) of $`g`$ and $`g_0`$,

```math
g\,\tilde k=\tilde k\,m,\qquad J_{s_0,\mathbb A}\,\tilde\iota^{*}J_{s,\mathbb A}\,g\,\tilde\iota=g_0,
```

where $`\tilde k`$ and $`\tilde\iota`$ are the [isotropic frame](../definitions/grh_k_adelic.md) and the [inclusion](../definitions/grh_i_adelic.md) of $`D`$ in adelic coordinates and $`J_{s,\mathbb A}`$, $`J_{s_0,\mathbb A}`$ are the standard diagonal forms. Let $`Z`$ be the [zero term](../definitions/grh_splitting_zero_term.md) of the [induced splitting](../definitions/grh_hom_target.md) $`\mathrm{Hom}(T,D)`$ of the [Hom space](../definitions/grh_space_hom.md) $`\mathrm{Hom}(T,V)`$ over $`\mathrm{Hom}(T,V_0)`$. Then for every $`h\in G(E,s')`$ and every $`f\in\mathcal S(\mathrm{Hom}(T,V))`$,

```math
Z\Bigl(\omega_{a,\,b\,\upsilon_{U(1)}^{|p|}}(h,g)f\Bigr)=\chi_{a,|n'|}(\det m)\,\Bigl(\sqrt{|\det m|_{\mathbb A}}\Bigr)^{|n'|}\;\omega_{a,b}(h,g_0)\bigl(Zf\bigr),
```

where $`\omega_{a,b}`$ is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) on the relevant Hom space, $`\upsilon_{U(1)}`$ is the [restricted splitting character](../definitions/grh_upsilon_u1.md), $`\chi_{a,k}`$ is the [twisted base change](../definitions/grh_space_char.md) of $`a`$, and $`|\cdot|_{\mathbb A}`$ is the idèle module.

## Proof

Write $`x_V,x_{V_0},x_T`$ for the adelic frames, $`J_T`$ for the Gram matrix of $`T`$, $`\tilde\ell=x_V^{-1}l_{\mathbb A}`$ for the second isotropic frame of $`D`$ in adelic coordinates, and $`\tilde\iota^\vee=J_{s_0,\mathbb A}\tilde\iota^*J_{s,\mathbb A}`$, so the second hypothesis reads $`\tilde\iota^\vee g\tilde\iota=g_0`$. Group elements are identified with their adelic matrices, and the determinants of $`g,g_0,h`$ lie in the norm-one group $`U(1)(\mathbb A)`$. By the [Gram identity in adelic coordinates](grh_gram_at_point_eq_map.md), the frame identity $`x_{V_0}^*J_{V_0,\mathbb A}x_{V_0}=J_{s_0,\mathbb A}`$, and the six [splitting](../definitions/grh_splitting.md) Gram relations ($`k^*J_Vk=0`$, $`l^*J_Vl=0`$, $`l^*J_Vk=I_p`$, $`i^*J_Vi=J_{V_0}`$, $`i^*J_Vk=0`$, $`i^*J_Vl=0`$), we have
```math
\tilde k^*J_{s,\mathbb A}\tilde k=0,\qquad \tilde\ell^*J_{s,\mathbb A}\tilde\ell=0,\qquad \tilde\ell^*J_{s,\mathbb A}\tilde k=I_p,\qquad \tilde\iota^*J_{s,\mathbb A}\tilde\iota=J_{s_0,\mathbb A},\qquad \tilde\iota^*J_{s,\mathbb A}\tilde k=0,\qquad \tilde\iota^*J_{s,\mathbb A}\tilde\ell=0.
```
Taking conjugate transposes and using $`J_{s,\mathbb A}^*=J_{s,\mathbb A}`$ yields $`\tilde k^*J_{s,\mathbb A}\tilde\ell=I_p`$, $`\tilde k^*J_{s,\mathbb A}\tilde\iota=0`$, and $`\tilde\ell^*J_{s,\mathbb A}\tilde\iota=0`$. Since $`J_{s_0,\mathbb A}^2=I_{n_0}`$, left-multiplying the $`\tilde\iota^*J_{s,\mathbb A}`$-pairings by $`J_{s_0,\mathbb A}`$ gives $`\tilde\iota^\vee\tilde\ell=0`$, $`\tilde\iota^\vee\tilde\iota=I_{n_0}`$, and $`\tilde\iota^\vee\tilde k=0`$. Stacking the frames and dual coordinate blocks as
```math
F=(\tilde\ell\mid\tilde\iota\mid\tilde k),\qquad C=\begin{pmatrix}\tilde k^*J_{s,\mathbb A}\\\tilde\iota^\vee\\\tilde\ell^*J_{s,\mathbb A}\end{pmatrix},
```
these nine pairings assemble into $`CF=I_{p\sqcup n_0\sqcup p}`$. By the [splitting](../definitions/grh_splitting.md) cardinality condition $`|n|=|n_0|+2|p|`$, the row index set $`n`$ and column index set $`p\sqcup n_0\sqcup p`$ of $`F`$ have the same finite cardinality. Fixing any bijection $`\sigma\colon p\sqcup n_0\sqcup p\xrightarrow{\sim}n`$ to reindex the columns of $`F`$ and rows of $`C`$ gives square $`n\times n`$ matrices $`F_\sigma,C_\sigma`$ over the commutative ring $`\mathbb A_E`$ satisfying $`C_\sigma F_\sigma=I_n`$. Taking determinants gives $`\det(C_\sigma)\det(F_\sigma)=1`$, so $`\det F_\sigma\in\mathbb A_E^\times`$ and $`F_\sigma`$ has a two-sided inverse via its adjugate, which must equal $`C_\sigma`$; hence $`F_\sigma C_\sigma=I_n`$, and reindexing back gives $`FC=I_n`$.

**Step 1: $`\det g=\dfrac{\det m}{\overline{\det m}}\,\det g_0`$.** Since $`g`$ preserves $`J_{s,\mathbb A}`$ ($`g^*J_{s,\mathbb A}g=J_{s,\mathbb A}`$) and $`g\tilde k=\tilde km`$, we have $`g^*J_{s,\mathbb A}\tilde k=g^*J_{s,\mathbb A}g\tilde km^{-1}=J_{s,\mathbb A}\tilde km^{-1}`$; taking conjugate transposes (using $`J_{s,\mathbb A}^*=J_{s,\mathbb A}`$) gives $`\tilde k^*J_{s,\mathbb A}g=(m^{-1})^*\tilde k^*J_{s,\mathbb A}`$. Multiplying on the right by $`\tilde\ell`$, $`\tilde\iota`$, and $`\tilde k`$ yields
```math
\tilde k^*J_{s,\mathbb A}\,g\,\tilde\ell=(m^{-1})^*,\qquad \tilde k^*J_{s,\mathbb A}\,g\,\tilde\iota=0,\qquad \tilde k^*J_{s,\mathbb A}\,g\,\tilde k=0.
```
Likewise, multiplying $`g\tilde k=\tilde km`$ on the left by $`\tilde\iota^\vee`$ and $`\tilde\ell^*J_{s,\mathbb A}`$ gives $`\tilde\iota^\vee g\tilde k=0`$ and $`\tilde\ell^*J_{s,\mathbb A}g\tilde k=m`$. Combining these identities with the hypothesis $`\tilde\iota^\vee g\tilde\iota=g_0`$, the matrix $`CgF`$ is block lower triangular with diagonal blocks $`(m^{-1})^*`$, $`g_0`$, and $`m`$:
```math
CgF=\begin{pmatrix}(m^{-1})^* & 0 & 0\\ \tilde\iota^\vee g\tilde\ell & g_0 & 0\\ \tilde\ell^*J_{s,\mathbb A}g\tilde\ell & \tilde\ell^*J_{s,\mathbb A}g\tilde\iota & m\end{pmatrix}.
```
Reindexing both rows and columns of $`CgF`$ by $`\sigma`$ leaves its determinant unchanged and yields $`C_\sigma gF_\sigma`$, where $`C_\sigma=F_\sigma^{-1}`$. Taking determinants (using $`\det((m^{-1})^*)=(\overline{\det m})^{-1}`$ and commutativity of $`\mathbb A_E`$) therefore gives
```math
\det g=\det(C_\sigma gF_\sigma)=\det(CgF)=\det\bigl((m^{-1})^*\bigr)\,\det g_0\,\det m=\frac{\det m}{\overline{\det m}}\,\det g_0,
```
and because $`\det g`$, $`\det g_0`$, and $`\det m/\overline{\det m}`$ lie in $`U(1)(\mathbb A)\subseteq\mathbb A_E`$, this equality holds in $`U(1)(\mathbb A)`$ as well.

**Step 2: the Hom splitting.** Let $`H=\mathrm{Hom}(T,V)`$ and $`H_0=\mathrm{Hom}(T,V_0)`$, with signs $`s\otimes s'`$ and $`s_0\otimes s'`$ and frames $`x_V\otimes(x_T^{-1})^{\mathsf T}`$ and $`x_{V_0}\otimes(x_T^{-1})^{\mathsf T}`$. By the definition of the [induced splitting](../definitions/grh_hom_target.md), the inclusion and isotropic frame of $`\mathrm{Hom}(T,D)`$ in adelic coordinates are
```math
\tilde M=(x_V^{-1}\otimes x_T^{\mathsf T})(i_{\mathbb A}\otimes I)(x_{V_0}\otimes(x_T^{-1})^{\mathsf T})=\tilde\iota\otimes I_{n'},\qquad \tilde K=(x_V^{-1}\otimes x_T^{\mathsf T})(k_{\mathbb A}\otimes J_{T,\mathbb A}^{\mathsf T})=\tilde k\otimes Y^{\mathsf T},
```
where $`Y=J_{T,\mathbb A}x_T`$ is invertible. By the definition of the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md), for $`h\in G(E,s')`$ and $`g'\in G(E,s)`$ or $`G(E,s_0)`$, $`\omega_{a,b}(h,g')=a(\det g')\,b(\det h)^{-1}\,\omega(\rho(h,g'))`$ with $`\rho(h,g')=g'\otimes(h^{-1})^{\mathsf T}`$, where $`\omega`$ is the Weil representation of the relevant Hom space. Since $`J_{s\otimes s',\mathbb A}=J_{s,\mathbb A}\otimes J_{s',\mathbb A}`$ and $`J_{s',\mathbb A}^2=1`$, the dual coordinate map of $`\tilde M`$ is $`\tilde\iota^\vee\otimes I_{n'}`$, and
```math
(\tilde\iota^\vee\otimes I)\,\rho(h,g)\,(\tilde\iota\otimes I)=\tilde\iota^\vee g\tilde\iota\otimes(h^{-1})^{\mathsf T}=\rho(h,g_0).
```
Moreover
```math
\rho(h,g)\tilde K=g\tilde k\otimes(Yh^{-1})^{\mathsf T}=(\tilde k\otimes Y^{\mathsf T})\bigl(m\otimes(Yh^{-1}Y^{-1})^{\mathsf T}\bigr)=\tilde K\,m',
```
with $`m'=m\otimes(Yh^{-1}Y^{-1})^{\mathsf T}\in\mathrm{GL}_{p\times n'}(\mathbb A_E)`$. By the determinant of a Kronecker product,
```math
d:=\det m'=(\det m)^{|n'|}(\det h)^{-|p|}.
```
The [Weil equivariance of the zero term](grh_gap_zero_term_omega.md), applied to the splitting $`\mathrm{Hom}(T,D)`$, the elements $`\rho(h,g)`$ and $`\rho(h,g_0)`$, and $`m'`$, gives
```math
Z\bigl(\omega(\rho(h,g))f\bigr)=\chi_{\mathbb A}(d)^{-1}\,\omega(\rho(h,g_0))(Zf).
```
By the definition of the [normalized splitting character](../definitions/grh_chi_adelic.md), $`\chi_{\mathbb A}(d)^{-1}=\upsilon(d)^{-1}\sqrt{|d|_{\mathbb A}}`$. Since $`\det h\cdot\overline{\det h}=1`$ and the idele norm is invariant under conjugation, $`|\det h|_{\mathbb A}=1`$. Hence
```math
\chi_{\mathbb A}(d)^{-1}=\upsilon(\det m)^{-|n'|}\,\upsilon(\det h)^{|p|}\,\Bigl(\sqrt{|\det m|_{\mathbb A}}\Bigr)^{|n'|}.
```

**Step 3: the scalars.** The [restricted splitting character](../definitions/grh_upsilon_u1.md) gives $`\upsilon_{U(1)}(\det h)=\upsilon(\det h)`$. By Step 1, $`a(\det g)=a(\det m/\overline{\det m})\,a(\det g_0)`$. Therefore
```math
\begin{aligned}
Z\bigl(\omega_{a,b\upsilon_{U(1)}^{|p|}}(h,g)f\bigr)&=a(\det g)\,b(\det h)^{-1}\upsilon(\det h)^{-|p|}\,\chi_{\mathbb A}(d)^{-1}\,\omega(\rho(h,g_0))(Zf)\\
&=a\Bigl(\frac{\det m}{\overline{\det m}}\Bigr)\upsilon(\det m)^{-|n'|}\Bigl(\sqrt{|\det m|_{\mathbb A}}\Bigr)^{|n'|}\cdot a(\det g_0)\,b(\det h)^{-1}\,\omega(\rho(h,g_0))(Zf)\\
&=\chi_{a,|n'|}(\det m)\Bigl(\sqrt{|\det m|_{\mathbb A}}\Bigr)^{|n'|}\,\omega_{a,b}(h,g_0)(Zf),
\end{aligned}
```
by the definition of the [twisted base change](../definitions/grh_space_char.md) $`\chi_{a,k}(x)=a(x/\bar x)\upsilon(x)^{-k}`$.

## Formalization

```lean
lemma homTarget_zeroTerm_pairWeil h f : (D.homTarget T).zeroTerm (pairWeil T V a (b * upsilonU1 ^
  card p) (h, g) f) = (((a.spaceChar (card n')).1 m.det).1 * √(ideleAbs m.det) ^ card n') • pairWeil
  T _ a b (h, g₀) ((D.homTarget T).zeroTerm f) :=
```

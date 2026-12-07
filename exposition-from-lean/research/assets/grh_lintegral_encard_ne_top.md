---
type: lemma
title: "Finiteness of the quotient integral of an adelic matrix count"
status: draft
source:
  kind: note
depends_on: [grh_is_unit_j, grh_conj_transpose_j, grh_gram_mul_of_gram_eq, grh_gram_inv_of_gram_eq, grh_rat_embed_injective, grh_idele_abs_det_x, grh_minkowski_second, lib_product_formula, lib_integral_finite_adeles_compact_open, lib_adele_fundamental_domain_volume, grh_adelic_cutoff_finite_volume_level, grh_exists_has_fund_domain_to_adele, grh_volume_map_mul_mul_adele]
uses_definitions: [grh_cm_type_2, grh_a, grh_std_form_2, grh_space_2, grh_space_gamma, grh_is_cutoff, grh_to_rat_coords, grh_to_adele_2, grh_space_quot_measure, grh_space_move, grh_num_inf_places, grh_dyadic_diag, grh_rat_embed, grh_g_mat, grh_u_map]
tags: [lean, lean-source-deps, grh-lean, native, kb-fill]
formal:
  system: lean4
  decl: "Space.lintegral_encard_ne_top"
  module: "Lib.Adelic.Reduction.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/Defs.lean"
  lines: "73-127"
  statement_hash: "cd165ac28ecf"
  proof_hash: "fae4c778d18b"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding inducing each infinite place](../definitions/grh_cm_type_2.md). Write $`\mathbb A_E`$ for its [adele ring](../definitions/grh_a.md) and $`\iota:E\to\mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md), also applied entrywise to matrices. Let $`n`$ be a finite index set and $`s:n\to\{\pm1\}`$ a choice of signs. Let $`J_s`$ be the [standard adelic form](../definitions/grh_std_form_2.md), whose component at each infinite place is $`\mathrm{diag}(s)`$ and whose finite component is the identity. Fix a [space](../definitions/grh_space_2.md) $`V=(J,X)`$ with $`J\in\mathrm{Mat}_{n\times n}(E)`$ and $`X\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`X^*\iota(J)X=J_s`$, where $`*`$ denotes conjugate transpose.

Let $`G`$ be the product of the complex unitary groups of $`\mathrm{diag}(s)`$ at the infinite places and the unitary group of the identity over the finite adeles. View its elements as [adelic matrices](../definitions/grh_g_mat.md). The [rational subgroup](../definitions/grh_space_gamma.md) is $`\Gamma=X^{-1}\iota(U(J)(E))X`$, where $`U(J)(E)=\{\gamma\in\mathrm{GL}_n(E):\gamma^*J\gamma=J\}`$. Let $`\mu_V`$ be the [quotient integration measure](../definitions/grh_space_quot_measure.md) on $`G`$, obtained by weighting the fixed Haar measure on $`G`$ by the chosen function $`\beta`$ for counting measure on $`\Gamma`$. Because $`\Gamma`$ is a discrete subgroup of the second-countable locally compact Hausdorff group $`G`$, a counting-measure cutoff exists on $`G`$, so this chosen weight $`\beta`$ is a measurable [cutoff](../definitions/grh_is_cutoff.md) satisfying $`\sum_{\gamma\in\Gamma}\beta(\gamma g)=1`$ for every $`g\in G`$.

Let $`t`$ be a finite index set and $`\Omega\subseteq\mathrm{Mat}_{n\times t}(\mathbb A_E)`$ compact. Assume that if $`n`$ is nonempty, then $`2|t|<|n|`$. Write $`g\mapsto XgX^{-1}`$ for the [change to rational coordinates](../definitions/grh_to_rat_coords.md). With $`\#`$ denoting extended cardinality and $`\int^-`$ the lower Lebesgue integral, one has

```math
\int_G^- \#\{\xi\in\mathrm{Mat}_{n\times t}(E):(XgX^{-1})^{-1}\iota(\xi)\in\Omega\}\,d\mu_V(g)<\infty.
```

## Proof

Write $`N=|n|`$, $`m=|t|`$, and $`q=2^f`$, where $`f`$ is the [number of infinite places](../definitions/grh_num_inf_places.md) of $`E`$. In particular $`q>1`$. For $`v\in\mathbb Z^n`$, write $`D_v`$ for the [dyadic diagonal matrix](../definitions/grh_dyadic_diag.md), with entries $`2^{v_i}`$ on the diagonal at infinity and identity at the finite places. For $`y\in\mathrm{GL}_n(\mathbb A_E)`$ and a compact set $`M`$ in that group, put

```math
\mathcal P_M(v,y)=\{Y\in\mathrm{GL}_n(E):y^{-1}\iota(Y)D_v^{-1}\in M\}.
```

Suppose first that $`N>0`$. For each $`y\in\mathrm{GL}_n(\mathbb A_E)`$, apply the [adelic Minkowski second theorem](grh_minkowski_second.md) over the CM field $`E`$ with finite index set $`n`$. Take its independent rational vectors as the columns $`Y_j`$ of $`Y\in\mathrm{GL}_n(E)`$, and let $`v_j`$ be their integer exponents. Every finite coordinate of $`y^{-1}\iota(Y_j)`$ is integral, and its Euclidean norm over all infinite places and coordinates is at most $`2^{v_j}`$. Thus each entry of $`A=y^{-1}\iota(Y)D_v^{-1}`$ lies in the compact box $`\overline B(0,1)\times\widehat{\mathcal O}_E`$. Writing $`r`$ for the root discriminant of $`E`$ and $`C=\max\{1,(8fNr)^{fN}\}`$, the determinant bound in the same theorem gives

```math
|\det y|_{\mathbb A}\,q^{2\sum_i v_i}\le C.
```

Since $`\det Y\in E^\times`$, the [product formula](../library/neukirch_algebraic_number_theory/assets/lib_product_formula.md) gives $`|\det\iota(Y)|_{\mathbb A}=1`$. Each of the $`f`$ complex places contributes $`2^{2\sum_i v_i}`$ to $`|\det D_v|_{\mathbb A}`$, and each finite place contributes one. Hence $`|\det A|_{\mathbb A}=(|\det y|_{\mathbb A}\,q^{2\sum_i v_i})^{-1}\ge C^{-1}`$.

Write $`B_0=\overline B(0,1)\times\widehat{\mathcal O}_E`$ for the entry box, where $`\overline B(0,1)`$ is the product of the closed unit disks at the infinite places. It is compact because the closed ball at infinity is compact and the [integral finite adeles form a compact subring](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md). We show that for any compact set $`\mathcal K`$ of adelic matrices and any $`\delta>0`$, the matrices $`H\in\mathrm{GL}_n(\mathbb A_E)`$ with $`H\in\mathcal K`$ and $`|\det H|_{\mathbb A}\ge\delta`$ form a compact set in the group.

Let $`U`$ be the product of the open disks of radius $`1/2`$ at infinity and $`\widehat{\mathcal O}_E`$ at the finite places. Since $`E`$ is totally complex of degree $`2f`$, the [volume-one fundamental domain theorem](grh_exists_has_fund_domain_to_adele.md) gives a measurable fundamental domain $`F`$ for $`\iota(E)`$ with ordinary area at each complex place and finite-place normalization $`\mathrm{vol}_f(\widehat{\mathcal O}_E)=2^f/\sqrt{|\mathrm{disc}E|}=(2/r)^f`$. Thus $`c_E=\mathrm{vol}(U)=(\pi/4)^f(2/r)^f=(\pi/(2r))^f`$.

For a finite index set $`I`$ and idèles $`h_i`$ ($`i\in I`$), put $`S=\prod_{i\in I}h_iU`$. Identifying vectors with columns, apply the [Haar scaling formula](grh_volume_map_mul_mul_adele.md) with left multiplier $`\mathrm{diag}(h_i)`$ and right multiplier $`1`$. This gives $`\mathrm{vol}(S)=c_E^{|I|}\prod_i|h_i|_{\mathbb A}`$. The rational translates of $`F^I`$ partition $`\mathbb A_E^I`$, so integrating $`\sum_{\xi\in E^I}\mathbf 1_S(x+\iota(\xi))`$ term by term and translating each integral gives

```math
\int_{F^I}\#\{\xi\in E^I:x+\iota(\xi)\in S\}\,dx=\mathrm{vol}(S).
```

In each nonempty fiber choose one point $`\eta`$. Subtraction of $`\eta`$ injects that fiber into $`\{u\in E^I:\iota(u)\in S-S\}`$. For each such $`u`$, the infinite components of $`h_i^{-1}\iota(u_i)`$ have modulus strictly less than one by the triangle inequality, and its finite component is integral because $`\widehat{\mathcal O}_E`$ is an additive subgroup. Since $`F^I`$ has volume one, the number of rational vectors satisfying these coordinate conditions is at least $`\mathrm{vol}(S)`$.

Let $`t_\infty`$ be the idèle equal to $`2`$ at infinity and $`1`$ at the finite places. Choose an integer $`k\ge0`$ so that $`\delta q^{2k}>(2r)^f`$. For each such $`H`$, the scalar idèle $`h=t_\infty^k\det H`$ satisfies $`c_E|h|_{\mathbb A}\ge c_E\delta q^{2k}>\pi^f>1`$. The one-coordinate bound therefore gives a nonzero $`a\in E`$ with $`b=h^{-1}\iota(a)\in B_0`$. Then $`\iota(a)`$ belongs to the fixed compact set $`t_\infty^k\det(\mathcal K)B_0`$. The [diagonal copy of a number field in its adeles is discrete](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md) and hence closed as a subgroup, so only finitely many such $`a`$ occur.

Now $`(\det H)^{-1}=t_\infty^k b\,\iota(a^{-1})`$ ranges in a finite union of compact sets. Since $`H^{-1}=(\det H)^{-1}\mathrm{adj}(H)`$ and the adjugate is polynomial in the entries of $`H\in\mathcal K`$, the inverses also lie in a fixed compact set. The map $`H\mapsto(H,H^{-1})`$ embeds the group as the closed set of pairs $`(P,Q)`$ satisfying $`PQ=QP=I`$. The entry condition $`H\in\mathcal K`$ and the threshold $`|\det H|_{\mathbb A}\ge\delta`$ are closed in the group by continuity. Their intersection is therefore a closed subset of the compact set obtained by restricting the two matrix coordinates to their compact bounds.

Apply this with $`\mathcal K=B_0^{n\times n}`$ and $`\delta=C^{-1}>0`$, and call the resulting compact set $`M`$. The entry and determinant estimates give $`A\in M`$, hence $`Y\in\mathcal P_M(v,y)`$. If $`|\det y|_{\mathbb A}\ge1`$, the displayed inequality gives $`\sum_i v_i\le c`$ for $`c=\lfloor\log_{q^2} C\rfloor`$. When $`N=0`$, the profile is empty and the matrix group is a singleton, so take $`M=\{1\}`$ and $`c=0`$. For $`g\in G`$, take $`y=Xg`$, the point of the [translated space](../definitions/grh_space_move.md). Its determinant has [idèle module one](../assets/grh_idele_abs_det_x.md) (in particular at least one), so the chosen profile satisfies $`\sum_i v_i\le c`$, and $`y^*\iota(J)y=J_s`$.

Taking $`\mathcal K=B_0^{n\times n}`$ and $`\delta=1`$ in the same argument gives the compact set $`L`$ of invertible adelic matrices with entries in $`B_0`$ and determinant module at least one. Put $`M_1=ML\cup M`$, which is compact.

For $`g\in G`$, $`v\in\mathbb Z^n`$, and $`Z\in\mathcal P_{M_1}(v,Xg)`$, put $`y=Xg`$, $`a=y^{-1}\iota(Z)D_v^{-1}\in M_1`$, and $`T=Z^*JZ`$. Since $`y^*\iota(J)y=J_s`$, the [Gram rule for inverses](grh_gram_inv_of_gram_eq.md) gives $`(y^{-1})^*J_s y^{-1}=\iota(J)`$. The embedding $`\iota`$ commutes with conjugation and $`D_v^{-1}`$ is self-adjoint. Applying the [Gram rule for products](grh_gram_mul_of_gram_eq.md) to the factors of $`a`$ therefore gives

```math
a^*J_s a=D_v^{-1}\iota(T)D_v^{-1}.
```

Let $`B\subseteq\mathbb A_E`$ be the union over $`i,j\in n`$ of the images of $`M_1`$ under $`b\mapsto(b^*J_s b)_{ij}`$. Each map is continuous, so $`B`$ is compact as a finite union of compact sets. It depends only on $`M_1`$ and $`J_s`$. Taking the $`(i,j)`$ entry of the identity and using the diagonal entries of $`D_v^{-1}`$ gives

```math
2_\infty^{-(v_i+v_j)}\iota(T_{ij})\in B.\qquad\text{(1)}
```

Here $`2_\infty`$ is the idèle equal to $`2`$ at infinity and $`1`$ at the finite places. Let $`\mathcal T_v`$ be the set of such Gram matrices $`T`$ realized by some $`g`$ and $`Z`$ for the profile $`v`$. These matrices are Hermitian because $`J`$ [is Hermitian](../assets/grh_conj_transpose_j.md). Applying the counting bound for Hermitian matrices in scaled compact sets to the compact set of matrices with entries in $`B`$ gives a finite constant $`C_2`$ such that, with $`a_+=\max(a,0)`$,

```math
\#\mathcal T_v\le C_2 q^{H(v)},\qquad H(v)=\sum_{i,j}(v_i+v_j)_+ .\qquad\text{(2)}
```

The vanishing bound for scaled elements of $`E`$ in a compact set gives an integer $`d`$ such that (1) forces $`T_{ij}=0`$ whenever $`v_i+v_j< d`$. Take the profile $`v`$ and basis $`Y`$ chosen for $`y=Xg`$. Since $`J`$ [is invertible](../assets/grh_is_unit_j.md), so is $`Y^*JY`$. A nonzero term in its determinant expansion supplies a permutation $`\sigma`$ of $`n`$ for which every entry $`(Y^*JY)_{i,\sigma(i)}`$ is nonzero. Consequently,

```math
v_i+v_{\sigma(i)}\ge d\quad\text{for every }i,\qquad \sum_i v_i\le c.\qquad\text{(3)}
```

For the empty index set the permutation and the determinant term are the empty ones.

Let $`F(g)`$ be the count in the statement. For the chosen $`v,Y`$ at $`g`$, put $`a=y^{-1}\iota(Y)D_v^{-1}\in M`$. Every matrix counted by $`F(g)`$ satisfies

```math
D_v\iota(Y^{-1}\xi)=a^{-1}y^{-1}\iota(\xi)\in M^{-1}X^{-1}\Omega.
```

The set on the right is compact by continuity of the matrix operations. The map $`\xi\mapsto Y^{-1}\xi`$ is injective. Applying the dyadic-box counting bound on the index set $`n\times t`$ with exponent $`-v_i`$ at each coordinate $`(i,j)`$ gives a finite constant $`C_1`$, independent of $`v`$ and $`g`$, such that

```math
F(g)\le C_1 q^{2m A(v)},\qquad A(v)=\sum_i(-v_i)_+ .\qquad\text{(4)}
```

Put $`W(a,j)=(a-v_j)_+`$, $`w_{ij}=W(v_i,j)`$, and $`D(v)=\sum_{i,j}w_{ij}`$. Apply the preceding box count with $`I=n\times n`$ and $`h_{ij}=2_\infty^{w_{ij}}`$. The finite components of these idèles are one, and each complex place contributes $`2^{2w_{ij}}`$ to $`|h_{ij}|_{\mathbb A}`$. The scaled box thus has volume $`c_E^{N^2}q^{2D(v)}`$, and every rational difference counted above belongs to $`\mathcal L_v`$ below. With $`C_0=c_E^{-N^2}`$ this gives

```math
q^{2D(v)}\le C_0\#\mathcal L_v,
```

where $`\mathcal L_v`$ is the set of $`u\in\mathrm{Mat}_{n\times n}(E)`$ for which every $`2_\infty^{-w_{ij}}\iota(u_{ij})`$ has absolute value strictly less than one at every infinite place and belongs to $`\widehat{\mathcal O}_E`$ in its finite component. The finite scaling is one, so the image of $`u_{ij}`$ in the finite adeles belongs to $`\widehat{\mathcal O}_E`$, which means $`u_{ij}`$ is integral over $`\mathbb Z`$. If $`v_i\le v_j`$, then $`w_{ij}=0`$, so $`u_{ij}=0`$ because a nonzero algebraic integer cannot have absolute value strictly less than one at every infinite place.

For $`u\in\mathcal L_v`$, set $`R=I+u^{\mathsf T}`$. If $`v_j\le v_i`$, then $`u_{ji}=0`$, so $`R_{ij}=I_{ij}`$. By the determinant rule for a matrix unitriangular with respect to these levels, $`\det R=1`$. The matrix $`D_v\iota(R)D_v^{-1}`$ belongs to $`L`$. Its diagonal entries are one, and its off-diagonal entry $`(i,j)`$ vanishes if $`v_j\le v_i`$. When $`v_j>v_i`$, the entry is $`2_\infty^{-w_{ji}}\iota(u_{ji})`$, which lies in $`B_0`$ by the definition of $`\mathcal L_v`$. The determinant is one. It follows that

```math
y^{-1}\iota(YR)D_v^{-1}=a\,D_v\iota(R)D_v^{-1}\in ML.
```

Hence $`u\mapsto Y(I+u^{\mathsf T})`$ is an injection into $`\mathcal P_{M_1}(v,y)`$, and

```math
q^{2D(v)}\le C_0\#\mathcal P_{M_1}(v,y).\qquad\text{(5)}
```

Set $`P(v)=\sum_i\lfloor |v_i|/2\rfloor`$ and $`K=9B_*`$, where $`B_*=(2c-Nd+|d|)_+`$. By (3), the nonnegative differences $`v_j+v_{\sigma(j)}-d`$ sum to at most $`2c-Nd`$, so $`|v_j+v_{\sigma(j)}|\le B_*`$ for each $`j`$. Hence $`2\lfloor |v_i|/2\rfloor\le W(0,i)+W(0,\sigma(i))+K`$. The same bound on the pair sums gives

```math
\begin{aligned}
W(0,\sigma(i)) &\le (v_i)_++B_*,\\
(v_i+v_j)_+ &\le W(v_i,\sigma(j))+B_*,\\
2(v_i)_+ &\le W(v_i,j)+W(v_i,\sigma(j))+B_*.
\end{aligned}
```

For the last inequality, when $`v_i>0`$ use $`W(v_i,j)+W(v_i,\sigma(j))\ge 2v_i-v_j-v_{\sigma(j)}`$. The three bounds give $`2(W(0,\sigma(i))+(v_i+v_j)_+)\le W(v_i,j)+3W(v_i,\sigma(j))+K`$. Summing and reindexing by $`\sigma`$ yields

```math
2P(v)+2N A(v)+2H(v)\le (N+N^2)K+2A(v)+4D(v).
```

For each $`i\in n`$, the rank hypothesis gives $`(2m+1)W(0,i)\le N W(0,i)`$. Summing also covers the empty index set. Using this bound and $`N+N^2\le (N+1)^2`$ gives

```math
P(v)+2mA(v)+H(v)\le 2D(v)+(N+1)^2K.
```

Define $`\omega(v)=q^{-P(v)-H(v)}`$. By (4) and (5), for the profile chosen at each $`g`$,

```math
F(g)\le C_0 C_1 q^{(N+1)^2K}\,\omega(v)\#\mathcal P_{M_1}(v,Xg).\qquad\text{(6)}
```

Let $`B_G`$ be the preimage under the [adelic matrix map](../definitions/grh_g_mat.md) of the underlying matrices of $`M_1M_1^{-1}`$. That matrix set is compact, and the adelic matrix map on $`G`$ is a closed embedding, so $`B_G`$ is compact. For each $`v`$ and $`T\in\mathcal T_v`$, choose one realizing pair $`(g_0,Z_0)=(g_{v,T},Z_{v,T})`$. For a basis $`Z\in\mathcal P_{M_1}(v,Xg)`$ with $`Z^*JZ=T`$, the rational matrix $`\gamma_0=Z_0Z^{-1}`$ preserves $`J`$. Indeed, $`Z_0`$ carries $`J`$ to $`T`$, and $`Z^{-1}`$ [carries](../assets/grh_gram_inv_of_gram_eq.md) $`T`$ back to $`J`$, so the [Gram rule for the product](../assets/grh_gram_mul_of_gram_eq.md) gives $`\gamma_0^*J\gamma_0=J`$. Its image under the [rational unitary embedding](../definitions/grh_rat_embed.md) is $`\gamma=X^{-1}\iota(\gamma_0)X\in\Gamma`$, using the [entrywise map on unitary groups](../definitions/grh_u_map.md). The two profile conditions give

```math
g_0^{-1}\gamma g=\bigl((Xg_0)^{-1}\iota(Z_0)D_v^{-1}\bigr)\bigl((Xg)^{-1}\iota(Z)D_v^{-1}\bigr)^{-1}\in M_1M_1^{-1}
```

in adelic matrix coordinates. This means $`\gamma g\in g_{v,T}B_G`$. The map $`Z\mapsto(T,\gamma)`$ is injective for fixed $`v`$ and $`g`$. Indeed, $`T`$ fixes the chosen $`Z_0`$, the [injectivity of the rational unitary map](../assets/grh_rat_embed_injective.md) lets us recover $`\gamma_0`$ from $`\gamma`$, and $`Z=\gamma_0^{-1}Z_0`$.

Define the nonnegative measurable function

```math
\Psi(h)=\sum_{v\in\mathbb Z^n}\sum_{T\in\mathcal T_v}\omega(v)\,\mathbf 1_{g_{v,T}B_G}(h).
```

The sums are countable by (2) and the finiteness of $`n`$. Each translated compact set $`g_{v,T}B_G`$ is Borel in $`G`$. The injection and (6) give the pointwise bound $`F(g)\le C_0C_1q^{(N+1)^2K}\sum_{\gamma\in\Gamma}\Psi(\gamma g)`$.

We now apply the general quotient unfolding identity: if a group $`H`$ with measurable inversion acts measurably on a measurable space $`X`$, $`\nu`$ is an $`s`$-finite inversion-invariant measure on $`H`$ admitting a cutoff on $`X`$, $`\mu`$ is an $`s`$-finite $`H`$-invariant measure on $`X`$, and $`d\mu_{\mathrm{quot}}=\beta\,d\mu`$ is the quotient measure on $`X`$ weighted by the chosen cutoff $`\beta`$, then every measurable function $`f\colon X\to[0,\infty]`$ satisfies

```math
\int_X^{-}\left(\int_H^{-} f(h\cdot x)\,d\nu(h)\right)d\mu_{\mathrm{quot}}(x)=\int_X^{-} f(x)\,d\mu(x).
```

Here $`H=\Gamma`$ is a discrete subgroup of the second-countable locally compact Hausdorff group $`X=G`$, so $`\Gamma`$ is countable with measurable inversion and its left-multiplication action on $`G`$ is measurable; counting measure $`\nu`$ on $`\Gamma`$ is $`s`$-finite and inversion-invariant. The subgroup discreteness and the stated topological hypotheses on $`G`$ give a counting-measure cutoff by [the discrete-subgroup cutoff theorem, part 3](grh_adelic_cutoff_finite_volume_level.md), so the chosen weight $`\beta`$ defining $`d\mu_V=\beta\,d\mu_G`$ is a cutoff. Together with the $`s`$-finiteness and left invariance of the Haar measure $`\mu_G`$ on $`G`$, the unfolding identity applied to $`\Psi`$ identifies the lower integral of $`\sum_{\gamma\in\Gamma}\Psi(\gamma g)`$ against $`\mu_V`$ with the lower integral of $`\Psi`$ against $`\mu_G`$. Integrating the sum term by term and using left invariance gives

```math
\mathrm{vol}_G(B_G)\sum_{v\in\mathbb Z^n}\omega(v)\#\mathcal T_v
\le C_2\mathrm{vol}_G(B_G)\sum_{v\in\mathbb Z^n}q^{-P(v)}.
```

The Haar volume is finite by compactness. The remaining sum is bounded by the product over $`i\in n`$ of $`\sum_{k\in\mathbb Z}q^{-\lfloor |k|/2\rfloor}`$ by the sum-of-products bound for nonnegative extended reals. Splitting the integer sum into nonnegative and negative indices reduces it to sums with exponents $`\lfloor r/2\rfloor`$ for nonnegative integers $`r`$. Splitting those into even and odd $`r`$ gives geometric series with ratio $`q^{-1}<1`$. The product is finite, with the empty product equal to one. The pointwise bound and monotonicity of the lower integral give the asserted finiteness.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/Defs.lean#L73-L127)

Supporting Lean sources used in the proof:
- [Compactness theorem for profile bases](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MahlerForms.lean#L54-L61)
- [Compactness](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MinkowskiSecond.lean#L142-L143) of $`\overline B(0,r)\times\widehat{\mathcal O}_E`$
- [Compactness of adelic](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MahlerForms.lean#L28-L39) $`\mathrm{GL}_n`$ with bounded entries and determinant module
- [Gram-entry compactness bound](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MahlerForms.lean#L43-L48)
- [Hermitian matrix counting bound](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/Defs.lean#L48-L59)
- [Vanishing bound for scaled field elements in a compact set](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MahlerForms.lean#L16-L24)
- [Dyadic-box counting bound](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MinkowskiSecond.lean#L201-L213)
- [Minkowski's first theorem with multiplicity](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MinkowskiSecond.lean#L37-L46)
- [Determinant idèle module of a nonnegative dyadic diagonal matrix](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MinkowskiSecond.lean#L148-L149)
- [Vanishing of algebraic integers with all infinite norms below one](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MinkowskiSecond.lean#L18-L20)
- [Unitriangular determinant rule](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L137-L139)
- [Closed embedding](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MinkowskiSecond.lean#L95-L99) of $`G`$ into adelic matrices
- [Discreteness](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/RationalPoints.lean#L202-L205) of $`\Gamma`$ in $`G`$
- [Existence of a counting-measure cutoff for discrete subgroups](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/QuotientMeasure/Unimodular.lean#L82-L82)
- [Quotient unfolding formula](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/QuotientMeasure/Packing.lean#L91-L93)
- [Sum-of-products bound](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MinkowskiSecond.lean#L197-L199)

```lean
/-- For V = (J, x), a compact set Ω of adelic n×t matrices and 2t < n (or n = 0), the number of
rational n×t matrices ξ with (xgx⁻¹)⁻¹ξ ∈ Ω has finite integral in g over Γ\G for
`Space.quotMeasure`.

Known result: Reduction theory: Mahler-Godement compactness, finite covolume, adelic Minkowski
theorems. -/
lemma lintegral_encard_ne_top {t} [Fintype t] {Ω} (hΩ : IsCompact Ω) (z : Nonempty n → 2 * card t <
    card n) : ∫⁻ g, {ξ : Matrix n t E | (V.toRatCoords g).1⁻¹.1 * ξ.map toAdele ∈ Ω}.encard
  ∂V.quotMeasure ≠ ⊤ := ne_of_lt ((exists_isCompact_profileBases E n).rec fun M ⟨c, hM, h₀⟩ ↦ by
  have hN := (hM.mul
    (isCompact_setOf_le_ideleAbs_det isCompact_closedBall_prod_integral.matrix one_pos)).union hM
  choose S hS s using exists_compact_gram_entry hN isCompact_singleton
  obtain ⟨⟨d, hd⟩, ⟨C, _, k⟩, ⟨C₁, _, h₁⟩, b⟩ := exists_eq_zero_of_zpow_mul_mem hS,
    encard_hermitian_le (n' := n) hS.matrix,
    encard_le_of_dyadic_box ((hM.prod hΩ).image_auto fun (a, b) (j, i) ↦ (a.2 * V.x.2 * b) i j),
    G.isClosedEmbedding_mat.isCompact_preimage ((hN.mul hN.inv).image_auto (·.1))
  let K := 9 * (2 * c - card n * d + |d|).toNat
  choose! A r a hr using (@id <| ∃ g, ∃ Z ∈ profileBases _ · (V.move g).x, star Z.1 * V.J * Z = ·)
  have m {β ω : _ → _} (p : Σ x, Elem (β x)) := (@measurable_const ℝ≥0∞ _ (borel _) _ (ω
    p.1)).indicator (measurable_const_mul (A p.1 p.2.1)⁻¹ b.measurableSet)
  grw [lintegral_mono fun g ↦ ?_, lintegral_orbitMeasure_lintegral
    (.tsum (L := .unconditional _) m), lintegral_tsum (m · |>.aemeasurable),
    lintegral_indicator_const_le]
  simp [ENNReal.tsum_sigma'] at b ⊢
  grw [k, (mul_assoc ..).le, mul_div_le, ENNReal.tsum_mul_left, ENNReal.tsum_mul_left,
    @tsum_prod_le_prod_tsum _ _ ℤ ((2 ^ numInfPlaces E)⁻¹ ^ ·.natAbs.div2),
    le_of_add_le_left (tsum_nat_add_neg (by simp)).ge]; swap
  choose x Y v hx using h₀ _
  have ⟨σ, _, hσ⟩ := exists_ne_zero_of_sum_ne_zero ((star Y * V.isUnit_J.unit * Y).det_ne_zero
    ∘ (det_apply _).trans)
  have h i m := sub_nonneg.2 (not_lt.1 (prod_ne_zero_iff.1 (right_ne_zero_of_smul hσ) i m
    <| hd _ · (s (V.move g).3 (.inr v) ..))); have hy i := single_le_sum h (mem_univ i)
  grw [h₁ (-x ·.2) _ (vec_bijective.1.comp Y⁻¹.1.mul_right_injective_of_invertible).injOn fun ξ _ ↦
    ⟨(_, _), ⟨v, ‹_›⟩, by ext1; simp [dyadicDiag, move, toRatCoords, ← Matrix.map_mul, ← map_inv]⟩,
    lintegral_count, ENNReal.tsum_comm, ← ENNReal.tsum_prod, ← tsum_comp_le_tsum_of_injective (f :=
    fun Z : profileBases _ x _ ↦ ⟨⟨x, _, IsSelfAdjoint.conjugate' V.conjTranspose_J _, s (V.move
    g).3 Z.2⟩, _, ⟨_, gram_mul_of_gram_eq (hr x _ ⟨_, _, Z.2, rfl⟩) (gram_inv_of_gram_eq rfl)⟩,
    rfl⟩) (by simp +contextual [Function.Injective, V.ratEmbed_injective.eq_iff]), funext fun Z ↦
    indicator_of_mem (by exact ⟨_, Set.mul_mem_mul (a x _ ⟨_, _, Z.2, rfl⟩)
    (inv_mem_inv.2 Z.2), by simp [move, ratEmbed, toRatCoords, G.mat, U.map]⟩) _]
  let W a j := (a - x j).toNat
  simp [σ.sum_comp, ideleAbs_det_x] at hy hx ⊢
  grw [mul_div, ← mul_assoc, mul_rotate' _ (C₁ * 2 ^ (numInfPlaces E * (card n).succ ^ 2 * K)),
    ← encard_image_le (Y.2 * ·.1 - 1 |>.vec), ← encard_mono fun u k ↦ ?_,
    ← minkowski_first (dyadicDiag fun (i, j) ↦ W (x i) j), ideleAbs_det_dyadicDiag_natCast,
    prod_pow_eq_pow_sum, ← ENNReal.inv_pow, ← division_def]
  have : ∑ i, (2 * (x i).natAbs.div2 + ∑ j, 2 * (W 0 (σ i) + (x i + x j).toNat)) ≤ ∑ i, (K + W 0 i +
    W 0 (σ i) + ∑ j, (W (x i) j + 3 * W (x i) (σ j) + K)) := by clear * - h hy hx; gcongr <;> grind
  have := sum_mono fun i ↦ mul_le_mul_left (z ⟨i⟩) (W 0 i)
  simp [← mul_sum, σ.sum_comp, ← pow_mul, ← pow_add, ← mul_add, ENNReal.le_div_iff_mul_le,
    mul_assoc, sum_prod_type] at *; gcongr 3; simp; lia
  have e p (h : x p.1 ≤ x p.2) : u p = 0 := by grind [eq_zero_of_norm_Φ, by
    simpa [dyadicDiag, ← map_inv, pi_norm_lt_iff, h, W] using k p]
  use Y * .mk'' (1 + (of u.curry)ᵀ)
    (by rw [det_eq_one_of_unitriangular (lev := x)] <;> simp +contextual [e]), .inl
    ⟨_, v, _, ⟨fun i j ↦ ?_, by simp [field]⟩, mul_inv_cancel_left ..⟩, by simp [funext_iff]
  have := (k (j, i)).imp_left (·.out.le); revert this
  by_cases i = j <;> cases le_total (x j) (x i) <;> simp [*, dyadicDiag, W, ← map_inv
    diagGL, -map_inv, mul_comm, _root_.zpow_sub, mul_assoc]
  simp [← tsum_even_add_odd (f := (_ ^ ·.div2)), one_lt_pow₀, ENNReal.tsum_add, b.measure_lt_top,
    mul_lt_top_iff, Ne.lt_top, *])
```

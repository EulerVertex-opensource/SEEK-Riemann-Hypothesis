---
type: lemma
title: "Zero archimedean slices compose along base-adapted splittings"
status: draft
source:
  kind: note
depends_on: [grh_eq_of_integrated_zero_term_eq, grh_is_adapted_hom_source, grh_zero_term_integrated, grh_gap_zero_term_congr, grh_exists_has_fund_domain_to_adele, grh_zero_term_apply, grh_apply_vec_at_point_add, grh_data_ext, grh_frame_at_hom_source, grh_gram_at_point_eq_map]
uses_definitions: [grh_is_base_adapted, grh_real_slice, grh_vac_vector, grh_weil_data, grh_splitting_comp, grh_pair_fock, grh_space_hom, grh_adapted_hom_basis, grh_integrated, grh_proj_real, grh_mixed_model, grh_frame_at, grh_std_form_2, grh_adelic_heis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "slice_zero_comp"
  module: "New.Exchange.EqualRankValue"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/EqualRankValue.lean"
  lines: "35-39"
  statement_hash: "66bc4390bb0d"
  proof_hash: "bb2a5b32f73a"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n',r,r',p,b`$ be finite index sets, and let $`s,s',t',u`$ be sign functions on $`n,n',r',b`$, respectively, with values in $`\mathbb Z^\times=\{\pm1\}`$. Take framed Hermitian spaces $`W,W',U,V'`$ with index and sign pairs $`(n,s),(n',s'),(b,u),(r',t')`$, respectively. The adelic frame of each space puts its Gram matrix in diagonal sign form at every infinite place and in identity form at the finite places.

Let $`A`$ be a splitting of $`W'`$ over $`W`$ with hyperbolic index set $`p`$, and let $`B`$ be a splitting of $`W`$ over $`V'`$ with hyperbolic index set $`r`$. Assume both splittings are base-adapted, meaning that the concatenated adelic frame $`(l,k,\iota)`$ has orthonormal columns at each infinite place and integral entries at the finite places. Write $`A\circ B`$ for the [composite splitting](../definitions/grh_splitting_comp.md) of $`W'`$ over $`V'`$ indexed by the disjoint union $`p\sqcup r`$.

For a sign function $`a`$ on an index set $`m`$, the [Fock space of the pair](../definitions/grh_pair_fock.md) $`\mathcal F_{a,u}`$ is the Gaussian reproducing Fock space on the complex coordinates indexed by $`(\tau,i,j)`$, with $`\tau`$ an infinite place of $`E`$, $`i\in b`$, and $`j\in m`$, and with sign $`u(i)a(j)`$ on that coordinate. For a base-adapted splitting $`D`$ with hyperbolic index set $`q`$, the [archimedean slice](../definitions/grh_real_slice.md) $`S_{D,U}(0)`$ is the slice at the zero $`b\times q`$ adelic matrix. It evaluates the mixed model of the induced splitting on $`\mathrm{Hom}_E(-,U)`$ at the zero archimedean coordinate.

Then for every $`y\in\mathcal F_{s',u}`$, the following equality holds in $`\mathcal F_{t',u}`$.

```math
S_{A\circ B,U}(0)(y)
=S_{B,U}(0)\bigl(S_{A,U}(0)(y)\bigr).
```

## Proof

Write $`C=A\circ B`$ and let $`X_0=\mathrm{Hom}(W',U)`$, $`X_1=\mathrm{Hom}(W,U)`$, and $`X_2=\mathrm{Hom}(V',U)`$, where $`\mathrm{Hom}(X,U)`$ is the [framed space of maps](../definitions/grh_space_hom.md) from $`X`$ to $`U`$. The frame of $`C`$ is obtained by multiplying the frame of $`A`$ by the block diagonal matrix with identity on the hyperbolic coordinates of $`A`$ and the frame of $`B`$ on the remaining coordinates, then permuting columns. These operations preserve orthonormality at the infinite places and integrality at the finite places, so $`C`$ is base-adapted. For $`D=A,B,C`$, [the adaptedness of the induced splitting on Hom](grh_is_adapted_hom_source.md) gives the adaptedness of the induced splitting $`\mathrm{Hom}(D,U)`$ at the identity and in the [adapted adelic basis](../definitions/grh_adapted_hom_basis.md) of the Hom space attached to $`U`$. Let $`Z_D`$ denote the zero-term map on the adelic vacuum models for this induced splitting, and let $`S_D=S_{D,U}(0)`$. Thus $`Z_A`$ maps $`\mathcal S(X_0)`$ to $`\mathcal S(X_1)`$, $`Z_B`$ maps $`\mathcal S(X_1)`$ to $`\mathcal S(X_2)`$, and $`Z_C`$ maps $`\mathcal S(X_0)`$ to $`\mathcal S(X_2)`$.

Write $`I_j(v)=I_{X_j}(v)`$ for the [integrated Heisenberg representation](../definitions/grh_integrated.md) on $`\mathcal S(X_j)`$ applied to a Fock vector $`v`$ for $`X_j`$, and write $`P_j=I_j(e_j)`$ for the [archimedean vacuum projection](../definitions/grh_proj_real.md) $`P^\infty_{X_j}`$, where $`e_j`$ is the Gaussian vacuum vector for $`X_j`$. The coordinate of the zero adelic matrix in the definition of $`S_{D,U}`$ is the zero vector. Consequently, [the zero term of an integrated vector](grh_zero_term_integrated.md) for $`D`$ from $`X_j`$ to $`X_k`$ gives, for every input Fock vector $`v`$ and every $`g\in\mathcal S(X_j)`$,

```math
Z_D\bigl(I_j(v)g\bigr)=I_k(S_Dv)\bigl(Z_D(P_jg)\bigr).
```

By the vacuum condition in the definition of a [mixed model](../definitions/grh_mixed_model.md), the slice at zero sends the vacuum to the vacuum, since its scalar factor is $`\exp(0)=1`$. In particular, $`S_Ae_0=e_1`$. Applying the preceding identity with $`D=A`$ and $`v=e_0`$ gives, for every $`f\in\mathcal S(X_0)`$,

```math
Z_A(P_0 f)=P_1\bigl(Z_A(P_0 f)\bigr).
```

Let $`\widetilde C=\mathrm{Hom}(A,U)\circ\mathrm{Hom}(B,U)`$ be the [composite splitting](../definitions/grh_splitting_comp.md) of $`X_0`$ over $`X_2`$, indexed by $`(b\times p)\sqcup(b\times r)`$, and write $`Z_{\widetilde C}`$ for its zero-term map. For $`D=A,B,C`$, write $`K_D,H_D`$ for the source isotropic frame and residual inclusion in standard adelic coordinates, and $`k_D,i_D`$ for the corresponding matrices of the induced splitting $`\mathrm{Hom}(D,U)`$. Write $`J_a`$ for the [standard diagonal adelic form](../definitions/grh_std_form_2.md) of signs $`a`$; since its diagonal entries are $`\pm 1`$ at infinite places and $`1`$ at finite places, $`J_a^2=I`$. For a source splitting $`D`$ with ambient signs $`a`$, residual signs $`c`$, and hyperbolic index set $`q`$, put $`H_D^\vee=J_c H_D^*J_a`$ and $`M_q=(x_U^{-1})^*\otimes I_q`$, where $`x_U`$ is the adelic frame of $`U`$. Because $`x_U`$ is invertible, $`M_q`$ is invertible with inverse $`x_U^*\otimes I_q`$. By definition of the [adelic frame](../definitions/grh_frame_at.md), evaluating the frame of $`\mathrm{Hom}(D,U)`$ at the identity and in basis $`M_q`$ has second and third column blocks $`k_DM_q`$ and $`i_D`$, so the [induced Hom frame formula](grh_frame_at_hom_source.md) gives

```math
k_DM_q=J_u\otimes(K_D^*J_a)^{\mathsf T},
\qquad i_D=I_b\otimes(H_D^\vee)^{\mathsf T}.
```

Source composition gives $`K_C=[K_A\mid H_AK_B]`$ and $`H_C=H_AH_B`$, since the intermediate adelic frame of $`W`$ cancels in standard coordinates. Inserting $`J_s^2=I`$ in the two products gives

```math
(H_AK_B)^*J_{s'}=K_B^*J_s^2H_A^*J_{s'}=K_B^*J_s H_A^\vee,
\qquad H_C^\vee=J_{t'}H_B^*J_s^2H_A^*J_{s'}=H_B^\vee H_A^\vee.
```

Transposing the first identity yields $`(K_C^*J_{s'})^{\mathsf T}=[(K_A^*J_{s'})^{\mathsf T}\mid (H_A^\vee)^{\mathsf T}(K_B^*J_s)^{\mathsf T}]`$. Let $`\sigma\colon(b\times p)\sqcup(b\times r)\xrightarrow{\sim} b\times(p\sqcup r)`$ be the canonical bijection sending $`\mathrm{inl}(j,x)\mapsto(j,\mathrm{inl}(x))`$ and $`\mathrm{inr}(j,y)\mapsto(j,\mathrm{inr}(y))`$, and let $`P_\sigma`$ be the corresponding permutation matrix, so that right multiplication by $`P_\sigma`$ reindexes columns by $`\sigma`$. Applying the mixed-product property of the Kronecker product to the second block gives

```math
J_u\otimes\bigl((H_A^\vee)^{\mathsf T}(K_B^*J_s)^{\mathsf T}\bigr)
=\bigl(I_b\otimes(H_A^\vee)^{\mathsf T}\bigr)\bigl(J_u\otimes(K_B^*J_s)^{\mathsf T}\bigr)
=i_Ak_BM_r.
```

Reindexing the columns of $`k_CM_{p\sqcup r}=J_u\otimes(K_C^*J_{s'})^{\mathsf T}`$ by $`\sigma`$ therefore yields

```math
k_CM_{p\sqcup r}P_\sigma=[k_AM_p\mid i_Ak_BM_r]=[k_A\mid i_Ak_B]\mathrm{diag}(M_p,M_r).
```

Because $`M_{p\sqcup r}=(x_U^{-1})^*\otimes I_{p\sqcup r}`$ is diagonal in the second tensor factor, $`M_{p\sqcup r}P_\sigma=P_\sigma\mathrm{diag}(M_p,M_r)`$. Multiplying on the right by $`\mathrm{diag}(M_p^{-1},M_r^{-1})`$ gives $`k_CP_\sigma=[k_A\mid i_Ak_B]`$. Transposing the second identity $`H_C^\vee=H_B^\vee H_A^\vee`$ and applying the mixed-product property gives

```math
i_C=I_b\otimes(H_B^\vee H_A^\vee)^{\mathsf T}
=I_b\otimes\bigl((H_A^\vee)^{\mathsf T}(H_B^\vee)^{\mathsf T}\bigr)
=\bigl(I_b\otimes(H_A^\vee)^{\mathsf T}\bigr)\bigl(I_b\otimes(H_B^\vee)^{\mathsf T}\bigr)
=i_Ai_B.
```

On the other hand, by definition of the composite splitting $`\widetilde C=\mathrm{Hom}(A,U)\circ\mathrm{Hom}(B,U)`$, its standard-coordinate isotropic frame and residual inclusion are $`k_{\widetilde C}=[k_A\mid i_Ak_B]`$ and $`i_{\widetilde C}=i_Ai_B`$, since the intermediate adelic frame of $`X_1`$ cancels. Thus $`k_CP_\sigma=k_{\widetilde C}`$ and $`i_C=i_{\widetilde C}`$. Write $`k_C^{\mathrm{rat}},i_C^{\mathrm{rat}}`$ and $`k_{\widetilde C}^{\mathrm{rat}},i_{\widetilde C}^{\mathrm{rat}}`$ for the rational isotropic frames and inclusions of $`\mathrm{Hom}(C,U)`$ and $`\widetilde C`$. Multiplying on the left by the invertible adelic frame $`x_{X_0}`$ of $`X_0`$ (and on the right by $`x_{X_2}^{-1}`$ for the inclusions), using that $`P_\sigma`$ has $`0`$-$`1`$ entries, and applying the injectivity of the diagonal embedding $`E\hookrightarrow\mathbb A_E`$ gives $`k_C^{\mathrm{rat}}P_\sigma=k_{\widetilde C}^{\mathrm{rat}}`$ and $`i_C^{\mathrm{rat}}=i_{\widetilde C}^{\mathrm{rat}}`$. With $`J_{X_0}`$ the rational Gram matrix of $`X_0`$, isotropy of $`\mathrm{Hom}(C,U)`$ gives $`(k_C^{\mathrm{rat}})^*J_{X_0}k_{\widetilde C}^{\mathrm{rat}}=(k_C^{\mathrm{rat}})^*J_{X_0}k_C^{\mathrm{rat}}P_\sigma=0`$. Hence the [zero-term congruence for splittings](grh_gap_zero_term_congr.md) gives $`Z_C=Z_{\widetilde C}`$.

For any finite index set $`I`$, put $`Q_I=\mathbb A_E^I/E^I`$, where $`E^I`$ is identified with its image under the coordinatewise diagonal embedding $`\iota\colon E\hookrightarrow\mathbb A_E`$, and write $`\pi_I\colon\mathbb A_E^I\to Q_I`$ for the quotient map. Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$ and $`\Phi_w\colon E\hookrightarrow\mathbb C`$ is the chosen complex embedding for $`w\in V_E^\infty`$. Then $`\mathbb C^{V_E^\infty}`$ is Hausdorff and second countable, and so is $`\mathbb A_{E,f}`$: distinct finite adeles differ at some finite place $`w`$, where the local completion $`E_w`$ is Hausdorff with continuous projection $`\mathbb A_{E,f}\to E_w`$, so $`\mathbb A_{E,f}`$ is Hausdorff; moreover, the ring of integral finite adeles $`\widehat{\mathcal O}_E=\prod_w\mathcal O_{E,w}`$ is a compact open subgroup of $`\mathbb A_{E,f}`$ with the product topology and each $`\mathcal O_{E,w}`$ is a discrete valuation ring with finite residue field, so the open subgroups $`N\widehat{\mathcal O}_E`$ ($`N\in\mathbb Z_{>0}`$) form a countable neighborhood base at $`0`$ in $`\mathbb A_{E,f}`$ (every basic open neighborhood of $`0`$ in $`\widehat{\mathcal O}_E`$ restricts only finitely many places to powers of the maximal ideals, which contain $`N\mathcal O_{E,w}`$ for $`N`$ divisible by suitable powers of their residue characteristics) and each quotient $`\widehat{\mathcal O}_E/N\widehat{\mathcal O}_E\cong\prod_{w\mid N}\mathcal O_{E,w}/N\mathcal O_{E,w}`$ is finite. Since $`E`$ is totally complex, the [compact set containing an adelic fundamental domain](grh_exists_has_fund_domain_to_adele.md) $`C_R=\{z\in\mathbb C^{V_E^\infty}:\max_{w\in V_E^\infty}|z_w|\le R\}\times\widehat{\mathcal O}_E`$ has translates by $`\iota(E)`$ covering $`\mathbb A_E`$; projecting to the finite component yields $`\mathbb A_{E,f}=E+\widehat{\mathcal O}_E`$. Because $`E`$ is countable, $`\mathbb A_{E,f}/\widehat{\mathcal O}_E`$ and hence every $`\mathbb A_{E,f}/N\widehat{\mathcal O}_E`$ is countable, so the cosets of the subgroups $`N\widehat{\mathcal O}_E`$ ($`N\in\mathbb Z_{>0}`$) form a countable base of open sets for $`\mathbb A_{E,f}`$. Thus $`\mathbb A_E`$, and therefore each finite product $`\mathbb A_E^I`$, is a Hausdorff, second countable topological abelian group.

Each quotient $`Q_I`$ is therefore compact, Hausdorff, and second countable, for three separate reasons. First, the finite product $`C_R^I\subseteq\mathbb A_E^I`$ is compact and meets every coset of $`E^I`$, so its continuous image $`\pi_I(C_R^I)=Q_I`$ is compact. Second, the open neighborhood $`\mathcal N=\{z\in\mathbb C^{V_E^\infty}:\max_{w\in V_E^\infty}|z_w|<1\}\times\widehat{\mathcal O}_E`$ of $`0`$ in $`\mathbb A_E`$ satisfies $`\mathcal N\cap\iota(E)=\{0\}`$: any $`a\in E`$ with $`\iota(a)\in \mathcal N`$ is integral at every finite place, hence lies in $`\mathcal O_E`$, so its norm $`N_{E/\mathbb Q}(a)=\prod_{w\in V_E^\infty}|\Phi_w(a)|^2`$ is a nonnegative rational integer strictly less than $`1`$ (as $`V_E^\infty`$ is nonempty), forcing $`a=0`$. Thus $`\iota(E)`$ is discrete in $`\mathbb A_E`$, and $`E^I`$ is a discrete subgroup of the Hausdorff topological abelian group $`\mathbb A_E^I`$. Choosing open neighborhoods $`V,W`$ of $`0`$ in $`\mathbb A_E^I`$ with $`V\cap E^I=\{0\}`$ and $`W-W\subseteq V`$, every translate $`x+W`$ meets $`E^I`$ in at most one point, so Hausdorffness of $`\mathbb A_E^I`$ implies that $`E^I`$ is closed in $`\mathbb A_E^I`$. Since $`\pi_I`$ is an open map (for every open $`O\subseteq\mathbb A_E^I`$, $`\pi_I^{-1}(\pi_I(O))=O+E^I`$ is open), whenever $`\pi_I(x)\neq\pi_I(y)`$ we have $`x-y\in\mathbb A_E^I\setminus E^I`$, and continuity of subtraction provides open neighborhoods $`U_x\ni x`$ and $`U_y\ni y`$ with $`U_x-U_y\subseteq\mathbb A_E^I\setminus E^I`$, yielding disjoint open neighborhoods $`\pi_I(U_x)`$ and $`\pi_I(U_y)`$ in $`Q_I`$; hence $`Q_I`$ is Hausdorff. Third, because $`\pi_I\colon\mathbb A_E^I\to Q_I`$ is an open continuous surjection, the image under $`\pi_I`$ of a countable base of $`\mathbb A_E^I`$ is a countable base of $`Q_I`$, so $`Q_I`$ is second countable.

Specialize to $`Q_p=Q_{b\times p}`$, $`Q_r=Q_{b\times r}`$, and $`Q_{\widetilde C}=Q_{(b\times p)\sqcup(b\times r)}`$, equipped with their unique Borel Haar probability measures $`\mu_p`$, $`\mu_r`$, and $`\mu_{\widetilde C}`$. Fix $`g\in\mathcal S(X_0)`$ and an adelic coordinate $`z`$ of $`X_2`$. Writing tildes for theta evaluations, the [pointwise zero-term formula](grh_zero_term_apply.md) applied first to $`\mathrm{Hom}(B,U)`$ on $`Z_Ag`$ at $`z`$ and then to $`\mathrm{Hom}(A,U)`$ on $`g`$ at $`i_Bz+k_B\tilde d`$ gives

```math
\widetilde{Z_B(Z_Ag)}(z)
=\int_{Q_r}\int_{Q_p}
\widetilde g(i_Ai_Bz+k_A\tilde a+i_Ak_B\tilde d)\,d\mu_p(a)\,d\mu_r(d),
```

where $`\tilde a,\tilde d`$ denote the chosen coset representatives of $`a\in Q_p`$ and $`d\in Q_r`$. Identifying $`(a',d')\in\mathbb A_E^{b\times p}\times\mathbb A_E^{b\times r}`$ with a vector in $`\mathbb A_E^{(b\times p)\sqcup(b\times r)}`$, consider $`F(a',d')=\widetilde g(i_{\widetilde C}z+k_{\widetilde C}(a',d'))=\widetilde g(i_Ai_Bz+k_Aa'+i_Ak_Bd')`$, which is continuous because theta evaluation of $`g`$ is continuous. Translating $`(a',d')`$ by the adelic image $`(\xi,\eta)_{\mathbb A}`$ of a rational vector $`(\xi,\eta)\in E^{b\times p}\times E^{b\times r}`$ shifts the argument of $`\widetilde g`$ by $`\gamma=k_{\widetilde C}(\xi,\eta)_{\mathbb A}=x_{X_0}^{-1}(k_{\widetilde C}^{\mathrm{rat}}(\xi,\eta))_{\mathbb A}`$, a rational vector of $`X_0`$ in standard coordinates. Because $`\widetilde C`$ is a splitting, $`(k_{\widetilde C}^{\mathrm{rat}})^*J_{X_0}k_{\widetilde C}^{\mathrm{rat}}=0`$ and $`(i_{\widetilde C}^{\mathrm{rat}})^*J_{X_0}k_{\widetilde C}^{\mathrm{rat}}=0`$, so the [adelic Gram identity in standard coordinates](grh_gram_at_point_eq_map.md) gives $`k_{\widetilde C}^*J_{u\otimes s'}k_{\widetilde C}=0`$ and $`i_{\widetilde C}^*J_{u\otimes s'}k_{\widetilde C}=0`$. Thus the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) evaluates to $`\beta(\gamma,i_{\widetilde C}z+k_{\widetilde C}(a',d'))=1`$, and [theta quasi-periodicity under rational translations](grh_apply_vec_at_point_add.md) yields $`F(a'+\xi_{\mathbb A},d'+\eta_{\mathbb A})=F(a',d')`$. Hence $`F`$ descends to a continuous, and therefore bounded, function $`\bar F`$ on the compact Hausdorff group $`Q_p\times Q_r`$, with $`F(\tilde a,\tilde d)=\bar F(a,d)`$. Because $`Q_p`$ and $`Q_r`$ are second countable, the Borel $`\sigma`$-algebra of $`Q_p\times Q_r`$ coincides with the product $`\sigma`$-algebra $`\mathcal B(Q_p)\otimes\mathcal B(Q_r)`$, so $`\mu_p\times\mu_r`$ is a translation-invariant Borel probability measure on $`Q_p\times Q_r`$ and $`\bar F`$ is $`\mathcal B(Q_p)\otimes\mathcal B(Q_r)`$-measurable and integrable against $`\mu_p\times\mu_r`$. Concatenation induces a topological group isomorphism $`Q_p\times Q_r\xrightarrow{\sim} Q_{\widetilde C}`$ pushing $`\mu_p\times\mu_r`$ forward to a translation-invariant Borel probability measure on the compact Hausdorff second countable group $`Q_{\widetilde C}`$, where every Borel probability measure is regular; by uniqueness of Haar probability measure, this pushforward equals $`\mu_{\widetilde C}`$. Since $`\mu_p`$ and $`\mu_r`$ are probability (hence $`\sigma`$-finite) measures, Fubini's theorem and this change of variables give

```math
\widetilde{Z_B(Z_Ag)}(z)
=\int_{Q_p\times Q_r}\bar F(a,d)\,d(\mu_p\times\mu_r)(a,d)
=\int_{Q_{\widetilde C}}\widetilde g(i_{\widetilde C}z+k_{\widetilde C}\tilde w)\,d\mu_{\widetilde C}(w)
=\widetilde{Z_{\widetilde C}g}(z),
```

using the [pointwise zero-term formula](grh_zero_term_apply.md) for $`\widetilde C`$. Since this holds for every $`z`$, [extensionality by theta evaluation](grh_data_ext.md) gives $`Z_B(Z_Ag)=Z_{\widetilde C}g`$, and combining with $`Z_C=Z_{\widetilde C}`$ yields $`Z_Cg=Z_B(Z_Ag)`$ in $`\mathcal S(X_2)`$. Fix $`y`$ as in the statement and take any $`f\in\mathcal S(X_0)`$. Apply the integrated zero-term identity first in reverse for $`C`$, then use the composition law and apply the identity for $`A`$ and $`B`$ successively. This gives

```math
\begin{aligned}
I_2(S_Cy)\bigl(Z_C(P_0f)\bigr)
&=Z_C\bigl(I_0(y)f\bigr)\\
&=Z_B\bigl(Z_A(I_0(y)f)\bigr)\\
&=Z_B\bigl(I_1(S_Ay)(Z_A(P_0f))\bigr)\\
&=I_2\bigl(S_B(S_Ay)\bigr)\bigl(Z_B(P_1(Z_A(P_0f)))\bigr)\\
&=I_2\bigl(S_B(S_Ay)\bigr)\bigl(Z_C(P_0f)\bigr).
\end{aligned}
```

The last equality uses the vacuum identity to remove $`P_1`$ and then the composition law on $`P_0f`$. Since the equality holds for every $`f`$, [the separation property of integrated zero terms](grh_eq_of_integrated_zero_term_eq.md) for the adapted splitting $`\mathrm{Hom}(C,U)`$ gives $`S_Cy=S_B(S_Ay)`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/EqualRankValue.lean#L35-L39)

```lean
lemma slice_zero_comp [IsBaseAdapted B] y : realSlice (A.comp B) U 0 y = realSlice B U 0
  (realSlice A U 0 y) := eq_of_integrated_zeroTerm_eq (isAdapted_homSource ..) fun _ ↦
  (zeroTerm_integrated ..).symm.trans (by rw [zeroTerm_homSource_comp, zeroTerm_homSource_comp,
  zeroTerm_integrated, zeroTerm_integrated,
  ← (by simpa [slice_vac] using zeroTerm_integrated (isAdapted_homSource A U) vacVector :)]; rfl)
```

---
type: lemma
title: "Poisson summation for the two line terms and their adapted frames"
status: draft
source:
  kind: note
depends_on: [grh_map_j_inv, grh_conj_transpose_j, grh_gap_zero_term_congr, grh_gap_has_sum_theta_mixed_term, grh_zero_term_apply, grh_apply_vec_at_point_add, grh_gram_at_point_eq_map, grh_u3f1_apply, grh_data_ext, grh_exists_has_fund_domain_to_adele]
uses_definitions: [grh_is_base_adapted, grh_line_term, grh_to_adele_2, grh_mat_to_vec, grh_std_form_2, grh_remove_planes, grh_splitting, grh_adapted_hom_basis, grh_frame_at, grh_rat_map, grh_space_hom, grh_hyp_sum, grh_weil_data, grh_splitting_comp, grh_hom_target, grh_is_ortho_integral, grh_adelic_heis, grh_heis_rep, grh_raw_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "tsum_lineTerm"
  module: "Lib.Weil.DualPair.TwoLineTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoLineTerms.lean"
  lines: "194-227"
  statement_hash: "5d56597b8f18"
  proof_hash: "d2d4678dabcd"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A=\mathbb A(E)`$, $`\iota:E\to\mathbb A`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md), and $`J_{v,\mathbb A}`$ for the [standard form](../definitions/grh_std_form_2.md), the matrix that equals $`\mathrm{diag}(v)`$ at each infinite place and the identity at the finite places. Let $`n,n',r,r'`$ be finite index sets, with sign functions $`s,s',t,t'`$ on them, respectively. Take framed Hermitian spaces $`W,W',V,V'`$ on those index sets with those signs. A framed space $`Y`$ has a Gram matrix $`J_Y`$ over $`E`$ and an invertible adelic matrix $`x_Y`$ with $`x_Y^*\iota(J_Y)x_Y=J_{v,\mathbb A}`$, where $`v`$ is the sign function of $`Y`$. Here $`*`$ denotes conjugate transpose and $`\iota`$ acts entrywise on matrices.

Let $`U`$ be the singleton index set. Take [splittings](../definitions/grh_splitting.md) $`A\in\mathrm{Spl}_U(W',W)`$ and $`X\in\mathrm{Spl}_U(V',V)`$, both with hyperbolic index set $`U`$. Assume that both are [base-adapted](../definitions/grh_is_base_adapted.md), meaning that their adelic column frames $`[[l_{\mathbb A}\mid k_{\mathbb A}]\mid i_{\mathbb A}]`$ have orthonormal columns at every infinite place and entries integral at every finite place. Write $`\tilde\ell_X,\tilde k_X,\tilde\iota_X,\tilde\iota_A`$ for the corresponding adelic frame matrices, and use $`\tilde\ell^\vee_A,\tilde k^\vee_A,\tilde\iota^\vee_A`$ for the $`l`$-, $`k`$- and complement coordinate matrices of $`A`$. Put $`M'=\mathrm{Hom}(W',V')`$ and $`M=\mathrm{Hom}(W,V)`$ with the Gram matrices and adelic frames of the [Hom space](../definitions/grh_space_hom.md). Denote the [line operator](../definitions/grh_line_term.md) by $`L^\beta_{A,X}(a):\mathcal S(M')\to\mathcal S(M)`$ and the theta functional of a space $`Y`$ by $`\theta_Y`$.

For every $`\beta\in\{\mathrm{true},\mathrm{false}\}`$, both of the following hold. For every $`f\in\mathcal S(M')`$,
```math
\sum_{\xi\in E}\theta_M\bigl(L^{\mathrm{true}}_{A,X}(\iota(\xi))f\bigr)
=
\sum_{\xi\in E}\theta_M\bigl(L^\beta_{A,X}(\iota(\xi))f\bigr).
```
The sums are unordered, with the convention that a nonsummable family has sum zero.

Set $`B_0=(U\times(n\sqcup U))\sqcup(r\times U)`$, $`q=U\times U`$, and $`B=B_0\sqcup q`$, using the displayed groupings of the index sets. There exist a splitting $`D`$ of $`M'`$ over $`M`$ with hyperbolic index set $`B`$ and an element $`u\in\mathrm{GL}_B(\mathbb A)`$ such that, for every $`a\in\mathbb A`$,

```math
L^\beta_{A,X}(a)=Z_D^{\mathrm{mix}}\bigl((u^{-1})^*(0\oplus\mathrm{vec}(aI_U))\bigr).
```

Here $`Z_D^{\mathrm{mix}}(x)`$ is the mixed-model term of $`D`$ at $`x`$, the operator $`f\mapsto Z_D(\varrho_{M'}(\tilde\ell_Dx)f)`$, where $`Z_D`$ is the zero term of $`D`$ and $`\tilde\ell_D`$ is its adelic $`l`$ frame; $`0`$ is on $`B_0`$, and $`\mathrm{vec}`$ reads a [matrix as a function](../definitions/grh_mat_to_vec.md) of its row and column indices. Moreover, $`1`$ is adapted to $`u`$ for $`D`$, and the [adelic frame](../definitions/grh_frame_at.md) of $`D`$ there is
```math
\mathrm{fr}_D(1,u)
=\bigl[\,\bigl[[L_0\mid L_\beta']\mid[K_0\mid K_\beta']\bigr]\mid \tilde\iota_X\otimes (\tilde\iota^\vee_A)^{\mathsf T}\,\bigr],
```
where brackets denote column concatenation with the indicated grouping, $`\otimes`$ is the Kronecker product, and
```math
\begin{aligned}
L_0&=\bigl[\tilde\ell_X\otimes[(\tilde\iota^\vee_A)^{\mathsf T}\mid (\tilde k^\vee_A)^{\mathsf T}]\mid \tilde\iota_X\otimes (\tilde k^\vee_A)^{\mathsf T}\bigr],\\
K_0&=\bigl[\tilde k_X\otimes[( (\tilde\iota_A)^* J_{s',\mathbb A})^{\mathsf T}\mid (\tilde\ell^\vee_A)^{\mathsf T}]\mid (\tilde\iota_XJ_{t,\mathbb A})\otimes (\tilde\ell^\vee_A)^{\mathsf T}\bigr],\\
(L_{\mathrm{true}}',K_{\mathrm{true}}')&=(\tilde k_X\otimes (\tilde k^\vee_A)^{\mathsf T},\tilde\ell_X\otimes (\tilde\ell^\vee_A)^{\mathsf T}),\\
(L_{\mathrm{false}}',K_{\mathrm{false}}')&=(\tilde\ell_X\otimes (\tilde\ell^\vee_A)^{\mathsf T},\tilde k_X\otimes (\tilde k^\vee_A)^{\mathsf T}).
\end{aligned}
```

## Proof

Write $`(K,L,I)`$ for the rational splitting matrices $`(k,l,i)`$ of $`A`$, and $`(P,Q,R)`$ for those of $`X`$. Define the rational row matrices
```math
b_k=K^*J_{W'},\qquad b_l=L^*J_{W'},\qquad c=J_W^{-1}I^*J_{W'},\qquad d=J_Wc.
```
The splitting Gram equations give $`b_k L=b_l K=1`$ and $`cI=1`$. Each of $`b_k,b_l,c`$ vanishes on the other two summands of the decomposition with columns $`L,K,I`$. Both $`[L\mid K\mid I]`$ and $`[Q\mid P\mid R]`$ are bases, with the concatenations grouped as in the splittings. Indeed, their Gram matrices are block sums of a nonsingular hyperbolic form and the nonsingular Gram matrix of the smaller space, and the splitting cardinality equations make them square.

Let $`M_1=\mathbb H_q\oplus M`$ be the [orthogonal sum with a hyperbolic space](../definitions/grh_hyp_sum.md), so its Gram matrix on $`(q\sqcup q)\sqcup(r\times n)`$ is the orthogonal sum of the hyperbolic matrix $`\left(\begin{smallmatrix}0&1\\1&0\end{smallmatrix}\right)`$ and $`J_M`$. Define rational matrices
```math
\begin{aligned}
K_*&=[P\otimes[d^{\mathsf T}\mid b_k^{\mathsf T}]\mid (RJ_V^{-1})\otimes b_k^{\mathsf T}],\\
L_*&=[Q\otimes[c^{\mathsf T}\mid b_l^{\mathsf T}]\mid R\otimes b_l^{\mathsf T}],\\
I_*&=[[P\otimes b_l^{\mathsf T}\mid Q\otimes b_k^{\mathsf T}]\mid R\otimes c^{\mathsf T}].
\end{aligned}
```
These are the $`k,l,i`$ matrices of a splitting $`D_0`$ of $`M'`$ over $`M_1`$ with index set $`B_0`$. To verify this, use $`J_{M'}=J_{V'}\otimes J_{W'}^{-\mathsf T}`$. The pairing matrix between two blocks $`Y\otimes b^{\mathsf T}`$ and $`Z\otimes e^{\mathsf T}`$ is
```math
(Y^*J_{V'}Z)\otimes(eJ_{W'}^{-1}b^*)^{\mathsf T}.
```
In the second factor $`b_k^{\mathsf T}`$ and $`b_l^{\mathsf T}`$ are isotropic and have identity cross-pairings. They pair to zero with $`c^{\mathsf T}`$ and $`d^{\mathsf T}`$. The self-pairing of $`c^{\mathsf T}`$ is $`J_W^{-\mathsf T}`$ and its cross-pairings with $`d^{\mathsf T}`$ are identities, since $`cJ_{W'}^{-1}c^*=J_W^{-1}`$ and $`d=J_Wc`$. In the first factor $`P,Q`$ are isotropic with identity cross-pairings, and are orthogonal to $`R`$ and $`RJ_V^{-1}`$. The pairing from $`R`$ to $`RJ_V^{-1}`$ is the identity and the self-pairing of $`R`$ is $`J_V`$.

Thus the three column blocks of $`L_*`$ pair with the three corresponding blocks of $`K_*`$ by the identity and with the other blocks by zero. For the self-pairing of $`K_*`$, the blocks with target factor $`P`$ pair to zero with each other and with the block with target factor $`RJ_V^{-1}`$. The latter block has isotropic source factor $`b_k^{\mathsf T}`$. The self-pairing of $`L_*`$ vanishes by the same pairing rules with target factors $`Q,R`$ and isotropic source factor $`b_l^{\mathsf T}`$. The blocks $`P\otimes b_l^{\mathsf T}`$ and $`Q\otimes b_k^{\mathsf T}`$ pair with each other by the identity, are isotropic, and are orthogonal to $`R\otimes c^{\mathsf T}`$, whose Gram matrix is $`J_V\otimes J_W^{-\mathsf T}`$. For pairing $`I_*`$ against $`K_*`$ and $`L_*`$, any pair involving an $`R`$-type target factor and a $`P`$- or $`Q`$-type target factor vanishes. Among the remaining pairs, the only potentially nonzero target pairings are $`P`$ with $`Q`$, $`Q`$ with $`P`$, and the pairings of $`R`$ with $`R`$ or $`RJ_V^{-1}`$. In those cases the source pairings are zero by isotropy of $`b_k,b_l`$ or their orthogonality to $`c,d`$. This verifies all the Gram equations. The rank equation is
```math
|r'||n'|=(|r|+2)(|n|+2)=\bigl(2+|r||n|\bigr)+2\bigl(|n|+1+|r|\bigr),
```
using the rank equations of $`A`$ and $`X`$.

Let $`S=s^{\mathrm{taut}}_{q,M}`$ be the [tautological splitting](../definitions/grh_remove_planes.md) of $`M_1`$ over $`M`$. Its $`l`$ is the inclusion of the first hyperbolic block, its $`k`$ is the inclusion of the second, and its $`i`$ is the inclusion of $`M`$. Set $`T_{\mathrm{true}}=S`$, let $`T_{\mathrm{false}}=S^\vee`$ be $`S`$ with its isotropic frames $`k`$ and $`l`$ exchanged, and set $`D_\beta=D_0\circ T_\beta`$. Write $`Z_C`$ for the zero-term operator of a splitting $`C`$, with $`C\circ C'`$ the [composition of splittings](../definitions/grh_splitting_comp.md), and put $`z(a)=\mathrm{vec}(aI_U)`$.

The two splittings obtained by taking the zero terms in the order in the definition of $`L^\beta_{A,X}`$ are
```math
\begin{aligned}
C_{\mathrm{true}}&=\mathrm{Hom}(A,V')\circ\mathrm{Hom}(W,X),\\
C_{\mathrm{false}}&=\mathrm{Hom}(W',X)\circ\mathrm{Hom}(A,V).
\end{aligned}
```
Their rational $`i`$ matrices are both $`R\otimes c^{\mathsf T}`$, which is also the $`i`$ matrix of $`D_\beta`$. Here $`\mathrm{Hom}(A,V')`$ is the splitting of a Hom space induced by the splitting $`A`$ of the source, and $`\mathrm{Hom}(W,X)`$ is the [induced splitting](../definitions/grh_hom_target.md) from the splitting $`X`$ of the target. From the definitions of these induced splittings and the composition formula $`k_{C\circ C'}=[k_C\mid i_C k_{C'}]`$, the rational $`k`$ blocks of $`C_{\mathrm{true}}`$ are $`J_{V'}^{-1}\otimes b_k^{\mathsf T}`$ and $`P\otimes d^{\mathsf T}`$. Those of $`C_{\mathrm{false}}`$ are $`P\otimes J_{W'}^{\mathsf T}`$ and $`(RJ_V^{-1})\otimes b_k^{\mathsf T}`$. For $`D_{\mathrm{true}}`$, the $`k`$ blocks are those of $`K_*`$ with $`Q\otimes b_k^{\mathsf T}`$ appended. The factors $`P,Q,RJ_V^{-1}`$ together span the target space, so these blocks have the same column span as the $`k`$ blocks of $`C_{\mathrm{true}}`$. For $`D_{\mathrm{false}}`$, the appended block is $`P\otimes b_l^{\mathsf T}`$. The columns of $`d^{\mathsf T},b_k^{\mathsf T},b_l^{\mathsf T}`$ together span the source index space, since $`b_k,b_l,c`$ give the coordinate rows of the splitting and $`J_W`$ is invertible. This gives equality of the $`k`$ column spans for the false case as well. Each common span is isotropic, so the two $`k`$ matrices in each case are mutually orthogonal for $`J_{M'}`$. The matching $`i`$ matrices and this mutual orthogonality give $`Z_{C_\beta}=Z_{D_\beta}`$, since [the zero term depends only on these data](grh_gap_zero_term_congr.md).

For a splitting $`C`$ of $`Y`$ over $`Y_0`$, this proof uses $`(k_C)_{\mathbb A}=x_Y^{-1}\iota(k_C)`$, $`(l_C)_{\mathbb A}=x_Y^{-1}\iota(l_C)`$, and $`(i_C)_{\mathbb A}=x_Y^{-1}\iota(i_C)x_{Y_0}`$ for the splitting matrices in the chosen adelic frames.

Let $`y_\beta(a)=(i_{D_0})_{\mathbb A}(l_{T_\beta})_{\mathbb A}z(a)`$. The two middle-space frame factors $`x_{M_1}`$ and $`x_{M_1}^{-1}`$ cancel when passing to adelic coordinates in this product. Hence the rational matrix used in the translation is the first or second hyperbolic block of $`I_*`$, according as $`\beta`$ is true or false. The inverse adelic frame of $`M'`$ is $`x_{V'}^{-1}\otimes x_{W'}^{\mathsf T}`$. Using the identity relating Kronecker multiplication and vectorization to read its action on matrices gives
```math
y_{\mathrm{true}}(a)=\mathrm{vec}(a\tilde k_X\tilde k^\vee_A),\qquad
y_{\mathrm{false}}(a)=\mathrm{vec}(a\tilde\ell_X\tilde\ell^\vee_A).
```
Here $`\iota(b_l)x_{W'}=\tilde k^\vee_A`$ and $`\iota(b_k)x_{W'}=\tilde\ell^\vee_A`$, by the Gram identity for $`W'`$ and the definitions of the coordinate maps. These are exactly the translations in the source term and in the false branch of $`L^\beta_{A,X}`$, respectively.

We next establish two general identities for zero terms of splittings. Let $`H\in\mathrm{Spl}_p(Y_2,Y_1)`$ and $`H'\in\mathrm{Spl}_{p'}(Y_1,Y_0)`$ be successive splittings of framed Hermitian spaces with finite index sets $`m_2,m_1,m_0`$ and sign functions $`\sigma_2,\sigma_1,\sigma_0`$. Write $`\tilde k_H=x_{Y_2}^{-1}\iota(k_H)`$ and $`\tilde\iota_H=x_{Y_2}^{-1}\iota(i_H)x_{Y_1}`$, and similarly for $`H'`$ and $`H\circ H'`$. For a model vector $`h`$ on any of these spaces and an adelic vector $`x`$, write $`h(x)=\theta^{\mathrm{raw}}(\varrho(x)h)`$ for its evaluation via the [raw theta functional](../definitions/grh_raw_theta.md).

First, $`Z_{H\circ H'}=Z_{H'}\circ Z_H`$. By the [composition of splittings](../definitions/grh_splitting_comp.md), $`k_{H\circ H'}=[k_H\mid i_Hk_{H'}]`$ and $`i_{H\circ H'}=i_Hi_{H'}`$, so cancellation of the middle frame $`x_{Y_1}x_{Y_1}^{-1}`$ gives
```math
\tilde k_{H\circ H'}=[\,\tilde k_H\mid \tilde\iota_H\tilde k_{H'}\,],\qquad
\tilde\iota_{H\circ H'}=\tilde\iota_H\tilde\iota_{H'}.
```
Hence, for every $`y\in\mathbb A^{m_0}`$ and $`(v_1,v_2)\in\mathbb A^p\times\mathbb A^{p'}`$,
```math
\tilde\iota_{H\circ H'}y+\tilde k_{H\circ H'}(v_1\oplus v_2)=\tilde\iota_H\bigl(\tilde\iota_{H'}y+\tilde k_{H'}v_2\bigr)+\tilde k_Hv_1.
```
Fix $`g\in\mathcal S(Y_2)`$ and $`y\in\mathbb A^{m_0}`$, and define $`\phi\colon\mathbb A^{p\sqcup p'}\to\mathbb C`$ by $`\phi(v)=g(\tilde\iota_{H\circ H'}y+\tilde k_{H\circ H'}v)`$. The map $`\phi`$ is continuous, because affine maps on adelic vector spaces are continuous, $`x\mapsto\varrho_{Y_2}(x)g`$ is continuous by the [Heisenberg representation](../definitions/grh_heis_rep.md), and $`\theta^{\mathrm{raw}}_{Y_2}`$ is a continuous linear functional. Moreover, $`\phi`$ is invariant under the diagonal image of $`E^{p\sqcup p'}`$: for any $`\gamma\in E^{p\sqcup p'}`$, the vector $`\eta=\tilde k_{H\circ H'}\iota(\gamma)=x_{Y_2}^{-1}\iota(k_{H\circ H'}\gamma)`$ is a rational vector of $`Y_2`$, so [quasi-periodicity of theta functions under rational translations](grh_apply_vec_at_point_add.md) gives $`\beta_{Y_2}(\eta,x)\,g(\eta+x)=g(x)`$ for $`x=\tilde\iota_{H\circ H'}y+\tilde k_{H\circ H'}v`$. Here $`\beta_{Y_2}(\eta,x)=\psi_E(\iota(j/2)\,x^*J_{\sigma_2,\mathbb A}\eta)`$ is the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) of $`Y_2`$. By the [adelic Gram identity in standard coordinates](grh_gram_at_point_eq_map.md) and the splitting equations $`i_{H\circ H'}^*J_{Y_2}k_{H\circ H'}=0`$ and $`k_{H\circ H'}^*J_{Y_2}k_{H\circ H'}=0`$, both $`\tilde\iota_{H\circ H'}^*J_{\sigma_2,\mathbb A}\tilde k_{H\circ H'}`$ and $`\tilde k_{H\circ H'}^*J_{\sigma_2,\mathbb A}\tilde k_{H\circ H'}`$ vanish. Thus $`x^*J_{\sigma_2,\mathbb A}\eta=0`$, so $`\beta_{Y_2}(\eta,x)=1`$ and $`\phi(v+\iota(\gamma))=\phi(v)`$.

Since $`\iota(E)`$ is discrete in $`\mathbb A`$ (any nonzero element of $`\mathcal O_E`$ has norm at least $`1`$, so $`\{z\in\mathbb C^{V_E^\infty}:\max_w|z_w|<1\}\times\widehat{\mathcal O}_E`$ meets $`\iota(E)`$ only at $`0`$) and $`\mathbb A/E`$ is compact (being the continuous image of the compact set containing a [fundamental domain](grh_exists_has_fund_domain_to_adele.md) for $`E`$ in $`\mathbb A`$), the finite-product quotients $`\Omega_p=\mathbb A^p/E^p`$, $`\Omega_{p'}=\mathbb A^{p'}/E^{p'}`$, and $`\Omega=\mathbb A^{p\sqcup p'}/E^{p\sqcup p'}`$ are compact Hausdorff topological groups. Since $`\mathbb A`$ is second countable (as a product of $`\mathbb C^{V_E^\infty}`$ with the restricted product of countably many second-countable local fields) and $`p,p'`$ are finite, the quotients $`\Omega_p,\Omega_{p'},\Omega`$ are also second countable (the quotient map of a topological group being open and continuous). Because $`\phi`$ is continuous and $`E^{p\sqcup p'}`$-periodic, it descends to a continuous function $`\bar\phi`$ on $`\Omega`$, which is integrable for the Borel Haar probability measure $`\mu_\Omega`$ and satisfies $`\phi(\hat\omega)=\bar\phi(\omega)`$ for every choice of coset representative $`\hat\omega\in\mathbb A^{p\sqcup p'}`$ of $`\omega\in\Omega`$. The topological group isomorphism $`\Phi\colon\mathbb A^{p'}\times\mathbb A^p\to\mathbb A^{p\sqcup p'}`$, $`(v_2,v_1)\mapsto v_1\oplus v_2`$, maps $`E^{p'}\times E^p`$ onto $`E^{p\sqcup p'}`$, inducing a topological group isomorphism $`\bar\Phi\colon\Omega_{p'}\times\Omega_p\xrightarrow{\sim}\Omega`$. Since $`\Omega_{p'}`$ and $`\Omega_p`$ are compact and second countable, the product of their Borel Haar probability measures $`\mu_{p'}\times\mu_p`$ is a Borel Haar probability measure on $`\Omega_{p'}\times\Omega_p`$; by uniqueness of normalized Haar measure on the compact group $`\Omega`$, $`\bar\Phi`$ pushes $`\mu_{p'}\times\mu_p`$ forward to $`\mu_\Omega`$. Applying the [pointwise formula for the zero term](grh_zero_term_apply.md) and Fubini's theorem to the integrable function $`\bar\phi\circ\bar\Phi`$ on $`\Omega_{p'}\times\Omega_p`$ gives
```math
\begin{aligned}
(Z_{H\circ H'}g)(y)
&=\int_\Omega \bar\phi\,d\mu_\Omega
 =\int_{\Omega_{p'}}\left(\int_{\Omega_p} g\bigl(\tilde\iota_H(\tilde\iota_{H'}y+\tilde k_{H'}\hat\omega_2)+\tilde k_H\hat\omega_1\bigr)\,d\mu_p(\omega_1)\right)d\mu_{p'}(\omega_2)\\
&=\int_{\Omega_{p'}} (Z_Hg)\bigl(\tilde\iota_{H'}y+\tilde k_{H'}\hat\omega_2\bigr)\,d\mu_{p'}(\omega_2)
 =(Z_{H'}(Z_Hg))(y),
\end{aligned}
```
where $`\hat\omega_1\in\mathbb A^p`$ and $`\hat\omega_2\in\mathbb A^{p'}`$ denote the fixed coset representatives. Since $`y\in\mathbb A^{m_0}`$ is arbitrary, [extensionality by theta evaluation](grh_data_ext.md) yields $`Z_{H\circ H'}g=Z_{H'}(Z_Hg)`$ for every $`g\in\mathcal S(Y_2)`$, hence $`Z_{H\circ H'}=Z_{H'}\circ Z_H`$.

Second, for every $`w\in\mathbb A^{m_1}`$ and $`g\in\mathcal S(Y_2)`$, we have $`Z_H(\varrho_{Y_2}(\tilde\iota_Hw)g)=\varrho_{Y_1}(w)(Z_Hg)`$. Indeed, for any $`y\in\mathbb A^{m_1}`$, the [pointwise formula for the zero term](grh_zero_term_apply.md) and the [pointwise formula for the adelic Heisenberg action](grh_u3f1_apply.md) give
```math
\begin{aligned}
\bigl(Z_H(\varrho_{Y_2}(\tilde\iota_Hw)g)\bigr)(y)
&=\int_{\Omega_p}\bigl(\varrho_{Y_2}(\tilde\iota_Hw)g\bigr)\bigl(\tilde\iota_Hy+\tilde k_H\hat\omega_1\bigr)\,d\mu_p(\omega_1)\\
&=\int_{\Omega_p}\beta_{Y_2}\bigl(\tilde\iota_Hy+\tilde k_H\hat\omega_1,\,\tilde\iota_Hw\bigr)\,g\bigl(\tilde\iota_H(y+w)+\tilde k_H\hat\omega_1\bigr)\,d\mu_p(\omega_1).
\end{aligned}
```
By the [adelic Gram identity in standard coordinates](grh_gram_at_point_eq_map.md) and the splitting equations $`i_H^*J_{Y_2}i_H=J_{Y_1}`$ and $`i_H^*J_{Y_2}k_H=0`$, we have $`\tilde\iota_H^*J_{\sigma_2,\mathbb A}\tilde\iota_H=x_{Y_1}^*\iota(J_{Y_1})x_{Y_1}=J_{\sigma_1,\mathbb A}`$ and $`\tilde\iota_H^*J_{\sigma_2,\mathbb A}\tilde k_H=0`$. Hence $`(\tilde\iota_Hw)^*J_{\sigma_2,\mathbb A}(\tilde\iota_Hy+\tilde k_H\hat\omega_1)=w^*J_{\sigma_1,\mathbb A}y`$, so $`\beta_{Y_2}(\tilde\iota_Hy+\tilde k_H\hat\omega_1,\,\tilde\iota_Hw)=\beta_{Y_1}(y,w)`$ is independent of $`\omega_1`$. Pulling this constant outside the integral and applying the same two pointwise formulas again gives $`\beta_{Y_1}(y,w)\,(Z_Hg)(y+w)=(\varrho_{Y_1}(w)(Z_Hg))(y)`$, and [extensionality by theta evaluation](grh_data_ext.md) yields $`Z_H(\varrho_{Y_2}(\tilde\iota_Hw)g)=\varrho_{Y_1}(w)(Z_Hg)`$.

Applying the composition identity to $`C_{\mathrm{true}}=\mathrm{Hom}(A,V')\circ\mathrm{Hom}(W,X)`$ and $`C_{\mathrm{false}}=\mathrm{Hom}(W',X)\circ\mathrm{Hom}(A,V)`$ identifies the two successive zero terms in the definition of $`L^\beta_{A,X}(a)`$ with $`Z_{C_\beta}`$. Together with the equality $`Z_{C_\beta}=Z_{D_\beta}`$ proved above, both branches therefore satisfy
```math
L^\beta_{A,X}(a)=Z_{D_\beta}\circ\varrho_{M'}(y_\beta(a)).
```
Applying the composition identity again to $`D_\beta=D_0\circ T_\beta`$ writes $`Z_{D_\beta}=Z_{T_\beta}\circ Z_{D_0}`$, and applying the second identity to $`D_0`$ with $`w=(l_{T_\beta})_{\mathbb A}z(a)`$ moves the translation $`\varrho_{M'}(y_\beta(a))=\varrho_{M'}((i_{D_0})_{\mathbb A}w)`$ through $`Z_{D_0}`$, giving
```math
L^\beta_{A,X}(a)=Z_{T_\beta}\circ\varrho_{M_1}\bigl((l_{T_\beta})_{\mathbb A}z(a)\bigr)\circ Z_{D_0}=Z_{T_\beta}(z(a))\circ Z_{D_0}.
```
Indeed, the translation on $`M_1`$ is by $`(l_{T_\beta})_{\mathbb A}z(a)`$, which is the translation in the definition of the mixed term of $`T_\beta`$.

For any $`f\in\mathcal S(M')`$, apply the [summation formula for the theta functional of mixed-model terms](grh_gap_has_sum_theta_mixed_term.md) to $`Z_{D_0}f`$, once for $`S`$ and once for $`T_\beta`$: for each splitting the family of theta values of the mixed terms, indexed by functions $`q\to E`$, has sum $`\theta_{M_1}(Z_{D_0}f)`$. Since $`q=U\times U`$ is a singleton, evaluation at its only element is a bijection from those functions to $`E`$. The adelic vector associated with the function corresponding to $`\xi`$ is exactly $`z(\iota(\xi))`$. Reindexing both sums by this bijection and substituting the mixed-term identity gives the desired equality. This also proves summability of both families in the statement.

Take the final splitting to be $`D=D_\beta`$. On $`B=B_0\sqcup q`$, take the invertible adelic matrix
```math
u=\mathrm{diag}\bigl(1_U\otimes\mathrm{diag}(\overline{x_W},1_U),\ (x_V^{-1})^*\otimes 1_U,\ 1_q\bigr),
```
with the first two blocks grouped to form $`B_0`$. The bar denotes entrywise involution. Transposing $`x_W^*`$ gives $`\overline{x_W}`$, and the second block is the [adapted adelic basis of the Hom space](../definitions/grh_adapted_hom_basis.md) $`(x_V^{-1})^*\otimes 1_U`$. Each diagonal block is invertible by the block diagonal and Kronecker constructions. Consequently $`(u^{-1})^*(0\oplus z(a))=0\oplus z(a)`$. The last $`l`$ block of $`D`$ is $`i_{D_0}l_{T_\beta}`$ in rational coordinates and $`(i_{D_0})_{\mathbb A}(l_{T_\beta})_{\mathbb A}`$ in adelic coordinates, again by cancellation of the middle-space frame. The mixed term of $`D`$ at the prescribed argument is thus $`Z_{D_\beta}\circ\varrho_{M'}(y_\beta(a))`$, already identified with $`L^\beta_{A,X}(a)`$.

At the group identity the frame is $`[[(l_D)_{\mathbb A}(u^{-1})^*\mid(k_D)_{\mathbb A}u]\mid(i_D)_{\mathbb A}]`$, by the definition of $`\mathrm{fr}_D`$ and the matrix of the adelic unitary identity. The identities for the source coordinate factors are
```math
\begin{aligned}
\iota(b_l)x_{W'}&=\tilde k^\vee_A,&\qquad \iota(b_k)x_{W'}&=\tilde\ell^\vee_A,\\
x_W^{-1}\iota(c)x_{W'}&=\tilde\iota^\vee_A,&
 x_W^*\iota(d)x_{W'}&=(\tilde\iota_A)^*J_{s',\mathbb A}.
\end{aligned}
```
For the third identity, the [adelic formula for the inverse Gram matrix](grh_map_j_inv.md) rewrites $`\iota(J_W^{-1})`$ as $`x_WJ_{s,\mathbb A} x_W^*`$, and the Gram identity for $`W'`$ turns the result into $`J_{s,\mathbb A}(\tilde\iota_A)^*J_{s',\mathbb A}`$. For the fourth, use $`d=I^*J_{W'}`$ and the same Gram identity for $`W'`$. On the target side the corresponding identities are
```math
x_{V'}^{-1}\iota(R)x_V=\tilde\iota_X,\qquad
x_{V'}^{-1}\iota(RJ_V^{-1})(x_V^{-1})^*=\tilde\iota_XJ_{t,\mathbb A},
```
where the second uses the [adelic formula for the inverse Gram matrix](./grh_map_j_inv.md) of $`V`$. Now the inverse adjoint of the first block of $`u`$ acts on the $`l`$ columns by the source factor $`\mathrm{diag}(x_W^{-\mathsf T},1_U)`$. Together with the inverse frame of $`M'`$, this gives the transposed factors $`(\tilde\iota^\vee_A)^{\mathsf T},(\tilde k^\vee_A)^{\mathsf T}`$ in the first block of $`L_0`$. On the second block of $`L_*`$ the inverse adjoint of $`u`$ acts by the target factor $`x_V`$ and gives $`\tilde\iota_X\otimes (\tilde k^\vee_A)^{\mathsf T}`$. On the first block of $`K_*`$, multiplication by $`u`$ gives the transpose of $`x_W^*\iota(d)x_{W'}`$ and the factor $`(\tilde\ell^\vee_A)^{\mathsf T}`$. On the second block it gives $`(\tilde\iota_X J_{t,\mathbb A})\otimes (\tilde\ell^\vee_A)^{\mathsf T}`$. The last hyperbolic blocks of $`u`$ are identities, so the two adelic blocks coming from $`P\otimes b_l^{\mathsf T}`$ and $`Q\otimes b_k^{\mathsf T}`$ occur in the order prescribed by $`T_\beta`$. The adelic $`i`$ matrix of the composition is $`\tilde\iota_X\otimes (\tilde\iota^\vee_A)^{\mathsf T}`$, using $`x_M=x_V\otimes x_W^{-\mathsf T}`$. These computations give the asserted frame with its specified column grouping.

To verify adaptedness, let $`F_X=[[\tilde\ell_X\mid \tilde k_X]\mid \tilde\iota_X]`$ and let $`F_A`$ be the corresponding adelic frame of $`A`$. By the two base-adapted hypotheses, and since the Kronecker product of two matrices that are [orthonormal at infinity and integral](../definitions/grh_is_ortho_integral.md) is again such a matrix, the matrix $`F_X\otimes\overline{F_A}`$ has orthonormal columns at each infinite place and integral entries at each finite place. Multiplying it on the left by $`1_{r'}\otimes J_{s',\mathbb A}`$ preserves this property, since the standard form is orthonormal at infinity and integral and the property is stable under products. After that multiplication the source column blocks, originally indexed by $`l,k,i`$ of $`A`$, are $`(\tilde k^\vee_A)^{\mathsf T},(\tilde\ell^\vee_A)^{\mathsf T},((\tilde\iota_A)^*J_{s',\mathbb A})^{\mathsf T}`$.

In the displayed frame of the theorem, the column pairs from the target and source splitting blocks occur in the following order. Within a pair, the first label refers to $`X`$ and the second to $`A`$.
```math
(l,i),\ (l,l),\ (i,l),\ b_\beta,\ (k,i),\ (k,k),\ (i,k),\ b_{\neg\beta},\ (i,i),
\qquad b_{\mathrm{true}}=(k,l),\quad b_{\mathrm{false}}=(l,k).
```
On each block this selection keeps the original indices in their respective factors. Every pair of block labels occurs once, so the associated column map is injective, including when one of the index sets is empty. After selecting the columns, multiply on the right by the standard form $`J_{v,\mathbb A}`$ with signs $`v`$ equal to $`s`$ on the source index of $`(l,i)`$ and $`(i,i)`$, signs $`t`$ on the target index of $`(i,k)`$, and signs $`+1`$ elsewhere. This inserts the factors from $`\tilde\iota^\vee_A=J_{s,\mathbb A}(\tilde\iota_A)^*J_{s',\mathbb A}`$ and from $`\tilde\iota_XJ_{t,\mathbb A}`$, and gives precisely the computed frame. The injective column selection followed by this standard-form multiplication preserves orthonormality at infinity and integrality at the finite places. Thus $`\mathrm{fr}_D(1,u)`$ is orthonormal at infinity and integral, which is the definition of $`1`$ being adapted to $`u`$ for $`D`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoLineTerms.lean#L194-L227)

```lean
/-- Poisson summation: the sums over ξ in E of θ of the terms `lineTerm` agree in both
models. Each model is the mixed Schrödinger model of one splitting of Hom(W',V') over
Hom(W,V) with explicit frames, adapted when A and X are. -/
lemma tsum_lineTerm [hA : IsBaseAdapted A] [hX : IsBaseAdapted X] : ∀ β,
  (∀ f, ∑' ξ, θ _ (lineTerm A X true (toAdele ξ) f) = ∑' ξ, θ _ (lineTerm A X β (toAdele ξ) f)) ∧ ∃ᵉ
  (D) (u : GL ((Unit × (n ⊕ Unit) ⊕ r × Unit) ⊕ Unit × _) _), (∀ a, lineTerm A X β a = D.mixedTerm
  (u⁻¹.1ᴴ *ᵥ (0 ⊕ᵥ matToVec (scalar _ a)))) ∧ IsAdapted D 1 u ∧ D.frameAt 1 u = ((((X.lAdelic ⊗ₖ
  fromCols A.iCoordᵀ A.kCoordᵀ).fromCols (X.iAdelic ⊗ₖ A.kCoordᵀ)).fromCols (cond β (X.kAdelic ⊗ₖ
  A.kCoordᵀ) (X.lAdelic ⊗ₖ A.lCoordᵀ))).fromCols (((X.kAdelic ⊗ₖ fromCols (A.iAdelicᴴ * stdForm E
  s')ᵀ A.lCoordᵀ).fromCols ((X.iAdelic * stdForm E t) ⊗ₖ A.lCoordᵀ)).fromCols (cond β
  (X.lAdelic ⊗ₖ A.lCoordᵀ) (X.kAdelic ⊗ₖ A.kCoordᵀ)))).fromCols (X.iAdelic ⊗ₖ A.iCoordᵀ) := by
  refine' let k := A.kᴴ * W'.J; let l := A.lᴴ * W'.J; let m := W.J⁻¹ * A.iᴴ * W'.J
        let S := removePlanes ..; let T β := cond β S S.symm
          let D := Splitting.mk (fromCols (X.k ⊗ₖ (fromRows (W.J * m) k)ᵀ) ((X.i * V.J⁻¹) ⊗ₖ kᵀ))
            (fromCols (X.l ⊗ₖ (fromRows m l)ᵀ) (X.i ⊗ₖ lᵀ))
            (fromCols (fromCols (X.k ⊗ₖ lᵀ) (X.l ⊗ₖ kᵀ)) (X.i ⊗ₖ mᵀ)) ..
          have h β a : lineTerm A X β a =
            (T β).mixedTerm (matToVec (scalar _ a)) ∘L D.zeroTerm := ?a
          fun β ↦ ⟨fun f ↦ by simpa [↓h, diagonal_unique, ← (@Equiv.piUnique (_ × _) (.mk' _)
              _).symm.tsum_eq] using! (S.hasSum_theta_mixedTerm _).tsum_eq.trans ((T
            β).hasSum_theta_mixedTerm _).tsum_eq.symm,
          let f x := Prod.map (.inl ∘ x) (.inr ⊕ᵥ .inl ∘ x) ⊕ᵥ .map .inr (.inl ∘ x) ⊕ᵥ
            .map (.inl ∘ cond β (.swap ∘ x) x) (.inl ∘ cond β x (.swap ∘ x))
          ⟨D.comp (T β), blockGL (blockGL (kroneckerGL 1 (transposeGL (blockGL (star W.x, 1))),
            adaptedHomBasis _ V), 1), fun _ ↦ ?b, .of_eq_submatrix_mul (.mul (.of_stdForm (s' ·.2))
            (hX.1.kronecker hA.1)) (f .inl ⊕ᵥ f .inr ⊕ᵥ .map .inr .inr) (.of_stdForm
            (((s ⊕ᵥ 1) ·.2) ⊕ᵥ 1 ⊕ᵥ 1 ⊕ᵥ (1 ⊕ᵥ (t ·.1) ⊕ᵥ 1) ⊕ᵥ (s ·.2))) (.trans ?c ?e) ?f, ?c⟩⟩
  case e | f => revert β; simp [-kAdelic, -lAdelic, Injective, ← ext_iff,
    stdForm] <;> ac_nf <;> grind
  case' c => cases β <;> simp +zetaDelta [adaptedHomBasis, Splitting.frameAt, kroneckerGL,
    map_J_inv, -coe_units_inv, star, Space.ratMap]
  case' a | b => ext1; cases β <;> simp +zetaDelta [← zeroTerm_rho_iAdelic,
    ← zeroTerm_comp, -coe_units_inv, kronecker_mulVec_eq_matToVec,
    ← smul_eq_mul_diagonal, -fromRows_map] <;> congr 1 <;> apply zeroTerm_congr
  repeat simp [hom, hypSum, homSource, homTarget, conjTranspose_J, ← W'.J⁻¹.mul_assoc,
    ← Matrix.mul_assoc _ (i _), -Matrix.mul_assoc] <;> simp [entrywise, A.card_eq,
    X.card_eq] <;> ring
```

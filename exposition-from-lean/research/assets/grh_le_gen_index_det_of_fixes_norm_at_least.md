---
type: lemma
title: "A determinant index bound from fixed vectors and character agreement"
status: draft
source:
  kind: note
depends_on: [grh_gen_index_eq_card_2, grh_card_res_field_eq_level_prime, grh_int_gl_map_reduce_above_g, grh_inv_g_idele_smul_mem_iff, lib_finite_adele_character_annihilator_inverse_different, grh_exists_mem_bessel_u_eq_eichler_map, grh_map_split_gram_lat_middle, grh_is_adelic_ohat, grh_is_unimodular_lat_middle]
uses_definitions: [grh_stably_unram, grh_agrees, grh_bessel_index, grh_frame_pair, grh_shape_top, grh_fixes_norm_at_least, grh_gen_index_2, grh_frame_image, grh_reduce_above_g, grh_simple_root_sum, grh_lat_middle, grh_trace_one_2, grh_eichler_map, grh_unipotent_char, grh_self_dual_char, grh_id_or_inv_adjoint, grh_g_idele, grh_af, grh_filling_reduction, grh_int_gl_map, grh_lat_stabilizer]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.le_genIndex_det_of_fixesNormAtLeast"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "158-212"
  statement_hash: "d69f8d50beb3"
  proof_hash: "e36a4a3705f6"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each of its infinite places. Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs, a finite middle index set $`\kappa\sqcup\{z\}`$ with distinguished index $`k_0\in\kappa`$, and [Bessel index set](../definitions/grh_bessel_index.md) $`B=I_{\mathrm{Bessel}}=\{0,\ldots,\varrho-1\}\sqcup((\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\})`$. Write $`I=\{0,\ldots,\varrho\}`$ for the positions of the frame $`(e_1,\ldots,e_\varrho,z)`$, and let $`H`$ be the matrix of its standard basis columns in lattice coordinates. Let $`C`$ be a finite index set and $`S'`$ a filling over $`E`$ of shape $`\mathfrak s`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity, that is, $`E`$ is [stably unramified](../definitions/grh_stably_unram.md).

Write $`A=\mathbb A_{E,f}`$ for the finite adeles and $`O=\widehat{\mathcal O}_E\subset A`$ for the integral finite adeles. For a commutative coefficient ring $`R`$, let $`J_R`$ be the split Gram matrix of the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md) $`T^{\mathrm{lat}}_{S',R}`$. Let $`K^{\mathrm{lat}}`$ be the lattice stabilizer, the subgroup of the unitary group of $`J_A`$ consisting of matrices whose entries and inverse entries lie in $`O`$. Write $`g_i`$ for the level primes of $`S'`$, for $`i\in\{0,1\}`$. For each $`w\in \mathcal P_i`$, the set of chosen places of $`S'`$ over $`g_i`$, write $`k_w`$ for its residue field. The reduction homomorphism $`\mathrm{red}`$ reduces the entries of matrices in $`K^{\mathrm{lat}}`$ at these chosen places and takes values in $`\prod_{i,w}\mathrm{GL}_B(k_w)`$.

Fix $`k\in K^{\mathrm{lat}}`$ and $`x\in\mathbb N`$. Assume that $`s=\mathrm{red}(k)`$ [agrees](../definitions/grh_agrees.md) with the [unipotent character](../definitions/grh_unipotent_char.md) $`\chi_{S'}`$. Thus, for every $`u,u'\in K^{\mathrm{lat}}`$ in the Bessel unipotent subgroup, $`\mathrm{red}(u)s=s\mathrm{red}(u')`$ implies equality of their unipotent character values. The Bessel unipotent subgroup consists of the unitary matrices that are block upper triangular with identity diagonal blocks for the levels $`j`$ on $`e_{j+1}`$, $`\varrho`$ on the middle block, and $`2\varrho-j`$ on $`e^*_{j+1}`$, for $`0\le j<\varrho`$. Its character is $`\chi_{S'}(u)=\psi_{S'}(g^{-1}\sigma(u))`$, where $`\psi_{S'}`$ is the [self-dual additive character](../definitions/grh_self_dual_char.md) of the finite adeles, $`g`$ is the [finite idele](../definitions/grh_g_idele.md) of $`g_0g_1`$, and $`\sigma(u)`$ sums the entries immediately above the diagonal in the frame block.

Let $`t\in\mathrm{Mat}_{B\times C}(A)`$ and $`P\in\mathrm{Mat}_{(I\sqcup I)\times C}(A)`$. Assume that all entries of $`t`$ lie in $`O`$, that $`P=(H\mid kH)^*t`$ with $`*`$ denoting conjugate transpose, where $`(H\mid kH)`$ is the [frame pair](../definitions/grh_frame_pair.md) of $`k`$, and that all rows of $`P`$ at positions $`0,\ldots,\varrho-1`$ in either copy of $`I`$ are zero. For every bijection $`\rho:C\to\{\ast\}\sqcup\{\ast\}`$, let $`\nu:C\to I\sqcup I`$ send $`c`$ to position $`\varrho`$ in the copy specified by $`\rho(c)`$. Set $`\delta=\det(P_{\nu,\mathrm{id}_C})`$, where the submatrix has entries $`P_{\nu(c),c'}`$ for $`c,c'\in C`$.

If $`\delta`$ is a unit of $`A`$ and $`s`$ [fixes frame vectors at norm at least](../definitions/grh_fixes_norm_at_least.md) $`x`$, then

```math
x\le \mathrm{ind}_A(\delta).
```

Here the [generalised index](../definitions/grh_gen_index_2.md) $`\mathrm{ind}_A`$ is the reciprocal of the additive Haar measure scaling factor on units of $`A`$ and is zero on nonunits. That $`s`$ fixes frame vectors at norm at least $`x`$ means that some finite set $`\mathcal A`$ of triples $`(i,w,b)`$, with $`i\in\{0,1\}`$, $`w\in \mathcal P_i`$, and $`b`$ Boolean, satisfies $`x\le\prod_{(i,w,b)\in\mathcal A}g_i`$. For every triple in $`\mathcal A`$ there must exist a nonzero $`v\in k_w^I`$ such that $`Hv`$ is fixed by $`s_{i,w}`$ if $`b`$ is false and by $`J_{k_w}^{-1}s_{i,w}^{-\mathsf T}J_{k_w}`$ if $`b`$ is true. The empty product is $`1`$.

## Proof

Fix $`\rho`$ and assume the two final hypotheses. Choose a witnessing set $`\mathcal A`$ for the fixed-vector norm condition. Over $`O`$, form $`Q=t^*(H\mid kH)`$, set $`D=Q_{\mathrm{id}_C,\nu}`$, and let $`d=\det D`$. By [the adelic-subring property of the integral finite adeles](grh_is_adelic_ohat.md), $`O`$ is compact, open, and stable under conjugation. Moreover, $`A`$ is Polish: $`O=\prod_u\mathcal O_u`$ is a countable product (a number field has countably many finite places) of compact metrizable local integer rings $`\mathcal O_u`$, hence compact metrizable and Polish; the additive quotient $`A/O`$ is the direct sum $`\bigoplus_u E_u/\mathcal O_u`$, where each summand $`E_u/\mathcal O_u=\bigcup_{m\ge 0}\varpi_u^{-m}\mathcal O_u/\mathcal O_u`$ (for a local uniformizer $`\varpi_u`$) is a countable union of finite quotients and thus countable, so $`A/O`$ is countable; hence $`A`$ is the countable topological disjoint union of its open $`O`$-cosets, each homeomorphic to $`O`$, and is therefore Polish. The matrices $`Q`$ and $`D`$ have entries in $`O`$, as $`k`$ has integral entries. Over $`A`$ we have $`Q^*=P`$, so the columns below position $`\varrho`$ in either copy of $`I`$ vanish in $`Q`$, and $`P_{\nu,\mathrm{id}_C}=D^*`$. Consequently $`\delta=\overline d\in O`$, and since conjugation is a ring automorphism of $`A`$, $`d`$ is also a unit of $`A`$. Applying [the equality of the generalized index of an ambient unit with the cardinality of its principal quotient](grh_gen_index_eq_card_2.md) to $`\delta`$ and $`d`$ gives $`\mathrm{ind}_A(\delta)=\#(O/\delta O)`$ and $`\mathrm{ind}_A(d)=\#(O/dO)`$. Because conjugation is a ring automorphism of $`O`$ carrying $`dO`$ onto $`\overline dO=\delta O`$, it induces an isomorphism $`O/dO\cong O/\delta O`$, hence

```math
\mathrm{ind}_A(\delta)=\mathrm{ind}_A(d)=\#(O/dO).
```

Multiplication by $`d`$ is a homeomorphism of $`A`$, so $`dO`$ is open. The quotient of the compact additive group $`O`$ by $`dO`$ is therefore compact and discrete, hence finite.

Let $`\mathcal J`$ be the full set of triples in the fixed-vector condition. For $`j=(i,w,b)\in\mathcal J`$, put $`k_j=k_w`$ and let $`f_j=\mathrm{red}^{b}_w:O\to k_j`$ be the [reduction](../definitions/grh_reduce_above_g.md) at $`w`$ with optional conjugation. This is reduction at $`w`$ preceded by conjugation when $`b`$ is true. If $`j^\dagger`$ is obtained by toggling $`b`$, then $`f_j(\overline a)=f_{j^\dagger}(a)`$ for every $`a\in O`$. Write $`O=\prod_u\mathcal O_u`$ over all finite places $`u`$ of $`E`$, and let $`e_u\in O`$ be the idempotent with component $`1`$ at $`u`$ and $`0`$ at all other places, so $`\overline{e_u}=e_{\overline u}`$. By the filling-datum axioms, the places $`w`$ for $`(i,w)\in\coprod_{i\in\{0,1\}}\mathcal P_i`$ are pairwise distinct and disjoint from their conjugates $`\overline w`$. Hence the places $`u(i,w,\mathrm{false})=w`$ and $`u(i,w,\mathrm{true})=\overline w`$ are pairwise distinct as $`j=(i,w,b)`$ ranges over $`\mathcal J`$. For each $`j=(i,w,b)\in\mathcal J`$ and $`t_0\in k_w`$, choose $`\tilde t_0\in O`$ with $`\mathrm{red}_w(\tilde t_0)=t_0`$ (using surjectivity of $`\mathcal O_w\to k_w`$) and set $`y_j(t_0)=\tilde t_0 e_w`$ if $`b`$ is false and $`y_j(t_0)=\overline{\tilde t_0 e_w}`$ if $`b`$ is true. Then $`y_j(t_0)`$ is supported solely at $`u(j)`$, so $`f_j(y_j(t_0))=t_0`$ while $`f_{j'}(y_j(t_0))=0`$ for every $`j'\ne j`$. Setting $`\ell(v)=\sum_{j\in\mathcal J}y_j(v_j)`$ therefore yields a map $`\ell:\prod_{j\in\mathcal J}k_j\to O`$ with $`f_j(\ell(v))=v_j`$ for all $`j\in\mathcal J`$. Extending a tuple by zero off $`\mathcal A`$ shows that the ring homomorphism $`\Phi=(f_j)_{j\in\mathcal A}:O\to\prod_{j\in\mathcal A}k_j`$ is surjective.

Fix $`\alpha=(i,w,b)\in\mathcal A`$ and suppose $`f_\alpha(d)\ne0`$. Let $`L=f_\alpha(k)`$, with reduction applied entrywise. We claim that any pair $`\xi,\eta\in k_\alpha^I`$ with $`H\xi=LH\eta`$ satisfies $`\xi=0`$. Here and below $`H`$ over a residue field denotes the same matrix of standard basis columns. Multiplication by $`f_\alpha(t^*)`$ gives $`f_\alpha(Q)(\xi\oplus(-\eta))=0`$. The only columns of $`f_\alpha(Q)`$ that can be nonzero are the two selected by $`\nu`$. Thus $`f_\alpha(D)`$ kills the vector on $`C`$ with entries $`(\xi\oplus(-\eta))_{\nu(c)}`$. Its determinant is $`f_\alpha(d)\ne0`$, so the two selected coordinates vanish. In particular $`\xi_\varrho=\eta_\varrho=0`$ for every such pair.

We prove the claim by descending induction on the coordinate $`a`$. The case $`a=\varrho`$ has just been proved. Suppose $`a<\varrho`$ and that $`\xi_j=0`$ for every $`j>a`$ and every pair satisfying $`H\xi=LH\eta`$. For a vector $`v`$ on $`I`$, let $`\mathrm{sh}(v)_0=0`$ and $`\mathrm{sh}(v)_j=v_{j-1}`$ for $`1\le j\le \varrho`$. Fix a pair $`(\xi,\eta)`$ satisfying the frame equality. Let $`W\subseteq k_\alpha^B`$ be the span of the columns of $`H`$ indexed by $`j< a+1`$ and the columns of $`LH`$ indexed by $`j<\varrho`$. The required identity is

```math
(mH)\cdot\mathrm{sh}(\xi)=(mLH)\cdot\mathrm{sh}(\eta)
```

for every row $`m`$ over $`k_\alpha`$ for which $`(mH)_j=0`$ when $`j< a+1`$ and $`(mLH)_j=0`$ when $`j<\varrho`$. These rows are exactly the linear forms that vanish on $`W`$. By the displayed identity they all kill $`\Delta=H\mathrm{sh}(\xi)-LH\mathrm{sh}(\eta)`$. If $`\Delta`$ lay outside $`W`$, a linear form on the finite-dimensional space $`k_\alpha^B`$ would vanish on $`W`$ and take a nonzero value on $`\Delta`$. Hence $`\Delta\in W`$. By the choice of spanning columns, write $`\Delta=LHq-Hp`$ with $`p`$ supported on $`j< a+1`$ and $`q`$ supported on $`j<\varrho`$. Then $`\xi'=\mathrm{sh}(\xi)+p`$ and $`\eta'=\mathrm{sh}(\eta)+q`$ satisfy $`H\xi'=LH\eta'`$. Since $`p_{a+1}=0`$, we have $`\xi'_{a+1}=\xi_a`$. The induction hypothesis applied to this new pair gives $`\xi_a=0`$.

To prove the identity, fix such a row $`m`$. For $`t_0\in k_\alpha`$, let $`o(t_0)=\ell(e_\alpha(t_0))-\ell(0)`$, where $`e_\alpha(t_0)`$ is the tuple supported at $`\alpha`$ with value $`t_0`$ there. Then $`o(0)=0`$, $`f_\alpha(o(t_0))=t_0`$, and all other reductions of $`o(t_0)`$ vanish. In particular $`f_j(\overline{o(t_0)})=0`$ whenever $`j`$ has Boolean component $`b`$, since $`j^\dagger\ne\alpha`$. Apply $`o`$ entrywise to rows and vectors. For a matrix $`M`$ on $`B`$ and a vector $`v`$ on $`I`$, both over $`k_\alpha`$, put

```math
A_M(v)=o(mMH)\cdot\mathrm{sh}(o(v))\in O.
```

For each $`r\in O`$ we construct one integral Bessel unipotent element for each of $`(M,v,c)=(1,\xi,a+1)`$ and $`(M,v,c)=(L,\eta,\varrho)`$. In both cases $`v_j=0`$ for $`j\ge c`$, by the induction hypothesis for $`\xi`$ and the top-coordinate calculation for $`\eta`$. The conditions on $`m`$ give $`(mMH)_j=0`$ for $`j< c`$. By [unimodularity of the middle lattice Gram matrix](grh_is_unimodular_lat_middle.md), $`T^{\mathrm{lat}}_{S',O}`$ is Hermitian and invertible over $`O`$; hence the block matrix $`J_O`$ is Hermitian and invertible over $`O`$ (its inverse is obtained by replacing the middle block with $`(T^{\mathrm{lat}}_{S',O})^{-1}`$). Setting $`Z=(o(mM)J_O^{-1})^*`$ gives a column over $`O`$ satisfying $`Z^*J_O=o(mM)`$. Since $`E`$ is [stably unramified](../definitions/grh_stably_unram.md), it contains a primitive $`5040`$th root of unity $`\zeta`$. Put $`\omega=\zeta^{1680}\in E`$. Because $`5040=3\cdot 1680`$, we have $`\omega^3=1`$ and $`\omega\ne1`$, so $`(\omega-1)(1+\omega+\omega^2)=0`$ yields $`1+\omega+\omega^2=0`$, and $`\omega`$ is integral over $`\mathbb Z`$, hence $`\omega\in\mathcal O_E`$. Because $`E`$ is a CM field, any complex embedding $`\sigma:E\hookrightarrow\mathbb C`$ satisfies $`|\sigma(\omega)|=1`$ and thus $`\sigma(\overline\omega)=\overline{\sigma(\omega)}=\sigma(\omega)^{-1}=\sigma(\omega^2)`$, whence $`\overline\omega=\omega^2`$ in $`E`$. Therefore $`(-\omega)+\overline{(-\omega)}=-(\omega+\omega^2)=1`$. Letting $`\theta\in O`$ be the diagonal image of $`-\omega\in\mathcal O_E`$ (which is integral at every finite place), compatibility of the diagonal embedding with conjugation gives $`\theta+\overline\theta=1`$, so $`\theta`$ is a [trace-one element](../definitions/grh_trace_one_2.md) of $`O`$.

Apply [the construction of an Eichler transformation in the Bessel unipotent subgroup](grh_exists_mem_bessel_u_eq_eichler_map.md) at cutoff $`c`$ to the frame coordinates $`o(v)`$, scalar $`r`$, and column $`Z`$. Its vanishing hypotheses follow from those for $`v`$ and $`mMH`$ because $`o(0)=0`$ and $`o(mM)H=o(mMH)`$, as $`H`$ selects coordinates. The resulting matrix is integral and Bessel unipotent, with simple-root sum $`rA_M(v)`$. Its matrix over $`O`$ is

```math
1+X(Z^*J_O)-(Z+\lambda X)(X^*J_O),\qquad X=rH o(v),\quad \lambda=\theta Z^*J_O Z.
```

The inclusion $`O\hookrightarrow A`$ carries this matrix to an element of $`K^{\mathrm{lat}}`$, by the entrywise ring homomorphism between unitary groups and [the entrywise change of rings for the split lattice Gram matrix](grh_map_split_gram_lat_middle.md). The matrix and its inverse are integral because they come from the integral unitary group. The unitriangular entry conditions and the simple-root sum are preserved under the inclusion. Denote the resulting elements for the two choices by $`u`$ and $`u'`$.

For every $`j`$ with Boolean component $`b`$, we have $`f_j(Z)=0`$. Indeed, $`J_OZ=o(mM)^*`$ by Hermitian symmetry. The conjugated entries on the right reduce to zero at $`j`$, and $`f_j(J_O)`$ is invertible. Since $`\lambda=\theta\,o(mM)Z`$ and $`Z^*J_O=o(mM)`$, we obtain $`f_j(\lambda)=0`$ and $`f_j(Z^*J_O)=f_j(o(mM))`$ as well. The reduced Eichler matrix is therefore

```math
1+f_j(r)\bigl(Hf_j(o(v))\bigr)f_j(o(mM)).
```

For $`j\ne\alpha`$ with Boolean component $`b`$, both matrices reduce to the identity. At $`\alpha`$ their reductions are $`1+f_\alpha(r)(H\xi)m`$ and $`1+f_\alpha(r)(H\eta)(mL)`$, respectively. Multiplying the first on the right by $`L`$ and the second on the left by $`L`$ gives equal matrices because $`H\xi=LH\eta`$. Thus $`f_j(u)f_j(k)=f_j(k)f_j(u')`$ for every $`j`$ with Boolean component $`b`$. For each pair $`(i',w')`$ with $`i'\in\{0,1\}`$ and $`w'\in\mathcal P_{i'}`$, taking $`j=(i',w',b)`$, [the reduction of conjugated integral stabilizer elements as inverse adjoints](grh_int_gl_map_reduce_above_g.md) identifies $`f_j(u)`$, $`f_j(k)`$, and $`f_j(u')`$ with the images of $`\mathrm{red}(u)_{i',w'}`$, $`s_{i',w'}`$, and $`\mathrm{red}(u')_{i',w'}`$ under the same [identity or inverse-adjoint automorphism](../definitions/grh_id_or_inv_adjoint.md) of $`\mathrm{GL}_B(k_{w'})`$. Injectivity of this automorphism gives $`\mathrm{red}(u)s=s\mathrm{red}(u')`$.

Agreement gives equality of the two unipotent character values. Substituting the simple-root sums and using the additive character law, with values written multiplicatively, gives

```math
\psi_{S'}\bigl(rg^{-1}(A_1(\xi)-A_L(\eta))\bigr)=1.
```

This holds for every $`r\in O`$. By [the self-annihilation of the integral finite adeles under the filling character](../library/tate_fourier_analysis/assets/lib_finite_adele_character_annihilator_inverse_different.md), the element $`g^{-1}(A_1(\xi)-A_L(\eta))`$ is integral. By [the integrality criterion after scaling by the inverse level idele](grh_inv_g_idele_smul_mem_iff.md), the difference $`A_1(\xi)-A_L(\eta)`$ reduces to zero at every triple. At $`\alpha`$, reduction sends each $`o(t_0)`$ to $`t_0`$ and commutes with the dot product and the shift. The reduced difference is $`(mH)\cdot\mathrm{sh}(\xi)-(mLH)\cdot\mathrm{sh}(\eta)`$. This proves the annihilator identity and completes the induction.

The fixed-vector witness at $`\alpha`$ gives a nonzero $`v\in k_\alpha^I`$ with $`LHv=Hv`$ by the same identification of reductions as inverse adjoints. Taking $`\xi=\eta=v`$ contradicts the induction conclusion. Hence $`f_\alpha(d)=0`$ for every $`\alpha\in\mathcal A`$.

It follows that $`dO\subseteq\ker\Phi`$, so $`\Phi`$ induces a surjection from $`O/dO`$ onto $`\prod_{(i,w,b)\in\mathcal A}k_w`$. By [the equality of the order of the residue field at a chosen place with the level prime](grh_card_res_field_eq_level_prime.md), each such factor has cardinality $`g_i`$. Using the norm witness and viewing the resulting natural-number bounds in $`\mathbb R`$ gives

```math
x\le\prod_{(i,w,b)\in\mathcal A}g_i\le\#(O/dO)=\mathrm{ind}_A(\delta).
```

For $`\mathcal A=\varnothing`$, the product of residue fields is a singleton and the same count applies.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L158-L212)

```lean
/-- Let k ∈ K have an agreeing reduction s with `Filling.FixesNormAtLeast` s x (x is a number), and
let two
integral forms vanish on X and kX. If the determinant δ of their pairings with z and kz is an idele,
then x ≤ [δ] = `genIndex` δ.

Here X is spanned by e₁, …, e_ϱ.

Agreeing characters force shared vectors up the flag. -/
lemma le_genIndex_det_of_fixesNormAtLeast [StablyUnram E] {k x} (s :
  S'.Agrees (S'.reduction k)) {t : Matrix 𝔰.BesselIndex τ' _} {P} (ht : IsIntMatrix (Ô E) t)
  (i : (framePair k.1)ᴴ * t = P) (z : P.submatrix (.map castSucc castSucc) id = 0) (ρ :
  τ' ≃ Unit ⊕ Unit) : let g := .map (fun _ ↦ 𝔰.top) (fun _ ↦ 𝔰.top) ∘ ρ
  IsUnit (P.submatrix g id).det → S'.FixesNormAtLeast (S'.reduction k) x → x ≤
    genIndex (P.submatrix g id).det := by
  intro g u ⟨A, F, G⟩; choose l H using S'.exists_reduceAboveG_eq
  let Q := @of _ _ (Ô E) (⟨_, ht.isInt_conjTranspose · ·⟩) * (frameImage 1).fromCols
    (frameImage (intGL.map (.id _) ⟨_, k.2⟩).1)
  obtain rfl : (Q.map (↑))ᴴ = P := by aesop (add simp [mul_apply, star_mul])
  have p := genIndex_pos u.unit; simp [← ext_iff, ← conjTranspose_submatrix] at z u p ⊢
  erw [submatrix_map, ← (Ô E).subtype.map_det,
    genIndex_eq_card isOpen_Ô isCompact_Ô (by simp) u] at *
  refine mod_cast ((F.trans_eq (by simp [Nat.card_pi, card_resField_eq_levelPrime,
    ← A.prod_attach])).trans (Nat.card_congr ((RingHom.pi fun w : A ↦ S'.reduceAboveG
    w.1).quotientKerEquivOfSurjective fun t ↦ ⟨l fun w ↦ dite _ (t ⟨w, ·⟩) fun _ ↦ 0, by
    ext; simp [H]⟩).1).ge).trans (@index_antitone _ _ _ _ ((Ideal.span_singleton_le_iff_mem _).2
    (funext fun ⟨⟨p, b⟩, h⟩ ↦ ((S'.reduceAboveG _).map_det _).trans (by_contra fun n ↦ (G _ h).elim
    fun x h ↦ x.2 (funext ((wellFounded_gt.fix fun a ih x y h ↦ ?_ : ∀ a x y, frameImage 1 *ᵥ x =
    frameImage (intGL.map (S'.reduceAboveG _) ⟨_, k.2⟩).1 *ᵥ y → x a = 0) · _ x (by simpa [←
    intGL_map_reduceAboveG, mul_inclMatrix, Units.smul_def] using! h.symm)))))) ⟨mod_cast p.ne'⟩)
  replace n := by simpa [g, funext_iff, reindex_equiv ρ.symm] using eq_zero_of_mulVec_eq_zero (v :=
    (x ⊕ᵥ -y) ∘ g) n (by simpa [funext_iff, mulVec_eq_sum, sum_univ_castSucc, reindex_equiv ρ.symm,
    g, z] using (by simp [Q, ← mulVec_mulVec, ← submatrix_map, mulVec_neg, add_neg_eq_zero, h]; rfl
    : Q.map (S'.reduceAboveG _) *ᵥ (x ⊕ᵥ -y) = 0))
  cases' a using lastCases with a; simp [n]
  let o t := l (Pi.single (p, b) t) - l 0
  have G q t : S'.reduceAboveG (q, b) (star (o t)) = 0 := by cases b <;> simp_all [o, reduceAboveG]
  refine (exists_mulVec_eq_of_annihilator _ _ (.Iio a.succ) (.Iio 𝔰.top) (cons 0 (init x))
    (cons 0 (init y)) fun m c c' ↦ ?_
    ).elim fun x ⟨_, h, e, _⟩ ↦ (e a.succ (by simp) ▸ ih _ (by simp) _ _ h :)
  let A M x := o ∘ (m ᵥ* frameImage M) ⬝ᵥ cons 0 (init (o ∘ x))
  have' := (S'.inv_gIdele_smul_mem_iff (A 1 x - A _ y)).1
    ((S'.forall_selfDualChar_mul_eq_one_iff _).1 fun r ↦ _) (p, b)
  simpa [A, dotProduct, sum_univ_succ, init, o, H] using this
  -- the Eichler map over Ô of a multiple of a vector of the flag and a form
  have V a x M (hx : ∀ b ≥ a, x b = 0) (c : ∀ b < a, (m ᵥ* frameImage M) b = 0) : ∃ u :
    S'.latStabilizer, u.1 ∈ besselU ∧ simpleRootSum u.1 = r * A M x ∧
    ∀ q, let f := S'.reduceAboveG (q, b); (intGL.map f ⟨u, u.2⟩).1 =
      1 + f r • vecMulVec (frameImage 1 *ᵥ f ∘ o ∘ x) (f ∘ o ∘ (m ᵥ* M)) := by
    obtain ⟨⟨v, Z⟩, _, _, τ, i, _, _, e⟩ :=
      exists_star_vecMul_eq (S'.latMiddle _).splitGram (o ∘ (m ᵥ* M)), exists_skew_unit (A := 𝔸f E)
    have : TraceOne (Ô E) := ⟨⟨τ, i⟩, Subtype.ext e⟩
    have ⟨u, n, w, e⟩ :=
      exists_mem_besselU_eq_eichlerMap a (o ∘ x) r Z (by simp [o, hx · ·]) (by simp_all [o, vecMul])
    use ⟨U.map _ (by simp) (map_splitGram_latMiddle _) u, _, rfl⟩, n.map_mem_unitriangularOn
      _, by simpa [simpleRootSum] using! congr($w.1), fun _ ↦ congr(Matrix.map $e _).trans
      (by simp [eichlerMap, *, vecMulVec_apply, apply_ite, entrywise, vecMul])
  obtain ⟨⟨u, hu, w, e⟩, u', hu', _⟩ := V _ x 1 (ih · · x y h) c, V _ y _ (by simp [n]) c'
  have := s _ _ hu hu' ?_; simpa [unipotentChar, *, Units.smul_def, mul_sub, mul_left_comm r.1,
    AddChar.map_sub_eq_div, (S'.selfDualChar.val_isUnit _).div_eq_one_iff_eq]
  funext j v; apply (S'.idOrInvAdjoint b).injective; obtain rfl | _ := eq_or_ne ⟨j,
    v⟩ p <;> simp [add_mul, o, *, ← intGL_map_reduceAboveG, Units.ext_iff, comp_def, mul_add,
    vecMulVec_mul, mul_vecMulVec, ← Pi.zero_def]
  erw [mul_inclMatrix]
```

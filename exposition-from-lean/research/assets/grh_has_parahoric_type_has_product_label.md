---
type: lemma
title: "Parahoric type implies product label"
status: draft
source:
  kind: note
depends_on: [grh_sum_eval_gl_prod_eq_zero_iff, grh_lift_det_char, grh_label_char_mul_det, grh_as_algebra_hom_eq_sum, grh_rank_inner_label_char, grh_label_char_degree_bounds, grh_exists_lift_brauer_lift, grh_gap_lift_mul_mu, grh_lift_mul_2, grh_irreducible_criteria_of_is_class_function]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_has_parahoric_type, grh_faithful_char, grh_char_name, grh_has_product_label, grh_reindex_gl, grh_label_char, grh_has_label_2, grh_lift_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HasParahoricType.hasProductLabel"
  module: "Lib.GaloisRep.LocalGlobal.ParahoricTypeLabel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/LocalGlobal/ParahoricTypeLabel.lean"
  lines: "31-56"
  statement_hash: "51ae1b549aa3"
  proof_hash: "e248c6a63d2d"
---

## Statement

Notation. $`E`$ is a CM number field and $`n,\rho`$ are finite index sets. $`M`$ is an arbitrary set and $`s\in\mathbb N`$. $`w`$ is a finite place of $`E`$ that is split ($`\bar w\ne w`$). Write $`k_w`$ for its residue field, which is finite. Write $`\mathcal O_w`$ for the integers of $`E_w`$ and $`G_\rho=\mathrm{GL}_\rho(k_w)`$. Let $`T=\omega_{k_w}\colon\overline{k_w}\to\mathbb C`$ be the [chosen character](../definitions/grh_faithful_char.md) of an algebraic closure of $`k_w`$. It is faithful. For a complex multiplicative character $`\lambda`$ of $`k_w`$, put $`x_\lambda=\mathrm{name}_T(\lambda)\in k_w^\times`$, its [name](../definitions/grh_char_name.md). Here $`\mathrm{name}_T`$ is a group isomorphism from the group of complex multiplicative characters of $`k_w`$ onto $`k_w^\times`$. Write $`\Xi_c`$ for the [label character](../definitions/grh_label_char.md) of $`c`$, a Hall function over $`k_w`$, evaluated on invertible matrices through their similarity classes. Let $`\mathrm{red}\colon\mathrm{GL}_n(\mathcal O_w)\to\mathrm{GL}_n(k_w)`$ be reduction, which is surjective. Let $`\varsigma`$ be a chosen set-theoretic section of $`\mathrm{red}`$, and $`\iota_w\colon\mathrm{GL}_n(E_w)\to G_f`$ the split-place homomorphism. Let $`R`$ be the right regular action on functions $`G_f\to(M\to\mathbb C)`$, given by $`(R(h)\Phi)(z)=\Phi(zh)`$. For $`b\colon n\to\{0,\ldots,s\}`$, let $`P_b\subseteq\mathrm{GL}_n(k_w)`$ be the subgroup of $`b`$-block-upper-triangular matrices (the parabolic subgroup of $`b`$). For $`j\in\{0,\ldots,s\}`$, let $`p\mapsto p_{jj}`$, $`P_b\to\mathrm{GL}_{b^{-1}(j)}(k_w)`$, be the $`j`$-th diagonal block. For a Hall function $`A`$ and $`t\in\mathbb N`$, write $`A_{[t]}`$ for its rank-$`t`$ part, which keeps the values in dimension $`t`$ and is zero in every other dimension; $`*`$ denotes the Hall product. Integral matrices are written $`\gamma\in\mathrm{GL}_n(\mathcal O_w)`$, so the letter $`k`$ is not used for both a matrix and the residue field.

Data: a complex representation $`\sigma`$ of $`G_\rho`$ on $`V`$; $`y\in V`$; $`f\colon G_f(E,n)\to(M\to\mathbb C)`$, where $`G_f(E,n)`$ is the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md); an embedding $`e\colon\rho\hookrightarrow n`$; $`b\colon n\to\{0,\ldots,s\}`$; $`c\in k_w[X]`$; characters $`\psi`$ and $`\chi_0,\ldots,\chi_{s-1}`$ of $`k_w`$; and a $`\mathbb C`$-linear map $`L\colon V\to(G_f\to M\to\mathbb C)`$.

Hypotheses:

- (H1) $`L`$ is injective.
- (H2) $`\sigma(e_c)y\ne0`$, where $`e_c\in\mathbb C[G_\rho]`$ is the label idempotent. By definition, $`e_c=\sum_g(\Xi_c(1)/|G_\rho|)\,\overline{\Xi_c(g)}\,g`$ if $`c`$ is a label of degree $`|\rho|`$, and $`e_c=0`$ otherwise.
- (H3) $`f`$ [has parahoric type](../definitions/grh_has_parahoric_type.md) $`(e,b,\psi,\chi,F)`$ at $`w`$, with $`F(x)=L(\sigma(x)y)`$. That is:
  - (a) for every $`i\in n`$, $`b(i)=0`$ if and only if $`i\in e(\rho)`$;
  - (b) take any $`\gamma\in\mathrm{GL}_n(\mathcal O_w)`$ with $`\mathrm{red}\gamma\in P_b`$ and any $`x\in G_\rho`$. If $`(\mathrm{red}\gamma)_{e,e}`$, the submatrix $`\bigl((\mathrm{red}\gamma)_{e(r),e(r')}\bigr)_{r,r'\in\rho}`$, equals the underlying matrix of $`x`$, then $`R(\iota_w\gamma)f=\bigl(\prod_{l< s}\chi_l(\det(\mathrm{red}\gamma)_{l+1,l+1})\bigr)\,\psi(\det x)\,L(\sigma(x)y)`$.
- (H4) $`l\mapsto\chi_l`$ is injective.

Let $`a=c^{(x_\psi)}`$, the polynomial obtained from $`c`$ by scaling its roots by $`x_\psi`$.

- (H5) For every $`l< s`$, $`a(x_{\chi_l})\ne0`$.

Conclusion: $`f`$ [has product label](../definitions/grh_has_product_label.md) $`(a,\chi,t)`$ at $`w`$, with respect to $`T`$ and the degree $`|\rho|`$, where $`t_l=\#\{i\in n:b(i)=l+1\}`$. That is:

- (C1) $`a`$ is a label of degree $`|\rho|`$: $`a`$ is monic and squarefree, $`\deg a=|\rho|`$, and $`a(0)\ne0`$.
- (C2) $`a\prod_l(X-x_{\chi_l})`$ is separable.
- (C3) $`|\rho|+\sum_lt_l=|n|`$.
- (C4) $`f`$ [has label](../definitions/grh_has_label_2.md) $`\Xi`$ at $`w`$, where $`\Xi(g)=\bigl(\Xi_a*\prod^{*}_l(\chi_l\circ\det)_{[t_l]}\bigr)(g)`$, with $`\chi_l\circ\det`$ the determinant character and the product taken in the Hall ring. That is:
  - (C4a) every $`\gamma\in\mathrm{GL}_n(\mathcal O_w)`$ with $`\mathrm{red}\gamma=1`$ satisfies $`R(\iota_w\gamma)f=f`$;
  - (C4b) $`\sum_{g\in\mathrm{GL}_n(k_w)}\overline{\Xi(g)}\,R(\iota_w(\varsigma g))f\ne0`$.

## Proof

Step 0 (unpacking H2). If $`c`$ were not a label of degree $`|\rho|`$, then $`e_c=0`$ and $`\sigma(e_c)y=0`$, which contradicts H2. So (i) $`c`$ is a label of degree $`|\rho|`$. In the surviving branch, the action of a group-algebra element as a coefficient-weighted sum gives $`\sigma(e_c)y=(\Xi_c(1)/|G_\rho|)\,Y`$, where $`Y:=\sum_{g\in G_\rho}\overline{\Xi_c(g)}\,\sigma(g)y`$. Here $`\Xi_c`$ is built with $`\omega_{k_w}=T`$. H2 therefore gives (ii) $`Y\ne0`$, and also $`\Xi_c(1)\ne0`$.

Step 1 (block $`0`$ is $`\rho`$). By H3a, there is a bijection $`\varepsilon\colon\{i\in n:b(i)=0\}\to\rho`$, namely the inverse of $`e`$ onto its image $`e(\rho)=b^{-1}(0)`$. Then $`\varepsilon^{-1}(r)=e(r)`$. For $`p\in P_b`$, put $`\pi(p):=\varepsilon_*(p_{00})\in G_\rho`$, the [relabelling](../definitions/grh_reindex_gl.md) of $`p_{00}`$ along $`\varepsilon`$. Then $`\pi(p)_{r,r'}=(p_{00})_{\varepsilon^{-1}r,\varepsilon^{-1}r'}=p_{e(r),e(r')}`$. So $`\pi`$ is a group homomorphism, and $`(\mathrm{red}\gamma)_{e,e}=\pi(\mathrm{red}\gamma)`$ by definition whenever $`\mathrm{red}\gamma\in P_b`$. With $`x=\pi(\mathrm{red}\gamma)`$, H3b gives

(★) $`R(\iota_w\gamma)f=\Phi(\mathrm{red}\gamma)`$, where $`\Phi(p):=\bigl(\prod_l\chi_l(\det p_{l+1,l+1})\bigr)\,\psi(\det\pi(p))\,L(\sigma(\pi(p))y)`$.

Step 2 (C4a). Apply (★) with $`\gamma=1`$. The maps $`\mathrm{red}`$, $`\iota_w`$, $`p\mapsto p_{jj}`$ and $`\pi`$ are homomorphisms, characters equal $`1`$ at $`1`$, and $`\sigma(1)=\mathrm{id}`$. So $`f=R(\iota_w1)f=L(y)`$. Now let $`\mathrm{red}\gamma=1`$. Then $`\mathrm{red}\gamma\in P_b`$, and (★) gives $`R(\iota_w\gamma)f=\Phi(1)=L(y)=f`$.

Step 3 (C1). Apply the preservation of labels under root scaling to (i) with the unit $`x_\psi`$.

Step 4 (C2). $`k_w`$ is finite, hence perfect. So the squarefree polynomial $`a`$ is separable. A product of linear factors $`\prod_l(X-x_{\chi_l})`$ is separable if and only if $`l\mapsto x_{\chi_l}`$ is injective. That map is the composite of $`\chi`$ (injective by H4), $`\mathrm{name}_T`$ (an isomorphism) and the inclusion $`k_w^\times\subseteq k_w`$ (injective). Each $`X-x_{\chi_l}`$ is prime and does not divide $`a`$, because by H5 $`x_{\chi_l}`$ is not a root of $`a`$. So $`a`$ is coprime to each factor, hence to the product. A product of coprime separable polynomials is separable, which gives (C2).

Step 5 (C3). Partitioning $`n`$ into the fibres of $`b`$ gives $`|n|=\sum_{j=0}^{s}\#b^{-1}(j)`$. Splitting off $`j=0`$, this equals $`\#b^{-1}(0)+\sum_l\#b^{-1}(l+1)=\#b^{-1}(0)+\sum_lt_l`$. Finally $`\#b^{-1}(0)=|\rho|`$ through $`\varepsilon`$.

Step 6 (C4b). Suppose for contradiction that $`Z:=\sum_g\overline{\Xi(g)}\,R(\iota_w(\varsigma g))f=0`$. The summation domains $`\mathrm{GL}_n(k_w)`$, $`P_b`$, and $`G_\rho`$ are all finite, so the finitary sums over them are ordinary finite sums.

(6a) Rewriting $`\Xi`$. Let $`F_0:=\Xi_a`$ and $`F_{l+1}:=\chi_l\circ\det`$ for $`l< s`$, Hall functions indexed by $`j\in\{0,\ldots,s\}`$. Then $`\prod^{*}_j(F_j)_{[\#b^{-1}(j)]}=(\Xi_a)_{[\#b^{-1}(0)]}*\prod^{*}_l(\chi_l\circ\det)_{[t_l]}`$ by splitting off $`j=0`$. Each Green factor $`\tau_P`$ is supported in dimension $`\deg P`$, and the Hall unit (the empty product for $`a=1`$) is supported in dimension $`0`$; for a Hall product evaluated on an endomorphism of a finite-dimensional $`k_w`$-vector space $`U`$, every invariant subspace $`W\le U`$ satisfies $`\dim_{k_w}W+\dim_{k_w}(U/W)=\dim_{k_w}U`$, so induction on the monic irreducible factors of $`a`$ shows that $`\Xi_a`$ is supported in dimension $`\deg a=|\rho|`$ by (C1). Hence $`(\Xi_a)_{[\#b^{-1}(0)]}=(\Xi_a)_{[|\rho|]}=\Xi_a`$, and $`\Xi(g)=\bigl(\prod^{*}_j(F_j)_{[\#b^{-1}(j)]}\bigr)(g)`$.

(6b) Applying [the vanishing criterion for a Hall product sum and its translated parabolic sums](grh_sum_eval_gl_prod_eq_zero_iff.md). Take the $`\mathbb C`$-module $`V'=(G_f\to M\to\mathbb C)`$, $`A(g)=R(\iota_w(\varsigma g))\in\mathrm{End}_{\mathbb C}V'`$, and $`v=f`$. The lemma has two hypotheses.

- Each $`F_j`$ has a [common lift](../definitions/grh_lift_2.md) to itself over $`\mathbb N`$ for the identity extension $`k_w/k_w`$. For $`j=0`$, put $`r:=|\rho|`$ and $`G_r:=\mathrm{GL}_{\{0,\ldots,r-1\}}(k_w)`$; we first show that $`\Xi_a|_{G_r}`$ is an irreducible character of $`G_r`$. Since $`\Xi_a`$ is evaluated on similarity classes, $`\Xi_a|_{G_r}`$ is a class function on the finite group $`G_r`$. By (C1) and the faithfulness of $`T`$ on the algebraically closed field $`\overline{k_w}`$, [orthonormality of Green's label characters](grh_rank_inner_label_char.md) gives $`\langle\Xi_a,\Xi_a\rangle_{G_r}=1`$, and [bounds for the Green label character at the identity](grh_label_char_degree_bounds.md) give $`\mathrm{Re}\Xi_a(1_{G_r})\ge 0`$. Next, we show by induction on the monic irreducible factors of $`a`$ that $`\Xi_a`$ lifts over $`\mathbb Z`$ to some function in $`\mathrm{Hall}(k_w)`$ (for $`k_w/k_w`$): for $`a=1`$, the Hall unit lifts to itself via the trivial character in rank $`0`$ and $`0`$ in positive ranks; for each monic irreducible factor $`P`$ of degree $`m`$, we have $`\tau_P=(-1)^m((\beta_{\theta_x}\cdot\mu)*\mathbf 1)_{[m]}`$ for a root $`x\in\overline{k_w}`$ of $`P`$, where $`\beta_{\theta_x}`$ has a $`\mathbb Z`$-lift by [existence of an integral Shintani lift of the Brauer lift](grh_exists_lift_brauer_lift.md), so $`\beta_{\theta_x}\cdot\mu`$ has a $`\mathbb Z`$-lift by [compatibility of common lifts with multiplication by the Hall Möbius function](grh_gap_lift_mul_mu.md), then $`(\beta_{\theta_x}\cdot\mu)*\mathbf 1`$ has a $`\mathbb Z`$-lift by [multiplicativity of common lifts for the Hall product](grh_lift_mul_2.md) with the constant-one lift (witnessed by the trivial character in every rank), and keeping the witness in rank $`m`$ (with $`0`$ in all other ranks) and multiplying by $`(-1)^m\in\mathbb Z`$ yields a $`\mathbb Z`$-lift of $`\tau_P`$; multiplying these lifts via [multiplicativity of common lifts for the Hall product](grh_lift_mul_2.md) gives a $`\mathbb Z`$-lift of $`\Xi_a`$. Restricting its rank-$`r`$ witness to $`G_r`$ shows $`\Xi_a|_{G_r}\in\mathrm{vchar}_{\mathbb Z}(G_r)`$, so $`\langle\eta,\Xi_a\rangle_{G_r}\in\mathbb Z`$ for every character $`\eta`$ of $`G_r`$ (as the inner product of any two characters of a finite group is a nonnegative integer). Applying part (1) of [three criteria for class functions on a finite group](grh_irreducible_criteria_of_is_class_function.md) with $`I=\Xi_a|_{G_r}`$ shows that $`\Xi_a|_{G_r}`$ is an irreducible character, hence a character in $`\mathrm{vchar}_{\mathbb N}(G_r)`$. Since $`\mathrm{Gal}(k_w/k_w)`$ is trivial, the projection $`G_r\rtimes\mathrm{Gal}(k_w/k_w)\to G_r`$ is an isomorphism, so pulling back $`\Xi_a|_{G_r}`$ gives a character $`\Phi_r\in\mathrm{vchar}_{\mathbb N}(G_r\rtimes\mathrm{Gal}(k_w/k_w))`$ descending to $`\Xi_a`$ on both sides of $`k_w/k_w`$ in rank $`r`$ (the only Galois element is the identity, of order $`1`$). For each $`m\in\mathbb N`$, taking $`\Phi_r`$ when $`m=r`$ and the zero function $`0\in\mathrm{vchar}_{\mathbb N}(\mathrm{GL}_m(k_w)\rtimes\mathrm{Gal}(k_w/k_w))`$ when $`m\ne r`$ gives a common $`\mathbb N`$-lift of $`\Xi_a`$ to itself in every rank $`m`$, because $`\Xi_a=(\Xi_a)_{[r]}`$ vanishes on $`\mathrm{GL}_m(k_w)`$ for $`m\ne r`$ by (6a). For $`j=l+1`$, apply [common Shintani lifts for determinant characters](grh_lift_det_char.md) with the extension $`k_w`$ of itself and the character $`\chi_l`$. Its side condition, that the name of $`\chi_l`$ maps to itself, holds trivially.
- Compatibility $`A(g)A(g')f=A(gg')f`$. $`R`$ is a representation, since $`(R(h_1)R(h_2)H)(z)=H(zh_1h_2)`$ for every $`H\in V'`$. Together with $`\iota_w`$ and the subgroup inclusion being homomorphisms, this gives $`A(g)A(g')=R(\iota_w(\varsigma g\cdot\varsigma g'))`$. Put $`u:=\varsigma(gg')^{-1}\varsigma g\,\varsigma g'\in\mathrm{GL}_n(\mathcal O_w)`$. Then $`\mathrm{red}u=(gg')^{-1}gg'=1`$, since $`\mathrm{red}(\varsigma x)=x`$. By Step 2, $`R(\iota_w(\varsigma g\,\varsigma g'))f=R(\iota_w\varsigma(gg'))R(\iota_wu)f=R(\iota_w\varsigma(gg'))f`$.

The left side of the lemma is exactly $`Z=0`$. The forward direction, taken at the identity, gives $`\sum_{p\in P_b}\overline{\prod_jF_j(p_{jj})}\,R(\iota_w(\varsigma p))f=0`$.

(6c) Evaluating each term. Since $`\mathrm{red}(\varsigma p)=p\in P_b`$, (★) gives $`R(\iota_w(\varsigma p))f=\Phi(p)`$. The block entries of index $`l+1`$ agree because the corresponding subgroup elements agree.

- Factor $`j=0`$. $`\pi(p)`$ has underlying matrix obtained from $`p_{00}`$ by relabelling rows and columns along $`\varepsilon`$, so the invariance of similarity classes under simultaneous reindexing gives $`\Xi_a(p_{00})=\Xi_a(\pi(p))`$. By [determinant twists of label characters](grh_label_char_mul_det.md), applied with (i), the character $`\psi`$ and $`a=c^{(x_\psi)}`$, this equals $`\Xi_c(\pi(p))\,\psi(\det\pi(p))`$.
- Factor $`j=l+1`$. $`(\chi_l\circ\det)(p_{l+1,l+1})=\chi_l(\det p_{l+1,l+1})`$ by the evaluation of the determinant character on an invertible matrix.
- Cancellation. Take a character $`\lambda`$ of $`k_w`$ and a unit $`u`$. Then $`\lambda(u)^{|k_w^\times|}=\lambda(1)=1`$, so $`|\lambda(u)|=1`$ and $`\overline{\lambda(u)}\,\lambda(u)=1`$. Apply this to $`\psi(\det\pi(p))`$ and to each $`\chi_l(\det p_{l+1,l+1})`$. These determinants are units because the blocks are invertible.

So the $`p`$-th term equals $`\overline{\Xi_c(\pi(p))}\,L(\sigma(\pi(p))y)`$, and therefore $`\sum_{p\in P_b}\overline{\Xi_c(\pi(p))}\,L(\sigma(\pi(p))y)=0`$.

(6d) Descending to $`G_\rho`$. $`\pi`$ is surjective. For $`g\in G_\rho`$, consider the extension $`\mathrm{diag}(g,1)\in\mathrm{GL}_n(k_w)`$ of $`g`$ along $`e`$ by the identity. By the restriction and complementary rows of this extension, its rows outside $`e(\rho)`$ agree with the identity. If $`b(j)< b(i)`$, then $`b(i)\ne0`$, so $`i\notin e(\rho)`$ by H3a, and $`i\ne j`$. Hence the $`(i,j)`$ entry is $`\delta_{ij}=0`$. So $`\mathrm{diag}(g,1)`$ is $`b`$-block-upper-triangular and lies in $`P_b`$. Also $`\pi(\mathrm{diag}(g,1))_{r,r'}=\mathrm{diag}(g,1)_{e(r),e(r')}=g_{r,r'}`$ by the same result. Fix $`(z,m)`$ and put $`\varphi(g):=\overline{\Xi_c(g)}\,L(\sigma(g)y)(z)(m)`$. By the invariance of finite means under pullback by surjective homomorphisms, applied to the surjective homomorphism $`\pi`$, the mean of $`\varphi\circ\pi`$ over $`P_b`$ equals the mean of $`\varphi`$ over $`G_\rho`$. The left side is $`0`$ by (6c), so $`\sum_{g\in G_\rho}\varphi(g)=0`$. This holds for every $`(z,m)`$. By linearity of $`L`$, $`L(Y)=0=L(0)`$, and H1 gives $`Y=0`$. This contradicts Step 0 (ii), so $`Z\ne0`$.

Steps 3, 4, 5, 2 and 6 give (C1), (C2), (C3), (C4a) and (C4b) respectively, which together say that $`f`$ has product label $`(a,\chi,t)`$ at $`w`$. The argument does not depend on $`s=0`$ or on any block $`b^{-1}(j)`$ being empty, because empty products and sums are handled uniformly. ∎

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/LocalGlobal/ParahoricTypeLabel.lean#L31-L56)

```lean
/-- Type implies label (Frobenius reciprocity): let c be a label of degree |ρ|, c' its roots
scaled by x_ψ, the χ_l distinct, c'(x_{χ_l}) ≠ 0, and Σ conj(Ξ_c(x))F(x) ≠ 0. Then
`HasParahoricType` gives `HasProductLabel` for c', the χ_l and the block sizes. -/
lemma HasParahoricType.hasProductLabel {f hw e y b c ψ} {χ : Fin s → _} (L : V →ₗ[ℂ] Gf E n →
  M → ℂ) (hL : Injective L) (h₂ : σ.asAlgebraHom (labelIdem ρ c) y ≠ 0) (h :
  HasParahoricType f hw e b ψ χ (L <| σ · y)) (hχ : Injective χ) : let T := faithfulChar (ResField
    w); let a := c.scaleRoots (charName T ψ); (∀ l, ¬a.IsRoot
      (charName T (χ l)).1) → HasProductLabel f hw T (card ρ) a χ (card {i // b i = ·.succ}) := by
  intro T a hψ; simp [labelIdem, asAlgebraHom_eq_sum, apply_ite, ite_apply] at h₂; exact
  let ε := (Equiv.subtypeEquivRight h.1).trans e.toEquivRange.symm
  have h₁ k g := h.2 k (reindexGL ε (blockHom b 0 ⟨_, g⟩)) g rfl
  have hK k _ := .symm (by simpa [*] using h₁ 1)
  have H g x y := by simpa using hK (y⁻¹ * g * x)
  have d := h₂.1.scaleRoots _
  ⟨d, (PerfectField.separable_iff_squarefree.2 d.2.1).mul (by simpa [Units.val_inj, Injective,
    separable_prod_X_sub_C_iff]) (.symm (.prod_left (by simpa [dvd_iff_isRoot,
    (prime_X_sub_C _).coprime_iff_not_dvd]))), by simp [sum_univ_succ, card_congr ε, ← card_congr
    (.sigmaFiberEquiv b)], hK, fun z ↦ h₂.2 (hL (by
  ext; have := congrFun₂ ((sum_evalGL_prod_eq_zero_iff b (F :=
    cons _ (detChar ∘ χ)) (cases (lift_labelChar_self T d) fun _ ↦ lift_detChar T rfl) _ fun _ _ ↦
    H _ _ (surjInv reduceGL_surjective _) (by simp [surjInv_eq])).1
    (by simpa [prod_univ_succ, card_congr ε, rankPart_labelChar, d] using z) 1) ‹_› ‹_›
  simp [prod_univ_succ, mul_assoc, h₁, ← mul_sum, star_apply', ↓isUnits_det_units, surjInv_eq,
    inv_apply_eq_inv', prod_ne_zero_iff, apply_eq_zero_iff, ← labelChar_mul_det h₂.1] at *
  simp_rw [Hall.evalGL, ← simClassOf_submatrix ε.symm, ← finsum_eq_sum_of_fintype] at *
  exact .inr
    ((mul_eq_zero_iff_right (by simp)).1 ((finMean_comp_surjective ((reindexGL ε).toMonoidHom.comp
    (blockHom b 0)).toAdditive (⟨⟨extendGL e ·, fun _ ↦ by grind [one_apply_ne, extendGL_spec]⟩,
    Units.ext (extendGL_spec ..).1⟩) _).symm.trans (mul_eq_zero_of_left this _)))))⟩
```

---
type: lemma
title: "Cyclicity of the highest vector for the conjugate Weyl representation"
status: draft
source:
  kind: note
depends_on: [lib_schur_module_irreducible, grh_scalar_of_commute_schur, grh_weyl_norm_sq_weyl_eval_perm_array, grh_weyl_gram_is_symm, grh_compact_dual_haar_measure, grh_is_haar_measure_haar_u, grh_is_probability_measure_haar_u, grh_sum_schur_smul_nabla_basis, grh_schur_eq_of_expansion]
uses_definitions: [grh_gram_form, grh_highest_vector, grh_conj_weyl_rep, grh_weyl_index, grh_haar_u, grh_schur_2, grh_nabla_basis, grh_row_subst, grh_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "highestVector_cyclic"
  module: "Lib.Adelic.CuspForms.WeightParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/WeightParameter.lean"
  lines: "32-36"
  statement_hash: "7dea69fa20cc"
  proof_hash: "8ee4d35d1a1d"
---

## Statement

Let $`\Phi`$ and $`n`$ be finite index sets, let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$, and let $`l\colon\Phi\to(n\to\mathbb Z)`$ satisfy that $`l_w`$ is injective for every $`w\in\Phi`$. Write $`I_{n,\kappa}`$ for the [Weyl index set](../definitions/grh_weyl_index.md), the finite set of families choosing, at each $`w`$, a filling from the chosen standard tableau set with rows indexed by $`n`$, heights $`h<|n|`$, and column multiplicities $`\kappa(w)(h)`$. Put $`V=\mathbb C^{I_{n,\kappa}}`$ and $`K=\prod_{w\in\Phi}\mathrm U(1_n)`$, where $`1_n`$ is the identity matrix indexed by $`n`$.

Let $`v^+_{\kappa,l}\in V`$ be the [highest vector](../definitions/grh_highest_vector.md), the vector of basis minor-product evaluations at the array whose entry in row $`(w,a)`$ and natural-number column $`j`$ is $`1`$ if $`j=\#\{b\in n:l_w(b)>l_w(a)\}`$ and $`0`$ otherwise. Let $`\langle\xi,\eta\rangle_{G_{n,\kappa}}=\xi^*G_{n,\kappa}\eta`$ be the [Gram form on Weyl coordinates](../definitions/grh_gram_form.md), where $`G_{n,\kappa}`$ is the integer Weyl Gram matrix viewed over $`\mathbb C`$.

For any $`e\colon\Phi\to\mathbb Z`$, any complex-linear functional $`f\colon V\to\mathbb C`$, and any $`u\in V`$, write $`\overline\rho_{\kappa,e}`$ for the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) of $`K`$ on $`V`$, obtained by applying the Weyl representation to the entrywise complex conjugate of each group element. If either

```math
\forall x\in K,\quad \langle v^+_{\kappa,l},\overline\rho_{\kappa,e}(x)u\rangle_{G_{n,\kappa}}=0,
```

or

```math
\forall x\in K,\quad f(\overline\rho_{\kappa,e}(x)v^+_{\kappa,l})=0,
```

then $`f(u)=0`$.

## Proof

**Claim (Schur orthogonality in the Weyl model).** Let $`\Phi,n,\kappa`$ be as above, $`e\colon\Phi\to\mathbb Z`$, $`V=\mathbb C^{I_{n,\kappa}}`$, and equip each factor $`\mathrm U(1_n)`$ with its designated volume measure, the [Cayley-chart measure](../definitions/grh_haar_u.md) $`\mu_{1_n}`$ ([Cayley-chart facts for the compact-dual Haar measure](grh_compact_dual_haar_measure.md), part 1). Because $`1_n`$ is a Hermitian involution ($`1_n^*=1_n`$ and $`1_n^2=1_n`$), $`\mu_{1_n}`$ is a left Haar measure on $`\mathrm U(1_n)`$ by [The Cayley-chart measure is a left Haar measure on the unitary group of a Hermitian involution](grh_is_haar_measure_haar_u.md), and $`\mu_{1_n}(\mathrm U(1_n))=1`$ by [The Cayley-chart measure on the compact unitary group has total mass one](grh_is_probability_measure_haar_u.md). Since $`\mathrm U(1_n)=\{g\in\mathrm{GL}_n(\mathbb C):g^*g=1_n\}=\{g\in\mathrm{Mat}_{n\times n}(\mathbb C):g^*g=1_n\}`$ is closed and bounded (each column has Euclidean norm $`1`$) in the finite-dimensional space $`\mathrm{Mat}_{n\times n}(\mathbb C)`$, it is a compact, second-countable topological group, and hence so is the finite product $`K=\prod_{w\in\Phi}\mathrm U(1_n)`$ (a one-point group if $`\Phi=\emptyset`$). Its Borel $`\sigma`$-algebra coincides with the product of the Borel $`\sigma`$-algebras of the factors, so the finite product measure $`dx=\bigotimes_{w\in\Phi}\mu_{1_n}`$ is a left-invariant Borel probability measure on $`K`$ (left-invariance holds on measurable rectangles by left-invariance of each $`\mu_{1_n}`$ and hence on all Borel sets by uniqueness of product measure, and the total mass is $`\prod_{w\in\Phi}1=1`$). Write $`\rho=\overline\rho_{\kappa,e}`$ and $`\gamma(\xi,\eta)=\langle\xi,\eta\rangle_{G_{n,\kappa}}`$. Then for every linear functional $`f`$ on $`V`$ and all $`a,b,c\in V`$,
```math
\int_Kf(\rho(x)c)\,\gamma\bigl(a,\rho(x^{-1})b\bigr)\,dx=|I_{n,\kappa}|^{-1}\,\gamma(a,c)\,f(b).
```

*Proof.* We first show that the entries of the [Schur matrix](../definitions/grh_schur_2.md) $`S_\kappa(A)`$ (for the constant family of row sets $`w\mapsto n`$) are polynomials in the entries of $`A=(A_w)_{w\in\Phi}\in\prod_{w\in\Phi}\mathrm{Mat}_{n\times n}(\mathbb C)`$, and deduce that $`x\mapsto\rho(x)`$ and $`x\mapsto\rho(x^{-1})`$ are continuous on $`K`$. Let $`R=\mathbb C[X_{w,r,s}\mid w\in\Phi,\ r,s\in n]`$ be the polynomial ring over $`\mathbb C`$ in the entries of a generic tuple $`Z=(Z_w)_{w\in\Phi}`$ of $`n\times n`$ matrices with $`(Z_w)_{r,s}=X_{w,r,s}`$. Take the constant row families $`n_w=n'_w=n`$; then $`|n_w|\le|n'_w|`$ and there is no $`h`$ with $`|n_w|< h<|n'_w|`$, and the Schur determinant exponent is $`0`$ at every $`w\in\Phi`$, so the determinant factor is $`D(y)=1`$. Applying [Schur matrix expansion of a basis polynomial after row substitution](grh_sum_schur_smul_nabla_basis.md) over $`R`$ to $`Z`$ gives polynomials $`P_{ij}=S_\kappa^R(Z)_{ij}\in R`$ ($`i,j\in I_{n,\kappa}`$) such that, in $`R[y]`$,

```math
\sum_{j\in I_{n,\kappa}} P_{ij}\,b_j^{R,n,\kappa}(y)=b_i^{R,n,\kappa}(Zy)\qquad\text{for every }i\in I_{n,\kappa},
```

where $`b_j^{R,n,\kappa}`$ is the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md) and $`f\mapsto f(Zy)`$ is [row substitution](../definitions/grh_row_subst.md). For any complex tuple $`A=(A_w)_{w\in\Phi}\in\prod_{w\in\Phi}\mathrm{Mat}_{n\times n}(\mathbb C)`$, let $`\mathrm{ev}_A\colon R\to\mathbb C`$ be the unique $`\mathbb C`$-algebra homomorphism sending $`X_{w,r,s}\mapsto (A_w)_{r,s}`$, and extend it coefficientwise to a ring homomorphism $`\widetilde{\mathrm{ev}}_A\colon R[y]\to\mathbb C[y]`$ fixing each variable $`y_{(w,r),k}`$. Since $`\widetilde{\mathrm{ev}}_A`$ preserves sums, products, and determinants, it maps $`b_j^{R,n,\kappa}(y)`$ to $`b_j^{\mathbb C,n,\kappa}(y)`$. Moreover, the ring homomorphisms $`f\mapsto\widetilde{\mathrm{ev}}_A(f(Zy))`$ and $`f\mapsto(\widetilde{\mathrm{ev}}_A(f))(Ay)`$ from $`R[y]`$ to $`\mathbb C[y]`$ agree on $`R`$ (both act as $`\mathrm{ev}_A`$) and on every variable $`y_{(w,r),k}`$ (both send it to $`\sum_{s\in n}(A_w)_{r,s}\,y_{(w,s),k}`$), so they coincide; hence $`\widetilde{\mathrm{ev}}_A(b_i^{R,n,\kappa}(Zy))=b_i^{\mathbb C,n,\kappa}(Ay)`$. Applying $`\widetilde{\mathrm{ev}}_A`$ to the expansion above therefore yields

```math
\sum_{j\in I_{n,\kappa}} P_{ij}(A)\,b_j^{\mathbb C,n,\kappa}(y)=b_i^{\mathbb C,n,\kappa}(Ay)\qquad\text{for every }i\in I_{n,\kappa}
```

in $`\mathbb C[y]`$, where $`P_{ij}(A)=\mathrm{ev}_A(P_{ij})`$. By [identification of the Schur matrix from row expansions](grh_schur_eq_of_expansion.md) over $`\mathbb C`$ (again at equal ranks $`n_w=n'_w=n`$, where $`D=1`$), the matrix $`(P_{ij}(A))_{i,j\in I_{n,\kappa}}`$ equals $`S_\kappa(A)`$. Thus every entry $`S_\kappa(A)_{ij}=P_{ij}(A)`$ is a polynomial in the entries of $`A`$, so $`A\mapsto S_\kappa(A)`$ is continuous on $`\prod_{w\in\Phi}\mathrm{Mat}_{n\times n}(\mathbb C)`$.

For $`x=(x_w)_{w\in\Phi}\in K`$, by definition of the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) and the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md), the matrix of $`\rho(x)`$ in the standard basis $`(e_i)_{i\in I_{n,\kappa}}`$ of $`V=\mathbb C^{I_{n,\kappa}}`$ is

```math
[\rho(x)]=\left(\prod_{w\in\Phi}\det(\overline{x_w})^{e(w)}\right)S_\kappa(\overline x),
```

where $`\overline x=(\overline{x_w})_{w\in\Phi}`$ is the entrywise complex conjugate. Each coordinate map $`x\mapsto\overline{x_w}`$ is continuous into $`\mathrm{Mat}_{n\times n}(\mathbb C)`$, so $`x\mapsto S_\kappa(\overline x)`$ is continuous on $`K`$. Furthermore, $`x\mapsto\det(\overline{x_w})=\overline{\det(x_w)}`$ is continuous and nowhere vanishing on $`K`$ (since $`x_w\in\mathrm U(1_n)`$ is invertible), and $`z\mapsto z^{e(w)}`$ is continuous on $`\mathbb C^\times`$ for every integer $`e(w)`$. Hence $`x\mapsto[\rho(x)]`$ is continuous on $`K`$. Since inversion $`x_w\mapsto x_w^{-1}=x_w^*`$ is continuous on $`\mathrm U(1_n)`$, $`x\mapsto x^{-1}`$ and $`x\mapsto[\rho(x^{-1})]`$ are also continuous on $`K`$.

Identify $`\mathrm{End}_{\mathbb C}(V)`$ with $`\mathrm{Mat}_{I_{n,\kappa}\times I_{n,\kappa}}(\mathbb C)`$ via the standard basis $`(e_i)_{i\in I_{n,\kappa}}`$, and let $`M\in\mathrm{End}_{\mathbb C}(V)`$ be the complex-linear operator $`v\mapsto\gamma(a,v)c`$ (linear because $`\gamma(a,\cdot)`$ is linear in its second argument). Since $`x\mapsto\rho(x)M\rho(x^{-1})`$ is continuous on the compact group $`K`$ and $`dx`$ is a finite Borel measure, every matrix entry is bounded and Borel measurable, hence $`dx`$-integrable. Put $`B=\int_K\rho(x)M\rho(x^{-1})\,dx`$, defined entrywise. Every $`\mathbb C`$-linear functional $`L\colon\mathrm{End}_{\mathbb C}(V)\to\mathbb C`$ is a finite linear combination of the matrix entries and therefore commutes with the entrywise integral: $`L(B)=\int_K L(\rho(x)M\rho(x^{-1}))\,dx`$. Since $`\rho`$ is a monoid homomorphism on $`K`$, $`\rho(y)\rho(y^{-1})=\rho(1)=1=\rho(y^{-1})\rho(y)`$, so $`\rho(y)^{-1}=\rho(y^{-1})`$ for all $`y\in K`$. For fixed $`y\in K`$, conjugation $`T\mapsto\rho(y)T\rho(y)^{-1}`$ is linear on matrix entries and thus commutes with the entrywise integral; by left-invariance of $`dx`$,

```math
\rho(y)B\rho(y)^{-1}=\int_K\rho(y)\rho(x)M\rho(x^{-1})\rho(y^{-1})\,dx=\int_K\rho(yx)M\rho\bigl((yx)^{-1}\bigr)\,dx=\int_K\rho(x)M\rho(x^{-1})\,dx=B.
```

Now let $`g=(g_w)_{w\in\Phi}`$ be any tuple of matrices $`g_w\in\mathrm{Mat}_{n\times n}(\mathbb C)`$ with $`g_w^*g_w=1_n`$ for every $`w\in\Phi`$. Taking entrywise complex conjugates gives $`(\overline{g_w})^*\overline{g_w}=\overline{g_w^*g_w}=1_n`$, so each $`\overline{g_w}`$ lies in $`\mathrm U(1_n)`$ and $`y=\overline g\in K`$. Since $`\overline y=g`$, the matrix of $`\rho(y)`$ is $`\bigl(\prod_{w\in\Phi}\det(g_w)^{e(w)}\bigr)S_\kappa(g)`$ with a nonzero scalar factor (each $`\det(g_w)\ne 0`$). From $`\rho(y)B=B\rho(y)`$ we cancel this nonzero scalar to deduce that $`B`$ commutes with $`S_\kappa(g)`$. By [Schur's lemma for tuples of unitary matrices](grh_scalar_of_commute_schur.md), which is the irreducibility of the Schur modules of [Schur modules are irreducible](../library/fulton_harris_representation_theory/assets/lib_schur_module_irreducible.md) written in the tableau basis, $`B=z\cdot1`$ for some $`z\in\mathbb C`$. In the standard basis $`(e_i)_{i\in I_{n,\kappa}}`$, the $`(j,j)`$-entry of $`M`$ is $`c_j\,\gamma(a,e_j)`$, so linearity of $`\gamma(a,\cdot)`$ gives $`\mathrm{tr}(M)=\sum_{j\in I_{n,\kappa}}c_j\,\gamma(a,e_j)=\gamma\bigl(a,\sum_{j\in I_{n,\kappa}}c_j e_j\bigr)=\gamma(a,c)`$. For every $`x\in K`$, cyclicity of the trace and $`\rho(x^{-1})=\rho(x)^{-1}`$ yield $`\mathrm{tr}(\rho(x)M\rho(x^{-1}))=\mathrm{tr}(M)=\gamma(a,c)`$. Applying the linear functional $`\mathrm{tr}`$ to $`B=z\cdot 1`$ and using that $`dx`$ has mass $`1`$ gives

```math
z\,|I_{n,\kappa}|=\mathrm{tr}(B)=\int_K\mathrm{tr}\bigl(\rho(x)M\rho(x^{-1})\bigr)\,dx=\int_K\gamma(a,c)\,dx=\gamma(a,c).
```

Here $`I_{n,\kappa}`$ is nonempty: choosing any bijection $`n\to\{0,\dots,|n|-1\}`$ at each $`w\in\Phi`$ (the empty bijection if $`n=\emptyset`$) yields by [Weyl evaluation at a permutation array](grh_weyl_norm_sq_weyl_eval_perm_array.md) a vector $`v\in V`$ with $`\mathrm{Re}\gamma(v,v)=1\ne0`$, which is impossible if $`I_{n,\kappa}=\emptyset`$ (where the empty sum gives $`\gamma(v,v)=0`$); hence $`|I_{n,\kappa}|>0`$ and $`z=|I_{n,\kappa}|^{-1}\gamma(a,c)`$. Finally, applying the linear functional $`T\mapsto f(Tb)`$ to $`B=z\cdot 1`$ gives

```math
z\,f(b)=f(Bb)=\int_Kf\bigl(\rho(x)M\rho(x^{-1})b\bigr)\,dx=\int_Kf(\rho(x)c)\,\gamma\bigl(a,\rho(x^{-1})b\bigr)\,dx,
```

using $`M(\rho(x^{-1})b)=\gamma(a,\rho(x^{-1})b)\,c`$ and $`\mathbb C`$-linearity of $`\rho(x)`$ and $`f`$. Substituting $`z=|I_{n,\kappa}|^{-1}\gamma(a,c)`$ proves the Claim.

**The highest vector has Gram norm $`1`$.** Write $`v^+=v^+_{\kappa,l}`$. For each $`w\in\Phi`$, define $`p_w(a)=\#\{b\in n:l_w(b)>l_w(a)\}`$ for $`a\in n`$. Since $`a`$ itself is excluded, $`p_w(a)<|n|`$, so $`p_w`$ maps $`n`$ into $`\{0,\dots,|n|-1\}`$ (empty if $`n=\emptyset`$). For distinct $`a_1,a_2\in n`$, injectivity of $`l_w`$ gives $`l_w(a_1)\ne l_w(a_2)`$; if say $`l_w(a_1)< l_w(a_2)`$, then $`\{b\in n:l_w(b)>l_w(a_2)\}`$ is a proper subset of $`\{b\in n:l_w(b)>l_w(a_1)\}`$ (missing $`a_2`$), so $`p_w(a_2)< p_w(a_1)`$. Thus $`p_w`$ is an injective map between finite sets of the same cardinality $`|n|`$, hence a bijection. By definition, $`v^+`$ is the evaluation vector at the indicator array of $`(p_w)_{w\in\Phi}`$, so [Weyl evaluation at a permutation array](grh_weyl_norm_sq_weyl_eval_perm_array.md) gives $`\mathrm{Re}\gamma(v^+,v^+)=1`$. Moreover, $`G_{n,\kappa}`$ is a real (integer) symmetric matrix by [symmetry of the Weyl Gram matrix](grh_weyl_gram_is_symm.md), hence Hermitian ($`G_{n,\kappa}^*=G_{n,\kappa}`$), so $`\overline{\gamma(v^+,v^+)}=((v^+)^*G_{n,\kappa}v^+)^*=(v^+)^*G_{n,\kappa}^*v^+=\gamma(v^+,v^+)`$ and thus $`\gamma(v^+,v^+)\in\mathbb R`$. Hence $`\gamma(v^+,v^+)=1`$.

**Conclusion.** Apply the Claim with $`a=c=v^+_{\kappa,l}`$ and $`b=u`$, using $`\gamma(v^+_{\kappa,l},v^+_{\kappa,l})=1`$:

```math
\int_Kf\bigl(\overline\rho_{\kappa,e}(x)v^+_{\kappa,l}\bigr)\,\bigl\langle v^+_{\kappa,l},\overline\rho_{\kappa,e}(x^{-1})u\bigr\rangle_{G_{n,\kappa}}\,dx=|I_{n,\kappa}|^{-1}f(u).
```

Under either hypothesis one of the two factors of the integrand vanishes for every $`x\in K`$ (for the first hypothesis, apply it at $`x^{-1}\in K`$). So the left side is $`0`$, giving $`|I_{n,\kappa}|^{-1}f(u)=0`$; since $`|I_{n,\kappa}|>0`$, it follows that $`f(u)=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/WeightParameter.lean#L32-L36)

```lean
/-- Irreducibility: let each l_w be injective, v = `highestVector` κ l, and x range over the product
of compact unitary groups. If ⟨v, xu⟩ = 0 for all x, or the linear form f kills all xv, then
f(u) = 0. -/
lemma highestVector_cyclic (h : ∀ w, (l w).Injective) e (f : _ →ₗ[ℂ] ℂ) u : (∀ x,
  gramForm (highestVector κ l) (conjWeylRep κ e (s := 1) x u) = 0) ∨ (∀ x,
  f (conjWeylRep κ e (s := 1) x (highestVector κ l)) = 0) → f u = 0 := by
  rintro ⟨⟩ <;> simpa [*, gramForm_highestVector_self, -Fintype.card_pi] using
    schur_orthogonality e f (highestVector κ l) u (highestVector κ l)
```

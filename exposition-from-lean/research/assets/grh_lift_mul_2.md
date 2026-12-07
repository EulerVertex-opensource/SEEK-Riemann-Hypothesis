---
type: lemma
title: "Common character lifts are multiplicative for the Hall product"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_root_choice_gl, grh_induce, grh_restrict_subgroup, grh_class_inner_eval_gl_prod]
uses_definitions: [grh_lift_2, grh_descends_on_coset, grh_conj_count, grh_class_inner]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.mul"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "302-319"
  statement_hash: "dfb76537110a"
  proof_hash: "69ab4a26102b"
---

## Statement

Let $`k`$ and $`k'`$ be finite fields with a specified $`k`$-algebra structure on $`k'`$. Let $`Z`$ be a commutative semiring with a specified $`Z`$-algebra structure on $`\mathbb C`$. For a field $`D`$, let $`\mathrm{Hall}(D)`$ be the space of complex-valued functions on similarity classes of endomorphisms of finite-dimensional $`D`$-vector spaces, including dimension zero. Write $`[u]`$ for the class of an endomorphism $`u`$ of $`V`$. For finite $`D`$, the Hall product is

```math
(AB)([u])=\sum_{\substack{W\le V\\u(W)\subseteq W}} A([u|_W])\,B([u_{V/W}]),
```

where $`u_{V/W}`$ is the induced endomorphism on $`V/W`$.

Put $`\Gamma=\mathrm{Gal}(k'/k)`$ and, for any finite index set $`I`$, put $`E_I=\mathrm{GL}_I(k')\rtimes\Gamma`$, with $`\Gamma`$ acting entrywise. Write $`\pi_I`$ for projection onto $`\Gamma`$. For $`D=k`$ or $`D=k'`$, let $`j_{D,I}\colon\mathrm{GL}_I(D)\to E_I`$ be the inclusion by the specified field map followed by the inclusion into the first factor, using the identity field map for $`D=k'`$. A function $`\Phi\colon E_I\to\mathbb C`$ descends to $`A\in\mathrm{Hall}(D)`$ if for every $`\sigma\in\Gamma`$ whose fixed points in $`k'`$ are exactly the image of $`D`$, every $`s\in E_I`$, and every $`\gamma\in\mathrm{GL}_I(D)`$, the conditions $`\pi_I(s)=\sigma`$ and $`s^{\mathrm{ord}(\sigma)}=j_{D,I}(\gamma)`$ imply $`\Phi(s)=A([\gamma])`$.

For $`A\in\mathrm{Hall}(k)`$ and $`A'\in\mathrm{Hall}(k')`$, say that $`A`$ [lifts](../definitions/grh_lift_2.md) to $`A'`$ over $`Z`$ if for every natural number $`m`$ there exists a single function on $`E_{\{0,\ldots,m-1\}}`$ in the $`Z`$-span of the characters of finite-dimensional complex representations that descends both to $`A`$ and to $`A'`$. For $`m=0`$ the index set is empty and the general linear group on it is trivial.

For all $`F,G\in\mathrm{Hall}(k)`$ and $`F',G'\in\mathrm{Hall}(k')`$, if $`F`$ lifts to $`F'`$ over $`Z`$ and $`G`$ lifts to $`G'`$ over $`Z`$, then $`FG`$ lifts to $`F'G'`$ over $`Z`$.

## Proof

First, we transfer common lifts from standard index sets to arbitrary finite index sets. Suppose $`A\in\mathrm{Hall}(k)`$ lifts to $`A'\in\mathrm{Hall}(k')`$ over $`Z`$, and let $`J`$ be any finite index set with cardinality $`r=|J|`$ (including $`J=\varnothing`$, where $`r=0`$). Choose a bijection $`\alpha\colon J\to\{0,\ldots,r-1\}`$. For $`D\in\{k,k'\}`$, relabelling rows and columns along $`\alpha`$ yields a group isomorphism $`R_{\alpha,D}\colon\mathrm{GL}_J(D)\xrightarrow{\sim}\mathrm{GL}_{\{0,\ldots,r-1\}}(D)`$ defined by $`(R_{\alpha,D}(u))_{\alpha(p),\alpha(q)}=u_{p,q}`$ for $`p,q\in J`$; when $`J=\varnothing`$, both general linear groups are trivial and $`R_{\alpha,D}`$ is the unique isomorphism. Since $`\Gamma`$ acts entrywise on matrices, $`R_{\alpha,k'}`$ commutes with the $`\Gamma`$-action, so

```math
\widetilde{R}_\alpha\colon E_J\longrightarrow E_{\{0,\ldots,r-1\}},\qquad (u,\tau)\longmapsto (R_{\alpha,k'}(u),\tau),
```

is a group isomorphism satisfying $`\pi_{\{0,\ldots,r-1\}}\circ\widetilde{R}_\alpha=\pi_J`$. Because relabelling acts only on matrix indices, it commutes with entrywise application of the field map $`D\to k'`$, giving $`\widetilde{R}_\alpha\circ j_{D,J}=j_{D,\{0,\ldots,r-1\}}\circ R_{\alpha,D}`$ for $`D\in\{k,k'\}`$. Moreover, for every $`\gamma\in\mathrm{GL}_J(D)`$, the matrix $`R_{\alpha,D}(\gamma)`$ represents the endomorphism $`\gamma`$ of $`D^J`$ transported along the coordinate-relabelling vector-space isomorphism $`D^J\xrightarrow{\sim}D^{\{0,\ldots,r-1\}}`$ sending $`(v_p)_{p\in J}`$ to $`(v_{\alpha^{-1}(x)})_{x\in\{0,\ldots,r-1\}}`$, so $`[R_{\alpha,D}(\gamma)]=[\gamma]`$ (when $`J=\varnothing`$, both are the unique zero-dimensional similarity class). By the lift hypothesis in size $`r`$, choose a function $`\Phi_0`$ on $`E_{\{0,\ldots,r-1\}}`$ in the $`Z`$-span of characters that descends to both $`A`$ and $`A'`$, and put $`\Phi=\Phi_0\circ\widetilde{R}_\alpha`$ on $`E_J`$. Precomposition with a group homomorphism pulls back the character of any finite-dimensional complex representation to the character of the pulled-back representation, so by $`Z`$-linearity $`\Phi`$ lies in the $`Z`$-span of characters of $`E_J`$. For $`D=k`$ with $`X=A`$, or $`D=k'`$ with $`X=A'`$, if $`\sigma\in\Gamma`$ has fixed field equal to the image of $`D`$ and $`s\in E_J`$, $`\gamma\in\mathrm{GL}_J(D)`$ satisfy $`\pi_J(s)=\sigma`$ and $`s^{\mathrm{ord}(\sigma)}=j_{D,J}(\gamma)`$, then $`\pi_{\{0,\ldots,r-1\}}(\widetilde{R}_\alpha(s))=\sigma`$ and

```math
\widetilde{R}_\alpha(s)^{\mathrm{ord}(\sigma)}
=\widetilde{R}_\alpha(s^{\mathrm{ord}(\sigma)})
=\widetilde{R}_\alpha(j_{D,J}(\gamma))
=j_{D,\{0,\ldots,r-1\}}(R_{\alpha,D}(\gamma)),
```

so descent of $`\Phi_0`$ to $`X`$ yields $`\Phi(s)=\Phi_0(\widetilde{R}_\alpha(s))=X([R_{\alpha,D}(\gamma)])=X([\gamma])`$. Thus $`\Phi`$ lies in the $`Z`$-span of characters of $`E_J`$ and descends to both $`A`$ and $`A'`$.

Now fix $`m\in\mathbb N`$ and set $`I=\{0,\ldots,m-1\}`$. For each $`0\le a\le m`$, give $`I`$ the Boolean level function $`b_a`$ that takes value $`1`$ on $`I_{a,1}=\{i\in I:i< a\}`$ and value $`0`$ on $`I_{a,0}=\{i\in I:i\ge a\}`$, with $`0<1`$. These sets have sizes $`a`$ and $`m-a`$. Applying the transport construction above to $`(F,F')`$ on $`I_{a,1}`$ and to $`(G,G')`$ on $`I_{a,0}`$, choose a function $`\Phi_{a,1}`$ on $`E_{I_{a,1}}`$ in the $`Z`$-span of characters descending to both $`F`$ and $`F'`$, and a function $`\Phi_{a,0}`$ on $`E_{I_{a,0}}`$ in the $`Z`$-span of characters descending to both $`G`$ and $`G'`$. This applies for every $`0\le a\le m`$, including when $`I_{a,1}`$ or $`I_{a,0}`$ is empty.

For $`D=k,k'`$, let $`P_{D,a}`$ denote the block upper triangular subgroup $`P_{b_a}`$ of $`\mathrm{GL}_I(D)`$ for the levels $`b_a`$, consisting of matrices whose $`(p,q)`$-entry vanishes whenever $`b_a(p)>b_a(q)`$. The diagonal block maps $`d_{D,a,i}\colon P_{D,a}\to\mathrm{GL}_{I_{a,i}}(D)`$ for $`i\in\{0,1\}`$ are the diagonal block homomorphisms $`\eta\mapsto\eta_{ii}`$. The action of $`\Gamma`$ preserves $`P_{k',a}`$ because it preserves the entries required to be zero. Thus $`H_a=P_{k',a}\rtimes\Gamma`$ is a subgroup of $`E_I`$. Write $`\iota_a\colon H_a\hookrightarrow E_I`$ for its inclusion. Taking a diagonal block commutes with the entrywise action, so

```math
q_{a,i}\colon H_a\longrightarrow E_{I_{a,i}},\qquad (u,\tau)\longmapsto(d_{k',a,i}(u),\tau)
```

is a group homomorphism. Set $`h_a=\prod_{i\in\{0,1\}}(\Phi_{a,i}\circ q_{a,i})`$, with pointwise multiplication. Precomposing a character with the homomorphism $`q_{a,i}`$ yields the character of the pulled-back representation, so by $`Z`$-linearity each factor $`\Phi_{a,i}\circ q_{a,i}`$ lies in the $`Z`$-span of characters of $`H_a`$. Because the pointwise product of two characters is the character of the tensor product representation, the $`Z`$-span of characters of $`H_a`$ is closed under pointwise multiplication; hence $`h_a`$ lies in this $`Z`$-span and is a class function on $`H_a`$, as every character is conjugation-invariant.

For $`s,t\in E_I`$, let $`C(s,t)=\#\{k\in\ker\pi_I:ktk^{-1}=s\}`$ be the [number of conjugators in the kernel](../definitions/grh_conj_count.md), viewed in $`\mathbb C`$, and define $`\Psi_a`$ by the kernel-conjugation average of [induction preserves descent on a coset](grh_induce.md) along the subgroup inclusion $`\iota_a`$:

```math
\Psi_a(s)=[H_a:\ker(\pi_I\circ\iota_a)]\,\langle C(s,\iota_a(\cdot)),h_a\rangle_{H_a},\qquad
\Psi=\sum_{a=0}^{m}\Psi_a,
```

where $`\langle\cdot,\cdot\rangle_{H_a}`$ is the [averaged conjugate pairing](../definitions/grh_class_inner.md) on $`H_a`$. All groups $`E_I`$, $`H_a`$, and $`\Gamma`$ are finite. For each $`\tau\in\Gamma`$, the lift $`t_\tau=(1,\tau)`$ lies in $`H_a`$ and satisfies $`(\pi_I\circ\iota_a)(t_\tau)=\tau`$, so $`\pi_I\circ\iota_a\colon H_a\to\Gamma`$ is surjective and the first isomorphism theorem gives $`[H_a:\ker(\pi_I\circ\iota_a)]=|\Gamma|`$. Since $`C(s,t)`$ is a nonnegative integer viewed in $`\mathbb C`$, it is real, and expanding the pairing yields

```math
\Psi_a(s)
=\frac{|\Gamma|}{|H_a|}\sum_{t\in H_a} C(s,t)\,h_a(t)
=\frac{|\Gamma|}{|H_a|}\sum_{\substack{k\in\ker\pi_I,\; t\in H_a\\ ktk^{-1}=s}} h_a(t).
```

Compare this with the ordinary induced class function of $`h_a`$ from the subgroup $`H_a\le E_I`$,

```math
(\mathrm{Ind}_{H_a}^{E_I}h_a)(s)
=\frac{1}{|H_a|}\sum_{\substack{x\in E_I\\ x^{-1}sx\in H_a}} h_a(x^{-1}sx)
=\frac{1}{|H_a|}\sum_{\substack{x\in E_I,\; t\in H_a\\ xtx^{-1}=s}} h_a(t),
```

where the second equality holds because $`xtx^{-1}=s`$ uniquely determines $`t=x^{-1}sx`$ for each $`x\in E_I`$. Every $`x\in E_I`$ decomposes uniquely as $`x=kt_\tau`$ with $`\tau\in\Gamma`$ and $`k\in\ker\pi_I`$, namely $`\tau=\pi_I(x)`$ and $`k=xt_\tau^{-1}`$. Rewriting the sum over $`x\in E_I`$ accordingly gives

```math
(\mathrm{Ind}_{H_a}^{E_I}h_a)(s)
=\frac{1}{|H_a|}\sum_{\tau\in\Gamma}\sum_{\substack{k\in\ker\pi_I,\; t\in H_a\\ k(t_\tau t t_\tau^{-1})k^{-1}=s}} h_a(t).
```

For each $`\tau\in\Gamma`$, since $`t_\tau\in H_a`$, conjugation $`t\mapsto t'=t_\tau t t_\tau^{-1}`$ is a bijection of $`H_a`$ onto itself, and class invariance of $`h_a`$ on $`H_a`$ gives $`h_a(t)=h_a(t_\tau^{-1}t't_\tau)=h_a(t')`$. Every $`\tau\in\Gamma`$ therefore contributes the same inner sum $`\sum_{k\in\ker\pi_I,\; t'\in H_a,\; kt'k^{-1}=s} h_a(t')`$, and adding these $`|\Gamma|`$ identical contributions yields

```math
(\mathrm{Ind}_{H_a}^{E_I}h_a)(s)
=\frac{|\Gamma|}{|H_a|}\sum_{\substack{k\in\ker\pi_I,\; t'\in H_a\\ kt'k^{-1}=s}} h_a(t')
=\Psi_a(s).
```

Thus $`\Psi_a=\mathrm{Ind}_{H_a}^{E_I}h_a`$. Ordinary induction sends the character of any finite-dimensional complex representation of $`H_a`$ to the character of the induced finite-dimensional complex representation of $`E_I`$, and by the formula above it is $`\mathbb C`$-linear, hence $`Z`$-linear via the $`Z`$-algebra structure on $`\mathbb C`$. Since $`h_a`$ lies in the $`Z`$-span of characters of $`H_a`$, each $`\Psi_a`$ lies in the $`Z`$-span of characters of $`E_I`$, and closure under addition gives the same membership for $`\Psi`$.

To verify descent, take either $`D=k`$ with $`(A,B)=(F,G)`$ or $`D=k'`$ with $`(A,B)=(F',G')`$. Fix $`\sigma\in\Gamma`$ for which the image of $`D`$ is the fixed field. For each $`a`$, apply the [subalgebra-preserving root choices in the Galois semidirect product](grh_exists_is_root_choice_gl.md) with index set $`I`$ and fixed field $`D`$. It gives a root choice $`r`$ for $`(\pi_I,\sigma,j_{D,I})`$ whose matrix component lies in every $`k'`$-subalgebra of $`I`$-indexed matrices containing the image of the input matrix. The block upper triangular matrices for $`b_a`$ form such a subalgebra. They contain the identity and are closed under scalar multiplication and addition. In a matrix product, a potentially nonzero term in entry $`(p,q)`$ requires an intermediate index $`v`$ with $`b_a(p)\le b_a(v)\le b_a(q)`$, so the prescribed zeros are also preserved by multiplication. Hence $`r(\eta)\in H_a`$ for every $`\eta\in P_{D,a}`$. Extension of scalars to $`k'`$ preserves and reflects the prescribed zeros, because the field map is injective. Thus $`j_{D,I}^{-1}(H_a)=P_{D,a}`$. By the [restriction of a root choice to subgroups](grh_restrict_subgroup.md), the restriction of $`r`$ gives a root choice for $`(\pi_I\circ\iota_a,\sigma,j_{D,a})`$, where $`j_{D,a}\colon P_{D,a}\to H_a`$ is the restriction of $`j_{D,I}`$. In particular, if $`\rho_0\colon P_{D,a}\hookrightarrow\mathrm{GL}_I(D)`$ is inclusion, then $`\iota_a\circ j_{D,a}=j_{D,I}\circ\rho_0`$.

Write $`A_1=A`$ and $`A_0=B`$. On $`P_{D,a}`$ define

```math
f_a(\eta)=\prod_{i\in\{0,1\}} A_i([d_{D,a,i}(\eta)]).
```

Suppose $`t\in H_a`$ has projection $`\sigma`$ and $`t^{\mathrm{ord}(\sigma)}=j_{D,a}(\eta)`$. Each $`q_{a,i}(t)`$ has projection $`\sigma`$. Since taking a diagonal block commutes with extension of scalars and $`q_{a,i}`$ is a homomorphism, its $`\mathrm{ord}(\sigma)`$-th power is $`j_{D,I_{a,i}}(d_{D,a,i}(\eta))`$. Applying the chosen descent identity for $`\Phi_{a,i}`$ and multiplying the two identities gives $`h_a(t)=f_a(\eta)`$. That is, $`h_a`$ [descends](../definitions/grh_descends_on_coset.md) to $`f_a`$ on the coset $`(\pi_I\circ\iota_a)^{-1}(\sigma)`$ of $`H_a`$.

For $`X\in\mathrm{Hall}(D)`$ write $`[X]_r`$ for its dimension-$`r`$ part, its restriction to classes of dimension $`r`$, extended by zero on all other classes. Define $`K_a=[A]_a[B]_{m-a}`$ using the Hall product. Its evaluation $`K_a(\gamma)=K_a([\gamma])`$ on $`\mathrm{GL}_I(D)`$ is a class function by conjugation invariance of evaluation. Apply [Frobenius reciprocity for Hall products and parabolic block averages](grh_class_inner_eval_gl_prod.md) with levels $`b_a`$, the full two-element set of levels, and the Hall functions $`A_0,A_1`$. Since the two ranks are $`m-a`$ and $`a`$, commutativity of the Hall product identifies the product in that lemma with $`K_a`$. For every class function $`Y`$ on $`\mathrm{GL}_I(D)`$ it gives

```math
\langle K_a,Y\rangle_{\mathrm{GL}_I(D)}
=\langle f_a,Y\circ\rho_0\rangle_{P_{D,a}},
```

where each inner product is the normalized sum with conjugation on its first argument. The full two-element set of levels also satisfies the lemma's hypothesis when one or both blocks are empty. The ambient and restricted root choices, the compatibility of the inclusions, the descent identity for $`h_a`$, and this inner product identity are the hypotheses of [induction preserves descent on a coset](grh_induce.md). It follows that whenever $`s\in E_I`$ and $`\gamma\in\mathrm{GL}_I(D)`$ satisfy $`\pi_I(s)=\sigma`$ and $`s^{\mathrm{ord}(\sigma)}=j_{D,I}(\gamma)`$, one has $`\Psi_a(s)=K_a([\gamma])`$.

For such an $`s`$ and $`\gamma`$, sum over $`a`$. By the Hall product as a sum over invariant subspaces, the evaluation $`K_a([\gamma])`$ is the stable-subspace sum with the two rank cutoffs in its factors. For each $`\gamma`$-stable subspace $`W`$ of $`D^I`$, the dimension of a similarity class identifies the dimensions of the two classes with $`\dim_D W`$ and $`m-\dim_D W`$. The term for $`W`$ therefore occurs with its full value $`A([\gamma|_W])B([\gamma_{D^I/W}])`$ in the summand $`a=\dim_D W`$ and vanishes for all other $`a`$. The dimensions range from $`0`$ to $`m`$, so adding the sums gives

```math
\Psi(s)=\sum_{a=0}^{m} K_a([\gamma])=(AB)([\gamma]).
```

This verifies descent for every qualifying $`\sigma,s,\gamma`$ over each of the two fields. The same $`\Psi`$ thus witnesses the common lift of $`FG`$ and $`F'G'`$ in dimension $`m`$. Since $`m`$ was arbitrary, the asserted lift holds.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L302-L319)

```lean
/-- Lifting is multiplicative: if F lifts to F' and G lifts to G' with coefficients in Z
(`Lift`), then the parabolic-induction product F * G lifts to F' * G'. -/
lemma Lift.mul [Finite k]
    (h : Lift Z F F') (h' : Lift Z G G') : Lift Z (F * G) (F' * G') := fun m ↦ by
  choose Φ v e f using fun i n (_ : Fintype n) ↦
    (i.rec h' h : Lift Z (cond i F G) (cond i F' G')).exists_descendsTo n
  refine ⟨∑ a ≤ m, induceClassFn rightHom (Subgroup.subtype ⟨⟨⟨left ⁻¹' (parabolic (decide <| ·.1 <
  a)).carrier, @fun x ↦ (·.mul <| ·.map x.2)⟩, by simp⟩, @fun x ↦ .map x.2⁻¹ ∘ (parabolic _).2⟩)
  (∏ i, _ ∘ MonoidHom.mk' (fun ⟨s, h⟩ ↦ ⟨blockHom _ i ⟨_, h⟩, s.2⟩) fun x y ↦ congrArg₂ _ ((blockHom
  ..).2 ⟨_, _⟩ ⟨_, y.2.map x.1.2⟩) rfl), sum_mem fun a _ ↦
    induceClassFn_mem_virtualChars (⟨⟨inr ·, (parabolic _).1.2⟩,
  rfl⟩) (prod_mem fun i _ ↦ comp_mem_virtualChars (v i _ _) _), ?_, ?_⟩ <;> intro σ s t γ p w <;>
  rw [Finset.sum_apply, funext fun a ↦ have ⟨_, R, B⟩ := exists_isRootChoice_GL s
    DescendsOnCoset.induce R (isClassFunction_of_mem_virtualChars (prod_mem fun i _ ↦
      comp_mem_virtualChars (v i _ _) _)) _ (by tauto) (R.restrict_subgroup _ (by
  ext; simp [parabolic, BlockTriangular]) (B (blockTriangularSubalgebra ..) · ∘ .map _))
      (fun _ _ p w ↦ by simp_rw [Finset.prod_apply]; congr!; apply_rules; rw [← map_pow, w]; rfl)
      evalGL_conj (classInner_evalGL_prod
  _ _ (by grind)) t γ p w] <;> simp +contextual [mul_simClassOf, -not_lt, -mul_ite, -Nat.not_lt,
    sum_comm, card_fin_lt_of_le ∘ mem_Iic.1, finrank_quotient, (finrank_le _).trans]
```

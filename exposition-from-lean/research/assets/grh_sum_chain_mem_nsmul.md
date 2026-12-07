---
type: lemma
title: "Jointly invariant sums of theta-lift chains at free levels"
status: draft
source:
  kind: note
depends_on: [grh_exists_linear_chain_eq_pure, grh_chain_equivariant, lib_finite_class_number, grh_kernel_omega_omega, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_is_jointly_invariant, grh_tensor_chain_pure, grh_chain_2, grh_tensor_chain, grh_weyl_index, grh_kernel_2, grh_kernel_lift, grh_class_integral, grh_std_classes]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsJointlyInvariant.sum_chain_mem_nsmul"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "307-323"
  statement_hash: "8e66fecc2ff1"
  proof_hash: "e37eae1c630e"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`M`$ be an abelian group equipped with a $`\mathbb Q`$-module structure and a $`\mathbb C`$-module structure. For each $`j\in\mathbb N`$, let $`n_j`$ be a finite index set and $`S_j`$ a complex vector space. Let $`V_E^\infty`$ denote the infinite places of $`E`$, and fix $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e_j:V_E^\infty\to\mathbb Z`$ for each $`j`$.

Write $`G_j=G_f(E,n_j)`$ for the standard finite adelic unitary group, $`\Gamma_j`$ for the image of its rational unitary group, and $`W_j=\mathbb C^{I_{n_j,\kappa}}`$ for the space of all complex coordinate functions on the [Weyl index set](../definitions/grh_weyl_index.md) $`I_{n_j,\kappa}`$. For every $`j`$, take a subgroup $`K_j\le G_j`$ and an [abstract theta kernel](../definitions/grh_kernel_2.md) $`k_j`$ from stage $`j`$ to stage $`j+1`$, with weights $`(\kappa,e_j)`$ and $`(\kappa,e_{j+1})`$, source subgroup $`K_j`$, and datum space $`S_j`$. Denote its representation by $`\omega_j`$ and its jet map by $`J_j=\mathcal J_{k_j}:S_j\to\mathrm{Hom}_{\mathbb C}(W_j,W_{j+1})`$. Assume every $`K_j`$ is a level, meaning it is open and contained in the stabilizer of the standard integral lattice. For $`g\in G_j`$ and $`u\in G_{j+1}`$, write $`Q_j(g,u;z)v=J_j(\omega_j(g,u)z)v`$ for $`z\in S_j`$ and $`v\in W_j`$.

Let $`\varphi`$ be an algebraic form at stage $`0`$ of weight $`(\kappa,e_0)`$. For a family $`f=(f_j)_{j\in\mathbb N}`$ with $`f_j\in S_j`$, let $`C_r(f)`$ be the form obtained by applying the first $`r`$ kernel lifts with data $`f_0,\ldots,f_{r-1}`$ to $`\varphi`$, so that $`C_0(f)=\varphi`$. Define $`T_0=\mathbb C`$ and $`T_{r+1}=S_r\otimes_{\mathbb C}T_r`$. Write $`t_r(f)\in T_r`$ for the pure tensor given by $`t_0(f)=1`$ and $`t_{r+1}(f)=f_r\otimes t_r(f)`$.

Let $`X`$ be a set, $`m\in\mathbb N`$, $`s\subseteq X`$ a finite subset, $`L_x:W_m\to M`$ a complex-linear map for each $`x\in X`$, and $`\Phi_x=(\Phi_{x,j})_{j\in\mathbb N}`$ a family with $`\Phi_{x,j}\in S_j`$ for each $`x\in X`$. Assume joint invariance in the following sense. For every tuple $`a=(a_j)_{j\in\mathbb N}`$ with $`a_j\in K_j`$ and $`a_j=1`$ for all $`j\ge m`$, and every complex-linear map $`\beta:T_m\to W_m`$, one has
```math
\sum_{x\in s}L_x\bigl(\beta(t_m(a\cdot\Phi_x))\bigr)
=\sum_{x\in s}L_x\bigl(\beta(t_m(\Phi_x))\bigr),
\qquad (a\cdot\Phi_x)_j=\omega_j(a_j,a_{j+1})\Phi_{x,j}.
```
Assume that $`\Gamma_j\cap gK_jg^{-1}=\{1\}`$ for every $`j< m`$ and every $`g\in G_j`$, and that $`\varphi`$ is fixed by right translation by $`K_0`$.

Let $`P`$ be a family of predicates with $`P_j(g,v)`$ defined for $`g\in G_j`$ and $`v\in W_j`$. Suppose that for every $`x\in s`$, every $`j< m`$, and all $`g\in G_j`$, $`u\in G_{j+1}`$, and $`v\in W_j`$,
```math
P_j(g,v)\ \Longrightarrow\ P_{j+1}\bigl(u,Q_j(g,u;\Phi_{x,j})v\bigr).
```
Suppose also that $`P_0(g,\varphi(g))`$ holds for every $`g\in G_0`$. Let $`h\in G_m`$ and $`A\subseteq M`$. Assume that for every complex-linear map $`\beta:T_m\to W_m`$, on setting $`v_x=\beta(t_m(\Phi_x))`$, the condition $`P_m(h,v_x)`$ for all $`x\in s`$ implies $`\sum_{x\in s}L_x(v_x)\in A`$. Then
```math
\sum_{x\in s}L_x\bigl(C_m(\Phi_x)(h)\bigr)
\in \left(\prod_{j=0}^{m-1}\#(\Gamma_j\backslash G_j/K_j)\right)\cdot A.
```
Here $`d\cdot A`$ is the set of sums of $`d`$ elements of $`A`$, with $`0\cdot A=\{0\}`$. The double-coset sets are finite for these levels, and the empty product is $`1`$.

## Proof

By the [factorization of a chain of theta lifts through a pure tensor](grh_exists_linear_chain_eq_pure.md), for every $`r\in\mathbb N`$ and $`g\in G_r`$ there is a complex-linear map $`B_r(g):T_r\to W_r`$ such that for every datum family $`f`$,
```math
B_r(g)t_r(f)=C_r(f)(g).
```
Write $`c_r=\#(\Gamma_r\backslash G_r/K_r)`$ and $`d_r=\prod_{i=0}^{r-1}c_i`$. Finiteness follows from [the finiteness of the double coset space of a level](../library/borel_finiteness_properties/assets/lib_finite_class_number.md), applied to the standard definite space at each stage. We induct on the length, allowing the terminal maps, evaluation point, and set in the conclusion to vary. At length zero, $`B_0(h)t_0(\Phi_x)=\varphi(h)`$ for each $`x`$. The initial predicate hypothesis and the terminal assumption applied to $`B_0(h)`$ give membership in $`A=1\cdot A`$.

Suppose the length is $`m=j+1`$. For fixed $`g\in G_j`$ and a complex-linear map $`\beta:T_j\to W_j`$, define the complex-linear map $`D_g(\beta):T_{j+1}\to W_{j+1}`$ by
```math
D_g(\beta)(z\otimes t)=Q_j(g,h;z)\beta(t).
```
The right-hand side is complex-bilinear in $`z`$ and $`t`$, so this map exists by the tensor-product universal property. Define functions on $`G_j`$ by
```math
f_x(g)=Q_j(g,h;\Phi_{x,j})C_j(\Phi_x)(g),\qquad F(g)=\sum_{x\in s}L_x(f_x(g)).
```
Each $`C_j(\Phi_x)`$ is an algebraic form since each constituent kernel lift takes algebraic forms to algebraic forms. The transformation law of this form and the equivariance of the [kernel](../definitions/grh_kernel_2.md) at a rational pair $`(\gamma,1)`$ give $`f_x(\gamma g)=f_x(g)`$ for $`\gamma\in\Gamma_j`$. Its right stabilizer contains the intersection of the form's open right stabilizer with the inverse image under $`b\mapsto(b,1)`$ of the open stabilizer of $`\Phi_{x,j}`$. This intersection is open, so the right stabilizer of $`f_x`$ is open as well. The recursion for the [chain of theta lifts](../definitions/grh_chain_2.md) and the definition of the [theta lift](../definitions/grh_kernel_lift.md) give $`C_{j+1}(\Phi_x)(h)=\int_{\Gamma_j\backslash G_j}f_x(g)\,dg_{K_j}`$, the [class integral](../definitions/grh_class_integral.md) normalized by $`\mathrm{vol}(K_j)=1`$. To compare the integrals, take $`H=K_j\cap\bigcap_{x\in s}\mathrm{Stab}_R(f_x)`$, with $`H=K_j`$ if $`s`$ is empty. This open subgroup fixes each $`f_x`$ for $`x\in s`$ and hence fixes $`F`$, which is also left $`\Gamma_j`$-invariant. Since the standard space is definite and $`K_j`$ is a level, [finite type at definite level, part 6](grh_adelic_cutoff_finite_volume_level.md) gives compactness of $`K_j`$ and finiteness of its class set. Thus $`[K_j:H]`$ is finite.

For $`u=F`$ or $`u=f_x`$ with $`x\in s`$, put $`H_u=K_j\cap\mathrm{Stab}_R(u)`$. Then $`H\le H_u\le K_j`$. For $`U=H_u`$ or $`K_j`$, the $`H`$-classes inside $`\Gamma_j gU`$ are represented by $`gr`$ for $`rH\in U/H`$. These classes are distinct because $`g^{-1}\Gamma_j g\cap U=\{1\}`$ by freeness at $`K_j`$. Taking $`U=K_j`$ gives $`c_j[K_j:H]`$ classes at $`H`$. Taking $`U=H_u`$ gives $`[H_u:H]`$ copies of the same $`u`$-value in each $`H_u`$-class, by left $`\Gamma_j`$-invariance and right $`H_u`$-invariance. Freeness also makes every stabilizer weight equal to $`1`$. Since $`[K_j:H]=[K_j:H_u][H_u:H]`$, the defining integral becomes
```math
\int_{\Gamma_j\backslash G_j}u(g)\,dg_{K_j}
=\frac{1}{[K_j:H]}\sum_{q\in\Gamma_j\backslash G_j/H}u(g_q),
```
using the same representatives $`g_q`$ for every $`u`$. Each additive map $`L_x`$ commutes with division by $`[K_j:H]`$ because division by a positive integer is unique in a $`\mathbb Q`$-module. Substituting $`F(g_q)=\sum_{x\in s}L_x(f_x(g_q))`$ and interchanging the two finite sums gives
```math
\sum_{x\in s}L_x\bigl(C_{j+1}(\Phi_x)(h)\bigr)=\int_{\Gamma_j\backslash G_j}F(g)\,dg_{K_j}.
```

To show that $`F`$ is right $`K_j`$-invariant, fix $`b\in K_j`$ and take the tuple $`a`$ with $`a_j=b`$ and all other entries equal to $`1`$. By the [equivariance of a chain of theta lifts](grh_chain_equivariant.md) and the $`K_0`$-fixedness of $`\varphi`$, $`C_j(a\cdot\Phi_x)(g)=C_j(\Phi_x)(gb)`$. Also $`(a\cdot\Phi_x)_j=\omega_j(b,1)\Phi_{x,j}`$. Since $`(g,h)(b,1)=(gb,h)`$, the [composition law for the kernel action](grh_kernel_omega_omega.md) and the pure-tensor evaluation give
```math
D_g(B_j(g))t_{j+1}(a\cdot\Phi_x)=f_x(gb),\qquad
D_g(B_j(g))t_{j+1}(\Phi_x)=f_x(g).
```
Joint invariance at length $`j+1`$, tested with $`D_g(B_j(g))`$, now gives $`F(gb)=F(g)`$.

For each fixed $`g\in G_j`$, apply the induction hypothesis at length $`j`$, at the point $`g`$, with the same set $`A`$ and with terminal maps
```math
L'_x(v)=L_x\bigl(Q_j(g,h;\Phi_{x,j})v\bigr),\qquad v\in W_j.
```
These maps are complex-linear. The freeness and propagation hypotheses for stages $`i< j`$ follow by restriction, and the initial hypotheses are inherited. To check joint invariance for $`L'_x`$, take a tuple $`a`$ with $`a_i\in K_i`$ and $`a_i=1`$ for every $`i\ge j`$, and a complex-linear test map $`\beta:T_j\to W_j`$. The length-$`j`$ test sums with $`L'_x`$ are exactly the length-$`(j+1)`$ test sums with $`L_x`$ and $`D_g(\beta)`$, because $`a_j=a_{j+1}=1`$ leaves the last datum $`\Phi_{x,j}`$ fixed. They are therefore equal by the original joint invariance. For the terminal condition at length $`j`$, suppose $`P_j(g,\beta(t_j(\Phi_x)))`$ holds for all $`x\in s`$. Propagation at stage $`j`$ gives $`P_{j+1}(h,D_g(\beta)t_{j+1}(\Phi_x))`$ for all such $`x`$. The original terminal condition applied to $`D_g(\beta)`$ yields $`\sum_{x\in s}L'_x(\beta(t_j(\Phi_x)))\in A`$. This verifies every hypothesis of the induction step and yields $`F(g)\in d_j\cdot A`$ for every $`g\in G_j`$.

At stage $`j`$ the class stabilizers are trivial and $`K_j`$ fixes $`F`$ under right translation. Thus the description of the class integral as a sum indexed by double cosets, applied with the set $`d_j\cdot A`$, gives $`\int_{\Gamma_j\backslash G_j}F(g)\,dg_{K_j}\in c_j\cdot(d_j\cdot A)`$. In this case the class integral is an unweighted sum over the $`c_j`$ double cosets. Right invariance makes the relative-index factor $`1`$, and trivial class stabilizers make each class weight $`1`$. Grouping or flattening the sums gives $`c_j\cdot(d_j\cdot A)=(c_jd_j)\cdot A=d_{j+1}\cdot A`$. The class-integral identity above gives the desired conclusion.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L307-L323)

```lean
/-- A jointly invariant combination of chains at free levels, applied to a K_0-fixed φ and
evaluated at h, is a sum over tuples of classes of elements of A, provided A contains ∑ L_x
v_x whenever the v_x have a property P that φ has and the kernels propagate. -/
lemma IsJointlyInvariant.sum_chain_mem_nsmul {X m s L Φ} (H : IsJointlyInvariant k m s L Φ) (fr :
  ∀ j < m, ∀ g, classAut stdRatPoints (K j) g = ⊥) (hφ : φ ∈ levelSpace (algFormRep ..) (K 0)) (P :
  ∀ j, _ → _ → Prop) (hs : ∀ x ∈ s, ∀ j < m, ∀ g h v, P j g v → P _ h ((k j).jetMatrix ((k j).ω (g,
  h) (Φ x j)) v)) (hB : ∀ g, P 0 g (φ.1 g)) {h} {A : Set M} (hL : ∀ β : _ →ₗ[ℂ] _,
  let v (x : X) := β (TensorChain.pure (Φ x) m); (∀ x ∈ s, P m h (v x)) → ∑ x ∈ s, L x (v x) ∈ A) :
  ∑ x ∈ s, L x ((chain k (Φ x) m φ).1 h) ∈ (∏ j ∈ .range m, Nat.card (StdClasses (K j))) • A := by
  choose B hb using exists_linear_chain_eq_pure k
  induction' m with j ih; simpa [← hb, *] using hL (B 0 φ h)
  let T g β : TensorChain S j.succ →ₗ[ℂ] _ :=
    TensorProduct.lift ((k j).jetMatrix.compl₁₂ ((k j).ω (g, h)) β)
  have (g) β f : T g β (TensorChain.pure f _) = _ := TensorProduct.lift.tmul _ (TensorChain.pure ..)
  erw [Finset.prod_range_succ, mul_nsmul, ← classIntegral_sum _ (L · |>.toAddMonoidHom) (fun _ ↦ 1)
    (by simp) (by tauto)]
  refine classIntegral_mem_nsmul ?_ (fun a ha g ↦ ?_) fun _ ↦ ih (L := (L · ∘ₗ _)) (fun a _ β ↦ by
    simpa [*] using H a (by bound) (T ..)) ?_ ?_ fun β _ ↦ hL (T ..) ?_ <;> try tauto
  simpa [*, ← hb, ↓chain_equivariant] using
    H (Pi.mulSingle j ⟨a, ha⟩) (by simp_all [ne_of_gt]) (T g (B j φ g))
```

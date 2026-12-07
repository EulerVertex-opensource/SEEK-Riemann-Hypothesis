---
type: lemma
title: "Equivariance of a chain of theta lifts"
status: draft
source:
  kind: note
depends_on: [grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_chain_2, grh_alg_form, grh_weyl_index, grh_kernel_2, grh_kernel_lift, grh_class_integral, grh_level_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "chain_equivariant"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "275-277"
  statement_hash: "a2c72d7dab0b"
  proof_hash: "4050466648ae"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. For each $`i\in\mathbb N`$, let $`n_i`$ be a finite index set and $`S_i`$ a complex vector space. Write $`V_E^\infty`$ for the set of infinite places and fix maps $`\kappa\colon V_E^\infty\times\mathbb N\to\mathbb N`$ and $`e_i\colon V_E^\infty\to\mathbb Z`$ for all $`i\in\mathbb N`$.

Let $`G_i=G_f(E,n_i)`$ be the unitary group of the identity form over the finite adeles of $`E`$, and let $`K_i\le G_i`$ be subgroups. Write $`A_i=\mathcal A^{\mathrm{sm}}_{\kappa,e_i}(n_i)`$ for the space of [algebraic forms](../definitions/grh_alg_form.md) on the standard definite unitary space. These are functions on $`G_i`$ with values in the space of complex coordinate vectors indexed by the [Weyl index set](../definitions/grh_weyl_index.md) $`I_{n_i,\kappa}`$, equivariant on the left for the rational unitary group via the weight representation of $`(\kappa,e_i)`$, and with open right stabilizer. Write $`R_i=R_{\kappa,e_i}`$ for the right translation on $`A_i`$, so that $`(R_i(a)F)(g)=F(ga)`$.

Fix $`\varphi\in A_0`$ and a family $`k_i`$ of [abstract theta kernels](../definitions/grh_kernel_2.md) with parameters $`(n_i,n_{i+1},\kappa,e_i,e_{i+1},K_i,S_i)`$. Assume each $`K_i`$ is a level, meaning that it is open in $`G_i`$ and contained in the stabilizer of the standard integral lattice. Write $`\omega_i`$ for the representation of $`G_i\times G_{i+1}`$ on $`S_i`$ supplied by $`k_i`$, and $`L_i(s)=\Theta_{k_i}(s)\colon A_i\to A_{i+1}`$ for its [theta lift](../definitions/grh_kernel_lift.md) with datum $`s\in S_i`$. For a family $`\Psi=(\Psi_i)_{i\in\mathbb N}`$ with $`\Psi_i\in S_i`$, write $`C_j(\Psi)\colon A_0\to A_j`$ for the [chain of theta lifts](../definitions/grh_chain_2.md) of the kernels $`k`$ with data $`\Psi`$. Thus $`C_0(\Psi)=\mathrm{id}_{A_0}`$ and, for $`j\ge 1`$, $`C_j(\Psi)=L_{j-1}(\Psi_{j-1})\circ\cdots\circ L_0(\Psi_0)`$.

Assume $`\varphi`$ is fixed by $`K_0`$ under $`R_0`$. For every family $`a=(a_i)_{i\in\mathbb N}`$ with $`a_i\in K_i`$, every family $`\Phi=(\Phi_i)_{i\in\mathbb N}`$ with $`\Phi_i\in S_i`$, and every $`j\in\mathbb N`$, define $`\widetilde\Phi_i=\omega_i(a_i,a_{i+1})\Phi_i`$ for all $`i`$. Then

```math
C_j(\widetilde\Phi)\varphi=R_j(a_j)\bigl(C_j(\Phi)\varphi\bigr).
```

## Proof

Fix the families $`a`$ and $`\Phi`$. Membership of $`\varphi`$ in the level space of $`R_0`$ for $`K_0`$ and the trivial character means, by the membership criterion for the level space, that $`R_0(u)\varphi=\varphi`$ for every $`u\in K_0`$, since the character has value $`1`$ at every element. We prove the identity by induction on $`j`$.

For $`j=0`$, the defining equation of the initial composites makes each chain the identity on $`A_0`$. The claimed equality is then $`\varphi=R_0(a_0)\varphi`$, which follows from $`a_0\in K_0`$ and the fixedness hypothesis.

Suppose the identity holds at $`j`$. By the definition of the chain and the successor equation of the initial composites, $`C_{j+1}(\Psi)=L_j(\Psi_j)\circ C_j(\Psi)`$ for any data family $`\Psi`$. It suffices to prove single-lift equivariance for $`u\in K_j`$, $`v\in G_{j+1}`$, $`s\in S_j`$, and $`F\in A_j`$. Fix $`h\in G_{j+1}`$. Writing $`J_j`$ for the jet matrix of $`k_j`$, put $`f_{hv}(g)=J_j(\omega_j(g,hv)s)(F(g))`$. The integrand at $`h`$ for the transformed datum and form is $`f_{hv}(gu)`$, since $`\omega_j(g,h)\omega_j(u,v)=\omega_j(gu,hv)`$ and $`(R_j(u)F)(g)=F(gu)`$.

Let $`\Gamma`$ be the finite adelic image of the rational unitary group at stage $`j`$. The left transformation law for $`F`$ and the kernel's rational equivariance with target element $`1`$ give $`f_{hv}(\gamma g)=f_{hv}(g)`$ for $`\gamma\in\Gamma`$. Its right stabilizer is open because it contains the intersection of the open right stabilizer of $`F`$ with the inverse image, under $`x\mapsto(x,1)`$, of the open stabilizer of $`s`$. The source space is standard definite and $`K_j`$ is a level, so $`(\Gamma,K_j)`$ has finite type by [part 6 of Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md).

In the [class integral](../definitions/grh_class_integral.md) of $`f_{hv}`$, the summation level is $`H=K_j\cap\mathrm{Stab}_R(f_{hv})`$. For $`g\mapsto f_{hv}(gu)`$ it is $`H'=uHu^{-1}`$, since $`u\in K_j`$ and $`f_{hv}(gxu)=f_{hv}((gu)(u^{-1}xu))`$. Right multiplication by $`u`$ therefore gives a bijection $`\Gamma\backslash G_j/H'\to\Gamma\backslash G_j/H`$. At corresponding representatives $`g`$ and $`gu`$, both summands use the value $`f_{hv}(gu)`$ and the same stabilizer $`\Gamma\cap gH'g^{-1}=\Gamma\cap(gu)H(gu)^{-1}`$. Changing representatives preserves the values by left and right invariance and conjugates the stabilizers inside $`\Gamma`$. Finally, conjugation by $`u`$ preserves $`K_j`$, so $`[K_j:H']=[K_j:H]`$. The normalized sums agree for every $`h`$, giving

```math
L_j\bigl(\omega_j(u,v)s\bigr)\bigl(R_j(u)F\bigr)=R_{j+1}(v)\bigl(L_j(s)F\bigr).
```

Apply this identity with $`u=a_j`$, $`v=a_{j+1}`$, $`s=\Phi_j`$, and $`F=C_j(\Phi)\varphi`$. The successor equation and the induction hypothesis give

```math
\begin{aligned}
C_{j+1}(\widetilde\Phi)\varphi
&=L_j(\widetilde\Phi_j)\bigl(C_j(\widetilde\Phi)\varphi\bigr)\\
&=L_j\bigl(\omega_j(a_j,a_{j+1})\Phi_j\bigr)\bigl(R_j(a_j)C_j(\Phi)\varphi\bigr)\\
&=R_{j+1}(a_{j+1})\bigl(L_j(\Phi_j)C_j(\Phi)\varphi\bigr)\\
&=R_{j+1}(a_{j+1})\bigl(C_{j+1}(\Phi)\varphi\bigr).
\end{aligned}
```

This proves the result for every $`j\in\mathbb N`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L275-L277)

```lean
/-- Let φ be fixed by K_0 and a_i ∈ K_i for all i. Replacing each datum Φ_i by ω(a_i,
a_{i+1})Φ_i turns the value at φ of the chain of j lifts into its right translate by a_j. -/
lemma chain_equivariant (h : φ ∈ levelSpace (algFormRep ..) (K 0)) (a : ∀ j, K j) Φ j :
  chain k (fun j ↦ (k j).ω
  (a j, (a _).1) (Φ j)) j φ = algFormRep _ _ (a j).1 (chain k Φ j φ) := by induction j <;> simp_all
```

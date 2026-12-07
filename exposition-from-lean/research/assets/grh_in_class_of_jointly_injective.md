---
type: lemma
title: "Closure of the lattice class under finite jointly injective families"
status: draft
source:
  kind: note
depends_on: [grh_in_class_is_pot_crys, grh_of_jointly_injective, grh_is_admissible_of_jointly_injective, grh_exists_jump_of_linear_independent]
uses_definitions: [lib_amax_bmax, grh_in_class, grh_jump, grh_is_killed_by, grh_linear_frob]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.InClass.of_jointly_injective"
  module: "Lib.PadicHodge.Crystalline.PairingDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/PairingDefs.lean"
  lines: "33-38"
  statement_hash: "9ea44bb5fb58"
  proof_hash: "737806469dcb"
---

## Statement

Let $`p`$ be a prime and let $`O`$ be an integral domain equipped with a $`\mathbb Z_p`$-algebra structure, finite as a $`\mathbb Z_p`$-module. Let $`\Gamma`$ be a group equipped with a homomorphism $`j`$ into $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open. Let $`F`$ be any filter on $`\Gamma`$, let $`K(s,Q)`$ be a predicate on $`s\in\Gamma`$ and $`Q\in O[X]`$, and let $`U`$ assign a finite subset of $`\mathbb Z`$ to every $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon O\to\mathbb C_p`$.

Let $`Y`$ be a Galois lattice over $`O`$ for $`\Gamma`$, let $`\iota`$ be a finite index set, and let $`(M_a)_{a\in\iota}`$ be a family of such lattices. Each lattice $`T`$ consists of a finite free $`O`$-module with a compatible $`\mathbb Z_p`$-module structure and an $`O`$-linear action $`\rho_T`$ of $`\Gamma`$. Suppose every $`M_a`$ [lies in the class](../definitions/grh_in_class.md) $`(F,K,U)`$. Let $`(f_a)_{a\in\iota}`$ be a family of $`O`$-linear maps $`f_a\colon Y\to M_a`$ such that for every $`a\in\iota`$, $`g\in\Gamma`$, and $`x\in Y`$,

```math
f_a(\rho_Y(g)x)=\rho_{M_a}(g)f_a(x),
```

and for every $`x\in Y`$, if $`f_a(x)=0`$ for every $`a\in\iota`$, then $`x=0`$. Then $`Y`$ lies in the class $`(F,K,U)`$.

Here $`N=\mathcal N_\Gamma=j^*\mathcal N_{G_p}(1)`$ is the filter of elements near the identity. A lattice $`T`$ lies in the class $`(F,K,U)`$ when all three of the following hold.

1. The elements of $`B_{\mathrm{cris}}\otimes_{\mathbb Z_p}T`$ fixed by the diagonal action of $`g`$ for $`(N\vee F)`$-almost every $`g`$ span that tensor product over $`B_{\mathrm{cris}}`$. The diagonal action uses $`j(g)`$ on $`B_{\mathrm{cris}}`$ and $`\rho_T(g)`$ on $`T`$. The ring denoted by $`B_{\mathrm{cris}}`$ here is [Colmez's period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}`$.
2. For every $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon O\to\mathbb C_p`$ and every $`u\in\mathbb Z`$, if the [Hodge–Tate jump multiplicity](../definitions/grh_jump.md) $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho_T,\gamma)`$ is nonzero, then $`u\in U(\gamma)`$. It is the dimension over $`\overline{\mathbb Q}_p`$, recorded as zero in the infinite-dimensional case, of the space $`\mathrm{HT}_u(\rho_T,\gamma)`$ of $`\gamma`$-semilinear maps $`\lambda\colon T\to\mathbb C_p`$ such that for each $`x\in T`$, the equality $`\lambda(\rho_T(g)x)=\chi(g)^{-u}j(g)(\lambda(x))`$ holds for $`N`$-almost every $`g`$. Here $`\chi`$ is the cyclotomic character pulled back along $`j`$.
3. For every $`s\in\Gamma`$ and $`Q\in O[X]`$, if $`K(s,Q)`$ holds and $`j(s)`$ lies in inertia, then $`Q`$ [kills](../definitions/grh_is_killed_by.md) $`\beta_{s,0}`$ on $`\rho_T`$. This means that the periods fixed $`N`$-almost everywhere span the tensor product and that $`Q`$ evaluates to zero at the [chosen linear endomorphism](../definitions/grh_linear_frob.md) $`\beta_{s,0}`$ for $`\rho_T`$, with the coefficients acting through $`T`$ on the second tensor factor.

## Proof

Restricting scalars makes each $`f_a`$ a $`\mathbb Z_p`$-linear map with the same underlying function, so the common kernel is still zero. The equivariance hypothesis holds for every $`g\in\Gamma`$ and every $`x\in Y`$. Thus for each $`a`$ and any filter on $`\Gamma`$, the equivariance identity holds eventually in $`g`$, with the assertion for all $`x`$ inside the eventual quantifier.

Set $`H=N\vee F`$. We have $`N\le H`$ by the definition of the filter join. The first clause of the class hypothesis makes every $`M_a`$ admissible along $`H`$. Apply [admissibility from a finite jointly injective family of equivariant maps](grh_is_admissible_of_jointly_injective.md) to this inequality, the finite family of admissible target lattices, and the scalar-restricted maps. Eventual equivariance for $`H`$ and the common-kernel hypothesis give the required map conditions. The conclusion is admissibility of $`Y`$ along $`H`$.

Now fix a $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon O\to\mathbb C_p`$ and an integer $`u`$ for which the jump multiplicity of $`Y`$ is nonzero. Every $`M_a`$ is potentially crystalline by [potential crystallinity of a lattice in the class](grh_in_class_is_pot_crys.md). The lattices are finite free over $`O`$, and $`O`$ is a domain. The algebra $`O`$ is algebraic over $`\mathbb Z_p`$ because it is module-finite. Indeed, the determinant trick applied to multiplication by any element of $`O`$ on the finite $`\mathbb Z_p`$-module $`O`$ gives a monic polynomial annihilating that multiplication operator, hence annihilating the element by evaluation on $`1`$. We next show that $`\gamma`$ is injective. Suppose $`x\in O`$ is nonzero and $`\gamma(x)=0`$. Since $`O`$ is algebraic over $`\mathbb Z_p`$, there is a nonzero polynomial $`P(X)\in\mathbb Z_p[X]`$ with $`P(x)=0`$. Factoring out the highest power of $`X`$ dividing $`P`$ yields $`P(X)=X^rQ(X)`$ with $`r\ge 0`$ and $`Q(X)\in\mathbb Z_p[X]`$ having nonzero constant term $`c_0=Q(0)\in\mathbb Z_p`$. Because $`O`$ is an integral domain and $`x\ne 0`$, we have $`Q(x)=0`$. Applying the $`\mathbb Z_p`$-algebra homomorphism $`\gamma`$ to $`Q(x)=0`$ annihilates all positive powers of $`\gamma(x)=0`$ and leaves the image of $`c_0`$ under the canonical map $`\mathbb Z_p\to\mathbb C_p`$ equal to $`0`$, contradicting the injectivity of $`\mathbb Z_p\to\mathbb C_p`$. Hence $`\gamma`$ is injective, and it extends uniquely to a field embedding $`\tilde\gamma\colon E\hookrightarrow\mathbb C_p`$ of the fraction field $`E=\mathrm{Frac}(O)`$ by $`\tilde\gamma(r/s)=\gamma(r)\gamma(s)^{-1}`$.

Choose a finite $`O`$-basis $`(e_b)_{b\in B}`$ of $`Y`$. For each $`a\in\iota`$, let $`n_a=\mathrm{rank}_O M_a`$ and let $`c_{M_a,m}\colon M_a\to O`$ ($`0\le m< n_a`$) be the coordinate functionals of the fixed $`O`$-basis of $`M_a`$. Put $`\Lambda=\{(a,m):a\in\iota,\ 0\le m< n_a\}`$, and consider the $`O`$-linear map $`\Psi\colon Y\to O^\Lambda`$ given by $`\Psi(x)(a,m)=c_{M_a,m}(f_a(x))`$. If $`\Psi(x)=0`$, then all coordinates of $`f_a(x)`$ vanish for every $`a\in\iota`$, so $`f_a(x)=0`$ for every $`a\in\iota`$ and hence $`x=0`$ by the common-kernel hypothesis. Thus $`\Psi`$ is injective, so the image vectors $`w_b=\Psi(e_b)\in O^\Lambda`$ ($`b\in B`$) are $`O`$-linearly independent. Define $`v_b\in\mathbb C_p^\Lambda`$ by

```math
v_b(a,m)=\gamma\bigl(c_{M_a,m}(f_a(e_b))\bigr)=\tilde\gamma\bigl(w_b(a,m)\bigr).
```

We verify that the vectors $`(v_b)_{b\in B}`$ are linearly independent over $`\mathbb C_p`$. Suppose $`\sum_{b\in B}\lambda_b v_b=0`$ in $`\mathbb C_p^\Lambda`$ with $`\lambda_b\in\mathbb C_p`$. View $`\mathbb C_p`$ as an $`E`$-vector space via $`\tilde\gamma`$. Since $`B`$ is finite, the $`E`$-subspace of $`\mathbb C_p`$ spanned by $`\{\lambda_b:b\in B\}`$ has a finite $`E`$-basis $`(\alpha_1,\dots,\alpha_r)`$. Writing $`\lambda_b=\sum_{k=1}^r \tilde\gamma(q_{b,k})\alpha_k`$ with $`q_{b,k}\in E`$, we obtain for every $`(a,m)\in\Lambda`$,

```math
0=\sum_{b\in B}\lambda_b v_b(a,m)=\sum_{k=1}^r \tilde\gamma\!\left(\sum_{b\in B}q_{b,k}\,w_b(a,m)\right)\alpha_k.
```

By $`E`$-linear independence of $`\alpha_1,\dots,\alpha_r`$, we have $`\sum_{b\in B}q_{b,k}w_b(a,m)=0`$ in $`E`$ for every $`k`$ and every $`(a,m)\in\Lambda`$. For each $`k`$, since $`B`$ is finite, choosing a common nonzero denominator $`d\in O`$ with $`r_{b,k}=dq_{b,k}\in O`$ for all $`b\in B`$ gives $`\sum_{b\in B}r_{b,k}w_b=0`$ in $`O^\Lambda`$. By the $`O`$-linear independence of $`(w_b)_{b\in B}`$, every $`r_{b,k}`$ vanishes, so $`q_{b,k}=0`$ and hence $`\lambda_b=0`$ for every $`b\in B`$.

Now apply [Hodge–Tate jumps along semilinear maps with linearly independent coordinate vectors](grh_exists_jump_of_linear_independent.md) with both coefficient algebras equal to $`O`$, coefficient homomorphism $`\mathrm{id}_O`$, source lattice $`Y`$ with basis $`(e_b)_{b\in B}`$ and embedding $`\gamma`$, target lattices $`M_a`$ with embeddings $`\delta_a=\gamma`$ (satisfying $`\delta_a\circ\mathrm{id}_O=\gamma`$), and the $`O`$-linear maps $`f_a`$. Global equivariance of each $`f_a`$ gives equivariance on the open neighborhood $`G_p`$ of $`1`$, each $`\rho_{M_a}`$ is potentially crystalline, and the vectors $`(v_b)_{b\in B}`$ are linearly independent over $`\mathbb C_p`$. Since the jump multiplicity of $`Y`$ at $`(\gamma,u)`$ is nonzero, there is an $`a\in\iota`$ for which $`M_a`$ has a nonzero jump multiplicity at $`(\gamma,u)`$. The second clause for $`M_a`$ gives $`u\in U(\gamma)`$.

Finally fix $`s\in\Gamma`$ and $`Q\in O[X]`$ with $`K(s,Q)`$ and $`j(s)`$ in inertia. The latter says that $`(j(s),0)`$ is a Weil pair. By the third clause, $`Q`$ kills $`\beta_{s,0}`$ on $`\rho_{M_a}`$ for every $`a`$. Apply the [descent of Frobenius annihilation along a jointly injective family](grh_of_jointly_injective.md) with both coefficient rings equal to $`O`$, the coefficient homomorphism $`\mathrm{id}_O`$, and the auxiliary filter $`H_s=N\vee\mathrm{pure}(s)`$, where $`\mathrm{pure}(s)`$ is the principal filter at $`s`$. Its filter inequality $`N\vee\mathrm{pure}(s)\le H_s`$ is reflexive, and the scalar-restricted maps have eventual equivariance for $`H_s`$ and zero common kernel. The coefficient map sends $`Q`$ to itself, and compatibility with multiplication by each coefficient in $`O`$ follows from the original $`O`$-linearity of the maps. The descent result shows that $`Q`$ kills $`\beta_{s,0}`$ on $`\rho_Y`$. This establishes the third clause and completes the proof.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/PairingDefs.lean#L33-L38)

```lean
/-- Let j have open image and F be coarser than the filter 'near 1'. A lattice Y with jointly
injective equivariant O-linear maps to finitely many lattices of the class `Lift.InClass` (F,
K, U) belongs to that class. -/
lemma InClass.of_jointly_injective {ι} [Fintype ι] {M : ι → _} (h : ∀ a, InClass F K U (M a)) (f :
  ∀ _, Y →ₗ[O] _)
  (hf : ∀ a g x, f a (Y.ρ g x) = (M a).ρ g (f a x)) (hi : ∀ x, (∀ a, f a x = 0) → x = 0) :
  InClass F K U Y := ⟨.of_jointly_injective (by simp) (h · |>.1) (f ·) (by simp [*]) hi, by grind
  [InClass, isPotCrys, exists_jump_of_jointly_injective _ f hf hi, IsKilledBy.of_jointly_injective _
  (f · |>.restrictScalars _) (.of_forall <| hf ·) hi le_rfl _ map_id (by simp)]⟩
```

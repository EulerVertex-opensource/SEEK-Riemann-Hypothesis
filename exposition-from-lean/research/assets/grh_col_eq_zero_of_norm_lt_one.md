---
type: lemma
title: "A column with integral class coordinates and small archimedean norms vanishes"
status: draft
source:
  kind: note
depends_on: [grh_gram_class_coord_x0, grh_is_unimodular_lat_middle]
uses_definitions: [grh_cm_type_2, grh_filling_2, grh_filling_classes, grh_class_coord_x0, grh_lat_middle, grh_rat_middle, grh_middle_gram, grh_fin_adele_mat]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.col_eq_zero_of_norm_lt_one"
  module: "New.RealPlace.VolumeKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/VolumeKernel.lean"
  lines: "63-68"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding](../definitions/grh_cm_type_2.md) $`\Phi_v`$ for each infinite place $`v`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, $`S`$ a [filling datum](../definitions/grh_filling_2.md) for $`(E,\mathfrak s)`$, and $`c`$ an element of the [class set](../definitions/grh_filling_classes.md) $`\mathcal C_S`$. Let $`n`$ be an index set and $`l`$ a $`\kappa\times n`$ matrix over $`E`$. Write $`\iota(l)`$ for its entrywise image in the finite adeles $`\mathbb A_{E,f}`$ and $`B_c^{-1}|_{X_0}`$ for the [coordinate matrix of the standard basis](../definitions/grh_class_coord_x0.md) of $`X_0`$ in the middle lattice of $`c`$. Assume that $`B_c^{-1}|_{X_0}\,\iota(l)`$ has all entries in $`\widehat{\mathcal O}_E`$. Let $`i\in n`$ and assume that for every infinite place $`v`$ of $`E`$,

```math
\sum_{a\in\kappa}|\Phi_v(l_{a,i})|^2<1 .
```

Then $`l_{a,i}=0`$ for every $`a\in\kappa`$.

## Proof

The idea is to show that the $`E`$-rational number $`q=\sum_a\overline{l_{a,i}}\,l_{a,i}`$ is an algebraic integer that is small at every infinite place, hence $`q=0`$, and then to conclude that the column vanishes by positivity.

**Step 0 (notation and standard facts).** Write $`A=\mathbb A_{E,f}`$, $`x\mapsto\overline x`$ for the CM conjugation of $`E`$ and for the involution of $`A`$ it induces, and $`\iota\colon E\to A`$ for the diagonal embedding. Then $`\iota`$ is a ring homomorphism with $`\iota(\overline x)=\overline{\iota(x)}`$. Put $`M=\kappa\sqcup\{\bullet\}`$, $`C=B_c^{-1}|_{X_0}\in\mathrm{Mat}_{M,\kappa}(A)`$, and $`h=C\,\iota(l)\in\mathrm{Mat}_{M,n}(A)`$. By hypothesis $`h`$ has all entries in $`\widehat{\mathcal O}_E`$. We use four textbook facts.

- (F1) For $`x\in E`$, $`\iota(x)\in\widehat{\mathcal O}_E`$ if and only if $`x\in\mathcal O_E`$. Indeed $`\iota(x)\in\widehat{\mathcal O}_E`$ means $`v_{\mathfrak p}(x)\ge0`$ for every nonzero prime $`\mathfrak p`$ of $`\mathcal O_E`$. Since $`\mathcal O_E`$ is a Dedekind domain, it is the intersection of its localizations at its nonzero primes, so this is equivalent to $`x\in\mathcal O_E`$.
- (F2) The involution of $`A`$ maps $`\widehat{\mathcal O}_E`$ into itself. Indeed CM conjugation $`\tau`$ is a field automorphism of $`E`$ with $`\tau(\mathcal O_E)=\mathcal O_E`$. It permutes the nonzero primes, with $`v_{\tau\mathfrak p}(\tau x)=v_{\mathfrak p}(x)`$, so the induced map carries $`\mathcal O_{E_{\mathfrak p}}`$ onto $`\mathcal O_{E_{\tau\mathfrak p}}`$ and preserves $`\widehat{\mathcal O}_E=\prod_{\mathfrak p}\mathcal O_{E_{\mathfrak p}}`$.
- (F3) For every complex embedding $`\sigma`$ of the CM field $`E`$ and every $`x\in E`$, $`\sigma(\overline x)=\overline{\sigma(x)}`$. This is the defining property of CM conjugation: it is the automorphism of $`E`$ that commutes with complex conjugation under every embedding.
- (F4) If $`q\in\mathcal O_E`$ and $`|\Phi_v(q)|<1`$ for every infinite place $`v`$, then $`q=0`$. Indeed, suppose $`q\ne0`$. Then $`N_{E/\mathbb Q}(q)=\prod_{\sigma}\sigma(q)`$, the product over all complex embeddings $`\sigma`$ of $`E`$, is a nonzero rational integer, because $`q`$ is a nonzero algebraic integer. Since $`E`$ is totally complex, each $`\sigma`$ induces an infinite place $`v`$, and the only embeddings inducing $`v`$ are $`\Phi_v`$ and its complex conjugate. Hence $`|\sigma(q)|=|\Phi_v(q)|<1`$ for every $`\sigma`$, so $`0<|N_{E/\mathbb Q}(q)|<1`$, which is impossible for an integer.

**Step 1 (the vector and its form).** Define $`w\in E^{M}`$ by $`w_a=l_{a,i}`$ for $`a\in\kappa`$ and $`w_\bullet=0`$, and put

```math
q=\overline w^{\mathsf T}\,T_{S,E}\,w ,
```

where $`T_{S,E}=\mathrm{diag}(I_\kappa,-N)`$ is the [standard middle Gram matrix](../definitions/grh_rat_middle.md) over $`E`$ (the [block-diagonal middle Gram matrix](../definitions/grh_middle_gram.md) with the prime $`N`$ of $`S`$ viewed in $`E`$). Since $`w_\bullet=0`$, the term $`-N\,\overline{w_\bullet}\,w_\bullet`$ vanishes and

```math
q=\sum_{a\in\kappa}\overline{l_{a,i}}\,l_{a,i}.
```

**Step 2 ($`q`$ is an algebraic integer).** Let $`L=T^{\mathrm{lat}}_{S,A}`$ be the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md) over $`A`$. By [unimodularity of the middle lattice Gram matrix](grh_is_unimodular_lat_middle.md), applied with $`F=A`$ and $`R=\widehat{\mathcal O}_E`$, the matrix $`L`$ is the image of an element of $`\mathrm{GL}_M(\widehat{\mathcal O}_E)`$, so all its entries lie in $`\widehat{\mathcal O}_E`$. The conjugate transpose $`h^{\mathrm H}`$ has entries $`\overline{h_{m,j}}`$, which lie in $`\widehat{\mathcal O}_E`$ by (F2). Since $`M`$ is finite and $`\widehat{\mathcal O}_E`$ is a subring of $`A`$, every entry of $`h^{\mathrm H}Lh`$ lies in $`\widehat{\mathcal O}_E`$. In particular its $`(i,i)`$ entry does.

On the other hand, $`A`$ is commutative, so $`(XY)^{\mathrm H}=Y^{\mathrm H}X^{\mathrm H}`$. Associativity of matrix multiplication and the [Gram identity of the standard basis](grh_gram_class_coord_x0.md) of $`X_0`$ in class coordinates, $`C^{\mathrm H}LC=I_\kappa`$, give

```math
h^{\mathrm H}Lh=\iota(l)^{\mathrm H}\,\bigl(C^{\mathrm H}LC\bigr)\,\iota(l)=\iota(l)^{\mathrm H}\iota(l).
```

Its $`(i,i)`$ entry is $`\sum_{a\in\kappa}\overline{\iota(l_{a,i})}\,\iota(l_{a,i})=\iota\bigl(\sum_a\overline{l_{a,i}}\,l_{a,i}\bigr)=\iota(q)`$, because $`\iota`$ is a ring homomorphism compatible with the involutions. Hence $`\iota(q)\in\widehat{\mathcal O}_E`$, and $`q\in\mathcal O_E`$ by (F1).

**Step 3 ($`q`$ is small at every infinite place).** Let $`v`$ be an infinite place. By (F3), $`\Phi_v(\overline{l_{a,i}})=\overline{\Phi_v(l_{a,i})}`$, so the triangle inequality and the hypothesis give

```math
|\Phi_v(q)|=\Bigl|\sum_{a\in\kappa}\overline{\Phi_v(l_{a,i})}\,\Phi_v(l_{a,i})\Bigr|\le\sum_{a\in\kappa}|\Phi_v(l_{a,i})|^2<1 .
```

**Step 4 (conclusion).** By Steps 2 and 3 and (F4), $`q=0`$. Thus $`w`$ satisfies $`w_\bullet=0`$ and $`\overline w^{\mathsf T}T_{S,E}w=0`$. By the Claim below, $`w=0`$. Hence $`l_{a,i}=w_a=0`$ for every $`a\in\kappa`$.

*Claim (vanishing criterion for the standard middle form).* If $`w\in E^{M}`$ satisfies $`w_\bullet=0`$ and $`\overline w^{\mathsf T}T_{S,E}w=0`$, then $`w=0`$.

*Proof of the Claim.* Since $`T_{S,E}=\mathrm{diag}(I_\kappa,-N)`$ and $`w_\bullet=0`$, the computation of Step 1 gives $`\overline w^{\mathsf T}T_{S,E}w=\sum_{a\in\kappa}\overline{w_a}\,w_a`$, so this sum is $`0`$. The number field $`E`$ has at least one infinite place $`v_0`$, because $`E`$ embeds into the algebraically closed field $`\mathbb C`$ (a finite extension of $`\mathbb Q`$ admits $`[E:\mathbb Q]\ge1`$ embeddings into $`\mathbb C`$). Apply the ring homomorphism $`\Phi_{v_0}`$ to this sum and use (F3):

```math
0=\Phi_{v_0}\Bigl(\sum_{a\in\kappa}\overline{w_a}\,w_a\Bigr)=\sum_{a\in\kappa}\overline{\Phi_{v_0}(w_a)}\,\Phi_{v_0}(w_a)=\sum_{a\in\kappa}|\Phi_{v_0}(w_a)|^2 .
```

A finite sum of nonnegative reals vanishes only if every term vanishes, so $`\Phi_{v_0}(w_a)=0`$ for every $`a\in\kappa`$. A ring homomorphism out of a field is injective, so $`w_a=0`$ for every $`a\in\kappa`$. Together with $`w_\bullet=0`$ this gives $`w=0`$.

## Formalization

```lean
lemma col_eq_zero_of_norm_lt_one {n} {l : Matrix 𝔰.κ n E} (h : IsIntMatrix (Ô E)
  (S.classCoordX₀ c * finAdeleMat l)) {i} a (H : ∀ v, ∑ a, ‖Φ v (l a i)‖ ^ 2 < 1) :
  l a i = 0 :=
```

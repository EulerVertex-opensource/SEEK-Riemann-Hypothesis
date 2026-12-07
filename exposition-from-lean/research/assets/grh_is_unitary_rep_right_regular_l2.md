---
type: lemma
title: "Unitarity of the right regular representation on complex L²"
status: draft
source:
  kind: note
depends_on: [lib_regular_representation_unitary, grh_measure_preserving_haar_u, grh_compact_dual_haar_measure, grh_is_haar_measure_haar_u]
uses_definitions: [grh_is_unitary_rep_2, grh_haar_u]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "isUnitaryRep_rightRegularL2"
  module: "Lib.DiscreteSeries.Haar.RegularRepL2"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/RegularRepL2.lean"
  lines: "89-92"
  statement_hash: "377d391b20e7"
  proof_hash: "4b99b54bd9c3"
---

## Statement

Let $`I`$ be a finite index type and let $`\varepsilon:I\to\mathbb Z^\times`$ be any function. Set $`J=J_\varepsilon=\mathrm{diag}(\varepsilon)`$, with entries viewed in $`\mathbb C`$, and let $`G=\{g\in\mathrm{GL}_I(\mathbb C):g^*Jg=J\}`$ with its inherited topology and Borel structure. Let $`\mu=\mu_J`$ be the [Cayley-chart measure](../definitions/grh_haar_u.md) on $`G`$, used as its volume, and put $`H=L^2(G,\mu;\mathbb C)`$. Let $`R_{L^2}`$ be the right regular representation on $`H`$, $`(R_{L^2}(g)f)(x)=f(xg)`$, and let $`B(f,h)=\langle f,h\rangle_H`$ be the canonical form, conjugate-linear in the first argument and linear in the second. Then $`R_{L^2}`$ is a [unitary representation](../definitions/grh_is_unitary_rep_2.md) for $`B`$ with growth exponent $`0`$. Explicitly, every orbit map $`g\mapsto R_{L^2}(g)f`$ is continuous, $`B(R_{L^2}(g)f,R_{L^2}(g)h)=B(f,h)`$ for all $`g\in G`$ and $`f,h\in H`$, $`\overline{B(f,h)}=B(h,f)`$ for all $`f,h\in H`$, and $`\mathrm{Re}B(f,f)>0`$ for every $`f\ne0`$. There exists $`c\in\mathbb R`$ such that $`\|R_{L^2}(g)\|_{\mathrm{op}}\le c\|g\|_{\mathrm{op}}^0`$ for every $`g\in G`$, where the norm on $`g`$ is the operator norm of its underlying complex matrix and the zeroth power is $`1`$ even at zero.

## Proof

The group $`G`$ is a closed subgroup of $`\mathrm{GL}_I(\mathbb C)`$, hence a second countable locally compact group. Since the diagonal entries of $`J`$ are real signs, $`J^*=J`$ and $`J^2=1`$. Parts 1 and 6 of the [Cayley-chart measure facts](grh_compact_dual_haar_measure.md) therefore identify the designated volume on $`G`$ with $`\mu_J`$ and give its $`\sigma`$-finiteness. The measure has positive total mass because its chart density is positive on the open chart domain containing $`0`$. Thus some measurable set has finite positive mass. By [invariance under two-sided multiplication](grh_measure_preserving_haar_u.md), left and right translations by $`x\in G`$ preserve $`\mu`$ by taking $`J'=J`$, scalar $`1`$, and $`(a,b)=(x,1)`$ or $`(1,x)`$. Both translations are bijections and $`b^*Jb=J`$ in each case. These are the hypotheses used in the [left Haar measure result for a Hermitian involution](grh_is_haar_measure_haar_u.md). Haar uniqueness expresses the left-invariant measure as a scalar multiple of a left Haar measure, and the set of finite positive mass makes the scalar finite and nonzero. Hence $`\mu`$ is a left Haar measure. Its right invariance gives $`\Delta\equiv1`$.

By [Regular representations are unitary and strongly continuous](../library/folland_abstract_harmonic_analysis/assets/lib_regular_representation_unitary.md), applied with $`\lambda=\mu`$, the operators $`(R(y)f)(x)=\Delta(y)^{1/2}f(xy)=f(xy)`$ are exactly $`R_{L^2}(y)`$. They form a unitary representation of $`G`$ on $`H`$ that is continuous for the strong operator topology. We check the five conditions of a [unitary representation with growth exponent](../definitions/grh_is_unitary_rep_2.md) $`0`$:

- strong continuity is the continuity of $`y\mapsto R_{L^2}(y)f`$ just stated;
- invariance: $`B(R_{L^2}(g)f,R_{L^2}(g)h)=\langle R_{L^2}(g)f,R_{L^2}(g)h\rangle=\langle f,h\rangle`$ because $`R_{L^2}(g)`$ is unitary;
- Hermitian symmetry and positive definiteness are properties of the inner product of the Hilbert space $`H`$: $`\overline{\langle f,h\rangle}=\langle h,f\rangle`$, and $`\mathrm{Re}\langle f,f\rangle=\lVert f\rVert^2>0`$ for $`f\ne0`$;
- growth bound: take $`c=1`$, so that $`\lVert R_{L^2}(g)\rVert_{\mathrm{op}}\le1=c\,\lVert g\rVert_{\mathrm{op}}^0`$ for every $`g`$, with the convention that the zeroth power is $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/RegularRepL2.lean#L89-L92)

```lean
lemma isUnitaryRep_rightRegularL2 {n} [Fintype n] {ε : n → _} : IsUnitaryRep 0 (rightRegularL2 (ε :=
  ε)) (innerSL ℂ) := by use fun _ ↦ continuous_const.compMeasurePreservingLp (Mul.mul
  ContinuousMap.snd .fst).curry.2 _ ?_, (inner_map_map
  ⟨rightRegularL2 · |>.1, ?_⟩), ?_, ?_, 1 <;> simp [rightRegularL2, sq, opNorm_le_iff]
```

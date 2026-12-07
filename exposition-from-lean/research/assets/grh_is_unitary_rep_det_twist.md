---
type: lemma
title: "Unitarity and polynomial growth of the determinant-twisted Fock representation"
status: draft
source:
  kind: note
depends_on: [grh_model_inner_weil_rep, grh_conj_model_inner, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_fock_space, grh_real_weil, grh_det_twist, grh_real_inner, grh_is_unitary_rep_2, grh_model_inner, grh_real_action, grh_weil_rep]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "isUnitaryRep_detTwist"
  module: "Lib.Weil.Fock.OscillatorPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/OscillatorPair.lean"
  lines: "92-97"
---

## Statement

Let $`R`$ and $`C`$ be finite index sets, and let $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$ be sign functions. Let $`U(J_\varepsilon)`$ and $`U(J_{\varepsilon'})`$ be the indefinite unitary groups, with their matrix topologies, and write $`\|g\|_{2\to2}`$ for the Euclidean operator norm of the underlying matrix of $`g`$. Let $`f\colon U(J_\varepsilon)\to U(J_{\varepsilon'})`$ be a continuous group homomorphism, let $`\gamma\in\mathbb Z`$, and let $`a\in\mathbb R`$ be such that $`\|f(g)\|_{2\to2}\le a\|g\|_{2\to2}`$ for every $`g\in U(J_\varepsilon)`$.

Let $`\mathcal F_{\varepsilon'}`$ be the [Fock space](../definitions/grh_fock_space.md) with its $`L^1`$ norm, $`\omega^\infty_{\varepsilon'}`$ its [Weil representation](../definitions/grh_real_weil.md), $`(\det)^\gamma\,\omega^\infty\circ f`$ the [determinant twist](../definitions/grh_det_twist.md), $`g\mapsto(\det g)^\gamma\,\omega^\infty_{\varepsilon'}(f(g))`$, and $`\langle\cdot,\cdot\rangle_{\mathcal F}`$ the [bounded sesquilinear form](../definitions/grh_real_inner.md) $`\langle c,c'\rangle_{\mathcal F}=\int\overline{c}\,c'\,d\mu_C`$ on $`\mathcal F_{\varepsilon'}`$, where $`\mu_C`$ is the [scaled Lebesgue measure](../definitions/grh_real_measure.md) on $`\mathbb C^C`$. Then $`(\det)^\gamma\,\omega^\infty\circ f`$ is a [unitary representation](../definitions/grh_is_unitary_rep_2.md) for $`\langle\cdot,\cdot\rangle_{\mathcal F}`$ with growth exponent $`|C|`$. Explicitly: for each $`c\in\mathcal F_{\varepsilon'}`$ the map $`g\mapsto(\det g)^\gamma\,\omega^\infty_{\varepsilon'}(f(g))c`$ is continuous; the form is invariant under every $`(\det g)^\gamma\,\omega^\infty_{\varepsilon'}(f(g))`$; it is Hermitian, and $`\mathrm{Re}\langle c,c\rangle_{\mathcal F}>0`$ for every nonzero $`c`$; and there is $`K\in\mathbb R`$ with

```math
\bigl\|(\det g)^\gamma\,\omega^\infty_{\varepsilon'}(f(g))\bigr\|_{\mathrm{op}}\le K\,\|g\|_{2\to2}^{|C|}\qquad(g\in U(J_\varepsilon)),
```

where the operator norm is taken for the $`L^1`$ norm of $`\mathcal F_{\varepsilon'}`$.

## Proof

Write $`\pi(g)=(\det g)^\gamma\,\omega^\infty_{\varepsilon'}(f(g))`$, $`W=\mathbb C^C`$, $`\mu=\mu_C`$, $`\varphi^\circ=\varphi^\circ_\infty`$ and $`\varrho=\varrho_{\varepsilon'}`$. Taking determinants in $`g^*J_\varepsilon g=J_\varepsilon`$ gives $`|\det g|=1`$. So $`\chi(g)=(\det g)^\gamma`$ is a continuous character of modulus one (for $`\gamma<0`$, use continuity of inversion on $`\mathbb C^\times`$). By the definition of the [Weil representation](../definitions/grh_real_weil.md), for $`u\in U(J_{\varepsilon'})`$ and $`c\in\mathcal F_{\varepsilon'}`$,
```math
\omega^\infty_{\varepsilon'}(u)c=\Delta(u)\int_Wc(y)\,\varrho(uy)\varphi^\circ\,d\mu(y),\qquad\Delta(u)=\overline{\det d_u}.
```
Each Heisenberg operator preserves the $`L^1`$ norm, since $`|\beta|=1`$ and Lebesgue measure is translation invariant. Moreover $`y\mapsto\varrho(y)\varphi^\circ`$ is continuous into $`\mathcal F_{\varepsilon'}`$, because $`(\varrho(y)\varphi^\circ)(z)=\beta(y,z)\varphi^\circ(z-y)`$ depends continuously on $`y`$ and, for $`y`$ in a bounded set, is dominated by a fixed Gaussian.

**Strong continuity.** Since $`W=\mathbb C^C`$ is a second-countable topological abelian group with its Borel $`\sigma`$-algebra and the [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_{\varepsilon'}`$ is the vacuum model of the real Heisenberg datum on $`W`$ for $`\mu`$ and the Gaussian vacuum $`\varphi^\circ`$, part 1 of [completeness of the vacuum model](grh_weil_model_complete_schwartz_bruhat.md) shows that $`\mathcal F_{\varepsilon'}`$ is complete for its $`L^1`$ norm. Fix $`c\in\mathcal F_{\varepsilon'}`$. For every $`v\in U(J_{\varepsilon'})`$, the map $`y\mapsto\varrho(vy)\varphi^\circ`$ is continuous from the separable space $`W`$ into $`\mathcal F_{\varepsilon'}`$, so it is Borel measurable with separable image and hence strongly measurable. Because $`c`$ is $`\mu`$-integrable, the scalar function $`y\mapsto c(y)`$ is almost-everywhere measurable, so $`y\mapsto c(y)\,\varrho(vy)\varphi^\circ`$ is almost-everywhere strongly measurable into the Banach space $`\mathcal F_{\varepsilon'}`$. Since each Heisenberg operator preserves the $`L^1`$ norm, $`\|c(y)\,\varrho(vy)\varphi^\circ\|_1=|c(y)|\,\|\varphi^\circ\|_1`$, which is $`\mu`$-integrable because $`c`$ and $`\varphi^\circ`$ are integrable. Thus $`y\mapsto c(y)\,\varrho(vy)\varphi^\circ`$ is Bochner integrable in $`\mathcal F_{\varepsilon'}`$ for every $`v\in U(J_{\varepsilon'})`$. Since $`U(J_{\varepsilon'})`$ is metrizable, it suffices to consider a sequence $`u_k\to u`$. For each $`y`$ we have $`\varrho(u_ky)\varphi^\circ\to\varrho(uy)\varphi^\circ`$ in norm, so $`c(y)\,\varrho(u_ky)\varphi^\circ\to c(y)\,\varrho(uy)\varphi^\circ`$ in $`\mathcal F_{\varepsilon'}`$, with uniform integrable majorant $`\|c(y)\,\varrho(u_ky)\varphi^\circ\|_1=|c(y)|\,\|\varphi^\circ\|_1`$. By dominated convergence for Bochner integrals in $`\mathcal F_{\varepsilon'}`$, the integrals converge. Since $`u\mapsto\overline{\det d_u}`$ is continuous, $`u\mapsto\omega^\infty_{\varepsilon'}(u)c`$ is continuous. Composing with the continuous map $`f`$ and multiplying by the continuous scalar $`\chi(g)`$ shows that $`g\mapsto\pi(g)c`$ is continuous.

**Invariance and Hermitian symmetry.** The form $`\langle\cdot,\cdot\rangle_{\mathcal F}`$ is the [model sesquilinear form](../definitions/grh_model_inner.md) of the vacuum model $`\mathcal F_{\varepsilon'}`$, and $`\omega^\infty_{\varepsilon'}`$ is the Weil representation of a multiplier action with trivial cocycle. By [invariance of the model form](grh_model_inner_weil_rep.md) and $`|\chi(g)|=1`$,
```math
\langle\pi(g)c,\pi(g)c'\rangle_{\mathcal F}=|\chi(g)|^2\,\langle\omega^\infty_{\varepsilon'}(f(g))c,\omega^\infty_{\varepsilon'}(f(g))c'\rangle_{\mathcal F}=\langle c,c'\rangle_{\mathcal F}.
```
Hermitian symmetry is [conjugate symmetry of the model form](grh_conj_model_inner.md).

**Positive definiteness.** We have $`\langle c,c\rangle_{\mathcal F}=\int_W|c|^2\,d\mu`$, a nonnegative real number. If it vanishes, then $`c=0`$ almost everywhere, and the reproducing identity $`c(x)=\int_Wc(y)\beta(y,x)\varphi^\circ(x-y)\,d\mu(y)`$ gives $`c(x)=0`$ for every $`x`$. Hence $`\mathrm{Re}\langle c,c\rangle_{\mathcal F}>0`$ for $`c\ne0`$.

**Growth bound.** For $`u\in U(J_{\varepsilon'})`$ and $`c\in\mathcal F_{\varepsilon'}`$, the norm bound for Bochner integrals gives
```math
\Bigl\|\int_Wc(y)\,\varrho(uy)\varphi^\circ\,d\mu(y)\Bigr\|_1\le\int_W|c(y)|\,\|\varrho(uy)\varphi^\circ\|_1\,d\mu(y)=\|\varphi^\circ\|_1\,\|c\|_1 .
```
We claim that $`|\Delta(u)|=|\det d_u|\le\|u\|_{2\to2}^{|C|}`$. If $`C`$ is empty, then $`|C|=0`$ and the submatrix $`d_u`$ is empty, so $`|\det d_u|=1=\|u\|_{2\to2}^{0}`$ (with exponent $`0`$ giving $`1`$ even when $`\|u\|_{2\to2}=0`$). If $`C`$ is nonempty, then $`J_{\varepsilon'}`$ is a unitary matrix on the nonzero space $`\mathbb C^C`$, so $`\|J_{\varepsilon'}\|_{2\to2}=1`$; from $`u^*J_{\varepsilon'}u=J_{\varepsilon'}`$ and $`\|u^*\|_{2\to2}=\|u\|_{2\to2}`$ we get $`1=\|J_{\varepsilon'}\|_{2\to2}\le\|u\|_{2\to2}^2`$, hence $`\|u\|_{2\to2}\ge1`$. The block $`d_u`$ is a compression of $`u`$ of size $`r\le|C|`$, so $`\|d_u\|_{2\to2}\le\|u\|_{2\to2}`$ and $`|\det d_u|\le\|d_u\|_{2\to2}^{r}\le\|u\|_{2\to2}^{r}\le\|u\|_{2\to2}^{|C|}`$ (since $`0\le d_u^*d_u\le\|d_u\|_{2\to2}^2 I_r`$ gives $`|\det d_u|^2\le\|d_u\|_{2\to2}^{2r}`$ and $`\|u\|_{2\to2}\ge1`$). In either case, $`\|\omega^\infty_{\varepsilon'}(u)\|_{\mathrm{op}}\le\|\varphi^\circ\|_1\,\|u\|_{2\to2}^{|C|}`$. Applying this with $`u=f(g)`$, and using $`|\chi(g)|=1`$ and $`0\le\|f(g)\|_{2\to2}\le a\|g\|_{2\to2}`$ (noting that when $`|C|=0`$, every $`0`$-th power equals $`1`$),
```math
\|\pi(g)\|_{\mathrm{op}}\le\|\varphi^\circ\|_1\,\|f(g)\|_{2\to2}^{|C|}\le\|\varphi^\circ\|_1\,a^{|C|}\,\|g\|_{2\to2}^{|C|} .
```
So $`K=\|\varphi^\circ\|_1a^{|C|}`$ works; it is finite because the Gaussian is integrable. Together these are the conditions of a [unitary representation with growth exponent](../definitions/grh_is_unitary_rep_2.md) $`|C|`$.

## Formalization

```lean
/-- For a continuous homomorphism f: U(ε) → U(ε′) with ‖f(g)‖ ≤ a‖g‖, ε′ indexed by C, the Fock
representation g ↦ det(g)^γ ω(f(g)) is strongly continuous, of norm O(‖g‖^{|C|}), and
preserves the positive definite hermitian form ∫ c̄c′. -/
lemma isUnitaryRep_detTwist {a} (hn : ∀ {g}, ‖(f g).1.1‖ ≤ a * ‖g.1.1‖) (hf : Continuous f := by
  rw [continuous_U_iff_matrix]; fun_prop [kroneckerMap]) : IsUnitaryRep (Fintype.card C) (detTwist f
  γ) realInner
```

---
type: lemma
title: "Finite Schrödinger expansions of Schwartz–Bruhat functions"
status: draft
source:
  kind: note
depends_on: [grh_mem_of_cosets, grh_schrodinger_act_schrodinger_act, grh_schrodinger_act_idem, grh_schrodinger_act_star, grh_psi0_congr, grh_mem_std_lattice_iff_psi0, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_is_schwartz_bruhat_2, grh_schrodinger_comb, grh_std_lattice_2, grh_weil_data, grh_std_lattice_psi0, grh_schrodinger_act, grh_lattice_measure, grh_integral_box_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_schrodingerComb_eq"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "218-230"
  statement_hash: "592e6ffc1d04"
  proof_hash: "0c93591933d8"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, and let $`n`$ be a finite index set. Let $`S`$ be a set of finite places of $`E`$ with $`S\cap\overline S=\varnothing`$. Write $`A=\mathbb A_{E,f}`$, $`V=A^n`$, and let $`\widehat{\mathcal O}_E^{\,n}`$ be the [standard lattice](../definitions/grh_std_lattice_2.md), where $`\widehat{\mathcal O}_E`$ is the subring of adeles integral at every finite place. Let $`e_S`$ be the idempotent adele with component $`1`$ on $`S`$ and $`0`$ elsewhere. Let $`\Lambda_S=\{x\in V:e_Sx\in\widehat{\mathcal O}_E^{\,n}\}`$ be the integral box and let $`\mathbf 1_{\Lambda_S}`$ be its indicator, viewed as a complex-valued function.

Let $`\Phi:V\to\mathbb C`$ and fix [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Write $`\psi_0(u)=\psi_f(j\alpha\overline\alpha u)`$ for the resulting [additive character](../definitions/grh_std_lattice_psi0.md), where $`\psi_f`$ is the standard finite adelic additive character and $`j,\alpha`$ come from the Weil data. For $`y\in V`$, the [Schrödinger operator](../definitions/grh_schrodinger_act.md) $`\sigma_S(y)`$ is given by

```math
(\sigma_S(y)F)(x)=\psi_0\!\left(\tfrac12\,\overline y\cdot e_S(2x+y)\right)F(x+y),
```

where the bar denotes the adelic involution, applied coordinatewise to vectors, and $`a\cdot c=\sum_{i\in n}a_i c_i`$.

Suppose $`\Phi`$ is [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`S`$, meaning that $`\Phi(e_Sx)=\Phi(x)`$ for every $`x\in V`$, that $`\Phi`$ is locally constant, and that there exists a compact set $`C\subseteq V`$ with $`e_Sx\in C`$ whenever $`\Phi(x)\ne 0`$. Then there exists a finitely supported coefficient function $`c:V\to\mathbb C`$ such that

```math
\Phi=\sum_{y\in\mathrm{supp}(c)}c(y)\,\sigma_S(y)\mathbf 1_{\Lambda_S}.
```

## Proof

Let $`R`$ be the range of the [Schrödinger combination map](../definitions/grh_schrodinger_comb.md) $`C^{\mathrm{Sch}}_S`$. This is a complex linear subspace of the space of functions $`V\to\mathbb C`$. By the definition of the map, the coefficient function supported at $`y`$ with value $`1`$ maps to $`\sigma_S(y)\mathbf 1_{\Lambda_S}`$, and the general image is the finite sum in the statement.

By [the coset criterion for membership of a Schwartz–Bruhat function in a subspace](grh_mem_of_cosets.md), it suffices to show that the function $`x\mapsto \mathbf 1_{\Lambda_S}(t^{-1}(x-z))`$ belongs to $`R`$ for every $`t\in A^\times`$ with $`t\in\widehat{\mathcal O}_E`$ and every $`z\in V`$. Indeed, at each point where $`\Phi`$ is nonzero, choose the whole space $`V`$ as the neighbourhood in that lemma. Its condition that the $`S`$-projections of points in the coset lie in this neighbourhood then holds for every such $`t`$ and $`z`$.

Fix $`t`$ and $`z`$. Let $`B=\{r\in V:\overline{t^{-1}}r\in \widehat{\mathcal O}_E^{\,n}\}`$. The standard lattice $`\widehat{\mathcal O}_E^{\,n}`$ is compact and open. Multiplication by $`\overline{t^{-1}}`$ is continuous, so $`B`$ is an open additive subgroup. Since $`\widehat{\mathcal O}_E^{\,n}`$ is compact and $`B`$ is an open subgroup, the quotient $`Q=\widehat{\mathcal O}_E^{\,n}/(\widehat{\mathcal O}_E^{\,n}\cap B)`$ is finite. Choose a representative $`r_q\in \widehat{\mathcal O}_E^{\,n}`$ of each $`q\in Q`$. Write $`\mu_f`$ for the [additive Haar measure](../definitions/grh_lattice_measure.md) on $`V`$ with $`\mu_f(\widehat{\mathcal O}_E^{\,n})=1`$. Consider

```math
G=\mu_f(\widehat{\mathcal O}_E^{\,n}\cap B)\sum_{q\in Q}\sigma_S(-e_Sz)\,\sigma_S\bigl(-\overline{e_S}\,\overline{t^{-1}}r_q\bigr)\mathbf 1_{\Lambda_S}.
```

By the [composition law for the Schrödinger operators](grh_schrodinger_act_schrodinger_act.md) and the disjointness of $`S`$ and $`\overline S`$, each composition $`\sigma_S(a)\sigma_S(d)\mathbf 1_{\Lambda_S}`$ in the sum is a complex scalar multiple of $`\sigma_S(a+d)\mathbf 1_{\Lambda_S}`$. Thus $`G\in R`$.

By part 2 of [completeness of the vacuum model and Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md), the function $`\mathbf 1_{\Lambda_S}`$ is Schwartz–Bruhat above $`S`$. Moreover, for any Schwartz–Bruhat function $`\Psi`$ above $`S`$ and any $`y\in V`$, the function $`x\mapsto\Psi(x+y)`$ is Schwartz–Bruhat above $`S`$ by part 3 of [the same result](grh_weil_model_complete_schwartz_bruhat.md); since $`\psi_0`$ is trivial on the open subgroup $`\widehat{\mathcal O}_E`$ (by [invariance](grh_psi0_congr.md) of $`\psi_0`$ under integral adeles and conjugate sums with $`b=0`$ and trace-term parameter $`0`$), $`\psi_0`$ is locally constant, so the phase factor $`x\mapsto\psi_0\!\left(\tfrac12\,\overline y\cdot e_S(2x+y)\right)`$ is locally constant and invariant under $`x\mapsto e_Sx`$ (as $`e_S^2=e_S`$), and multiplying $`x\mapsto\Psi(x+y)`$ by it preserves the Schwartz–Bruhat property (keeping the $`S`$-parts of the nonzero set inside the same compact set). Consequently [the translation formula for the part supported](grh_schrodinger_act_idem.md) on $`S`$ applies to the outer operator $`\sigma_S(-e_Sz)`$, which acts by translation by $`-z`$. For the inner operator, [the action of the component at the conjugate places](grh_schrodinger_act_star.md) gives

```math
\bigl(\sigma_S(-e_Sz)\,\sigma_S(-\overline{e_S}\,\overline{t^{-1}}r_q)\mathbf 1_{\Lambda_S}\bigr)(x+z)
=\mathbf 1_{\Lambda_S}(x)\,\psi_0\!\left(-t^{-1}\overline{r_q}\cdot e_Sx\right)
=\mathbf 1_{\Lambda_S}(x)\,\psi_0\!\left(\overline{t^{-1}e_Sx}\cdot r_q\right).
```

For the last equality, the first character argument is the negative of the conjugate of the second, and conjugation acts as negation on $`\psi_0`$: applying [invariance](grh_psi0_congr.md) of $`\psi_0`$ under integral adeles and conjugate sums with $`b=0`$ and $`o=0`$ gives $`\psi_0(u+\overline u)=\psi_0(0)=1`$, so additivity of $`\psi_0`$ yields $`\psi_0(\overline u)=\psi_0(-u)=\psi_0(u)^{-1}`$ and hence $`\psi_0(-\overline u)=\psi_0(u)`$.

Suppose first that $`x\in \Lambda_S`$, so $`e_Sx\in \widehat{\mathcal O}_E^{\,n}`$ and $`\mathbf 1_{\Lambda_S}(x)=1`$. Put $`F_x(r)=\psi_0(\overline{t^{-1}e_Sx}\cdot r)`$ for $`r\in V`$. If $`r,s\in \widehat{\mathcal O}_E^{\,n}`$ and $`s-r\in B`$, then $`\overline{t^{-1}}(s-r)\in \widehat{\mathcal O}_E^{\,n}`$. Applying the integrality of the conjugate dot product on the standard lattice to this vector and $`e_Sx`$ gives

```math
\overline{t^{-1}e_Sx}\cdot(s-r)
=\overline{e_Sx}\cdot\bigl(\overline{t^{-1}}(s-r)\bigr)
\in\widehat{\mathcal O}_E.
```

Thus the [invariance](grh_psi0_congr.md) of $`\psi_0`$ under integral adeles and conjugate sums, with its trace-term parameter equal to zero, gives $`F_x(s)=F_x(r)`$. The function is therefore constant on each coset of $`\widehat{\mathcal O}_E^{\,n}\cap B`$ in $`\widehat{\mathcal O}_E^{\,n}`$. Partitioning the compact open subgroup $`\widehat{\mathcal O}_E^{\,n}`$ into the finitely many disjoint open cosets $`r_q+(\widehat{\mathcal O}_E^{\,n}\cap B)`$ ($`q\in Q`$), each of which has $`\mu_f`$-measure $`\mu_f(\widehat{\mathcal O}_E^{\,n}\cap B)`$ by translation invariance of $`\mu_f`$ and on which $`F_x`$ takes the constant value $`F_x(r_q)`$, yields

```math
G(x+z)=\mu_f(\widehat{\mathcal O}_E^{\,n}\cap B)\sum_{q\in Q}F_x(r_q)=\int_{\widehat{\mathcal O}_E^{\,n}}\psi_0\!\left(\overline{t^{-1}e_Sx}\cdot r\right)\,d\mu_f(r).
```

To evaluate this integral, put $`a=t^{-1}e_Sx\in V`$, so that $`F_x(r)=\psi_0(\overline{a}\cdot r)`$, and write $`I=\int_{\widehat{\mathcal O}_E^{\,n}}F_x(r)\,d\mu_f(r)`$. Because $`r\mapsto\overline{a}\cdot r`$ is additive and $`\psi_0`$ is an additive character, $`F_x(r+r')=F_x(r)F_x(r')`$ for all $`r,r'\in V`$. Note also that $`F_x`$ is integrable on $`\widehat{\mathcal O}_E^{\,n}`$, being constant on the finitely many open cosets of $`\widehat{\mathcal O}_E^{\,n}\cap B`$ with $`\mu_f(\widehat{\mathcal O}_E^{\,n})=1<\infty`$. If $`F_x(r)=1`$ for every $`r\in\widehat{\mathcal O}_E^{\,n}`$, then since $`\widehat{\mathcal O}_E^{\,n}`$ is open (hence Borel measurable) and $`\mu_f(\widehat{\mathcal O}_E^{\,n})=1`$ by the normalization of the [additive Haar measure](../definitions/grh_lattice_measure.md), we have $`I=\int_{\widehat{\mathcal O}_E^{\,n}}1\,d\mu_f(r)=\mu_f(\widehat{\mathcal O}_E^{\,n})=1`$. Otherwise, choose $`m\in\widehat{\mathcal O}_E^{\,n}`$ with $`F_x(m)\ne 1`$. Because $`\mu_f`$ is a translation-invariant Borel measure and translation by $`m\in\widehat{\mathcal O}_E^{\,n}`$ preserves $`\widehat{\mathcal O}_E^{\,n}`$,

```math
F_x(m)\,I=\int_{\widehat{\mathcal O}_E^{\,n}}F_x(m)F_x(r)\,d\mu_f(r)=\int_{\widehat{\mathcal O}_E^{\,n}}F_x(m+r)\,d\mu_f(r)=\int_{\widehat{\mathcal O}_E^{\,n}}F_x(r)\,d\mu_f(r)=I,
```

which forces $`I=0`$. Next, for every $`r\in V`$, we have $`\overline{\overline{r}\cdot a}=\overline{a}\cdot r`$, so the identity $`\psi_0(\overline u)=\psi_0(-u)=\psi_0(u)^{-1}`$ established above gives

```math
F_x(r)=\psi_0(\overline{a}\cdot r)=\psi_0\!\left(\overline{\overline{r}\cdot a}\right)=\psi_0(-\overline{r}\cdot a)=\psi_0(\overline{r}\cdot a)^{-1}.
```

Hence $`F_x(r)=1`$ if and only if $`\psi_0(\overline{r}\cdot a)=1`$. Applying [self-duality of the standard finite adelic lattice](grh_mem_std_lattice_iff_psi0.md) to $`a\in\mathbb A_{E,f}^{\,n}`$ (all of whose hypotheses—the CM number field $`E`$ with its CM type, the Weil datum $`\mathcal W_E`$, and the finite index set $`n`$—match our setting) shows that $`F_x(r)=1`$ for all $`r\in\widehat{\mathcal O}_E^{\,n}`$ if and only if $`a\in\widehat{\mathcal O}_E^{\,n}`$. Because $`e_S(t^{-1}x)=t^{-1}e_Sx=a`$ by commutativity of $`A`$, we have $`a\in\widehat{\mathcal O}_E^{\,n}`$ if and only if $`t^{-1}x\in\Lambda_S`$. Combining this with the evaluation of $`I`$ gives $`G(x+z)=I=\mathbf 1_{\widehat{\mathcal O}_E^{\,n}}(t^{-1}e_Sx)=\mathbf 1_{\Lambda_S}(t^{-1}x)`$.

If $`x\notin \Lambda_S`$, then every term in $`G(x+z)`$ vanishes because $`\mathbf 1_{\Lambda_S}(x)=0`$. Also, $`t^{-1}x\in \Lambda_S`$ would give $`t^{-1}e_Sx\in \widehat{\mathcal O}_E^{\,n}`$ and hence $`e_Sx=t(t^{-1}e_Sx)\in \widehat{\mathcal O}_E^{\,n}`$, since the standard lattice is closed under integral scalar multiplication and $`t\in\widehat{\mathcal O}_E`$. This contradicts $`x\notin \Lambda_S`$, so $`\mathbf 1_{\Lambda_S}(t^{-1}x)=0`$ in this case as well.

We have proved $`G(x+z)=\mathbf 1_{\Lambda_S}(t^{-1}x)`$ for all $`x\in V`$. Translation by $`z`$ is bijective, so $`G`$ is the required coset indicator. Since $`G\in R`$, the reduction by the coset criterion gives $`\Phi\in R`$, yielding the finitely supported coefficient function.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L218-L230)

```lean
/-- If S is disjoint from S̄, every Schwartz–Bruhat function Ψ above S is a finite linear
combination of the functions `schrodingerAct` S y applied to the indicator of the vectors integral
on S. -/
lemma _root_.Space.exists_schrodingerComb_eq (h : IsSchwartzBruhat S Φ) :
  Φ ∈ (schrodingerComb S).range := mem_of_cosets _ fun _ _ ↦ ⟨_, univ_mem, fun t z ht _ ↦ by
  let B := comap (star t⁻¹.1 • .id _) (by continuity) ⟨stdLattice E n, isOpen_stdLattice⟩
  have := fintypeOfIndexNeZero (isCompact_stdLattice.relIndex_ne_zero_add B.2)
  refine (funext ((add_right_surjective z).forall.2 fun x ↦ ?_)).symm.subst (smul_mem _ ?_ (sum_mem
    (t := @.univ _ this) fun q _ ↦ (schrodingerAct_schrodingerAct hS (idem S • -z) (star (idem S) •
    -(star t⁻¹.1 • q.out)) _).symm.subst ⟨_, Finsupp.lsum_single ℕ ..⟩))
  simp only [↓schrodingerAct_idem, schrodingerAct_star, *, psi₀_star, star_dotProduct (-_)]
  by_cases hx : x ∈ integralBox n S
  simpa [*, -smul_smul, mul_left_comm] using! (integral_psi₀_stdLattice (idem S • t⁻¹.1 • x) ▸
    setIntegral_eq_finsum isCompact_stdLattice B.2 fun _ _ h ↦
    psi₀_congr 0 (dot_mem h hx) (by aesop) :)
  simpa [*] using! (smul_mem_stdLattice ht).mt (by simpa [mul_left_comm t.1])⟩
```

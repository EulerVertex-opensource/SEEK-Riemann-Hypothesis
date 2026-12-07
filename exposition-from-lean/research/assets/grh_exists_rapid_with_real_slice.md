---
type: lemma
title: "A rapid Fock vector with prescribed real slices and a normalized opposite slice"
status: draft
source:
  kind: note
depends_on: [grh_zero_term_integrated, grh_mixed_term_integrated, grh_is_adapted_hom_source, grh_eq_of_integrated_zero_term_eq, grh_integrated_integrated, grh_gap_exists_section, grh_exists_has_fund_domain_to_adele, grh_gap_tsum_enorm_mixed_term_le, grh_gap_zero_term_congr, grh_zero_term_apply, grh_gap_has_sum_theta_mixed_term, grh_data_ext, grh_gram_at_point_eq_map]
uses_definitions: [grh_space_2, grh_is_rapid_datum, grh_real_slice, grh_real_weil, grh_real_measure, grh_integrated, grh_vacuum_measure, grh_adapted_hom_basis, grh_adelic_sum, grh_real_coord, grh_weil_data, grh_pair_fock, grh_space_hom, grh_lattice_measure, grh_heis_rep, grh_splitting_zero_term, grh_adelic_heis, grh_raw_theta, grh_space_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_rapid_with_realSlice"
  module: "New.Exchange.RealPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/RealPair.lean"
  lines: "19-35"
  statement_hash: "fe680fc10983"
  proof_hash: "816a92264765"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with fixed [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,a,b,m`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`r:m\to\mathbb Z^\times`$ be sign functions, and let $`X\in\mathrm{Space}(E,m,r)`$ and $`W_1\in\mathrm{Space}(E,n,s)`$ be adelically framed Hermitian spaces. Let $`D`$ be a splitting of $`X`$ over $`W_1`$ with isotropic frames indexed by $`b`$. Assume that $`D`$ is base-adapted, so its joined adelic frame $`(\ell_{\mathbb A},k_{\mathbb A},i_{\mathbb A})`$ has orthonormal columns at every infinite place and integral entries at every finite place. Write $`D^{\mathrm{op}}`$ for the splitting obtained by exchanging the isotropic frames and keeping the embedding of $`W_1`$.

Fix $`t':a\to\mathbb Z^\times`$ and $`V'\in\mathrm{Space}(E,a,t')`$. For $`q=r,s`$, write $`\mathcal F_{q,t'}`$ for the [Fock space of the pair](../definitions/grh_pair_fock.md) with sign $`t'(i)q(j)`$ at $`(w,(i,j))`$, where $`w`$ is an infinite place of $`E`$, $`i\in a`$, and $`j`$ is in the index set of $`q`$. Put $`U=\mathbb C^{V_E^\infty\times(a\times b)}`$. For $`x\in U`$, let $`S_D(x):\mathcal F_{r,t'}\to\mathcal F_{s,t'}`$ be the slice in the mixed model of the splitting $`\mathrm{Hom}(D,V')`$ induced on $`\mathrm{Hom}(X,V')`$, adapted at the group identity in the basis $`(x_{V'}^{-1})^*\otimes I_b`$, where $`x_{V'}`$ is the adelic frame of $`V'`$. A Fock vector is rapid if all its weighted $`L^1`$ integrals with weights $`(1+\|z\|_\infty)^N`$, $`N\in\mathbb N`$, are finite for the Fock measure $`\pi^{-d}`$ times Lebesgue measure in complex dimension $`d`$.

Let $`\tau:U\to\mathbb R`$ be smooth over $`\mathbb R`$, and let $`v\in\mathcal F_{s,t'}`$ be rapid. Assume that $`\tau`$ has compact support and is pointwise nonnegative. Given $`y\in U`$ with $`\tau(y)\ne0`$, there exist $`\kappa\in\mathbb C`$ and a rapid $`\Lambda\in\mathcal F_{r,t'}`$ such that

```math
S_{D^{\mathrm{op}},V'}(0)\Lambda=v,
\qquad
S_D(x)\Lambda=(\tau(x)\kappa)\cdot\omega^\infty(1)v
\quad\text{for every }x\in U.
```

Here $`S_{D^{\mathrm{op}},V'}`$ is the [archimedean slice operator](../definitions/grh_real_slice.md), and the zero in the first equality is the zero $`a\times b`$ adelic matrix. In the second equality, $`\tau(x)`$ is viewed as a complex scalar and $`\omega^\infty(1)`$, the [Fock-model Weil representation](../definitions/grh_real_weil.md) for the signs of $`\mathcal F_{s,t'}`$ at the identity, is the identity on $`\mathcal F_{s,t'}`$.

## Proof

Put $`p=a\times b`$ and let $`\mu_\infty=\mu_{V_E^\infty\times p}`$ be the [normalized Lebesgue measure](../definitions/grh_real_measure.md) on $`U`$. The integral $`m_\tau=\int_U\tau\,d\mu_\infty`$ is finite by continuity and compact support. Since $`\tau(y)>0`$, continuity bounds $`\tau`$ below by a positive constant on a nonempty open neighborhood of $`y`$. Haar measure gives that neighborhood positive measure, so $`m_\tau>0`$. Choose $`\kappa=m_\tau^{-1}`$ in $`\mathbb C`$. The function $`x\mapsto\tau(x)\kappa`$ is smooth over $`\mathbb R`$ and compactly supported. Apply [the existence of sections with prescribed slices in the mixed model](grh_gap_exists_section.md) to this function and the constant unitary-group map with value $`1`$, whose matrix entries are smooth. Because $`v`$ is rapid, this gives a rapid $`\Lambda`$ with the required slices $`S_D(x)\Lambda`$. The monoid-homomorphism law for $`\omega^\infty`$ makes these slices equal to $`\tau(x)\kappa v`$.

Write $`X_*=\mathrm{Hom}(X,V')`$ and $`W_*=\mathrm{Hom}(W_1,V')`$ for the [Hom spaces](../definitions/grh_space_hom.md) with their adelic frames. Let $`H`$ and $`H'`$ be the splittings induced by $`D`$ and $`D^{\mathrm{op}}`$, respectively, on these spaces. The opposite splitting is base-adapted, and [adaptedness of the splitting induced on the source of a Hom space](grh_is_adapted_hom_source.md) gives adaptedness for both induced splittings at the identity with the same basis $`T=(x_{V'}^{-1})^*\otimes I_b`$. Denote the [integrated archimedean Heisenberg actions](../definitions/grh_integrated.md) on the adelic Banach models by $`I_{X_*}(\xi)`$ and $`I_{W_*}(\xi)`$. Write $`e_X,e_W`$ for the corresponding Fock vacua and $`P=I_{X_*}(e_X)`$ for the real vacuum projection. Let $`Z`$ be the zero-term map for $`H'`$ and $`M(z)`$ the mixed-term map for $`H`$ at $`z\in\mathbb A_E^p`$.

Set $`u=S_{D^{\mathrm{op}},V'}(0)\Lambda`$. By the definition of the archimedean slice, $`u`$ is the slice at zero in the adapted mixed model of $`H'`$. Since [integrated zero terms determine the Fock vector](grh_eq_of_integrated_zero_term_eq.md), it suffices to show $`I_{W_*}(u)Z(Pf)=I_{W_*}(v)Z(Pf)`$ for every $`f\in\mathcal S(X_*)`$. Fix such an $`f`$. By the [zero term of an integrated Heisenberg action](grh_zero_term_integrated.md) for $`H'`$, the left side is $`Z(I_{X_*}(\Lambda)f)`$.

Let $`A=\mathbb A_E^p`$ with its standard product Haar measure $`\mu`$, and identify $`\Gamma=E^p`$ with its diagonal image in $`A`$. Since $`E`$ is totally complex and $`p`$ is finite, the $`p`$-fold product of the [volume-one adelic fundamental domain](grh_exists_has_fund_domain_to_adele.md) gives a measurable fundamental domain $`\mathcal D\subseteq A`$ for $`\Gamma`$ of measure $`\mu(\mathcal D)=1`$, contained in a compact set. Hence the quotient $`A/\Gamma`$ is compact, and the quotient projection $`\pi:A\to A/\Gamma`$ pushes $`\mu|_{\mathcal D}`$ forward to a Borel probability measure on $`A/\Gamma`$. For any Borel set $`S\subseteq A/\Gamma`$ and any $`a\in A`$, partitioning $`\pi^{-1}(S-\pi(a))\cap\mathcal D`$ according to the unique $`\gamma\in\Gamma`$ with $`z+a+\gamma\in\mathcal D`$ and using countable additivity over $`\Gamma`$ and translation invariance of $`\mu`$ shows that $`\pi_*(\mu|_{\mathcal D})`$ is translation-invariant; by uniqueness of Haar probability measure, $`\pi_*(\mu|_{\mathcal D})=\mu_{A/\Gamma}`$.

Write $`Z_H:\mathcal S(X_*)\to\mathcal S(W_*)`$ for the [zero-term map](../definitions/grh_splitting_zero_term.md) of $`H`$, and write $`k,\ell,i`$ for the $`k`$-frame, $`\ell`$-frame, and residual inclusion of $`H`$ in standard adelic coordinates, so that $`k=x_{X_*}^{-1}(k_H)_{\mathbb A}`$, $`\ell=x_{X_*}^{-1}(\ell_H)_{\mathbb A}`$, $`i=x_{X_*}^{-1}(i_H)_{\mathbb A}x_{W_*}`$, and $`M(z)=Z_H\circ\varrho_{X_*}(\ell z)`$. Let $`J_{X_*,\mathbb A}`$ and $`J_{W_*,\mathbb A}`$ be the standard adelic forms of $`X_*`$ and $`W_*`$, and let $`\beta_{X_*}`$ and $`\beta_{W_*}`$ be the bicharacters of their [adelic Heisenberg data](../definitions/grh_adelic_heis.md). By [the adelic Gram identity](grh_gram_at_point_eq_map.md), the splitting relations of $`H`$, and the frame identity $`x_{W_*}^*(J_{W_*})_{\mathbb A}x_{W_*}=J_{W_*,\mathbb A}`$, we have

```math
\ell^*J_{X_*,\mathbb A}\ell=0,\qquad
i^*J_{X_*,\mathbb A}\ell=0,\qquad
\ell^*J_{X_*,\mathbb A}i=0,\qquad
i^*J_{X_*,\mathbb A}k=0,\qquad
i^*J_{X_*,\mathbb A}i=J_{W_*,\mathbb A}.
```

For any $`h\in\mathcal S(X_*)`$, the map $`z\mapsto M(z)h`$ is continuous, since $`Z_H`$ is bounded and $`z\mapsto\varrho_{X_*}(\ell z)h`$ is continuous by joint continuity of the [Heisenberg representation](../definitions/grh_heis_rep.md). For any $`\gamma,z\in A`$, the relation $`\ell^*J_{X_*,\mathbb A}\ell=0`$ gives $`\beta_{X_*}(\ell\gamma,\ell z)=1`$, so the Heisenberg multiplication law yields $`\varrho_{X_*}(\ell\gamma)\varrho_{X_*}(\ell z)=\varrho_{X_*}(\ell(z+\gamma))`$ and hence $`M(\gamma)(\varrho_{X_*}(\ell z)h)=M(z+\gamma)h`$. Applying the [uniform rational mixed-term bound](grh_gap_tsum_enorm_mixed_term_le.md) for $`H`$ to $`\varrho_{X_*}(\ell z)h`$ and using that Heisenberg translation preserves norms gives the following estimate for every $`z\in A`$, with $`C_H`$ the nonnegative constant supplied by the bound for $`H`$, uniform in $`h`$ and $`z`$.

```math
\sum_{\gamma\in\Gamma}\|M(z+\gamma)h\|\le C_H\|h\|.
```

Because the disjoint measurable translates $`\gamma+\mathcal D`$ ($`\gamma\in\Gamma`$) partition $`A`$ and $`\mu`$ is translation-invariant with $`\mu(\mathcal D)=1`$, Tonelli's theorem gives

```math
\int_A\|M(z)h\|\,d\mu(z)
=\sum_{\gamma\in\Gamma}\int_{\mathcal D}\|M(z+\gamma)h\|\,d\mu(z)
=\int_{\mathcal D}\sum_{\gamma\in\Gamma}\|M(z+\gamma)h\|\,d\mu(z)
\le C_H\|h\|.
```

Since $`A`$ is second countable and $`z\mapsto M(z)h`$ is continuous into the Banach space $`\mathcal S(W_*)`$, it is strongly measurable and therefore Bochner integrable on $`A`$.

By the Hom splitting formulas, $`H`$ has rational frames $`k_H=J_{V'}^{-1}\otimes(k_D^*J_X)^{\mathsf T}`$, $`\ell_H=I_a\otimes(\ell_D^*J_X)^{\mathsf T}`$, and $`i_H=I_a\otimes(J_{W_1}^{-1}i_D^*J_X)^{\mathsf T}`$. Exchanging $`k_D`$ and $`\ell_D`$ gives $`H'`$ with $`i_{H'}=i_H=i_{H^{\mathrm{op}}}`$ and $`k_{H'}=J_{V'}^{-1}\otimes(\ell_D^*J_X)^{\mathsf T}=k_{H^{\mathrm{op}}}(J_{V'}^{-1}\otimes I_b)`$. Since $`k_{H^{\mathrm{op}}}`$ is isotropic for $`J_{X_*}`$, the mutual Gram matrix $`k_{H^{\mathrm{op}}}^*J_{X_*}k_{H'}=(k_{H^{\mathrm{op}}}^*J_{X_*}k_{H^{\mathrm{op}}})(J_{V'}^{-1}\otimes I_b)`$ vanishes, so [zero-term congruence](grh_gap_zero_term_congr.md) gives $`Z=Z_{H^{\mathrm{op}}}`$.

For $`f_0`$ in $`\mathcal S(X_*)`$ or $`\mathcal S(W_*)`$ and an adelic translation parameter $`t_0`$ for the same space, write $`\widetilde{f_0}(t_0)=\theta^{\mathrm{raw}}(\varrho(t_0)f_0)`$ for evaluation by the [raw theta functional](../definitions/grh_raw_theta.md). We first establish the covariance identity $`Z_H(\varrho_{X_*}(iw)g)=\varrho_{W_*}(w)(Z_Hg)`$ for all $`w\in\mathbb A_E^{a\times n}`$ and $`g\in\mathcal S(X_*)`$. Fix any residual vector $`w_0\in\mathbb A_E^{a\times n}`$. For every $`q\in A/\Gamma`$ with coset representative $`\tilde q\in A`$, the Heisenberg multiplication law gives

```math
\widetilde{\varrho_{X_*}(iw)g}(i w_0+k\tilde q)
=\theta^{\mathrm{raw}}_{X_*}\bigl(\varrho_{X_*}(i w_0+k\tilde q)\varrho_{X_*}(iw)g\bigr)
=\beta_{X_*}(i w_0+k\tilde q,iw)\,\widetilde g\bigl(i(w_0+w)+k\tilde q\bigr).
```

Using $`i^*J_{X_*,\mathbb A}i=J_{W_*,\mathbb A}`$ and $`i^*J_{X_*,\mathbb A}k=0`$, we obtain $`(iw)^*J_{X_*,\mathbb A}(i w_0+k\tilde q)=w^*J_{W_*,\mathbb A}w_0`$, so $`\beta_{X_*}(i w_0+k\tilde q,iw)=\beta_{W_*}(w_0,w)`$ independently of $`q`$. Applying the [pointwise zero-term formula](grh_zero_term_apply.md) for $`H`$ at $`w_0`$, pulling the constant scalar $`\beta_{W_*}(w_0,w)`$ outside the Bochner integral over $`A/\Gamma`$, and applying the pointwise zero-term formula at $`w_0+w`$ gives

```math
\widetilde{Z_H(\varrho_{X_*}(iw)g)}(w_0)
=\int_{A/\Gamma}\beta_{W_*}(w_0,w)\,\widetilde g\bigl(i(w_0+w)+k\tilde q\bigr)\,d\mu_{A/\Gamma}(q)
=\beta_{W_*}(w_0,w)\,\widetilde{Z_Hg}(w_0+w)
=\widetilde{\varrho_{W_*}(w)(Z_Hg)}(w_0),
```

where the last equality uses the Heisenberg multiplication law on $`W_*`$. Since this holds for every $`w_0\in\mathbb A_E^{a\times n}`$, [extensionality by theta evaluation](grh_data_ext.md) yields $`Z_H(\varrho_{X_*}(iw)g)=\varrho_{W_*}(w)(Z_Hg)`$.

Now fix $`h\in\mathcal S(X_*)`$, $`w\in\mathbb A_E^{a\times n}`$, and $`z\in A`$. For every $`\gamma\in\Gamma`$, the Gram relations above give $`(iw+\ell z)^*J_{X_*,\mathbb A}(\ell\gamma)=0`$ and $`(\ell(z+\gamma))^*J_{X_*,\mathbb A}(iw)=0`$, so $`\beta_{X_*}(\ell\gamma,iw+\ell z)=1=\beta_{X_*}(iw,\ell(z+\gamma))`$. By the adelic Heisenberg multiplication law,

```math
\varrho_{X_*}(\ell\gamma)\varrho_{X_*}(iw+\ell z)
=\varrho_{X_*}(iw+\ell(z+\gamma))
=\varrho_{X_*}(iw)\varrho_{X_*}(\ell(z+\gamma)).
```

Applying $`Z_H`$ and the covariance identity just proved yields

```math
M(\gamma)\bigl(\varrho_{X_*}(iw+\ell z)h\bigr)
=Z_H\bigl(\varrho_{X_*}(iw)\varrho_{X_*}(\ell(z+\gamma))h\bigr)
=\varrho_{W_*}(w)\bigl(M(z+\gamma)h\bigr).
```

Since the [theta functional](../definitions/grh_space_theta.md) satisfies $`\theta=\theta^{\mathrm{raw}}\circ\varrho(0)=\theta^{\mathrm{raw}}`$ (as $`\varrho(0)`$ is the identity), we have $`\theta_{X_*}(\varrho_{X_*}(iw+\ell z)h)=\widetilde h(iw+\ell z)`$ and $`\theta_{W_*}(\varrho_{W_*}(w)M(z+\gamma)h)=\widetilde{M(z+\gamma)h}(w)`$. Applying [the theta expansion in mixed terms](grh_gap_has_sum_theta_mixed_term.md) for $`H`$ to $`\varrho_{X_*}(iw+\ell z)h`$ therefore gives

```math
\widetilde h(iw+\ell z)=\sum_{\gamma\in\Gamma}\widetilde{M(z+\gamma)h}(w).
```

Let $`\mathrm{ev}_w(u)=\widetilde u(w)=\theta^{\mathrm{raw}}_{W_*}(\varrho_{W_*}(w)u)`$, a bounded complex-linear functional on $`\mathcal S(W_*)`$. By the norm bound above, $`\sum_{\gamma\in\Gamma}|\widetilde{M(z+\gamma)h}(w)|\le\|\mathrm{ev}_w\|\,C_H\|h\|`$ uniformly in $`z\in A`$. In particular, the sum converges absolutely for every $`z`$, so shifting $`z`$ by an element of $`\Gamma`$ merely reindexes the sum; thus $`z\mapsto\widetilde h(iw+\ell z)`$ is $`\Gamma`$-periodic, and it is continuous because $`\theta^{\mathrm{raw}}_{X_*}`$ and Heisenberg translation are continuous. Since $`Z=Z_{H^{\mathrm{op}}}`$ and $`H^{\mathrm{op}}`$ has residual inclusion $`i`$ and $`k`$-frame $`\ell`$, the [pointwise zero-term formula](grh_zero_term_apply.md) gives $`\widetilde{Zh}(w)=\int_{A/\Gamma}\widetilde h(iw+\ell\tilde q)\,d\mu_{A/\Gamma}(q)`$. By $`\Gamma`$-periodicity and $`\pi_*(\mu|_{\mathcal D})=\mu_{A/\Gamma}`$, this integral equals $`\int_{\mathcal D}\widetilde h(iw+\ell z)\,d\mu(z)`$. Using the uniform bound and $`\mu(\mathcal D)=1`$, we have $`\sum_{\gamma\in\Gamma}\int_{\mathcal D}|\widetilde{M(z+\gamma)h}(w)|\,d\mu(z)\le\|\mathrm{ev}_w\|\,C_H\|h\|<\infty`$, so Fubini's theorem permits termwise integration over $`\mathcal D`$. Since the translates $`\gamma+\mathcal D`$ ($`\gamma\in\Gamma`$) partition $`A`$ and $`\mu`$ is translation-invariant,

```math
\widetilde{Zh}(w)
=\sum_{\gamma\in\Gamma}\int_{\mathcal D}\widetilde{M(z+\gamma)h}(w)\,d\mu(z)
=\int_A\widetilde{M(z)h}(w)\,d\mu(z).
```

Passing the bounded complex-linear functional $`\mathrm{ev}_w`$ through the Bochner integral and applying [extensionality by theta evaluation](grh_data_ext.md) for all $`w\in\mathbb A_E^{a\times n}`$ gives $`Z(h)=\int_A M(z)h\,d\mu(z)`$.

Apply this identity to $`h=I_{X_*}(\Lambda)f`$ and $`h=Pf`$. Since $`I_{W_*}(v)`$ is bounded and complex-linear, it commutes with the Bochner integral. The two sides are therefore

```math
\int_{\mathbb A_E^p} M(z)I_{X_*}(\Lambda)f\,d\mu(z)
\qquad\text{and}\qquad
\int_{\mathbb A_E^p} I_{W_*}(v)M(z)Pf\,d\mu(z).
```

Set $`B=(T^{-1})^*`$, let $`\mu_f`$ be the [Haar measure normalized by the standard finite adelic lattice](../definitions/grh_lattice_measure.md) on $`\mathbb A_{E,f}^p`$, and let $`\Phi:U\times\mathbb A_{E,f}^p\to\mathbb A_E^p`$ be the underlying isomorphism of the [orthogonal sum decomposition](../definitions/grh_adelic_sum.md) $`\Sigma_1`$. By definition, the [vacuum measure](../definitions/grh_vacuum_measure.md) $`\mu_{\mathbb A}`$ is $`\Phi_*(\mu_\infty\otimes\mu_f)`$. The pushforward by the continuous additive automorphism $`B`$ is also Haar. Uniqueness of Haar measure gives $`\mu=c(B\circ\Phi)_*(\mu_\infty\otimes\mu_f)`$ for some $`0< c<\infty`$. Thus both integrals have the same change of variables $`z=B\Phi(x,z_f)`$ and the same factor $`c`$. The map $`\Phi`$ multiplies the real and finite coordinates by the respective components of the scaling idele. The [archimedean Fock coordinates](../definitions/grh_real_coord.md) $`c_\infty`$ divide the infinite components by that same scale, so $`c_\infty(\Phi(x,z_f))=x`$. Setting the infinite part of $`\Phi(x,z_f)`$ to zero gives $`\Phi(0,z_f)`$.

For the fixed $`f`$, put $`h(z_f)=M(B\Phi(0,z_f))Pf`$ and $`F(z_f)=I_{W_*}(v)h(z_f)`$. Apply the [mixed term of the integrated archimedean Heisenberg action](grh_mixed_term_integrated.md) for $`H`$ with adelic parameter $`\Phi(x,z_f)`$. It gives, for any $`\xi\in\mathcal F_{r,t'}`$,

```math
M(B\Phi(x,z_f))I_{X_*}(\xi)f=I_{W_*}(S_D(x)\xi)h(z_f).
```

For $`\xi=\Lambda`$, the slice formula and complex linearity give the first transformed integrand as $`\tau(x)\kappa F(z_f)`$. For $`\xi=e_X`$, the slice law for the vacuum gives $`S_D(x)e_X=g(x)e_W`$, where $`g(x)=\exp(-\sum_{w,j}|x_{w,j}|^2)`$. Since $`Pf=I_{X_*}(e_X)f`$, the second transformed integrand is

```math
g(x)I_{W_*}(v)I_{W_*}(e_W)h(z_f)=g(x)F(z_f).
```

Here the [composition of integrated archimedean Heisenberg operators](grh_integrated_integrated.md) gives $`I_{W_*}(v)I_{W_*}(e_W)=e_W(0)I_{W_*}(v)=I_{W_*}(v)`$.

The second transformed integrand is Bochner integrable because the original one is integrable and $`c`$ is positive and finite. Fubini gives a point $`x`$ at which $`g(x)F`$ is integrable in $`z_f`$, since $`\mu_\infty`$ is nonzero. As $`g(x)>0`$, it follows that $`F`$ is integrable. On one complex coordinate the Lebesgue integral of $`e^{-|z|^2}`$ is $`2\pi\int_0^\infty r e^{-r^2}\,dr=\pi`$. The product of these integrals against the normalized measure $`\mu_\infty`$ gives $`\int_U g\,d\mu_\infty=1`$, including the empty product. Fubini now gives the two integrals as

```math
c\,m_\tau\kappa\int_{\mathbb A_{E,f}^p}F(z_f)\,d\mu_f(z_f)
\qquad\text{and}\qquad
c\int_{\mathbb A_{E,f}^p}F(z_f)\,d\mu_f(z_f).
```

They agree because $`m_\tau\kappa=1`$. The equality holds for every $`f`$, so [integrated zero terms determine the Fock vector](./grh_eq_of_integrated_zero_term_eq.md) and $`u=v`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/RealPair.lean#L19-L35)

```lean
/-- For an adapted splitting D, τ ≥ 0 smooth, compactly supported, not identically zero, and v
rapid (`IsRapidDatum`), there
are κ in ℂ and a rapid Λ with real slices τ(x_∞)κ·v at all x, whose slice at 0 for the
opposite splitting is v. -/
lemma exists_rapid_with_realSlice {t'} (V' : Space E a t') (τ : _ → ℝ) (c :
  ContDiff ℝ ∞ τ) {v} (hv : IsRapidDatum v) (k : HasCompactSupport τ) (h : 0 ≤ τ) y (o : τ y ≠ 0) :
  ∃ κ Λ, IsRapidDatum Λ ∧ realSlice D.symm V' 0 Λ = v ∧ ∀ x,
  (isAdapted_homSource D V').mixedModel.slice x Λ = (τ x • (κ : ℂ)) • realWeil 1 v := by
  peel 1 (ofReal_ne_zero.2 (c.continuous.integral_pos_of_hasCompactSupport_nonneg_nonzero
    (μ := realMeasure _) k h o).ne').isUnit.dvd
  refine (exists_section _ (c.smul_const _) k.smul_right contDiff_const hv).imp fun _ ↦
    .imp_right fun l ↦ ⟨eq_of_integrated_zeroTerm_eq (isAdapted_homSource D.symm V') fun f ↦ ?_, l⟩
  erw [← zeroTerm_integrated, symm_homSource_zeroTerm_eq_integral,
    symm_homSource_zeroTerm_eq_integral, ← (integrated _ v).integral_comp_comm (by fun_prop),
    @isAddLeftInvariant_eq_smul _ _ _ _ _ _ _ _ volume _
    (.domSMul (μ := vacuumMeasure) (.mk (star (adaptedHomBasis b V'))))]
  simp [integral_domSMul, star, -coe_units_inv]; simp +singlePass only [mixedTerm_integrated,
    isAdapted_homSource]
  simp [(adelicSum E 1).integral_eq_integral_prod, adelicSum, realCoord.eq_unfold, l]
  repeat rw [(congrArg _ (funext (by simp; tauto))).trans (integral_prod_smul ..)]
  erw [integral_mul_const, integral_ofReal, ← this]
```

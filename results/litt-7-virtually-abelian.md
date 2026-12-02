# Integral points on virtually abelian components

Let Γ be a finitely generated group and fix a positive integer r. Write Y(Γ,r) for its complex semisimple SLᵣ character variety.

**Theorem.** If Γ is virtually abelian, one number field L suffices for all the irreducible components of Y(Γ,r): characters of actual representations into SLᵣ(𝒪_L) are Zariski dense on each component. More generally, the same conclusion holds on any component of Y(Π,r), for Π finitely generated, on which every semisimple representation has virtually abelian image. The field may depend on Π, r and the component.

For Π the fundamental group of a smooth projective complex variety, the second assertion answers [Litt Problem 7](https://www.problemsilike.com/7) on those components. The problem for general components remains open. The proof below is an exposition of the project argument. No priority claim is made.

## Parametrizing irreducible constituents

Choose a finite-index normal abelian subgroup A of Γ. For an irreducible complex representation V of dimension at most r, a common eigenvector for A exists. Its translates span V and are A-eigenvectors since A is normal. The weights form one orbit. If H is the stabilizer of one weight and W its weight space, then W is irreducible over H and V is induced from W. In particular, A acts on W by scalars.

Write k = dim W and split the abelianization of H as a free abelian group times a finite group T. Choose a character of the free factor, trivial on T, whose kth power cancels the determinant of W on that free factor. After twisting, the new representation W₀ has determinant of order dividing |T|. Its scalar restriction to A therefore has exponent dividing k|T|. There are only finitely many intermediate groups H and integers k under consideration, so a single multiple M of all these integers k|T| works for every W. Each W₀ factors through H/Aᴹ, a finite group since A is finitely generated. Thus finitely many finite-image constituents, followed by free character twists and induction, suffice. Taking direct sums gives finitely many families in rank r.

## Determinant and integrality

Each free character is parametrized by a split torus. In an induced basis the matrices are block monomial, with nonzero blocks given by a fixed finite-image matrix times a Laurent monomial in the parameters. Consequently the determinant-one equations on generators are monomial equations with roots of unity as constants. Smith normal form identifies their common zero set with a finite union of torsion translates of split subtori. Each family on such a translate determines a morphism to the character variety. The closures of these finitely many images cover it, so each irreducible component equals one of the closures.

Realize all the finite group representations over one number field. Summing the finitely many translates of a standard lattice gives a stable lattice. Over the ring of integers it is projective and is a direct sum of a free module and one fractional ideal. All the finitely many such ideals become principal in a common finite extension: if Iʰ=(a), adjoining an hth root of a gives I𝒪_L=(a¹⁄ʰ) by taking ideal valuations. In bases of these free lattices the finite group matrices and their inverses are integral.

Enlarge L to contain the torsion translations and an algebraic unit of infinite order, for example 1+√2. In split coordinates on a torus of dimension d, independent integral powers of this unit give a Zariski dense grid: a Laurent polynomial vanishing on the grid vanishes by induction on d and the one-variable root bound. Every twist takes unit values there. Induction and direct sum give matrices in SLᵣ(𝒪_L), and their characters are dense in the corresponding image closure.

## Passing to a component of a general group

For each finite-index normal subgroup N of Π, characters factoring through Π/[N,N] form a closed locus. Indeed the relations cut out a conjugation-invariant closed representation subvariety, and its affine good quotient embeds as a closed subvariety of Y(Π,r). The semisimple points in this image are precisely the stated characters. There are only countably many N. Every virtually abelian image admits such an N, by pulling back a finite-index normal abelian subgroup. An irreducible complex variety cannot be the union of countably many proper closed subvarieties. Hence one of these loci contains the entire component, which is then also a component of that locus. Apply the first assertion to the virtually abelian quotient Π/[N,N]. ∎

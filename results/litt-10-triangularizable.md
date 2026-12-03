# Minimum rank in the triangularizable class

For the fundamental group of an oriented genus-$g$ surface with $n$ punctures, consider complex representations with infinite image whose **actual conjugacy class** has finite orbit under the mapping class group. Write $t(g,n)$ for the minimum rank among triangularizable representations of this kind. In this definition the orbit is taken before semisimplification.

| Class | Minimum rank for $g\ge2$, $n\ge0$ |
| --- | --- |
| All Jordan–Hölder factors one-dimensional | $2g-1$ |
| All factors equal to one finite character | $2g+1$ |

These are the restricted minima in §4 of the project's 22 October 2026 research report. No condition on puncture monodromy is imposed. The unrestricted and semisimple minima of [Litt Problem 10](https://www.problemsilike.com/10) are separate questions. The closed-surface construction and earlier lower-bound discussion are recorded in the [original discussion](https://www.problemsilike.com/forum/thread/10).

## Attaining the bounds

For a closed surface, choose a nontrivial quadratic character $\chi$. Then $H^1(\Sigma_g,\mathbb C_\chi)$ has dimension $d=2g-2$. Choose representatives for a basis of cocycles and assemble them as a column $u$. The block matrices

```math
\rho(\gamma)=\begin{pmatrix}\chi(\gamma)I_d&u(\gamma)\\0&1\end{pmatrix}
```

multiply by the cocycle identity. The extension is nonsplit and therefore has infinite image in characteristic zero. The stabilizer of $\chi$ acts by changing the cohomology basis and adding coboundaries, both effected by conjugation. This stabilizer has finite index. Filling the punctures gives the same upper bound for every $n$. For the second row take the ordinary abelianization vector in place of $u$ and trivial diagonal action. Its dimension is $2g$, giving rank $2g+1$; a twist by the specified finite character preserves the conclusions.

## Why punctures do not lower the minimum

Take a representation of minimum rank in the chosen class. Its socle and its quotient by the socle have finite orbits and smaller rank, hence finite image. The resulting extension is nonsplit. In the triangularizable class, both endpoints are direct sums of finite characters. Here one uses rank-one finiteness for mapping-class-finite characters in positive genus: Dehn twist powers force torsion on nonseparating loops, and band sums with peripheral loops force torsion on puncture loops. After finite index all endpoint characters are fixed.

For a nonzero block of the extension with character ratio $\lambda$, the coefficient space is $V=H^1(\Sigma_{g,n},\mathbb C_\lambda)$. Write $W$ for the corresponding eigenspace from the *compactified* cyclic cover. The residue sequence gives finite monodromy on $V/W$. For nontrivial $\lambda$, middle-extension Euler characteristic gives $N=\dim W=2g-2+k$, where $k$ counts punctures with nontrivial local character. For $\lambda=1$, $N=2g$.

For $g\ge3$, a change of handle basis concentrates the handle restriction of the finite character on one coordinate. The cyclic cover is therefore trivial over a genus-two subsurface disjoint from the punctures. Looijenga’s arithmeticity criterion gives the full connected derived action on the chosen compact eigenspace, symplectic in the self-dual case and special linear otherwise. Finite scalar ambiguity does not change the dimension bound. For the trivial character the usual symplectic action works for every $g\ge2$. The punctured cohomology has no nonzero vector fixed by a finite-index stabilizer, by the rank-one coefficient case of Landesman–Litt, Theorem 7.2.1. [Looijenga](https://arxiv.org/abs/2108.12791) · [Landesman–Litt](https://arxiv.org/abs/2205.15352)

Let $M$ be the direct sum of multiplicity spaces $\operatorname{Hom}(B_j,A_i)$ for the chosen ratio. The tensor representing the extension gives a nonzero map $M^*\to V$. Its image $S$ is invariant since the actual orbit is finite and endpoint changes of basis account for the action. If $S\cap W=0$, then $S$ embeds in the finite-monodromy quotient and has fixed vectors after finite index. Thus $S$ meets $W$, and irreducibility gives $W\subset S$.

For the dimension estimate, take the algebraic stabilizer of this tensor in the product of the monodromy closure on $V$ and the endpoint change-of-basis groups. Its projection onto the monodromy closure is surjective: its image is closed and contains a dense subgroup. On identity components a simple factor of a Levi subgroup maps isogenously onto the connected simple group on $W$. Restriction to that factor is completely reducible, so $W$ occurs in the dual of a supported multiplicity block. Every nontrivial representation of that factor has dimension at least $N$. At least one endpoint of that block therefore has dimension at least $N$, and the other has dimension at least one. This proves the lower bound $N+1$ without splitting the residue sequence.

For $g=2$ the mixed-character minimum is three by the rank-two finite-orbit classification and the construction above. The single-character proof uses only the trivial coefficient space and applies already in genus two. [Biswas–Gupta–Mj–Whang](https://arxiv.org/abs/1707.00071) · [Cousin–Heu](https://arxiv.org/abs/1612.05779)

This exposition follows the project proof and its published inputs. External referee review is pending.

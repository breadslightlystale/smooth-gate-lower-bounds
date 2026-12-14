# A lower bound for elementary symmetric polynomials with arbitrary smooth gates

**AI-generated research draft for independent review · Smooth gates v0.1 · 13 December 2026**

**Can arbitrary smooth gates compute an elementary symmetric polynomial with a linear number of gates?**

For the elementary symmetric polynomial of degree n+1 on 2n variables, the proposed bounded-fan-in circuit lower bound is of order n log n / log log n, even with fixed affine operations free. Theorem 5 reaches order n log n at logarithmic nonlinear depth. The real gates require locally Hölder first derivatives with exponent strictly above one third. The separate rational-gate result requires a formal identity.

**Full proof text** · [Smooth-gates.tex](Smooth-gates.tex) ([plain text](https://raw.githubusercontent.com/breadslightlystale/smooth-gate-lower-bounds/main/Smooth-gates.tex)) · [Robust-routing.tex](Robust-routing.tex) ([plain text](https://raw.githubusercontent.com/breadslightlystale/smooth-gate-lower-bounds/main/Robust-routing.tex))

[Versioned release](https://github.com/breadslightlystale/smooth-gate-lower-bounds/releases/tag/v0.1) · [Citation](CITATION.cff) · [Research index](https://github.com/breadslightlystale)

[Paper · 7 pages](Smooth-gates.pdf) · [One-page summary](Smooth-gates-summary.pdf) · [Companion · 9 pages](Robust-routing.pdf) · [LaTeX and BibTeX](Smooth-gates-source.zip) · [Reproducible checks](Smooth-gates-supplement.zip)

[Referee brief](Smooth-gates-referee.md) · [Internal review](Smooth-gates-review.md) · [References](CITATIONS.md) · [Release notes](RELEASE-v0.1.md)

How many nonlinear gates does it take to compute one elementary symmetric polynomial when a single gate can evaluate a polynomial of any degree? The draft uses the mixed second derivatives of that one output to distinguish all permutations.

## Main claim

For $n\ge 2$, let $f=e_{n+1}$ on $2n$ variables. It sums every product of $n+1$ distinct variables. Fixed affine maps and copying are free. Each paid gate takes $k_i$ scalars and returns one scalar. Two settings are covered.

- Real gates are locally $C^{1,\alpha}$ for $\alpha>1/3$. Equality on a nonempty open set suffices.
- Rational gates over any field have unrestricted degree. Equality is a formal identity with valid denominators after substitution.

With $t=\lceil\log_2 n\rceil$ and $D=\sum_i k_i(k_i+3)/2$, the proposed bound is $n!\le(2t+1)^D$. For gates of fan-in at most two this gives a bound on the number $m$ of paid gates,

$$
m\ge \frac{\log_2(n!)}{5\log_2(2\lceil\log_2 n\rceil+1)} .
$$

At nonlinear depth $O(\log n)$, Theorem 5 strengthens the order to $\Omega(n\log n)$ for bounded fan-in. A construction over the reals matches that order. The unrestricted-depth gap is a factor of order $\log\log n$.

## Reading guide

| Sections | Purpose |
|---|---|
| 1–2 | Products of minors distinguish permutations. A linear circuit encodes mixed Hessians. |
| 3–3.1 | A cofactor identity and a cancellation give the claimed real regularity threshold. |
| 4 | A total-degree estimate at bounded nonlinear depth and the interpolation construction |
| 5 | Countably many branches, limits with Hessian control, comparisons and open cases |

The [companion](Robust-routing.pdf) allows errors when a fixed network is programmed for different permutations. Its rank and singular-value bounds count programmable scalars. Its nonlinear result counts input slots and requires a uniform Lipschitz bound on each resulting output map. The main paper is self-contained.

The real proof leaves the unrestricted $1/3$-Hölder endpoint open. A formal identity over a finite field entails more than agreement on its finite input table. No unrestricted XOR–AND lower bound or practical linear-size secret permutation construction is claimed.

## Reproduction

Check the [root manifest](SHA256SUMS) in the repository directory. Extract [the supplement](Smooth-gates-supplement.zip) and run the following inside its folder with Python 3.10 or later and NumPy installed.

~~~sh
sha256sum -c SHA256SUMS
sh replay.sh
~~~

On macOS use `shasum -a 256 -c SHA256SUMS`. Each script runs with assertions enabled. The wrapper compares the output to the included logs. The [source archive](Smooth-gates-source.zip) includes a separate manifest. With pdfLaTeX installed, run `sh build.sh` inside its folder to rebuild all three PDFs.

## Research and review

ChatGPT 6.3 Astra led the research and drafted the proofs. Further AI-assisted work prepared this release. The human coordinator has not independently verified the mathematics. This is an independent research draft. No formal verification, priority or OpenAI endorsement is claimed.

Please report proof objections, prior results and reproducibility issues through GitHub Issues. Include the version, theorem or program and the earliest step you dispute.

## Reuse

Original materials are dedicated under [CC0 1.0 Universal](LICENSE) to the extent permitted by law. Third-party materials and dependencies retain their own terms.

The linked TeX files are exact copies of the paper sources in the published archives. For a local build, use the complete source ZIP for the relevant paper. The checksums on this branch include the added files. For the original release, use the manifest at its tag.

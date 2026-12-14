# Primes with Restricted Digits: The Asymptotic Formula in Base Ten

**Xuanzhe Wang and Yao Wang**  
School of Mathematical Sciences, University of Science and Technology of China

[**Read the paper (PDF)**](preprints/Primes-with-Restricted-Digits-December-15-2026/paper.pdf) · [Download PDF](https://github.com/Yaw-Yao/primes-with-restricted-digits/raw/refs/heads/main/preprints/Primes-with-Restricted-Digits-December-15-2026/paper.pdf) · [Contents](CONTENTS.md) · [Cite this preprint](preprints/Primes-with-Restricted-Digits-December-15-2026/README.md#citation) · [Version history](history.md)

## Main result

How many primes below a power of ten omit a given decimal digit? Fix a digit $a_0 \in \{0,1,\ldots,9\}$ and put $X=10^k$. Let $\mathcal{A}(X)$ consist of the integers in $[0,X)$ whose $k$ digits, **including leading zeros**, all differ from $a_0$. There are $9^k$ such integers.

Theorem 1.1 of the preprint gives the asymptotic formula

$$
\#\{p\in\mathcal{A}(X) \mid p\text{ is prime}\}
= \kappa_{\mathcal{A}}\frac{9^k}{\log X}
+ O\left(\frac{9^k}{(\log X)^2}\right).
$$

The constant depends on which last digits remain available to primes greater than 5.

| Omitted digit | Admissible last digits coprime to 10 | $\kappa_{\mathcal{A}}$ |
| --- | ---: | ---: |
| 1, 3, 7 or 9 | 3 | $5/6$ |
| 0, 2, 4, 5, 6 or 8 | 4 | $10/9$ |

## The Type II estimate

Proposition 2.2 treats the range $X^{8/25}\leq N\leq X^{1/2}$. Summing over frequencies associated with the lower digits before applying Cauchy's inequality introduces the congruence $n_1\equiv n_2\pmod B$. In Section 5 this forces a determinant to be divisible by $B$, sharpening the simultaneous rational approximation used in the lattice count. Section 6 combines the estimate with Vaughan's identity.

## Manuscript status

[Version 1](preprints/Primes-with-Restricted-Digits-December-15-2026/) is a 12-page preprint. The authors state on page 1 that they used AI to complete the proof and that AI wrote this version under their guidance. They plan a human-written revision. This release includes the manuscript and citation details. It contains no machine-checked proof.

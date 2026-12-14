# Primes with Restricted Digits: The Asymptotic Formula in Base Ten

**Xuanzhe Wang and Yao Wang**  
School of Mathematical Sciences, University of Science and Technology of China

[**Read the paper (PDF)**](preprints/Primes-with-Restricted-Digits-December-15-2026/paper.pdf) · [Download PDF](https://github.com/Yaw-Yao/primes-with-restricted-digits/raw/refs/heads/main/preprints/Primes-with-Restricted-Digits-December-15-2026/paper.pdf) · [Contents](CONTENTS.md) · [Cite this preprint](preprints/Primes-with-Restricted-Digits-December-15-2026/README.md#citation) · [Version history](history.md)

## Main result

In 2016, James Maynard proved that, for any prescribed decimal digit, there exist infinitely many primes whose decimal expansions omit that digit. A natural question is whether one can establish an asymptotic formula for the number of primes whose decimal expansions omit a given digit.

Theorem 1.1 of the preprint gives the asymptotic formula

```math
$$
\#\{p \in \mathcal{A}\}
= \kappa_{\mathcal{A}} \frac{\#\mathcal{A}}{\log X}
+ O\left(\frac{\#\mathcal{A}}{(\log X)^2}\right).
$$
```

The constant $\kappa_{\mathcal{A}}$ depends on the greatest common divisor of $a_0$ and $10$.

<div align="center">

$$
\kappa_{\mathcal{A}} =
\begin{cases}
\displaystyle \frac{5}{6}, & \text{if } (a_0,10)=1, \\[8pt]
\displaystyle \frac{10}{9}, & \text{otherwise}.
\end{cases}
$$

| Omitted digit | Admissible last digits coprime to 10 | $\kappa_{\mathcal{A}}$ |
| :---: | :---: | :---: |
| 1, 3, 7 or 9 | 3 | $5/6$ |
| 0, 2, 4, 5, 6 or 8 | 4 | $10/9$ |

</div>

## Manuscript status

[Version 1](preprints/Primes-with-Restricted-Digits-December-15-2026/) is a preprint. WE state on page 1 that we used AI to complete the proof and  AI wrote this version under our guidance.

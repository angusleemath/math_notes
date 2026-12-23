<div align="center">

# ✦ math_notes ✦

*A little repository to store my notes as I journey through mathematics ~*

<p>
  <img src="https://img.shields.io/badge/Term-Winter%202026-7A4E75?style=flat-square&labelColor=CEC1E7" alt="Winter 2026" />
  <img src="https://img.shields.io/badge/Typeset-LaTeX-986E93?style=flat-square&labelColor=F2DFEF" alt="LaTeX" />
  <img src="https://img.shields.io/badge/Ring%20Theory-28%20pages-7A4E75?style=flat-square&labelColor=CEC1E7" alt="28 pages" />
  <img src="https://img.shields.io/badge/Status-In%20Progress-986E93?style=flat-square&labelColor=F2DFEF" alt="In Progress" />
</p>

<sub><sup>pre-studying for upcoming courses & research interests · will update as I write more stuff</sup></sub>

</div>

---

## ✧ Current Notes

### Ring Theory

> *A second text in abstract algebra following basic group theory, written in LaTeX with proofs, examples, non-examples, and intuition along the way.*

- **Read the compiled PDF:** [`Ring_Theory/main.pdf`](Ring_Theory/main.pdf)
- **LaTeX source:** [`Ring_Theory/main.tex`](Ring_Theory/main.tex)
- **Current length:** 28 pages (Sections 0 – 2.4)

---

## ✧ What's Written So Far

| Section | Topic | Status | Highlights |
| :---: | :--- | :---: | :--- |
| **0** | **Prerequisites** | ✦ Done | Intended audience & assumed background (group theory, elementary number theory, linear algebra) |
| **1** | **Introduction to Rings** | ✦ Done | Definitions, subrings, units & zero divisors, integral domains, characteristic, polynomial rings & Gauss's Lemma |
| **2** | **Ideals** | ✧ In Progress | Cosets & ideals, ideal arithmetic, quotient rings, principal ideals & PIDs |

<details open>
<summary><b>Section-by-section breakdown</b></summary>

<br>

#### `0` Prerequisites
- Background expectations: basic group theory, elementary number theory, and introductory linear algebra.

#### `1` Introduction to Rings
- **1.1 Definition of a Ring** — Ring axioms, rings with unity, commutative rings, fields, and classic examples ($\mathbb{Z}$, $\mathbb{Q}, \mathbb{R}, \mathbb{C}$, polynomial rings, $\mathbb{Z}_n / \mathbb{F}_p$, matrix rings $M_n(\mathbb{R})$).
- **1.2 Basic Properties of Rings** — Unity forcing commutativity of addition, elementary multiplication properties, and uniqueness of the multiplicative identity.
- **1.3 Subrings** — Subring Test, examples, and why commutativity is inherited while unity is not.
- **1.4 Units, Zero Divisors, and Nilpotent Elements** — Unit group $R^\times$, annihilators, nilpotent elements (and why nonzero nilpotents are zero divisors), and why zero divisors cannot be units.
- **1.5 Integral Domains** — Examples & non-examples, proof that every finite integral domain is a field, and subrings of integral domains.
- **1.6 Characteristic of a Ring** — Definition of $\operatorname{char}(R)$ and proof that integral domains have characteristic $0$ or prime $p$.
- **1.7 Polynomial Rings** — Formal polynomials $R[x]$ (including noncommutative $M_2(\mathbb{R})[x]$), primitive & irreducible polynomials, Gauss's Lemma, irreducibility in $\mathbb{Z}[x]$ vs. $\mathbb{Q}[x]$, $R$-linear independence of powers of $x$, and proving $R[x]$ is an integral domain iff $R$ is.

#### `2` Ideals
- **2.1 Cosets and Ideals** — Additive cosets, why coset multiplication requires absorption, left/right/two-sided ideals, and generated ideals $\langle a_1, \dots, a_k \rangle$.
- **2.2 Ideal Arithmetic** — Sum ($I + J$), intersection ($I \cap J$), and product ($IJ$) of ideals, closure proofs, the inclusion chain $IJ \subseteq I \cap J \subseteq I, J \subseteq I + J$, and "illegal" ideal operations (unions, set differences, naive products/quotients).
- **2.3 Quotient Rings** — Definition of $R/I$, inherited properties, and a worked computation of $\mathbb{Z}[x]/(x - 3, 2)$.
- **2.4 Principal Ideals and Principal Ideal Domains** — Commutative unital vs. general principal ideals (with group-action/orbit & normal-closure analogies), non-principal ideals like $\langle x, 2 \rangle \subseteq \mathbb{Z}[x]$, noncommutative example in $M_2(\mathbb{R})$, proofs that $\mathbb{Z}$ and $F[x]$ are PIDs, and classic examples & non-examples ($\mathbb{Z}[i]$, $\mathbb{Z}[x]$, $F[x, y]$, $\mathbb{Z}_6$).

</details>

---

<div align="center">

<sub><sup>✦ <i>more chapters & notes coming soon ~</i> ✧</sup></sub>

</div>

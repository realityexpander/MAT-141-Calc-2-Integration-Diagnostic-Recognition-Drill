# Calc 2 Integration Technique Diagnostic Quiz

An interactive, single-file web application designed to help Calculus 2 students master **pattern recognition** and **starting setups** for advanced integration problems.

Instead of grinding through long algebraic computations, this diagnostic drill trains you to quickly identify *which* technique to use and *what* the cleanest first move is across mixed integrals.

<img width="750" alt="image" src="https://github.com/user-attachments/assets/0ac033a5-dd96-489b-86ba-cedc9994adda" />


Link to live app: https://realityexpander.github.io/MAT-141-Calc-2-Integration-Diagnostic-Recognition-Drill/

Link to conversation: https://share.gemini.google/UKohas0H6Vv0
Developer Link to Conversation: https://gemini.google.com/app/2c8766bad5cf06a2?skid=273e283c-62d4-415f-9b3a-87a2f1707d41

---

## Features

- **Two-Step Diagnostic Flow**
  1. **Step 1 — Technique Identification:** Choose the optimal strategy from the 6 core categories (Algebra/Simplification, $u$-Substitution, Integration by Parts, Partial Fractions, Trig Integrals, or Trig Substitution).
  2. **Step 2 — Exact Starting Setup:** Pick the correct substitution ($u$, $dv$, trig substitution, factoring, or identity) to launch the solution cleanly.
- **14 Curated High-Yield Integrals:** Includes classic exam problems, paired look-alikes (e.g., $\int \frac{x}{\sqrt{9-x^2}}\,dx$ vs. $\int \frac{1}{\sqrt{9-x^2}}\,dx$), and common traps.
- **Crisp Math Rendering:** Powered by [KaTeX](https://katex.org/) for fast, textbook-quality LaTeX formatting.
- **Collapsible Decision Tree Cheat Sheet:** Built-in slide-over reference drawer outlining the 6-step integration checklist.
- **Live Stats & End-of-Round Breakdown:** Tracks accuracy, current streak, best streak, and performance by technique, with a **Retry Missed Only** mode.
- **Dark & Light Mode:** Toggleable theme built with Tailwind CSS.
- **Zero Build Step:** Everything (HTML, CSS, JS, and question bank) lives inside a single self-contained HTML file.

---

## Getting Started

1. Download or save `calc2_integration_quiz.html` to your computer.
2. Double-click the file to open it in any modern web browser (Chrome, Firefox, Edge, Safari).
3. *(Note: An active internet connection is required on first load to fetch Tailwind CSS, Google Fonts, and KaTeX from their CDNs.)*

---

## The 6-Step Integration Decision Tree

The quiz reinforces checking strategies in this order:

1. **Algebra / Simplification:** Split fractions, expand products, apply basic trig identities, or use polynomial long division when $\deg(\text{top}) \ge \deg(\text{bottom})$.
2. **$u$-Substitution:** Look for a function and its derivative (up to a constant factor). Always check this before trig substitution when an $x$ sits in the numerator.
3. **Integration by Parts (LIATE):** For products of unrelated function types. Pick $u$ using **L**og, **I**nverse trig, **A**lgebraic, **T**rig, **E**xponential.
4. **Partial Fractions:** For proper rational functions whose denominators factor cleanly into linear or irreducible quadratic terms.
5. **Trig Integrals:** Use Pythagorean identities for odd powers (peel one off for $du$) or half-angle identities for all even powers.
6. **Trig Substitution:** For quadratic radicals when $u$-substitution fails:
   - $\sqrt{a^2 - x^2} \rightarrow x = a\sin\theta$
   - $\sqrt{a^2 + x^2} \rightarrow x = a\tan\theta$
   - $\sqrt{x^2 - a^2} \rightarrow x = a\sec\theta$

---

## Project Structure

```text
├── calc2_integration_quiz.html   # Complete self-contained application
└── README.md                     # Project documentation
```

---

## Customizing Questions

To add your own integrals, open `calc2_integration_quiz.html` and add an entry to the `QUESTION_BANK` array:

```javascript
{
  id: 15,
  latex: '\\int x e^{x^2} \\, dx',
  technique: 'usub', // 'algebra' | 'usub' | 'ibp' | 'partial' | 'trigint' | 'trigsub'
  difficulty: 'Standard',
  isTrap: false,
  whyTech: 'Short explanation of why this technique works.',
  setupOptions: [
    { latex: 'u = x^2, \\quad du = 2x\\,dx', correct: true },
    { latex: 'u = x, \\quad dv = e^{x^2}\\,dx', correct: false }
  ],
  whySetup: 'Short explanation of the starting move.'
}
```

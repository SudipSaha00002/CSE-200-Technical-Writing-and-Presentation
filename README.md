# 🎓 CSE 200: Technical Writing and Presentation

This repository contains the assignments and presentations completed as part of the **CSE 200 (Technical Writing and Presentation)** course.

---

## 📂 Repository Contents

* **Assignment (LaTeX Basics)**
  * Topic: *Streaming Algorithms for the Missing Item Finding Problem*
  * [📕 Compiled PDF](./Assignment/2105152.pdf)
  * [📄 Source Code](./Assignment/main.tex)

* **Presentation (Beamer)**
  * Topic: *Chain of Thought Prompting*
  * [📕 Compiled Slides](./Presentation/Presentation/Chain%20of%20Thought%20Prompting.pdf)
  * [📄 Source Code](./Presentation/Presentation/main.tex)

* **Report**
  * Topic: *Presentation Accompanying Report*
  * [📕 Compiled Report](./Presentation/Report.pdf)

---

## 🛠️ Local Compilation

To compile the LaTeX files locally, run:

```bash
# Compile Assignment
cd Assignment
pdflatex main.tex && bibtex main && pdflatex main.tex

# Compile Presentation
cd Presentation/Presentation
pdflatex main.tex && bibtex main && pdflatex main.tex
```

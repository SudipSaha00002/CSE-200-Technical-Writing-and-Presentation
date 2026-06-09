# 🎓 CSE 200: Technical Writing and Presentation

<p align="center">
  <a href="https://www.latex-project.org/">
    <img src="https://img.shields.io/badge/LaTeX-Project-47A147?style=for-the-badge&logo=LaTeX&logoColor=white" alt="LaTeX" />
  </a>
  <a href="https://github.com/josephwright/beamer">
    <img src="https://img.shields.io/badge/Beamer-Presentation-005A9C?style=for-the-badge&logo=slides&logoColor=white" alt="Beamer" />
  </a>
  <img src="https://img.shields.io/badge/BUET-CSE-red?style=for-the-badge" alt="BUET CSE" />
</p>

Welcome to the repository for **CSE 200 (Technical Writing and Presentation)**. This workspace hosts LaTeX source documents, reports, and Beamer presentation slides.

---

## 🏛️ Course Materials

Here is a curated directory of the course deliverables:

| Section | Topic | 📕 Compiled PDF | 📄 Source Code |
| :--- | :--- | :---: | :---: |
| **Assignment** | **Streaming Algorithms for the Missing Item Finding Problem**<br>_A technical analysis of space complexities under different streaming models._ | [Download PDF](./Assignment/2105152.pdf) | [main.tex](./Assignment/main.tex) |
| **Presentation** | **Chain of Thought Prompting (Beamer Slides)**<br>_An in-depth look at Zero-Shot/Few-Shot prompting and CoT reasoning in LLMs._ | [Download Slides](./Presentation/Presentation/Chain%20of%20Thought%20Prompting.pdf) | [main.tex](./Presentation/Presentation/main.tex) |
| **Report** | **Presentation Accompanying Report**<br>_Detailed written report accompanying the presentation topic._ | [Download Report](./Presentation/Report.pdf) | — |

---

## 📂 Repository Structure

```directory
├── Assignment/
│   ├── main.tex         # Technical report source code
│   ├── ieeetr.bib       # Citation bibliography
│   └── 2105152.pdf      # Compiled technical report
└── Presentation/
    ├── Report.pdf       # Topic accompanying report
    └── Presentation/
        ├── main.tex     # Beamer presentation slides source
        ├── Chain of Thought Prompting.pdf # Compiled slides
        ├── ieeetrbib.bib # Presentation citations
        └── [figures]    # Accompanying assets (PNG/BST)
```

---

## 🛠️ How to Compile Locally

To build these files on your system, you need a LaTeX distribution (such as **TeX Live** or **MiKTeX**) installed along with standard engines.

### 📝 Compiling the Technical Report
```bash
cd Assignment
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

### 📊 Compiling the Presentation
```bash
cd Presentation/Presentation
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

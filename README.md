### The Podman-LaTeX Quick Guide

### Phase 1: Starting a New Project

1. **Clone your template:** Clone your master repository (choosing either the English or German version).
2. **Rename the folder:** Change the cloned folder name to your specific project (e.g., `2026-master-thesis`). **Never rename `main.tex`**, as Podman is looking for that exact file.
3. **Sync your sources:** Export your Zotero collection as a BibLaTeX file, name it `quellen.bib`, and place it in the root folder, overwriting the template's dummy file.

### Phase 2: File Organization

- **The Control Room (`main.tex`):** Keep this file strictly for settings, the title page, and your Table of Contents. Do not write your essay here!
- **The Text (`kapitel/`):** Create separate files for each major chapter (e.g., `01_introduction.tex`). Plug them into `main.tex` using `\input{kapitel/01_introduction.tex}`.
- **The Graphics (`bilder/`):** Place all your `.png`, `.jpg`, and `.pdf` image files in this folder to keep your root directory clean.

### Phase 3: Writing & Formatting Cheat Sheet

- **Paragraphs:** To start a new paragraph, leave one **completely empty line** (hit Enter twice). Single line breaks in your editor are ignored by LaTeX, which is great for keeping your code readable.
- **Headings:** * Chapter: `\section{Title}`
    - Sub-chapter: `\subsection{Title}`
    - Section: `\subsubsection{Title}`
- **Text Styling:**
    - Bold: `\textbf{text}`
    - Italic: `\textit{text}`
    - Quotes: `"`Your quote text"'`
- **Adding an Image:**

```latex
\begin{figure}[htbp]
    \centering
    \includegraphics[width=0.8\textwidth]{bilder/my-image.png}
    \caption{Your descriptive caption here.}
    \label{fig:my_image}
\end{figure}
```

- **Citations (Harvard Footnote Style):**
    - Standard citation: `\footcite{source_key}`
    - With page number: `\footcite[][p. 15]{source_key}`
    - With prefix and page: `\footcite[cf.][p. 15]{source_key}`

### Phase 4: Compiling the PDF

1. Ensure your background machine is awake: `podman machine start`
2. Run the compiler from inside your project folder: `podman-compose up`
3. Open the `out/` folder to view your beautifully typeset `main.pdf`.
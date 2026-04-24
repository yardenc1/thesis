# Master's Thesis: Epidemiology and Engineering

A comprehensive LaTeX thesis template for Master's level research in Epidemiology and Engineering.

## Project Structure

```
thesis-workspace/
├── thesis.tex              # Main thesis file
├── thesis.bib              # Bibliography (BibTeX)
├── chapters/               # Chapter files
│   ├── 01_introduction.tex
│   ├── 02_literature_review.tex
│   ├── 03_methodology.tex
│   ├── 04_results.tex
│   ├── 05_discussion.tex
│   └── 06_conclusion.tex
├── frontmatter/            # Front matter (title, abstract, acknowledgments)
│   ├── title.tex
│   ├── abstract.tex
│   └── acknowledgments.tex
├── appendices/             # Appendices
│   └── appendix_a.tex
├── figures/                # Place your figures here
├── tables/                 # Place your tables here
└── .vscode/                # VS Code configuration
    └── settings.json       # LaTeX Workshop settings
```

## Getting Started

### 1. Install Required Software

- **LaTeX Distribution**: 
  - Windows: [MiKTeX](https://miktex.org/) or [TeX Live](https://tug.org/texlive/)
  - macOS: [MacTeX](https://tug.org/mactex/)
  - Linux: `sudo apt-get install texlive-full` (Ubuntu/Debian)

- **VS Code Extension**: LaTeX Workshop by James Yu

### 2. Customize Your Thesis

Edit the following files with your information:

- **thesis.tex**: Update the document title and main settings
- **frontmatter/title.tex**: Add your thesis title and institutional details
- **frontmatter/abstract.tex**: Write your abstract
- **frontmatter/acknowledgments.tex**: Add your acknowledgments
- **thesis.bib**: Add your bibliography references in BibTeX format

### 3. Write Your Chapters

Each chapter file (01_introduction.tex through 06_conclusion.tex) has a template structure. Replace the placeholder text with your content.

### 4. Add Figures and Tables

- Place images in the `figures/` directory
- Reference them in your chapters using: `\includegraphics{figures/your_image.png}`
- Create tables in the appropriate chapter or in the `tables/` directory

### 5. Compilation

The workspace is configured to auto-compile on save using LaTeX Workshop. You can also:

- Click the "Build LaTeX project" button (green play icon) in the VS Code bottom status bar
- Use the keyboard shortcut: `Ctrl+Alt+B` (Windows/Linux) or `Cmd+Alt+B` (macOS)
- View the compiled PDF using the "View LaTeX PDF" button

## Key Features

✓ Professional Master's thesis template
✓ Proper structure with chapters, appendices, and front matter
✓ BibTeX bibliography support
✓ Auto-compilation with LaTeX Workshop
✓ Pre-configured for pdfLaTeX compilation
✓ Organized folder structure for easy navigation

## Tips for Writing

1. **Use \label and \ref** for cross-references
2. **Organize citations** in your .bib file properly
3. **Keep chapters modular** for easier editing
4. **Use meaningful section headings**
5. **Comment your code** for clarity

## Troubleshooting

- **PDF not updating?** Check the LaTeX Workshop output panel for compilation errors
- **Bibliography not appearing?** Ensure thesis.bib is in the root directory and properly formatted
- **Missing packages?** LaTeX Workshop will prompt you to install missing packages

## Additional Resources

- [LaTeX Workshop Documentation](https://github.com/James-Yu/LaTeX-Workshop)
- [Overleaf Documentation](https://www.overleaf.com/learn)
- [BibTeX Reference](http://www.ctan.org/pkg/bibtex)

---

**Created**: April 2026
**Good luck with your thesis!**

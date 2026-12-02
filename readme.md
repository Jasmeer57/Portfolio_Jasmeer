# Jasmeer Singh Kalra — Portfolio

Researcher working on computational microbiome and healthier living at Fraunhofer SCAI. I build LLM
extraction and knowledge-graph pipelines over the full PubMed IBD corpus, mapping dietary exposures to
gut inflammation.

- **Live site:** https://jasmeer57.github.io/Portfolio_Jasmeer/
- **CV (PDF):** https://jasmeer57.github.io/Portfolio_Jasmeer/cv/research/Jasmeer_Singh_Kalra_Research_CV.pdf
- **GitHub:** https://github.com/Jasmeer57
- **LinkedIn:** https://www.linkedin.com/in/jasmeer-singh/
- **Email:** jkalra@uni-bonn.de

## What's in this repo

| Path | Contents |
|---|---|
| `index.html` | The entire site — markup, CSS and JS in one file. No build step. |
| `cv/research/` | Research CV: LaTeX source, PDF, Markdown and DOCX. Linked from the site. |
| `cv/ai-engineer/` | AI Engineer CV for industry roles: same four artefacts. |
| `cv/archive/` | Older CVs, kept for reference only. |
| `cv/README.md` | CV variants and per-variant rules. |

## Preview

Open `index.html` directly, or serve it locally:

```powershell
python -m http.server 8000
# then visit http://localhost:8000
```

## Building the CV

Requires pdfLaTeX, not XeLaTeX — `glyphtounicode` and `\pdfgentounicode=1` keep the text layer
ATS-parsable:

```powershell
cd cv/research
pdflatex -interaction=nonstopmode Jasmeer_Singh_Kalra_Research_CV.tex
pdflatex -interaction=nonstopmode Jasmeer_Singh_Kalra_Research_CV.tex
```

The AI Engineer variant builds the same way from `cv/ai-engineer/`.

## Deployment

Pushing to `main` publishes the site through GitHub Pages. Nothing else to run.

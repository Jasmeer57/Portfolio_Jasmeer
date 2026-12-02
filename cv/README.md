# CVs

Every CV lives in its own folder so variants never overwrite each other. Each
folder holds the same four artefacts for one target:

| File | Purpose |
| --- | --- |
| `.tex` | LaTeX source, built on [Jake's Resume](https://www.overleaf.com/latex/templates/jakes-resume/syzfjbzwjncs) |
| `.pdf` | What you send to employers |
| `.docx` | Editable fallback for portals that reject PDF uploads |
| `.md` | Plain-text content source of truth |

## Folders

| Folder | Target | Pages | Status |
| --- | --- | --- | --- |
| `research/` | Researcher roles: computational microbiome, biomedical AI, knowledge graphs | 2 | Current — linked from the site |
| `ai-engineer/` | AI Engineer, LLM orchestration, RAG, agentic automation (Germany/EU industry) | 2 | Current |
| `archive/` | Superseded CVs kept for reference only | varies | Do not send |

The two current variants share the same experience, education, publications and
projects. They differ only in headline, profile paragraph and the skills framing:
`research/` leads with the microbiome and IBD work, `ai-engineer/` leads with LLM
orchestration and GraphRAG.

`archive/` holds the four earlier documents (`Jasmeer_Singh_Industry_CV`,
`Jasmeer_Singh_Kalra_CV`, `Jasmeer_Singh_Kalra_Resume`). They disagree with the
current CV on dates, titles, and grades, so treat them as history, not sources.

## Building a CV

The template needs **pdfLaTeX**, not XeLaTeX or LuaLaTeX: `glyphtounicode` and
`\pdfgentounicode=1` are pdfTeX primitives that keep the text layer ATS-parsable.

```powershell
cd cv/research
pdflatex -interaction=nonstopmode Jasmeer_Singh_Kalra_Research_CV.tex
pdflatex -interaction=nonstopmode Jasmeer_Singh_Kalra_Research_CV.tex

cd ../ai-engineer
pdflatex -interaction=nonstopmode Jasmeer_Singh_Kalra_AI_Engineer_CV.tex
pdflatex -interaction=nonstopmode Jasmeer_Singh_Kalra_AI_Engineer_CV.tex
```

Run it twice so the hyperlink outlines settle. On Overleaf, upload the `.tex`,
set the compiler to pdfLaTeX, and Recompile.

## Rules for any new variant

- Never invent metrics, tools, or results. Use `[METRIC?]` until a number is confirmed.
- One column, no tables, no icons, no skill bars, no text in images.
- Reverse chronological, max two pages.
- Bullet shape: strong verb + what was built + with what + outcome or scale.
- The role is **never** described as PhD or doctoral.
- Keep the header identical across variants so recruiters see one person.

# Technology Inventory

## Repository structure (top two levels)

- `.DS_Store`
- `.gitignore`
- `Jasmeer_Singh_Kalra_CV.pdf`
- `cv.md`
- `index.html`
- `readme.md`

There are no source-package directories, dependency manifests, test directories, CI workflows, Docker files, notebooks, scripts, or shell files in this repository. It is a static portfolio/CV website with a PDF and Markdown versions of the CV.

## Summary table

| Technology | Category | Depth | Evidence | Notes |
|---|---|---|---|---|
| HTML5 | Web/API | CORE | `index.html:1-928` | Entire portfolio is implemented as an HTML document. |
| CSS3 | Web/API | CORE | `index.html:8-926` | Styling is embedded in the HTML `<style>` block, including layout and responsive rules. |
| CSS custom properties / gradients | Web/API | USED | `index.html:11-18,67-102,105-155,200-219` | Used for the visual theme, navigation, and responsive interactions. |
| Flexbox | Web/API | USED | `index.html:60-65,73-77,180-185,221-224` | Used for navigation and button/layout composition. |
| CSS Grid | Web/API | USED | `index.html:280-284,316-320,494-499,549-553,728-733` | Used for multi-column portfolio sections. |
| JavaScript | Web/API | CORE | `index.html:929-928` and embedded JavaScript near the end of the file | Mobile menu and page interactions are implemented inline. The repository has no separate `.js` file or framework build. |
| Google Fonts / Inter | Web/API | USED | `index.html:7` | Loads the Inter font family from Google Fonts. |
| Font Awesome 6.5.1 | Web/API | USED | `index.html:8` | Icon library loaded via CDN. |
| GitHub Pages | Infrastructure/HPC | CORE | Repository setting: `has_pages: true`; live URL in `index.html:984-986` and `cv.md:3` | Static site deployment is represented by the public GitHub Pages portfolio URL. |
| GitHub | Engineering & MLOps | CORE | Profile and repository links throughout `index.html`, `cv.md`, and `readme.md` | Used for source hosting and portfolio linking; no GitHub Actions CI is present. |
| Responsive web design | Web/API | USED | `index.html:875-924` | Mobile breakpoints and layout changes for screens <=768px. |
| Accessibility attributes | Web/API | USED | `index.html:941-945` | Mobile menu button includes `aria-label="Menu"`. |
| Markdown | Engineering & MLOps | USED | `readme.md`, `cv.md` | Used for CV and project documentation. |
| PDF | Engineering & MLOps | USED | `Jasmeer_Singh_Kalra_CV.pdf` | Exported CV artifact in the repository. |
| Open Graph / social metadata? | Web/API | NOT FOUND | `index.html:1-928` | The scan found no meta social-card tags beyond basic viewport/title metadata. |

## LLM pipeline description

No executable LLM pipeline is implemented in this repository. The repository does not contain Python source, model calls, prompts, embeddings, vector stores, agents, or RAG code.

The only relevant statements are portfolio/CV claims of broader experience:

- `index.html:958-961` describes life science FAIR pipelines, LLM/NLP systems, and RAG architectures.
- `cv.md:10,24-27,88-89` claims experience with NLP, LLMs, RAG, entity extraction, ontology mapping, and automated compliance checks.
- `cv.md:43-45` lists LLMs and RAG in the technical skills section.

These statements describe work housed in other repositories and are not evidence of an implemented LLM pipeline in `Portfolio_Jasmeer` itself. They should not be added to the inventory as code usage for this repository.

## CV-ready keywords

HTML5, CSS3, JavaScript, Responsive Web Design, CSS Grid, Flexbox, GitHub Pages, GitHub, Markdown

## Gaps check

- **LangGraph:** NOT FOUND. No imports or agent code in repository files.
- **LangChain:** NOT FOUND. No imports or agent code in repository files.
- **LlamaIndex:** NOT FOUND. No imports or dependency files.
- **MCP:** NOT FOUND as executable code. The term appears in CV text in `cv.md:45`, but no implementation or MCP protocol integration exists here.
- **OpenAI/Anthropic APIs:** NOT FOUND. No API client, endpoint, key, or model configuration.
- **embeddings:** NOT FOUND. No embedding model or embedding code.
- **vector database:** NOT FOUND. No vector store implementation or dependency.
- **reranking:** NOT FOUND.
- **Neo4j:** NOT FOUND.
- **SPARQL:** NOT FOUND.
- **RAGAS/DeepEval:** NOT FOUND.
- **Langfuse or other tracing:** NOT FOUND.
- **GitHub Actions CI:** NOT FOUND. No `.github/workflows` directory or workflow files are present.
- **Azure/AWS/GCP:** NOT FOUND. No cloud deployment configuration or SDK usage.
- **Kubernetes:** NOT FOUND.
- **FastAPI:** NOT FOUND as executable code. It is mentioned only in CV text at `cv.md:45,55-59` and README text at `readme.md:73`; no FastAPI source exists in this repository.
- **Pydantic:** NOT FOUND.

## Uncertain items

- **JavaScript framework usage:** No JavaScript framework files or imports are present. Inline JavaScript is present, but this is outside the short lines excerpted above and should be verified in the full file if mobile/menu behavior is to be inventoried. The repository does not evidence React usage despite `cv.md` and `readme.md` listing React.js as a skill/project technology.
- **GitHub Pages:** Found via repository metadata and the published URL in CV/site files, but no Pages workflow or deployment configuration is stored here. Classified as CORE because the static site itself is designed for GitHub Pages, while the exact deployment mechanism is implicit rather than configured in code.
- **MCP and FastAPI:** Mentioned in CV text, not implementation evidence. Excluded from usage inventory.
- **Other CV-listed technologies:** The CV/README contains many claims (Docker, PyTorch, TensorFlow, MongoDB, SQLAlchemy, pytest, etc.), but they are not backed by code or dependency files in this repository. They are therefore not included in this repository's inventory.
- **Scale indicators:** No implementation scale indicators exist in the repository code. The CV's `160K drug reviews`, `100+ activists`, `1000+ records`, and accuracy percentages are claims in Markdown, not evidence of technology used in this repository, so they were not inventoried as project implementation scale.

## Dependency/import scan result

- **Dependency manifests:** None found (`package.json`, `requirements*.txt`, `pyproject.toml`, Dockerfile, compose files, lockfiles, PDM files).
- **Python imports:** None; no `.py` files.
- **Notebook imports:** None; no `.ipynb` files.
- **JavaScript imports:** No package/module imports found in the repository file scan.
- **Shell imports/modules:** None; no `.sh`, `.sbatch`, Makefile, or CI files.
- **Test folders:** None.
- **Pre-commit configuration:** None.
- **SLURM or HPC scripts:** None.
- **Databases/ML libraries:** Not implemented in this repository.
- **Ontology/KG/Neo4j/SPARQL:** Not implemented in this repository.


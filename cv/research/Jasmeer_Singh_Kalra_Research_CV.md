# Jasmeer Singh Kalra

**Researcher | Biomedical AI, Knowledge Graphs & Computational Microbiome**

Bonn, Germany | +49 15510420347 | jkalra@uni-bonn.de
github.com/Jasmeer57 | linkedin.com/in/jasmeer-singh | jasmeer57.github.io/Portfolio_Jasmeer

## PROFILE

Researcher working on computational microbiome and diet–microbiome–host interactions. I build LLM extraction and knowledge-graph pipelines over the full PubMed corpus for IBD and ClinicalTrials.gov records to map dietary exposures to gut inflammation, on self-hosted open models (vLLM, SLURM). Released a public knowledge graph on Zenodo (50,000+ edges) and have two peer-reviewed publications. Currently building RAG / KG-RAG and agentic LLM services on the EFRE-funded MikrobiomProCheck project at Fraunhofer SCAI.

## TECHNICAL SKILLS

- **LLM Engineering & Agentic AI:** RAG, GraphRAG / KG-RAG, structured output with JSON Schema validation, LLM-as-judge evaluation, grounding guardrails, human-in-the-loop approval gates, model benchmarking and selection, human evaluation design (inter-annotator agreement), AI coding agents (opencode, Claude Code), vLLM, Hugging Face Transformers
- **Knowledge Graphs & Ontologies:** KG construction and schema design, OWL / ROBOT, Biolink/RO, Gilda, entity grounding, polarity detection
- **Data Science & Statistics:** Python, pandas, scikit-learn, XGBoost, CatBoost, PyTorch, SHAP, statistical modelling (mediation, permutation tests, bootstrap), SQL, MongoDB
- **Engineering, MLOps & HPC:** FastAPI, REST APIs, Docker, Git, Linux, pytest, MLflow, GPU model serving (vLLM on NVIDIA H100, SLURM), reproducible runs (run metadata, model digests, SHA-256, versioned releases)
- **Biomedical Domain:** MIxS / MIMAG, AMR and CLSI/EUCAST breakpoints, FFQ / dietary data processing, public biological databases (STRING, ChEMBL, UniProt, Reactome), data governance

## EXPERIENCE

**Researcher – LLM & Knowledge Graph Engineering** | Fraunhofer SCAI – MikrobiomProCheck | Sankt Augustin, Germany | Apr 2026 – Present
*EFRE/JTF NRW-funded consortium (ISAS, UKE and partners)*
- Built and operate an LLM-based information-extraction pipeline over ~75,000 unique publications (deduplicated from a 118,864-file corpus) and 11,718 ClinicalTrials.gov records, serving self-hosted open models (Qwen3.5 family, up to 30B) with vLLM on NVIDIA H100 GPUs managed with SLURM.
- Designed an extraction ledger and drift-repair pass (failing records 55,506 to 12,663, approx. 77%) plus an evaluation protocol: benchmarking on the gold-standard DiMB-RE relation-extraction dataset, cross-model agreement analysis across open-weight models (Qwen, DeepSeek, Llama, Mistral, Gemma, Phi, GPT-OSS), and human-annotation sheets for inter-annotator agreement, grounding and polarity audits.
- Designed a precision-first entity-grounding cascade (exact ontology match → Gilda → local NCBI Taxonomy index → embedding similarity) with per-entity confidence tiers and polarity detection (asserted / negated / hedged), and engineered Microbiome Ontology v1 (OWL, ROBOT, reasoner validation) as a grant deliverable.
- Delivered knowledge graph v1 on Zenodo (18,263 curated literature triples merged into a 50,102-edge KG integrating STRING, OpenTargets, ChEMBL, UniProt, Reactome and QuickGO) with a versioned two-layer schema and evidence-typed causality; set up a controlled 9B-vs-27B comparison on a 200-paper gold-annotated pilot.
- Managed data governance (external clinical data-use agreement, CC-BY licence-aware release of evidence text) and delivered against grant milestones for a multi-partner consortium.
- Orchestrated AI coding agents through phased, approval-gated specs for the KG rebuild on HPC (smoke tests, human checkpoints, schema validation, per-run metadata and SHA-256 checksums); now building GraphRAG / agentic LLM services (prototype Feb. 2027).

**Research Assistant & Master's Thesis – LLM/RAG Systems** | Fraunhofer SCAI | Sankt Augustin, Germany | Apr 2025 – Mar 2026
- Built LLM pipelines for entity extraction and ontology mapping over microbiome literature, using local/self-hosted models.
- Built a RAG system that checks research documents against reporting standards (MIxS, MIMAG) and flags missing or inconsistent metadata.
- Designed a Common Data Model (CDM) and extraction workflows to standardize microbiome research data across institutional databases.

**Research Assistant** | ZB MED – PUBLISSO | Cologne, Germany | Nov 2024 – Apr 2025
- Built an automated LaTeX-to-JATS XML conversion pipeline that removed manual reformatting for the editorial team.
- Built responsive UI components for the PUBLISSO open-science platform (HTML/CSS/JavaScript) and integrated metadata standards into publishing workflows with editorial and development teams.

**Student Researcher** | CSIR–IMTECH | Chandigarh, India | May 2022 – Oct 2023
- Co-developed Galaxy ASIST, a web-based platform for automated antimicrobial susceptibility profiling using QUAST and ABRicate.
- Integrated CLSI/EUCAST breakpoint standards into a clinical isolate characterization pipeline for AMR diagnostics in clinical and research laboratories.

## EDUCATION

**MSc Life Science Informatics** | University of Bonn / b-it | Bonn, Germany | Oct 2023 – Mar 2026
- Final grade: 1.7; thesis: "Automated Framework for Microbiome Reporting-Standards Compliance" (LLMs, RAG, ontologies)

**BTech Biotechnology (Minor: Economics)** | Delhi Technological University | Delhi, India | Jul 2020 – Jul 2023
- Cumulative: 92.5%

**Diploma in Computer Engineering** | Amity University, Uttar Pradesh | India | Jul 2017 – Jun 2020
- Cumulative: 80.4%

## PUBLICATIONS

- Sharma, T., Kumar, R., **Kalra, J.S.**, Singh, S., Bhalla, G.S., Bhardwaj, A. (2023). "Galaxy ASIST: A web-based platform for mapping and assessment of global standards of antimicrobial susceptibility: A case study in Acinetobacter baumannii genomes." Frontiers in Microbiology. DOI: 10.3389/fmicb.2022.1041847
- **Kalra, J.S.**, Kumar, P. (2023). "Huntington's Disease Biomarker Discovery: A Computational Approach." 2023 5th International Conference on Inventive Research in Computing Applications (ICIRCA). DOI: 10.1109/ICIRCA57980.2023.10220841

## PROJECTS

**Fungus-DB — Backend & API Engineering** | Python, FastAPI, SQLAlchemy, pytest, Docker
- Built a backend for specimen data management with FastAPI and SQLAlchemy, exposing CRUD REST endpoints and a CLI.
- Added pytest coverage, auto-generated OpenAPI documentation (Swagger UI, ReDoc), and a Docker-based setup.

**Multi-modal Analysis of GLP-1 Response Variability** | Python, XGBoost, LightGBM, Optuna, MLflow, SHAP, PyMC, statsmodels | Sept. 2026 – Present
- Integrated clinical, dietary (FFQ), OGTT/MMTT biomarker and PLINK-format genotype data for 119 participants across seven timepoints and two challenge tests.
- Ran correlation analysis linking FFQ nutrient intake to insulin, glucose and GLP-1 responses, then built Optuna-tuned XGBoost/LightGBM ensembles with SHAP attribution, MLflow-tracked runs, bootstrap mediation and Bayesian hierarchical models.
- Guarded against optimistic bias with five-fold nested cross-validation (inner tuning, outer evaluation) and 1,000-permutation null models for the multivariate associations; presented results to the University of Bonn and DZNE consortium, Oct. 2026.

## LANGUAGES

- English: Fluent (TOEFL 106/120)
- German: A2

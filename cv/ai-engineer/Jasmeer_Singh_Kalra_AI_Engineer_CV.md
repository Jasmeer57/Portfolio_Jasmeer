# Jasmeer Singh Kalra

**Researcher | Biomedical AI, Knowledge Graphs & Computational Microbiome**

Bonn, Germany | +49 15510420347 | jkalra@uni-bonn.de
github.com/Jasmeer57 | linkedin.com/in/jasmeer-singh | jasmeer57.github.io/Portfolio_Jasmeer

## PROFILE

Researcher working on computational microbiome and healthier living. I build LLM extraction and knowledge-graph pipelines over the full PubMed corpus for IBD and ClinicalTrials.gov records to map dietary exposures to gut inflammation, on self-hosted open models (vLLM, SLURM GPU cluster), with versioned schemas and evaluation built in from the start. Released a public knowledge graph on Zenodo (50,000+ edges) and have two peer-reviewed publications. Currently building RAG / KG-RAG and agentic LLM services on the EFRE-funded MikrobiomProCheck project at Fraunhofer SCAI.

## TECHNICAL SKILLS

- **LLM Engineering & Agentic AI:** RAG, GraphRAG / KG-RAG, structured output with JSON Schema validation, LLM-as-judge evaluation, grounding guardrails, human-in-the-loop approval gates, AI coding agents (opencode, Claude Code), vLLM, Hugging Face Transformers
- **Knowledge Graphs & Ontologies:** KG construction and schema design, OWL / ROBOT, Biolink/RO, Gilda, entity grounding, embeddings for entity linking, polarity detection
- **Data Science & Statistics:** Python, pandas, scikit-learn, XGBoost, CatBoost, PyTorch, SHAP, statistical modelling (mediation, permutation tests, bootstrap), SQL, MongoDB
- **Engineering, MLOps & HPC:** FastAPI, REST APIs, Docker, Git, Linux, pytest, MLflow, GPU model serving (vLLM on NVIDIA H100, SLURM), reproducible runs (run metadata, model digests, SHA-256, versioned releases)
- **Biomedical Domain:** MIxS / MIMAG reporting standards, AMR and CLSI/EUCAST breakpoints, FFQ / dietary data processing, biological databases (NCBI Taxonomy, STRING, OpenTargets, ChEMBL, UniProt, Reactome, QuickGO), literature mining

## EXPERIENCE

**Researcher – LLM & Knowledge Graph Engineering** | Fraunhofer SCAI – MikrobiomProCheck | Sankt Augustin, Germany | Apr 2026 – Present
- Built and operate an LLM-based information-extraction pipeline over biomedical publications and ClinicalTrials.gov records, serving self-hosted open models (Qwen3.5 family, up to 30B) with vLLM on NVIDIA H100 GPUs managed with SLURM for the EFRE/JTF NRW-funded MikrobiomProCheck project (multi-partner consortium incl. ISAS, UKE).
- Designed an extraction ledger and an automated drift-repair pass that reduced failing records from 55,506 to 12,663 (approx. 77%), and a multi-stage LLM quality-control pipeline with LLM-as-judge guardrails that route each extracted claim to release, flagged, quarantined, or dropped.
- Designed a precision-first entity-grounding cascade (exact ontology match → Gilda → local NCBI Taxonomy index → embedding similarity) that records a confidence tier per entity, and added polarity detection (asserted / negated / hedged).
- Delivered knowledge graph v1, publicly released on Zenodo: 18,263 curated literature triples merged into a unified KG of 50,102 edges integrating STRING, OpenTargets, ChEMBL, UniProt, Reactome, and QuickGO, with a versioned two-layer schema (assertions vs. edges) and evidence-typed causality.
- Set up a controlled 9B-vs-27B model comparison on a 200-paper pilot with gold-annotated evaluation data.
- Orchestrated AI coding agents through phased, approval-gated specs for the KG rebuild on HPC (smoke tests, human checkpoints, automatic schema validation, per-run metadata and SHA-256 checksums); now building GraphRAG / KG-RAG and agentic LLM services, with a prototype due Feb. 2027.

**Research Assistant & Master's Thesis – LLM/RAG Systems** | Fraunhofer SCAI | Sankt Augustin, Germany | Apr 2025 – Mar 2026
- Built LLM pipelines for entity extraction and ontology mapping over microbiome literature, using local/self-hosted models.
- Built a RAG system that checks research documents against reporting standards (MIxS, MIMAG) and flags missing or inconsistent metadata.
- Designed a Common Data Model (CDM) and extraction workflows to standardize microbiome research data across institutional databases.

**Research Assistant** | ZB MED – PUBLISSO | Cologne, Germany | Nov 2024 – Apr 2025
- Built an automated LaTeX-to-JATS XML conversion pipeline that removed manual reformatting for the editorial team.
- Built responsive UI components for the PUBLISSO open-science platform using HTML/CSS/JavaScript.
- Integrated metadata standards into digital publishing pipelines with editorial and development teams.

**Student Researcher** | CSIR–IMTECH | Chandigarh, India | May 2022 – Oct 2023
- Co-developed Galaxy ASIST, a web-based platform for automated antimicrobial susceptibility profiling using QUAST and ABRicate.
- Integrated CLSI/EUCAST breakpoint standards into a clinical isolate characterization pipeline for AMR diagnostics in clinical and research laboratories.

## EDUCATION

**MSc Life Science Informatics** | University of Bonn / Bonn-Aachen International Center for Information Technology (b-it) | Bonn, Germany | Oct 2023 – Mar 2026
- Final grade: 1.7
- Thesis: "Automated Framework for Microbiome Reporting-Standards Compliance" (LLMs, RAG, ontologies)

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

**Multi-modal Analysis of GLP-1 Response Variability** | Python, XGBoost, Optuna, SHAP, statsmodels | Present
- Integrated clinical, dietary (FFQ), OGTT/MMTT biomarker and PLINK-format genotype data for 119 participants across seven timepoints and two challenge tests.
- Ran correlation analysis linking FFQ nutrient intake to insulin, glucose and GLP-1 responses, then trained machine-learning and deep-learning models to predict them.
- Built the modelling pipeline with Optuna-tuned XGBoost/LightGBM ensembles, SHAP attribution, MLflow-tracked runs, bootstrap mediation and Bayesian hierarchical models.
- Guarded against optimistic bias with five-fold nested cross-validation (inner tuning, outer evaluation) and 1,000-permutation null models for the multivariate associations.

## LANGUAGES

- English: Fluent (TOEFL 106/120)
- German: A2

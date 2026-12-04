### Hi, I'm Uli Dobramysl 👋

**Senior Scientific Software Engineer & Data Scientist** based in **Oxford, UK** — bridging quantitative physics/biology with production data platforms, analysis pipelines, and interactive web visualization tools.

I currently lead data platform and scientific web engineering for the multi-institutional **LeishGEM** consortium at the University of Oxford (Nuffield Department of Medicine), partnering directly with wet-lab biologists across 4 labs.

---

### 🌐 Live Production Platforms *(Private / Consortium Codebases)*

Much of my recent production engineering lives in private consortium repositories—here is what those systems power in the wild:

- **[browse.leishgem.org](https://browse.leishgem.org)** — Interactive **Angular** single-page application for exploring genome-wide gene deletion fitness assays across 5,172+ *Leishmania mexicana* genes.
- **[leishtag.org](https://leishtag.org)** — Subcellular protein localization portal covering 2,666 dual-termini tagged proteins and **45,000 expert-annotated microscopy images** (refactored from legacy JavaScript into maintainable **TypeScript**).
- **Internal LeishGEM Data Platform** *(private)* — **Django ORM + PostgreSQL** web platform, automated Python ingestion pipelines, and **Docker / Docker Compose** stack (`uvicorn` + Mattermost behind Nginx/SWAG) managing ~1 TB of phenotyping, genomics, and imaging data (deposited to EMBL-EBI BioImage Archive & ENA), plus an internal local-LLM gene-summarization harness (`llama.cpp`, Gemma/Qwen, Pydantic).

---

### 📦 Selected Open-Source & Collaborative Packages

| Repository | Stack | What It Does |
| :--- | :--- | :--- |
| **[ulido/geffa](https://github.com/ulido/geffa)** | Python | Parse, manipulate, validate, and serialize GFF3 genome annotation files. |
| **[Wheeler-Lab/slapquant](https://github.com/Wheeler-Lab/slapquant)** | Python | Co-developed genomics package identifying splice-leader & polyadenylation sites and assigning gene UTRs in trypanosomatids. |
| **[zephyris/tryptag](https://github.com/zephyris/tryptag)** | Python | Co-developed microscopy image fetching, caching, and analysis toolkit for genome-wide protein localization data *(companion `Wheeler-Lab/leishtag` coming soon)*. |
| **[ulido/pzfx_parser](https://github.com/ulido/pzfx_parser)** | Python | Lightweight parser for extracting data tables from GraphPad Prism `.pzfx` files. |
| **[ulido/AntModels](https://github.com/ulido/AntModels)** | Julia | Parallel agent-based traffic simulations (`Agents.jl`, `DrWatson`) for collective animal behavior. |
| **[ulido/quadtree](https://github.com/ulido/quadtree)** | C / Cython / Python | Fast spatial quadtree neighbor-search implementation with clean Python bindings. |
| **[ulido/annotations](https://github.com/ulido/annotations)** | Python | Ontology matching, search, and processing utilities for protein localization annotations. |

---

### 🛠️ Core Technical Stack

- **Languages:** Python · TypeScript / JavaScript · SQL · C / Cython · Bash · *(working familiarity: C++, Julia)*
- **Web & Data Platforms:** Django (ORM) · PostgreSQL · Angular · Uvicorn/ASGI · REST APIs · Custom JS Visualization
- **Infrastructure:** Docker & Docker Compose · Nginx/SWAG · GitHub Actions (CI/CD) · Azure Blob Storage · Linux · HPC/SLURM
- **Scientific Computing & AI:** pandas · NumPy · SciPy · scikit-learn · scikit-image · ImageJ · matplotlib · Pydantic · Local LLMs (`llama.cpp`)

---

### 📫 Connect
- **LinkedIn:** [linkedin.com/in/ulrich-dobramysl](https://www.linkedin.com/in/ulrich-dobramysl/)
- **Email:** ulrich.dobramysl@gmail.com

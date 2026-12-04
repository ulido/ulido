## Ulrich Dobramysl

Scientific software engineer and data scientist (PhD in Statistical Physics), based in Oxford, UK. I spend most of my time working with experimental biologists to build relational databases, data-processing pipelines, and web visualization tools.

Currently the main software and data engineer for the **LeishGEM** consortium at the University of Oxford (Nuffield Department of Medicine), supporting 12 researchers across 4 labs.

### Live Platforms & Consortium Systems

Most of my day-to-day application code lives in private consortium repositories. What those systems run:

- **[browse.leishgem.org](https://browse.leishgem.org)** (Angular): public web app for browsing genome-wide gene deletion phenotype data across 5,172+ *Leishmania mexicana* genes.
- **[leishtag.org](https://leishtag.org)** (TypeScript): public microscopy and protein localization browser covering 2,666 tagged proteins and 45,000 annotated images, rewritten from a legacy JavaScript codebase.
- **Internal LeishGEM Platform** *(private)*: Django ORM and PostgreSQL database, Python ingestion pipelines, and Docker Compose stack (`uvicorn` and a project-wide Mattermost server behind Nginx/SWAG) managing ~1 TB of phenotyping, genomics, and imaging data (deposited to EMBL-EBI BioImage Archive and ENA), plus an internal local-LLM gene-summarization tool (`llama.cpp`, Gemma/Qwen, Pydantic).

### Selected Open-Source & Collaborative Packages

| Repository | Stack | Summary |
| :--- | :--- | :--- |
| **[ulido/geffa](https://github.com/ulido/geffa)** | Python | Parse, manipulate, validate, and write GFF3 genome annotation files. |
| **[Wheeler-Lab/slapquant](https://github.com/Wheeler-Lab/slapquant)** | Python | Co-developed package for identifying splice-leader and polyadenylation sites and assigning gene UTRs in trypanosomatids. |
| **[zephyris/tryptag](https://github.com/zephyris/tryptag)** | Python | Co-developed toolkit for fetching, caching, and analyzing TrypTag microscopy datasets *(companion `Wheeler-Lab/leishtag` coming soon)*. |
| **[ulido/pzfx_parser](https://github.com/ulido/pzfx_parser)** | Python | Parser for reading data tables from GraphPad Prism `.pzfx` files. |
| **[ulido/AntModels](https://github.com/ulido/AntModels)** | Julia | Parallel agent-based traffic simulations (`Agents.jl`, `DrWatson`) for collective animal movement. |
| **[ulido/quadtree](https://github.com/ulido/quadtree)** | C / Cython / Python | Fast 2D spatial quadtree neighbor search with Python bindings. |
| **[ulido/annotations](https://github.com/ulido/annotations)** | Python | Ontology matching and processing utilities for protein localization annotations. |

### Stack

- **Languages:** Python, TypeScript, JavaScript, SQL, C, Cython, Bash *(working familiarity: C++, Julia)*
- **Web & Databases:** Django (ORM), PostgreSQL, Angular, Uvicorn/ASGI, REST APIs, Custom JS Visualization
- **Infrastructure:** Docker, Docker Compose, Nginx/SWAG, GitHub Actions (CI/CD), Azure Blob Storage, Linux, HPC/SLURM
- **Data Science & AI:** pandas, NumPy, SciPy, scikit-learn, scikit-image, ImageJ, matplotlib, Pydantic, local LLMs (`llama.cpp`)

### Links

- Website: [ulido.github.io](https://ulido.github.io)
- LinkedIn: [linkedin.com/in/ulrich-dobramysl](https://www.linkedin.com/in/ulrich-dobramysl/)
- Email: ulrich.dobramysl@gmail.com

[![Python](https://img.shields.io/badge/python-v3.10-blue)](https://www.python.org/)
[![Docker](https://img.shields.io/badge/docker-compose-066da5)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

# PQAI: Patent Quality Artificial Intelligence

**PQAI** is an open-source, AI-powered patent search and prior-art discovery engine. It takes plain-language invention descriptions, claims, or patent numbers as input and identifies relevant prior art, semantic similarities, and obviousness combinations across millions of patents and technical literature.

The engine combines neural text embeddings ([`SentenceTransformers`](https://www.sbert.net/)), approximate nearest neighbor search ([`USearch`](https://github.com/unum-cloud/usearch) / [`FAISS`](https://github.com/facebookresearch/faiss)), CPC/subclass classifiers, and automated 102 (novelty/anticipation) and 103 (obviousness combinations) search algorithms.

---

## System Architecture

```mermaid
flowchart TD
    subgraph Client["Client Applications & Scripts"]
        WebBrowser["Web Browser / HTTP Client"]
        AnalysisScript["Analysis Scripts (local-scripts/)"]
    end

    subgraph DockerCompose["Docker Compose Stack"]
        subgraph MongoService["MongoDB Service (pqai-mongo:27017)"]
            BibDB[("bibliography collection")]
            NplDB[("npl collection")]
        end

        subgraph SearchService["PQAI Search Server (pqai-server:8501)"]
            FastAPI["FastAPI REST Server (Port 8501)"]
            VecService["Vector Search Service (Port 8002)"]
            SBERT["SBERT Vectorizer (pqai-vectorizer-v3)"]
            PriorArt["102 Anticipation & 103 Obviousness Engine"]
        end

        FastAPI -->|"IPC (Port 8002)"| VecService
        VecService -->|"Vector Results"| FastAPI
        FastAPI -->|"Patent Metadata"| MongoService
        SearchService --- ModelsVol[("models/ Volume")]
        SearchService --- IndexesVol[("indexes/ Volume")]
    end

    Client -->|"HTTP Requests (Port 8501)"| FastAPI
```

---

## Quickstart with Docker Compose

The fastest way to deploy PQAI with its MongoDB backend and search server is via Docker Compose.

### 1. Prerequisites
- [Docker](https://docs.docker.com/get-docker/) (v20.10+)
- [Docker Compose](https://docs.docker.com/compose/) (v2.0+)

### 2. Setup Environment
Clone the repository and copy the environment template:
```bash
git clone https://github.com/pqaidevteam/pqai.git
cd pqai
cp .env.example .env
```

### 3. Download Pretrained Assets & Indexes
PQAI uses pretrained sentence transformers and concept dictionaries. Download the latest assets archive:
```bash
# Download and unpack core models (~4.4 GB)
wget https://s3.amazonaws.com/pqai.s3/public/pqai-assets-latest.zip
unzip -q pqai-assets-latest.zip -d models/
rm pqai-assets-latest.zip

# Optional: Download sample historical indexes (~182 MB)
wget https://s3.amazonaws.com/pqai.s3/public/sample-index.zip
unzip -q sample-index.zip -d indexes/
rm sample-index.zip
```

### 4. Build and Start Services
```bash
docker compose up -d --build
```

Verify services are up and healthy:
```bash
docker compose ps
```

The REST API will be available at `http://localhost:8501`. Access interactive documentation at [http://localhost:8501/docs](http://localhost:8501/docs).

---

## Domain Seeding & Hello-World Example

This repository includes a domain dataset of patents covering **gastrointestinal (GI) endoscopic suturing devices** across three core procedures:
- **ESG (Endoscopic Sleeve Gastroplasty)**: Gastric volume reduction & full-thickness plications (e.g. Apollo OverStitch, EndoTools).
- **ESD (Endoscopic Submucosal Dissection)**: Large mucosal defect closure, dynamic traction devices (e.g. Olympus, Boston Scientific).
- **EMR (Endoscopic Mucosal Resection)**: Through-the-scope (TTS) suturing and clip anchors (e.g. Ovesco, Covidien).

### 1. Seed Patents & Build Vector Indexes
Run the domain seeder script to populate MongoDB and build 384-dimensional dense FAISS and USearch indexes:
```bash
# Run using local python or inside the container:
python3 local-scripts/seed_gi_patents.py --mongo-host localhost --mongo-port 27017
```

### 2. Run the GI Suturing Patent Analysis
Execute the end-to-end analysis script to run 102 novelty checks, 103 obviousness combinations, and claim extractions:
```bash
python3 local-scripts/analyze_gi_suturing_patents.py --api-url http://localhost:8501
```

The script prints the semantic search rankings and exports a detailed JSON intelligence report to `output/gi_suturing_patent_analysis_report.json`.

---

## REST API Reference

| Endpoint | Method | Description | Example Query |
| :--- | :---: | :--- | :--- |
| `/search/102/` | `GET` | 102 Anticipation / Prior Art Search | `/search/102/?q=endoscopic+suturing+curved+needle` |
| `/search/103/` | `GET` | 103 Obviousness Combinations Search | `/search/103/?q=endoscopic+suturing+anchor+cinching` |
| `/prior-art/patent/` | `GET` | Pre-filing Prior Art for a Specific Patent | `/prior-art/patent/?pn=US9480470B2` |
| `/similar/` | `GET` | Patent-to-Patent Vector Similarity | `/similar/?pn=US8888796B2` |
| `/patents/{pn}` | `GET` | Full Patent Record (Title, Abstract, Claims) | `/patents/US8888796B2` |
| `/patents/{pn}/claims/independent` | `GET` | Extract Independent Claims | `/patents/US8888796B2/claims/independent` |
| `/patents/{pn}/citations` | `GET` | Backward and Forward Citations | `/patents/US8888796B2/citations` |
| `/docs` | `GET` | Built-in HTML API Documentation | `/docs` |

---

## Local Development (Without Docker)

To run PQAI directly on your local machine:

```bash
# 1. Create and activate a Python 3.10 virtual environment
python3.10 -m venv .venv
source .venv/bin/activate

# 2. Install PyTorch (CPU) and dependencies
pip install --upgrade pip
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt

# 3. Configure local environment
cp .env.example .env
# Edit .env to set MONGO_HOST=127.0.0.1 and DISABLE_GPU=1

# 4. Start local MongoDB (e.g. via local service or standalone docker)
docker run -d -p 27017:27017 --name local-mongo mongo:6.0

# 5. Start the Search Server
python3 server.py
```

---

## Environment Configuration

Key settings available in `.env`:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `API_PORT` | `8501` | Port exposed by FastAPI search server. |
| `MONGO_HOST` | `mongo` | Hostname of MongoDB (`mongo` in Docker, `127.0.0.1` locally). |
| `MONGO_PORT` | `27017` | Port of MongoDB instance. |
| `DISABLE_GPU` | `1` | Forces CPU execution to ensure reliable inference on any hardware. |
| `DEFAULT_SBERT_MODEL` | `pqai-vectorizer-v3` | Path to dense sentence transformer model in `models/`. |
| `USE_FAISS_INDEXES` | `1` | Enables FAISS indexing support. |
| `USE_USEARCH_INDEXES` | `1` | Enables USearch indexing support. |
| `TOKEN_AUTHENTICATION` | `0` | Set `1` to require API token authentication. |

---

## License

This project is open-source under the [MIT License](LICENSE).

## Contributing & Support

We welcome contributions! Please review our [Contributing Guidelines](CONTRIBUTING.md) and [Code of Conduct](CODE_OF_CONDUCT.md).

For questions or issues, please open a GitHub Issue or reach out to the development team at [sam@projectpq.ai](mailto:sam@projectpq.ai).

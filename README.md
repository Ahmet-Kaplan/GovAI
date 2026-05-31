# GovAI

Ontology-driven AI governance prototype for regulation-aware compliance analysis.

This repository combines:

- A Python simulation of MDUM (Mevzuat Duyarli Uyum Motoru)
- A governance ontology in Turtle format
- SPARQL query templates for compliance and traceability analysis

## Repository Structure

- `prototype/mdum-simulation.py` - simulation workflow for ingesting regulation requirements, impact analysis, and report generation
- `prototype/otyg-ontology.ttl` - OTY-BG ontology (regulatory sources, governance requirements, components, metrics, institutions)
- `prototype/sparql-queries.rq` - example SPARQL queries for policy-to-component traceability and governance checks
- `main.pdf` - project document artifact

## Prerequisites

- Python 3.10+

## Quick Start

1. Clone the repository.
2. (Optional) Create and activate a virtual environment.
3. Run the simulation:

```bash
python prototype/mdum-simulation.py
```

## Ontology and SPARQL Usage

1. Load `prototype/otyg-ontology.ttl` into an RDF/OWL tool or triplestore.
2. Execute queries from `prototype/sparql-queries.rq`.
3. Use query outputs to inspect:

- regulatory source to requirement mapping
- requirement to pipeline component enforcement
- component to metric artifacts and thresholds
- institution-level responsibility assignments

## Included Ignore Rules

The repository `.gitignore` is configured for both:

- Python artifacts (cache files, virtual environments, build outputs)
- LaTeX artifacts (auxiliary and compilation outputs)

## License

This project is licensed under the MIT License. See `LICENSE` for details.

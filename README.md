# AIDP

A repository for storing AIDP artifacts and customer-orders data-pipeline notebooks.

## Project Structure

```text
aidp/
└── code/
    └── customer-orders/
        ├── bronze/
        │   ├── bronze-iceberg-Ingestion.ipynb
        │   ├── customer-order.ipynb
        │   └── parent-customer-order.ipynb
        ├── silver/
        │   └── silver-iceberg-Ingestion.ipynb.ipynb
        └── gold/
            └── gold-iceberg-Ingestion.ipynb.ipynb.ipynb
```

## Pipeline Layers

- **Bronze:** Raw customer-order ingestion and related source notebooks.
- **Silver:** Cleaned and transformed data prepared for downstream use.
- **Gold:** Curated business-ready Iceberg data.

The notebooks contain Apache Iceberg ingestion workflows for a medallion-style data architecture.

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/madhukrishna123/aidp.git
   cd aidp
   ```

2. Open the notebooks in JupyterLab, VS Code, or another Jupyter-compatible environment.

3. Configure the required data-platform credentials and storage settings before running the ingestion notebooks.

## Requirements

The notebooks may require:

- Python
- Jupyter Notebook or JupyterLab
- Apache Spark
- Apache Iceberg
- Access to configured storage and data-platform services
- Any additional credentials or libraries imported by each notebook

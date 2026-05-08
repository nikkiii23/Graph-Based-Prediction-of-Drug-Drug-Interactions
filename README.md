# Graph-Based Prediction of Drug-Drug Interactions

This repository contains a machine learning project for predicting Drug-Drug Interactions (DDIs) using Graph Neural Networks (GNNs). The project leverages PyTorch Geometric to construct and analyze a heterogeneous biomedical graph, learning topological and molecular representations to infer potential adverse interactions between drugs.

## Project Structure

```text
├── data/
│   └── raw/                  # Contains all raw node and edge dataset files (.csv)
├── notebooks/
│   └── DDI.ipynb             # Jupyter notebook containing the full data pipeline, model training, and evaluation
├── .gitignore
├── README.md
└── requirements.txt          # Required dependencies for running the project
```

## Dataset Information

The data consists of various biomedical entities (drugs, proteins, diseases) and their interconnections, formatted as `.csv` files inside the `data/raw/` folder:

- **Nodes:**
  - `drug_nodes.csv`: Features and identifiers for drugs.
  - `protein_nodes.csv`: Features and identifiers for proteins.
- **Edges:**
  - `ddi_edges.csv`: Known drug-drug interactions (the target we are predicting).
  - `drug_target_edges.csv`: Drug-protein target associations.
  - `drug_enzyme_edges.csv`: Drug-enzyme associations.
  - `drug_side_effect_edges.csv`: Drug-side effect associations.
  - `protein_ppi_edges.csv` / `string_ppi_edges.csv`: Protein-protein interactions.
  - `protein_pathway_edges.csv`: Protein-pathway associations.
  - `protein_go_edges.csv`: Protein Gene Ontology (GO) annotations.

## Methodology

The notebook `DDI.ipynb` implements the following core pipeline:
1. **Data Preprocessing & Graph Construction:** Loading heterogeneous tabular data into a PyTorch Geometric `HeteroData` object.
2. **Feature Engineering:** Integrating molecular features using RDKit (e.g., Morgan fingerprints) and topological properties.
3. **Graph Representation Learning:** Using GNN architectures (such as `SAGEConv` / `HeteroConv`) to learn node embeddings.
4. **Link Prediction:** Formulating DDI prediction as a link prediction task between drug nodes.
5. **Evaluation:** Assessing performance using standard classification metrics (AUC-ROC, Accuracy, Precision, Recall, F1-Score).

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/Graph-Based-Prediction-of-Drug-Drug-Interactions.git
   cd Graph-Based-Prediction-of-Drug-Drug-Interactions
   ```

2. **Set up a Python environment:**
   We recommend using `conda` or `venv`:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On macOS/Linux
   # venv\Scripts\activate   # On Windows
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   *Note: Installing PyTorch and PyTorch Geometric might require specific commands based on your CUDA version. Please refer to the [PyTorch Geometric installation guide](https://pytorch-geometric.readthedocs.io/en/latest/notes/installation.html) for optimal setup.*

## Usage

You can run the full pipeline directly via Jupyter Notebook.

```bash
jupyter notebook notebooks/DDI.ipynb
```

Execute the cells sequentially to parse the data, build the graph, and train the model.

## License
MIT License

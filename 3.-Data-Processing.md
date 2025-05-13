

# **3. Data Processing**

## 3.1 Overview

Accurate PTM prediction across diverse biological contexts requires multi-modal input processing. In the MARL-PTM framework, raw biological data are transformed into **numerically structured feature embeddings**, tailored for each specialized agent. This section outlines preprocessing steps, standardization methods, and dimensionality reduction techniques used to prepare high-quality state representations for reinforcement learning.

---

## 3.2 Data Modalities and Processing Pipelines

### 🧬 3.2.1 Protein Sequence Data → *Sequence Agent*

* **Source**: [UniProt](https://www.uniprot.org/)
* **Format**: FASTA amino acid sequences
* **Embedding Model**: ESM-2 or ProtBERT (pretrained transformer-based models)
* **Processing**:

  * Tokenize amino acid sequences (e.g., `M E T A L ...`)
  * Generate per-residue embeddings (e.g., 1280-dimensional vector)
  * Pad/truncate sequences to max length (e.g., 1024 residues)
* **Output**: `E_seq ∈ ℝ^(L×1280)` (where *L* is sequence length)
* **Usage**: Input state for the **Sequence Agent**

---

### 🧬 3.2.2 Protein Structure Data → *Structure Agent*

* **Source**: [PDB](https://www.rcsb.org/) and [AlphaFold DB](https://alphafold.ebi.ac.uk/)
* **Tools**: Biopython `Bio.PDB`, DSSP, MDTraj
* **Structural Features**:

  * **RSA**: Relative solvent accessibility
  * **DSSP**: Secondary structure class
  * **pLDDT**: Confidence scores from AlphaFold
  * **Distance maps**: Residue-residue spatial proximity
* **Processing**:

  * Parse `.pdb` or `.cif` files
  * Normalize RSA to 0–1 scale
  * One-hot encode DSSP classes
  * Extract pLDDT and construct spatial proximity matrix
* **Output**: `E_struct ∈ ℝ^(L×256)` (compressed structural vector)
* **Usage**: Input state for the **Structure Agent**

---

### 🔗 3.2.3 Pathway Interaction Networks → *Graph Agent*

* **Source**: [STRING](https://string-db.org/), [KEGG](https://www.genome.jp/kegg/), [Reactome](https://reactome.org/)
* **Structure**: Protein-pathway graphs
* **Tools**: NetworkX, PyTorch-Geometric
* **Graph Construction**:

  * Nodes: Proteins and pathways
  * Edges: Interactions with weights (confidence scores, functional annotations)
* **Embedding Models**:

  * **GraphSAGE**: Aggregates neighborhood features
  * **GAT (Graph Attention Network)**: Weighs neighbors by relevance
* **Processing**:

  * Convert knowledge graph to adjacency list
  * Normalize edge weights
  * Embed using pre-trained or end-to-end GNN
* **Output**: `E_graph ∈ ℝ^(|V|×128)` (node embeddings)
* **Usage**: Node state for the **Graph Agent**

---

### 🧬 3.2.4 Gene Expression Data → *Expression Agent*

* **Sources**: [GTEx](https://gtexportal.org/home/), [TCGA](https://portal.gdc.cancer.gov/)
* **Format**: TPM/FPKM gene expression matrices
* **Preprocessing**:

  * Log-transform expression: `log2(TPM + 1)`
  * Z-score normalization across samples
  * Principal Component Analysis (PCA) to reduce dimensionality
  * **WGCNA** to extract co-expression modules
* **Processing**:

  * Merge datasets by gene symbols
  * Select top *k* tissue/disease-specific genes
  * Compress to latent expression vectors
* **Output**: `E_expr ∈ ℝ^128` per protein (or linked transcript)
* **Usage**: Input state for the **Expression Agent**

---

### 🧬 3.2.5 Proteoform Domain Data → *Proteoform Agent*

* **Source**: UniProt isoform annotations, alternative splicing data
* **Format**: Mapping from canonical → isoform sequences
* **Processing**:

  * Align canonical and isoform sequences
  * Extract isoform-specific domains and missing regions
  * Annotate PTM sites with isoform-specific feasibility
* **Representation**:

  * Binary mask vector for isoform accessibility at each residue
  * Optional: domain type embeddings
* **Output**: `E_protform ∈ ℝ^(L×d)` (e.g., *d = 64* for domains)
* **Usage**: Input state for **Proteoform Agent**

---

## 3.3 Standardization and Alignment

* **Residue-wise Mapping**: All features must align per residue index.
* **Missing Data Handling**:

  * If structure is missing → zero-vector or mask in structure agent.
  * If expression is unavailable → use median vector or skip.
* **Batching Strategy**: Group proteins by length buckets (e.g., 512, 1024, 2048) to enable parallelism.

---

## 3.4 Summary Table

| **Modality**        | **Vector Dim** | **Used By**      | **Techniques**                    |
| ------------------- | -------------- | ---------------- | --------------------------------- |
| Sequence Embedding  | 1280/residue   | Sequence Agent   | ESM-2 / ProtBERT                  |
| Structural Features | \~256/residue  | Structure Agent  | RSA, DSSP, pLDDT                  |
| Pathway Graph       | 128/node       | Graph Agent      | GraphSAGE / GAT                   |
| Expression Profile  | 128            | Expression Agent | PCA + WGCNA                       |
| Proteoform Domain   | 64/residue     | Proteoform Agent | Isoform alignment, domain mapping |


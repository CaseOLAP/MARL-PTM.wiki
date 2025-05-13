

# **2. Core System Architecture**

## 2.1 Overview

The MARL-PTM architecture is designed as a **modular ensemble of specialized agents**, each of which captures a distinct biological layer relevant to post-translational modification (PTM) site prediction. The system operates as a **multi-agent reinforcement learning environment**, where each agent receives modality-specific input, learns an independent policy, and contributes to the collective decision-making process through a centralized **PTM Integration Agent**. Feedback is dynamically regulated via a biologically informed **Reward Agent**.

This architecture reflects the way PTM events are orchestrated in cells — through the interplay of sequence patterns, structural accessibility, pathway involvement, transcriptomic regulation, and isoform-specific protein configurations.

---

## 2.2 System Components

The architecture is organized into **four primary layers**:

### 🧬 **1. Biological Input Modalities (Data Sources)**

Each data source corresponds to a unique biological modality:

| **Modality**            | **Source**                  | **Preprocessing**                            |
| ----------------------- | --------------------------- | -------------------------------------------- |
| Protein Sequence        | UniProt                     | ESM-2 embeddings (1280D per residue)         |
| Protein Structure       | AlphaFold / PDB             | RSA, DSSP, pLDDT, contact maps               |
| Pathway Interaction     | STRING, KEGG, Reactome      | GraphSAGE / GAT embeddings (128D per node)   |
| Gene Expression Profile | GTEx, TCGA                  | PCA + WGCNA for co-expression module vectors |
| Proteoform Domain Data  | UniProt isoform annotations | Sequence/structure isoform alignments        |

---

### 🧠 **2. Specialized RL Agents (Core Predictive Units)**

Each agent observes only its respective biological state, maintains an independent policy via deep reinforcement learning (e.g., DQN), and outputs a probability or binary classification for each potential PTM site.

| **Agent**            | **Input Features**                     | **Learning Target**                               |
| -------------------- | -------------------------------------- | ------------------------------------------------- |
| **Sequence Agent**   | Residue embeddings from transformer    | Motif-based PTM detection                         |
| **Structure Agent**  | RSA, DSSP, pLDDT, contact maps         | Accessibility-aware PTM evaluation                |
| **Graph Agent**      | Graph embeddings (GNNs)                | Pathway-context-aware PTM site scoring            |
| **Expression Agent** | PCA-reduced expression + WGCNA modules | Tissue/disease-specific PTM prioritization        |
| **Proteoform Agent** | Isoform-specific residues and features | Filtering of PTMs restricted to specific isoforms |

Each agent outputs a confidence score or action vector, `a_i`, indicating the probability of a PTM at each residue.

---

### 🧩 **3. PTM Integration Agent (Meta-Policy)**

This central agent:

* Receives the predictions from all agents: `a_seq, a_struct, a_graph, a_expr, a_protform`
* Concatenates or aggregates them into a joint state vector
* Learns a meta-policy to make the final PTM prediction: `a_final = πPTM(a_1, ..., a_n)`
* Incorporates attention or gating mechanisms to assign dynamic weight to agent inputs

The integration agent **does not directly observe raw features**, only the intermediate actions or representations from agents.

---

### 🧠 **4. Reward Agent (Feedback Mechanism)**

The Reward Agent:

* Observes the prediction outcome (correct/incorrect)
* Computes a reward vector `r_i` for each agent using a **biological reward matrix** (as defined in the table you approved)
* Reward components include:

  * **Correctness & confidence**
  * **Biological coherence** (e.g., accessibility, pathway match)
  * **Inter-agent agreement**
* Optionally incorporates **LLM-guided reward shaping** if enabled

This agent ensures that feedback is **biologically meaningful**, not just accuracy-driven.

---

## 2.3 Information Flow

Here’s the **stepwise flow** in the MARL-PTM system:

1. **Input Parsing**: Protein instance is retrieved with all five biological modalities.
2. **Feature Extraction**: Embeddings and numeric vectors are derived for each modality.
3. **Parallel Agent Execution**: Each agent makes independent predictions on the PTM likelihood for each residue.
4. **Integration**: PTM Agent aggregates these outputs into a final decision.
5. **Evaluation**: The system compares predictions with experimental ground truth.
6. **Reward Assignment**: Reward Agent computes modality-specific rewards and updates each agent’s policy.
7. **Learning Loop**: All agents update their Q-networks based on their rewards and observed transitions.

---

## 2.4 Diagram

The architecture visually flows from **left (data input)** to **right (reinforcement learning loop and integration)**. I’ll now generate this clean and technically accurate system diagram for you.


```
+------------------------+      +---------------------+      +-------------------------+      +------------------------+
|  Protein Sequences     | ---> |   Sequence Agent     | ---> |                         |      |                        |
+------------------------+      +---------------------+      |                         |      |                        |
+------------------------+      +---------------------+      |                         |      |                        |
|  Protein Structures    | ---> |   Structure Agent    | ---> |                         |      |                        |
+------------------------+      +---------------------+      |                         |      |                        |
+------------------------+      +---------------------+      |                         | ---> |                        |
|  Pathway Graph Data    | ---> |   Graph Agent        | ---> |   PTM Integration Agent | ---> |  Predicted PTM Sites   |
+------------------------+      +---------------------+      |     (Meta-policy layer) |      |                        |
+------------------------+      +---------------------+      |                         |      |                        |
|  Expression Profiles   | ---> |   Expression Agent   | ---> |                         |      |                        |
+------------------------+      +---------------------+      |                         |      |                        |
+------------------------+      +---------------------+      |                         |      |                        |
|  Proteoform Domains    | ---> |   Proteoform Agent   | ---> |                         |      |                        |
+------------------------+      +---------------------+      +-------------------------+      +------------------------+
                                                                 |
                                                                 |
                                                                 v
                                                      +------------------------+
                                                      |     Reward Agent       |
                                                      |  - Correctness Score   |
                                                      |  - Confidence Score    |
                                                      |  - Contextual Match    |
                                                      |  - Agent Agreement     |
                                                      +------------------------+
                                                                 |
                                                                 v
                                                      +------------------------+
                                                      |    Policy Updates      |
                                                      | (RL learning per agent)|
                                                      +------------------------+
```
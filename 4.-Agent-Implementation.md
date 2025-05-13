# **4. Agent Implementation**

## 4.1 Overview

Each biological modality in the MARL-PTM framework is handled by a dedicated **Reinforcement Learning (RL) agent**, which receives its own structured input, maintains a unique policy network, and independently learns to score or classify PTM sites. These agents operate in parallel and contribute coordinated outputs to the **PTM Integration Agent**, forming a biologically modular intelligence layer.

All agents are implemented using **Deep Q-Networks (DQN)** by default, but the framework supports actor-critic variants for future extensions.

---

## 4.2 Agent Environment Definition

Each agent operates in a **Markov Decision Process (MDP)** with the following elements:

| **Component**      | **Definition**                                                         |
| ------------------ | ---------------------------------------------------------------------- |
| **State (s)**      | Input modality embeddings (e.g., `E_seq`, `E_struct`)                  |
| **Action (a)**     | Binary or continuous prediction of PTM at a residue: {0,1} or ∈ \[0,1] |
| **Reward (r)**     | Scalar feedback from the **Reward Agent** (customized per agent)       |
| **Transition (T)** | Next input (if sequential), or self-same (static protein input)        |
| **Policy (π)**     | Learned Q-function or actor-critic mapping states to actions           |

Each agent’s environment is identical in setup, but operates on **modality-specific state spaces**.

---

## 4.3 Agent-Specific Architecture & Function

### 🧠 **4.3.1 Sequence Agent**

* **Input**: `E_seq ∈ ℝ^(L×1280)` (residue-wise ESM-2 embeddings)
* **Network**:

  * 1D convolution or Transformer block
  * Feedforward layers to output PTM score per residue
* **Output**: `Q_seq(s, a)` → PTM probability per residue
* **Special Focus**: Captures linear motifs and conserved patterns

---

### 🧠 **4.3.2 Structure Agent**

* **Input**: `E_struct ∈ ℝ^(L×256)` (RSA, DSSP, pLDDT, spatial maps)
* **Network**:

  * Graph-based proximity encoder or attention block
  * MLP with sigmoid classifier
* **Output**: `Q_struct(s, a)`
* **Special Focus**: Penalizes buried or inaccessible residues, rewards surface-accessible ones

---

### 🧠 **4.3.3 Graph Agent**

* **Input**: Graph `G = (V, E)` with node embeddings `E_graph ∈ ℝ^(|V|×128)`
* **Network**:

  * GNN layers (GraphSAGE or GAT)
  * Readout per residue (mapped via protein identity)
* **Output**: `Q_graph(s, a)`
* **Special Focus**: Pathway and interaction context scoring

---

### 🧠 **4.3.4 Expression Agent**

* **Input**: `E_expr ∈ ℝ^128` (compressed PCA/WGCNA vector)
* **Network**:

  * Dense layer + attention over gene module alignment
  * Output residue-wise PTM likelihood
* **Output**: `Q_expr(s, a)`
* **Special Focus**: Tissue/disease relevance of PTM expression patterns

---

### 🧠 **4.3.5 Proteoform Agent**

* **Input**: `E_protform ∈ ℝ^(L×64)` (isoform-specific binary mask + domain embeddings)
* **Network**:

  * Gating layer to mask inaccessible residues
  * Dense + sigmoid prediction layer
* **Output**: `Q_protform(s, a)`
* **Special Focus**: Isoform-restricted PTMs (e.g., domain-only sites)

---

## 4.4 PTM Integration Agent

* **Input**: Concatenated vector `[Q_seq, Q_struct, Q_graph, Q_expr, Q_protform]`
* **Network**:

  * Attention-based fusion block
  * Global MLP with output `Q_final(s, a)`
* **Function**:

  * Learns a meta-policy that dynamically weighs agent confidence
  * Final decision layer for PTM site prediction
  * Can include auxiliary loss terms for inter-agent agreement

---

## 4.5 Reward Agent

* **Input**: `Ground truth PTM labels`, agent outputs, confidence scores, pathway/structure context
* **Function**:

  * Computes reward per agent using the matrix defined earlier
  * Examples:

    * +3 if structure agent predicts accessible site correctly
    * −2 if graph agent predicts a PTM not supported by any known pathway
  * Optionally adjusts weights based on training dynamics
* **Extension**:

  * Can integrate **LLM-assisted reward shaping** in future versions

---

## 4.6 Shared Learning Configuration

| **Feature**     | **Implementation**                               |
| --------------- | ------------------------------------------------ |
| Replay Buffer   | Per-agent buffer of `(s, a, r, s')` tuples       |
| Target Networks | Soft or hard update for stable learning          |
| Discount Factor | γ = 0.95 (favor long-term confidence)            |
| Batch Size      | e.g., 64 proteins per update                     |
| Exploration     | ε-greedy with decaying ε                         |
| Optimizer       | Adam or RMSprop                                  |
| Loss            | MSE (DQN) or Policy Gradient (if A2C used later) |

---

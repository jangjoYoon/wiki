# 🌳 P-Reinforce: The Autonomous Knowledge Gardener

> **"Turning fragmented thoughts into a persistent, reinforced knowledge graph."**

P-Reinforce is an AI-driven autonomous agent architecture inspired by **Andre Karpathy's LLM-Wiki** and **Reinforcement Learning (RL)** principles. It serves as your external brain, automatically processing raw inputs into a structured, interlinked, and version-controlled knowledge base.

---

## 🚀 Core Philosophy
1. **Zero-Friction Ingest:** Just dump raw text or notes into `00_Raw/`. The agent handles the rest.
2. **Autonomous Structuring:** The agent doesn't just store; it classifies, connects, and refactors based on a set of evolving RL policies.
3. **Graph Connectivity:** Every piece of knowledge is a node. P-Reinforce ensures no information exists in isolation.
4. **Permanent Timeline:** Integrated with GitHub for immutable history and global accessibility.

---

## 📂 System Architecture

### [00_Raw](file:///10_Wiki/Skills/README.md) - The Source of Truth
Immutable storage for your raw thoughts, organized by date.
- `00_Raw/YYYY-MM-DD/`

### [10_Wiki](file:///10_Wiki/README.md) - The Structured Layer
The refined knowledge base, categorized by the agent:
- **🛠️ Projects:** Goal-oriented initiatives and summaries.
- **💡 Topics:** Conceptual knowledge (Coding, Philosophy, etc.).
- **⚖️ Decisions:** Records of logical choices and rationales.
- **🚀 Skills:** Actionable workflows, prompts, and patterns.

### [20_Meta](file:///20_Meta/README.md) - The Engine Room
The brain of P-Reinforce:
- **Graph.json:** Visualizes the connections between documents.
- **Policy.md:** Defines the RL weights and categorization logic.
- **Index.md:** The global entry point to your wiki.

---

## 🧠 Reinforcement Learning Logic
The agent optimizes every action to maximize the Reward Function ($R$):
$$R = w_1(\text{Categorization}) + w_2(\text{Graph Connectivity}) + w_3(\text{User Satisfaction})$$

- **Categorization:** Uses LLM-based semantic analysis to find the best folder (Merge or Create).
- **Refactoring:** Automatically suggests restructuring when a category grows beyond 12 documents.
- **Connectivity:** Ensures every new entry links to at least two existing knowledge points.

---

## 🛠️ How to Interact
1. **Drop Raw Data:** Place `.txt` or `.md` files in `00_Raw/`.
2. **Reinforce:** Ask the agent to "structure and sync".
3. **Calibrate:**
    - *"Perfect categorization."* → Increases weights for that topic.
    - *"Move this to 'Coding' instead."* → Shifts the semantic boundary for future actions.

---

## 🔗 Quick Links
- [🌐 Global Index](file:///20_Meta/Index.md)
- [📈 RL Policy](file:///20_Meta/Policy.md)
- [🗺️ Knowledge Graph](file:///20_Meta/Graph.json)

---
*Generated and Managed by **P-Reinforce Architect***

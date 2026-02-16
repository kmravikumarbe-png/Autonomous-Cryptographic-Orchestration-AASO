# AASO: Adaptive Autonomous Security Orchestrator

Adaptive Autonomous Security Orchestrator (AASO) is a state-of-the-art research framework for cloud security orchestration. It combines Multi-Agent Deep Reinforcement Learning (MA-DRL), Graph Neural Networks (GNN), and Physics-Aware reward regularizers to detect and mitigate intrusions while maintaining strict system integrity.

## 🚀 Key Features
- **GNN-Based Topology Awareness**: Maps cloud network dependencies to detect lateral movement.
- **Physics-Regularized RL**: Learning constraints that honor system integrity (IMT-EAGIS locks).
- **Cognitive Integrity Auditor (CIA)**: A transformer-based watchman detecting stealthy tampering.
- **XAI (Explainable AI)**: Automated "Signed Rationales" for every security action using SHAP.

## 📂 Project Structure
```text
AASO_Security_Orchestrator/
├── data/               # Raw and processed datasets (UNSW-NB15, BETH)
├── models/             # Saved trained MA-DRL agents
├── notebooks/          # Research notebooks for Phase A-E visualizations
├── reports/            # Benchmark CSVs and high-resolution figures
├── src/                
│   ├── phase1_data/    # Data Engineering & Graph Construction
│   ├── phase2_intel/   # RL Environment & Agent Training
│   ├── phase3_xai/     # Explainability & SHAP implementation
│   └── phase4_bench/   # Validation & Comparative Benchmarking
└── requirements.txt    # Project dependencies
```

## 🛠️ Implementation & Usage

### 1. Setup Environment
Ensure you have Python 3.13+ installed.
```bash
pip install -r requirements.txt
```

### 2. Run Benchmarking & Validation
To generate the final comparative reports and performance visualizations:
```bash
python src/phase4_benchmarking/generate_report.py
```

### 3. Generate Research Figures
Specialized scripts are available in each phase to generate publication-grade figures:
- **Phase A (Topology)**: `src/phase1_eda/generate_thesis_figs.py`
- **Phase B (Stability)**: `src/phase2_intelligence/generate_stability_figs.py`
- **Phase C (Explainability)**: `src/phase3_explainability/generate_xai_figs.py`
- **Phase E (Ablation)**: `src/phase4_benchmarking/generate_ablation_chart.py`

## 📊 Final Research Outcomes
| Model | Detection F1 | PVS (Safety) | Transparency |
| :--- | :--- | :--- | :--- |
| **AASO (Proposed)** | **0.98+** | **< 0.1%** | **High** |
| Standard DQN | 0.89 | 12.4% | Low |
| CNN-LSTM | 0.91 | 18.5% | Medium |

---
**Author:** Ravikumar | **Field:** Cloud Security & AI

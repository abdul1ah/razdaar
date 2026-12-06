# Razdaar

**Secure Federated Learning for Multimodal Breast Cancer Analysis**

Final Year Project — BS Artificial Intelligence (2023–2027), Faculty of Computer Science and Engineering (FCSE), Ghulam Ishaq Khan Institute of Engineering Sciences and Technology (GIKI).

## Overview

Razdaar is a privacy-preserving federated learning framework for multimodal mammography analysis targeting South Asian populations. It adapts a single frozen pretrained vision-language model (4-bit QLoRA) equipped with a lightweight vision-encoder classification head and separated vision/language LoRA adapters across isolated institutional workspaces on NVIDIA FLARE, coordinated by a guarded two-tier agent layer (outer-loop Auto-FL + custom LangGraph in-loop orchestration) and recorded in an append-only, SHA-256 hash-chained experiment ledger.

## Team

| Member | Roll No. | Role |
|---|---|---|
| Arfah Habib | 2023127 | Data Engineering & Harmonisation Lead |
| Muhammad Abdullah | 2023342 | Multimodal ML Engineer |
| Umme Habiba Malik | 2023737 | Classification & Evaluation Lead |
| Zermine Wajid | 2023786 | Federated Learning Engineer |

* **Supervisor:** Dr. Khurram Jadoon
* **Co-Supervisor:** Dr. Shahab Ansari

## Branch Naming Convention (Jira Integration)

Include the uppercase Jira work item key (`RAZ-<id>`) in branch names, commit messages, and PR titles so work links automatically to our Jira Kanban board:

```text
<type>/RAZ-<id>-<short-kebab-description>
```

Examples: `feat/RAZ-12-inbreast-preprocessing`, `fix/RAZ-20-latin1-decoding`, `exp/RAZ-25-vlm-pilot`, `docs/RAZ-30-onboarding`.

## Disclaimer

> **Research Prototype Only:** This software is developed strictly for academic research and evaluation. It is not a medical device and shall not be used for clinical diagnosis or patient care.

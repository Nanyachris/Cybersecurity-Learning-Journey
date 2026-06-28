# 🛡️ Cybersecurity Analyst Learning Journey & Lab Portfolio

Welcome to my central tracking repository! This space serves as a live, fully documented technical journal of my path toward becoming a **Cybersecurity Analyst**, specializing in **Security Operations Center (SOC) Engineering, Incident Response, and AI System Defense**.

Here, I document hands-on lab completions, active engineering projects, automated detection scripts, and core architecture notes from my training.

---

## 📈 Live Progress Matrix

| Pillar | Focus Area | Status | Core Toolkit / Platforms |
| :--- | :--- | :--- | :--- |
| **🛡️ SecOps & Triage** | Log Analysis, Threat Triage, Incident Playbooks | **Active** | SkillBit Labs, Windows Event Logs, Syslog |
| **🐍 Automation** | Custom Python Scripting, Regex Parsing, Log Filtering | **Active** | Python 3, VS Code, Git/GitHub |
| **🤖 AI & LLM Security**| Tokenization, Embeddings, Prompt Injection Defenses | **Active** | TRI AI Saturdays (Cohort 10 / Google DeepMind) |
| **☁️ Cloud Infrastructure**| AWS S3 Object Locking, 3-2-1-1-0 Backup Rules | **Planned** | AWS Console, CloudTrail |

---

## 🧪 Hands-On Lab Registry (SkillBit Labs & Projects)

### 📁 Project 1: Automated Security Log Analyzer
* **Objective:** Built a lightweight Python engine to parse raw, unstructured server log streams and instantaneously isolate high-priority system warnings.
* **Core Skills Verified:** Explicit File I/O stream optimization, string cleaning via context managers, data pipeline structuring.
* **Repository Link:** `[Link to your Security-Log-Analyzer repository]`

### 📁 SkillBit Lab Log

| Date | Lab Category | Lab / Scenario Name & Objective | Core Defensive Takeaway |
| :--- | :--- | :--- | :--- |
| 2026-06-28 | **Log Analysis** | *Threat Filtering Foundations* | Isolated malicious indicators of compromise (IoCs) out of raw text data. |
| *Upcoming* | **AI Security** | *Prompt Injection Matrix* | Explored boundary checking for Large Language Models. |

---

## 🧠 Core Architecture Notes

### 1. Incident Response & Data Preservation
* **The 3-2-1-1-0 Rule:** Maintained as a foundational security framework for resilience:
  * **3** copies of production data.
  * **2** different storage media types.
  * **1** offsite location.
  * **1** immutable/air-gapped copy (e.g., leveraging **AWS S3 Object Lock** WORM configurations to prevent ransomware modification).
  * **0** errors during automated backup restoration testing.

### 2. Natural Language Processing as a Defense Vector (TRI AI Saturdays)
* **Tokenization & Embeddings:** Before security text alerts or model prompts can be processed by an AI engine, strings are parsed into structural **Tokens** and transformed into high-dimensional vector coordinates (**Embeddings**). 
* Understanding how models group words geometrically helps engineers build robust guardrails against adversarial input manipulations.

---

## 🛠️ Security Engineering Environment
* **Host Operating System:** Windows 11
* **Development IDE:** Visual Studio Code & Google Colab
* **Version Control Pipeline:** Git Core engine via PowerShell

---

## 📬 Connect & Track My Growth
* **GitHub Profile:** [github.com/NanyaChris](https://github.com/NanyaChris)
* **Technical Writing & Case Studies:** [Your Medium Profile Link]

---
*“An analyst is only as good as their data visibility. Documenting the blueprint of the defense is step zero.”*

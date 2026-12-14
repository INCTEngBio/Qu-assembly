# ⚛️ Qu-assembly: Foundational Purely Quantum DNA Identification & BioBloQu Assembly Primitive

[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Qiskit](https://img.shields.io/badge/Qiskit-Grover%20Oracle-6929C4?logo=qiskit&logoColor=white)](https://qiskit.org/)
[![Qiskit Aer](https://img.shields.io/badge/Backend-AerSimulator-0F766E)](https://github.com/Qiskit/qiskit-aer)
[![Scope](https://img.shields.io/badge/Scope-Proof--of--Concept%20Primitive-D97706)](#overview)

**Qu-assembly** (`QuAssembly.py`) is the foundational purely quantum proof-of-concept primitive connecting localized Grover-based target scar identification with *in silico* biological cassette insertion (`BioBloQu`). It demonstrates end-to-end quantum target detection on Qiskit `AerSimulator` paired with single-pass replacement of target loci using a 4-part synthetic DNA block.

> **Need whole-genome scalability (kb, Mb, Gb+)?** Use the scalable hybrid QRAM successor: **[QuRAM-assembly](https://github.com/INCTEngBio/QuRAM-assembly)**, featuring constant-memory $O(1)$ disk-to-disk streaming, 9-qubit non-Clifford $\text{MCP}(\pi)$ phase-kickback validation, 5-part 100-bp cassette ORF & junction homopolymer audits, $3' \to 5'$ reverse splicing, and NISQ noise benchmarking.

---

## 🏗️ Quantum-to-Assembly Workflow

```mermaid
flowchart LR
    A[Target Scars &<br/>Reference Segment] -->|5-Base Prefix<br/>5 Qubits| B[Grover Circuit<br/>H + Oracle + Diffuser]
    B -->|1,024 Shots| C[AerSimulator<br/>Peak Probability]
    C --> D[In Silico Replacement<br/>4-Part BioBloQu Block]
    D --> E[Reconstructed Sequence<br/>& Probability Bar Chart]
```

---

## ✨ Key Features

* **Localized 5-Qubit Grover Identification:** Extracts a 5-base signature (`target[:5]`) from each target scar, executes superposition initialization, a multi-controlled `MCXGate` phase oracle (`nucleotide_oracle`), and Grover diffusion (`diffusion_operator`) on `AerSimulator` (`1,024` shots).
* **Built-In 4-Part Synthetic Construct (`bio_block`):** Combines a prefix/coding segment (`GCCACCATGGTGAGCAAGGGCGAGGCT`), RBS motif (`AGGAGG`), enzyme coding sequence (`enzyme_seq`), and terminator/poly-A motif (`AATAAA`).
* **Self-Contained Proof-of-Concept Dataset:** Ships with a built-in reference DNA sequence and two 20-nt target scars (`AAAATCTGTCATAAATTATC` and `ATTATTCTCCTTTCTTTAGT`) for immediate zero-input execution.
* **Console & Visual Reporting:** Prints the detected target, peak measurement probability, and full reconstructed sequence to the terminal, followed by a Matplotlib comparison chart against the ideal probability baseline (`1.0`).

---

## 📦 Requirements & Dependencies

| Dependency | Role |
| :--- | :--- |
| **Python 3.8+** | Runtime environment |
| **Qiskit** | Quantum circuits, `MCXGate`, and transpilation |
| **Qiskit Aer** (`qiskit-aer`) | Local `AerSimulator` execution |
| **NumPy** | Numerical support |
| **Matplotlib** | Scar identification probability bar chart |

---

## 💻 Installation

### 1. Clone the Repository (All Platforms)
```bash
git clone [https://github.com/INCTEngBio/Qu-assembly.git](https://github.com/INCTEngBio/Qu-assembly.git)
cd Qu-assembly
```

### 2. Environment Setup & Dependency Installation

#### 🐧 Ubuntu / Debian Linux
```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv python3-tk

python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install qiskit qiskit-aer numpy matplotlib
```

#### 🐧 Other Linux Distributions (Fedora / Arch)
```bash
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install qiskit qiskit-aer numpy matplotlib
```

#### 🪟 Windows (PowerShell)
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install qiskit qiskit-aer numpy matplotlib
```

#### 🪟 Windows (Command Prompt / CMD)
```cmd
python -m venv venv
venv\Scripts\activate.bat
python -m pip install --upgrade pip
pip install qiskit qiskit-aer numpy matplotlib
```

---

## 🚀 Step-by-Step Execution Guide

### Step 1 — Customize Sequences (Optional)
Open `QuAssembly.py` to modify the built-in targets, host segment, or biological cassette if desired:
```python
target_sequences = ['AAAATCTGTCATAAATTATC', 'ATTATTCTCCTTTCTTTAGT']
database_sequence = '...'  # Built-in reference sequence
enzyme_seq = "ATGCCACGCAGTAGATGCACTGGTGCTGGCCGCCACGACCGAAAGTCTGCTGCTAA"
bio_block = "GCCACCATGGTGAGCAAGGGCGAGGCT" + "AGGAGG" + enzyme_seq + "AATAAA"
```

### Step 2 — Run the Script
```bash
# Linux / Ubuntu
python3 QuAssembly.py

# Windows
python QuAssembly.py
```

### Step 3 — Inspect Inputs & Outputs
* **Input:** Pre-loaded inside `QuAssembly.py` (no interactive prompts required).
* **Console Output:** For each target scar, prints:
  * Detected target sequence (`Alvo detectado`)
  * Measured peak quantum probability (`Probabilidade`)
  * Complete reconstructed DNA sequence containing the inserted `BioBloQu` cassette
* **Visual Output (Matplotlib Window):** Displays **Quantum Probability of Scar Site Identification**, comparing detected probabilities for `Scar 1` and `Scar 2` against the ideal probability line (`1.0`).

---

## 🔗 Related Repositories

* **Scalable Hybrid Version:** [QuRAM-assembly](https://github.com/INCTEngBio/QuRAM-assembly)
* **Companion Purely Quantum Primitive:** [Qu-search](https://github.com/INCTEngBio/Qu-search)
* **Scalable Hybrid Pattern Search:** [QuRAM-search](https://github.com/INCTEngBio/QuRAM-search)

---

## 👥 Authors

* **Deborah Bambil**
* **Patrícia Verdugo Pascoal**
* **Elíbio Leopoldo Rech Filho**
* **Rayane Nunes Lima**
* **Marco Antônio de Oliveira**
* **Luisa Mayumi Arake de Tacca**

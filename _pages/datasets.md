---
layout: archive
title: "Datasets, Notebooks & Workflows"
permalink: /datasets/
author_profile: true
---

Below is a collection of open-source computational tools, end-to-end molecular modeling workflows, interactive Jupyter notebooks, and structural biology datasets developed during my research. Open-source repositories and notebooks can be explored directly on GitHub, while raw MD trajectories prior to publication are available upon request.

---

## 🚀 Open-Source Tools & End-to-End Workflows

### 1. Pose2D Analysis — Interactive 2D Protein–Ligand Interaction Diagram Editor

* **Repository:** [github.com/mohyeddine-taleb/pose2d-analysis](https://github.com/mohyeddine-taleb/pose2d-analysis)
* **Stack:** `Python` · `RDKit` · `Interactive SVG Editor` · `Windows / macOS / Linux` · `MIT License`

An open-source, 100% local and offline **PoseView-style 2D protein–ligand interaction diagram editor** powered by RDKit, built for generating publication-ready docking pose figures without manual vector-graphics post-processing.

* **ChimeraX-Exact Residue Zone Matching:** Matches residues within customizable heavy-atom Å cutoffs (`zone :<lig> <X Å>`) with interactive include/exclude and reclassification controls.
* **Interactive Drag-and-Drop Layout:** Draggable 2D chemical sidechains, residue/ligand labels, hydrophobic contours, and legend items, plus live `0°–360°` ligand rotation and H/V flipping.
* **Full Visual Customization:** Independent colors, dashed styles, Å distance labels, and cutoffs for hydrogen bonds, $\pi$-stacking, salt bridges, halogen bonds, and hydrophobic contacts.
* **Publication-Ready Exports:** One-click tight-cropped transparent **vector SVG**, **300-DPI PNG**, and **CSV / Excel (`.xlsx`)** interaction tables.

<img src="/images/pose2d_analysis.jpg" alt="Pose2D Analysis — Interactive 2D Protein-Ligand Interaction Diagram Editor" style="max-width: 100%; border-radius: 6px; margin-top: 0.75rem; border: 1px solid #e5e7eb;">

---

### 2. Molecule Diffusion & Membrane Permeation MD Workflow

* **Repository:** [github.com/mohyeddine-taleb/molecule-diffusion-md-workflow](https://github.com/mohyeddine-taleb/molecule-diffusion-md-workflow)
* **Stack:** `ORCA 6.0 (DFT)` · `ACPYPE (GAFF)` · `MemGen` · `GROMACS 2025+` · `Python` · `JupyterLab`

A modular, molecule- and lipid-agnostic **7-stage computational workflow** for quantifying small-molecule self-diffusion in bulk water and passive permeation across hydrated lipid bilayers, complete with portable HPC shell scripts and JupyterLab analysis notebooks.

* **Quantum & Topology Preparation:** Avogadro2 pre-minimization, **ORCA 6.0 DFT** optimization (`PBE0/def2-TZVPD-D3BJ`) with CHelpG partial charges, and automated **Antechamber / ACPYPE** GAFF topology generation.
* **Bulk Water Self-Diffusion:** TIP3P explicit-solvent MD (500 ns) with trajectory unwrapping, FFT block-averaged MSD (`gmx msd`), and Yeh–Hummer finite-size diffusion correction.
* **Membrane Permeation & Umbrella Sampling:** **MemGen** lipid bilayer equilibration, Z-axis steered MD pulling (GROMACS 2025+ compatible), and umbrella sampling with automated WHAM histogram gap detection (`detect_wham_gaps.py`).
* **Thermodynamic & Kinetic Analysis:** JupyterLab notebooks computing the WHAM Potential of Mean Force (PMF), Hummer local diffusivity $D(z)$, membrane permeability $P_m$, partition coefficient $K_{\text{lip/wat}}$, and solute orientation tilt $\theta(z)$.

<img src="/images/molecule_diffusion_workflow.jpg" alt="Molecule Diffusion and Membrane Permeation MD Workflow" style="max-width: 100%; border-radius: 6px; margin-top: 0.75rem; border: 1px solid #e5e7eb;">

---

## 🛠️ In Development

### Docking Hub — End-to-End Molecular Docking & Virtual Screening Server
* **Status:** **In Active Development** *(Public release coming soon)*

A unified web application and server platform designed to streamline the complete structure-based virtual screening pipeline in one interface:
* **Automated File & Structure Preparation:** Receptor/protein preparation, ligand library preparation, and docking input file generation.
* **Virtual Screening Execution:** Interactive binding-site / grid-box configuration and automated batch docking runs for screening campaigns.
* **Integrated Post-Docking Analysis:** Automated pose ranking, scoring summaries, and 2D/3D interaction visualization.

---

## 🧬 Interactive Jupyter Notebooks & AI Pipelines

### 1. TSPO Cross-Species Conservation & Polymorphism Analysis
**Description:** Automated sequence analysis pipeline using **Biopython** and NCBI Entrez to fetch cross-species TSPO sequences (*Homo sapiens*, *Rattus norvegicus*, *Mus musculus*, *Bacillus cereus*), compute pairwise global alignments, generate percent identity heatmaps, and map residue conservation across the 5 transmembrane domains. Specifically highlights the **Ala147Thr polymorphism (rs6971)** in human TSPO and its impact on PET radioligand binding.  
🔗 **Explore Notebook on GitHub:** [`TSPO_conservation_analysis.ipynb`](https://github.com/mohyeddine-taleb/mohyeddine-taleb.github.io/blob/main/notebooks/TSPO_conservation_analysis.ipynb)

### 2. Graph Neural Networks (GNN) & Deep Learning for Molecular Docking
**Description:** End-to-end deep learning pipeline combining **RDKit** and **PyTorch Geometric (PyG)** to predict protein–ligand binding free energies directly from molecular graph topologies. Trained and evaluated on systematic docking data generated during my PhD research across all available TSPO structural states (**BcTSPO**, **mTSPO**, **RsTSPO**, and **MD conformational clusters C0–C6**), bridging high-throughput ensemble docking with deep learning surrogate screening.  
🔗 **Explore Notebook on GitHub:** [`GNN_Molecular_Docking_ML.ipynb`](https://github.com/mohyeddine-taleb/mohyeddine-taleb.github.io/blob/main/notebooks/GNN_Molecular_Docking_ML.ipynb)

---

## 💻 Additional Molecular Modeling & Analysis Pipelines

### Automated High-Throughput Molecular Docking
**Description:** Automated Python workflows for batch AutoGrid map calculation and AutoDock 4.2 / AutoDock Vina genetic algorithm runs across multi-replicate and multi-target conformational libraries.

### High-Throughput MD Trajectory Analysis
**Description:** Custom analysis pipelines utilizing Python (**MDAnalysis**) and **GROMACS** tools to automate the extraction of key structural metrics:
* Root-Mean-Square Deviation (RMSD) & Fluctuation (RMSF)
* Radius of Gyration ($R_g$)
* Principal Component Analysis (PCA) for protein conformational dynamics
* Conformational clustering using CONAN tools

### Dynamic IGMPlot Non-Covalent Interaction Analysis
**Description:** Adaptation of the Independent Gradient Model (IGM) approach to analyze non-covalent interactions (van der Waals, hydrogen bonds, and steric repulsion) across MD simulation trajectories rather than static structures.

---

## 📦 Structural Biology Datasets

### BcTSPO Docking Poses & MD Trajectories
**Description:** A curated dataset containing high-confidence docking poses, scoring metrics, and explicit-solvent molecular dynamics trajectories evaluating the interaction between *Bacillus cereus* TSPO and structurally diverse small-molecule ligands. *(Available upon request.)*

---

## 📬 Contact for Sharing & Collaboration
If you are interested in using these tools, reproducing notebooks, or discussing collaborative projects:  
📧 [mohyeddinetb@gmail.com](mailto:mohyeddinetb@gmail.com) \| [mohyeddine.taleb@univ-reims.fr](mailto:mohyeddine.taleb@univ-reims.fr)

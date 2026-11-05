# Talk

Academic talk archive during my Ph.D. This repository keeps PDF versions of
group-meeting slides, proposal materials, and research updates. Each record
lists the talk date, title, and main topics for quick lookup.

The archive currently contains PDF files only. PowerPoint source files are kept
outside this repository.

## PDF Index

| Date | Title | File |
| --- | --- | --- |
| 2025-10-17 | Excited States and Luminescent Properties of Organic Systems | [2025_10_17GroupMeeting.pdf](2025_10_17GroupMeeting.pdf) |
| 2025-11-17 | Deep Learning-Based Electronic Structure Calculation Methods for Organic Functional Systems | [2025_11_17_Proposal.pdf](2025_11_17_Proposal.pdf) |
| 2025-11-28 | Molecular Excited States and Time-Dependent Density Functional Theory | [2025_11_28GroupMeeting.pdf](2025_11_28GroupMeeting.pdf) |
| 2026-01-15 | Molecular Excited States, Time-Dependent Density Functional Theory and Vibe-Coding with Agent | [2026_1_15GroupMeeting.pdf](2026_1_15GroupMeeting.pdf) |
| 2026-01-30 | Full Differentiable Exchange-Correlation Functional and Equivariant Graph Neural Network for Hamiltonian Prediction | [2026_01_30GroupMeeting.pdf](2026_01_30GroupMeeting.pdf) |
| 2026-03-12 | Equivariant Neural Network and Quantum Chemistry with OpenClaw | [2026_03_12GroupMeeting.pdf](2026_03_12GroupMeeting.pdf) |
| 2026-04-24 | Full Differentiable TDDFT Code for Neural Network XC Functional and Automatic Quantum Chemistry with OpenClaw | [2026_04_24GroupMeeting.pdf](2026_04_24GroupMeeting.pdf) |
| 2026-06-05 | Full Differentiable TDDFT Code for Neural Network XC Functional, Automatic Quantum Chemistry with OpenClaw and Attention Based Hamiltonian Learning Model | [2026_06_5GroupMeeting.pdf](2026_06_5GroupMeeting.pdf) |
| 2026-07-03 | After Full Differentiable TDDFT Code for Neural Network XC Functional, Multi-Configuration Self-Consistent Field in Excited State | [2026_07_3GroupMeeting.pdf](2026_07_3GroupMeeting.pdf) |
| 2026-07-23 | Year-End Summary: Full Differentiable TDDFT, Learning Hamiltonian from Natural SCF, and Auto-Research Agent for Materials Discovery | [2026_07_23GroupMeeting.pdf](2026_07_23GroupMeeting.pdf) |
| 2026-08-20 | From Skills to Loop: Auto-Research, LLM+Wiki, and Agentic Infrastructure for Materials Discovery | [2026_08_20GroupMeeting.pdf](2026_08_20GroupMeeting.pdf) |
| 2026-09-11 | Environment-Adaptive Atomic Orbital Basis Function and Agent Auto-Research for Molecular Design | [2026_09_11GroupMeeting.pdf](2026_09_11GroupMeeting.pdf) |
| 2026-10-30 | Variational Training of Environment-Adaptive Atomic Orbital Bases, Agentic XC Functional Design with iKS, and Differentiable Electronic Structure with GradSCF | [2026_10_30GroupMeeting.pdf](2026_10_30GroupMeeting.pdf) |
| 2026-11-05 | Automatic Differentiation for Electronic Structure: GradSCF Introductory Tutorial | [GradSCF_intro_tutor.pdf](GradSCF_intro_tutor.pdf) |

## Talk Records

### 2025-10-17: Excited States and Luminescent Properties of Organic Systems

- Organic optoelectronic materials and luminescent properties
- Electronic structure calculations for organic systems
- Density functional theory and Jacob's ladder

### 2025-11-17: Deep Learning-Based Electronic Structure Calculation Methods for Organic Functional Systems

- Organic functional materials and density functional theory
- Motivation for deep-learning electronic structure methods
- DeepRSH, DeepMolH, and TD-DeepMolH
- Timeline and expected outcomes

### 2025-11-28: Molecular Excited States and Time-Dependent Density Functional Theory

- Basic concepts of molecular excited states and spectra
- Kohn-Sham and time-dependent Kohn-Sham equations
- TDDFT formalisms: time-propagation, Sternheimer, and Casida approaches
- Numerical methods of TDDFT

### 2026-01-15: Molecular Excited States, Time-Dependent Density Functional Theory and Vibe-Coding with Agent

- Molecular excited states and spectra
- Kohn-Sham and time-dependent Kohn-Sham equations
- TDDFT formalisms and numerical methods
- Vibe coding for computational chemistry with agent workflows
- VASPilot, water absorption spectrum, and automated literature review examples

### 2026-01-30: Full Differentiable Exchange-Correlation Functional and Equivariant Graph Neural Network for Hamiltonian Prediction

- Full differentiable exchange-correlation functional and self-interaction error
- GradDFT package, H2 dissociation, and response-kernel calculation
- Equivariant graph neural network architecture for Hamiltonian prediction
- Graph neural network setup for excited-state modeling

### 2026-03-12: Equivariant Neural Network and Quantum Chemistry with OpenClaw

- Equivariance and covariance in DFT Hamiltonian modeling
- Wigner-D representation, tensor field networks, and message passing
- QHformer architecture and SO(2)/SO(3) convolution ideas
- OpenClaw for automatic quantum chemistry and materials calculation

### 2026-04-24: Full Differentiable TDDFT Code for Neural Network XC Functional and Automatic Quantum Chemistry with OpenClaw

- Background on self-interaction error and TDDFT response formalism
- TD-GradDFT response kernel with automatic differentiation
- Training modes for neural-network exchange-correlation functionals
- DL-TDDFT acceleration test and OpenClaw or Hermes automation workflow

### 2026-06-05: Full Differentiable TDDFT Code for Neural Network XC Functional, Automatic Quantum Chemistry with OpenClaw and Attention Based Hamiltonian Learning Model

- GradTDDFT response kernels and neural-network exchange-correlation training modes
- DL-TDDFT acceleration with CIS-like graph neural networks and DF/Cholesky features
- QHformer_v2 SO(2)/SE(3) hybrid-attention architecture and Hamiltonian learning benchmarks
- OpenClaw and Hermes skills for automated quantum chemistry workflows

### 2026-07-03: After Full Differentiable TDDFT Code for Neural Network XC Functional, Multi-Configuration Self-Consistent Field in Excited State

- GradTDDFT capabilities, limitations, and comparison with differentiable XC workflows
- Implicit SCF and Davidson training on H2, N2, QH9, and QM9 excited-state tasks
- Static correlation limits of single-reference HF/DFT and LR-TDDFT
- MCSCF and CASSCF active-space theory for multi-configuration excited states
- CASPT2 and MC-PDFT as dynamic-correlation corrections beyond CASSCF
- GradTDDFT roadmap for mesh-free NNXC, response properties, and stronger benchmark references

### 2026-07-23: Year-End Summary: Full Differentiable TDDFT, Learning Hamiltonian from Natural SCF, and Auto-Research Agent for Materials Discovery

- Full differentiable TDDFT with implicit SCF and Davidson solver differentiation
- qsGW-BSE@QM9 ground-state and excited-state reference tasks for neural-network XC training
- Learning Hamiltonian from Natural SCF with QHformer-style equivariant Hamiltonian models
- Accurate Hamiltonian prediction on molecular dynamics trajectories and organic-system transport applications
- OpenChem and ChemAgent workflows for organic materials screening and computational task management
- HPC, Git, and LLM-Wiki standards for human-agent research collaboration
- Outlook on accurate excitation references, heavy-atom datasets, XC functional benchmarks, and auto-research loops

### 2026-08-20: From Skills to Loop: Auto-Research, LLM+Wiki, and Agentic Infrastructure for Materials Discovery

- Location: Yanqihu
- From skills engineering to loop engineering for auto-research agents in materials discovery
- Molecular dynamics, potential-energy surfaces, spectra, and visualization workflows as materials-loop tasks
- ChemAgent and QPengGroup auto-research infrastructure for organic materials screening
- Auto-Research and LLM+Wiki concepts, including architecture documents and loop state machines
- Neural-network atom-basis design, model training, and materials design or search methods
- Computation task management, basic agent tools, evolution edge, and state-machine loop working

### 2026-09-11: Environment-Adaptive Atomic Orbital Basis Function and Agent Auto-Research for Molecular Design

- Location: Institute of Physics 
- Background from GradTDDFT to GradSCF and electronic-structure infrastructure for AI
- Atomic orbital basis functions, electronic integrals, and basis-set families including GTOs, STOs, PWs, and NAOs
- Contracted multi-zeta basis sets and chemical environment-adaptive basis design
- Neural-network atom-basis design, training, q-vSZP/q-vSZPs, and EGNN contraction-coefficient modeling
- Molecular edition protocols for atom, bond, and fragment operations
- LLM-Wiki hypotheses, Multi-Agent-Swarm, PSO, and GA workflows for hypothesis-driven molecular evolution

### 2026-10-30: Variational Training of Environment-Adaptive Atomic Orbital Bases, Agentic XC Functional Design with iKS, and Differentiable Electronic Structure with GradSCF

- Variational training of MACE-based environment-adaptive atomic orbital contractions and differentiable integral transformations
- NNAO basis adaptation, electronic-density comparisons, basis-set superposition error, interaction curves, and reaction barriers
- Inverse Kohn-Sham and Wu-Yang reference construction, with fixed-reference and self-consistent XC-functional training workflows
- GradSCF architecture: shared HF/DFT foundations, differentiable integral inputs, numerical solvers, and response workflows for new methods
- Benzene CIS vibronic absorption spectra with Franck-Condon and Herzberg-Teller intensity contributions

### 2026-11-05: Automatic Differentiation for Electronic Structure: GradSCF Introductory Tutorial

- Automatic differentiation for nuclear, field and model-parameter derivatives, including JVP/VJP computation graphs and MLP backpropagation
- GradSCF modules, shared integral interfaces and differentiable solvers for electronic-structure method development
- End-to-end learning of MACE-based NNAO contractions through integrals and SCF energy
- NNAO dimer interactions, frozen-basis BSSE, reaction profiles, and accuracy versus AO-basis size
- GradTDDFT neural XC functionals, implicit SCF/TDA differentiation, S1-supervised excitation benchmarks and post-training absorption spectra

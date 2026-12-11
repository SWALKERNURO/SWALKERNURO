<div align="center">
  <img src="./assets/spencer-h-walker-banner.svg" width="100%" alt="Spencer H. Walker. What Counts as Understanding? A light editorial graphite-and-copper banner illustrating observation, inference, and calibrated trust." />
</div>

# Spencer H. Walker

I study **philosophy at the University of Denver**, with a focus on philosophy of mind, epistemology, and the relationship between human cognition and artificial intelligence. My earlier work in neurotechnology informs an interdisciplinary approach that connects philosophical questions with empirical methods and research software.

Much of my work asks what it means for an AI system to *appear* intelligent, how we assess what it actually does, and when people are justified in trusting its responses. I also founded **[Nurowerx](https://nurowerx.com)**, where I work on research and technical development in intelligent systems.

## Research focus: human–AI understanding and trust

**When AI appears to understand, what evidence justifies that impression?**

My proposed interdisciplinary research examines the difference between an AI system's **observable reliability** and a person's **perception of its intelligence and trustworthiness**. Three connected questions shape the work:

- **Conversational memory:** When does accurate use of prior context improve performance, and when can incorrect memory create misleading inferences?
- **Conversational realism:** How do naturalistic speech and contextual inference affect perceived competence, independently of task accuracy?
- **Calibrated trust:** Can explanations, uncertainty, source attribution, and meaningful correction help people judge AI outputs more appropriately?

These hypotheses remain **unvalidated with live language models or human participants**. A related deterministic synthetic evaluation instrument has now been built and tested locally, but its synthetic-policy results should not be confused with completed human-subject or real-model experiments.

Explore the [research profile](https://github.com/SWALKERNURO/living-field/blob/main/RESEARCH-PROFILE.md), [research agenda](https://github.com/SWALKERNURO/living-field/blob/main/research/HUMAN-AI-INTERACTION-AGENDA.md), and [proposed study design](https://github.com/SWALKERNURO/living-field/blob/main/research/HUMAN-AI-INTERACTION-STUDY-DESIGN.md).

## Featured engineering: Nurowerx Research Stack

**[Nurowerx Research Stack](https://github.com/Nurowerx/research-stack)** is public research software connecting evidence provenance, deterministic evaluation, scientific visualization and reviewed corrections through **TRACE · LOOP · LENS · FRAME**.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23898164.svg)](https://doi.org/10.5281/zenodo.23898164)

**Personal GitHub repository:** [SWALKERNURO/research-stack](https://github.com/SWALKERNURO/research-stack), Spencer H. Walker's linked fork. The [canonical Nurowerx repository](https://github.com/Nurowerx/research-stack) holds the upstream source and original release. The [personal v0.1.0 release](https://github.com/SWALKERNURO/research-stack/releases/tag/v0.1.0) preserves the same commit and is archived by Zenodo.

**[v0.1.0 — Initial Public Research Release](https://github.com/Nurowerx/research-stack/releases/tag/v0.1.0)** includes complete source, NRS-Bench, versioned synthetic datasets, three technical reports and reproduction instructions. **54 automated tests passed** (35 backend, 12 visualization, 7 browser); clean reproduction passed on Windows, Linux and macOS. The historical 31-test development baseline is preserved separately.

**Research scope:** Three seeds and 18 controlled synthetic executions; no real-model or human-user study, peer review or independent-party replication is claimed. Software is MIT; original datasets and papers are CC BY 4.0. Software v0.1.0 is archived on Zenodo: [DOI 10.5281/zenodo.23898164](https://doi.org/10.5281/zenodo.23898164). Separate dataset and paper DOIs have not been issued.

[Installation](https://github.com/Nurowerx/research-stack/blob/v0.1.0/docs/installation/README.md) · [Methods and raw evidence](https://github.com/Nurowerx/research-stack/blob/v0.1.0/docs/validation/README.md) · [Technical papers](https://github.com/Nurowerx/research-stack/tree/v0.1.0/research/papers) · [Static results demo](https://nurowerx.github.io/research-stack/) · [Citation and DOI](https://doi.org/10.5281/zenodo.23898164)

## Featured project: Epistemic Trust Lab

**[Epistemic Trust Lab — project overview](./projects/EPISTEMIC-TRUST-LAB.md)** is an implemented **local research instrument** for evaluating memory, context, and evidential support under controlled synthetic conditions. The reported build includes **240 synthetic scenarios**, **5,760 deterministic policy evaluations**, a memory/evidence inspection dashboard, uncertainty summaries, and **34 passing tests** (29 backend, 2 frontend, 3 browser). A clean-install reproduction was reported by the local build.

**Research boundary:** These are synthetic-policy evaluations, not real-model benchmarking or human trust experiments. Source archive, research report, and public live demo have **not yet been released**; the [project overview](./projects/EPISTEMIC-TRUST-LAB.md) documents the claims and next steps.

## Selected research software

| Project | Research purpose |
| :--- | :--- |
| **[Anthill](https://github.com/SWALKERNURO/road-through-the-anthill)** | Move an anthill between two proposed roads and compare how AI models respond while journey times stay fixed. [Run the experiment](https://swalkernuro.github.io/road-through-the-anthill/compare.html). |
| **[Nurowerx Research Stack](https://github.com/SWALKERNURO/research-stack)** · Nurowerx | Public v0.1.0: TRACE, LOOP, LENS and FRAME; 54 passing automated tests, cross-platform reproduction, original NRS-Bench fixtures and three technical reports. [Release](https://github.com/Nurowerx/research-stack/releases/tag/v0.1.0). Synthetic validation; no independent-party replication claimed. |
| **[Living Field](https://github.com/SWALKERNURO/living-field)** | Exploratory EEG/EOG visualization, aperiodic signal structure, and comparisons across recording conditions. |
| **[Pink Noise Relational Field / NoiseColor](https://github.com/SWALKERNURO/pink-noise-relational-field)** | EEG/EOG visualization and a local-first tool for exploring audio spectral color. [Try NoiseColor](https://swalkernuro.github.io/pink-noise-relational-field/noisecolor/). |
| **[Flux EEG](https://github.com/SWALKERNURO/flux-eeg)** | Local-first EEG spectral analysis and condition comparisons, with reproducible outputs and inspectable methods. |
| **[Resident Model Lab](https://github.com/Nurowerx/resident-model-lab)** · Nurowerx | Experimental router-faithful MoE expert residency and constrained-GPU inference. **Selection v2:** 38.3% less peak GPU tensor memory versus the prior 256-slot cache, with 11.4% greater latency; **128/128** tested requests matched reference tokens. [Public research note](https://github.com/Nurowerx/.github/blob/main/profile/research/RESIDENT-MODEL-LAB.md). **Repository private**; findings limited to the tested setup. |
| **[VEYDRIS](./projects/VEYDRIS.md)** · Nurowerx | Locally built computer-vision prototype with detection/tracking on uploaded video, replay, annotations, and exports; developer reports **36 tests passed**. Synthetic map is a demo, not real geolocation; live drone connectivity remains future work. Full code and demo not yet public. |

The neuroscience tools are **exploratory research instruments**, not clinical or diagnostic products or validated measures of consciousness. For Resident Model Lab, the measured **GPU tensor allocation** tradeoff and bounded output-fidelity checks are reported separately from unproven general claims about full-system memory, speed, hardware cost, or capability preservation.

## Background and technical training

My academic and technical interests bring together philosophical argument, cognitive science, scientific computing, and AI systems. I favor reproducible methods, careful attribution of evidence, explicit uncertainty, and human oversight in the design of intelligent systems.

<details>
<summary><strong>Selected technical education and credentials</strong></summary>

**Academic coursework**

- **[Duke University — Medical Neuroscience](https://coursera.org/verify/BB73BNCIKWRV)** — Online coursework in neuroscience.
- **[University of Chicago — Understanding the Brain: The Neurobiology of Everyday Life](https://coursera.org/verify/Z26MRKPCOALB)** — Online coursework in neurobiology.
- **[Duke University — Introduction to Logic and Critical Thinking](https://coursera.org/verify/specialization/2RLMHIEYFPO7)** — Four-course specialization in argument analysis, deductive and inductive reasoning, and fallacies.
- **[Stanford Online — The AI Awakening: Implications for the Economy and Society](https://coursera.org/verify/350DPFXNRA04)** — Online coursework on AI and society.
- **[Johns Hopkins University — Principles of fMRI 1](https://coursera.org/verify/JNHJV6HKK88S)** — Online coursework in functional neuroimaging.

- **[University of Colorado Boulder — Mind and Machine](https://coursera.org/verify/specialization/60D621DAF0RW)** — Four-course specialization in human cognition, artificial intelligence, and computational vision.
- **[University of Washington — Computational Neuroscience](https://coursera.org/verify/VGQZGWFWWZWZ)** — Computational approaches to how neurons encode and process information.
- **[Johns Hopkins University — Neuroscience and Neuroimaging](https://coursera.org/verify/specialization/0DYPB62HL4KK)** — Four-course specialization in neuroimaging, including fMRI and data analysis in R.
- **[Harvard CS50 — Introduction to Artificial Intelligence with Python](https://cs50.harvard.edu/certificates/0d86c122-ee78-41d1-a2a1-274c6548ac1c)** — AI algorithms, search, and machine learning.
- **[Harvard CS50 — Web Programming with Python and JavaScript](https://cs50.harvard.edu/certificates/41541487-1819-424e-9525-c3a6549efb22)** — Completed six web programming projects.
- **[Harvard CS50 — Introduction to Programming with Python](https://cs50.harvard.edu/certificates/f382e48a-6236-4fab-b397-a6b7ed546991)** — Python programming and software fundamentals.
- **[Harvard CS50 — Introduction to Databases with SQL](https://cs50.harvard.edu/certificates/314c6063-b010-48c1-b473-8d19ceb6b38c)** — Relational databases and SQL.
- **[Harvard CS50 — Introduction to Programming with R](https://cs50.harvard.edu/certificates/bec999f5-0cb4-4098-b035-c176b1116f39)** — R programming and data analysis.
- **[MIT Open Learning Library — Introduction to Machine Learning](https://openlearninglibrary.mit.edu/courses/course-v1:MITx+6.036+1T2019/about)** — Machine learning models and computational methods.
- **[Stanford — Code in Place](https://codeinplace.stanford.edu/public/studenthome#welcome)** — Python fundamentals and problem-solving.
- **[University of Helsinki — Full Stack Open](https://studies.cs.helsinki.fi/stats/api/certificate/fullstackopen/en/30bf26e52f85fb19c9458e01a077db9a)** — Modern web application development.
- **[University of Helsinki — Full Stack Open: State Management](https://courses.mooc.fi/certificates/validate/5fg2gem9cfxe58u)** — Application state management in React.
- **[University of Helsinki — Ethics of AI](https://certificates.mooc.fi/validate/zt7sc83r99t)** — Ethical analysis of artificial intelligence.

**Professional credentials and applied training**

- **[GitHub — Building Agentic AI Apps with GitHub Copilot SDK](https://coursera.org/verify/professional-cert/0JXNJJNBML2B)** — Six-course Professional Certificate covering conversational agents, tool integration, and testing.
- **[Google AI Professional Certificate](https://coursera.org/verify/professional-cert/VMYCEZ5S68X2)** — Eight courses in using AI for research, writing, data analysis, and app development.
- **[Google Cybersecurity Professional Certificate](https://coursera.org/verify/professional-cert/EBN6B435YRYP)** — Nine courses in security risk, threat detection, and incident response.
- **[Oracle University — Agentic AI Foundations Associate](https://mylearn.oracle.com/ou/learning-path/become-an-oci-agentic-ai-foundations-associate/163239)** — Agentic AI concepts and workflows.
- **[Microsoft / freeCodeCamp — Foundational C# Developer Certification](https://freecodecamp.org/certification/shwalker/foundational-c-sharp-with-microsoft)** — C# programming and software development.
- **[Cisco Networking Academy — Data Science Essentials with Python](https://www.netacad.com/recognitions/verify/d02e6d2c-3866-4757-8d3a-6ad2f1327274)** — Python-based data science and analysis.
- **[Cisco Networking Academy — Ethical Hacker](https://www.netacad.com/recognitions/verify/fc08a67d-eeb1-49d0-bbc0-5da7c643ee05)** — Ethical hacking and cybersecurity fundamentals.
- **[Cisco Networking Academy / NDG — Linux Essentials](https://www.netacad.com/recognitions/verify/1a79687e-6059-4395-917a-2d172216ca7d)** — Linux systems and command-line fundamentals.
- **[Hugging Face — Agents Course](https://huggingface.co/agents-course)** — AI agent architectures and tool use.
- **[Hugging Face — MCP: Fundamentals](./credentials/mcp-fundamentals-unit-1.pdf)** — Model Context Protocol fundamentals.
- **[Hugging Face — MCP: Production Automation](./credentials/mcp-production-automation-unit-3.pdf)** — MCP integration and automation.
- **[OpenAI Academy — Apply AI at Work](https://academy.openai.com/pages/courses)** — AI foundations, agents, and workflows.
- **[Kaggle — Machine Learning Explainability](./credentials/kaggle-machine-learning-explainability.png)** — Model interpretation and explainability.
- **[Kaggle — Intermediate Machine Learning](./credentials/kaggle-intermediate-machine-learning.png)** — Applied modeling and machine learning pipelines.
- **[Kaggle — Time Series](./credentials/kaggle-time-series.jpg)** — Time-series analysis and forecasting.
- **[UNESCO / LG AI Research — Global MOOC on the Ethics of AI](https://coursera.org/verify/LO9X8AT36AFM)** — Responsible AI and ethical governance.

</details>

## Connect

My [ORCID research record](https://orcid.org/0009-0005-3574-1057) provides a scholarly identity separate from my company work. Visit [Nurowerx's website](https://nurowerx.com), explore its [GitHub research organization](https://github.com/Nurowerx), or contact me at [swalker@nurowerx.com](mailto:swalker@nurowerx.com).

<sub>University of Denver identifies my current enrollment and academic context; it does not imply university funding, sponsorship, ethics approval, or endorsement of independent research proposals.</sub>

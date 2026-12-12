
# Imane Berrada

<p align="center">
  <img src="./profile-banner.png" alt="Imane Berrada — AI Engineer" width="100%">
</p>

<h3 align="center">
  AI Engineering Student · Applied AI · RAG · LLMs · Multi-Agent Systems
</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/imane-berrada-ai">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="mailto:berrada.imane.ia@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email">
  </a>
  <a href="https://github.com/Berradaimane">
    <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub">
  </a>
</p>

---

## About Me

I'm a final-year **AI Engineering student** at the École Nationale de l’Intelligence Artificielle et du Digital (ENIAD), Université Mohammed Premier (UMP), Morocco.

My interests lie at the intersection of **Generative AI, intelligent information retrieval, document understanding, and applied machine learning**.

I enjoy building end-to-end AI applications that go beyond experimentation: from data extraction and retrieval pipelines to intelligent agents, backend services, and usable interfaces.

I have worked on projects involving legal intelligence, insurance claim automation, medical document processing, and multi-agent financial analysis.

**Currently seeking a 6-month final-year PFE internship starting February 2027**, focused on AI Engineering, GenAI, RAG, or intelligent systems.

---

## Technical Skills

### AI & Machine Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-6E56CF?style=flat-square)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

### Generative AI & Retrieval

![LLMs](https://img.shields.io/badge/LLMs-6E56CF?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-6E56CF?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square)
![BM25](https://img.shields.io/badge/BM25-0467DF?style=flat-square)
![Embeddings](https://img.shields.io/badge/Embeddings-0467DF?style=flat-square)

### Document AI & NLP

![PyMuPDF](https://img.shields.io/badge/PyMuPDF-0467DF?style=flat-square)
![Tesseract OCR](https://img.shields.io/badge/Tesseract_OCR-0467DF?style=flat-square)
![NLP](https://img.shields.io/badge/NLP-6E56CF?style=flat-square)

### Backend & Infrastructure

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

### Frontend & Prototyping

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

---

## Featured Projects

### 1. VeriClaim — Explainable AI for Insurance Claims

**AXA HackShield Graduate Hackathon 2026 · OUTLYNX Team**

A multimodal AI prototype that processes automobile insurance claims and produces traceable decisions, explainable fraud signals, and draft claim letters.

**My contributions:**

- Document AI: structured document extraction and OCR.
- EvidenceStore construction, validation, and evidence provenance.
- Contractual RAG with BM25 retrieval and clause relationships.
- Citation validation, including semantic verification with NLI.
- Decision-support validation and deterministic decision engine.
- Deterministic generation of draft claim correspondence.

**Project results:** 4/4 official scenarios and 12/12 perturbed scenarios passed, with 127 automated tests.

`Python` `Document AI` `OCR` `RAG` `BM25` `NLI` `EvidenceStore` `Streamlit`

[Explore the team repository](https://github.com/AouannarDoua/HackShield-Graduate-Hackathon-2026-Data-AI-Challenge/tree/BRANCH_OUTLYNX)

---

### 2. Mizan — AI Legal Assistant for Moroccan SMEs

A bilingual legal intelligence platform designed to help Moroccan SMEs retrieve and understand Moroccan legal and judicial information.

- Automated collection and processing of 4,176 Moroccan judicial decisions and 50 laws.
- PDF extraction using PyMuPDF and OCR.
- Hybrid retrieval combining BM25 and FAISS.
- Multilingual embeddings with `multilingual-e5-small`.
- LLM-based answer generation using Llama 3.3 70B.
- Source-grounded responses with citation-oriented retrieval.

**Reported evaluation:** 92% hallucination-evaluation score and 100% source fidelity.

`Python` `RAG` `BM25` `FAISS` `Llama 3.3` `Flask` `React` `Docker`

[Explore Mizan](https://github.com/AouannarDoua/LegalAI_Morocco_PFA)

---

### 3. MedSanad — AI Microservices for Medical Practices

**Private collaborative project**

An AI-powered platform designed to assist medical practices with document processing, patient information retrieval, and intelligent assistance.

**My contributions:**

- Medical report extraction module.
- Patient-dossier RAG module.
- AI assistant interface.
- Authentication and login interface.
- Integration of document processing and retrieval services.

`FastAPI` `PyMuPDF` `Tesseract OCR` `FAISS` `BM25` `Groq` `React` `Docker`

> Repository is private because this is a collaborative project.

---

### 4. Sovereign Mind — Multi-Agent Financial Intelligence

**CDG Capital MIATHON 2025 · Team project**

A multi-agent financial intelligence platform designed to address financial analysis and business intelligence challenges.

The system combines specialized agents, information retrieval, financial analysis, interactive visualization, and automated reporting.

`LangGraph` `LLMs` `Groq` `Tavily` `FastAPI` `React` `D3.js`

---

### 5. SysOrient-Clinique — Multi-Agent Clinical Orientation

A multi-agent clinical orientation workflow developed as a university project.

The application guides patients through a structured clinical journey using specialized agents and human-in-the-loop interactions.

`LangGraph` `FastAPI` `Streamlit` `Ollama` `MCP` `Docker`

[Explore the project](https://github.com/AouannarDoua/SysOrient-Clinique)

---

## Other Projects

| Project | Description | Technologies |
|---|---|---|
| [DRL Interactive Explorer](https://github.com/Berradaimane/drl-explorer) | Interactive educational platform for Deep Reinforcement Learning concepts and algorithms. | Python, JavaScript, HTML |
| [Smart Notes AI](https://github.com/Berradaimane/smart-notes-ai) | RAG-powered assistant for querying personal study documents. | Streamlit, FAISS, Groq, PyMuPDF |
| [Heart Disease Prediction](https://github.com/Berradaimane/heart-disease-prediction-web-app) | Heart disease classification using an SVM model, served through a Flask API. | Scikit-learn, Flask |

---

## Education

| Degree | Institution |
|---|---|
| **Engineering Degree — Artificial Intelligence** | École Nationale de l’Intelligence Artificielle et du Digital (ENIAD), Université Mohammed Premier (UMP) |
| DUT — Web & Mobile Development | École Supérieure de Technologie (EST), Nador |

---

## Currently Exploring

- Advanced RAG and retrieval optimization.
- LLM reasoning and evaluation.
- Multi-agent orchestration and communication.
- Document intelligence and multimodal AI.
- Reinforcement Learning: DQN, PPO, and GRPO.
- Production-oriented AI systems and deployment.

---

## Let's Connect

<p align="center">
  <b>Interested in building practical AI systems and solving real-world problems?</b>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/imane-berrada-ai">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="mailto:berrada.imane.ia@gmail.com">Email</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Berradaimane">GitHub</a>
</p>

<p align="center">
  <i>Building AI systems that retrieve, reason, and deliver.</i>
</p>

<h1 align="center">Hi, I'm Deva Atturu</h1>
<h3 align="center">GenAI & Cloud Engineer · I build LLM agents, RAG systems, and cloud ML pipelines</h3>

<p align="center">
  <a href="https://datturu.github.io"><img src="https://img.shields.io/badge/Portfolio-datturu.github.io-22D3EE?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://doi.org/10.5334/jcaa.175"><img src="https://img.shields.io/badge/Published_Research-JCAA_2025-8A2BE2?style=for-the-badge" alt="Published research" /></a>
  <a href="https://repository.fit.edu/etd/1416"><img src="https://img.shields.io/badge/M.S._Thesis-Florida_Tech-770000?style=for-the-badge" alt="Master's thesis" /></a>
  <img src="https://img.shields.io/badge/Location-Florida,_USA-0A66C2?style=for-the-badge" alt="Location" />
</p>

## About Me

- I build **AI agents and RAG systems** that run in production, not just in notebooks.
- I measure them with **evals**, keep a **human in the loop** for risky actions, and harden them against **prompt injection** (OWASP LLM Top 10).
- I deploy and scale ML on **AWS and GCP** with containers, Kubernetes, Terraform, and CI/CD.
- I like turning messy data into clean, fast pipelines with **Python and SQL**.
- My published research uses deep learning to read the **undeciphered Indus Valley script**.

## Tech Stack

**Languages & Machine Learning**

<p>
  <img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,sklearn,opencv" />
</p>

**GenAI & LLMs**

<p>
  <img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude" />
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/LlamaIndex-000000?style=for-the-badge" alt="LlamaIndex" />
  <img src="https://img.shields.io/badge/Pinecone-000000?style=for-the-badge" alt="Pinecone" />
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white" alt="FAISS" />
  <img src="https://img.shields.io/badge/RAG-6E40C9?style=for-the-badge" alt="RAG" />
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic" />
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/LLM_Evals-2EA44F?style=for-the-badge" alt="LLM Evals" />
</p>

**Cloud & DevOps**

<p>
  <img src="https://skillicons.dev/icons?i=aws,gcp,docker,kubernetes,terraform,githubactions,jenkins,prometheus,grafana" />
</p>
<p>
  <img src="https://img.shields.io/badge/SageMaker-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="SageMaker" />
  <img src="https://img.shields.io/badge/Bedrock-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="Bedrock" />
  <img src="https://img.shields.io/badge/Cloud_Run-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Cloud Run" />
  <img src="https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white" alt="BigQuery" />
</p>

**Data, Web & Tools**

<p>
  <img src="https://skillicons.dev/icons?i=postgres,mysql,react,flask,selenium,git,linux,raspberrypi,jira" />
  <br />
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge" alt="Playwright" />
</p>

## What I Build

| Area | Example |
|---|---|
| **LLM pipelines** | Classification pipeline with structured JSON outputs, a confidence threshold that sends unsure cases to people, and a second model that audits the labels, processing **1.2M+ data points a day** |
| **AI agents & evals** | Human-in-the-loop Claude agents; raised a lead follow-up agent from **45% to 90%** on an eval of past leads with known outcomes |
| **Data quality for AI** | Audited 1.86M scraped records from ~700 scrapers and cut blank rows from **28.6% to 0.5%** |
| **Agentic workflows** | Self-hosted n8n agent: Telegram request → AI browser agent → OpenAI draft → manager approval |
| **ML for financial services** | Real-time fraud detection models on AWS and GCP, **14%** more accurate |
| **Cloud MLOps** | Containerized model deployments with **50%** faster update cycles |
| **Computer vision** | Archaeological image pipeline with GAN-based augmentation (**+18%** detection precision) and **94.5%** accuracy recognizing an ancient script (see below) |

## Featured Research

### [Deep Learning in Archiving Indus Script and Motif Information](https://journal.caa-international.org/articles/10.5334/jcaa.175)

*Journal of Computer Applications in Archaeology*, 2025 · Peer reviewed · V. Dixit, N. Hussain, S. Basak, **D. Atturu**, D. Mitra, U. Bhattacharya

An end-to-end pipeline that reads the undeciphered Indus Valley script from 4,000-year-old seals: **YOLOv3** finds each sign, **MobileNet** identifies it (**94.5% accuracy**, best of 15 models tested), a custom CNN identifies the seal's motif, and everything is archived in a searchable database. I ran the initial experiments and built the database and the end-to-end workflow.

<sub><a href="https://doi.org/10.5334/jcaa.175">DOI: 10.5334/jcaa.175</a> · <a href="https://repository.fit.edu/etd/1416">Master's thesis</a></sub>

## Projects

| Project | What it does | Tech |
|---|---|---|
| [SARS-CoV-2 Sequence Clustering](https://github.com/datturu/sars-cov2-sequence-clustering) | Clusters virus DNA sequences with DBSCAN and Levenshtein distance | Python, scikit-learn |
| [Face Recognition Attendance](https://github.com/datturu/face-recognition-attendance) | Automatic classroom attendance on a Raspberry Pi using face recognition | Python, OpenCV, Raspberry Pi |
| [SDN DNS Cache](https://github.com/datturu/sdn-dns-cache) | Speeds up DNS lookups by caching responses in an SDN controller | Ryu, Mininet, BIND9 |
| [Python Ray Tracer](https://github.com/datturu/python-ray-tracer) | Extended a course starter ray tracer to render spheres on a plane | Python, NumPy |
| **Android LLM Agent** *(private)* | An AI agent that controls an Android phone from plain-English goals | Python, OpenAI API, Pydantic, Evals |

<sub>Most of my professional work is proprietary. Diagrams of it, with no company data, are on my <a href="https://datturu.github.io/#projects">portfolio site</a>.</sub>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6D28D9,100:2563EB&height=220&section=header&text=Hariteja%20Meesala&fontSize=48&fontColor=ffffff&fontAlignY=35&desc=Machine%20Learning%20Engineer%20%7C%20NLP%20%E2%80%A2%20LLMs%20%E2%80%A2%20RAG%20Systems&descAlignY=55&descSize=18&animation=fadeIn" width="100%"/>

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=600&size=22&duration=2600&pause=900&color=6D28D9&center=true&vCenter=true&width=850&lines=Building+end-to-end+AI+applications;NLP+%E2%80%A2+LLMs+%E2%80%A2+RAG+Pipelines+%E2%80%A2+Production+ML;B.Tech+CSE+%40+NIT+Tiruchirappalli;Turning+raw+data+into+intelligent+systems" alt="Typing SVG" />

<p>
  <a href="https://www.linkedin.com/in/haritejameesala"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:haritejameesala@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://github.com/haritejameesala"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github" /></a>
  <img src="https://komarev.com/ghpvc/?username=haritejameesala&label=Profile%20Views&color=6D28D9&style=for-the-badge" />
</p>

</div>

<br/>

## 👨‍💻 About Me

```python
hariteja = {
    "role": "Machine Learning Engineer (in training)",
    "education": "B.Tech CSE, NIT Tiruchirappalli",
    "focus": [
        "Machine Learning", "Deep Learning",
        "Natural Language Processing", "Large Language Models",
        "Retrieval-Augmented Generation (RAG)"
    ],
    "currently_building": [
        "LLM-powered applications",
        "Production-grade RAG pipelines",
        "End-to-end ML systems with FastAPI"
    ],
    "open_to": ["AI/ML internships", "Research collaborations", "Open-source contributions"]
}
```

- 🎓 CSE undergraduate at **NIT Tiruchirappalli**
- 🤖 Deeply interested in **Machine Learning, Deep Learning, NLP & Generative AI**
- 🚀 Building end-to-end AI applications with **PyTorch, FastAPI, LangChain, FAISS & CatBoost**
- 📊 Enjoy turning messy real-world data into working, deployable models
- 🌱 Currently deep-diving into RAG architectures and LLM application design
- 🤝 Open to collaborating on impactful AI/ML projects — reach out anytime!

<br/>

## 🛠️ Tech Stack

<div align="center">

**Languages & Core Tools**

<img src="https://skillicons.dev/icons?i=python,git,github,vscode,docker&theme=dark" />

**Data & Modeling**

<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" />
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
<img src="https://img.shields.io/badge/CatBoost-FFCC00?style=for-the-badge&logo=&logoColor=black" />

**AI Applications & Backend**

<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/FAISS-4677DF?style=for-the-badge" />
<img src="https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/Groq-F55036?style=for-the-badge" />
<img src="https://img.shields.io/badge/Composio-000000?style=for-the-badge" />

**Web, Automation & Data Extraction**

<img src="https://img.shields.io/badge/WebSockets-010101?style=for-the-badge&logo=socketdotio&logoColor=white" />
<img src="https://img.shields.io/badge/BeautifulSoup-4B8BBE?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Requests-000000?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Web%20Automation-FF6F00?style=for-the-badge" />
<img src="https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white" />

</div>

<br/>

## 🚀 Projects

### 🔬 [Hybrid RAG Pipeline with Benchmark Evaluation](https://github.com/haritejameesala/Ecell_task_2_Hybrid_RAG_with_Evaluation)
An end-to-end semantic retrieval system built over a multi-document technical corpus (NIST security standards, password policy, remote-access policy, Kubernetes troubleshooting docs). Ingests raw PDFs, auto-detects document type, and applies hybrid chunking (structural + semantic + recursive capping) before indexing **2,692 chunks / 232K tokens** with `BAAI/bge-large-en-v1.5` embeddings into a **hybrid FAISS (dense) + BM25 (sparse)** retriever. Answers are grounded with anti-hallucination guardrails — no outside knowledge, cited sources, refusal on unsupported queries — and served via FastAPI.

Benchmarked 3 configurations with **DeepEval** across Context Relevance, Faithfulness, Answer Relevance, Latency, and Query Resolution Rate. The winning setup — **API + Cross-Encoder Reranking** — hit **1.00 faithfulness**, **0.93 answer relevance**, and the lowest latency (6.98s) of the three configs tested.
<br/>`Python` · `LangChain` · `FAISS` · `BM25` · `HuggingFace Embeddings` · `Cross-Encoder Reranking` · `Groq / Ollama` · `FastAPI` · `DeepEval`

### 🖼️ [Custom ResNet for CIFAR-10 — 96% Accuracy](https://github.com/haritejameesala/CIFAR_10_ResNet)
A Residual Network built from scratch in PyTorch (custom residual blocks, skip connections, batch norm) and trained on CIFAR-10 (60K images, 10 classes) — reaching **96% test accuracy**. The pipeline covers data augmentation, training/validation curves, model checkpointing, and full evaluation: confusion matrix, per-class accuracy, precision/recall/F1 classification report, and sample-prediction visualizations.
<br/>`Python` · `PyTorch` · `Custom ResNet` · `Computer Vision` · `Scikit-learn`

### 🤖 [AI-Powered CRM Platform](https://github.com/haritejameesala/E-Cell_AI_CRM_Platform)
A full-stack CRM system with an AI support agent layered on top of real customer data — not a toy demo. Built with **FastAPI + SQLAlchemy/MySQL** for the backend, a **LangGraph** workflow that deterministically routes factual questions straight to SQL (avoiding unnecessary LLM calls and hallucination) while reasoning questions go through **Ollama/Llama 3** with full CRM context injected. Ships a **Streamlit + Plotly** analytics dashboard covering HEART metrics (Happiness, Engagement, Adoption, Retention, Task Success), cohort/retention/churn analysis, SLA breach tracking, and an agent leaderboard — plus a role-based auth layer (Admin/Supervisor/Agent/Analytics tokens) and JSON/PDF report exports.
<br/>`Python` · `FastAPI` · `SQLAlchemy` · `MySQL` · `LangGraph` · `Ollama / Llama 3` · `Streamlit` · `Plotly` · `Composio`

### 📊 [SEC 10-K Filing Risk Classifier](https://github.com/haritejameesala/sec-10k-risk-classification)
An end-to-end NLP pipeline that reads real SEC 10-K corporate filings and classifies their disclosed risk factors into risk-severity levels. Includes custom text feature engineering, a tuned CatBoost classifier, a full evaluation pipeline (precision/recall/F1, confusion matrices), and a FastAPI service for serving predictions.
<br/>`Python` · `CatBoost` · `NLP` · `FastAPI` · `Scikit-learn`

### 📄 [AskMyPDF — Chat With Your Documents](https://github.com/haritejameesala/AskMyPDF-spider-applied-ml-task-)
A Retrieval-Augmented Generation (RAG) application that lets users ask natural-language questions and get grounded answers directly from PDF documents. Documents are chunked, embedded with HuggingFace sentence embeddings, indexed in FAISS for vector search, and queried through a Groq-hosted LLM — all served via a FastAPI backend.
<br/>`Python` · `FastAPI` · `LangChain` · `FAISS` · `HuggingFace` · `Groq LLM`

### 🧠 [Vision + RAG Suite — Fashion Classifier & Research Paper Chatbot](https://github.com/haritejameesala/spider_ml_task_1)
A two-part deep learning submission: (1) a PyTorch convolutional classifier trained on Fashion-MNIST with full accuracy/loss visualization, and (2) a RAG-based chatbot that answers questions over research papers using LangChain, combining computer vision and applied LLM retrieval in one project.
<br/>`Python` · `PyTorch` · `LangChain` · `RAG` · `Computer Vision`

### 🖼️ [Fashion-MNIST Deep Learning & Autoencoder](https://github.com/haritejameesala/Spider_ML_Base_Task-1)
Neural network training on the Fashion-MNIST dataset from scratch in PyTorch — covering model architecture design, training/validation loops, accuracy & loss visualization, model checkpointing, test-set predictions, and a follow-up autoencoder built for image reconstruction and feature compression experiments.
<br/>`Python` · `PyTorch` · `Deep Learning` · `Autoencoders`

### 🏠 [California Housing Price Predictor](https://github.com/haritejameesala/California-Housing-Price-Prediction)
A regression project predicting California housing prices using Linear Regression and Random Forest Regression. Covers the full ML workflow: data cleaning, feature engineering, preprocessing pipelines, model comparison, and hyperparameter tuning with GridSearchCV.
<br/>`Python` · `Scikit-learn` · `Regression` · `GridSearchCV`

### 💰 [Adult Income Classification Model](https://github.com/haritejameesala/INCOME-PREDICTION)
A machine learning classification project on the Adult Income (Census) dataset, using a Random Forest Classifier with thorough preprocessing, feature engineering, hyperparameter tuning via GridSearchCV, and detailed performance evaluation.
<br/>`Python` · `Scikit-learn` · `Random Forest` · `Classification`

### 📈 [Regression & Regularization Study](https://github.com/haritejameesala/Spider_ML_Task_0)
A foundational project exploring regression modeling and regularization techniques (Ridge/Lasso-style penalties) — built to understand bias-variance tradeoffs, overfitting control, and how regularization strength affects model generalization.
<br/>`Python` · `Regression` · `Regularization`

<br/>

## 📈 GitHub Analytics

<div align="center">

<img height="165em" src="https://github-readme-stats.vercel.app/api?username=haritejameesala&show_icons=true&theme=tokyonight&hide_border=true&count_private=true"/>
<img height="165em" src="https://github-readme-streak-stats.herokuapp.com/?user=haritejameesala&theme=tokyonight&hide_border=true"/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=haritejameesala&layout=compact&theme=tokyonight&hide_border=true&langs_count=8"/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=haritejameesala&theme=tokyo-night&hide_border=true" width="90%"/>

</div>

<br/>

## 🎯 Currently Working On

- 🔗 Large Language Model (LLM) applications
- 🔎 Retrieval-Augmented Generation (RAG) systems
- ⚙️ Production-ready FastAPI services for ML models
- 🧬 Deep learning with PyTorch
- 🔁 End-to-end machine learning pipelines, from raw data to deployment

<br/>

## 📫 Let's Connect

<div align="center">

<a href="https://www.linkedin.com/in/haritejameesala"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:haritejameesala@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>

📧 **haritejameesala@gmail.com** · 🔗 **linkedin.com/in/haritejameesala**

<i>Building scalable AI systems and transforming data into intelligent solutions.</i>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,100:6D28D9&height=100&section=footer" width="100%"/>

</div>

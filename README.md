# 👋 Hi there, I'm Laibh Noor!

### AI Engineer | LLM Engineering | Generative AI | Machine Learning

I'm a Computer Science undergraduate at **NUST (National University of Sciences and Technology)**, passionate about building intelligent applications that combine Machine Learning, Generative AI, and Software Engineering.

I enjoy exploring how AI can solve real-world problems — from building Retrieval-Augmented Generation (RAG) systems and intelligent agents to developing ML pipelines and automating complex workflows.

My focus is on building AI systems that go beyond generating responses: systems that can retrieve relevant information, reason over data, interact with tools, and deliver reliable results.

---


# ── laibh_noor.yaml ─────────────────────────────────────

model_id:       laibh-noor
model_type:     AI Engineer in the making

base_model:     BS Computer Science · NUST · Pakistan

architecture:   AI Engineering × Machine Learning × Software Engineering

domains:
  - Generative AI & Large Language Models
  - Retrieval-Augmented Generation (RAG)
  - Machine Learning & Explainable AI
  - NLP & Information Retrieval
  - AI Agents & Workflow Automation

toolkit:
  languages:   Python · JavaScript · TypeScript · SQL
  ai_ml:       PyTorch · Scikit-learn · XGBoost · SHAP
  llm_stack:   LangChain · Qdrant · BM25 · RAG
  backend:     FastAPI · Node.js · Express
  frontend:    React · Next.js · Tailwind CSS
  databases:   PostgreSQL · MongoDB · Supabase
  automation:  n8n · LLM APIs
  dev_tools:   Docker · Git · MLflow

featured_work:
  - UniGuide AI: Hybrid RAG & Semantic Retrieval
  - CreditWise AI: ML-Based Credit Risk Prediction
  - InboxPilot: LLM-Powered Workflow Automation

research_interests:
  - LLM Alignment & Optimization
  - Efficient AI Systems
  - Natural Language Processing
  - Explainable AI

workflow:       research → experiment → engineer → deploy

current_status: learning · building · researching

inference:      always improving 🚀

license:        open_to_opportunities


## 🛠️ Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

**AI / Machine Learning**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=for-the-badge)
![LightGBM](https://img.shields.io/badge/LightGBM-2E8B57?style=for-the-badge)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)

**LLM Engineering & Generative AI**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-6C5CE7?style=for-the-badge)
![LLMs](https://img.shields.io/badge/LLMs-412991?style=for-the-badge)
![OpenAI](https://img.shields.io/badge/LLM%20APIs-412991?style=for-the-badge)
![Prompt Engineering](https://img.shields.io/badge/Prompt%20Engineering-00897B?style=for-the-badge)

**Search & Databases**

![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=black)

**Backend & Frontend**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**Tools & Automation**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 🚀 Featured Work

*Explore my projects — click any project to discover its architecture, implementation and technologies.*

<details open>
<summary><strong>🔍 UniGuide AI — RAG-Based University Policy Assistant</strong></summary>

<br>

A Retrieval-Augmented Generation (RAG) application that helps students find accurate answers from official university handbooks. Designed to provide context-aware, citation-backed responses while reducing hallucinations through evidence-based retrieval and abstention.

**⚙️ Architecture**

```text
       Student Query
             |
             ▼
      FastAPI Backend
             |
             ▼
     Query Processing
             |
       ┌─────┴──────┐
       ▼            ▼
   BM25 Search   Dense Retrieval
       |            |
       └─────┬──────┘
             ▼
     Reciprocal Rank Fusion
             |
             ▼
       LLM Reranking
             |
             ▼
    Evidence & Citation Checks
             |
       ┌─────┴──────┐
       ▼            ▼
   Grounded      Insufficient
    Answer         Evidence
```

**✨ Key Features**
- Hybrid retrieval combining BM25 and dense vector search.
- Reciprocal Rank Fusion (RRF) for combining retrieval results.
- LLM-based reranking to improve document relevance.
- Citation verification and hallucination mitigation.
- Abstention when retrieved information is insufficient.

**📊 Results**
- Achieved **0.88 Hit@1 retrieval accuracy** through hybrid search and reranking.

**🛠️ Tech Stack**

`Python` `FastAPI` `RAG` `LangChain` `Qdrant` `PostgreSQL` `BM25` `DeepSeek`

🔗 [View Repository](https://github.com/laibhnoor/UniGuide)

</details>

<details>
<summary><strong>🤖 InboxPilot — AI-Powered Email Automation Agent</strong></summary>

<br>

An AI-powered email automation system built with n8n and Large Language Models (LLMs) to streamline email management, automate repetitive tasks and connect everyday productivity tools.

**⚙️ Architecture**

```text
       Incoming Emails
              |
              ▼
         Gmail Trigger
              |
              ▼
       n8n Automation
              |
              ▼
        LLM Processing
              |
       ┌──────┼────────┐
       ▼      ▼        ▼
   Classify  Priority  Extract
    Email    Detection Information
       |      |        |
       └──────┼────────┘
              |
              ▼
       AI-Generated Reply
              |
        ┌─────┴─────┐
        ▼           ▼
    Gmail Draft  Google Sheets
        |
        ▼
   Calendar Scheduling
```

**✨ Key Features**
- Automated email classification and categorization.
- LLM-powered priority detection.
- Structured information extraction from emails.
- AI-generated email replies and Gmail drafts.
- Integration with Google Sheets and Google Calendar.
- Automated scheduling workflows.

**🛠️ Tech Stack**

`n8n` `LLMs` `OpenRouter API` `Gmail API` `Google Sheets` `Google Calendar`

</details>

<details>
<summary><strong>📊 CreditWise AI — Explainable Credit Risk Prediction</strong></summary>

<br>

An end-to-end Machine Learning project that predicts the probability of credit card default using historical financial and repayment data. Combines predictive modeling, explainable AI and fairness auditing to support more informed credit risk assessments.

**⚙️ Architecture**

```text
      Credit Card Dataset
        (30,000 Records)
               |
               ▼
       Data Preprocessing
               |
               ▼
       Feature Engineering
               |
               ▼
       Model Development
               |
      ┌────────┼─────────┐
      ▼        ▼         ▼
 Logistic   Decision   Random
 Regression  Tree      Forest
      |        |         |
      └────────┼─────────┘
               |
          XGBoost
               |
               ▼
       Model Evaluation
               |
               ▼
       Random Forest
               |
        ┌──────┴──────┐
        ▼             ▼
  Default Risk     SHAP
  Probability    Explainability
        |             |
        ▼             ▼
   Risk Band     Top Risk Factors
```

**✨ Key Features**
- Compared Logistic Regression, Decision Tree, Random Forest and XGBoost.
- Feature engineering and preprocessing pipelines.
- Probability-based classification into Low, Medium and High risk.
- SHAP-based explanations for individual predictions.
- Demographic fairness auditing.
- ML experiment tracking using MLflow.

**📊 Model Performance**

| Metric | Result |
|:---|:---:|
| ROC-AUC | **0.780** |
| PR-AUC | **0.558** |
| Recall | **54%** |
| Precision | **55%** |

*Evaluated on a held-out test set.*

**🛠️ Tech Stack**

`Python` `Scikit-learn` `XGBoost` `SHAP` `Pandas` `NumPy` `MLflow` `FastAPI` `PostgreSQL` `React` `Docker`

</details>

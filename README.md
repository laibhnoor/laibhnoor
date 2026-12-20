<div align="center">

# Hi, I'm Laibh Noor 👋

**AI Engineer in the making** · LLM Engineering · Generative AI · Machine Learning

*Computer Science @ NUST, Pakistan*

</div>

---

## 🧠 About

I build AI systems that do more than generate text. They **retrieve** the right information, **reason** over data, **use tools** and give **reliable, grounded** results.

My work covers RAG pipelines, intelligent agents, explainable ML and workflow automation. Each project goes from research to a deployed system.

```yaml
# ── laibh_noor.yaml ─────────────────────────────────────────────
model_id:        laibh-noor
model_type:      AI Engineer in the making
base_model:      BS Computer Science · NUST · Pakistan
architecture:    AI Engineering × Machine Learning × Software Engineering

domains:
  - Generative AI & Large Language Models
  - Retrieval-Augmented Generation (RAG)
  - Machine Learning & Explainable AI
  - NLP & Information Retrieval
  - AI Agents & Workflow Automation

featured_work:
  - UniGuide AI:   Hybrid RAG & Semantic Retrieval
  - CreditWise AI: Explainable Credit Risk Prediction
  - InboxPilot:    LLM-Powered Email Automation

workflow:        research → experiment → engineer → deploy
current_status:  learning · building · researching
inference:       always improving 🚀
license:         open_to_opportunities
```

---

## 🛠️ Tech Stack

| | |
|:--|:--|
| **Languages** | ![Python](https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-161b22?style=flat-square&logo=javascript&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-161b22?style=flat-square&logo=typescript&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-161b22?style=flat-square&logo=postgresql&logoColor=white) |
| **AI / ML** | ![PyTorch](https://img.shields.io/badge/PyTorch-161b22?style=flat-square&logo=pytorch&logoColor=white) ![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-161b22?style=flat-square&logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-161b22?style=flat-square) ![LightGBM](https://img.shields.io/badge/LightGBM-161b22?style=flat-square) ![SHAP](https://img.shields.io/badge/SHAP-161b22?style=flat-square) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-161b22?style=flat-square&logo=huggingface&logoColor=white) |
| **LLM & GenAI** | ![LangChain](https://img.shields.io/badge/LangChain-161b22?style=flat-square&logo=langchain&logoColor=white) ![RAG](https://img.shields.io/badge/RAG-161b22?style=flat-square) ![LLM APIs](https://img.shields.io/badge/LLM_APIs-161b22?style=flat-square) ![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-161b22?style=flat-square) |
| **Search & Data** | ![Qdrant](https://img.shields.io/badge/Qdrant-161b22?style=flat-square) ![BM25](https://img.shields.io/badge/BM25-161b22?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-161b22?style=flat-square&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-161b22?style=flat-square&logo=mongodb&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-161b22?style=flat-square&logo=supabase&logoColor=white) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-161b22?style=flat-square&logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-161b22?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-161b22?style=flat-square&logo=express&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-161b22?style=flat-square&logo=react&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-161b22?style=flat-square&logo=nextdotjs&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-161b22?style=flat-square&logo=tailwindcss&logoColor=white) |
| **Tools & Automation** | ![Docker](https://img.shields.io/badge/Docker-161b22?style=flat-square&logo=docker&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-161b22?style=flat-square&logo=mlflow&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-161b22?style=flat-square&logo=n8n&logoColor=white) ![Git](https://img.shields.io/badge/Git-161b22?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-161b22?style=flat-square&logo=github&logoColor=white) |

---

## 🚀 Featured Work

*Click a project to see its architecture, highlights and stack.*

<details open>
<summary><b>🔍 UniGuide AI</b> — RAG-based university policy assistant</summary>

<br>

> Answers student questions from official university handbooks with cited, grounded responses, and declines to answer when the evidence is too weak.

**⚙️ Architecture**

```text
              Student Query
                    │
                    ▼
             FastAPI Backend
                    │
                    ▼
            Query Processing
                    │
          ┌─────────┴─────────┐
          ▼                   ▼
     BM25 Search       Dense Retrieval
          │                   │
          └─────────┬─────────┘
                    ▼
         Reciprocal Rank Fusion
                    │
                    ▼
              LLM Reranking
                    │
                    ▼
       Evidence & Citation Checks
                    │
          ┌─────────┴─────────┐
          ▼                   ▼
   Grounded Answer         Abstain
     + Citations       (low evidence)
```

**✨ Highlights**
- Hybrid retrieval: BM25 keyword search + dense vector search
- Reciprocal Rank Fusion to merge results, then LLM reranking
- Citation verification to reduce hallucinations
- Abstains instead of guessing when evidence is insufficient

**📊 Results**

| Metric | Result |
|:--|:--:|
| Hit@1 retrieval accuracy | **0.88** |

**🛠️ Stack** &nbsp; `Python` `FastAPI` `LangChain` `Qdrant` `PostgreSQL` `BM25` `DeepSeek`

🔗 [View Repository](https://github.com/laibhnoor/UniGuide)

</details>

<details>
<summary><b>📊 CreditWise AI</b> — Explainable credit risk prediction</summary>

<br>

> Predicts the probability of credit card default from repayment history and explains each prediction, with fairness audits built in.

**⚙️ Architecture**

```text
               Credit Card Dataset
                (30,000 records)
                        │
                        ▼
               Data Preprocessing
                        │
                        ▼
               Feature Engineering
                        │
                        ▼
                 Model Training
                        │
      ┌───────────┬─────┴─────┬───────────┐
      ▼           ▼           ▼           ▼
  Logistic    Decision     Random      XGBoost
 Regression     Tree       Forest
      │           │           │           │
      └───────────┴─────┬─────┴───────────┘
                        ▼
             Evaluation & Selection
                        │
                        ▼
               Best: Random Forest
                        │
              ┌─────────┴─────────┐
              ▼                   ▼
        Default Risk            SHAP
         Probability        Explanations
              │                   │
              ▼                   ▼
          Risk Band       Top Risk Factors
```

**✨ Highlights**
- Compared Logistic Regression, Decision Tree, Random Forest and XGBoost
- Preprocessing and feature engineering pipelines
- Sorts customers into Low, Medium and High risk bands
- SHAP explanations for each individual prediction
- Demographic fairness auditing
- Experiment tracking with MLflow

**📊 Results** *(held-out test set)*

| Metric | Result |
|:--|:--:|
| ROC-AUC | **0.780** |
| PR-AUC | **0.558** |
| Recall | **54%** |
| Precision | **55%** |

**🛠️ Stack** &nbsp; `Python` `Scikit-learn` `XGBoost` `SHAP` `Pandas` `NumPy` `MLflow` `FastAPI` `PostgreSQL` `React` `Docker`

</details>

<details>
<summary><b>🤖 InboxPilot</b> — AI-powered email automation agent</summary>

<br>

> An n8n + LLM agent that sorts, prioritizes and drafts replies to email, then sends the results to Sheets and Calendar.

**⚙️ Architecture**

```text
               Incoming Emails
                      │
                      ▼
                Gmail Trigger
                      │
                      ▼
                n8n Workflow
                      │
                      ▼
               LLM Processing
                      │
        ┌─────────────┼─────────────┐
        ▼             ▼             ▼
    Classify        Detect       Extract
      Email        Priority      Details
        │             │             │
        └─────────────┼─────────────┘
                      ▼
            AI-Generated Reply
                      │
            ┌─────────┴─────────┐
            ▼                   ▼
       Gmail Draft        Google Sheets
            │
            ▼
      Calendar Event
```

**✨ Highlights**
- Automatic email classification and categorization
- LLM-powered priority detection
- Pulls structured details out of email text
- Writes AI-generated replies as Gmail drafts
- Logs to Google Sheets and books events in Google Calendar

**🛠️ Stack** &nbsp; `n8n` `LLMs` `OpenRouter API` `Gmail API` `Google Sheets` `Google Calendar`

</details>

---

<div align="center">

**Open to internships, research roles and collaborations** 🤝

</div>

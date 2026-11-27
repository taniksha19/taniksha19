# Hi, I'm Taniksha 👋

**AI Engineer** building production LLM systems: multi-agent architectures, retrieval that cites its sources, and the evaluation and MLOps plumbing that keeps them honest after launch.

- 🎓 M.S. Computer Science at **Northeastern University**, Boston (graduating Dec 2026)
- 💼 Most recently a **Data Science Co-op at Bevi**, where I shipped the first knowledge-retrieval agent (Google ADK + Gemini + Vertex AI Search) and a Snowflake Cortex pipeline that cut a 10-minute repair-history lookup to 10 seconds
- 🔭 Currently building a RAG research agent over SEC filings, with measured evals and prompt-injection defenses

[![Portfolio](https://img.shields.io/badge/Portfolio-taniksha--portfolio-6E40C9?style=for-the-badge&logo=googlechrome&logoColor=white&cacheSeconds=86400)](https://taniksha-portfolio.onrender.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Taniksha_Datar-0A66C2?style=for-the-badge&cacheSeconds=86400)](https://www.linkedin.com/in/taniksha-datar)
[![Email](https://img.shields.io/badge/Email-datar.t@northeastern.edu-EA4335?style=for-the-badge&logo=gmail&logoColor=white&cacheSeconds=86400)](mailto:datar.t@northeastern.edu)

> 💬 My portfolio has an **"Ask my agent"** section. Ask it about my work, or paste a job description for a cited fit check.

## 🚀 Featured projects

### [SEC Filings Research Agent](https://github.com/taniksha19/sec-agent)
RAG agent that answers financial questions over 251 SEC filings (10-K, 10-Q, 8-K) with citations.
- Hybrid retrieval (dense + BM25 + reranking) raised Recall@5 from 0.48 to 0.85 over the baseline; the agent reaches **97% accuracy** on a 66-question golden set and refuses every unanswerable question
- Prompt-injection defenses tested against 31 attacks planted in real filings, plus LLM routing with provider fallback
- Langfuse tracing, Prometheus + Grafana, MCP servers, a Go gateway, and Qdrant vs. Pinecone benchmarks

`Python` `RAG` `Qdrant` `Pinecone` `Langfuse` `MCP` `Go`

### [Portfolio with a multi-agent assistant](https://github.com/taniksha19/PortfolioWebsite)
My [portfolio site](https://taniksha-portfolio.onrender.com) with a LangGraph agent that answers questions about my work with citations to the page and runs job-description fit checks.
- Router → specialist agents (retriever/answerer, requirement extractor/fit analyst, contact drafter, guardrail)
- A deterministic citation check removes any claim that has no evidence behind it; graph progress streams live to the browser over SSE

`React` `FastAPI` `LangGraph` `BM25` `Render`

### [Break The Bot](https://github.com/yashichawla/MLOps-Project): LLM safety evaluation pipeline
Automated red-teaming of 10+ models with adversarial prompts, scored by an LLM-as-a-Judge (Groq, Llama 3.3).
- Orchestrated on Cloud Composer (Airflow), Terraform-provisioned, DVC-versioned data, Great Expectations quality gates
- FastAPI on Cloud Run (Cloud Build CI/CD) feeding a live Streamlit dashboard

`GCP` `Airflow` `Terraform` `DVC` `FastAPI` `Streamlit`

### [Claude Buddy](https://github.com/taniksha19/claude-buddy) 🐶
A small desktop companion that peeks out from the edge of your screen when a Claude Code session needs you. You can approve permission requests from its speech bubble, and clicking it jumps to the right window.

`Python` `Tkinter` `Claude Code hooks`

### [Multilingual Text Detoxification](https://github.com/taniksha19/NLP-Project)
Rewrites toxic text as neutral text in 8 languages (PAN 2024 shared task). Compares lexicon baselines, unsupervised mask-and-fill (mBERT / XLM-RoBERTa) and MT0-Large fine-tuned with LoRA.

`HuggingFace` `LoRA` `MT0` `XLM-RoBERTa`

### [Stack Overflow Auto-Tagging](https://github.com/isakshay007/StackOverflow_Tagging_System)
Multi-label tagging of 100K+ questions: a Hidden Markov Model written from scratch (68.4% micro-F1) vs. fine-tuned DistilBERT (85% micro-F1).

`Python` `HMM` `scikit-learn` `Transformers`

<details>
<summary><b>More projects</b></summary>

- [Spotify Recommendation System](https://github.com/taniksha19/SpotifyRecommendationSystem): predicts favorite tracks from my own streaming history and audio features
- [Freelancer–Client Platform](https://github.com/taniksha19/Freelancer-Client-Platform): Node.js / Express marketplace API over a 10-table MySQL schema
- [Image Transformer Application](https://github.com/taniksha19/Image-Transformer-Application): Java MVC image processor built on the command pattern
- [Test Drive Management System](https://github.com/taniksha19/TestDrive): React + Node.js + MySQL booking system for a car dealership

</details>

## 🛠️ Tech stack

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

**ML & GenAI**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

**MLOps, Cloud & Data**<br>
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![DVC](https://img.shields.io/badge/DVC-13ADC7?style=for-the-badge&logo=dvc&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

## 📊 GitHub stats

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=taniksha19&theme=radical&hide_border=false&include_all_commits=false&count_private=false" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=taniksha19&theme=radical&hide_border=false&layout=compact" alt="Top languages" />
</p>

![GitHub streak](https://streak-stats.demolab.com/?user=taniksha19&theme=radical&hide_border=false)

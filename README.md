<div align="center">

<a href="https://github.com/ricardofrugoni"><img src="./assets/hero.svg" width="100%" alt="Ricardo Frugoni - Machine Learning and AI Engineer, mathematician"/></a>

<a href="https://www.linkedin.com/in/ricardofrugoni/"><img src="https://img.shields.io/badge/LinkedIn-0c0f14?style=for-the-badge&logo=linkedin&logoColor=7CC4FF" alt="LinkedIn"/></a>
<a href="mailto:ricardo@codex42.ai"><img src="https://img.shields.io/badge/ricardo%40codex42.ai-0c0f14?style=for-the-badge" alt="ricardo@codex42.ai"/></a>
<a href="https://codex42.ai"><img src="https://img.shields.io/badge/codex42.ai-0c0f14?style=for-the-badge&logo=googlechrome&logoColor=ECE6DA" alt="codex42.ai"/></a>
<a href="https://www.credly.com/users/ricardofrugoni/badges"><img src="https://img.shields.io/badge/Credly-0c0f14?style=for-the-badge&logo=credly&logoColor=FF6B00" alt="Credly"/></a>

</div>

<br/>

### about

I'm a mathematician who ended up teaching machines to learn. Most of my days go into taking models out of notebooks and into production: LLM agents with RAG, scoring and propensity models, computer vision, and the MLOps plumbing that keeps all of it observable and boring in the best way. I care about AI that is auditable, so I also work as an ISO/IEC 42001 Lead Auditor.

**What has my attention right now**

- Small and large language models trained from scratch in PyTorch: tokenizers, Transformer blocks, pre-training, fine-tuning
- Agents that actually work in production: retrieval, tool calling, memory, and honest evaluation (LLMOps)
- MLOps: versioned data, reproducible training, monitored deploys, drift alarms
- Computer vision outside the lab, where lighting is bad and cameras are worse
- Responsible AI and governance: ISO/IEC 42001, LGPD, AI risk management
- The math underneath: linear algebra, probability, optimization, and the complex numbers behind quantum computing

<br/>

<div align="center">
  <img src="./assets/stochastic.svg" width="100%" alt="A vida é estocástica, o resto é hiperparâmetro."/>
</div>

<br/>

### math i think with

Life, formally: a drift you plan for and a diffusion you don't.

```math
dX_t = \mu(X_t)\,dt + \sigma(X_t)\,dW_t
```

Learning is optimization under noise.

```math
\theta_{t+1} = \theta_t - \eta\,\nabla_\theta\,\mathcal{L}(\theta_t;\,\xi_t), \qquad \xi_t \sim \mathcal{D}
```

Every model is a belief that gets updated.

```math
p(\theta \mid \mathcal{D}) = \frac{p(\mathcal{D} \mid \theta)\,p(\theta)}{\int p(\mathcal{D} \mid \theta')\,p(\theta')\,d\theta'}
```

Why your model fails on Monday: the error you can't train away.

```math
\mathbb{E}\big[(y - \hat f(x))^2\big] = \mathrm{Bias}\big[\hat f(x)\big]^2 + \mathrm{Var}\big[\hat f(x)\big] + \sigma^2
```

The equation behind every LLM I build.

```math
\mathrm{Attention}(Q, K, V) = \mathrm{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right)V
```

And the one that is simply beautiful.

```math
e^{i\pi} + 1 = 0
```

<details>
<summary><b>Reading shelf</b> (the books and papers I keep coming back to)</summary>
<br/>

| Topic | Reference |
|---|---|
| Linear algebra | Gilbert Strang, *Introduction to Linear Algebra* |
| Probability | Sheldon Ross, *A First Course in Probability* |
| Optimization | Stephen Boyd and Lieven Vandenberghe, *Convex Optimization* |
| Stochastic calculus | Bernt Øksendal, *Stochastic Differential Equations* |
| Statistical learning | Hastie, Tibshirani and Friedman, *The Elements of Statistical Learning* |
| Probabilistic ML | Christopher Bishop, *Pattern Recognition and Machine Learning* |
| Deep learning | Goodfellow, Bengio and Courville, *Deep Learning* |
| Transformers | Vaswani et al., *Attention Is All You Need* (2017) |
| Retrieval | Lewis et al., *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* (2020) |
| Quantum | Nielsen and Chuang, *Quantum Computation and Quantum Information* |

</details>

<br/>

### how a model gets to production

```mermaid
flowchart LR
    subgraph gov ["governed end to end by ISO/IEC 42001"]
        direction LR
        D[(data)] --> F[features] --> T[train] --> E{evaluate}
        E -- ship it --> R[registry<br/>MLflow] --> S[serve<br/>FastAPI + Docker] --> M[monitor<br/>Prometheus + Grafana]
    end
    E -. not yet .-> F
    M -. drift .-> D
    classDef warm stroke:#ffb547,stroke-width:2px
    class E,M warm
    style gov fill:transparent,stroke:#7cc4ff,stroke-dasharray:4 4
```

<br/>

### stack

<div align="center">

<b><sub>LANGUAGES</sub></b><br/>
<img src="https://img.shields.io/badge/Python-0c0f14?style=for-the-badge&logo=python&logoColor=3776AB" alt="Python"/>
<img src="https://img.shields.io/badge/R-0c0f14?style=for-the-badge&logo=r&logoColor=276DC3" alt="R"/>
<img src="https://img.shields.io/badge/C%2B%2B-0c0f14?style=for-the-badge&logo=cplusplus&logoColor=00599C" alt="C++"/>
<img src="https://img.shields.io/badge/Julia-0c0f14?style=for-the-badge&logo=julia&logoColor=9558B2" alt="Julia"/>
<img src="https://img.shields.io/badge/SQL-0c0f14?style=for-the-badge&logo=postgresql&logoColor=4169E1" alt="SQL"/>
<br/><br/>

<b><sub>MACHINE LEARNING</sub></b><br/>
<img src="https://img.shields.io/badge/PyTorch-0c0f14?style=for-the-badge&logo=pytorch&logoColor=EE4C2C" alt="PyTorch"/>
<img src="https://img.shields.io/badge/TensorFlow-0c0f14?style=for-the-badge&logo=tensorflow&logoColor=FF6F00" alt="TensorFlow"/>
<img src="https://img.shields.io/badge/Keras-0c0f14?style=for-the-badge&logo=keras&logoColor=D00000" alt="Keras"/>
<img src="https://img.shields.io/badge/scikit--learn-0c0f14?style=for-the-badge&logo=scikitlearn&logoColor=F7931E" alt="scikit-learn"/>
<img src="https://img.shields.io/badge/XGBoost-0c0f14?style=for-the-badge" alt="XGBoost"/>
<img src="https://img.shields.io/badge/LightGBM-0c0f14?style=for-the-badge" alt="LightGBM"/>
<img src="https://img.shields.io/badge/tidymodels-0c0f14?style=for-the-badge" alt="tidymodels"/>
<img src="https://img.shields.io/badge/OpenCV-0c0f14?style=for-the-badge&logo=opencv&logoColor=5C3EE8" alt="OpenCV"/>
<img src="https://img.shields.io/badge/YOLOv8-0c0f14?style=for-the-badge" alt="YOLOv8"/>
<img src="https://img.shields.io/badge/pandas-0c0f14?style=for-the-badge&logo=pandas&logoColor=E70488" alt="pandas"/>
<img src="https://img.shields.io/badge/NumPy-0c0f14?style=for-the-badge&logo=numpy&logoColor=4DABCF" alt="NumPy"/>
<br/><br/>

<b><sub>LLMS, RAG AND AGENTS</sub></b><br/>
<img src="https://img.shields.io/badge/Hugging_Face-0c0f14?style=for-the-badge&logo=huggingface&logoColor=FFD21E" alt="Hugging Face"/>
<img src="https://img.shields.io/badge/LangChain-0c0f14?style=for-the-badge&logo=langchain&logoColor=ECE6DA" alt="LangChain"/>
<img src="https://img.shields.io/badge/OpenAI_API-0c0f14?style=for-the-badge" alt="OpenAI API"/>
<img src="https://img.shields.io/badge/pgvector-0c0f14?style=for-the-badge&logo=postgresql&logoColor=4169E1" alt="pgvector"/>
<img src="https://img.shields.io/badge/ChromaDB-0c0f14?style=for-the-badge" alt="ChromaDB"/>
<img src="https://img.shields.io/badge/Pinecone-0c0f14?style=for-the-badge" alt="Pinecone"/>
<img src="https://img.shields.io/badge/embeddings-0c0f14?style=for-the-badge" alt="embeddings"/>
<img src="https://img.shields.io/badge/LLMOps-0c0f14?style=for-the-badge" alt="LLMOps"/>
<br/><br/>

<b><sub>BACK-END AND MLOPS</sub></b><br/>
<img src="https://img.shields.io/badge/FastAPI-0c0f14?style=for-the-badge&logo=fastapi&logoColor=009688" alt="FastAPI"/>
<img src="https://img.shields.io/badge/Flask-0c0f14?style=for-the-badge&logo=flask&logoColor=ECE6DA" alt="Flask"/>
<img src="https://img.shields.io/badge/Docker-0c0f14?style=for-the-badge&logo=docker&logoColor=2496ED" alt="Docker"/>
<img src="https://img.shields.io/badge/GitHub_Actions-0c0f14?style=for-the-badge&logo=githubactions&logoColor=2088FF" alt="GitHub Actions"/>
<img src="https://img.shields.io/badge/MLflow-0c0f14?style=for-the-badge&logo=mlflow&logoColor=0194E2" alt="MLflow"/>
<img src="https://img.shields.io/badge/Airflow-0c0f14?style=for-the-badge&logo=apacheairflow&logoColor=017CEE" alt="Airflow"/>
<img src="https://img.shields.io/badge/Redis-0c0f14?style=for-the-badge&logo=redis&logoColor=FF4438" alt="Redis"/>
<img src="https://img.shields.io/badge/RabbitMQ-0c0f14?style=for-the-badge&logo=rabbitmq&logoColor=FF6600" alt="RabbitMQ"/>
<img src="https://img.shields.io/badge/Prometheus-0c0f14?style=for-the-badge&logo=prometheus&logoColor=E6522C" alt="Prometheus"/>
<img src="https://img.shields.io/badge/Grafana-0c0f14?style=for-the-badge&logo=grafana&logoColor=F46800" alt="Grafana"/>
<img src="https://img.shields.io/badge/Linux-0c0f14?style=for-the-badge&logo=linux&logoColor=FCC624" alt="Linux"/>
<img src="https://img.shields.io/badge/Git-0c0f14?style=for-the-badge&logo=git&logoColor=F05032" alt="Git"/>
<br/><br/>

<b><sub>CLOUD AND DATA</sub></b><br/>
<img src="https://img.shields.io/badge/AWS-0c0f14?style=for-the-badge" alt="AWS"/>
<img src="https://img.shields.io/badge/Azure-0c0f14?style=for-the-badge" alt="Azure"/>
<img src="https://img.shields.io/badge/Google_Cloud-0c0f14?style=for-the-badge&logo=googlecloud&logoColor=4285F4" alt="Google Cloud"/>
<img src="https://img.shields.io/badge/PostgreSQL-0c0f14?style=for-the-badge&logo=postgresql&logoColor=4169E1" alt="PostgreSQL"/>
<img src="https://img.shields.io/badge/MySQL-0c0f14?style=for-the-badge&logo=mysql&logoColor=4479A1" alt="MySQL"/>
<img src="https://img.shields.io/badge/MongoDB-0c0f14?style=for-the-badge&logo=mongodb&logoColor=47A248" alt="MongoDB"/>
<img src="https://img.shields.io/badge/SQL_Server-0c0f14?style=for-the-badge" alt="SQL Server"/>
<img src="https://img.shields.io/badge/Power_BI-0c0f14?style=for-the-badge" alt="Power BI"/>
<br/><br/>

</div>

### selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ricardofrugoni/safeguard-ppe.ai"><b>safeguard-ppe.ai</b></a><br/>
      <sub>Real-time detection of personal protective equipment on industrial sites with YOLOv8.</sub><br/><br/>
      <code>YOLOv8</code> <code>computer vision</code> <code>Python</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ricardofrugoni/predicao-seguranca-rio"><b>predicao-seguranca-rio</b></a><br/>
      <sub>Crime forecasting for Rio de Janeiro: SARIMA, Prophet, XGBoost, LSTM and an ensemble, with choropleth maps.</sub><br/><br/>
      <code>time series</code> <code>XGBoost</code> <code>Streamlit</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/ricardofrugoni/PlantHealth.ai"><b>PlantHealth.ai</b></a><br/>
      <sub>Plant disease detection across 16 classes with transfer learning on MobileNetV2 and a Gradio interface.</sub><br/><br/>
      <code>TensorFlow</code> <code>transfer learning</code> <code>Gradio</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/ricardofrugoni/complex-numbers-for-quantum"><b>complex-numbers-for-quantum</b></a><br/>
      <sub>Complex numbers for quantum computing, built from geometric intuition, with notebooks, plots and exercises.</sub><br/><br/>
      <code>math</code> <code>quantum</code> <code>Jupyter</code>
    </td>
  </tr>
</table>

<br/>

### activity

<div align="center">
  <img src="https://streak-stats.demolab.com?user=ricardofrugoni&background=0C0F14&border=30363D&stroke=30363D&ring=FFB547&fire=FFB547&currStreakNum=ECE6DA&sideNums=ECE6DA&currStreakLabel=FFB547&sideLabels=8B8F98&dates=5B616B&date_format=M%20j%5B%2C%20Y%5D" alt="GitHub streak" width="100%"/>
  <br/><br/>
  <img src="https://komarev.com/ghpvc/?username=ricardofrugoni&color=0c0f14&style=for-the-badge&label=PROFILE+VIEWS" alt="Profile views"/>
</div>

<details>
<summary><b>Certifications</b></summary>
<br/>

- ISO/IEC 42001 Lead Auditor, AI Management Systems
- AWS Certified Machine Learning, Specialty
- AWS Certified Machine Learning Engineer, Associate
- Google Cloud Professional Machine Learning Engineer
- Google Cloud Generative AI Leader
- IBM AI Developer
- IBM Generative AI Engineering with PyTorch, LangChain and Hugging Face
- DeepLearning.AI and Stanford, Machine Learning Specialization
- Harvard CS50 AI with Python

<a href="https://www.credly.com/users/ricardofrugoni/badges">See them all on Credly</a>

</details>

<br/>

<div align="center">
<sub><code>random.seed(42)</code>, the rest is up to the gradient.</sub>
</div>

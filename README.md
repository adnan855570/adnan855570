<div align="center">

<img src="assets/header.svg" width="100%" alt="Adnan Khan — AI / ML Engineer" />

<a href="https://github.com/adnan855570">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3200&pause=900&color=A78BFA&center=true&vCenter=true&width=720&lines=RAG+that+answers+with+real+citations;AI+agents+with+LangGraph%2C+MCP+%26+A2A;Voice+AI%3A+speech+%E2%86%92+LLM+%E2%86%92+speech;Measured+with+evals%2C+not+vibes" alt="What I build" />
</a>

<p>
  <a href="mailto:adnan855570@gmail.com"><img src="https://img.shields.io/badge/Email-adnan855570%40gmail.com-8B5CF6?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0D1224" alt="Email" /></a>
  <a href="https://twitter.com/adnan855570"><img src="https://img.shields.io/badge/X-%40adnan855570-22D3EE?style=for-the-badge&logo=x&logoColor=white&labelColor=0D1224" alt="X / Twitter" /></a>
  <img src="https://img.shields.io/badge/Open_to-AI%2FML_work-34D399?style=for-the-badge&labelColor=0D1224" alt="Open to AI/ML work" />
</p>

</div>

<br/>

## 👋 About me

```python
class AdnanKhan:
    role        = "AI / ML Engineer"
    focus       = ["RAG systems", "AI agents", "LLM evaluation", "voice AI"]
    building    = "assistants that cite their sources and say 'I don't know' when they should"
    exploring   = ["LangGraph deep agents", "MCP & A2A", "LLMOps"]
    background  = "full stack web developer → now all-in on AI / ML"
    ask_me_about = ["hybrid retrieval", "reranking", "agent workflows", "n8n automation"]
```

I started out building web apps and APIs. These days I build AI systems end to end: data prep, retrieval, the model layer, evaluation, and a deployment that doesn't fall over. The full-stack background is why my AI projects ship with a real frontend, tests and CI instead of stopping at a notebook.

<br/>

## ⭐ Featured project · SecurityDocs AI

<table>
<tr>
<td width="55%" valign="top">
<a href="https://github.com/adnan855570/securitydocs-ai">
  <img src="https://github.com/adnan855570/securitydocs-ai/raw/main/docs/screenshots/grounded-answer.webp" alt="SecurityDocs AI answering a question about control IR-4 with inline citations" width="100%" />
</a>
</td>
<td width="45%" valign="top">

**Ask about NIST and CISA cybersecurity standards. Get an answer built only from the source documents, with the page it came from.**

- 🔎 Hybrid retrieval: dense search + BM25, fused with Reciprocal Rank Fusion
- 🎯 Cross-encoder reranking (top 20 → 5 passages)
- 📎 Page-level citations, checked after generation
- 🙅 Says "not established" instead of inventing a requirement
- 🔐 Quotas in Redis, hardened containers, documented security review

<a href="https://securitydocs-frontend.onrender.com/"><img src="https://img.shields.io/badge/▶_Live_demo-8B5CF6?style=for-the-badge" alt="Live demo" /></a>
<a href="https://github.com/adnan855570/securitydocs-ai"><img src="https://img.shields.io/badge/Source-0D1224?style=for-the-badge&logo=github&logoColor=white" alt="Source code" /></a>

</td>
</tr>
</table>

<img src="assets/securitydocs-metrics.svg" width="100%" alt="Retrieval experiments: Hit Rate@1 from 0.32 to 0.76, MRR@10 from 0.461 to 0.814" />

<div align="center">

| ✅ Correct answers | 📄 Statements backed by evidence | 🚫 Unanswerable questions declined | ⚡ Retrieval latency (median) |
|:---:|:---:|:---:|:---:|
| **20 / 25** | **96.5 %** | **5 / 5** | **8.1 s → 2.2 s** |

<sub>Python · FastAPI · Next.js · Pinecone · Redis · OpenRouter · Docker · GitHub Actions — full evaluation reports in the repo.</sub>

</div>

<br/>

## 🧠 More AI projects

<table>
<tr>
<td width="50%" valign="top">

### 🧭 [AI Engineering with LangChain](https://github.com/adnan855570/Langchain)
An 18-phase, hands-on curriculum from LangChain basics to production agent systems: LangGraph, Deep Agents, RAG, MCP, A2A, context engineering, LangSmith evaluation and LLMOps, with real model calls through OpenRouter.

`LangChain` `LangGraph` `MCP` `A2A` `LangSmith`

</td>
<td width="50%" valign="top">

### 🎙️ [Meeting & Lecture Transcriber](https://github.com/adnan855570/Meeting-Lecture-Transcriber)
Turns lecture or meeting audio into a transcript, cleaned notes, summaries and structured action items, plus an optional spoken recap.

`Streamlit` `ElevenLabs STT/TTS` `OpenAI`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🗣️ [Voice Note Summarizer](https://github.com/adnan855570/Voice-Note-Summarizer-using-ElevenLabsApi)
Record or upload a voice note and get a transcript, an AI summary, and an audio version of that summary to listen back to.

`Gradio` `Hugging Face` `ElevenLabs`

</td>
<td width="50%" valign="top">

### 🛡️ [Urdu Hate Speech Detection](https://github.com/adnan855570/Urdu-Hate-Speech-Detection-FYP)
My final-year project: an NLP classifier for hate speech in Urdu text, served through a containerised Flask API.

`NLP` `Flask` `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🕸️ [LangGraph Workflows](https://github.com/adnan855570/Langgraph)
Stateful LLM workflows built as graphs with LangGraph, calling models through OpenRouter.

`LangGraph` `OpenRouter`

</td>
<td width="50%" valign="top">

### 📈 [Reddit Trend Monitor](https://github.com/adnan855570/reddit-trend-monitor)
An n8n automation workflow that keeps watch on Reddit for trending topics.

`n8n` `Automation`

</td>
</tr>
</table>

<details>
<summary><b>🔬 ML foundations, computer vision & classic ML notebooks</b></summary>
<br/>

| Area | Repositories |
|---|---|
| Deep learning | [Deep-Learning](https://github.com/adnan855570/Deep-Learning) · [TensorFlow](https://github.com/adnan855570/TensorFlow) |
| Machine learning | [Machine-Learning](https://github.com/adnan855570/Machine-Learning) · [Scikit-Learn-Practice](https://github.com/adnan855570/Scikit-Learn-Practice) · [Statistics for ML](https://github.com/adnan855570/Statistics-Cocepts-in-Machine-Learning) |
| Data tooling | [NumPy](https://github.com/adnan855570/Numpy) · [Pandas](https://github.com/adnan855570/Pandas) · [Python](https://github.com/adnan855570/Python) |
| Computer vision | [Face Detection API (Flask)](https://github.com/adnan855570/Face-Detection-flaskApi) · [Edge Detection of Face Images](https://github.com/adnan855570/Edge_Detection_of_Face_images) |
| Applied ML | [Breast Cancer Detection (ANN)](https://github.com/adnan855570/Breast_Cancer_Detection_uisng_ANN) · [Heart Disease Prediction](https://github.com/adnan855570/Heart_Disease_Prediction) · [Twitter Airline Sentiment](https://github.com/adnan855570/Twitter_Airline_Sentiment) · [World Happiness Analysis](https://github.com/adnan855570/World-Happines-Project) |

</details>

<br/>

## 🧰 Toolbox

**AI / ML**

<p>
  <img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,sklearn,opencv,anaconda&theme=dark" alt="Python, PyTorch, TensorFlow, scikit-learn, OpenCV, Anaconda" />
</p>

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-4F46E5?style=flat-square&logo=langgraph&logoColor=white)
![LangSmith](https://img.shields.io/badge/LangSmith-F97316?style=flat-square&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-6366F1?style=flat-square&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-111111?style=flat-square&logo=elevenlabs&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat-square&logo=gradio&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

**Serving, infra & automation**

<p>
  <img src="https://skillicons.dev/icons?i=fastapi,flask,docker,redis,aws,gcp,linux,githubactions,git&theme=dark" alt="FastAPI, Flask, Docker, Redis, AWS, Google Cloud, Linux, GitHub Actions, Git" />
</p>

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black)

<details>
<summary><b>🌐 Web & mobile — where I started</b></summary>
<br/>

<img src="https://skillicons.dev/icons?i=nextjs,react,ts,nodejs,express,mongodb,postgres,tailwind,firebase&theme=dark" alt="Next.js, React, TypeScript, Node.js, Express, MongoDB, PostgreSQL, Tailwind, Firebase" />

Still part of how I ship: every AI project above that has a UI or an API was built with this stack. Older web work includes [Global Dorm App](https://github.com/adnan855570/Global_Dorm_App), [E-commerce API](https://github.com/adnan855570/Ecommerce-api), [Miniwall API](https://github.com/adnan855570/Miniwall-Api) and [Angular Library App](https://github.com/adnan855570/Angular_App_Library).

</details>

<br/>

## 🛰️ Right now

- 🔨 **Building** retrieval systems with evaluation built in from day one
- 🧪 **Exploring** deep agents, MCP and agent-to-agent (A2A) protocols
- 🤖 **Running** always-on AI agents and n8n automations on self-hosted infrastructure
- ✍️ **Writing** about AI engineering and infrastructure on Medium

<br/>

<div align="center">

<img src="assets/footer.svg" width="100%" alt="Let's build AI you can actually trust" />

<br/><br/>

<a href="mailto:adnan855570@gmail.com"><img src="https://img.shields.io/badge/Say_hello-8B5CF6?style=for-the-badge&logo=gmail&logoColor=white" alt="Email me" /></a>
<a href="https://twitter.com/adnan855570"><img src="https://img.shields.io/badge/Follow-0D1224?style=for-the-badge&logo=x&logoColor=white" alt="Follow on X" /></a>
<a href="https://github.com/adnan855570?tab=repositories"><img src="https://img.shields.io/badge/All_repositories-22D3EE?style=for-the-badge&logo=github&logoColor=black" alt="All repositories" /></a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=adnan855570&color=8B5CF6&style=flat-square&label=profile+views" alt="Profile views" />

</div>

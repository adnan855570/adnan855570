<img src="./assets/landscape.svg" width="100%" alt="Adnan Khan · AI / ML Engineer · Retrieval, AI agents and NLP">

I started out building web apps. Now I build AI systems and the interfaces people use to check their work. When an answer is wrong, I trace it back through the model, the search results and the data.

**[Email me](mailto:adnan855570@gmail.com)** &nbsp; · &nbsp; [X / Twitter](https://twitter.com/adnan855570) &nbsp; · &nbsp; [All repositories](https://github.com/adnan855570?tab=repositories) &nbsp; · &nbsp; Open to AI/ML roles

## [SecurityDocs AI](https://github.com/adnan855570/securitydocs-ai) &nbsp; <sub>Featured project</sub>

*What does NIST require for incident handling?* Ask a question across five NIST and CISA standards, then follow each citation to the source page. If the passages don’t support an answer, the app says so.

**[Try the live demo ↗](https://securitydocs-frontend.onrender.com/)** &nbsp; · &nbsp; [Watch the architecture walkthrough](https://github.com/adnan855570/securitydocs-ai#animated-architecture-walkthrough) &nbsp; · &nbsp; [Source code](https://github.com/adnan855570/securitydocs-ai)

I tested each retrieval change on the same 25 questions. Combining keyword and vector search put a relevant passage first **14 times**. Reranking the candidates brought that to **19**.

[![Relevant first result out of 25 questions. Dense search 8, cleaned text 9, structured chunks 12, hybrid search 14, cross-encoder reranking 19.](./assets/retrieval.svg)](https://github.com/adnan855570/securitydocs-ai/blob/main/docs/evaluation/RETRIEVAL_EXPERIMENTS.md)

The [answer evaluation](https://github.com/adnan855570/securitydocs-ai/blob/main/data/eval/generation/STEP12_EVALUATION_REPORT.md) found **20 of 25** answers fully correct. In all five remaining cases, a passage the model needed never reached it. The system also declined all five questions outside the documents’ scope.

<details>
<summary><strong>See an answer with citations and how the pipeline works</strong></summary>

<br>

<img src="https://github.com/adnan855570/securitydocs-ai/raw/main/docs/screenshots/grounded-answer.webp" width="100%" alt="SecurityDocs AI answering a question about incident handling control IR-4 with page-level citations">

A Next.js client sends the question to FastAPI. The backend merges BM25 keyword matches with Pinecone vector results using reciprocal rank fusion. A cross-encoder reranks 20 candidates, and the model receives the top five passages. The backend checks the citation numbers before returning the answer.

</details>

## Selected projects

<table>
<tr>
<td width="50%" valign="top">

**[Urdu hate speech detection](https://github.com/adnan855570/Urdu-Hate-Speech-Detection-FYP)**

My final-year project. I built a Flask API that runs a RoBERTa classifier on Urdu text and packaged it with Docker.

`NLP` · `PyTorch` · `Transformers`

</td>
<td width="50%" valign="top">

**[Meeting & lecture transcriber](https://github.com/adnan855570/Meeting-Lecture-Transcriber)**

Turn a recording into a transcript, structured notes and action items. Listen back to a spoken recap.

`Speech` · `ElevenLabs` · `Streamlit`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[AI agents with LangChain](https://github.com/adnan855570/Langchain)**

Runnable notebooks on tool use, memory and multi-agent workflows, with [evaluation and tracing in LangSmith](https://github.com/adnan855570/Langchain/blob/main/Phase_17_LangSmith_Evaluation_Observability_and_LLOPs.ipynb).

`LangGraph` · `MCP` · `OpenRouter`

</td>
<td width="50%" valign="top">

**[Breast cancer classification](https://github.com/adnan855570/Breast_Cancer_Detection_uisng_ANN)**

A neural network notebook exploring how tumour measurements can be used to classify samples as benign or malignant.

`Keras` · `TensorFlow` · `Jupyter`

</td>
</tr>
</table>

### More experiments

[Face detection API](https://github.com/adnan855570/Face-Detection-flaskApi) &nbsp; · &nbsp; [Voice note summariser](https://github.com/adnan855570/Voice-Note-Summarizer-using-ElevenLabsApi) &nbsp; · &nbsp; [LangGraph workflows](https://github.com/adnan855570/Langgraph) &nbsp; · &nbsp; [ML notebooks](https://github.com/adnan855570/Machine-Learning)

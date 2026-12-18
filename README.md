<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:1c6b57,100:2ecc71&height=230&section=header&text=LangChain%20Practice&fontSize=58&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=A%20hands-on%20tour%20of%20the%20LangChain%20toolbox&descSize=21&descAlignY=62" alt="LangChain Practice banner" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=21&duration=2800&pause=800&color=2ECC71&center=true&vCenter=true&width=720&lines=Models+%E2%86%92+Prompts+%E2%86%92+Parsers+%E2%86%92+Chains;Runnables+%C2%B7+Retrievers+%C2%B7+Vector+Stores;Local+LLMs%2C+Hugging+Face%2C+Gemini%2C+OpenAI;Tool+calling+and+agents" alt="Typing animation"/>

<br/><br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Chroma](https://img.shields.io/badge/ChromaDB-FF6446?style=for-the-badge)

**One folder per concept, one small script per idea. A working reference for building LLM apps with LangChain.**

</div>

---

## 🧭 Map of the repo

| Folder | What's inside |
|---|---|
| 🤖 `LLMs/` | Calling plain LLMs, including a **local Phi-3** run and Gemma |
| 💬 `ChatModels/` | Chat models via the Hugging Face API, a local Hugging Face model, and the standard chat interface |
| 🧬 `EmbeddingModels/` | Hosted embeddings vs **local embeddings** |
| 📝 `prompt/` | Prompt templates, chat prompt templates and a prompt generator |
| 🧱 `structure_output/` | Structured output with **TypedDict**, **Pydantic** and **JSON Schema** |
| 🔍 `output_parser/` | String, JSON and Pydantic parsers, plus parsing on a local LLM |
| ⛓️ `chains/` | Simple, **sequential**, **parallel** and **conditional** chains |
| 🧩 `runnables/` | `RunnableLambda`, `RunnablePassthrough`, parallel and sequential runnables |
| 📄 `Document loader/` | Text, PDF, directory and web page loaders, with sample data |
| ✂️ `splitter/` | Length-based, document-structure and text-structure splitters |
| 🗄️ `vector_store/` | Storing and querying vectors with **ChromaDB** |
| 🎯 `retrivers/` | Different retriever types |
| 🛠️ `agents/tools/` | Tool creation and tool-calling notebooks |
| 💭 `Chatbot/` | A chatbot with message types and saved chat history |
| 🚀 `small projects/` | `feedback_reply_system`, a small applied project |

## 🔁 The mental model

```text
 Document loader → Splitter → Embeddings → Vector store → Retriever
                                                              │
        User question → Prompt template → Chat model → Output parser
                                  ↑                          │
                                  └──────── Chains / Runnables ──────→ Answer
```

## 🚀 Getting started

```bash
git clone https://github.com/bluedorsey/langchain_practice.git
cd langchain_practice
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file for the providers you want to try. It's loaded with `python-dotenv`.

```env
OPENAI_API_KEY=...
GOOGLE_API_KEY=...
HUGGINGFACEHUB_API_TOKEN=...
```

Then run any script on its own:

```bash
python chains/sequential_chain.py
python structure_output/pydantic_demo.py
python vector_store/chromadb.py
```

> 🔒 Never commit your `.env` file or API keys.

## 📦 Stack

`langchain` · `langchain-core` · `langchain-openai` · `langchain-anthropic` · `langchain-google-genai` · `langchain-huggingface` · `transformers` · `chromadb` · `scikit-learn` · `python-dotenv`

## 🌱 Why this repo exists

Documentation tells you what the pieces are. This repo shows how they snap together, one tiny runnable example at a time.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2ecc71,50:1c6b57,100:0f2027&height=100&section=footer" alt="footer" width="100%"/>

<sub>Chain it. Parse it. Ship it. 🔗</sub>

</div>

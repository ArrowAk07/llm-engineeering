# LLM Engineering

A hands-on collection of LLM applications, experiments, and evaluation workflows built with Python and Jupyter. The projects cover the path from a first model call to a retrieval system and a multi-agent deal finder.

## Featured projects

| Project | What it demonstrates | Where to start |
| --- | --- | --- |
| Conversational assistants | Build a Gradio chatbot with local Ollama inference, then add tool calls and multimodal features to an airline assistant. | [Local chatbot](week2/day3.ipynb) · [Airline assistant](week2/day5.ipynb) |
| Code generation and evaluation | Compare model-generated implementations using execution and timing. | [Code generation lab](week4/day5.ipynb) |
| Knowledge-base Q&A | Index a sample insurance knowledge base, retrieve relevant passages from Chroma, and generate answers with Gemini. | [RAG walkthrough](week5/day5.ipynb) · [Ingestion code](week5/implementation/ingest.py) · [Evaluation lab](week5/day4.ipynb) |
| Product price estimation | Build baselines from product descriptions, then explore neural models and fine-tuning. | [Baselines](week6/day3.ipynb) · [Fine-tuning labs](week7/) |
| Multi-agent deal finder | Scan for offers, estimate product value, rank opportunities, and send a notification. | [Capstone walkthrough](week8/day5.ipynb) · [Agent framework](week8/deal_agent_framework.py) |

## Quick start

You'll need Git, `uv`, and a notebook editor. The repository pins Python 3.12.12 in [`.python-version`](.python-version).

```bash
git clone https://github.com/ArrowAk07/llm-engineeering.git
cd llm-engineeering
uv sync
```

1. Open a notebook and select the Python kernel from the repository's `.venv`.
2. For a local first run, open the [Ollama chatbot](week2/day3.ipynb) and start Ollama with the model specified in the notebook.
3. For hosted models, add the variables named in the notebook to an untracked `.env` file at the repository root. For example, the [Gemini RAG walkthrough](week5/day5.ipynb) reads `GEMINI_API_KEY`.
4. Run the notebook in order. The RAG walkthrough builds its vector index from the included [knowledge base](week5/knowledge-base/).

If a notebook can't find your kernel or provider configuration, start with the [diagnostics notebook](setup/diagnostics.ipynb).

## How the repository is organized

- [Weeks 1–3](week1/) cover model APIs, conversational interfaces, and [Hugging Face workflows](week3/).
- [Weeks 4–5](week4/) cover [code generation](week4/) and [retrieval and evaluation](week5/).
- [Weeks 6–8](week6/) follow the pricing capstone from baselines through [fine-tuning](week7/) and [agent orchestration](week8/).
- [`pyproject.toml`](pyproject.toml) declares the dependencies, and [`uv.lock`](uv.lock) records the resolved environment.

## Third-party notices

[Third-party notices](THIRD_PARTY_NOTICES.md)
